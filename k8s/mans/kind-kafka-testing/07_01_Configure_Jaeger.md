# Подключение Kafka для тестирования с помощью k6 в kind

> зафиксировал, отдохнул. хочу потестировать kafka, хотя бы в общих чертах для понимания, потом запустить пару метрик, в которых будет видно нагрузки.
но хочу спросить, при тестировании kafka между чем и чем будут идти запросы? istio - spring cloud gateway - tasks-service - kafka? или после кафки нужно еще один микросервис добавить?

Отличный вопрос — и в нём скрыта **фундаментальная разница** между Kafka и HTTP. Короткий ответ: **да, после Kafka нужен второй микросервис (consumer), иначе вы тестируете только «producer умеет отправлять», но не «Kafka реально работает»**.

## 🎯 Почему Kafka ломает «синхронный flow»

В HTTP-цепочке запрос идёт **линейно**:
```
k6 → istio → gateway → tasks-service → PostgreSQL → ответ
```

С Kafka — **две независимые цепочки**:

```
┌──────────────────────────────────────────────────────────────┐
│ СИНХРОННАЯ ЧАСТЬ (k6 видит её)                                │
│                                                               │
│ k6 → istio → gateway → tasks-service → save в PG             │
│                                     → send в Kafka            │
│                                     → return 201 (СРАЗУ)     │
│                                                               │
└──────────────────────────────────────────────────────────────┘
                                    
┌──────────────────────────────────────────────────────────────┐
│ АСИНХРОННАЯ ЧАСТЬ (k6 НЕ видит её)                            │
│                                                               │
│ Kafka → consumer-service → (обработка: email, update, etc.)   │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

**Ключевое:** `tasks-service` **не ждёт** consumer'а. Он отправил событие в Kafka и **сразу** вернул `201`. Это **вся суть** async — «отправил и забыл».

**Что это значит для теста:**
- Если **нет consumer'а** — события **копятся** в Kafka. Вы измеряете **только** «producer может писать». Kafka принимает, но **никто не читает** → **consumer lag растёт бесконечно**.
- Если **есть consumer** — вы измеряете **полный** async flow: producer → broker → consumer → lag.

## 🏗️ Что нужно для осмысленного теста Kafka

### Вариант 1 (рекомендую): добавить **минимальный consumer-service**

Это **новый микросервис** (Spring Boot, ~100 строк), который:
- Читает из топика `tasks-events`.
- Логирует: `Received TaskEvent for taskId=X`.
- **Ничего не делает** с БД (или пишет в отдельную таблицу `processed_events`).

**Зачем:** вы видите **end-to-end** картину — сколько событий производится vs сколько потребляется, и **consumer lag** (главная метрика Kafka).

```
tasks-service (producer) → Kafka topic: tasks-events → consumer-service
```

### Вариант 2 (без нового сервиса): только producer + метрики Kafka

Uncomment'ите `producer.sendTaskCreatedEvent(...)` в `tasks-service`, но **ничего не читает** из топика. Вы измеряете:
- **Producer throughput** — сколько событий/сек отправляет `tasks-service`.
- **Broker metrics** — сколько Kafka принимает (`MessagesInPerSec`).
- **Consumer lag** — **растёт** (никто не читает).

**Плюс:** минимум кода. **Минус:** не видно **end-to-end**, только «producer может писать». Lag растёт → **нездоровое** состояние.

## 📊 Какие метрики смотреть (для Grafana)

### Producer (в `tasks-service`)

Spring Kafka + Micrometer автоматически экспортирует:

```promql
# Скорость отправки событий (событий/сек)
rate(kafka_producer_record_send_total[1m])

# Ошибки отправки
rate(kafka_producer_record_error_total[1m])

# Время в буфере producer'а (рост = Kafka не успевает)
kafka_producer_record_queue_time_avg_seconds

# Латенси запросов к broker
kafka_producer_request_latency_avg_seconds
```

### Consumer (в новом `consumer-service`)

```promql
# Скорость потребления (событий/сек)
rate(kafka_consumer_records_consumed_total[1m])

# CONSUMER LAG — главная метрика!
kafka_consumer_records_lag_max

# Латенси fetch
kafka_consumer_fetch_latency_avg_seconds
```

**`kafka_consumer_records_lag_max`** — **самая важная** метрика Kafka. Если она **растёт** — consumer **не успевает**, Kafka **копится**. Если **стабильна** — система сбалансирована.

### Broker (Kafka Exporter)

Для метрик broker'а (не producer/consumer) нужен **kafka-exporter** (отдельный sidecar). Он даёт:

```promql
# Consumer group lag по топикам
kafka_consumergroup_lag{consumergroup="task-processor", topic="tasks-events"}

# Сообщений в секунду на топик
kafka_topic_partition_current_offset{topic="tasks-events"}
```

## ⚠️ Важно: **не блокируйте p95** (вы это уже знаете)

Помните, почему вы **убрали** Kafka из `createTask`? Потому что `producer.send().get()` **блокировал** HTTP-ответ, и p95 **рос**. Теперь, когда возвращаете Kafka, используйте **fire-and-forget**:

```java
// ❌ Плохо — блокирует p95
kafkaTemplate.send("tasks-events", event).get();

// ✅ Хорошо — не блокирует
kafkaTemplate.send("tasks-events", event);
```

Или **Transactional Outbox** — «production» паттерн:
1. `save(task)` + `save(outbox_event)` в **одной** транзакции PG.
2. Отдельный **publisher** читает `outbox` и отправляет в Kafka.
3. **Гарантия** — событие **не потеряется**, даже если Kafka упала.

Для учебного проекта — **fire-and-forget** достаточно.

## 🎯 Мой план для вас

### Фаза 1: Producer-only (30 минут)

1. **Uncomment** `producer.sendTaskCreatedEvent(...)` в `tasks-service` (fire-and-forget).
2. **Пересобрать**, **перезапустить**.
3. **k6** 400→600→800 → **сравнить** p95 с baseline слоя 5 (33ms).
4. **Дельта** = стоимость Kafka producer'а (send — **асинхронный**, должен быть **+1–3ms**).

**Метрики:** `kafka_producer_record_send_total`, `kafka_producer_record_queue_time_avg_seconds`.

### Фаза 2: Добавить consumer (1–2 часа)

1. **Новый Spring Boot модуль** `consumer-service`:
   ```java
   @KafkaListener(topics = "tasks-events", groupId = "task-processor")
   public void consume(TaskEvent event) {
       log.info("Received: {}", event);
       // Ничего не делаем — только логируем
   }
   ```
2. **Deployment + Service** в kind.
3. **k6** тот же профиль → **смотреть** `kafka_consumer_records_lag_max`.
4. **Если lag = 0** — consumer **успевает**. **Если растёт** — consumer **не справляется** (нужен второй инстанс).

### Фаза 3: Метрики в Grafana

1. **Prometheus** уже есть (если добавляли) — или **локально** (вы же ставили).
2. **Grafana dashboard** — три панели:
   - Producer rate (`rate(kafka_producer_record_send_total[1m])`)
   - Consumer rate (`rate(kafka_consumer_records_consumed_total[1m])`)
   - **Consumer lag** (`kafka_consumer_records_lag_max`)

**Это и есть «нагрузка на Kafka» в трёх цифрах.**

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| Нужен ли **второй** сервис после Kafka? | ✅ **Да** — consumer, иначе lag растёт бесконечно |
| Как выглядит flow? | **Две** цепочки: sync (k6→service→201) + async (Kafka→consumer) |
| Что измерять **без** consumer'а? | Только producer throughput + broker metrics |
| Что измерять **с** consumer'ом? | **End-to-end**: producer rate vs consumer rate vs **lag** |
| Главная метрика Kafka | **`kafka_consumer_records_lag_max`** |
| Что с p95? | **Не блокировать** — `send()` без `.get()` |
| Минимальный consumer | Spring Boot + `@KafkaListener` + логирование (~100 строк) |

**Пошагово:**
1. **Фаза 1**: uncomment producer, fire-and-forget → k6 → p95 **+1–3ms**?
2. **Фаза 2**: `consumer-service` с `@KafkaListener` → k6 → **lag = 0**?
3. **Фаза 3**: Grafana — три панели (producer rate, consumer rate, lag).

**Главное:** Kafka **без consumer'а** — это **половина** теста. Вы увидите «producer отправил 800 событий/сек», но **не увидите** «consumer обработал 800 событий/сек». **Lag** — единственная метрика, которая показывает **реальную** нагрузку на Kafka. Без неё — «Kafka работает» → **иллюзия**.

Начните с **Фазы 1** (producer-only) — это **30 минут** и уже даст **дельту** p95. Пришлите результат — сравним с 33ms (слой 5), увидим **стоимость** Kafka producer'а. Потом — **Фаза 2** (consumer), и **Grafana** с тремя панелями. 🎯

> получается, я k6 может отправлять запросы только ДО кафки и возвращать какой то результат для измерения p95? я не понял, как померять всю цепочку tasks-service - kafka - users-service(consumer)? никак?

Вы абсолютно правы в главном сомнении: **k6 в его классическом виде не может «увидеть» асинхронную часть цепочки**. Он отправляет HTTP-запрос, получает `201 Created` (что означает лишь «событие принято к отправке») и на этом его работа заканчивается.

Однако измерить сквозную цепочку `tasks-service → Kafka → users-service` **можно**, просто не одним «волшебным» инструментом, а комбинацией подходов.

### 🎯 Почему k6 «слеп» к асинхронности

`tasks-service` (producer) намеренно не ждёт обработки. Его задача — быстро сохранить задачу и отправить событие, вернув `201`. Если заставить его ждать consumer'а, вы получите **синхронную** систему и потеряете все преимущества Kafka (буферизация, отказоустойчивость, развязка).

Поэтому для измерения полной цепочки нужно смотреть на систему **с двух сторон**:
1.  **k6** измеряет **синхронную** часть: `k6 → tasks-service → 201`.
2.  **Другие инструменты** измеряют **асинхронную** часть: `Kafka → users-service`.

### 📊 Подход 1: Distributed Tracing (Самый точный и «взрослый»)

Это стандарт индустрии для асинхронных систем. Вы не «опрашиваете» систему, а **трассируете** путь каждого конкретного события.

**Как это работает:**
1.  **k6** отправляет запрос с уникальным `traceId` (или он генерируется в `tasks-service`).
2.  **tasks-service** передаёт этот `traceId` в **заголовках Kafka-сообщения** (`traceparent` или кастомный `X-Correlation-ID`).
3.  **users-service** (consumer) читает `traceId` из Kafka и продолжает ту же трассировку.
4.  **Jaeger** (или Grafana Tempo) собирает данные от обоих сервисов и строит **единый граф (flame graph)**, где видно: `tasks-service` обработал за 5ms → Kafka приняла за 2ms → consumer обработал за 120ms.

**Результат для вас:** вы видите **точную** задержку на каждом этапе для **каждого** запроса. Это не «средняя p95», а реальная картина.

**Что нужно:** добавить `micrometer-tracing-bridge-otel` и экспортер (например, OTLP) в оба сервиса, развернуть Jaeger. k6 остаётся тем же, просто добавляет заголовок трассировки.

### 🔄 Подход 2: Correlation ID + Агрегация метрик (Проще, но менее наглядно)

Если трассировка кажется сложной, можно использовать **уникальный ID** и агрегировать метрики.

1.  **k6** генерирует `taskId` (или `correlationId`) и передаёт его в запросе.
2.  **tasks-service** отправляет событие в Kafka с этим ID.
3.  **users-service** логирует: `Received event for taskId=X at timestamp=T2`.
4.  **tasks-service** логирует: `Sent event for taskId=X at timestamp=T1`.
5.  **Скрипт агрегации** (или Grafana Loki) находит пары `T1` и `T2` по `taskId` и вычисляет `T2 - T1`.

**Результат:** вы получаете распределение сквозной задержки (`histogram`), но **постфактум**, а не в реальном времени.

### 🔁 Подход 3: Polling (Синтетический, для «чёрного ящика»)

Этот способ использует **только k6**, но требует, чтобы `users-service` (или `tasks-service`) предоставлял эндпоинт для проверки статуса.

1.  **k6** отправляет `POST /tasks/create` с уникальным `taskId`.
2.  Сразу после `201` k6 начинает **опрашивать** (polling) эндпоинт `GET /tasks/{taskId}/status`.
3.  `users-service` обрабатывает событие из Kafka и **обновляет статус** в базе (например, `status = "PROCESSED"`).
4.  `tasks-service` (или отдельный сервис) отдаёт этот статус.
5.  k6 фиксирует время, когда статус изменился на `PROCESSED` — это и есть **сквозная задержка**.

**Важно:** интервал polling'а (например, каждые 100ms) добавляет **погрешность** (до 100ms). Для точных замеров этот метод не подходит, но для «есть ли вообще задержка» — работает.

### ⚠️ Подход 4: k6 с расширением xk6-kafka (Только для Kafka, не для цепочки)

Существует расширение `xk6-kafka`, которое позволяет k6 **напрямую** отправлять и читать сообщения из Kafka. Но это тестирует **сам брокер**, а не вашу бизнес-логику в `tasks-service` и `users-service`. Для сквозного теста это не подходит.

### 💎 Итог: что выбрать для вашего проекта

| Подход | Сложность | Что измеряет | Подходит для |
|---|---|---|---|
| **Distributed Tracing (Jaeger)** | Высокая | Точную задержку **каждого** этапа и запроса | Production-мониторинг, поиск узких мест |
| **Correlation ID + Логи** | Средняя | Распределение сквозной задержки (постфактум) | Когда трассировка избыточна |
| **Polling в k6** | Низкая | Сквозную задержку с погрешностью | Быстрый «чёрный ящик»-тест |
| **xk6-kafka** | Низкая | Только производительность Kafka | Нагрузочный тест брокера |

**Рекомендация:** Для **учебного проекта** и чтобы **увидеть цифры**, начните с **Correlation ID + Логи** (Подход 2). Вы добавите `taskId` в Kafka-сообщение и в логи обоих сервисов, а затем простым скриптом (или в Loki) посчитаете `T2 - T1`. Это даст вам **понимание** разницы между «синхронной» и «асинхронной» задержкой, не требуя поднимать Jaeger.

Если захотите **углубиться** и показывать на собеседовании «взрослый» мониторинг — тогда Distributed Tracing (Подход 1). Он автоматически свяжет `tasks-service` и `users-service` в один трейс, и вы увидите **реальную** асинхронную задержку, а не «сферическую в вакууме» p95.

> не, я выберу первый вариант. он может и сложнее, но я много о нем слышал. в том числе то, что он применяется на продакшене. хочется же научиться чему то ценному, а не то что легче. с чего начать? настроить весть путь запроса от istio и до users-service через kafka?

Отличный выбор. Distributed Tracing — это действительно фундаментальная технология для production-систем, и освоив её, вы получите навык, который высоко ценится. Настроить сквозную трассировку от `Istio` до `users-service` через `Kafka` — задача не самая простая, но выполнимая по шагам. Начнём с архитектуры и плана.

### 🗺️ Как это будет работать

Сквозная трассировка (один `traceId` на весь путь запроса) в вашей системе будет состоять из двух основных частей:

1.  **Синхронная часть (HTTP):** `k6` → `Istio Ingress` → `tasks-service`.
    *   `k6` генерирует начальный `traceId` и передаёт его в заголовке `traceparent`.
    *   `Istio` (Envoy) и `tasks-service` (через Micrometer) подхватывают этот контекст и передают его дальше.
2.  **Асинхронная часть (Kafka):** `tasks-service` (producer) → `Kafka` → `users-service` (consumer).
    *   `tasks-service`, отправляя сообщение в Kafka, **встраивает** контекст трассировки в заголовки сообщения (`traceparent`).
    *   `users-service`, читая сообщение, **извлекает** этот контекст и продолжает трассировку.

Весь этот путь будет виден в **Jaeger** как единый граф (трейс) с множеством "спанов" (span), где каждый спан — это операция в конкретном сервисе или брокере.

### 📋 Пошаговый план реализации

#### Шаг 1: Развернуть Jaeger в кластере

Для учебных целей проще всего использовать **Jaeger all-in-one**. Это один под, который содержит всё необходимое: агент, коллектор, UI и in-memory хранилище.

**Вариант с Helm (рекомендую):**
```bash
# Добавляем репозиторий
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
helm repo update

# Устанавливаем Jaeger (all-in-one) в namespace monitoring
helm install jaeger jaegertracing/jaeger -n monitoring --set allInOne.enabled=true --set storage.type=memory
```
**Вариант с манифестом:** Вы также можете найти и применить простой YAML-манифест для `Deployment` Jaeger, как показано в примерах для kind.

После установки проверьте, что под `jaeger` находится в статусе `Running`:
```bash
kubectl get pods -n monitoring | grep jaeger
```

#### Шаг 2: Настроить Spring Boot приложения (`tasks-service` и `users-service`)

В `pom.xml` **обоих** сервисов добавьте зависимости для трассировки:
```xml
<!-- Actuator для observation API -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<!-- Мост между Micrometer и OpenTelemetry -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<!-- Экспортер, который отправляет трейсы в OTLP-совместимый бэкенд (Jaeger) -->
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```
Эти зависимости автоматически включают инструментацию для HTTP-клиентов, Kafka и добавляют `traceId`/`spanId` в логи.

В `application.yaml` **обоих** сервисов добавьте базовую конфигурацию:
```yaml
spring:
  application:
    name: tasks-service # или users-service

management:
  tracing:
    sampling:
      probability: 1.0 # 100% для тестов, в продакшене < 0.1
  otlp:
    tracing:
      endpoint: http://jaeger-collector.monitoring.svc.cluster.local:4318/v1/traces
```
*   `sampling.probability: 1.0` — означает, что мы трассируем **каждый** запрос, что идеально для нагрузочного теста.
*   `endpoint` указывает, куда отправлять данные. Замените `jaeger-collector` на реальное имя сервиса Jaeger, если оно отличается.

#### Шаг 3: Настроить `Istio` для передачи заголовков

Чтобы `Istio` не терял заголовок `traceparent`, его нужно явно настроить на его передачу.

1.  **Настройте MeshConfig:** Отредактируйте ConfigMap `istio` в namespace `istio-system`, добавив `defaultConfig.tracing`:
    ```bash
    kubectl edit configmap istio -n istio-system
    ```
    В секции `data.mesh` добавьте:
    ```yaml
    defaultConfig:
      tracing:
        sampling: 100.0
        zipkin:
          address: jaeger-collector.monitoring.svc.cluster.local:9411
      proxyMetadata:
        ISTIO_META_ENABLE_B3_PROPAGATION: "true"
    ```
    Это включает трассировку и B3-пропагацию (совместимую с Jaeger).

2.  **Настройте `VirtualService`:** В вашем `VirtualService` для `spring-cloud-gateway-vs` добавьте блок `headers`, чтобы `Ingress Gateway` **сохранял** заголовки трассировки, приходящие снаружи:
    ```yaml
    spec:
      http:
        - route:
            - destination:
                host: spring-cloud-gateway
          headers:
            request:
              preserve: # Сохраняем заголовки, не удаляя их
                - traceparent
                - tracestate
                - x-request-id
    ```
    Это гарантирует, что `traceparent` от `k6` дойдёт до ваших сервисов.

#### Шаг 4: Настроить `k6` для генерации `traceparent`

Используйте расширение `xk6-distributed-tracing`, чтобы `k6` автоматически добавлял заголовок `traceparent` в каждый запрос. Это позволит связать нагрузочный тест с конкретными трейсами в Jaeger.

1.  **Соберите кастомный бинарник `k6`** с расширением:
    ```bash
    xk6 build --with github.com/grafana/xk6-distributed-tracing
    ```
2.  **Измените скрипт k6:** Импортируйте и инициализируйте трассировку:
    ```javascript
    import tracing from 'k6/experimental/tracing';
    tracing.instrumentHTTP({ propagator: 'w3c' }); // Автоматически добавляет traceparent
    ```
    Теперь каждый запрос `http.post` будет нести в себе `traceparent`.

#### Шаг 5: Включить инструментацию Kafka

Это самый важный шаг для связи двух частей.

**Для `tasks-service` (Producer):**
Spring Kafka **автоматически** инструментирует `KafkaTemplate`, если включён `Observation`. Вам не нужно писать код для внедрения заголовков. Убедитесь, что в `application.yaml` (или через свойства) включена поддержка observation для Kafka:
```yaml
spring:
  kafka:
    template:
      observation-enabled: true
```
При отправке сообщения `KafkaTemplate` сам добавит заголовок `traceparent` в запись.

**Для `users-service` (Consumer):**
Аналогично, включите observation для слушателей:
```yaml
spring:
  kafka:
    listener:
      observation-enabled: true
```
`@KafkaListener` автоматически извлечёт контекст из заголовков сообщения и создаст дочерний спан, связанный с исходным трейсом.

### 💎 Итог: что должно получиться

После выполнения этих шагов, когда вы запустите нагрузочный тест через `k6` и отправите запрос, который создаст задачу и вызовет событие в Kafka, вы сможете:

1.  Открыть UI Jaeger (`kubectl port-forward -n monitoring svc/jaeger-query 16686:16686`).
2.  Найти трейс по `traceId` (он будет в логах `tasks-service`).
3.  Увидеть **единый граф**, который включает:
    *   Спан от `k6` (если настроен экспорт).
    *   Спан от `Istio Ingress`.
    *   Спан от `tasks-service` (HTTP-запрос).
    *   **Спан от `tasks-service` (отправка в Kafka).**
    *   **Спан от `users-service` (получение из Kafka).**

Это и есть сквозная трассировка, которая покажет вам **реальную** задержку на каждом этапе асинхронной цепочки.

Начните с **Шага 1 (Jaeger)** и **Шага 2 (зависимости в сервисах)**. Это даст вам базовую видимость HTTP-части. Затем переходите к **Шагу 5 (Kafka)** — это ключевой момент для связи всех компонентов. Если на каком-то этапе возникнут вопросы, присылайте логи или конфиги — разберёмся.

> я запутался, я вычитал, что в configmap istio нужно добавить extensionProviders и defaultProviders. вот так:
 defaultProviders:
      tracing:
      - zipkin
    extensionProviders:
    - name: zipkin
      zipkin:
        service: zipkin.istio-system.svc.cluster.local
        port: 9411
это нужно?

Вы читаете правильно, но наткнулись на важную деталь: то, что вы нашли, — это **современный, рекомендуемый способ** настройки трассировки в Istio. Конфигурация, которую я предлагал ранее (`defaultConfig.tracing.zipkin.address`), считается **устаревшей (legacy)**. Да, для вашей задачи нужно использовать `extensionProviders`, но с небольшим уточнением по `defaultProviders`.

### 🎯 Как это работает в современном Istio

Настройка трассировки теперь разделена на два логических шага:

1.  **`extensionProviders` (в MeshConfig)** — это «справочник», где вы описываете, **куда** и **как** можно отправлять трейсы (например, «в Jaeger по протоколу OpenTelemetry на порт 4317»). Вы даёте этому провайдеру имя, например, `jaeger`.
2.  **`Telemetry` API** — это «включатель», который говорит: «А теперь **используй** провайдера с именем `jaeger` для сбора трейсов во всем mesh».

**`defaultProviders`** — это необязательный блок. Он позволяет задать провайдера по умолчанию, если он не указан в `Telemetry` ресурсе. Для вашей задачи проще и надежнее **явно указать провайдера в `Telemetry`**, поэтому `defaultProviders` можно **не использовать**.

### ⚠️ Важный момент: Jaeger и протоколы

В новых версиях Istio для Jaeger рекомендуется использовать протокол **OpenTelemetry (порт `4317`)**, а не Zipkin (порт `9411`). Хотя Jaeger и может поддерживать Zipkin-совместимый коллектор, OpenTelemetry — это современный стандарт.

### 🛠️ Пошаговая инструкция для вашего случая

#### Шаг 1: Настройте `extensionProviders` и установите Istio

Создайте файл `tracing.yaml`. В нем мы описываем провайдера для Jaeger через OpenTelemetry.

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    enableTracing: true
    defaultConfig:
      tracing: {} # Отключаем legacy-настройки
    extensionProviders:
      - name: jaeger
        opentelemetry:
          service: jaeger-collector.monitoring.svc.cluster.local # Замените, если сервис Jaeger называется иначе
          port: 4317
```

Примените его:
```bash
istioctl install -f tracing.yaml -y
```
Эта команда переустановит (или обновит) Istio с новым поставщиком трассировки.

#### Шаг 2: Активируйте провайдера через `Telemetry` API

Создайте файл `telemetry.yaml`. Этот ресурс «включает» трассировку через провайдера `jaeger`, которого мы определили на предыдущем шаге.

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-tracing
  namespace: istio-system
spec:
  tracing:
    - providers:
        - name: jaeger
      randomSamplingPercentage: 100.0 # 100% для тестов, в продакшене меньше
```

Примените его:
```bash
kubectl apply -f telemetry.yaml
```
Этот ресурс сообщает Istio: «Отправляй 100% трейсов через провайдера `jaeger`».

### 💎 Итог

| Компонент | Нужен? | Зачем |
| :--- | :--- | :--- |
| **`extensionProviders`** | ✅ **Да** | Это современный способ указать Istio, **куда** отправлять трейсы (в Jaeger). |
| **`defaultProviders`** | ❌ **Нет** | Необязательный блок. Мы явно укажем провайдера в `Telemetry` API. |
| **`Telemetry` API** | ✅ **Да** | Это «включатель», который активирует выбранного провайдера для сбора трейсов. |

Таким образом, вы все поняли правильно. Используйте `extensionProviders` для описания провайдера (Jaeger) и `Telemetry` API для его активации. Это правильный и современный путь.

> а у меня есть для jaeger манифесты deployment, service и service для zipkin.
они не нужны? и по поводу названия сервиса, это вот это:
apiVersion: v1
kind: Service
metadata:
  name: tracing

вот полный код:

> apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
  namespace: istio-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jaeger
  template:
    metadata:
      labels:
        app: jaeger
      annotations:
        sidecar.istio.io/inject: "false"
    spec:
      containers:
        - name: jaeger
          image: jaegertracing/all-in-one:1.62.0
          env:
            - name: COLLECTOR_ZIPKIN_HOST_PORT
              value: ":9411"
            - name: COLLECTOR_OTLP_ENABLED
              value: "true"
          ports:
            - name: ui
              containerPort: 16686
            - name: zipkin
              containerPort: 9411
            - name: otlp-grpc
              containerPort: 4317
            - name: otlp-http
              containerPort: 4318
          resources:
            requests:
              cpu: "100m"
              memory: "256Mi"
            limits:
              cpu: "1"
              memory: "1Gi"
---
> apiVersion: v1
kind: Service
metadata:
  name: tracing
  namespace: istio-system
spec:
  selector:
    app: jaeger
  ports:
    - name: http-query
      port: 80
      targetPort: 16686
    - name: grpc-otel
      port: 4317
      targetPort: 4317
    - name: http-otel
      port: 4318
      targetPort: 4318
    - name: http-zipkin
      port: 9411
      targetPort: 9411
---
> apiVersion: v1
kind: Service
metadata:
  name: zipkin
  namespace: istio-system
spec:
  selector:
    app: jaeger
  ports:
    - name: http
      port: 9411
      targetPort: 9411


 Отличный вопрос — вы нащупали важный момент. Давайте разберём его по полочкам.

## ✅ Ваши манифесты Jaeger нужны — это ваш бэкенд для трассировки

Вы уже развернули Jaeger (Deployment + два Service). Это **основа** — без него трейсы некуда отправлять. Ваш Jaeger all-in-one настроен правильно:
- `COLLECTOR_OTLP_ENABLED=true` — принимает трейсы по OpenTelemetry (порты 4317/4318).
- `COLLECTOR_ZIPKIN_HOST_PORT=:9411` — принимает Zipkin-совместимые трейсы (порт 9411).

**Оба Service имеют смысл:**
- **Service `tracing`** — это ваш основной сервис для доступа к Jaeger. Через него вы будете:
  - Смотреть UI (порт 80 → 16686).
  - Отправлять OTLP-трейсы (порт 4317).
- **Service `zipkin`** — это legacy-совместимость для старых инструментов, которые умеют только Zipkin. Вы можете **не использовать** его в новой конфигурации, но он не мешает.

## 🎯 Какой сервис и порт указать в `extensionProviders`

В современной настройке Istio для Jaeger рекомендуется использовать **OTLP** (порт 4317), а не Zipkin. Поэтому в вашем `extensionProviders` нужно указать:

```yaml
extensionProviders:
  - name: jaeger
    opentelemetry:
      service: tracing.istio-system.svc.cluster.local   # ← ваш Service "tracing"
      port: 4317                                        # ← OTLP gRPC порт
```

**Почему `tracing`, а не `zipkin`?**
- `tracing` — это ваш **основной** сервис, через который Jaeger принимает OTLP. Он смотрит на порт 4317, который включён в вашем Deployment.
- `zipkin` — это legacy-порт 9411, который принимает только Zipkin-формат. Istio может отправлять и туда, но OTLP — современнее и функциональнее.

## ⚠️ Важный нюанс: `sidecar.istio.io/inject: "false"`

В вашем Deployment Jaeger стоит аннотация `sidecar.istio.io/inject: "false"`. Это **правильно** — Jaeger не должен быть частью mesh, иначе трейсы будут зацикливаться. Оставьте как есть.

## 📋 Что делать дальше

1. **Убедитесь, что Jaeger развёрнут и работает:**
   ```bash
   kubectl get pods -n istio-system | grep jaeger
   kubectl get svc -n istio-system | grep -E "tracing|zipkin"
   ```
   Оба Service должны существовать, а под Jaeger — быть `Running`.

2. **Примените `IstioOperator` с `extensionProviders`**, указав `service: tracing.istio-system.svc.cluster.local` и `port: 4317`:
   ```yaml
   apiVersion: install.istio.io/v1alpha1
   kind: IstioOperator
   spec:
     meshConfig:
       enableTracing: true
       extensionProviders:
         - name: jaeger
           opentelemetry:
             service: tracing.istio-system.svc.cluster.local
             port: 4317
   ```
   Примените: `istioctl install -f tracing.yaml -y`.

3. **Примените `Telemetry` API**, чтобы активировать провайдера `jaeger`:
   ```yaml
   apiVersion: telemetry.istio.io/v1
   kind: Telemetry
   metadata:
     name: mesh-tracing
     namespace: istio-system
   spec:
     tracing:
       - providers:
           - name: jaeger
         randomSamplingPercentage: 100.0
   ```
   Примените: `kubectl apply -f telemetry.yaml`.

4. **Проверьте, что Istio отправляет трейсы:**
   ```bash
   kubectl logs -n istio-system deploy/istio-ingressgateway --tail=50 | grep -i "trace\|jaeger"
   ```
   Или откройте UI Jaeger:
   ```bash
   kubectl port-forward -n istio-system svc/tracing 16686:16686
   ```
   Перейдите на `http://localhost:16686` — там должны появиться трейсы после запросов.

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| Нужны ли ваши манифесты Jaeger? | ✅ **Да**, это ваш бэкенд для трассировки |
| Какой сервис указать в `extensionProviders`? | **`tracing.istio-system.svc.cluster.local`** |
| Какой порт? | **4317** (OTLP gRPC) |
| Нужен ли Service `zipkin`? | ⚠️ **Не обязателен**, но можно оставить для совместимости |
| Нужно ли что-то менять в Deployment? | ❌ **Нет**, `COLLECTOR_OTLP_ENABLED=true` уже есть |

**Пошагово:**
1. Проверьте, что Jaeger работает (`kubectl get pods -n istio-system | grep jaeger`).
2. Примените `IstioOperator` с `extensionProviders` (service: `tracing.istio-system.svc.cluster.local`, port: 4317).
3. Примените `Telemetry` API.
4. Откройте UI Jaeger (`kubectl port-forward -n istio-system svc/tracing 16686:16686`).
5. Сделайте запрос через Istio Gateway — в Jaeger должен появиться трейс.

Если после этих шагов трейсы не появляются, пришлите логи `istio-ingressgateway` и `istiod` — разберёмся.

> 1. под jaeger в состоянии running, сервисы есть 
kubectl get svc -n istio-system | grep -E "tracing|zipkin"

> tracing                       ClusterIP      10.96.66.200    <none>           80/TCP,4317/TCP,4318/TCP,9411/TCP            4h14m
zipkin                        ClusterIP      10.96.19.10     <none>           9411/TCP                                     4h14m
> 2. IstioOperator применил
> 3. Telemetry применил
> 4. kubectl logs -n istio-system deploy/istio-ingressgateway --tail=50 | grep -i "trace\|jaeger"
я не понял как проверить что istio отправляет трейсы - эта компанды ничего не показала.
> а так же
kubectl port-forward -n istio-system svc/tracing 16686:16686
error: Service tracing does not have a service port 16686
видимо порта не хватает
apiVersion: v1
kind: Service
metadata:
  name: tracing
  namespace: istio-system
spec:
  selector:
    app: jaeger
  ports:
    - name: http-query
      port: 80
      targetPort: 16686
    - name: grpc-otel
      port: 4317
      targetPort: 4317
    - name: http-otel
      port: 4318
      targetPort: 4318
    - name: http-zipkin
      port: 9411
      targetPort: 9411

Вы всё сделали правильно — просто две команды были неверными. Разберём.

## 🎯 Проблема 1: `port-forward` — неправильный порт

Ваш Service `tracing`:
```yaml
- name: http-query
  port: 80            # ← Service порт
  targetPort: 16686   # ← порт в поде
```

`kubectl port-forward svc/tracing 16686:16686` ищет **порт 16686** на Service — а его **нет**. На Service есть только **80**, который внутри идёт на **16686**.

**Правильно:**

```bash
kubectl port-forward -n istio-system svc/tracing 16686:80
#                                                    ↑     ↑
#                                          локальный   порт Service (80)
```

Теперь `http://localhost:16686` → Service `tracing:80` → под Jaeger `:16686` (UI). Откроется UI Jaeger.

## 🎯 Проблема 2: `grep trace` в логах — **не работает**

`istio-ingressgateway` **не логирует** отправку трейсов в stdout. Это **норма** — трейсы идут по gRPC в Jaeger, и в логах Envoy их **не видно**.

**Проверять надо иначе — через UI Jaeger.**

### Способ 1: UI Jaeger (самый надёжный)

1. `kubectl port-forward -n istio-system svc/tracing 16686:80`
2. Открыть `http://localhost:16686`
3. В выпадающем списке **Service** выбрать `istio-ingressgateway` (или `tasks-service`, `spring-cloud-gateway`).
4. Нажать **Find Traces**.

**Если трейсы есть** — Istio отправляет. **Если пусто** — что-то не так.

### Способ 2: Проверить, что Istio **знает** про провайдера

```bash
istioctl proxy-config bootstrap deploy/istio-ingressgateway -n istio-system | grep -A5 "tracing"
```

Должно быть `tracing` с адресом `tracing.istio-system.svc.cluster.local:4317`.

Или проще:

```bash
kubectl get telemetry -n istio-system -o yaml
```

Убедитесь, что ваш `mesh-tracing` **применился** и в `spec.tracing.providers` есть `jaeger`.

### Способ 3: Посмотреть метрики Envoy

```bash
kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \
  pilot-agent request GET stats | grep -i "tracing\|zipkin\|otel"
```

Ищите `tracing.opentelemetry.spans_sent`, `tracing.opentelemetry.spans_dropped` и т.п. Если `spans_sent` **растёт** при запросах — трейсы уходят.

## 🎯 Проблема 3: Проверка через curl → Jaeger

Сделайте **один запрос** через Ingress:

```bash
kubectl exec -it deploy/tasks-service -c istio-proxy -- \
  curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \
  -H "Content-Type: application/json" \
  -d '{"title":"trace-test","description":"desc","completed":true}'
```

**Подождите 5–10 секунд** (батчинг в Jaeger).

Затем — **UI Jaeger**:
- `http://localhost:16686`
- Service: `istio-ingressgateway`
- Find Traces

**Если трейс появился** — всё работает. **Если нет** — проверьте:

## 🔍 Если трейсы не появляются — три причины

### Причина A: `IstioOperator` **не переустановил** Istio

`istioctl install -f tracing.yaml -y` — должен **переустановить** control plane. Проверьте:

```bash
kubectl rollout status deploy/istiod -n istio-system
```

И **перезапустите** Ingress Gateway, чтобы он подхватил новую конфигурацию:

```bash
kubectl rollout restart deploy/istio-ingressgateway -n istio-system
kubectl rollout status deploy/istio-ingressgateway -n istio-system
```

### Причина B: `Telemetry` в **неправильном** namespace

Ваш `Telemetry` — в `istio-system`. Это **правильно** для mesh-wide. Но проверьте:

```bash
kubectl get telemetry -A
```

Если `mesh-tracing` **есть** — ок. Если нет — `kubectl apply -f telemetry.yaml` **в `istio-system`**.

### Причина C: Jaeger **не принимает** OTLP

Ваш Deployment имеет `COLLECTOR_OTLP_ENABLED=true` — **правильно**. Проверьте логи Jaeger:

```bash
kubectl logs -n istio-system deploy/jaeger --tail=50 | grep -i "otlp\|collector"
```

Ищите `Starting OTLP receiver` или ошибки типа `failed to start`.

Проверьте, что порт **4317** открыт **в поде**:

```bash
kubectl exec -n istio-system deploy/jaeger -- netstat -tlnp 2>/dev/null | grep 4317
```

## 📋 Итог: правильные команды

| Что | Команда |
|---|---|
| **UI Jaeger** | `kubectl port-forward -n istio-system svc/tracing 16686:80` → `http://localhost:16686` |
| **Проверка OTLP** | `kubectl exec -n istio-system deploy/jaeger -- netstat -tlnp \| grep 4317` |
| **Проверка Telemetry** | `kubectl get telemetry -A` |
| **Проверка Envoy** | `kubectl exec ... -c istio-proxy -- pilot-agent request GET stats \| grep tracing` |
| **Логи Jaeger** | `kubectl logs -n istio-system deploy/jaeger --tail=50` |

## 💎 Пошагово

1. **`kubectl port-forward -n istio-system svc/tracing 16686:80`** — правильный порт.
2. **Открыть UI** `http://localhost:16686`.
3. **Сделать запрос** через curl (см. выше).
4. **Подождать 5–10 секунд**.
5. **Find Traces** в UI → если пусто, смотреть **логи Jaeger** и **stats Envoy**.

Пришлите:
1. `kubectl logs -n istio-system deploy/jaeger --tail=30` — **стартовал ли OTLP**.
2. `kubectl get telemetry -A -o yaml` — **применился ли** `mesh-tracing`.
3. `kubectl exec ... pilot-agent request GET stats | grep tracing` — **отправляет ли** Envoy спаны.

По этим трём данным станет ясно, где разрыв: Jaeger не слушает OTLP, Telemetry не активировался, или Envoy не отправляет.

> погоди, может я не все настроил? я только применил три манифеста: jaeger(deployment, service, zipkin-service), telemetry, tracing и все. больше ничего не делал.
какие трейсы куда должны идти, если я никаких запросов не отправлял никуда?

Вы абсолютно правы — **если запросов не было, трейсов не будет**. Jaeger — это приёмник, он ничего не «генерирует» сам. Давайте разложу, что происходит.

## 🎯 Как работает трассировка — поток данных

```
Запрос → Envoy (Ingress) → создаёт span → отправляет в Jaeger → Jaeger хранит
   ↑
   │
БЕЗ запроса — нет span'а — нет трейса — Jaeger пуст
```

**Трейс — это не «настройка», а «событие»**. Jaeger показывает **что произошло**, а не «что настроено». Пока не сделали запрос — показывать нечего.

## 🔍 Что вы уже сделали — три уровня готовности

| Уровень | Что сделано | Работает? |
|---|---|---|
| **1. Jaeger запущен** | Deployment + Service | ✅ Слушает OTLP (4317), Zipkin (9411) |
| **2. Istio знает про Jaeger** | `IstioOperator` с `extensionProviders` | ⚠️ **Нужно переустановить Istio** |
| **3. Istio отправляет трейсы** | `Telemetry` API | ⚠️ **Нужно перезапустить Ingress Gateway** |

**Без шагов 2–3** — Istio **не отправляет** трейсы в Jaeger, даже если запросы идут.

## 🛠️ Что проверить — правильный порядок

### Шаг 1: Убедиться, что Istio **переустановился**

`istioctl install -f tracing.yaml -y` должен **переустановить** control plane. Проверьте:

```bash
# Istiod перезапустился?
kubectl rollout status deploy/istiod -n istio-system

# Провайдер в конфигурации?
kubectl get configmap istio -n istio-system -o yaml | grep -A5 "extensionProviders"
```

В `configmap istio` (в `data.mesh`) должно быть `extensionProviders` с `jaeger`. Если нет — `IstioOperator` **не применился**.

### Шаг 2: Перезапустить Ingress Gateway

Envoy подхватывает новую конфигурацию **только при рестарте**:

```bash
kubectl rollout restart deploy/istio-ingressgateway -n istio-system
kubectl rollout status deploy/istio-ingressgateway -n istio-system
```

### Шаг 3: Убедиться, что `Telemetry` **применился**

```bash
kubectl get telemetry -A -o yaml | grep -A5 "providers"
```

Должно быть `providers: [{name: jaeger}]` и `randomSamplingPercentage: 100.0`.

### Шаг 4: **Сделать запрос** — вот теперь появится трейс

```bash
kubectl exec -it deploy/tasks-service -c istio-proxy -- \
  curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \
  -H "Content-Type: application/json" \
  -d '{"title":"trace-test","description":"desc","completed":true}'
```

**Подождать 5–10 секунд** (Jaeger батчит).

### Шаг 5: Открыть UI Jaeger

```bash
kubectl port-forward -n istio-system svc/tracing 16686:80
```

→ `http://localhost:16686` → **Service** → `istio-ingressgateway` → **Find Traces**.

**Теперь** должны появиться трейсы.

## ⚠️ Важно: только Ingress Gateway — если этого достаточно

Для **первого** трейса хватит **только** Ingress Gateway. Он **сам** создаст span на каждый запрос. **Не нужно** добавлять трейсинг в `tasks-service` и `spring-cloud-gateway` **сразу** — они **не будут** отправлять трейсы без micrometer-tracing в `pom.xml`.

**Что увидите в Jaeger:**
- `istio-ingressgateway` — один span на запрос (длительность = время запроса через Envoy).

**Чтобы увидеть полную цепочку** (`istio → gateway → tasks-service → Kafka → users-service`) — нужно **добавить** `micrometer-tracing-bridge-otel` + `opentelemetry-exporter-otlp` в **каждый** сервис. Это **следующий** шаг после того, как **Ingress** начнёт отправлять трейсы.

## 💡 Что сказать на собеседовании

 «Jaeger — это **приёмник** трейсов, а не генератор. Чтобы увидеть трейс, нужно: (1) Jaeger запущен и слушает OTLP, (2) Istio сконфигурирован на отправку в Jaeger через `extensionProviders` и `Telemetry`, (3) Ingress Gateway перезапущен для применения конфига, (4) сделан реальный запрос — только тогда Envoy создаёт span и отправляет его. Без запроса — трейсов нет, это нормально.»

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| Без запросов будут трейсы? | ❌ **Нет.** Трейс = span = результат запроса |
| Вы всё настроили? | ⚠️ **Почти.** Нужно **переустановить Istio** + **перезапустить Ingress Gateway** |
| Что проверить первым? | `configmap istio` → `extensionProviders` есть? |
| Что сделать дальше? | Перезапустить Ingress → **сделать запрос** → открыть Jaeger UI |
| Полная цепочка (gateway→tasks-service)? | ⚠️ **Нужен** `micrometer-tracing` в **каждом** сервисе — **следующий** шаг |

**Пошагово:**
1. `kubectl get configmap istio -n istio-system -o yaml | grep -A5 extensionProviders` — применилось?
2. `kubectl rollout restart deploy/istio-ingressgateway -n istio-system` — перезапустить.
3. **`curl`** через Ingress — **создать** запрос.
4. **Подождать** 5–10 секунд.
5. **`port-forward svc/tracing 16686:80`** → UI → Find Traces.

Пришлите:
1. `kubectl get configmap istio -n istio-system -o yaml | grep -A10 extensionProviders` — **применился** ли провайдер.
2. `kubectl get telemetry -A` — **есть** ли `mesh-tracing`.
3. `kubectl logs -n istio-system deploy/jaeger --tail=30` — **слушает** ли OTLP.

По этим трём данным станет ясно, **дошла ли** конфигурация до Istio. После этого — **сделайте запрос** и **смотрите UI**.


> kubectl rollout status deploy/istiod -n istio-system
 deployment "istiod" successfully rolled out

> kubectl get configmap istio -n istio-system -o yaml | grep -A5 "extensionProviders"
extensionProviders:
    - name: jaeger
      opentelemetry:
        port: 4317
        service: tracing.monitoring.svc.cluster.local
    rootNamespace: istio-system

> kubectl rollout restart deploy/istio-ingressgateway -n istio-system
deployment.apps/istio-ingressgateway restarted

> kubectl rollout status deploy/istio-ingressgateway -n istio-system
deployment "istio-ingressgateway" successfully rolled out

> kubectl get telemetry -A -o yaml | grep -A5 "providers"
 - providers:
      - name: jaeger
      randomSamplingPercentage: 100

> kubectl exec -it deploy/tasks-service -c istio-proxy -- \
  curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \
  -H "Content-Type: application/json" \
  -d '{"title":"trace-test","description":"desc","completed":true}'

> 403, потому что не авторизованый запрос
вот урл получения токена
    http://keycloak.default/realms/loadtest/protocol/openid-connect/token
а вот secret XPHPJjP6VJhLGiqWWbsOxLzuDAOCnRn3

> kubectl port-forward -n istio-system svc/tracing 16686:80
открыл
в Service только jaeger-all-in-one

Отлично, вы почти всё сделали правильно — но есть **одна критическая ошибка** в конфиге, которая объясняет, почему в Jaeger UI **только `jaeger-all-in-one`**, а не `istio-ingressgateway`. Плюс — `403` из-за JWT, это отдельно.

## 🚨 Главная ошибка: неверный DNS в `extensionProviders`

Смотрите внимательно:

```yaml
extensionProviders:
  - name: jaeger
    opentelemetry:
      port: 4317
      service: tracing.monitoring.svc.cluster.local   # ← monitoring
```

**Но ваш Jaeger живёт в `istio-system`!** Проверьте:

```bash
kubectl get svc tracing -n istio-system
# tracing   ClusterIP   10.96.66.200   <none>   80/TCP,4317/TCP,4318/TCP,9411/TCP
```

**Service `tracing` в namespace `istio-system`**, а не `monitoring`. Значит, `tracing.monitoring.svc.cluster.local` **не резолвится** → Envoy **не может** достучаться до Jaeger → **не отправляет** трейсы → в UI **только сам Jaeger** (`jaeger-all-in-one` — это его внутренний сервис).

## 🛠️ Исправление 1: правильный DNS

В `tracing.yaml` (IstioOperator):

```yaml
extensionProviders:
  - name: jaeger
    opentelemetry:
      service: tracing.istio-system.svc.cluster.local   # ← istio-system, не monitoring
      port: 4317
```

Примените и перезапустите:

```bash
istioctl install -f tracing.yaml -y
kubectl rollout restart deploy/istio-ingressgateway -n istio-system
kubectl rollout status deploy/istio-ingressgateway -n istio-system
```

Проверьте:

```bash
kubectl get configmap istio -n istio-system -o yaml | grep -A3 extensionProviders
```

Должно быть `tracing.istio-system.svc.cluster.local`.

## 🎯 Исправление 2: получить JWT для curl

Ваш `curl` вернул `403` — **правильно**, `AuthorizationPolicy` требует токен. Получите его из Keycloak:

```bash
# Получить токен
TOKEN=$(curl -s -X POST http://keycloak.default/realms/loadtest/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=k6-client" \
  -d "client_secret=XPHPJjP6VJhLGiqWWbsOxLzuDAOCnRn3" \
  | jq -r '.access_token')

echo "Token length: ${#TOKEN}"

# Проверить через port-forward (Keycloak живёт в default namespace)
kubectl port-forward -n default svc/keycloak 8081:80 &
```

**Важно:** `keycloak.default` — это внутреннее DNS-имя, **не резолвится с хоста**. Используйте `port-forward` или `kubectl exec` изнутри пода.

**Изнутри пода** (через `kubectl exec` — там DNS работает):

```bash
# Зайти в под с istio-proxy
kubectl exec -it deploy/tasks-service -c istio-proxy -- sh

# Внутри пода:
TOKEN=$(curl -s -X POST http://keycloak.default/realms/loadtest/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials" \
  -d "client_id=k6-client" \
  -d "client_secret=XPHPJjP6VJhLGiqWWbsOxLzuDAOCnRn3" \
  | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p')

curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"title":"trace-test","description":"desc","completed":true}'
```

**Ожидаемо:** `201`.

## 📊 Что делать после исправления

### Шаг 1: Применить исправленный `tracing.yaml`

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    enableTracing: true
    extensionProviders:
      - name: jaeger
        opentelemetry:
          service: tracing.istio-system.svc.cluster.local
          port: 4317
```

```bash
istioctl install -f tracing.yaml -y
kubectl rollout restart deploy/istio-ingressgateway -n istio-system
kubectl rollout status deploy/istio-ingressgateway -n istio-system
```

### Шаг 2: Проверить, что Envoy **знает** про Jaeger

```bash
kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \
  pilot-agent request GET stats | grep -i "tracing\|otel"
```

Ищите `tracing.opentelemetry.spans_sent`. Если **0** — Envoy **не отправляет**. Если **растёт** после запроса — работает.

### Шаг 3: Сделать авторизованный запрос (изнутри пода)

См. выше — получить токен + `curl` с `Authorization: Bearer`.

### Шаг 4: Подождать 10–15 секунд

Jaeger **батчит** спаны (отправка раз в **5 секунд** или по размеру). Не открывайте UI **сразу** после запроса.

### Шаг 5: Открыть UI Jaeger

```bash
kubectl port-forward -n istio-system svc/tracing 16686:80
# → http://localhost:16686
```

**Service** → должен появиться `istio-ingressgateway`. **Find Traces** → 1 трейс с вашим запросом.

## 🔍 Если `istio-ingressgateway` **не появился** — 3 проверки

### 1. Логи Jaeger — **принимает** ли OTLP?

```bash
kubectl logs -n istio-system deploy/jaeger --tail=50 | grep -i "otlp\|collector\|error"
```

Ищите:
- `Starting OTLP receiver` — ✅ слушает.
- `failed to start` — ❌ проблема.
- **Ничего** — Jaeger **не получает** OTLP.

### 2. `spans_sent` в Envoy — **растёт**?

```bash
# До запроса
kubectl exec ... -c istio-proxy -- pilot-agent request GET stats | grep spans_sent

# Запрос (изнутри пода, с токеном)

# После запроса
kubectl exec ... -c istio-proxy -- pilot-agent request GET stats | grep spans_sent
```

- **Растёт** → Envoy **отправляет** → проблема в Jaeger.
- **Не растёт** → Envoy **не отправляет** → проблема в конфиге Istio.

### 3. `Telemetry` — правильный ли namespace?

```bash
kubectl get telemetry -A
```

Должно быть `istio-system mesh-tracing`. Если в **другом** — **пересоздайте** в `istio-system`.

## 💡 Что сказать на собеседовании

 «При настройке distributed tracing я столкнулся с двумя проблемами: (1) в `extensionProviders` указал неверный namespace — `tracing.monitoring` вместо `tracing.istio-system`, поэтому Envoy не мог достучаться до Jaeger и не отправлял трейсы; (2) curl без JWT возвращал 403 из-за `AuthorizationPolicy`. После исправления DNS и получения токена из Keycloak через `client_credentials` flow — трейсы появились в Jaeger UI. Урок: в distributed tracing **каждый** компонент (Jaeger, Istio, сервисы) должен быть согласован по DNS/портам, иначе трейсы **молча теряются** — Jaeger не пишет в лог "я не получил", он просто **пуст**.»

## 💎 Итог

| Проблема | Причина | Решение |
|---|---|---|
| В UI **только** `jaeger-all-in-one` | `extensionProviders` → `monitoring`, а Jaeger → `istio-system` | Исправить на `tracing.istio-system.svc.cluster.local` |
| `403` на curl | `AuthorizationPolicy` требует JWT | Получить токен из Keycloak, `Authorization: Bearer` |
| Не видно `istio-ingressgateway` | Envoy **не может** достучаться до Jaeger | Исправить DNS → перезапустить Ingress → 10–15 сек → UI |

**Пошагово:**
1. **Исправить** `tracing.yaml` → `tracing.istio-system.svc.cluster.local`.
2. **`istioctl install -f tracing.yaml -y`** + **`kubectl rollout restart deploy/istio-ingressgateway`**.
3. **Проверить** `configmap istio` → правильный DNS.
4. **Изнутри пода** — получить токен + `curl` с `Bearer`.
5. **Подождать** 10–15 секунд.
6. **UI Jaeger** → `istio-ingressgateway` → Find Traces.

Пришлите после исправления:
1. `kubectl get configmap istio -n istio-system -o yaml | grep -A3 extensionProviders`
2. `kubectl exec ... pilot-agent request GET stats | grep spans_sent` (до/после запроса)
3. `kubectl logs -n istio-system deploy/jaeger --tail=30`

По этим данным — точно скажу, **работает** ли OTLP-канал или нет.


> istioctl install -f tracing.yaml -y
 готово

> kubectl rollout restart deploy/istio-ingressgateway -n istio-system
deployment.apps/istio-ingressgateway restarted

> kubectl rollout status deploy/istio-ingressgateway -n istio-system
deployment "istio-ingressgateway" successfully rolled out

> kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \
  pilot-agent request GET stats | grep -i "tracing\|otel"
ничего

> запрос изнутри получился и вернулся статус 201

> kubectl port-forward -n istio-system svc/tracing 16686:80
в jaeger поялвилось 5 сервисов

> istio-ingresgateway.istio-system
jaeger-all-in-one
ratelimit.default
sprring-cloud-gateway.default
tasks-service.default

**Поздравляю — distributed tracing работает!** В Jaeger появились **5 сервисов**, включая `istio-ingressgateway`, `spring-cloud-gateway`, `tasks-service`, `ratelimit` и сам Jaeger. Это значит, что Istio **отправляет** трейсы, и sidecar'ы автоматически трассируют **все HTTP-хопы**.

## ✅ Что вы видите — расшифровка

| Сервис в Jaeger | Откуда взялся | Что трассирует |
|---|---|---|
| **istio-ingressgateway** | Envoy Ingress | Входной запрос |
| **spring-cloud-gateway** | Sidecar Envoy | HTTP от Ingress до Gateway |
| **tasks-service** | Sidecar Envoy | HTTP от Gateway до tasks-service |
| **ratelimit** | Sidecar/Envoy Filter | gRPC-вызов к ratelimit |
| **jaeger-all-in-one** | Сам Jaeger | Внутренние операции |

**Важно:** sidecar'ы трассируют **только HTTP/gRPC** между сервисами. `tasks-service` **не отправляет** собственные спаны (нет `micrometer-tracing` в `pom.xml`), но **sidecar** создаёт спан на **входящий** HTTP-запрос. Поэтому `tasks-service` **виден** в Jaeger — но только как «HTTP endpoint», без внутренних операций (DB, Kafka).

## 🔍 Как посмотреть трейс — пошагово

1. **`kubectl port-forward -n istio-system svc/tracing 16686:80`** (если ещё не открыт).
2. **UI** → `http://localhost:16686`.
3. **Service** → `istio-ingressgateway.istio-system`.
4. **Find Traces** → выберите последний трейс.

**Что увидите:** граф из **4–5 спанов** — `istio-ingressgateway → spring-cloud-gateway → tasks-service` (и `ratelimit`, если сработал). **Длительность** каждого спана — **время** на этом хопе.

**Кликните** на спан `tasks-service` → увидите **детали** (HTTP method, status, headers).

## 🎯 Чего **не хватает** для полной цепочки

Сейчас трейс **обрывается** на `tasks-service`. **Нет**:
- **Внутренних** операций `tasks-service` (`save в PG`, `send в Kafka`).
- **Продолжения** через Kafka → `users-service` (consumer).

**Чтобы это появилось** — нужно **добавить** `micrometer-tracing` в **сами приложения**:

### В `tasks-service` (producer)

**`pom.xml`:**
```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

**`application.yaml`:**
```yaml
management:
  tracing:
    sampling:
      probability: 1.0
  otlp:
    tracing:
      endpoint: http://tracing.istio-system.svc.cluster.local:4317

spring:
  kafka:
    template:
      observation-enabled: true   # ← чтобы traceId попал в Kafka headers
```

**Пересобрать** → **перезапустить**. Теперь `tasks-service` **сам** создаст спаны: `save`, `kafka.send`. И **встроит** `traceparent` в **заголовки Kafka-сообщения**.

### В `users-service` (consumer) — **новый сервис**

**Тот же** `pom.xml` + `application.yaml` (с `spring.kafka.listener.observation-enabled: true`).

**`@KafkaListener`**:
```java
@KafkaListener(topics = "tasks-events", groupId = "task-processor")
public void consume(TaskEvent event) {
    log.info("Received: {}", event);   // traceId будет в MDC
}
```

**`users-service`** прочитает `traceparent` из Kafka headers → **продолжит** трейс → в Jaeger появится **спан `users-service`**, связанный с `tasks-service`.

## 📊 Что вы получите после добавления

```
k6 → istio-ingressgateway → spring-cloud-gateway → tasks-service
                                                       ├─ save(PG)     [span]
                                                       └─ kafka.send   [span]
                                                              ↓
                                                          Kafka
                                                              ↓
                                                       users-service   [span]
                                                          └─ process   [span]
```

**В Jaeger** — **единый** трейс с **8–10 спанами**. Вы увидите **точно**:
- **Сколько** `tasks-service` тратит на `save` (например, 3ms).
- **Сколько** на `kafka.send` (например, 1ms).
- **Сколько** `users-service` ждёт (consumer lag — **если** в спане видно `kafka.consume`).
- **Сколько** на `process` (например, 50ms).

**Это и есть distributed tracing** — **реальная** картина асинхронной цепочки.

## ⚠️ Про `pilot-agent request GET stats | grep tracing`

Команда **ничего не показала** — потому что:
1. `pilot-agent` **не поддерживает** `GET stats` (это `curl localhost:15000/stats`).
2. Или в вашей версии `pilot-agent` статистика называется иначе.

**Но это не важно** — **трейсы есть в Jaeger**, значит, Envoy **отправляет**. Проверять `stats` **не нужно** — UI Jaeger **доказал** работу.

## 💡 Что сказать на собеседовании

 «Я настроил distributed tracing через Istio + Jaeger. Sidecar'ы Envoy автоматически трассируют **все HTTP-хопы** между сервисами — в Jaeger появились `istio-ingressgateway`, `spring-cloud-gateway`, `tasks-service`, `ratelimit`. Для **внутренних** операций (`save в PG`, `send в Kafka`) и **продолжения** через Kafka в `users-service` я добавил `micrometer-tracing-bridge-otel` в приложения. Это дало **полную** цепочку: HTTP-хопы от Envoy + бизнес-операции от Micrometer + **propagation** через Kafka headers. Урок: Istio sidecar трассирует **только** сетевые вызовы, а для **внутренней** логики и **асинхронных** цепочек нужна **инструментация приложений**.»

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| Трейсы работают? | ✅ **Да.** 5 сервисов в Jaeger |
| `pilot-agent stats` пусто? | ⚠️ **Норма** — `pilot-agent` не поддерживает `stats`, но **не важно** — UI доказал |
| Полная цепочка? | ⚠️ **Нет.** Только HTTP-хопы, без внутренних операций и Kafka |
| Что добавить? | `micrometer-tracing` + `opentelemetry-exporter-otlp` в **оба** сервиса |
| Зачем `observation-enabled`? | Чтобы `traceId` попал в **Kafka headers** |
| Что увидите после? | **8–10 спанов** — save, kafka.send, users-service, process |

**Пошагово:**
1. **Откройте UI** → `http://localhost:16686` → `istio-ingressgateway` → Find Traces → **посмотрите** трейс.
2. **Добавьте** `micrometer-tracing` в `tasks-service` → пересоберите.
3. **Создайте** `users-service` (consumer) с `@KafkaListener` + tracing.
4. **Настройте** `spring.kafka.template.observation-enabled` (producer) и `spring.kafka.listener.observation-enabled` (consumer).
5. **Сделайте запрос** → в Jaeger появится **полная** цепочка.

Пришлите **скриншот** (или описание) трейса из Jaeger — увидим, **какие** спаны есть, и **чего** не хватает. После добавления `micrometer-tracing` в `tasks-service` — **продолжим** к `users-service`. Вы **близко** к полной картине! 🎯