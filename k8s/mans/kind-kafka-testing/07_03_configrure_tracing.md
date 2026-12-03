> а в jaeger я наверное должен видеть цепочку сообщения от istio-ingresgateway до consumer (users-service)? сейчас только до продюсера - tasks-service. в сообщение trace-id добавляется автоматически? а в кафке теряется?

Да, вы всё поняли правильно. В Jaeger должна быть **единая цепочка** от `istio-ingressgateway` до `users-service`, но сейчас она обрывается на `tasks-service`. Причина в том, что **Istio (Envoy) не умеет трассировать бинарный протокол Kafka**. Он отвечает только за HTTP/gRPC. Заголовок `traceparent` не теряется в Kafka, его просто **некому создать** на стороне продюсера и **некому прочитать** на стороне консьюмера, если в приложениях не включён специальный режим.

### 🎯 Кто на самом деле отвечает за трассировку Kafka

Трассировку асинхронной части (Kafka) выполняет **не Istio**, а **Micrometer Tracing** внутри ваших приложений (`tasks-service` и `users-service`).

*   **Продюсер (`tasks-service`)**: Когда `observation-enabled` включён, Micrometer **автоматически** добавляет заголовок `traceparent` в **заголовки Kafka-сообщения** (не в тело, а в метаданные).
*   **Консьюмер (`users-service`)**: Когда `observation-enabled` включён, Spring Kafka **читает** `traceparent` из заголовков сообщения и **продолжает** трейс, создавая дочерний спан.

### 🛠️ Что нужно проверить и исправить

Проблема почти наверняка в том, что в одном из сервисов не включён `observation-enabled`.

**Шаг 1: Проверьте `tasks-service` (Продюсер)**
В `config-repo/tasks-service.yaml` (или `application.yaml`) должно быть:
```yaml
spring:
  kafka:
    template:
      observation-enabled: true   # ← Создаёт спан kafka.send и кладёт traceparent в headers
```

**Шаг 2: Проверьте `users-service` (Консьюмер)**
В `config-repo/users-service.yaml` (или `application.yaml`) должно быть:
```yaml
spring:
  kafka:
    listener:
      observation-enabled: true   # ← Читает traceparent из headers и продолжает трейс
```

**Шаг 3: Перезапустите оба сервиса**
```bash
kubectl rollout restart deploy/tasks-service
kubectl rollout restart deploy/users-service
```

### 🔍 Как убедиться, что заголовок передаётся

Вы можете заглянуть «внутрь» Kafka-сообщения, чтобы увидеть заголовки, которые туда положил продюсер.

1.  Подключитесь к поду Kafka.
2.  Используйте консольный консьюмер, чтобы прочитать сообщение вместе с заголовками:
    ```bash
    kubectl exec -it deploy/kafka-deployment -- \
      kafka-console-consumer.sh --bootstrap-server localhost:9092 \
      --topic tasks-events --from-beginning --max-messages 1 \
      --property print.headers=true
    ```
    Если в выводе вы увидите что-то вроде `traceparent:00-...`, значит, `tasks-service` **уже передаёт** контекст. Если заголовка нет — проблема в настройке продюсера.

### 💡 Итог

| Вопрос | Ответ |
| :--- | :--- |
| Должна ли быть цепочка в Jaeger? | ✅ **Да**, от Ingress до `users-service` |
| Добавляется ли `trace-id` автоматически? | ✅ **Да**, но только если включён `observation-enabled` |
| Теряется ли он в Kafka? | ❌ **Нет**, он передаётся в заголовках сообщения |
| Кто отвечает за трассировку Kafka? | **Micrometer Tracing** в приложениях, **не** Istio |
| Что проверить? | `spring.kafka.template.observation-enabled: true` (продюсер) и `spring.kafka.listener.observation-enabled: true` (консьюмер) |

После включения `observation-enabled` в обоих сервисах и перезапуска, сделайте новый запрос. В Jaeger должна появиться **полная цепочка** спанов, включая `kafka.send` и `kafka.consume`.

> observation включен в обоих сервисах.
а в кафку не удалось зайти
kubectl exec -it deploy/kafka-deployment -- \
  kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic tasks-events --from-beginning --max-messages 1 \
  --property print.headers=true
error: Internal error occurred: Internal error occurred: error executing command in container: failed to exec in container: failed to start exec "ce16f6ded08b92a42b8b624785973b22060ac319a6cdcf9e44bd5afb7de0724b": OCI runtime exec failed: exec failed: unable to start container process: exec: "kafka-console-consumer.sh": executable file not found in $PATH

Проблема с `kafka-console-consumer.sh` — не в Kafka, а в образе `confluentinc/cp-kafka`. В нём скрипты называются **без расширения `.sh`** и лежат в `/usr/bin/` (уже в `PATH`). Правильная команда:

```bash
kubectl exec -it deploy/kafka-deployment -- \
  kafka-console-consumer --bootstrap-server localhost:9092 \
  --topic tasks-events --from-beginning --max-messages 1 \
  --property print.headers=true
```

Если и это не сработает, можно обратиться по полному пути: `/usr/bin/kafka-console-consumer` или `/usr/share/kafka/bin/kafka-console-consumer.sh`.

## 🎯 Почему в Jaeger только до продюсера

Раз `observation-enabled` включён в обоих сервисах, но цепочка в Jaeger обрывается на `tasks-service`, есть **три вероятные причины**:

1. **`tasks-service` не добавляет `traceparent` в заголовки Kafka-сообщения.** Убедитесь, что в `config-repo/tasks-service.yaml` (или `application.yaml`) есть именно `spring.kafka.template.observation-enabled: true` (а не только `listener`). Без этого Micrometer не создаст спан `kafka.send` и не внедрит контекст.

2. **`users-service` не извлекает контекст из заголовков.** Проверьте, что в `config-repo/users-service.yaml` есть `spring.kafka.listener.observation-enabled: true`. Если стоит только `template`, consumer не продолжит трейс.

3. **Контекст передаётся, но `users-service` не отправляет спаны в Jaeger.** Убедитесь, что в `users-service` настроен `management.otlp.tracing.endpoint` (тот же, что у `tasks-service`), и `management.tracing.sampling.probability` не равен `0`.

## 🛠️ Как проверить без `kafka-console-consumer`

### Способ 1: Логи `users-service` (самый простой)

Включите DEBUG для Spring Kafka в `config-repo/users-service.yaml`:

```yaml
logging:
  level:
    org.springframework.kafka: DEBUG
```

После перезапуска в логах появятся строки с заголовками входящих записей. Ищите `traceparent` — если он есть, значит, `tasks-service` его передаёт.

### Способ 2: Логи `tasks-service` (producer)

Включите DEBUG для `org.springframework.kafka` в `tasks-service`. При отправке сообщения Spring Kafka может логировать заголовки (зависит от версии). Ищите `traceparent` в логах.

### Способ 3: Временный consumer в отдельном поде

Запустите `kafka-console-consumer` в **отдельном** поде (не в поде Kafka), чтобы не зависеть от образа Kafka:

```bash
kubectl run kafka-consumer --rm -it --restart=Never \
  --image=confluentinc/cp-kafka:latest \
  -- kafka-console-consumer --bootstrap-server kafka-service:9092 \
  --topic tasks-events --from-beginning --max-messages 1 \
  --property print.headers=true
```

Этот под использует тот же образ, но запускается отдельно, и команда точно доступна.

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| Почему `kafka-console-consumer.sh` не найден? | В Confluent образе скрипты **без `.sh`** и в `PATH` |
| Как проверить заголовки? | `kafka-console-consumer ... --property print.headers=true` |
| Почему цепочка обрывается? | Проверьте `template.observation-enabled` (producer) и `listener.observation-enabled` (consumer) |
| Как проверить без Kafka CLI? | Включить DEBUG для `org.springframework.kafka` и искать `traceparent` в логах |

После проверки заголовков и исправления настроек сделайте новый запрос — в Jaeger должна появиться полная цепочка от `istio-ingressgateway` до `users-service`.

> теперь так. как будто бы никаких trace-id
kubectl exec -it deploy/kafka-deployment -- \
  kafka-console-consumer --bootstrap-server localhost:9092 \
  --topic tasks-events --from-beginning --max-messages 1 \
  --property print.headers=true
Option --property is deprecated and will be removed in a future version. Use --formatter-property instead.
The consumer rebalance protocol (KIP-848) is production-ready! Set group.protocol=consumer to try it out. See https://kafka.apache.org/documentation/#consumer_rebalance_protocol
__TypeId__:dev.folomkin.tasks.event.TaskEvent	{"taskId":279497,"title":"trace-testdsds","userId":"USER abc123","status":"CREATED"}
Processed a total of 1 messages

**Точный диагноз:** в заголовках Kafka-сообщения есть только `__TypeId__`, но **нет `traceparent`**. Значит, `tasks-service` **не добавляет** контекст трассировки при отправке. `users-service` тут ни при чём — ему нечего читать.

## 🎯 Почему продюсер не добавляет `traceparent`

`observation-enabled: true` — **необходимое**, но **не достаточное** условие. Три возможные причины:

### Причина 1: `management.tracing.enabled` = false или sampling = 0

Проверьте в `config-repo/tasks-service.yaml` (или `application.yaml`):

```yaml
management:
  tracing:
    enabled: true          # ← по умолчанию true, но проверьте
    sampling:
      probability: 1.0     # ← если 0 — спаны не создаются, traceparent не добавляется
```

**Если sampling = 0** — спан **не создаётся**, `traceparent` **не генерируется**, даже при `observation-enabled: true`.

### Причина 2: `KafkaTemplate` — **кастомный бин**, не автоконфигурируемый

Если вы **где-то** создаёте `KafkaTemplate` **вручную**:

```java
@Bean
public KafkaTemplate<String, TaskEvent> kafkaTemplate() {
    return new KafkaTemplate<>(producerFactory());   // ← обходит автоконфигурацию
}
```

— `observation-enabled` **игнорируется**, потому что **автоконфигурация** Spring Boot **не участвует**. Проверьте:

```bash
grep -rn "KafkaTemplate" tasks-service/src/main/java/ | grep -i "@Bean"
```

**Если есть кастомный бин** — добавьте `setObservationRegistry`:

```java
@Bean
public KafkaTemplate<String, TaskEvent> kafkaTemplate(
        ProducerFactory<String, TaskEvent> pf,
        ObservationRegistry registry) {
    KafkaTemplate<String, TaskEvent> template = new KafkaTemplate<>(pf);
    template.setObservationRegistry(registry);   // ← вручную
    return template;
}
```

Или **удалите** кастомный бин — пусть Spring Boot сам создаст с observation.

### Причина 3: `micrometer-tracing-bridge-otel` — **нет** в classpath

Проверьте `pom.xml` `tasks-service`:

```bash
kubectl exec deploy/tasks-service -c tasks-service -- \
  ls /app/BOOT-INF/lib/ | grep -E "micrometer-tracing|opentelemetry"
```

**Должны** быть:
- `micrometer-tracing-bridge-otel-*.jar`
- `opentelemetry-exporter-otlp-*.jar`

**Если нет** — `observation-enabled` **работает** (создаёт `Observation`), но **без** `TracingObservationHandler` — **никакого** `traceparent` не генерируется.

## 🛠️ Как проверить **точно**, что не так

### Шаг 1: Проверить, что `observation-enabled` **реально** применился

```bash
kubectl logs deploy/tasks-service | grep -i "observation-enabled\|observationEnabled"
```

Или через `actuator/env`:

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o "spring.kafka.template.observation-enabled[^,]*"
```

**Ожидаемо:** `true`.

### Шаг 2: Проверить, что спан **создаётся** при отправке

Включите **DEBUG** для Micrometer tracing в `config-repo/tasks-service.yaml`:

```yaml
logging:
  level:
    io.micrometer.tracing: DEBUG
    org.springframework.kafka: DEBUG
```

Перезапустите → сделайте запрос → в логах **ищите**:

```
- Creating new span 'kafka.send'
- Starting scope for span: 'kafka.send'
```

**Если `kafka.send` есть** — спан **создаётся**, но **не** попадает в заголовки (проблема в `KafkaTemplate`).
**Если нет** — **`observation-enabled` не работает** (проблема в конфиге / classpath).

### Шаг 3: Проверить classpath

```bash
kubectl exec deploy/tasks-service -c tasks-service -- \
  ls /app/BOOT-INF/lib/ | grep -E "micrometer-tracing|opentelemetry"
```

**Если пусто** — **добавьте** в `pom.xml`:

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

Пересоберите → `kind load docker-image` → `rollout restart`.

## 🎯 Что **точно** сделать **сейчас**

### 1. Добавить DEBUG-логирование (5 минут)

```yaml
# config-repo/tasks-service.yaml
logging:
  level:
    io.micrometer.tracing: DEBUG
    org.springframework.kafka: DEBUG
```

`git push` → `kubectl rollout restart deploy/tasks-service` → **сделать запрос** → **посмотреть** логи:

```bash
kubectl logs deploy/tasks-service | grep -iE "span|kafka.send|observation"
```

### 2. Проверить `pom.xml` — **есть ли** `micrometer-tracing-bridge-otel`

```bash
grep -A2 "micrometer-tracing\|opentelemetry-exporter-otlp" tasks-service/pom.xml
```

### 3. Проверить **нет ли кастомного** `KafkaTemplate`

```bash
grep -rn "@Bean.*KafkaTemplate\|new KafkaTemplate" tasks-service/src/
```

**Пришлите** результат этих трёх проверок — **точно** скажу, **какая** из причин:

| Симптом | Причина | Решение |
|---|---|---|
| `kafka.send` **есть** в логах, но `traceparent` **нет** | Кастомный `KafkaTemplate` | Добавить `setObservationRegistry` |
| `kafka.send` **нет** в логах | `sampling = 0` или `observation-enabled` не применился | Проверить `management.tracing` |
| `ClassNotFoundException` в classpath | Нет `micrometer-tracing-bridge-otel` | Добавить в `pom.xml` |

## 💡 Что сказать на собеседовании

 «При настройке distributed tracing через Kafka я обнаружил, что producer **не** добавляет `traceparent` в заголовки — в `kafka-console-consumer` виден только `__TypeId__`. **Причина** — `observation-enabled: true` **недостаточно**: нужен `management.tracing.sampling.probability > 0` (иначе спан **не создаётся**) + `micrometer-tracing-bridge-otel` в classpath (иначе нет `TracingObservationHandler`) + **автоконфигурируемый** `KafkaTemplate` (кастомный бин **обходит** observation). **Диагностика** — DEBUG-логи `io.micrometer.tracing`: если `kafka.send` **не появляется** — проблема в sampling/classpath; если **появляется**, но заголовка нет — кастомный `KafkaTemplate`. **Урок:** `observation-enabled` — **только флаг**; без **полной** цепочки (Registry → Handler → Template) он **ничего не делает**.»

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| `traceparent` **есть**? | ❌ **Нет**, только `__TypeId__` |
| Кто **должен** добавить? | `tasks-service` (producer) |
| `observation-enabled: true` **достаточно**? | ❌ **Нет** — нужны **все** три условия |
| Что **проверить** первым? | `management.tracing.sampling.probability` + DEBUG-логи |
| Что **добавить** в логи? | `io.micrometer.tracing: DEBUG` |
| Как **проверить** classpath? | `ls /app/BOOT-INF/lib/ \| grep micrometer-tracing` |

**Пошагово:**
1. **`config-repo/tasks-service.yaml`** — `management.tracing.sampling.probability: 1.0` + `logging.level.io.micrometer.tracing: DEBUG`.
2. **`git push`** → **`rollout restart deploy/tasks-service`**.
3. **Запрос** → **`kubectl logs deploy/tasks-service | grep -i "kafka.send"`**.
4. **Если `kafka.send` есть** — проверить **нет ли** кастомного `KafkaTemplate`.
5. **Если нет** — проверить **classpath** (`micrometer-tracing-bridge-otel`).

Пришлите три вещи:
1. `kubectl logs deploy/tasks-service | grep -iE "kafka.send|span"` **после** запроса.
2. `grep -A2 "micrometer-tracing" tasks-service/pom.xml`.
3. `grep -rn "@Bean.*KafkaTemplate" tasks-service/src/`.

По ним — **точно** скажу, **что** чинить. После исправления — `traceparent` **появится** в заголовках, и в Jaeger будет **полная** цепочка до `users-service`. 🎯



> 1. Добавил - в логах только сообщение о создании сообщения
 Сообщение успешно доставлено в топик tasks-events partition 2 offset 0
Hibernate: insert into tasks (completed,description,title) values (?,?,?)
> 2. kubectl logs deploy/tasks-service | grep -iE "span|kafka.send|observation"
пусто
> 3. grep -A2 "micrometer-tracing\|opentelemetry-exporter-otlp" tasks-service/pom.xml
где это запустить надо? в какой папке?
еще 
kubectl exec deploy/tasks-service -c tasks-service -- \
  ls /app/BOOT-INF/lib/ | grep -E "micrometer-tracing|opentelemetry"
ls: cannot access '/app/BOOT-INF/lib/': No such file or directory
command terminated with exit code 2


Разберём оба вопроса — они простые, но важные.

## 📁 Вопрос 1: Где запускать `grep` по `pom.xml`

**На вашем Mac**, в папке проекта `tasks-service`. `pom.xml` — **локальный файл**, не в кластере:

```bash
cd ~/Devs/code/cources/microservices-cource/sb-k8s-java/todos/tasks-service
grep -A2 "micrometer-tracing\|opentelemetry-exporter-otlp" pom.xml
```

**Что увидите:**
- **Строки** с `micrometer-tracing-bridge-otel` и `opentelemetry-exporter-otlp` → ✅ **зависимости есть**.
- **Пусто** → ❌ **зависимостей нет** → **добавьте** в `pom.xml`.

## 📁 Вопрос 2: Где **реально** лежат JAR-ы в контейнере

`/app/BOOT-INF/lib/` **не существует** — это **старый** путь для **Spring Boot 2.x** "fat jar". В **Spring Boot 3.x / 4.x** — **layered jar** с **другой** структурой.

**Найдите реальный путь:**

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  find / -name "micrometer-tracing*.jar" -o -name "opentelemetry-exporter-otlp*.jar" 2>/dev/null
'
```

**Или проще — спросите у `java`:**

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  find / -name "*.jar" 2>/dev/null | grep -E "micrometer-tracing|opentelemetry" | head -5
'
```

**Типичные** пути для Spring Boot 3+:
- `/app/lib/` (если `WORKDIR /app`)
- `/deployments/lib/` (для OpenShift)
- `/workspace/BOOT-INF/lib/` (если Dockerfile копирует в `workspace`)
- `/app/BOOT-INF/lib/` (только для **fat jar**)

## 🎯 **Главная** проблема: `kafka.send` **не создаётся**

Логи `kafka.send` **пусты** — это **ключ**. Три причины **по порядку**:

### Причина A: `sampling.probability` = 0 (или не задан)

Проверьте **в работающем поде**:

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o "management.tracing.sampling.probability[^,]*"
```

**Если `0`** — **спаны не создаются**, `traceparent` **не генерируется**. **Даже** при `observation-enabled: true`.

**В `config-repo/tasks-service.yaml`:**

```yaml
management:
  tracing:
    enabled: true
    sampling:
      probability: 1.0
```

### Причина B: `micrometer-tracing-bridge-otel` **отсутствует** в classpath

**Даже** с `observation-enabled: true` и `sampling: 1.0` — **без** `TracingObservationHandler` (из `micrometer-tracing`) **ничего** не создаётся.

**Проверьте на Mac:**

```bash
cd tasks-service
grep -E "micrometer-tracing-bridge-otel|opentelemetry-exporter-otlp" pom.xml
```

**Если пусто** — **добавьте**:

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

**Пересоберите** → `kind load` → `rollout restart`.

### Причина C: `logging.level.io.micrometer.tracing` **не применился**

Вы **добавили** `io.micrometer.tracing: DEBUG`, но **логи пусты** — **значит**, **logger** **не создаётся** (нет `micrometer-tracing` в classpath) или **уровень** **не применился** (конфиг **не в** `config-repo`).

**Проверьте:**

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o "logging.level.io.micrometer.tracing[^,]*"
```

**Если пусто** — конфиг **не попал** в под. **Проверьте**:
- В **`config-repo/tasks-service.yaml`** — есть `logging.level.io.micrometer.tracing: DEBUG`.
- **`git push`** → **`kubectl rollout restart deploy/tasks-service`**.
- **`kubectl logs`** — **логи** **появились**?

## 🛠️ **Пошаговый план** — что делать **сейчас**

### Шаг 1: **Локально** — проверить `pom.xml`

```bash
cd ~/Devs/code/cources/microservices-cource/sb-k8s-java/todos/tasks-service
grep -E "micrometer-tracing|opentelemetry" pom.xml
```

**Пришлите** вывод — **есть** ли зависимости.

### Шаг 2: **Локально** — найти реальный путь JAR-ов **в образе**

```bash
docker run --rm myorg/tasks-service:1.0 sh -c '
  find / -name "micrometer-tracing*.jar" 2>/dev/null | head -3
'
```

**Или** через под:

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  find / -name "micrometer-tracing*.jar" 2>/dev/null
'
```

### Шаг 3: Проверить `sampling.probability`

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o "management.tracing.sampling.probability[^,]*"
```

### Шаг 4: Проверить `logging.level.io.micrometer.tracing`

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o "logging.level.io.micrometer.tracing[^,]*"
```

## 💡 Что сказать на собеседовании

 «При настройке Kafka-tracing я обнаружил, что `observation-enabled: true` **не создаёт** `kafka.send` спан. **Причина** — цепочка **должна** быть **полной**: (1) `micrometer-tracing-bridge-otel` в classpath → даёт `TracingObservationHandler`; (2) `management.tracing.sampling.probability > 0` → включает создание спанов; (3) `spring.kafka.template.observation-enabled: true` → активирует observation в `KafkaTemplate`. **Если** **любое** звено **отсутствует** — `kafka.send` **не появляется**, `traceparent` **не добавляется**. **Диагностика:** `actuator/env` + DEBUG-логи `io.micrometer.tracing`. **Урок:** `observation-enabled` — **только флаг**; без `TracingObservationHandler` и `sampling` он **ничего не делает**.»

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| Где запускать `grep` по `pom.xml`? | **На Mac** в папке `tasks-service` |
| Где JAR-ы в контейнере? | **`find / -name "micrometer-tracing*.jar"`** — реальный путь |
| Почему `kafka.send` **нет**? | **Неполная** цепочка: sampling / classpath / observation |
| Что **проверить** первым? | `pom.xml` (зависимости) + `sampling.probability` |
| Как **проверить** в поде? | `actuator/env` **или** DEBUG-логи |

**Пошагово:**
1. **`cd tasks-service && grep -E "micrometer-tracing|opentelemetry" pom.xml`** — **есть**?
2. **`kubectl exec ... find / -name "micrometer-tracing*.jar"`** — **где** JAR?
3. **`kubectl exec ... curl localhost:8091/actuator/env | grep sampling`** — **какое** значение?
4. **Пришлите** три вывода — **точно** скажу, **что** чинить.

Пришлите **три** вывода этих команд — и я **точно** определю, **какое** звено **отсутствует**: `sampling`, `classpath` или `observation`. После исправления — `kafka.send` **появится**, `traceparent` **будет** в заголовках, и в Jaeger **полная** цепочка до `users-service`. 🎯


> 1. grep -E "micrometer-tracing|opentelemetry" pom.xml
<artifactId>micrometer-tracing-bridge-otel</artifactId>
            <groupId>io.opentelemetry</groupId>
            <artifactId>opentelemetry-exporter-otlp</artifactId>

> 2. docker run --rm myorg/tasks-service:1.0 sh -c '
  find / -name "micrometer-tracing*.jar" 2>/dev/null | head -3
'
> в логах куча ошибок:
Application run failed
org.springframework.cloud.config.client.ConfigClientFailFastException: Could not locate PropertySource and the resource is not optional, failing

	at org.springframework.web.client.RestTemplate.doExecute(RestTemplate.java:760)

> common frames omitted
Caused by: java.net.UnknownHostException: config-server
	at java.base/sun.nio.ch.NioSocketImpl.connect(Unknown Source)
	at java.base/java.net.Socket.connect(Unknown Source)
	at java.base/sun.net.NetworkClient.doConnect(Unknown Source)

> 3. kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o "management.tracing.sampling.probability[^,]*"
management.tracing.sampling.probability":{"origin":"class path resource [application-k8s.yaml] from app.jar - 87:20"

> 4. kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o "logging.level.io.micrometer.tracing[^,]\*"
logging.level.io.micrometer.tracing":{"origin":"class path resource [application-k8s.yaml] from app.jar - 95:28"

Спасибо за выводы — теперь **картина яснее**, и есть **три** важных наблюдения.

## 🔍 Что показали ваши команды

### ✅ 1. Зависимости **есть** в `pom.xml`

```
micrometer-tracing-bridge-otel
opentelemetry-exporter-otlp
```

**Хорошо.** Но это **не значит**, что они **в образе** — надо проверить **в поде**.

### ⚠️ 2. `docker run` **не работает** — это **ожидаемо**

```
UnknownHostException: config-server
```

Приложение **не может** стартовать **вне** кластера: `config-server` **не резолвится**. **Не используйте** `docker run` для проверки JAR-ов. **Используйте** `kubectl exec` **в работающий под**:

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  find / -name "micrometer-tracing*.jar" 2>/dev/null
'
```

**Если пусто** — образ **старый**, `micrometer-tracing` **не попал** в jar. **Пересоберите**:

```bash
cd tasks-service
docker build -t myorg/tasks-service:1.0 .
kind load docker-image myorg/tasks-service:1.0 --name tasks-cluster
kubectl rollout restart deploy/tasks-service
```

### 🚨 3. **Критично**: настройки из `application-k8s.yaml` **в jar**, а **не** из `config-repo`

```
origin: class path resource [application-k8s.yaml] from app.jar
```

Это **значит**:
- `management.tracing.sampling.probability` — **в jar** (локальный файл `application-k8s.yaml`), **не** в `config-repo`.
- `logging.level.io.micrometer.tracing` — **в jar**, **не** в `config-repo`.

**Вопрос:** `config-repo` **вообще** применяется? Проверьте `bootstrap-servers`:

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o '"spring.kafka.bootstrap-servers":{"value":"[^"]*"'
```

- **Если `origin: configService`** — `config-repo` **работает**.
- **Если `origin: class path resource`** — `config-repo` **не применяется** (проблема отдельная).

## 🎯 **Главная** проблема: `kafka.send` **нет** в логах

Три **возможные** причины:

### Причина A: `sampling.probability` = **0** (или не задан)

Вывод **обрезан** — показывает `origin`, но **не** `value`. Получите **значение**:

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o '"management.tracing.sampling.probability":{"value":"[^"]*"'
```

**Ожидаемо:** `"value":"1.0"`. **Если `"0.0"`** — спаны **не создаются**, `traceparent` **не генерируется**.

### Причина B: `spring.kafka.template.observation-enabled` **не применился**

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o '"spring.kafka.template.observation-enabled":{"value":"[^"]*"'
```

**Ожидаемо:** `"value":"true"`. **Если пусто** — **не задан** в `application-k8s.yaml` **или** `config-repo`.

### Причина C: **кастомный** `KafkaTemplate` **обходит** observation

**Проверьте на Mac:**

```bash
cd tasks-service
grep -rn "@Bean.*KafkaTemplate\|new KafkaTemplate" src/main/java/
```

**Если есть** — observation **не работает**, нужен `setObservationRegistry`:

```java
@Bean
public KafkaTemplate<String, TaskEvent> kafkaTemplate(
        ProducerFactory<String, TaskEvent> pf,
        ObservationRegistry registry) {
    KafkaTemplate<String, TaskEvent> t = new KafkaTemplate<>(pf);
    t.setObservationRegistry(registry);   // ← вручную
    return t;
}
```

## 🛠️ **Что сделать** — пошагово

### Шаг 1: Найти JAR в **под**е (не `docker run`)

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  find / -name "micrometer-tracing*.jar" 2>/dev/null
'
```

**Пришлите** вывод. **Если пусто** — пересобрать образ.

### Шаг 2: Получить **значение** `sampling.probability`

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o '"management.tracing.sampling.probability":{"value":"[^"]*"'
```

**Пришлите** — **какое** значение.

### Шаг 3: Проверить `template.observation-enabled`

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o '"spring.kafka.template.observation-enabled":{"value":"[^"]*"'
```

**Пришлите** — **применён** ли.

### Шаг 4: Проверить **кастомный** `KafkaTemplate`

```bash
cd tasks-service
grep -rn "@Bean.*KafkaTemplate\|new KafkaTemplate" src/main/java/
```

**Пришлите** — **есть** ли.

### Шаг 5: Включить **DEBUG** для `org.springframework.kafka` **тоже**

В `application-k8s.yaml` (или `config-repo/tasks-service.yaml`):

```yaml
logging:
  level:
    io.micrometer.tracing: DEBUG
    org.springframework.kafka: DEBUG   # ← добавить
```

**Пересобрать** → `rollout restart` → **запрос** → **логи**:

```bash
kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span|observation"
```

## 💡 Что сказать на собеседовании

 «При настройке Kafka-tracing я обнаружил, что `kafka.send` **не создаётся**, хотя `micrometer-tracing-bridge-otel` **есть** в `pom.xml`. **Причина** — `logging.level.io.micrometer.tracing: DEBUG` **не даёт** логов, потому что `TracingObservationHandler` **не активен** — либо `sampling.probability = 0`, либо `spring.kafka.template.observation-enabled` **не применился**, либо **кастомный** `KafkaTemplate` **обходит** observation. **Диагностика** — `actuator/env` **показывает** `origin`, но **не** `value`; нужен **полный** JSON. **Урок:** `observation-enabled` — **только флаг**; без **полной** цепочки (Registry → Handler → Template) он **ничего не делает**.»

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| Где запускать `grep` по `pom.xml`? | **На Mac** в `tasks-service` (вы **правильно** сделали) |
| `docker run` **не работает**? | ✅ **Ожидаемо** — `config-server` **не резолвится** |
| Где JAR в поде? | **`kubectl exec ... find`** — **не** `docker run` |
| `sampling.probability`? | **Обрезан** — нужен **полный** вывод |
| `template.observation-enabled`? | **Проверить** в `actuator/env` |
| Кастомный `KafkaTemplate`? | **`grep`** на Mac — **если есть**, добавить `setObservationRegistry` |
| `kafka.send` в логах? | **Нужен** `DEBUG` для `io.micrometer.tracing` + `org.springframework.kafka` |

**Пошагово:**
1. **`kubectl exec ... find / -name "micrometer-tracing*.jar"`** — **где** JAR?
2. **`grep -o '"sampling.probability":{"value":"[^"]*"'`** — **какое** значение?
3. **`grep -o '"template.observation-enabled":{"value":"[^"]*"'`** — **применён**?
4. **`grep -rn "@Bean.*KafkaTemplate" src/`** — **кастомный** бин?
5. **DEBUG** для `org.springframework.kafka` — **`kafka.send`**?

Пришлите **4 вывода** — и я **точно** скажу, **какое** звено **отсутствует**. После исправления — `traceparent` **появится** в заголовках, и в Jaeger **полная** цепочка до `users-service`. 🎯


> kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  find / -name "micrometer-tracing*.jar" 2>/dev/null
'
command terminated with exit code 1

> kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o '"management.tracing.sampling.probability":{"value":"[^"]*"'

почему то ничего
хотя
kubectl exec deploy/tasks-service -c istio-proxy -- curl -s http://localhost:8091/actuator/env | jq '.propertySources[]?.properties | with_entries(select(.key | contains("tracing")))'

> показывает
{
  "management.tracing.enabled": {
    "origin": "class path resource [application-k8s.yaml] from app.jar - 85:14",
    "value": true
  },
  "management.tracing.sampling.probability": {
    "origin": "class path resource [application-k8s.yaml] from app.jar - 87:20",
    "value": 1.0
  },
  "management.otlp.tracing.endpoint": {
    "origin": "class path resource [application-k8s.yaml] from app.jar - 90:17",
    "value": "http://tracing.istio-system.svc.cluster.local:4317"
  },
  "logging.level.io.micrometer.tracing": {
    "origin": "class path resource [application-k8s.yaml] from app.jar - 95:28",
    "value": "DEBUG"
  }
}

> kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  grep -o '"spring.kafka.template.observation-enabled":{"value":"[^"]*"'
ничего

хотя 
в application-k8s.yaml я точно написал, пересобрал и перезалил образ
kafka:
    template:
      observation-enabled: true 
кастомного KafkaTemplate не создавал

Отличные данные — и **корень** проблемы **найден**. Смотрите внимательно:

```
management.tracing.sampling.probability: 1.0   ← ✅ в env, работает
spring.kafka.template.observation-enabled       ← ❌ НЕ в env!
```

**`observation-enabled` НЕ ПРИМЕНИЛСЯ** — вот почему `kafka.send` не создаётся. Свойство **не попало** в `actuator/env`, значит, Spring Boot **не видит** его. Три причины — проверьте **по порядку**.

## 🔍 Причина 1: **Отступ** в `application-k8s.yaml` (самая вероятная)

Вы написали:
```yaml
  kafka:
    template:
      observation-enabled: true 
```

**`kafka:` с отступом 2 пробела** — значит, оно **внутри** какого-то родителя. **Должно** быть **внутри `spring:`**:

```yaml
spring:                    # ← родитель
  kafka:                   # ← 2 пробела
    template:              # ← 4 пробела
      observation-enabled: true   # ← 6 пробелов
```

**Если** `kafka:` **на верхнем уровне** (без `spring:`) — свойство **`kafka.template.observation-enabled`**, а Spring Boot **ждёт** `spring.kafka.template.observation-enabled`. **Не применится.**

**Проверьте реальный файл в поде:**

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  find / -name "application-k8s.yaml" 2>/dev/null
'
```

**Затем** — `cat` с контекстом:

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  cat $(find / -name "application-k8s.yaml" 2>/dev/null | head -1) | grep -B2 -A3 "kafka:"
'
```

**Что искать:** `spring:` **выше** `kafka:`? Если **нет** — **исправьте** отступ.

## 🔍 Причина 2: Образ **не пересобрался**

Вы **думаете**, что пересобрали, но `kind load` **мог** не обновить образ с **тем же тегом** (`1.0`). Проверьте:

```bash
# imageID в поде
kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'

# imageID в Docker
docker images myorg/tasks-service:1.0 --format "{{.ID}}"
```

**Если различаются** — образ **не обновился**. **Смените тег**:

```bash
docker build -t myorg/tasks-service:1.1 .
kind load docker-image myorg/tasks-service:1.1 --name tasks-cluster
kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.1
```

## 🔍 Причина 3: `find` **не работает** — `exit code 1`

`find` вернул `exit code 1` — **возможно**, `find` **не установлен** в контейнере (минимальный образ). **Проверьте:**

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c 'which find; echo "---"; ls /app'
```

**Если `find` нет** — используйте `ls`:

```bash
# Spring Boot 3+ — JAR-ы в /app/BOOT-INF/lib или /app/lib
kubectl exec deploy/tasks-service -c tasks-service -- ls /app/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"

# Или
kubectl exec deploy/tasks-service -c tasks-service -- ls /app/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"

# Или
kubectl exec deploy/tasks-service -c tasks-service -- ls /workspace/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
```

**Один** из путей **должен** сработать. **Если** ни один — **`ls /`** и **исследуйте** структуру.

## 🛠️ Что делать **прямо сейчас** — пошагово

### Шаг 1: **Найти** `application-k8s.yaml` в поде

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  find / -name "application-k8s.yaml" 2>/dev/null || \
  ls /app/BOOT-INF/classes/application-k8s.yaml 2>/dev/null || \
  ls /app/classes/application-k8s.yaml 2>/dev/null
'
```

### Шаг 2: **`cat`** с контекстом — **проверить отступ**

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  cat /app/BOOT-INF/classes/application-k8s.yaml 2>/dev/null | grep -B3 -A3 "kafka:"
'
```

**Замените путь** на **реальный** из Шага 1.

**Что искать:**
```yaml
spring:              # ← ЭТО должно быть выше
  ...
  kafka:             # ← с отступом 2
    template:
      observation-enabled: true
```

**Если `spring:` НЕТ выше** — **исправьте** отступ в **исходном** `application-k8s.yaml` на Mac, **пересоберите**.

### Шаг 3: **Проверить** образ

```bash
kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
docker images myorg/tasks-service:1.0 --format "{{.ID}}"
```

**Если различаются** — **пересоберите** с **новым тегом**.

### Шаг 4: После исправления — **проверить** `actuator/env`

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  jq '.propertySources[]?.properties | with_entries(select(.key | contains("kafka.template")))'
```

**Ожидаемо:**
```json
{
  "spring.kafka.template.observation-enabled": {
    "origin": "class path resource [application-k8s.yaml] from app.jar",
    "value": true
  }
}
```

**Если появилось** — **сделайте запрос** → **`kubectl logs deploy/tasks-service | grep -i "kafka.send"`** → **увидите** спан.

## 💡 Что сказать на собеседовании

 «При настройке Kafka-tracing я обнаружил, что `spring.kafka.template.observation-enabled` **не** появляется в `actuator/env`, хотя в `application-k8s.yaml` **написан**. **Причина** — **неправильный отступ**: `kafka:` был **не** под `spring:`, поэтому свойство **интерпретировалось** как `kafka.template.observation-enabled` (без `spring.`), а Spring Boot **ждёт** `spring.kafka.template.observation-enabled`. **Диагностика** — `actuator/env` **показывает** все **применённые** свойства; если **нет** — **не применилось**. **Второй** урок — `kind load docker-image` **не всегда** обновляет образ с **тем же тегом**; **смена тега** (`1.0` → `1.1`) **гарантирует** новый образ. **Третий** — в **минимальном** контейнере может **не быть** `find`; используйте `ls /app/BOOT-INF/lib/` для проверки JAR-ов. **Урок:** `observation-enabled` — **только флаг**; если он **не в env**, `kafka.send` **не создаётся**, `traceparent` **не** в заголовках, и Jaeger **обрывается** на producer'е. После **исправления отступа** — `kafka.send` **появляется**, `traceparent` **в** заголовках, **полная** цепочка до `users-service`.»

## 💎 Итог

| Проблема | Причина | Решение |
|---|---|---|
| `observation-enabled` **не в env** | **Отступ** в YAML (не под `spring:`) | **Проверить** `cat` файла в поде |
| `find` **exit 1** | `find` **нет** в образе | **`ls /app/BOOT-INF/lib/`** |
| `docker run` **падает** | `config-server` **не резолвится** | **`kubectl exec`** в **рабочий** под |
| Образ **не обновился** | `kind load` **с тем же тегом** | **Сменить** тег на `1.1` |

**Пошагово:**
1. **`find` / `ls`** — **найти** `application-k8s.yaml` в поде.
2. **`cat | grep -B3 -A3 kafka`** — **проверить** отступ.
3. **Если `spring:` не выше** — **исправить** отступ → **пересобрать** → **`kind load`**.
4. **`actuator/env | jq`** — **проверить** `spring.kafka.template.observation-enabled`.
5. **Запрос** → **`kubectl logs | grep "kafka.send"`** — **спан создаётся**?
6. **`kafka-console-consumer`** → **`traceparent`** в заголовках?

Пришлите **вывод Шага 1 и 2** — и я **точно** скажу, **отступ** это или **образ**. После исправления — **`traceparent`** появится, и Jaeger покажет **полную** цепочку. 🎯


> kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  find / -name "application-k8s.yaml" 2>/dev/null || \
  ls /app/BOOT-INF/classes/application-k8s.yaml 2>/dev/null || \
  ls /app/classes/application-k8s.yaml 2>/dev/null
'
дело в том, что у меня в tasks-service, он же продюсер, application-k8s.yaml это настройки для профиля k8s, а еще есть application.yaml, в котором просто указан активный профиль, название приложения и адрес порта. поэтому я не знаю, правильно ли в поде искать именно application-k8s.yaml. как это должно работать?
------------------------------------
>spring:              # ← ЭТО должно быть выше
  ...
  kafka:             # ← с отступом 2
    template:
      observation-enabled: true

> проверил, так и есть

------------------------------------
>имена образов как будто в разных форматах указаны

>kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
docker.io/library/import-2026-12-02@sha256:c592587e517f35d5b7e6e7dc76037784728596efcb3d54565273dd3db1cb1962

>docker images myorg/tasks-service:1.0 --format "{{.ID}}"
d5b28d6e9b90

-------------------------------
>kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  jq '.propertySources[]?.properties | with_entries(select(.key | contains("kafka.template")))'

>{
  "spring.kafka.template.observation-enabled": {
    "origin": "class path resource [application-k8s.yaml] from app.jar - 26:28",
    "value": true
  }
-----------------------------

> kubectl logs deploy/tasks-service | grep -i "kafka.send"
только 

>2026-12-02T11:55:39.739Z  INFO 1 --- [tasks-service] [vice-producer-1] d.f.tasks.service.TaskEventProducer      : Сообщение успешно доставлено в топик tasks-events partition 1 offset 0

Отличные данные — и они **сужают** проблему до **одного** звена. Разберём по порядку.

## ✅ Что **уже** доказано

| Проверка | Результат |
|---|---|
| `observation-enabled` в env | ✅ **`true`** (origin: `application-k8s.yaml`) |
| `sampling.probability` | ✅ **`1.0`** |
| `management.tracing.enabled` | ✅ **`true`** |
| `otlp.tracing.endpoint` | ✅ **правильный** |
| Отступ в YAML | ✅ **правильный** (`kafka` под `spring`) |
| Кастомный `KafkaTemplate` | ❌ **нет** |

**Всё** на месте. **Но** `kafka.send` **не** в логах. Значит, **одно** из двух: **нет JAR-а** в образе, или **`TaskEventProducer`** использует **не** `KafkaTemplate`.

## 🎯 Про `imageID` — **не** проблема

```
pod:    docker.io/library/import-2026-12-02@sha256:c592587e...
docker: d5b28d6e9b90
```

**`import-2026-12-02`** — это **kind** переименовывает образ **при импорте** (`kind load docker-image`). **Дата `2026-12-02`** — **сегодня**, значит, образ **свежий**. **Не** проблема.

**Сравнивать** надо **полный sha256**:

```bash
kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}' | grep -o 'sha256:[a-f0-9]*'
docker images --no-trunc --format "{{.ID}}" myorg/tasks-service:1.0
```

**Но** раз `import-2026-12-02` — образ **точно новый**. **Пропустите** это.

## 🚨 **Настоящая** проблема: **JAR-ы** в образе

`find` **не работает** (`exit code 1`) — **нет** `findutils` в минимальном образе. **Используйте** `ls`:

```bash
kubectl exec deploy/tasks-service -c tasks-service -- \
  ls /app/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
```

**Если пусто** — попробуйте **другие** пути:

```bash
# Spring Boot 3+ layered jar
kubectl exec deploy/tasks-service -c tasks-service -- ls /app/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"

# Или
kubectl exec deploy/tasks-service -c tasks-service -- ls /workspace/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"

# Или — узнать структуру
kubectl exec deploy/tasks-service -c tasks-service -- ls -la /app/ 2>/dev/null
```

**Что должно быть** в выводе:
- `micrometer-tracing-bridge-otel-*.jar`
- `micrometer-tracing-*.jar` (core)
- `opentelemetry-exporter-otlp-*.jar`
- `opentelemetry-sdk-*.jar`

**Если пусто** — `micrometer-tracing-bridge-otel` **не попал** в образ (несмотря на `pom.xml`). **Причина** — **Maven** не подтянул **транзитивные** зависимости, **или** `Dockerfile` **копирует** не тот JAR. **Пересоберите**:

```bash
cd tasks-service
./mvnw clean package -DskipTests
docker build --no-cache -t myorg/tasks-service:1.2 .
kind load docker-image myorg/tasks-service:1.2 --name tasks-cluster
kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.2
```

## 🎯 Про `application-k8s.yaml` — **да, правильно** искать в поде

Spring Boot **включает** **все** `application*.yaml` **в** `app.jar`. **Локальный** `application-k8s.yaml` **на Mac** — это **исходник**; **в поде** он **внутри** jar (по пути `BOOT-INF/classes/`). **Искать** в поде — **правильно**. **Но** не **обязательно** — `actuator/env` **уже показал** `origin: application-k8s.yaml from app.jar`, **значит**, всё **на месте**.

## 🔍 Про `TaskEventProducer` — **покажите код**

Ваш лог:
```
d.f.tasks.service.TaskEventProducer : Сообщение успешно доставлено в топик tasks-events partition 1 offset 0
```

**`TaskEventProducer`** — **ваш** класс. **Покажите** его **код**. **Особенно** метод **отправки**:

```java
// Возможные варианты:
kafkaTemplate.send("tasks-events", event);           // ✅ работает с observation
kafkaTemplate.send("tasks-events", event).get();     // ✅ тоже работает
kafkaTemplate.send("tasks-events", event)
    .whenComplete((r, e) -> log.info("..."));        // ⚠️ callback — спан ЕСТЬ, но лог от callback
```

**Если** `TaskEventProducer` **инжектит** `KafkaTemplate` **через конструктор** — observation **работает**. **Если** **создаёт** `new KafkaTemplate<>(pf)` — **не работает**.

**Также** — **`KafkaProducer`** (raw, не `KafkaTemplate`) — **не поддерживает** observation **автоматически**.

## 🎯 **Проверьте `io.micrometer.observation` logger** — может, спан **создаётся**, но **логируется** под **другим** logger

В **`config-repo/tasks-service.yaml`** **добавьте**:

```yaml
logging:
  level:
    io.micrometer.tracing: DEBUG
    io.micrometer.observation: DEBUG      # ← добавить
    org.springframework.kafka: DEBUG      # ← добавить
```

**Перезапустить** → **запрос** → **логи**:

```bash
kubectl logs deploy/tasks-service | grep -iE "span|observation|kafka.send|create.*scope"
```

**Что искать:**
- `Creating new span 'kafka.send'` — от `io.micrometer.tracing`.
- `Observation started: kafka.send` — от `io.micrometer.observation`.

**Если `Observation started` есть**, а `span` **нет** — **нет** `TracingObservationHandler` (**нет JAR-а**).
**Если `Observation started` нет** — **`observation-enabled` не активен** (но **env говорит обратное** — значит, **что-то** не так с **`KafkaTemplate`**).

## 📋 Что **прислать** — 3 вещи

### 1. `ls` JAR-ов в поде

```bash
kubectl exec deploy/tasks-service -c tasks-service -- \
  ls /app/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
```

### 2. Код `TaskEventProducer`

**На Mac**:

```bash
cd tasks-service
cat src/main/java/dev/folomkin/tasks/service/TaskEventProducer.java
```

**Или** `grep`:

```bash
grep -rn "kafkaTemplate\|KafkaTemplate\|send(" src/main/java/dev/folomkin/tasks/service/TaskEventProducer.java
```

### 3. Логи **после** добавления `io.micrometer.observation: DEBUG`

```bash
kubectl logs deploy/tasks-service | grep -iE "span|observation|kafka.send"
```

## 💡 Что сказать на собеседовании

 «`observation-enabled: true` **применился** (видно в `actuator/env`), но `kafka.send` спан **не создаётся**. **Два** возможных звена: (1) `micrometer-tracing-bridge-otel` **нет** в classpath — тогда `Observation` **создаётся**, но **без** `TracingObservationHandler` **нет** span'а и `traceparent`; (2) `TaskEventProducer` **обходит** `KafkaTemplate` (например, **raw** `KafkaProducer` или **кастомный** `KafkaTemplate`) — тогда observation **не** применяется. **Диагностика** — `ls /app/BOOT-INF/lib/` (проверить JAR-ы) + `io.micrometer.observation: DEBUG` (увидеть, **создаётся** ли `Observation`, даже если span **нет**). **Урок:** `observation-enabled` — **только флаг**; без `TracingObservationHandler` **и** правильного `KafkaTemplate` он **ничего не делает**.»

## 💎 Итог

| Проверка | Результат |
|---|---|
| `observation-enabled` в env | ✅ **`true`** |
| `kafka.send` в логах | ❌ **Нет** |
| `find` в поде | ❌ **Не работает** (`exit 1`) — **`ls`** |
| `imageID` | ✅ **Новый** (`import-2026-12-02`) |
| `application-k8s.yaml` | ✅ **В jar** — **правильно** |
| Что **проверить** | **JAR-ы** в `ls /app/BOOT-INF/lib/` + **код** `TaskEventProducer` |
| Что **добавить** | `io.micrometer.observation: DEBUG` |

**Пошагово:**
1. **`ls /app/BOOT-INF/lib/ | grep -E "micrometer|opentelemetry"`** — **пришлите**.
2. **`cat TaskEventProducer.java`** — **пришлите** (или `grep send`).
3. **`io.micrometer.observation: DEBUG`** — **добавьте**, **перезапустите**, **пришлите** логи.

**Пришлите** три вещи — и я **точно** скажу: **JAR-а нет** или **кастомный** `KafkaTemplate`. После исправления — `kafka.send` **появится**, `traceparent` **в** заголовках, **полная** цепочка в Jaeger. 🎯


> kubectl exec deploy/tasks-service -c tasks-service -- \
  ls /app/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
ничего
-------
> kubectl exec deploy/tasks-service -c tasks-service -- ls /app/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
ничего
-------
> kubectl exec deploy/tasks-service -c tasks-service -- ls /workspace/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
>ничего
-------
>kubectl exec deploy/tasks-service -c tasks-service -- ls -la /app/ 2>/dev/null
>total 100240
drwxr-xr-x 1 springuser springuser      4096 Dec  2 11:18 .
drwxr-xr-x 1 root       root            4096 Dec  2 11:52 ..
-rw-r--r-- 1 root       root       102635809 Dec  2 11:18 app.jar
---------------
>kubectl logs deploy/tasks-service | grep -iE "span|observation|kafka.send|create.\*scope"
ничего
----------
>вот код класса
>public class TaskEventProducer {
    private final KafkaTemplate<String, TaskEvent> kafkaTemplate;
    public TaskEventProducer(KafkaTemplate<String, TaskEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }
    private static final String TOPIC = "tasks-events";
    public void sendTaskCreatedEvent(TaskEvent taskEvent) {
        kafkaTemplate.send(TOPIC, taskEvent.getTaskId().toString(), taskEvent)
                .whenComplete((result, ex) -> {
                    if (ex == null) {
                        log.info("Сообщение успешно доставлено в топик {} partition {} offset {}",
                                result.getRecordMetadata().topic(),
                                result.getRecordMetadata().partition(),
                                result.getRecordMetadata().offset());
                    } else {
                        log.error("ОШИБКА отправки сообщения в Kafka", ex);
                    }
                });
    }
}
в логах только Сообщение успешно доставлено в топик .......


Отличные данные — теперь **всё** прояснилось. Разберём.

## ✅ Почему `ls /app/BOOT-INF/lib/` пусто — **это норма**

```
-rw-r--r-- 1 root root 102635809 Dec  2 11:18 app.jar
```

**`app.jar` 102MB** — это **fat jar** (Spring Boot **упаковал** все JAR-ы **внутрь** `app.jar`). **`BOOT-INF/lib/`** **не** существует **как директория** — JAR-ы **внутри** `app.jar` **по пути** `BOOT-INF/lib/`. **`ls`** пусто — **правильно**.

## 🔍 **Правильная** проверка — **внутри** `app.jar`

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  jar tf /app/app.jar 2>/dev/null | grep -E "micrometer-tracing|opentelemetry" | head -20
'
```

**Если `jar` нет** — `unzip`:

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  unzip -l /app/app.jar 2>/dev/null | grep -E "micrometer-tracing|opentelemetry" | head -20
'
```

**Если ни `jar`, ни `unzip`** — **скопируйте** на Mac:

```bash
kubectl cp default/$(kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].metadata.name}'):/app/app.jar /tmp/app.jar
unzip -l /tmp/app.jar | grep -E "micrometer-tracing|opentelemetry" | head -20
```

**Что должно быть:**
```
BOOT-INF/lib/micrometer-tracing-bridge-otel-1.x.x.jar
BOOT-INF/lib/micrometer-tracing-1.x.x.jar
BOOT-INF/lib/opentelemetry-exporter-otlp-1.x.x.jar
BOOT-INF/lib/opentelemetry-sdk-1.x.x.jar
```

**Если пусто** — `micrometer-tracing` **не попал** в образ, несмотря на `pom.xml`. **Причина** — `mvn` **не** подтянул **транзитивные** зависимости **или** `pom.xml` **не сохранился** в образ (старый `app.jar`).

## ✅ Код `TaskEventProducer` — **правильный**

```java
private final KafkaTemplate<String, TaskEvent> kafkaTemplate;   // инжектится
public void sendTaskCreatedEvent(TaskEvent taskEvent) {
    kafkaTemplate.send(TOPIC, taskEvent.getTaskId().toString(), taskEvent)
            .whenComplete((result, ex) -> { ... });             // без .get()
}
```

**Всё правильно:**
- `KafkaTemplate` **инжектится** (не создаётся вручную) → **observation** работает **автоматически**.
- `send()` **без** `.get()` → **async**.
- `.whenComplete()` — **callback**, **не блокирует**.

**Значит**, проблема **не** в коде. **Единственное** объяснение — **`micrometer-tracing` нет в classpath**, поэтому `TracingObservationHandler` **не активен**, и `KafkaTemplateObservation` **не создаёт** span (он **вызывает** `Observation`, но **без** handler'а — **ничего** не происходит).

## 🎯 **Добавьте** `io.micrometer.observation: DEBUG`

Вы **не** добавили — `grep` пусто. **Добавьте** в `application-k8s.yaml`:

```yaml
logging:
  level:
    io.micrometer.tracing: DEBUG
    io.micrometer.observation: DEBUG      # ← добавить
    org.springframework.kafka: DEBUG      # ← добавить
```

**Пересобрать** → `kind load` → `rollout restart` → **запрос** → **логи**:

```bash
kubectl logs deploy/tasks-service | grep -iE "span|observation|kafka.send|scope"
```

**Что искать:**
- `Observation started: kafka.send` — **Observation** **создаётся** (значит, `observation-enabled` **работает**).
- `Creating new span 'kafka.send'` — **TracingObservationHandler** **активен** (значит, JAR **есть**).
- **Ничего** — **нет** `micrometer-observation` в classpath (JAR **отсутствует**).

## 🛠️ **Пошаговый план** — 3 шага

### Шаг 1: **Проверить** JAR-ы **внутри** `app.jar`

```bash
kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  jar tf /app/app.jar 2>/dev/null | grep -E "micrometer-tracing|opentelemetry" | head -20
'
```

**Пришлите** вывод. **Если пусто** — **корень** проблемы.

### Шаг 2: **Если JAR-ы пусто** — **пересобрать** с нуля

```bash
cd tasks-service
./mvnw clean package -DskipTests         # ← clean, не incremental
docker build --no-cache -t myorg/tasks-service:1.3 .   # ← --no-cache, новый тег
kind load docker-image myorg/tasks-service:1.3 --name tasks-cluster
kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.3
kubectl rollout status deploy/tasks-service
```

**Затем** — **повторить** Шаг 1.

### Шаг 3: **Добавить** DEBUG-логи + **проверить** `kafka.send`

```yaml
# application-k8s.yaml
logging:
  level:
    io.micrometer.tracing: DEBUG
    io.micrometer.observation: DEBUG
    org.springframework.kafka: DEBUG
```

**Пересобрать** → **запрос** → **логи**:

```bash
kubectl logs deploy/tasks-service | grep -iE "kafka.send|Observation started|Creating new span"
```

**Пришлите** вывод.

## 💡 Что сказать на собеседовании

 «Я **потратил** время на диагностику `kafka.send` спана. Оказалось: (1) `ls /app/BOOT-INF/lib/` **пусто** — это **норма** для **fat jar**, JAR-ы **внутри** `app.jar`; проверять **надо** `jar tf /app/app.jar`. (2) `observation-enabled: true` **применился** (`actuator/env`), `KafkaTemplate` **инжектится** **правильно**, но **спан** **не** создаётся — **значит**, **нет** `TracingObservationHandler`, т.е. `micrometer-tracing-bridge-otel` **отсутствует** в fat jar. (3) **Решение** — `./mvnw clean package` + `docker build --no-cache` + **новый тег** (`kind load` **не всегда** обновляет с тем же тегом). **Урок:** `observation-enabled` — **флаг**, но без **`TracingObservationHandler`** он **ничего** не делает; проверять JAR-ы — **`jar tf app.jar`**, **не** `ls`.»

## 💎 Итог

| Проверка | Результат |
|---|---|
| `ls /app/BOOT-INF/lib/` | ❌ **Пусто** — **норма** для fat jar |
| JAR-ы **внутри** `app.jar` | ⚠️ **Проверить** `jar tf` |
| Код `TaskEventProducer` | ✅ **Правильный** |
| `observation-enabled` в env | ✅ **`true`** |
| `kafka.send` в логах | ❌ **Нет** → нет JAR-а **или** handler'а |
| `io.micrometer.observation: DEBUG` | ❌ **Не** добавлен |

**Пошагово:**
1. **`jar tf /app/app.jar | grep micrometer`** — **есть** JAR-ы?
2. **Если нет** — `./mvnw clean package` + `docker build --no-cache` + **новый тег**.
3. **`io.micrometer.observation: DEBUG`** — **добавить**, **пересобрать**.
4. **`kubectl logs | grep "kafka.send"`** — **спан**?

Пришлите **вывод Шага 1** — и я **точно** скажу: **JAR отсутствует** (пересборка) **или** **другая** причина. После исправления — `kafka.send` **появится**, `traceparent` **в** заголовках, **полная** цепочка в Jaeger до `users-service`. 🎯

> kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  jar tf /app/app.jar 2>/dev/null | grep -E "micrometer-tracing|opentelemetry" | head -20
'
ничего

------------
> kubectl exec deploy/tasks-service -c tasks-service -- sh -c '
  unzip -l /app/app.jar 2>/dev/null | grep -E "micrometer-tracing|opentelemetry" | head -20
'
пересобрал, переотправил запрос - ничего

-------------
> logging:
  level:
    io.micrometer.tracing: DEBUG
    io.micrometer.observation: DEBUG
    org.springframework.kafka: DEBUG

  >  добавил и ничего

------------
> kubectl cp default/$(kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].metadata.name}'):/app/app.jar /tmp/app.jar
unzip -l /tmp/app.jar | grep -E "micrometer-tracing|opentelemetry" | head -20

> tar: Removing leading `/' from member names
    80895  02-01-1980 00:00   BOOT-INF/lib/micrometer-tracing-bridge-otel-1.7.1.jar
   105842  02-01-1980 00:00   BOOT-INF/lib/micrometer-tracing-1.7.1.jar
   175114  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-api-1.62.0.jar
    50758  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-context-1.62.0.jar
     4458  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-common-1.62.0.jar
    20004  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-semconv-1.41.1.jar
    85065  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-sdk-common-1.62.0.jar
   145227  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-sdk-trace-1.62.0.jar
    13010  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-sdk-1.62.0.jar
    29473  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-extension-trace-propagators-1.62.0.jar
    74899  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-exporter-otlp-1.62.0.jar
   365132  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-sdk-metrics-1.62.0.jar
    79362  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-sdk-logs-1.62.0.jar
   229018  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-exporter-otlp-common-1.62.0.jar
   141278  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-exporter-common-1.62.0.jar
    33696  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-exporter-sender-okhttp-1.62.0.jar
    20581  02-01-1980 00:00   BOOT-INF/lib/opentelemetry-sdk-extension-autoconfigure-spi-1.62.0.jar


----------

> kubectl logs deploy/tasks-service | grep -iE "span|observation|kafka.send|scope"

> 2026-12-02T16:54:05.603Z  INFO 1 --- [tasks-service] [           main] o.s.cloud.context.scope.GenericScope     : BeanFactory id=fbf3ff50-33dd-370d-9f67-37fcf4f36e54
  sasl.oauthbearer.scope = null
  sasl.oauthbearer.scope.claim.name = scope
  sasl.oauthbearer.scope = null
  sasl.oauthbearer.scope.claim.name = scope

--------------  
> kubectl logs deploy/tasks-service | grep -iE "kafka.send|Observation started|Creating new span"
ничего


Стоп — **хорошая новость**: JAR-ы **есть** в образе. `unzip -l /tmp/app.jar` показал:

```
BOOT-INF/lib/micrometer-tracing-bridge-otel-1.7.1.jar
BOOT-INF/lib/micrometer-tracing-1.7.1.jar
BOOT-INF/lib/opentelemetry-exporter-otlp-1.62.0.jar
BOOT-INF/lib/opentelemetry-sdk-trace-1.62.0.jar
...
```

**Значит**, проблема **не** в зависимостях. `ls /app/BOOT-INF/lib/` пусто — **норма** для fat jar (всё **внутри** `app.jar`). Вы **сами** это доказали через `unzip`.

## 🎯 Тогда **почему** нет `kafka.send`?

Раз JAR-ы **есть**, `observation-enabled: true` **есть**, `KafkaTemplate` **инжектится** — **единственные** варианты:

### Гипотеза A: **DEBUG-логи не применились**

Вы **добавили** `io.micrometer.observation: DEBUG`, но в логах **нет** даже `BeanFactory` (только `sasl.oauthbearer` — это **Kafka SASL**, не tracing). **Проверьте** — применилось **ли**:

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  jq '.propertySources[]?.properties | with_entries(select(.key | contains("logging.level")))'
```

**Что искать:** `logging.level.io.micrometer.observation: DEBUG`. **Если нет** — настройка **не** попала в под (пересборка **не** обновила образ).

### Гипотеза B: **`Tracer` не создан** → `TracingObservationHandler` **не** зарегистрирован

Даже **с** JAR-ами `Tracer` **может** не создаться, если **auto-config** `micrometer-tracing` **не сработал** (конфликт версий, отсутствие `ObservationRegistry`, etc). **Проверьте**:

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/beans | \
  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|observation|kafka"
```

**Что должно быть:**
- `tracer` — **Tracer** bean.
- `observationRegistry` — **ObservationRegistry**.
- `tracingObservationHandler` — **TracingObservationHandler**.
- `kafkaTemplate` — **KafkaTemplate** (auto-config).
- `kafkaTemplateObservation` — **KafkaTemplateObservation** (Spring Kafka 3.x+).

**Если `tracingObservationHandler` НЕТ** — `Tracer` **не** создан, `Observation` **не** получает span. **Причина** — **версия** `micrometer-tracing 1.7.1` **несовместима** с **Spring Boot 4.1.1** (нужна **1.8+**?), или **auto-config** **отключён**.

### Гипотеза C: Под **не обновился**

`kind load docker-image` с **тем же** тегом `1.0` **не** гарантирует обновление. Проверьте:

```bash
kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].metadata.creationTimestamp}'
```

**Если `creationTimestamp` старше** вашей **последней** пересборки — под **не** обновился. **Смените тег**:

```bash
docker build --no-cache -t myorg/tasks-service:1.4 .
kind load docker-image myorg/tasks-service:1.4 --name tasks-cluster
kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.4
kubectl rollout status deploy/tasks-service
```

## 🛠️ Что делать **сейчас** — 4 шага

### Шаг 1: **Проверить**, что DEBUG **применился**

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  jq '.propertySources[]?.properties | with_entries(select(.key | contains("logging.level")))'
```

**Пришлите** вывод — **есть** ли `io.micrometer.observation: DEBUG`?

### Шаг 2: **Проверить** `Tracer` и `TracingObservationHandler`

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/beans | \
  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|observation|kafka"
```

**Пришлите** — **есть** ли `tracer` / `tracingObservationHandler` / `kafkaTemplateObservation`?

### Шаг 3: **Включить TRACE** (более подробно)

В `application-k8s.yaml`:

```yaml
logging:
  level:
    io.micrometer.observation: TRACE       # ← TRACE, не DEBUG
    io.micrometer.tracing: TRACE
    org.springframework.kafka: DEBUG
```

**Пересобрать** → **новый тег** → **`kind load`** → **`kubectl set image`** → **запрос** → **логи**:

```bash
kubectl logs deploy/tasks-service | grep -iE "kafka.send|Observation|scope|tracer"
```

**Что искать:** `Observation started: kafka.send` — **Observation** **создаётся** (значит, `observation-enabled` **работает**, но `TracingObservationHandler` **может** отсутствовать). **Если и это пусто** — Observation **не** создаётся вообще.

### Шаг 4: **Проверить версии** — Spring Boot vs Micrometer Tracing

```bash
kubectl logs deploy/tasks-service | grep -i "Spring Boot"
```

**Пришлите** версию. **Если Spring Boot 4.1.1 + micrometer-tracing 1.7.1** — **возможно**, нужна **другая** версия. Проверьте `pom.xml`:

```bash
cd tasks-service
grep -A2 "micrometer-tracing-bridge-otel" pom.xml
grep -A1 "spring-boot-starter-parent" pom.xml
```

**Spring Boot 4.1.x** — Micrometer **1.15+**, Micrometer Tracing **1.5+**? **Не уверен** в точной совместимости. Если `micrometer-tracing 1.7.1` **не** подходит — **Maven** бы **не** подтянул, если только **вручную** не указали версию. **Проверьте** — **есть ли** `<version>` у `micrometer-tracing-bridge-otel`? Если **есть** — **уберите**, пусть **BOM** управляет.

## 💡 Что сказать на собеседовании

 «Я **доказал**, что `micrometer-tracing-bridge-otel` **есть** в fat jar (через `unzip -l /tmp/app.jar`), но `kafka.send` спан **не** создаётся. **Значит**, проблема **не** в зависимостях, а в **том**, что `Tracer` / `TracingObservationHandler` **не** зарегистрирован, **или** DEBUG-логи **не** применились (под **не** обновился). **Диагностика** — `actuator/env` (DEBUG-уровни) + `actuator/beans` (`tracer`, `tracingObservationHandler`). **Урок:** `ls /app/BOOT-INF/lib/` **пусто** для fat jar — **это норма**; проверять **надо** `unzip -l app.jar`. И `kind load docker-image` **не** обновляет с тем же тегом — **менять тег**.»

## 💎 Итог

| Проверка | Результат |
|---|---|
| JAR-ы в `app.jar` | ✅ **Есть** (`unzip -l` показал) |
| `ls /app/BOOT-INF/lib/` | ❌ **Пусто** — **норма** для fat jar |
| `observation-enabled` в env | ✅ **`true`** |
| `kafka.send` в логах | ❌ **Нет** |
| `Tracer` / `TracingObservationHandler` | ⚠️ **Проверить** `actuator/beans` |
| DEBUG применился? | ⚠️ **Проверить** `actuator/env` |

**Пошагово:**
1. **`actuator/env | jq 'logging.level'`** — **пришлите**.
2. **`actuator/beans | jq 'keys | grep tracer'`** — **пришлите**.
3. **`TRACE`-логи** + **новый тег** (`1.4`) — **пришлите** логи.
4. **`grep Spring Boot`** — **версия**.

Пришлите **4 вывода** — и я **точно** скажу: **DEBUG не применился**, **`Tracer` не создан**, или **под не обновился**. После исправления — `kafka.send` **появится**, `traceparent` **в** заголовках, **полная** цепочка до `users-service`. 🎯

> kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/env | \
  jq '.propertySources[]?.properties | with_entries(select(.key | contains("logging.level")))'

  >{
  "logging.level.io.micrometer.tracing": {
    "origin": "class path resource [application-k8s.yaml] from app.jar - 95:28",
    "value": "DEBUG"
  },
  "logging.level.org.springframework.kafka": {
    "origin": "class path resource [application-k8s.yaml] from app.jar - 96:32",
    "value": "DEBUG"
  },
  "logging.level.io.micrometer.observation": {
    "origin": "class path resource [application-k8s.yaml] from app.jar - 97:32",
    "value": "DEBUG"
  }
---------
>kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/beans | \
  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|observation|kafka"
jq: error (at <stdin>:0): Cannot iterate over null (null)
-----------
>kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
>docker.io/library/import-2026-12-02@sha256:5c622c5b299a909066889ace68362a00b539c401c72cf193e77188abcb8887f4% 
>kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].metadata.creationTimestamp}'
>2026-12-02T16:53:56Z% 
----------------
> % grep -A2 "micrometer-tracing-bridge-otel" pom.xml
            <artifactId>micrometer-tracing-bridge-otel</artifactId>
> grep -A1 "spring-boot-starter-parent" pom.xml
       <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.1.1</version>

 Теперь всё окончательно встало на свои места. Проблема не в вашем коде, не в YAML и не в `KafkaTemplate` — **Spring Boot 4 изменил способ подключения трассировки**. Вы добавили `micrometer-tracing-bridge-otel`, но этого **недостаточно**, потому что авто-конфигурация трассировки переехала в отдельный модуль Spring Boot.

### 🎯 Почему `kafka.send` не создаётся

В Spring Boot 3 достаточно было добавить `micrometer-tracing-bridge-otel`, и Actuator сам создавал бин `Tracer` и `TracingObservationHandler`. В Spring Boot 4 модуль авто-конфигурации вынесли отдельно: `micrometer-tracing-bridge-otel` даёт **только реализацию**, но **не** создаёт `Tracer`, `Propagator` и обработчики для Micrometer Observation. Без этого `Observation` создаётся, но **не превращается в span**, и `traceparent` не попадает в заголовки Kafka.

**Доказательство:** ваш `actuator/beans` вернул `null` — скорее всего, в контексте **нет бина `tracer`** (или эндпоинт `beans` просто не открыт, но отсутствие `Tracer` объясняет всё остальное).

### 🛠️ Что добавить в `pom.xml`

Вам нужен **Spring Boot starter** для OpenTelemetry-трассировки. Самый простой путь — заменить `micrometer-tracing-bridge-otel` на `spring-boot-starter-opentelemetry`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

Если не хотите тянуть лишние стартеры, можно добавить только модуль авто-конфигурации:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-micrometer-tracing-opentelemetry</artifactId>
</dependency>
```

`micrometer-tracing-bridge-otel` и `opentelemetry-exporter-otlp` **оставьте** — они нужны как реализация и экспортёр. Но **без** Boot-модуля авто-конфигурации они не работают.

### 🔄 Что сделать после правки

1. **`./mvnw clean package`** (не просто `package` — `clean` важен, чтобы старые JAR-ы не замаскировали изменения).
2. **Соберите образ с новым тегом**, например `1.5`:
   ```bash
   docker build --no-cache -t myorg/tasks-service:1.5 .
   kind load docker-image myorg/tasks-service:1.5 --name tasks-cluster
   kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.5
   kubectl rollout status deploy/tasks-service
   ```
3. **Проверьте, что `Tracer` появился**:
   ```bash
   kubectl exec deploy/tasks-service -c istio-proxy -- \
     curl -s http://localhost:8091/actuator/beans | jq -r '.contexts[].beans | keys[]' | grep -i tracer
   ```
   Ожидаемо: `tracer`, `tracingObservationHandler` (или `otelTracer`).
4. **Сделайте запрос** и проверьте логи:
   ```bash
   kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span"
   ```
   Теперь должен появиться спан `kafka.send`.
5. **Проверьте заголовки Kafka** — `traceparent` должен быть в сообщении.

### 💡 Итог

| Что было | Что стало причиной | Что делать |
|---|---|---|
| `micrometer-tracing-bridge-otel` в `pom.xml` | Boot 4 **не создаёт** `Tracer` без Boot-модуля | Добавить `spring-boot-starter-opentelemetry` (или `spring-boot-micrometer-tracing-opentelemetry`) |
| `observation-enabled: true` | Работает, но **без** `TracingObservationHandler` span **не создаётся** | После добавления Boot-модуля — span появится |
| `actuator/beans` → `null` | Косвенный признак отсутствия `Tracer` | Проверить после пересборки |

Это **последнее** звено. После добавления стартера `kafka.send` появится, `traceparent` уйдёт в заголовки, и в Jaeger будет **полная цепочка** до `users-service`. 🎯

> зависимости добавил, пересобрал, перезалил, запрос отправил и в логах есть проблемы
java.lang.Exception: java.net.ConnectException
	at io.micrometer.registry.otlp.OtlpHttpMetricsSender.send(OtlpHttpMetricsSender.java:64) ~[micrometer-registry-otlp-1.17.1.jar!/:1.17.1]
	at io.micrometer.registry.otlp.OtlpMeterRegistry.publish(OtlpMeterRegistry.java:193) ~[micrometer-registry-otlp-1.17.1.jar!/:1.17.1]
	at io.micrometer.core.instrument.push.PushMeterRegistry.publishSafelyOrSkipIfInProgress(PushMeterRegistry.java:63) ~[micrometer-core-1.17.1.jar!/:1.17.1]
	at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Unknown Source) ~[na:na]
	at java.base/java.util.concurrent.FutureTask.runAndReset(Unknown Source) ~[na:na]
	at java.base/java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(Unknown Source) ~[na:na]
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(Unknown Source) ~[na:na]
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(Unknown Source) ~[na:na]
	at java.base/java.lang.Thread.run(Unknown Source) ~[na:na]
Caused by: java.net.ConnectException
	at java.net.http/jdk.internal.net.http.HttpClientImpl.send(Unknown Source) ~[java.net.http:na]
	at java.net.http/jdk.internal.net.http.HttpClientFacade.send(Unknown Source) ~[java.net.http:na]
	at org.springframework.boot.micrometer.metrics.autoconfigure.export.otlp.JdkClientHttpSender.send(JdkClientHttpSender.java:83) ~[spring-boot-micrometer-metrics-4.1.1.jar!/:4.1.1]
	at io.micrometer.core.ipc.http.HttpSender$Request$Builder.send(HttpSender.java:306) ~[micrometer-core-1.17.1.jar!/:1.17.1]
	at io.micrometer.registry.otlp.OtlpHttpMetricsSender.send(OtlpHttpMetricsSender.java:61) ~[micrometer-registry-otlp-1.17.1.jar!/:1.17.1]
	... 8 common frames omitted
Caused by: java.net.ConnectException


Отличная новость: **`Tracer` появился** — иначе `OtlpMeterRegistry` не был бы создан. А ошибка `ConnectException` — это **не tracing**, а **metrics exporter**, который Spring Boot starter включил «в комплекте». Он не влияет на `kafka.send`, но засоряет логи. Разберём и отключим.

## 🎯 Что произошло

`spring-boot-starter-opentelemetry` включает **три** вещи:
- **Tracing** (то, что вам нужно) → OTLP gRPC на `tracing.istio-system:4317`
- **Metrics** (то, что вы **не** просили) → OTLP HTTP на `localhost:4318/v1/metrics`
- **Logs** (тоже «бонусом»)

**`OtlpMeterRegistry`** пытается отправить метрики на **дефолтный** `http://localhost:4318/v1/metrics`. В поде **нет** OTLP-коллектора на `localhost` → `ConnectException` **каждые 30 секунд**. Это **шум**, не ошибка tracing.

## 🛠️ Отключите OTLP metrics (оставьте tracing)

В `config-repo/tasks-service.yaml` (или `application-k8s.yaml`) добавьте:

```yaml
management:
  otlp:
    metrics:
      export:
        enabled: false          # ← отключаем OTLP metrics
    tracing:
      endpoint: http://tracing.istio-system.svc.cluster.local:4317   # ← tracing остаётся
```

**Почему не указывать правильный URL:** у вас **уже** есть **Prometheus** (`/actuator/prometheus`) — метрики **собираются** им. **Дублировать** их в OTLP **незачем**. **Отключите** — и логи **чистые**.

**Альтернатива** — если хотите **и** OTLP metrics (**не рекомендую** для учебного проекта):

```yaml
management:
  otlp:
    metrics:
      export:
        url: http://tracing.istio-system.svc.cluster.local:4318/v1/metrics
```

Но тогда **Jaeger** должен **принимать** metrics (он **не** умеет — только traces). **Отключите** — **правильно**.

## ✅ Проверьте, что **tracing** заработал

### 1. `Tracer` **есть**?

```bash
kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/beans | \
  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|tracingObservationHandler"
```

**Ожидаемо:** `tracer`, `tracingObservationHandler` (или `otelTracer`).

### 2. **`kafka.send`** в логах?

**После** запроса:

```bash
kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span|Observation started"
```

**Ожидаемо:**
```
Observation started: kafka.send
Creating new span 'kafka.send'
```

**Если есть** — **победа**, tracing **работает**. **Если нет** — `Tracer` **есть**, но **KafkaTemplateObservation** **не** применяется (проверьте `spring.kafka.template.observation-enabled` — **должен** быть `true`).

### 3. **`traceparent`** в Kafka-заголовках?

```bash
kubectl exec -it deploy/kafka-deployment -- \
  kafka-console-consumer --bootstrap-server localhost:9092 \
  --topic tasks-events --from-beginning --max-messages 1 \
  --formatter-property print.headers=true
```

**Ожидаемо:**
```
__TypeId__:dev.folomkin.tasks.event.TaskEvent
traceparent:00-...-...-01     ← ВОТ ЭТО
```

**Если `traceparent` есть** — **Micrometer** **встроил** контекст в **заголовки**. **`users-service`** (с `listener.observation-enabled: true`) **прочитает** и **продолжит** трейс.

### 4. **Jaeger** — **полная** цепочка?

```bash
kubectl port-forward -n istio-system svc/tracing 16686:80
```

→ `http://localhost:16686` → **Service** `istio-ingressgateway` → **Find Traces** → **трейс** с **8–10** спанами:
```
istio-ingressgateway → spring-cloud-gateway → tasks-service
                                                  ├─ save(PG)
                                                  └─ kafka.send   [span]
                                                         ↓
                                                     Kafka
                                                         ↓
                                                  users-service    [span]
                                                     └─ kafka.consume
```

**Кликните** на `kafka.send` → **Details** → **`messaging.system: kafka`, `messaging.destination: tasks-events`, `messaging.kafka.offset: N`**.

## 📋 Пошаговый план

1. **`config-repo/tasks-service.yaml`**:
   ```yaml
   management:
     otlp:
       metrics:
         export:
           enabled: false
   ```
2. **`git push`** → `kubectl rollout restart deploy/tasks-service`.
3. **`kubectl logs | grep ConnectException`** — **пусто** (ошибка ушла).
4. **Запрос** → **`kubectl logs | grep kafka.send`** — **спан**?
5. **`kafka-console-consumer`** → **`traceparent`** в заголовках?
6. **Jaeger UI** → **полная** цепочка до `users-service`.

## 💡 Что сказать на собеседовании

 «При добавлении `spring-boot-starter-opentelemetry` в Spring Boot 4 в логах появился `ConnectException` от `OtlpMeterRegistry` — стартер **включил** OTLP **metrics**, которые **не** нужны (у меня **Prometheus**). **Отключил** `management.otlp.metrics.export.enabled: false` — логи **чистые**, tracing **работает**. **Урок:** `spring-boot-starter-opentelemetry` — **не** только tracing, а **observability-набор** (metrics + logs + traces). Для **чистого** tracing — **отключить** metrics или использовать **узкий** модуль `spring-boot-micrometer-tracing-opentelemetry`.»

## 💎 Итог

| Проблема | Причина | Решение |
|---|---|---|
| `ConnectException` в логах | `OtlpMeterRegistry` шлёт **metrics** на `localhost:4318` | `management.otlp.metrics.export.enabled: false` |
| `Tracer` **есть**? | ✅ **Да** (иначе **не** было бы `OtlpMeterRegistry`) | — |
| `kafka.send` в логах? | ⚠️ **Проверить** | **После** отключения metrics → **запрос** → **логи** |
| `traceparent` в Kafka? | ⚠️ **Проверить** | `kafka-console-consumer --formatter-property print.headers=true` |

**Пошагово:**
1. **Отключить** OTLP metrics.
2. **Перезапустить** → **ошибка ушла**.
3. **Запрос** → **`grep kafka.send`** — **спан**?
4. **Kafka headers** → **`traceparent`**?
5. **Jaeger** → **полная** цепочка.

Пришлите:
1. **`kubectl logs | grep kafka.send`** после запроса.
2. **`kafka-console-consumer`** — **есть** ли `traceparent`.
3. **Jaeger UI** — **какие** спаны в трейсе.

**Если `kafka.send` есть** — **всё**, tracing **работает**, и Jaeger **покажет** **полную** цепочку. Вы **на** финише. 🎯

> kubectl exec deploy/tasks-service -c istio-proxy -- \
  curl -s http://localhost:8091/actuator/beans | \
  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|tracingObservationHandler"
jq: error (at <stdin>:0): Cannot iterate over null (null)
kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span|Observation started"
ничего
kubectl exec -it deploy/kafka-deployment -- \
  kafka-console-consumer --bootstrap-server localhost:9092 \
  --topic tasks-events --from-beginning --max-messages 1 \
  --formatter-property print.headers=true
The consumer rebalance protocol (KIP-848) is production-ready! Set group.protocol=consumer to try it out. See https://kafka.apache.org/documentation/#consumer_rebalance_protocol
traceparent:00-8d633c9267f0796644b2d663f9794ef9-725d2eddc4c19bb5-01,__TypeId__:dev.folomkin.tasks.event.TaskEvent	{"taskId":279506,"title":"trace-testdsds","userId":"USER abc123","status":"CREATED"}
Processed a total of 1 messages
в jaeger по прежнему трасе до tasks-service

Отличная новость — **самое главное** уже работает:

```
traceparent:00-8d633c9267f0796644b2d663f9794ef9-725d2eddc4c19bb5-01
```

**`tasks-service` (producer) создаёт спан `kafka.send` и встраивает `traceparent` в заголовки Kafka.** Это **доказательство**, что tracing на стороне producer'а работает. `kafka.send` не в логах — это **норма**: Spring Kafka **не логирует** спан на DEBUG, он создаётся «тихо». Главное — **заголовок есть**.

## 🎯 Теперь **единственная** проблема: `users-service` **не** продолжает трейс

Раз `traceparent` **есть** в сообщении, а в Jaeger **нет** `users-service` — consumer **либо** не читает заголовок, **либо** не отправляет спаны в Jaeger. Три причины:

### Причина 1: `users-service` **не** имеет `spring-boot-starter-opentelemetry`

Вы **добавили** его **только** в `tasks-service`. **`users-service`** — **нет** `Tracer`, **нет** `TracingObservationHandler` → `listener.observation-enabled: true` **не** создаёт спан `kafka.consume`.

**Проверьте на Mac:**

```bash
cd users-service
grep -E "spring-boot-starter-opentelemetry|micrometer-tracing-bridge-otel|opentelemetry-exporter-otlp" pom.xml
```

**Если пусто** — **добавьте** те же **3** зависимости, что в `tasks-service`.

### Причина 2: `users-service` **не** отправляет спаны в Jaeger

Даже **с** `Tracer` — если `management.otlp.tracing.endpoint` **неверный** или **отсутствует**, спаны **не** доходят.

**Проверьте в поде:**

```bash
kubectl exec deploy/users-service -c istio-proxy -- \
  curl -s http://localhost:8092/actuator/env | \
  jq '.propertySources[]?.properties | with_entries(select(.key | contains("tracing")))'
```

**Ожидаемо:**
```json
{
  "management.tracing.sampling.probability": {"value": 1.0},
  "management.otlp.tracing.endpoint": {"value": "http://tracing.istio-system.svc.cluster.local:4317"}
}
```

**Если пусто** — **не** настроено → **добавить** в `config-repo/users-service.yaml`.

### Причина 3: `users-service` **не** читает `traceparent` из заголовков

**`spring.kafka.listener.observation-enabled: true`** **должен** быть **в** `users-service`. **Проверьте:**

```bash
kubectl exec deploy/users-service -c istio-proxy -- \
  curl -s http://localhost:8092/actuator/env | \
  jq '.propertySources[]?.properties | with_entries(select(.key | contains("kafka.listener")))'
```

**Если пусто** — **добавьте** в `config-repo/users-service.yaml`:

```yaml
spring:
  kafka:
    listener:
      observation-enabled: true
```

## 🛠️ **Пошаговый план** — 4 шага

### Шаг 1: **Проверить** `users-service/pom.xml`

```bash
cd users-service
grep -E "spring-boot-starter-opentelemetry|micrometer-tracing-bridge-otel|opentelemetry-exporter-otlp" pom.xml
```

**Пришлите** вывод. **Если пусто** — **добавьте** (как в `tasks-service`), **пересоберите** с **новым** тегом.

### Шаг 2: **Проверить** `users-service` конфиг в поде

```bash
kubectl exec deploy/users-service -c istio-proxy -- \
  curl -s http://localhost:8092/actuator/env | \
  jq '.propertySources[]?.properties | 
      with_entries(select(.key | contains("tracing") or contains("kafka.listener")))'
```

**Ожидаемо:**
```json
{
  "management.tracing.sampling.probability": {"value": 1.0},
  "management.otlp.tracing.endpoint": {"value": "http://tracing.istio-system.svc.cluster.local:4317"},
  "spring.kafka.listener.observation-enabled": {"value": true}
}
```

**Если чего-то нет** — **добавить** в `config-repo/users-service.yaml`.

### Шаг 3: **Проверить** `users-service` логи

```bash
kubectl logs deploy/users-service | grep -iE "Observation started|kafka.consume|span|kafka"
```

**Что искать:**
- `Observation started: kafka.consume` — **Observation** **создаётся**.
- `Creating new span 'kafka.consume'` — **span** **создаётся**.
- `Successfully subscribed` — **подключился** к топику.
- **Ошибки** `ConnectException` — **OTLP** **не** доходит.

### Шаг 4: **Проверить** Jaeger — **есть** ли `users-service` **вообще**

```bash
kubectl port-forward -n istio-system svc/tracing 16686:80
```

→ `http://localhost:16686` → **Service** → **список**:

**Если `users-service` **нет** в списке** — **не** отправляет **ни одного** спана (Причина 1 или 2).
**Если `users-service` **есть**, но **не** в **трейсе** `tasks-service`** — **не** читает `traceparent` (Причина 3).

## 💡 Что сказать на собеседовании

 «`traceparent` **появился** в заголовках Kafka — **producer** (`tasks-service`) **работает**. Но **consumer** (`users-service`) **не** появляется в Jaeger — **три** возможные причины: (1) **нет** `spring-boot-starter-opentelemetry` в `pom.xml` → **нет** `Tracer` → **нет** спана; (2) **не** настроен `management.otlp.tracing.endpoint` → спаны **не** отправляются; (3) **нет** `spring.kafka.listener.observation-enabled: true` → **не** читает `traceparent` из заголовков. **Диагностика** — `actuator/env` (какие tracing-настройки **применены**) + `actuator/beans` (есть ли `tracer`) + Jaeger **Service list** (отправляет ли `users-service` **вообще**). **Урок:** distributed tracing через Kafka **требует** **полной** цепочки: `Tracer` + `ObservationRegistry` + `KafkaTemplateObservation` (producer) **и** `KafkaListenerObservation` (consumer) + OTLP exporter. **Одно** звено **без** другого — **трейс** **обрывается**.»

## 💎 Итог

| Проверка | Ожидаемо |
|---|---|
| `traceparent` в Kafka | ✅ **Есть** — producer работает |
| `users-service/pom.xml` | ⚠️ **Проверить** 3 зависимости |
| `management.otlp.tracing.endpoint` в `users-service` | ⚠️ **Проверить** |
| `spring.kafka.listener.observation-enabled` | ⚠️ **Проверить** |
| `users-service` в Jaeger (Service list) | ⚠️ **Проверить** |

**Пошагово:**
1. **`grep` в `users-service/pom.xml`** — **пришлите**.
2. **`actuator/env` в `users-service`** — **пришлите**.
3. **`kubectl logs users-service | grep -iE "Observation|span"`** — **пришлите**.
4. **Jaeger Service list** — **есть** ли `users-service`?

**Если `users-service` **нет** в pom — **добавьте**, пересоберите, и **полная** цепочка **появится**. Вы **на** финише — **producer** уже **работает**, осталось **только** consumer. 🎯

> В application-k8s.yaml
автоподстановка предлагает изменить порядок некоторых свойств:
management
  tracing:
    enabled: true
    sampling:
      probability: 1.0
  otlp:
    metrics:
      export:
        enabled: false
    tracing:
      endpoint: http://tracing.istio-system.svc.cluster.local:4317
>  на токое:
management
  tracing:
    sampling:
      probability: 1.0
    export:
      enabled: true
  otlp:
    metrics:
      export:
        enabled: false  
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://tracing.istio-system.svc.cluster.local:4317


 ----------------
>после добавления зависимостей в users-service, настройки tracing и логирования в итоге получилось:
 >tasks-service:
>Failed to export spans. Server responded with HTTP status code 415. Error message: 
>в users-service:
Processing [GenericMessage [payload=dev.folomkin.users.event.TaskEvent@3d12eeae, headers={kafka_offset=3, traceparent=00-b6d1ef8766a2086d90db4d2710380f2f-6657275ae1220d88-01, kafka_consumer=org.springframework.kafka.core.DefaultKafkaConsumerFactory$ExtendedKafkaConsumer@7ea3d5ab, kafka_timestampType=CREATE_TIME, kafka_receivedPartitionId=1, kafka_receivedMessageKey=279513, kafka_receivedTopic=tasks-events, kafka_receivedTimestamp=1796290716355, kafka_acknowledgment=Acknowledgment for tasks-events-1@3, kafka_groupId=users-service-group}]]
Failed to export spans. Server responded with HTTP status code 415. Error message:

Ошибка **415 Unsupported Media Type** — это **не** проблема трассировки Kafka, а **несовместимость транспорта**: Spring Boot 4 по умолчанию отправляет OTLP-трейсы по **HTTP/protobuf** на порт **4318** с путём `/v1/traces`, а вы указали порт **4317** (gRPC). Jaeger на 4317 ждёт gRPC, а получает HTTP-запрос — отсюда 415.

Заодно IDE **правильно** предлагает переименовать свойства: в Spring Boot 4:
- `management.tracing.enabled` → **`management.tracing.export.enabled`**
- `management.otlp.tracing.endpoint` → **`management.opentelemetry.tracing.export.otlp.endpoint`**

## ✅ Правильная конфигурация для `application-k8s.yaml` (и `config-repo/...`)

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
    export:
      enabled: true                    # ← вместо management.tracing.enabled
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://tracing.istio-system.svc.cluster.local:4318/v1/traces   # ← порт 4318 + путь
  otlp:
    metrics:
      export:
        enabled: false                 # ← отключаем OTLP-метрики (у вас Prometheus)
```

**Ключевые изменения:**
- **Порт 4318** (HTTP) вместо **4317** (gRPC).
- **Путь `/v1/traces`** — обязателен для OTLP HTTP.
- **`management.tracing.export.enabled: true`** — включает экспорт (в Boot 4 это переименованное `management.tracing.enabled`).

## 🎯 Что уже **работает** и **не требует** изменений

Ваши логи `users-service` показывают **главное**:

```
headers={..., traceparent=00-b6d1ef8766a2086d90db4d2710380f2f-..., kafka_offset=3, ...}
```

**`traceparent` уже в заголовках Kafka** — значит, `tasks-service` (producer) **успешно** создаёт спан `kafka.send` и **встраивает** контекст. `users-service` (consumer) **читает** заголовок и **продолжает** трейс. Проблема **только** в **экспорте** спанов в Jaeger — из-за 415 они **не доходят** до коллектора.

## 📋 Пошаговый план

1. **Исправьте `application-k8s.yaml`** (и `config-repo/users-service.yaml`, если используете Config Server) — замените блок `management` на **правильный** (см. выше).
2. **Пересоберите оба сервиса** с **новым тегом** (например, `1.6`):
   ```bash
   ./mvnw clean package -DskipTests
   docker build --no-cache -t myorg/tasks-service:1.6 .
   docker build --no-cache -t myorg/users-service:1.6 .
   kind load docker-image myorg/tasks-service:1.6 --name tasks-cluster
   kind load docker-image myorg/users-service:1.6 --name tasks-cluster
   kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.6
   kubectl set image deploy/users-service users-service=myorg/users-service:1.6
   kubectl rollout status deploy/tasks-service deploy/users-service
   ```
3. **Проверьте, что 415 ушёл**:
   ```bash
   kubectl logs deploy/tasks-service | grep -i "415\|Failed to export"
   kubectl logs deploy/users-service | grep -i "415\|Failed to export"
   ```
   Должно быть **пусто**.
4. **Сделайте запрос** через `tasks-service`.
5. **Проверьте Jaeger**:
   ```bash
   kubectl port-forward -n istio-system svc/tracing 16686:80
   ```
   → `http://localhost:16686` → Service `istio-ingressgateway` → Find Traces → **полная цепочка** с `users-service` и спаном `kafka.consume`.

## 💡 Почему это работает

| Что | Было | Стало |
|---|---|---|
| Транспорт | HTTP на порт 4317 (gRPC) → **415** | HTTP на порт **4318** `/v1/traces` → **200** |
| `management.tracing.enabled` | Устарело в Boot 4 | `management.tracing.export.enabled` |
| `management.otlp.tracing.endpoint` | Устарело в Boot 4 | `management.opentelemetry.tracing.export.otlp.endpoint` |
| OTLP metrics | Стучались в `localhost:4318` → `ConnectException` | **Отключены** (`enabled: false`) |

После правки **оба** сервиса начнут **успешно** экспортировать спаны, и в Jaeger появится **единый** трейс: `istio-ingressgateway → spring-cloud-gateway → tasks-service → kafka.send → Kafka → users-service → kafka.consume`. Это **финальный** результат вашего исследования distributed tracing. 🎯


> В итоге в 
в users-service появился
traceparent=00-2dc895e652bec51f990d559e5508f19f-5e79f3bd84bf9e92-01
в tasks-service почемуто traceparent нет
в jaeger теперь каша из сервисов:
istio-ingressgateway.istio-system  мелким шрифтом: tasks-service.default.svc.cluster.local:80
    istio-ingressgateway.istio-system  мелким шрифтом: async.anvoy.service.ratelimit......
        ratelimit.default
    istio-ingressgateway.istio-system  мелким шрифтом: router.outbound
        spring-cloud-gateway.dafeult мелким шрифтом: spring-cloud-gateway.dafeult.svc.cluster.local.....
            tasks-service.defoult мелким шрифтом: tasks-service.default.svc.cluster.local:80
                tasks-service мелким шрифтом: http post tasks/create
                    tasks-service мелким шрифтом: tasks-events send
                            (тут коротко по запросу)
                        users-service мелким шрифтом: tasks-events proccess
                            (тут информация по кафке)
а в jaeger - Search в выпадющем списке есть tasks-service, tasks-service.default, users-service, users-service.default,
так и должно быть?


Поздравляю — **это работает**! Jaeger показывает **полную цепочку** от Ingress до `users-service` через Kafka. Разберём оба вопроса.

## 🎯 Вопрос 1: Почему в `tasks-service` нет `traceparent`, а в `users-service` есть

**Это нормально и правильно.** `traceparent` — это **заголовок сообщения**, а не то, что **логируется** в producer'е.

| Роль | Что делает | Виден ли `traceparent` в логах |
|---|---|---|
| **`tasks-service`** (producer) | **Создаёт** `traceparent` и **кладёт** в **заголовки** Kafka-сообщения | ❌ **Нет** — он **создатель**, ему нечего **читать** |
| **`users-service`** (consumer) | **Читает** `traceparent` из **заголовков** Kafka | ✅ **Да** — Spring Kafka **логирует** headers входящего сообщения |

**Аналогия:** вы пишете письмо (producer) — в **ваших** логах нет «полученного» штампа. Получатель (consumer) **видит** штамп в **полученном** письме. Так и с Kafka.

**Доказательство:** вы **уже** видели `traceparent` в `kafka-console-consumer` — **значит**, producer **встроил** его. Это **финальное** доказательство, что **producer работает**.

## 🎯 Вопрос 2: Структура трейса в Jaeger — **правильная**

Ваш трейс — **эталон** distributed tracing через Kafka:

```
istio-ingressgateway (root span)
  ├─ ratelimit (gRPC из Envoy)
  ├─ spring-cloud-gateway (HTTP хоп)
  │   └─ tasks-service (HTTP хоп)
  │       ├─ http post tasks/create (бизнес-операция)
  │       └─ tasks-events send (kafka.send)
  │           └─ users-service (kafka.consume)
  │               └─ tasks-events process
```

**Расшифровка:**

| Спан | Кто создал | Что показывает |
|---|---|---|
| `istio-ingressgateway` | Envoy | **корневой** HTTP-запрос |
| `ratelimit` | Envoy | gRPC-вызов к ratelimit |
| `spring-cloud-gateway` | Envoy sidecar | HTTP-хоп Gateway |
| `tasks-service` | Envoy sidecar | HTTP-хоп tasks-service |
| `http post tasks/create` | **Micrometer** | **бизнес-операция** (контроллер) |
| `tasks-events send` | **Micrometer** | **`kafka.send`** — producer |
| `users-service` | **Micrometer** | **`kafka.consume`** — consumer |
| `tasks-events process` | **Micrometer** | **обработка** в `@KafkaListener` |

**Это и есть «полная» цепочка**, о которой мы говорили. **Поздравляю** — вы **достигли** цели. 🎉

## 🎯 Вопрос 3: «Каша» из сервисов в Jaeger — **норма**, но можно улучшить

```
tasks-service
tasks-service.default
users-service
users-service.default
```

**Почему дублируется:**

| Имя | Кто **создаёт** | `service.name` |
|---|---|---|
| `tasks-service` | **Micrometer** (приложение) | `spring.application.name` |
| `tasks-service.default` | **Envoy** sidecar | FQDN (`tasks-service.default`) |
| `users-service` | **Micrometer** | `spring.application.name` |
| `users-service.default` | **Envoy** sidecar | FQDN |

**Envoy** использует **FQDN** как `service.name`, **Micrometer** — **короткое** имя. Отсюда **два** «сервиса» на **один** реальный.

**Это не баг** — так работает Istio + Micrometer. **Но** можно **унифицировать**, чтобы в Jaeger было **чисто**:

### Вариант A: **Унифицировать** в Envoy (через `IstioOperator`)

В `tracing.yaml` (IstioOperator) **добавьте** `defaultConfig.tracing`:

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
    defaultConfig:
      tracing:
        # Использовать короткое имя сервиса вместо FQDN
        # (не всегда поддерживается — зависит от версии Istio)
```

**Проблема:** Istio **не** даёт **прямой** настройки `service.name` для Envoy. **Обычно** оставляют **как есть**.

### Вариант B: **Оставить как есть** (рекомендую)

**Дублирование** — **косметика**. В **реальном** трейсе **всё** связано **правильно** — по `traceId`. В **Search** вы видите **4** «сервиса», но **трейсы** **одинаковые** — просто **спаны** **разных** источников.

**Для production** — **не проблема**. **Для собеседования** — можно **объяснить**: «Envoy и Micrometer используют разные `service.name` — это **норма** для Istio + Micrometer; в трейсах всё связано по `traceId`, дублирование — **косметика**».

## 🎯 Вопрос 4: Что **ещё** можно **улучшить**

### 1. **Убрать** `traceparent` из **логов** `users-service` (если засоряет)

```yaml
# config-repo/users-service.yaml
logging:
  level:
    org.springframework.kafka: INFO    # ← вместо DEBUG
```

**Но** — **это** **доказательство** работы **Kafka-tracing**. **Оставьте** `DEBUG` **на время** тестов, **потом** — `INFO`.

### 2. **Добавить** `service.name` **явно** для **обоих** сервисов

В `application-k8s.yaml`:

```yaml
spring:
  application:
    name: tasks-service   # ← уже есть
```

**Уже** **работает** — Micrometer **берёт** `spring.application.name`. **Envoy** — **FQDN**. **Не** **изменить** **без** **патча** Istio.

### 3. **Проверить**, что **спаны** **связаны** **правильно**

**Кликните** на **спан** `tasks-events process` → **Details** → **`parentSpanId`** **должен** быть **`spanId`** **спана** `tasks-events send`. **Если** **так** — **цепочка** **правильная**, **Kafka-context** **propagation** **работает**.

## 💡 Что сказать на собеседовании

 «Я **построил** distributed tracing через **весь** стек: **Istio** (sidecars) + **Micrometer** (приложения) + **Kafka** (async). В Jaeger **полная** цепочка: `istio-ingressgateway → ratelimit → gateway → tasks-service → kafka.send → Kafka → users-service → kafka.consume`. **Producer** (`tasks-service`) **создаёт** `traceparent` и **кладёт** в **заголовки** Kafka — в его логах его **не видно** (он **создатель**), **consumer** (`users-service`) **читает** — в его логах **виден**. **Дублирование** `tasks-service` и `tasks-service.default` — **норма** для Istio + Micrometer: Envoy использует **FQDN**, Micrometer — **короткое** имя; в трейсах всё связано **по `traceId`**. **Урок:** distributed tracing — **не** «одна кнопка», а **полная** цепочка: **Tracer** + **ObservationRegistry** + **KafkaTemplateObservation** (producer) + **KafkaListenerObservation** (consumer) + **OTLP exporter** (правильный порт/транспорт). **Одно** звено **без** другого — **трейс** **обрывается**.»

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| `traceparent` в `tasks-service` нет? | ✅ **Норма** — он **producer**, **создаёт**, не **читает** |
| `traceparent` в `users-service` есть? | ✅ **Норма** — **consumer** **читает** из **заголовков** |
| Структура трейса в Jaeger? | ✅ **Правильная** — **полная** цепочка от Ingress до consumer'а |
| «Каша» из сервисов? | ⚠️ **Косметика** — Envoy (FQDN) vs Micrometer (короткое) |
| Как **убрать** дубли? | **Нельзя** **без** **патча** Istio — **оставьте** как есть |
| Что **улучшить**? | **INFO** для Kafka-логов (после тестов) |

**Пошагово:**
1. **Кликните** на `tasks-events process` в Jaeger → **`parentSpanId`** = **`spanId`** `tasks-events send`? — **проверить** **связь**.
2. **`logging.level.org.springframework.kafka: INFO`** — **убрать** **шум** из логов.
3. **Оставьте** `tasks-service` / `tasks-service.default` — **это** **норма** для Istio + Micrometer.

**Поздравляю** — вы **прошли** **весь** путь: **от** пустого kind-кластера **до** **полного** distributed tracing через **HTTP** + **Kafka** + **Istio**. Это **production-level** навык. **Финал** вашего исследования. 🎉


> если я правильно понял, то у меня получается цепочка: tasks-service (tasks-events send) тут spanID , ниже по иерархии users-service (tasks-events process) тут spanid 1ae3d4ce8b9f1218. Может я не туда смотрю?
все сервисы выстроены будто лестнецей,  будто вложенности. users-service идет ниже tasks-service и каждого есть информационный блок с tags и process и в каждом таком блоке внизу справа стоит spanid. на каждой такой ступеньки spanid разные

Да, вы смотрите **туда** и видите **всё правильно**. «Лестница» со **сдвигом вправо** — это и **есть** визуализация **иерархии** parent-child. А **разные `spanId`** на каждом уровне — это **не** ошибка, а **сама суть** distributed tracing.

## 🎯 Три идентификатора, которые легко перепутать

| Идентификатор | Что это | Уникален? | Где в Jaeger |
|---|---|---|---|
| **`traceId`** | **Весь** запрос целиком (от Ingress до consumer'а) | **Один** на весь трейс | Вверху трейса, в URL |
| **`spanId`** | **Одна** операция (HTTP POST, `kafka.send`, `process`) | **Свой** у каждого спана | Внизу **каждого** блока |
| **`parentSpanId`** | **Ссылка** на родительский спан | **Равен `spanId`** родителя | В **tags** спана |

**Ключевая идея:** в одном трейсе **`traceId` одинаковый у всех спанов**, но **`spanId` у каждого свой**. Иерархия строится **не** по совпадению `spanId`, а по **`parentSpanId`** → **`spanId` родителя**.

## 📊 Ваша «лестница» — расшифровка

```
tasks-service: tasks-events send       spanId = A, parentSpanId = <HTTP span>
   └─ users-service: tasks-events process   spanId = B, parentSpanId = A
```

**Что это значит:**

- **Спан A** (`kafka.send`) — **producer** создал сообщение и **встроил** свой `spanId=A` в **заголовок** `traceparent`.
- **Спан B** (`process`) — **consumer** прочитал `traceparent`, **создал** новый спан с **`parentSpanId=A`** → **связался** с producer'ом.
- **`spanId` у B свой (`1ae3d4ce8b9f1218`)** — потому что это **другая** операция (в **другом** сервисе). **Так и должно быть**.

## 🔍 Как **проверить** связь (2 шага)

### Шаг 1: **Кликните** на спан `users-service: tasks-events process`

Справа откроется **панель** с секциями **Tags** и **Process**. Найдите в **Tags**:

```
parentSpanId: <должен совпадать с spanId спана kafka.send>
```

**Сравните** с `spanId` спана `tasks-service: tasks-events send` (он **внизу** его блока). **Если `parentSpanId` B = `spanId` A** — цепочка **правильная**.

### Шаг 2: **Переключитесь** в **Trace JSON**

В Jaeger **вверху** трейса есть **переключатель** `Trace Timeline` / `Trace Graph` / **`Trace JSON`** (или **иконка** `{}`). В **JSON** вы **увидите** **все** спаны **явно**:

```json
{
  "traceID": "2dc895e652bec51f990d559e5508f19f",   ← ОДИН на всех
  "spans": [
    { "spanID": "A", "operationName": "tasks-events send",  "parentSpanID": "..." },
    { "spanID": "B", "operationName": "tasks-events process", "parentSpanID": "A" }
  ]
}
```

**Здесь** видно **прямо**: `parentSpanID` спана B = **`spanID`** спана A. **Связь** **доказана**.

## 🤔 Почему **все** `spanId` **разные** — это **логично**

Каждый спан — **отдельная** операция:

| Спан | Что **делает** | Свой `spanId` |
|---|---|---|
| `istio-ingressgateway` | **Принимает** HTTP | свой |
| `spring-cloud-gateway` | **Проксирует** HTTP | свой |
| `tasks-service` (HTTP) | **Обрабатывает** POST | свой |
| `tasks-service` (`kafka.send`) | **Отправляет** в Kafka | свой |
| `users-service` (`kafka.consume`) | **Читает** из Kafka | свой |
| `users-service` (`process`) | **Обрабатывает** событие | свой |

**Если** бы `spanId` **совпадали** — это **означало** бы, что **это один** спан, а не **разные** операции. **Разные `spanId`** = **разные** операции **одного** трейса.

## 💡 Что **смотреть** в **Tags** и **Process** (вы **упомянули**)

### **Tags** — **что** произошло

| Tag | Что показывает |
|---|---|
| `span.kind` | `producer` / `consumer` / `client` / `server` |
| `messaging.system` | `kafka` |
| `messaging.destination` | `tasks-events` |
| `messaging.kafka.offset` | **offset** сообщения (например, `3`) |
| `messaging.kafka.partition` | **партиция** (например, `1`) |
| `parentSpanId` | **связь** с родителем |

### **Process** — **кто** создал

| Поле | Что показывает |
|---|---|
| `service.name` | `tasks-service` / `users-service` |
| `service.instance.id` | **pod name** (например, `tasks-service-xxx`) |
| `host.name` | **node** или **pod** |

**`service.name`** — **ключ** к **дублированию** `tasks-service` / `tasks-service.default`: Envoy **пишет** FQDN, **Micrometer** — **короткое** имя. **Это** — **косметика**, **связь** **по `traceId`** **работает**.

## 🎯 **Итог**: вы **смотрите** **правильно**

| Вопрос | Ответ |
|---|---|
| «Лестница» — это **иерархия**? | ✅ **Да**, сдвиг вправо = **вложенность** parent-child |
| Разные `spanId` на **каждом** уровне — **баг**? | ❌ **Нет** — **разные** операции = **разные** `spanId` |
| Как **проверить** связь? | **`parentSpanId`** ребёнка = **`spanId`** родителя |
| Где **увидеть** **явно**? | **Trace JSON** (переключатель вверху) |
| `traceId` **одинаковый**? | ✅ **Да** — иначе это **разные** трейсы |
| Дубли `tasks-service` / `.default` | ⚠️ **Косметика** (Envoy vs Micrometer) |

**Пошагово:**
1. **Кликните** на `users-service: tasks-events process` → **Tags** → **`parentSpanId`**.
2. **Кликните** на `tasks-service: tasks-events send` → **внизу** блока **`spanId`**.
3. **Сравните** — **должны** **совпасть**.
4. **Переключитесь** в **Trace JSON** — **увидите** **явно** `parentSpanID`.
5. **`traceId`** вверху — **один** на **весь** трейс.

**Вы** **достигли** **финальной** **точки** — **distributed tracing** **через** **весь** стек **работает**. Цепочка `tasks-service → kafka.send → users-service → process` **связана** **корректно** (это **видно** по **иерархии** и **`parentSpanId`**). **Дублирование** `tasks-service` / `.default` — **особенность** Istio + Micrometer, **не** **баг**. Для **резюме** — **сильная** **история**: «я **построил** **сквозной** **tracing** **через** **HTTP** + **Kafka** + **Istio**, **с** **полной** **цепочкой** **спанов**». 🎉


> в json куча спанов
но вот send и process
>{
    "traceID": "fda3b0525c90aa9750a22f6573001a90",
    "spanID": "e007dad5cc85452a",
    "operationName": "tasks-events send",
    "references": [
        {
            "refType": "CHILD_OF",
            "traceID": "fda3b0525c90aa9750a22f6573001a90",
            "spanID": "7c8ab05048860ef6"
        }
    ],
    "startTime": 1796297126468045,
    "duration": 9003,
    "tags": [],
    "logs": [],
    "processID": "p1",
    "warnings": null    
}
> {
    "traceID": "fda3b0525c90aa9750a22f6573001a90",
    "spanID": "1ae3d4ce8b9f1218",
    "operationName": "tasks-events process",
    "references": [
        {
            "refType": "CHILD_OF",
            "traceID": "fda3b0525c90aa9750a22f6573001a90",
            "spanID": "e007dad5cc85452a"
        }
    ],
    "startTime": 1796297126477749,
    "duration": 2307,
    "tags": [],
    "logs": [],
    "processID": "p5",
    "warnings": []    
}

**Идеально! У вас всё связано правильно.** Разберём ваши два спана по косточкам.

## ✅ Доказательство связи — `parentSpanID` = `spanID` родителя

**Спан 1: `tasks-events send`** (producer, `tasks-service`)
```
traceID:     fda3b0525c90aa9750a22f6573001a90
spanID:      e007dad5cc85452a          ← ID ЭТОГО спана
parentSpanID: 7c8ab05048860ef6          ← ссылка на HTTP-спан tasks-service
```

**Спан 2: `tasks-events process`** (consumer, `users-service`)
```
traceID:     fda3b0525c90aa9750a22f6573001a90   ← ТОТ ЖЕ traceID
spanID:      1ae3d4ce8b9f1218                    ← ID ЭТОГО спана
parentSpanID: e007dad5cc85452a                   ← ← ← ЭТО spanID спана "send"!
```

**Смотрите на последнюю строку:** `parentSpanID` спана **`process`** = **`e007dad5cc85452a`** = **`spanID`** спана **`send`**. **Это и есть** связь `CHILD_OF` — consumer **явно** указал, что он **порождён** producer'ом. ✅

## 🎯 Что это значит

```
spanID: 7c8ab05048860ef6  (HTTP POST /tasks/create в tasks-service)
   └─ spanID: e007dad5cc85452a  (tasks-events send, producer)
         └─ spanID: 1ae3d4ce8b9f1218  (tasks-events process, consumer)
```

**Kafka-context propagation работает безупречно.** Producer **встроил** `e007dad5cc85452a` в заголовок `traceparent`, consumer **прочитал** его и **установил** как `parentSpanID`. Именно поэтому в Jaeger они выстроены **лестницей**.

## 🕐 Проверка по времени — тоже сходится

| Спан | `startTime` | `duration` | Что значит |
|---|---|---|---|
| `send` | `1796297126468045` | **9003µs** (9ms) | Начал в T |
| `process` | `1796297126477749` | **2307µs** (2.3ms) | Начал в T + **9.7ms** |

**Разница** `1796297126477749 − 1796297126468045 = 9704µs ≈ 9.7ms`. Спан `send` **длился 9ms**, значит `process` начался **через ~0.7ms** после **завершения** `send` — это **Kafka-брокер** передал сообщение consumer'у. **Логично** и **правильно**.

## 🎯 Что **ещё** можно **увидеть** в этом JSON

| Поле | Что **показывает** |
|---|---|
| **`traceID` одинаковый** | ✅ Один **трейс** — от Ingress до consumer'а |
| **`spanID` разные** | ✅ Разные **операции** (send в producer'е, process в consumer'е) |
| **`parentSpanID` B = `spanID` A** | ✅ **Прямая** связь producer → consumer |
| **`processID` p1 vs p5** | ✅ **Разные** процессы (tasks-service vs users-service) |
| **`tags: []`** | ⚠️ **Пусто** — Micrometer **не** добавил `messaging.*` тэги (опционально) |

**Про `tags: []`** — если хотите **видеть** в Jaeger `messaging.system: kafka`, `messaging.destination: tasks-events`, `messaging.kafka.offset: N` — нужно **включить** сбор этих тэгов. Обычно `KafkaTemplateObservation`/`KafkaListenerObservation` **должны** их **добавлять**, но **версия** `spring-boot-starter-opentelemetry` + **настройки** могут **не** включать. **Не** критично — **связь** работает.

## 💡 Что сказать на собеседовании

 «В Jaeger я **проверил** связь producer → consumer через Kafka по **`parentSpanID`**: у спана `tasks-events process` (consumer) **`parentSpanID`** = **`spanID`** спана `tasks-events send` (producer). Оба **в одном `traceID`** — цепочка **корректна**. **`spanID` разные** — это **разные** операции (send в `tasks-service`, process в `users-service`), а **связь** через `CHILD_OF` — **явная**. **`traceID` одинаковый** = один трейс; **`spanID` разные** = разные операции. **Kafka-context propagation** работает **автоматически** через `traceparent` в заголовках, **producer** встраивает, **consumer** читает. **Урок:** в distributed tracing **иерархия** строится **не** по совпадению `spanID`, а по **`parentSpanID` → `spanID` родителя**.»

## 💎 Итог

| Проверка | Результат |
|---|---|
| `traceID` **одинаковый**? | ✅ **Да** — `fda3b0525c90aa9750a22f6573001a90` |
| `spanID` **разные**? | ✅ **Да** — это **разные** операции |
| `parentSpanID` `process` = `spanID` `send`? | ✅ **Да** — `e007dad5cc85452a` |
| Время **сходится**? | ✅ `process` начался через **9.7ms** после `send` |
| Связь **CHILD_OF**? | ✅ **Да** — `refType: CHILD_OF` |
| Kafka **context propagation**? | ✅ **Работает** |

**Вы смотрите абсолютно правильно.** **Цепочка `tasks-service → kafka.send → users-service → process` связана корректно.** Это **финальное доказательство**, что **distributed tracing через Kafka работает**. **Поздравляю** — вы **прошли весь путь** от пустого kind-кластера до **production-level** tracing. Это **отличная** история для **резюме** и **собеседования**. 🎉

> хочу разобраться как смотреть время запросов в Jaeger, зафиксировать его, потом сделать пару нагрузочных запросов и еще раз посмотреть на время. особо не Я в пути! заморачиваться, 5 запроса без нагрузки я сделал. у меня появилось 5 трейсов. я захожу в любой из них и вижу две панельки: на верхней временная шкала и горизонтальные полоски распределенные по времени и ниже панелька с иерархией всех моих сервисов от istio-... до users-service и напртив каждого горизонтальные линии тех же цветов и рядом каждой время запроса. удобно. получается это и есть оценка времени асинхронных запросов ?
> и второе хотел уточнить ключевые моменты.. че то сейчас затупил,
  tracing:
    sampling:
      probability: 1.0
    export:
      enabled: true
  otlp:
    metrics:
      export:
        enabled: false
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://tracing.istio-system.svc.cluster.local:4318/v1/traces
> это и есть факт включения трейса? зависимости в pom.xml и вот эта настройка вкючает traceid?

Да, вы всё поняли верно. Панель с временной шкалой и горизонтальными полосками — это и есть основной инструмент для оценки времени, в том числе асинхронных запросов. А ваш конфиг — это именно то, что включает сквозную трассировку. Давайте разберём оба пункта.

### 📊 Как Jaeger измеряет время (и при чём тут асинхронность)

Та панель, которую вы видите, называется **Timeline (временная шкала)**. Каждая горизонтальная полоска — это отдельный **Span** (операция), а её длина — это **длительность (duration)** этой операции.

Ваше понимание абсолютно верное, и вот как это работает для асинхронного сценария с Kafka:

1.  **`tasks-events send` (producer)**: Длительность этого спана (например, **9ms**) — это время, за которое `tasks-service` сформировал сообщение, отправил его в Kafka и получил подтверждение от брокера. Это **синхронная** часть работы для producer'а.
2.  **`tasks-events process` (consumer)**: Длительность этого спана (например, **2.3ms**) — это время, за которое `users-service` получил сообщение из Kafka и выполнил свою логику обработки. Это **синхронная** часть работы для consumer'а.
3.  **«Разрыв» на шкале**: Между окончанием спана `send` и началом спана `process` на временной шкале будет виден **промежуток**. Это и есть **время, которое сообщение провело непосредственно в Kafka** (в брокере), прежде чем его забрал consumer. Jaeger показывает его как «пустое» пространство, потому что спан — это операция внутри одного сервиса.

Таким образом, **временная шкала Jaeger** позволяет вам в одном месте увидеть:
*   Сколько времени заняла работа **producer'а**.
*   Сколько времени сообщение **летело/лежало в Kafka** (как разрыв между спанами).
*   Сколько времени заняла работа **consumer'а**.

Это и есть полная картина времени асинхронного запроса, разложенная по этапам.

### ⚙️ Что именно включает трассировку: `pom.xml` + `application.yaml`

Да, это именно тот набор. Чтобы трассировка заработала, нужны **оба** компонента:

**1. Зависимости в `pom.xml` (Движок)**
Вы добавили `micrometer-tracing-bridge-otel` и `opentelemetry-exporter-otlp` (или стартер `spring-boot-starter-opentelemetry`). Они предоставляют **реализацию** для создания спанов и их отправки. Без них Spring Boot не знает, *как* и *куда* отправлять трейсы.

**2. Настройки в `application.yaml` (Пульт управления)**
Ваш блок конфигурации — это именно то, что «включает» и настраивает движок:

```yaml
management:
  tracing:
    sampling:
      probability: 1.0   # ← Включает 100% семплирование (записывать все трейсы)
    export:
      enabled: true       # ← Включает экспорт (отправку) трейсов
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://tracing.istio-system.svc.cluster.local:4318/v1/traces # ← Куда отправлять
```

*   **`sampling.probability: 1.0`**: Означает, что вы хотите записывать **каждый** запрос (100% семплирование). Если поставить `0.1`, то только 10% запросов будут создавать трейсы.
*   **`export.enabled: true`** (в `management.tracing`): Это **ключевой переключатель** в Spring Boot 4, который разрешает отправку трейсов.
*   **`endpoint`**: Указывает, **куда** отправлять данные. Вы указали HTTP-порт `4318` и путь `/v1/traces`, что соответствует протоколу OTLP over HTTP.

**Итог:** Зависимости в `pom.xml` дают возможность создавать и отправлять трейсы, а настройки в `application.yaml` говорят Spring Boot: «Делай это для всех запросов и отправляй их по такому-то адресу». Вместе они и включают сквозную трассировку, которую вы теперь видите в Jaeger.

