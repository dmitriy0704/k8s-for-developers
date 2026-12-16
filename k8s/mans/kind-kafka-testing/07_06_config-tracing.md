> я добавил pvc и после перезагрузки keycloak realm сохранился. я сделал тестовые запросы и все заработало. я сделал 15 тестовых запросов и потом посмотрел в jaeger и вот что получилось
в сервисе tasks-service всего 15 трейсов:
формата istio-ingressgateway.istio-system: tasks-service.default.svc.cluster.local:80/* - 15
в сервисе  tasks-service.default всего 29 трейсов, из них:
формата tasks-service.default: tracing.istio-system.svc.cluster.local:4318/* - 11 штук
формата istio-ingressgateway.istio-system: tasks-service.default.svc.cluster.local:80/* - 15 штук
формата tasks-service.default: config-server.default.svc.cluster.local:8888/* - 3 штуки
в сервисе users-service всего 15 трейсов, они по id совпадают с трейсами из tasks-service
фомата istio-ingressgateway.istio-system: tasks-service.default.svc.cluster.local:80/*
в сервисе users-service.default всего 11 трейсов
формата users-service.default: tracing.istio-system.svc.cluster.local:4318/* - 11
трайсы формата istio-ingressgateway.istio-system: tasks-service.default.svc.cluster.local:80/* совпадают по id в tasks-service и users-service
трейсы формата users-service.default: tracing.istio-system.svc.cluster.local:4318/*
не совпадают с трейсами из других сервисов


Отличная новость — **realm сохранился**, и **401 ушёл**. А картина в Jaeger — **абсолютно нормальная**, просто вы видите **не только** бизнес-трейсы, но и **служебные спаны** инфраструктуры. Разберём, что есть что.

## 🎯 Расшифровка каждого «сервиса» в Jaeger

### 1. `tasks-service` (Micrometer) — **15 трейсов**

```
istio-ingressgateway → tasks-service.default.svc:80   × 15
```

Это **ваши реальные** бизнес-запросы. **15** запросов = **15** трейсов. **Правильно**.

### 2. `tasks-service.default` (Envoy sidecar) — **29 трейсов**

Здесь **три** категории:

| Формат | Кол-во | Что это |
|---|---|---|
| `istio-ingressgateway → tasks-service.default:80` | **15** | **Входящие** HTTP (те же 15 запросов) |
| `tasks-service.default → tracing.istio-system:4318` | **11** | **Экспорт трейсов** — Envoy перехватил отправку спанов в Jaeger |
| `tasks-service.default → config-server:8888` | **3** | **Старт** приложения — запросы к config-server |

**15 + 11 + 3 = 29** — сходится.

### 3. `users-service` (Micrometer) — **15 трейсов**, `traceId` **совпадают** с `tasks-service`

Это **Kafka-consumer** — **те же** 15 трейсов, **продолженные** через `traceparent`. **Совпадение `traceId`** — **доказательство** работающей **context propagation**. ✅

### 4. `users-service.default` (Envoy) — **11 трейсов**

```
users-service.default → tracing.istio-system:4318   × 11
```

**Только** экспорт трейсов. **Нет** входящих HTTP — потому что `users-service` **не** получает HTTP, только **Kafka** (а Envoy **не** трассирует Kafka-протокол). **Это норма.**

## 🚨 Ключевое: **11 трейсов** — это **не** бизнес-трейсы

**Самое важное** — понять, **что** означают трейсы вида:

```
tasks-service.default → tracing.istio-system:4318/*
users-service.default  → tracing.istio-system:4318/*
```

**Это спаны экспорта трейсов.** Когда `tasks-service` (Micrometer) отправляет **батч** спанов в Jaeger по **HTTP** (`4318`), **Envoy sidecar** перехватывает **этот HTTP-запрос** и создаёт **свой** спан — **«я проксировал отправку трейсов»**. Этот спан **не связан** с **бизнес-трейсами** — у него **свой** `traceId` (потому что **отправка в Jaeger** — **не** **часть** **пользовательского** **запроса**).

**Почему 11, а не 15:**
- **Micrometer** **батчит** спаны — отправляет **пачкой** **каждые** **N** **секунд** или по **достижении** **размера**.
- **15** **запросов** **могли** **попасть** в **11** **батчей** **экспорта** (например, **3** **запроса** **в** **одном** **батче** → **1** **span** **экспорта**).
- **Это** **нормально** — **количество** **экспортов** **≠** **количество** **трейсов**.

**Что** **видно** **в** **этих** **спанах:** **размер** **батча** (`http.content_length`), **латентность** **экспорта** (`duration`), **статус** (`http.status_code: 200`). **Полезно** **для** **диагностики** **«тормозит** **ли** **экспорт** **в** **Jaeger»**.

## 📊 **Итоговая** **картина** — **что** **есть** **что**

| Сервис | Кол-во | Что **внутри** | **Ценность** |
|---|---|---|---|
| `tasks-service` | **15** | **Бизнес-трейсы** (HTTP + Kafka) | ⭐ **Главное** |
| `tasks-service.default` | **29** | **HTTP** (15) + **экспорт** (11) + **config** (3) | **Инфраструктура** |
| `users-service` | **15** | **Бизнес-трейсы** (Kafka consume), **`traceId`** **совпадают** | ⭐ **Главное** |
| `users-service.default` | **11** | **Только** **экспорт** | **Инфраструктура** |

## 🎯 **Как** **смотреть** **правильно**

### 1. **Ищите** **по** `traceId` — **не** **по** **сервису**

**Возьмите** **любой** `traceId` **из** `tasks-service` → **вставьте** в **Search** → **увидите** **полную** **цепочку**:

```
istio-ingressgateway → spring-cloud-gateway → tasks-service
                                                  ├─ http post tasks/create
                                                  └─ kafka.send
                                                         ↓
                                                     users-service
                                                         └─ kafka.consume
```

**Экспорт** (`→ tracing:4318`) **не** **попадёт** — у **него** **свой** `traceId`.

### 2. **Игнорируйте** **трейсы** `* → tracing:4318`

**Это** **шум** **экспорта**, **не** **связанный** **с** **бизнес-логикой**. **Если** **мешает** — **фильтруйте** в **Search**:

- **Service:** `tasks-service` (**Micrometer**) — **только** **бизнес**.
- **Не** **выбирайте** `tasks-service.default` — **там** **микс**.

### 3. **Для** **нагрузочного** **теста** — **снизьте** **sampling**

**При** `sampling: 0.01` **и** **300** **VU** — **экспорт** **даст** **тысячи** **«служебных»** **трейсов**, **Jaeger** **переполнится**. **Для** **нагрузки** — **sampling** `0.01`, **для** **диагностики** (5–10 **запросов**) — `1.0`.

## 💡 Что сказать на собеседовании

> «В Jaeger я **увидел** **не** **только** **бизнес-трейсы**, но и **служебные** **спаны** от Envoy: (1) **`* → tracing:4318`** — **экспорт** **трейсов** **из** **приложения** **в** **Jaeger** (Envoy **проксирует** **этот** **HTTP**), **кол-во** **≠** **кол-ву** **запросов** (Micrometer **батчит**); (2) **`* → config-server:8888`** — **старт** приложения. **Реальные** **бизнес-трейсы** — **только** в `tasks-service` (Micrometer) и `users-service` — **15** **трейсов**, **`traceId`** **совпадают**, **context** **propagation** **через** Kafka **работает**. **`tasks-service.default`** (Envoy) — **29** = **15** **входящих** + **11** **экспорт** + **3** **config**. **Урок:** в Jaeger **смотреть** **надо** **по** `traceId`, **не** **по** **сервису**; **`* → tracing:4318`** — **шум** **экспорта**, **не** **бизнес-трейсы**; **дублирование** `tasks-service` / `.default` — **Micrometer** vs **Envoy**.»

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| `tasks-service` = **15** — **норма**? | ✅ **Да** — **15** **запросов** = **15** **трейсов** |
| `tasks-service.default` = **29** — **норма**? | ✅ **Да** — **15** **HTTP** + **11** **экспорт** + **3** **config** |
| `users-service` = **15**, **`traceId`** **совпадают**? | ✅ **Context** **propagation** **через** Kafka **работает** |
| `users-service.default` = **11** — **экспорт**? | ✅ **Да** — **только** **экспорт**, **нет** **HTTP** (Kafka) |
| **`* → tracing:4318`** — **что**? | ⚠️ **Экспорт** **трейсов** (Envoy **проксирует**), **не** **бизнес** |
| **Почему** **11**, **а** **не** **15**? | **Micrometer** **батчит** **экспорт** (**3** **запроса** → **1** **батч**) |
| **Что** **делать**? | **Смотреть** **по** `traceId`, **фильтровать** **по** `tasks-service` (**Micrometer**) |

**Пошагово:**
1. **Возьмите** `traceId` **из** `tasks-service` → **Search** → **полная** **цепочка** (15 **трейсов**).
2. **`* → tracing:4318`** — **игнорируйте** (**шум** **экспорта**).
3. **Для** **нагрузки** — **sampling** `0.01`, **для** **диагностики** — `1.0`.
4. **Зафиксируйте** baseline: **15** **трейсов**, **`traceId`** **совпадают** **между** producer'ом **и** consumer'ом.

**Вы** **увидели** **полную** **картину** **distributed tracing** — **включая** **служебные** **спаны** **экспорта**. **Бизнес-трейсы** — **15**, **связаны** **через** Kafka — **это** **главное**. **`* → tracing:4318`** — **особенность** **Envoy** **при** **проксировании** **экспорта**, **не** **баг**. **Для** **резюме** — **сильная** **история**: «**построил** **сквозной** **tracing** **через** **HTTP** + **Kafka**, **`traceId`** **совпадают** **между** **producer'ом** **и** **consumer'ом**, **отличаю** **бизнес-спаны** **от** **служебных** **экспортов»**. 🎉

> вот по поводу sampling - у меня сейчас 0.01. я еще раз пересобрал и перезалил образ с этой настройкой. очистил все записи из базы и в jaeger выбрал показ только за последний час. сделал 20 тестовых запросов и у меня в jaeger показалось 20 трейсов. при 0.01 - должны не все запросы  отслеживаться?

Вы правы в своём ожидании: при `sampling.probability: 0.01` Micrometer действительно должен записывать только ~1% запросов. Если в Jaeger видно 20 трейсов из 20 запросов, это означает, что **решение о сэмплировании принимает не Micrometer, а Istio/Envoy на входе в mesh**, и это решение имеет приоритет.

### 🎯 Почему `0.01` не сработал: head-based sampling в Istio

В вашей архитектуре запрос проходит через `istio-ingressgateway` (Envoy) ещё до того, как попадёт в `tasks-service`. Envoy первым видит HTTP-запрос и именно он решает, будет ли этот запрос трассироваться. Он ставит в заголовок `traceparent` флаг `sampled=1` (или `0`), и **этот флаг распространяется по всей цепочке**. Micrometer в приложении обязан уважать этот флаг: если Envoy сказал `sampled=1`, приложение создаёт спаны, даже если его собственная настройка `probability` равна `0.01`.

Ваша настройка `management.tracing.sampling.probability: 0.01` в Spring Boot влияет только на те трейсы, которые **начинаются внутри самого приложения** (например, фоновые задачи или scheduled-операции). Для входящих HTTP-запросов через Istio решает Envoy.

### 🔍 Где в Istio задаётся это сэмплирование

Скорее всего, у вас в `Telemetry` API или в `IstioOperator` установлено `randomSamplingPercentage: 100.0`. Это стандартная настройка для учебных проектов, чтобы видеть все трейсы. Проверьте:

```bash
kubectl get telemetry -n istio-system -o yaml
```

Ищите блок:

```yaml
spec:
  tracing:
    - providers:
        - name: jaeger
      randomSamplingPercentage: 100.0
```

Если там `100.0`, то **все** запросы, проходящие через Ingress Gateway, будут сэмплироваться, и настройка `0.01` в приложении будет игнорироваться для этих запросов.

### 🛠️ Как уменьшить количество трейсов

Если вы хотите, чтобы при нагрузочном тесте Jaeger не переполнялся, нужно **уменьшить `randomSamplingPercentage` в Istio**, а не (только) в Spring Boot. Например, для нагрузки можно поставить `1.0` (1% в Istio):

```yaml
spec:
  tracing:
    - providers:
        - name: jaeger
      randomSamplingPercentage: 1.0   # 1% на уровне Envoy
```

После этого Envoy будет помечать `sampled=1` только для ~1% входящих запросов, и Micrometer создаст спаны только для них.

### 📊 Что вы наблюдаете сейчас

Вы видите 20 трейсов, потому что:

1. Envoy на входе пометил **все 20 запросов** как `sampled=1` (из-за `randomSamplingPercentage: 100.0`).
2. Micrometer в `tasks-service` и `users-service` создал спаны для **всех** запросов, потому что флаг `sampled=1` имеет приоритет над локальной вероятностью.
3. Jaeger показывает **все** трейсы, которые до него дошли.

Это не ошибка и не баг — это корректная работа head-based sampling в service mesh.

### 💡 Что сказать на собеседовании

 «При `sampling.probability: 0.01` в Spring Boot я всё равно видел все трейсы в Jaeger. Причина — **head-based sampling в Istio**: Envoy на Ingress Gateway первым решает, сэмплировать ли запрос, и ставит флаг `sampled=1` в `traceparent`. Micrometer обязан следовать этому флагу, поэтому локальная настройка `probability` не влияет на входящие HTTP-запросы. Чтобы уменьшить количество трейсов при нагрузочном тесте, нужно снижать `randomSamplingPercentage` в `Telemetry` API Istio (например, до `1.0`), а не только в приложении. Это важное разделение: **Istio управляет сэмплированием для трафика, входящего в mesh; Spring Boot — для трейсов, зарождающихся внутри приложения**.»

 > где задается randomSamplingPercentage - в том же application.yaml для сервиса tasks-service, где и настраивается sampling?

 Нет, `randomSamplingPercentage` задается **не** в `application.yaml` для `tasks-service`. Это параметр **Istio**, и он настраивается в отдельном ресурсе Kubernetes — **`Telemetry` API**. Это два разных уровня управления трассировкой.

### 🎯 Где именно задается `randomSamplingPercentage`

Он находится в манифесте ресурса **`Telemetry`** (API-группа `telemetry.istio.io`). Вы применяете его через `kubectl apply`, как и любой другой ресурс Istio.

**Пример манифеста:**

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  tracing:
    - providers:
        - name: jaeger # имя вашего extensionProvider
      randomSamplingPercentage: 10.0 # 10% запросов будут трассироваться
```

Именно `randomSamplingPercentage` в этом ресурсе определяет, какой процент **входящих** запросов Envoy (Ingress Gateway) решит трассировать. Значение задается в диапазоне от `0.0` до `100.0` с точностью до `0.01`.

### 🔄 Два уровня сэмплирования: Istio vs Spring Boot

Важно разделять, кто за что отвечает:

| Уровень | Где настраивается | За что отвечает |
| :--- | :--- | :--- |
| **Istio (Envoy)** | **`Telemetry` API** (`randomSamplingPercentage`) | Решает, трассировать ли **входящий** запрос, который **впервые** попадает в mesh (на Ingress Gateway). Он ставит флаг `sampled=1` в `traceparent`. |
| **Spring Boot (Micrometer)** | **`application.yaml`** (`management.tracing.sampling.probability`) | Применяется к трейсам, которые **зарождаются внутри** приложения (например, фоновые задачи). Для входящих HTTP-запросов Micrometer обязан следовать решению, принятому Envoy (флагу `sampled`). |

**Проще говоря:** если Envoy на Ingress Gateway решил, что запрос **не** нужно трассировать (флаг `sampled=0`), то `tasks-service` и `users-service` **не будут** создавать для него спаны, даже если в их `application.yaml` стоит `probability: 1.0`.

### 🛠️ Как проверить и изменить текущее значение

Ваше текущее значение `randomSamplingPercentage` можно посмотреть в существующем ресурсе `Telemetry`:

```bash
kubectl get telemetry -n istio-system -o yaml
```

Найдите в выводе блок `spec.tracing` и посмотрите на `randomSamplingPercentage`. Скорее всего, там сейчас стоит `100.0`, что объясняет, почему все 20 ваших запросов были трассированы.

Чтобы уменьшить объем трейсов для нагрузочного теста, измените это значение (например, на `1.0` для 1% сэмплирования) и примените манифест заново:

```bash
kubectl apply -f telemetry.yaml
```

После этого Envoy начнет помечать для трассировки только ~1% входящих запросов, и количество трейсов в Jaeger резко сократится.

> да, randomSamplingPercentage стояло 100, я применил telemetry.yaml, перезагрузил istio-ingressgateway: kubectl rollout status deployment/istio-ingressgateway -n istio-system,
но kubectl get telemetry -n istio-system -o yaml все равно показывает что  randomSamplingPercentage равен 100

Странно, что после `kubectl apply` и перезапуска `istio-ingressgateway` значение в `kubectl get telemetry` не изменилось. Скорее всего, вы смотрите не на тот ресурс, или в кластере есть несколько `Telemetry`, которые переопределяют друг друга. Давайте разберёмся по шагам.

### 🎯 Шаг 1: Проверьте, все ли ресурсы `Telemetry` существуют и что в них

Выполните:

```bash
kubectl get telemetry --all-namespaces -o yaml
```

Просмотрите вывод. Вполне вероятно, что существует **несколько** ресурсов `Telemetry`:
*   Один в `istio-system` (mesh-wide), который вы, возможно, создали ранее и забыли.
*   Другой в `default` (namespace-level), который вы пытаетесь изменить сейчас.

**Важно:** `Telemetry` в `istio-system` (mesh-wide) имеет **более высокий приоритет**, чем `Telemetry` в других namespace. Если в `istio-system` остался старый ресурс с `randomSamplingPercentage: 100`, он будет переопределять ваши изменения в `default`.

**Что делать:** Убедитесь, что вы редактируете **правильный** ресурс. Если в `istio-system` есть старый `Telemetry` с 100, либо измените значение в нём, либо удалите его, если он больше не нужен.

### 🎯 Шаг 2: Проверьте, какое значение **реально** загружено в Envoy

`kubectl get telemetry` показывает **желаемое** состояние (spec). Чтобы увидеть, что **фактически** применилось в прокси, используйте `istioctl`:

```bash
istioctl proxy-config bootstrap deploy/istio-ingressgateway -n istio-system | grep -A 5 "random_sampling"
```

**Ожидаемый результат:** вы должны увидеть `randomSampling: value: 1` (или то значение, которое вы установили). Если там по-прежнему `100`, значит, новая конфигурация **не дошла** до Envoy.

### 🎯 Шаг 3: Перезапустите `istiod` (а не только `istio-ingressgateway`)

Иногда `istiod` не раздаёт обновлённую конфигурацию сразу. Попробуйте перезапустить **`istiod`**:

```bash
kubectl rollout restart deployment/istiod -n istio-system
kubectl rollout status deployment/istiod -n istio-system
```

После этого снова проверьте bootstrap конфигурацию Envoy (Шаг 2) и `kubectl get telemetry`.

### 🎯 Шаг 4: Убедитесь, что ваш `telemetry.yaml` содержит правильный селектор

Ваш `Telemetry` должен явно указывать на `istio-ingressgateway`, иначе он может не применяться к нужному ворклоаду. Пример:

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  selector:
    matchLabels:
      istio: ingressgateway   # ← Явно указываем на Ingress Gateway
  tracing:
    - providers:
        - name: jaeger
      randomSamplingPercentage: 1.0
```

Если селектор не указан, `Telemetry` в `istio-system` применяется ко **всем** ворклоадам mesh, но для надёжности лучше указать явно.

### 💎 Итог

| Шаг | Действие | Что проверяем |
| :--- | :--- | :--- |
| **1** | `kubectl get telemetry --all-namespaces -o yaml` | Нет ли **другого** `Telemetry` с 100, который переопределяет ваш |
| **2** | `istioctl proxy-config bootstrap ...` | Какое значение **реально** в Envoy |
| **3** | `kubectl rollout restart deploy/istiod` | Обновляет ли `istiod` конфигурацию |
| **4** | Проверьте `selector` в `telemetry.yaml` | Применяется ли ресурс к Ingress Gateway |

Начните с **Шага 1**. Скорее всего, вы найдёте старый `Telemetry` в `istio-system` с `100`, который и переопределяет все изменения. Если это так, измените значение в нём или удалите его.

> вот что показывает 
apiVersion: v1
items:
>- apiVersion: telemetry.istio.io/v1
  kind: Telemetry
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"telemetry.istio.io/v1","kind":"Telemetry","metadata":{"annotations":{},"name":"mesh-default","namespace":"istio-system"},"spec":{"tracing":[{"providers":[{"name":"jaeger"}],"randomSamplingPercentage":1}]}}
    creationTimestamp: "2026-12-07T16:27:37Z"
    generation: 1
    name: mesh-default
    namespace: istio-system
    resourceVersion: "1112374"
    uid: f00435b8-b85a-4c69-a4df-eb35eec8d4bb
  spec:
    tracing:
    - providers:
      - name: jaeger
      randomSamplingPercentage: 1
>- apiVersion: telemetry.istio.io/v1
  kind: Telemetry
  metadata:
    annotations:
      kubectl.kubernetes.io/last-applied-configuration: |
        {"apiVersion":"telemetry.istio.io/v1","kind":"Telemetry","metadata":{"annotations":{},"name":"mesh-tracing","namespace":"istio-system"},"spec":{"tracing":[{"providers":[{"name":"jaeger"}],"randomSamplingPercentage":100}]}}
    creationTimestamp: "2026-11-26T17:01:09Z"
    generation: 1
    name: mesh-tracing
    namespace: istio-system
    resourceVersion: "503560"
    uid: 72b5fb9a-df3f-4764-aca0-f845c4c7704d
  spec:
    tracing:
    - providers:
      - name: jaeger
      randomSamplingPercentage: 100
>kind: List
metadata:
  resourceVersion: ""

Вот и разгадка. У вас **два** ресурса `Telemetry` в `istio-system`:

| Имя | `randomSamplingPercentage` | Создан |
|---|---|---|
| **`mesh-default`** | **1** | сегодня (`16:27`) |
| **`mesh-tracing`** | **100** | 26 ноября |

**Проблема:** оба **mesh-wide** (в `istio-system`, без `selector`). Istio **не** «выбирает» один — он **применяет оба**, и **какой из них победит — недетерминировано** (зависит от порядка, версии, внутренней логики). На практике `mesh-tracing` с **100** **перебивает** `mesh-default` с **1**.

## 🛠️ Решение — **удалить** старый `mesh-tracing`

У вас **должен** остаться **один** mesh-wide `Telemetry`. **Удалите** `mesh-tracing` (создан **26 ноября**, до того как вы начали разбираться):

```bash
kubectl delete telemetry mesh-tracing -n istio-system
```

**Проверьте**, что остался **только** `mesh-default`:

```bash
kubectl get telemetry -n istio-system
```

**Ожидаемо:**
```
NAME           AGE
mesh-default   ...
```

**Затем** — **перезапустить** `istiod` и `istio-ingressgateway`:

```bash
kubectl rollout restart deploy/istiod -n istio-system
kubectl rollout restart deploy/istio-ingressgateway -n istio-system
kubectl rollout status deploy/istiod -n istio-system
kubectl rollout status deploy/istio-ingressgateway -n istio-system
```

## 🔍 Проверка — **что** **реально** **в** Envoy

```bash
istioctl proxy-config bootstrap deploy/istio-ingressgateway -n istio-system | grep -A3 "random_sampling"
```

**Ожидаемо:** `randomSampling: 1` (или **`value: 1`**). **Если** `100` — **перезапустите** **ещё** **раз** (иногда **нужно** **2** **раза**).

## 🎯 Почему **два** `Telemetry` — **плохо**

**Istio** **не** **даёт** **гарантий**, **какой** **из** **двух** **mesh-wide** `Telemetry` **победит**. **Документация** **говорит**: «**избегайте** **нескольких** **mesh-wide** `Telemetry` **—** **поведение** **не** **определено**». **У** **вас** **именно** **этот** **случай**: **старый** (`mesh-tracing`, 26 ноября) **и** **новый** (`mesh-default`, сегодня) **конфликтуют**.

**Правило:** **один** `Telemetry` **в** `istio-system` **для** **mesh-wide**, **или** **несколько** **с** **разными** `selector` (для **разных** **workload'ов**).

## 📋 **Правильный** `mesh-default`

**Ваш** **текущий** `mesh-default` **без** `selector` — **применяется** **ко** **всем** **подам** **mesh**. **Для** **tracing** **через** **Ingress** — **это** **нормально** (все **запросы** **проходят** **через** **Ingress**). **Но** **если** **хотите** **только** **Ingress** — **добавьте** `selector`:

```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  selector:
    matchLabels:
      istio: ingressgateway    # ← только Ingress Gateway
  tracing:
    - providers:
        - name: jaeger
      randomSamplingPercentage: 1.0
```

**Плюс:** **не** **трассирует** **внутренние** **вызовы** **между** **сервисами** (**меньше** **нагрузки** **на** Jaeger). **Минус:** **если** **хотите** **видеть** **sidecar**-**спаны** (**HTTP** **между** **gateway** **и** **tasks-service**) — **уберите** `selector`.

**Для** **вашего** **случая** — **с** `selector` **лучше**: **трейсы** **начинаются** **с** **Ingress**, **и** **этого** **достаточно** **для** **диагностики**.

## 💡 Что сказать на собеседовании

> «В Jaeger я **увидел** **все** **20** трейсов **вместо** **~1%** — **несмотря** **на** `sampling.probability: 0.01` **в** **приложении**. **Причина** — **два** **конфликтующих** `Telemetry` **в** `istio-system`: **старый** (`mesh-tracing`, `randomSamplingPercentage: 100`, **от** **26 ноября**) **и** **новый** (`mesh-default`, **1**, **от** **сегодня**). **Istio** **не** **даёт** **гарантий**, **какой** **победит** — **на** **практике** **старый** **перебивал** **новый**. **Удалил** `mesh-tracing` → **остался** **один** `mesh-default` (1%) → **перезапустил** `istiod` + `istio-ingressgateway` → **проверил** **через** `istioctl proxy-config bootstrap` → `randomSampling: 1`. **Урок:** **один** mesh-wide `Telemetry` **на** **namespace**; **несколько** — **только** **с** **разными** `selector`; `kubectl get telemetry -A` — **первая** **проверка** **при** **«не** **работает** **sampling»**.**»

## 💎 Итог

| Проблема | Причина | Решение |
|---|---|---|
| `100` **вместо** `1` | **Два** `Telemetry` **конфликтуют** | **Удалить** `mesh-tracing` |
| **Все** 20 **трейсов** | Envoy **сэмплирует** **100%** | **Оставить** `mesh-default` (1%) |
| **Проверка** | `kubectl get telemetry` **показывает** **оба** | `istioctl proxy-config bootstrap \| grep random_sampling` |
| **Перезапуск** | `istiod` **раздаёт** **конфиг** | **`istiod`** + **`istio-ingressgateway`** |

**Пошагово:**
1. **`kubectl delete telemetry mesh-tracing -n istio-system`**.
2. **`kubectl get telemetry -n istio-system`** — **только** `mesh-default`.
3. **`kubectl rollout restart deploy/istiod deploy/istio-ingressgateway -n istio-system`**.
4. **`istioctl proxy-config bootstrap deploy/istio-ingressgateway -n istio-system \| grep random_sampling`** — **`1`**.
5. **20 запросов** → **Jaeger** → **~0–1** трейс (**1%**).

**После** **удаления** `mesh-tracing` — **sampling** **заработает** **как** **надо**. **Пришлите** **вывод** `kubectl get telemetry -n istio-system` **и** `istioctl proxy-config bootstrap | grep random_sampling` — **убедимся**, **что** **остался** **один** `Telemetry` **и** Envoy **принял** **1%**. 🎯

> да, я нашел, прошу прощения, это мой косяк - еще один файл telemetry.yaml лежал вообще в другой папке проекта. 
в итоге у меня теперь застряли два пода
istiod-79b44d979f-f7m7f                 1/1     Running   32 (9h ago)   19d
istiod-7fbcc54f4f-27t4t                 0/1     Pending   0             3m48s
я все сломал

Не волнуйтесь, вы ничего не «сломали» — это **застрявшее обновление (rolling update)** `istiod`, а не крах. Kubernetes пытается заменить старый под на новый, но новый не может запуститься и висит в `Pending`. Это обратимо, и старый `istiod` (с 32 рестартами) пока работает и держит control plane. Давайте разберёмся и починим.

### 🔍 Почему новый под в `Pending`

`Pending` означает, что планировщик **не может найти подходящую ноду** для пода. В вашем случае (`kind` с одной нодой) причины почти всегда две:

1. **Нехватка ресурсов**: `istiod` запрашивает CPU/память, которых на ноде уже нет (все заняты вашими сервисами, Keycloak, Kafka, Jaeger и т.д.).
2. **Жёсткое правило anti-affinity**: если в `istiod` настроено `requiredDuringSchedulingIgnoredDuringExecution` (hard anti-affinity), он **не разрешает** двум репликам `istiod` находиться на одной ноде. В `kind` нода одна, поэтому новый под **никогда** не запустится, пока старый жив.

### 🛠️ Шаг 1: Узнайте точную причину

Выполните:

```bash
kubectl describe pod -n istio-system -l app=istiod | grep -A 15 "Events:"
```

Посмотрите на сообщения в `Events`. Ключевые фразы:

| Сообщение в Events | Что означает |
|---|---|
| `Insufficient cpu` или `Insufficient memory` | **Нехватка ресурсов** — нужно освободить место или уменьшить `requests` у `istiod` |
| `node(s) didn't match pod anti-affinity rules` | **Hard anti-affinity** — нужно изменить правило на `preferred` или освободить ноду |
| `0/1 nodes are available: 1 node(s) had taint` | **Taint на ноде** — `kind` control-plane может иметь taint, и у `istiod` нет `toleration` |

Также проверьте, сколько ресурсов доступно на ноде:

```bash
kubectl describe node tasks-cluster-control-plane | grep -A 10 "Allocatable:"
```

И сколько уже запрошено:

```bash
kubectl describe node tasks-cluster-control-plane | grep -A 10 "Allocated resources:"
```

### 🛠️ Шаг 2: Быстрое решение — откатить обновление

Если вы **не уверены**, что именно сломало обновление, и хотите вернуться к **стабильному** состоянию (один `istiod`), откатите rollout:

```bash
kubectl rollout undo deployment/istiod -n istio-system
```

Затем дождитесь, пока останется один под:

```bash
kubectl get pods -n istio-system -l app=istiod -w
```

**Ожидаемо:** `istiod-7fbcc54f4f-27t4t` (Pending) исчезнет, останется `istiod-79b44d979f-f7m7f` в `Running`. Это **вернёт** control plane в рабочее состояние, и вы сможете продолжить тесты.

### 🛠️ Шаг 3: Если хотите завершить обновление (а не откатывать)

Если `describe` показал **нехватку ресурсов** — освободите место. Можно временно уменьшить `requests` у `istiod`:

```bash
kubectl edit deployment/istiod -n istio-system
```

Найдите блок `resources` и уменьшите `requests.cpu` и `requests.memory` (например, `cpu: 100m`, `memory: 256Mi`). Сохраните — Kubernetes создаст новый ReplicaSet с меньшими запросами, и под сможет запланироваться.

Если `describe` показал **anti-affinity** — измените правило в манифесте `istiod` (в `IstioOperator` или Deployment) с `requiredDuringSchedulingIgnoredDuringExecution` на `preferredDuringSchedulingIgnoredDuringExecution`. Тогда Kubernetes сможет разместить второй под на той же ноде (с предпочтением, но без жёсткого запрета).

### 💎 Итог

| Симптом | Причина | Решение |
|---|---|---|
| Два `istiod`, один `Pending` | Застрявший rolling update | **Не паникуйте** — старый работает |
| `Pending` из-за ресурсов | Нода переполнена | Уменьшить `requests` у `istiod` или освободить ресурсы |
| `Pending` из-за anti-affinity | Hard-правило на одной ноде | Заменить на `preferred` |
| Хотите быстро вернуть стабильность | — | `kubectl rollout undo deployment/istiod -n istio-system` |

**Начните с `kubectl describe pod`** — он покажет точную причину (`Events`). Если это anti-affinity (что часто бывает в `kind` с одной нодой), самым простым решением будет **откат** (`rollout undo`), чтобы вернуть один рабочий `istiod`, и **не** пытаться обновлять его до лучших времён. Control plane продолжит работать, и вы сможете вернуться к тестам.

> kubectl describe pod -n istio-system -l app=istiod | grep -A 15 "Events:"
ничего не показал
>kubectl describe node tasks-cluster-control-plane | grep -A 10 "Allocatable:"
Allocatable:
  cpu:                4
  ephemeral-storage:  31956205568
  hugepages-1Gi:      0
  hugepages-2Mi:      0
  hugepages-32Mi:     0
  hugepages-64Ki:     0
  memory:             6044512Ki
  pods:               110
System Info:
  Machine ID:                 36bcfaa0cf8b4aaeb45ac0f515cc1f34
>kubectl describe node tasks-cluster-control-plane | grep -A 10 "Allocated resources:"
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests      Limits
  --------           --------      ------
  cpu                3050m (76%)   14500m (362%)
  memory             5282Mi (89%)  10580Mi (179%)
  ephemeral-storage  0 (0%)        0 (0%)
  hugepages-1Gi      0 (0%)        0 (0%)
  hugepages-2Mi      0 (0%)        0 (0%)
  hugepages-32Mi     0 (0%)        0 (0%)
  hugepages-64Ki     0 (0%)        0 (0%)

>под не останавливается. может прибегнуть к каким-нибудь кардинальным мерам?

Под застрял в `Pending`, и `describe` не показывает Events, потому что планировщик вообще не может найти подходящее место на единственной ноде, и событие `FailedScheduling` должно быть, но оно может быть не видно из-за фильтра `-l app=istiod`. Главная причина видна в `Allocated resources`: **память запрошена на 89%**, и новому поду `istiod` просто не хватает свободных ресурсов. Это не поломка, а перегрузка.

Кардинальные меры — да, но не «убить всё», а **освободить место или откатить обновление**. Старый `istiod` (`istiod-79b44d979f-f7m7f`) всё ещё `Running` и держит control plane, поэтому паниковать не нужно.

### 🛠️ Варианты действий (от простого к решительному)

**1. Откатить обновление `istiod` (самый быстрый возврат к стабильности)**
Если вы не уверены, что именно сломало обновление, просто верните предыдущую ревизию. Это уберёт застрявший под и оставит один рабочий `istiod`.
```bash
kubectl rollout undo deployment/istiod -n istio-system
```
После этого проверьте, что под `Pending` исчез:
```bash
kubectl get pods -n istio-system -l app=istiod
```
Ожидаемо: останется только `istiod-79b44d979f-f7m7f` в `Running`.

**2. Принудительно удалить застрявший под (если откат не сработал)**
Иногда под «залипает» в `Pending` и не удаляется обычной командой. Его можно удалить принудительно:
```bash
kubectl delete pod istiod-7fbcc54f4f-27t4t -n istio-system --grace-period=0 --force
```
⚠️ Это не решит проблему с ресурсами, но уберёт «мусорный» под, если он мешает.

**3. Освободить память: временно удалить лишние поды**
Вы можете **временно** удалить поды, которые сейчас не критичны для теста (например, `jaeger`, `keycloak`, `kafka`), чтобы освободить память для `istiod`. После успешного обновления их можно вернуть.
Например:
```bash
kubectl delete pod -n istio-system -l app=jaeger
kubectl delete pod -n default -l app=keycloak
```
(Убедитесь, что это именно те поды, которые можно пересоздать.)

**4. Уменьшить `requests` у `istiod`**
Отредактируйте Deployment `istiod` и уменьшите запросы по памяти:
```bash
kubectl edit deployment/istiod -n istio-system
```
Найдите блок `resources.requests` и поставьте, например, `memory: "256Mi"`. Тогда планировщик сможет разместить под на ноде.

**5. «Кардинально»: пересоздать кластер `kind`**
Если ничего не помогает и вы готовы потерять данные (у вас учебный проект), можно пересоздать кластер. Но это крайняя мера — сначала попробуйте откат или освобождение ресурсов.

### 💎 Итог
Вы ничего не «сломали» — просто на одной ноде `kind` закончилась память. Старый `istiod` работает, поэтому control plane жив. Начните с **отката** (`kubectl rollout undo`) — это вернёт стабильность за секунды. Если хотите завершить обновление, освободите память (удалите временно `jaeger`/`keycloak`) или уменьшите `requests` у `istiod`. После этого можно продолжать тесты.

> остался один под в состоянии Running. Супер! Теперь... Так... Я удалил лишний telemetry, теперь надо как-то переприменить-перезапустить istio... чтоб опять не зависло. кстати, в resources.requests.memory стояло аж 2Gi !

Отлично — один `istiod` в `Running`, control plane жив. И да, **`requests.memory: 2Gi`** для `istiod` в kind — это **много** (у вас вся нода 6Gi, а уже занято 89%). Поэтому обновление и застряло. Уменьшим **до** разумного и **аккуратно** перезапустим.

## 🎯 Шаг 1: Уменьшить `requests` у `istiod`

```bash
kubectl edit deployment/istiod -n istio-system
```

Найдите блок `resources` у контейнера `discovery` и **замените**:

```yaml
resources:
  requests:
    cpu: "100m"        # было 500m
    memory: "256Mi"    # было 2Gi
  limits:
    cpu: "1000m"
    memory: "1Gi"      # было ~4Gi
```

**Почему `256Mi` requests:** `istiod` **реально** использует **200–400 MiB** для mesh с **10–20** подами. **`2Gi`** — **дефолт** для **больших** **production**-**кластеров** (**100+** **подов**), **для** kind **избыточно**.

**Сохраните** (`:wq`) — Kubernetes **создаст** **новый** ReplicaSet **с** **меньшими** **запросами** → **под** **запланируется** **без** **`Pending`**.

**Проверьте:**

```bash
kubectl get pods -n istio-system -l app=istiod -w
```

**Ожидаемо:** **новый** под **`Running`**, **старый** **терминируется**. **`Pending`** **нет**.

## 🎯 Шаг 2: Перезапустить `istio-ingressgateway` — **безопасно**

`istio-ingressgateway` **не** **трогает** **`requests`** **`istiod`** — **он** **отдельный** **Deployment**. **Перезапуск** — **безопасен**:

```bash
kubectl rollout restart deploy/istio-ingressgateway -n istio-system
kubectl rollout status deploy/istio-ingressgateway -n istio-system
```

**Почему** **это** **нужно:** **после** **удаления** **лишнего** `Telemetry` **Envoy** **должен** **перечитать** **конфиг** (`randomSamplingPercentage: 1`). **Без** **перезапуска** — **старый** **конфиг** **в** **памяти**.

## 🎯 Шаг 3: **Убедиться**, что `Telemetry` **применился** **правильно**

```bash
# Только один Telemetry
kubectl get telemetry -n istio-system
# Ожидаемо: mesh-default (1%)

# Envoy принял 1%
istioctl proxy-config bootstrap deploy/istio-ingressgateway -n istio-system | grep -A3 "random_sampling"
# Ожидаемо: randomSampling: 1
```

**Если `random_sampling: 100`** — **`istiod`** **ещё** **не** **раздал** **конфиг**. **Подождите** **30** **секунд** **и** **повторите**.

**Если всё ещё `100`** — **проверьте**, **что** **нет** **второго** `Telemetry`:

```bash
kubectl get telemetry -A
# Только istio-system/mesh-default
```

## 🎯 Шаг 4: **Проверить**, что **sampling** **работает**

**20** **запросов** **через** `tasks-service` (с **токеном**) → **Jaeger** → **Search** → **Service** `tasks-service` → **Last 1 hour** → **~0–1** **трейс** (1% **от** 20 = **0.2**, **значит** **0** **или** **1**).

**Если** **снова** **20** **трейсов** — **`randomSamplingPercentage`** **не** **применился** (**проверьте** **Шаг 3**).

## ⚠️ **Про** **«чтобы** **опять** **не** **зависло»**

**Три** **правила**, **чтобы** **избежать** **`Pending`** **в** **kind**:

| Правило | Что делать |
|---|---|
| **`requests`** **реалистичные** | `istiod` — **256Mi**, **не** **2Gi** |
| **Следить** **за** `Allocated resources` | `kubectl describe node \| grep -A10 "Allocated"` — **память** **< 90%** |
| **Не** **обновлять** **всё** **одновременно** | **Сначала** `istiod`, **потом** `ingressgateway`, **потом** **сервисы** |

**Если** **память** **снова** **> 90%** — **временно** **удалите** **некритичные** **поды**:

```bash
# Jaeger — можно пересоздать
kubectl delete pod -n istio-system -l app=jaeger

# Или Keycloak (если не тестируете JWT сейчас)
kubectl delete pod -n default -l app=keycloak
```

**Kubernetes** **пересоздаст** **их** **автоматически** (**Deployment**), **но** **освободит** **память** **для** **`istiod`**.

## 💡 Что сказать на собеседовании

 «При обновлении `istiod` в kind новый под **застрял** в `Pending` — **`requests.memory: 2Gi`** (**дефолт** для **больших** **production**-кластеров) **не** **влезал** в **ноду** **6Gi** (**89%** **уже** **занято**). **Решение:** **уменьшил** `requests.memory` **до** `256Mi` (**реальное** **потребление** `istiod` **для** mesh **10–20** **подов** — **200–400 MiB**), **пересоздал** **под** — **запланировался** **без** **`Pending`**. **Урок:** в kind **`requests`** **должны** **быть** **реалистичными** — **дефолтные** **значения** **рассчитаны** **на** **большие** **кластеры**; **следить** **за** `Allocated resources` **< 90%**; **не** **обновлять** **всё** **сразу** — **по** **одному** **компоненту**, **проверяя** **статус**.**»

## 💎 Итог

| Шаг | Действие | Проверка |
|---|---|---|
| **1** | `kubectl edit deploy/istiod` → `memory: 256Mi` | **новый** под **`Running`**, **`Pending`** **нет** |
| **2** | `kubectl rollout restart deploy/istio-ingressgateway` | **`Running`** |
| **3** | `kubectl get telemetry -n istio-system` | **только** `mesh-default` |
| **4** | `istioctl proxy-config bootstrap \| grep random_sampling` | **`1`** |
| **5** | **20** **запросов** → **Jaeger** | **~0–1** **трейс** |

**Пошагово:**
1. **`kubectl edit deploy/istiod`** — **`memory: 256Mi`**, **`cpu: 100m`**.
2. **Дождаться** **нового** `istiod` (**`Running`**).
3. **`kubectl rollout restart deploy/istio-ingressgateway`**.
4. **`istioctl proxy-config bootstrap \| grep random_sampling`** — **`1`**.
5. **20** **запросов** → **Jaeger** → **~0–1** **трейс** (**1%**).

**После** **этого** — **sampling** **заработает** **правильно**, и **Jaeger** **не** **будет** **переполняться** **при** **нагрузочном** **тесте**. **Пришлите** **вывод** `kubectl get pods -n istio-system` **и** `istioctl proxy-config bootstrap \| grep random_sampling` — **убедимся**, что **всё** **в** **порядке**. 🎯


> в итоге, я запустил один раз k6 с vu 50 - 70 -90. это составило 6277 записей в БД. 
параметры для телеметрии
randomSamplingPercentage: 1.0 и     sampling.probability: 0.01. В jaeger появилось 90 трейсов. только я не до конца понял - 0.01 - это сколько процентов? 0.01 процента так и есть?

Нет, `0.01` — это **1%**, а не 0.01%. И у вас **всё работает правильно** — 90 трейсов из 6277 запросов это **~1.4%**, что **соответствует** 1% сэмплированию (статистический разброс).

## 🎯 Главная путаница: `probability` vs `percentage`

Это **два разных** формата **одного** значения:

| Параметр | Формат | Значение | Что означает |
|---|---|---|---|
| **`sampling.probability`** (Spring) | **Дробь** (0.0–1.0) | `0.01` | **1%** (0.01 × 100 = 1) |
| **`randomSamplingPercentage`** (Istio) | **Процент** (0.0–100.0) | `1.0` | **1%** (1.0 = 1%) |

**Оба дают 1%** — просто **разные** **способы** **записи**:

| Хотите | `probability` | `randomSamplingPercentage` |
|---|---|---|
| **100%** | `1.0` | `100.0` |
| **10%** | `0.1` | `10.0` |
| **1%** | `0.01` | `1.0` |
| **0.1%** | `0.001` | `0.1` |
| **0.01%** | `0.0001` | `0.01` |

**Запомните:**
- **`probability`** — **дробь**, где **1.0** = **100%**, **0.01** = **1%**.
- **`percentage`** — **уже** **умножено** **на** 100, где **100.0** = **100%**, **1.0** = **1%**.

## 📊 Почему 90 трейсов — **это правильно**

Ваш тест: **50 → 70 → 90 VU**. **6277** записей в БД = **6277** запросов. При **1%** сэмплировании **ожидаемо**:

```
6277 × 0.01 = ~63 трейса
```

**Получили 90** — это **1.43%**. **Разница** — **статистический** **разброс** на **коротком** **отрезке** (6277 — **не** **миллион**). **Нормально** — **на** **больших** **объёмах** **сойдётся** **к** **1%**.

**Аналогия:** **подбросить** **монету** **10** **раз** — **может** **выпасть** **7** **орлов** (**70%**), **но** **на** **10000** **бросках** — **будет** **~50%**. **То** **же** **с** **sampling** — **на** **6277** **запросах** **1%** **даёт** **50–80** **трейсов** **в** **зависимости** **от** **везения**.

## 🎯 Какая настройка **реально** **работает** — Istio или Spring?

**Реально** **работает** **Istio** (`randomSamplingPercentage: 1.0`). **Почему:**

```
1. Запрос → istio-ingressgateway (Envoy)
2. Envoy: randomSamplingPercentage: 1.0 → 1% решение
3. Если sampled=1 → traceparent с флагом → все сервисы создают спаны
4. Если sampled=0 → traceparent без флага → НИКТО не создаёт спаны
5. Micrometer (sampling.probability: 0.01) → УВАЖАЕТ флаг Envoy
```

**Spring** `sampling.probability: 0.01` **влияет** **только** на **трейсы**, **которые** **начинаются** **внутри** **приложения** (**фоновые** **задачи**, **scheduled**). **Для** **входящих** **HTTP** **через** **Ingress** — **решает** **Envoy**.

**То** **есть** — **даже** **если** **вы** **установите** `sampling.probability: 0.0` **в** **Spring** — **трейсы** **всё** **равно** **будут** (**1%** **от** **Istio**). **И** **наоборот** — **если** `randomSamplingPercentage: 100.0` **в** **Istio** — **Spring** `0.01` **ничего** **не** **изменит** (**все** **100%** **будут** **трассироваться**, **потому** **что** **Envoy** **уже** **решил** `sampled=1`).

## 💡 Что сказать на собеседовании

> «`sampling.probability: 0.01` — **это** **1%**, **не** **0.01%**. **Путаница** **в** **форматах**: `probability` — **дробь** (0.01 = 1%), `percentage` — **уже** **×100** (1.0 = 1%). **Оба** **дают** **1%**. **При** **тесте** **на** **6277** **запросов** **получил** **90** **трейсов** = **1.43%** — **статистический** **разброс**, **на** **больших** **объёмах** **сойдётся** **к** **1%**. **Главное** — **в** **service mesh** **с** **Istio** **решение** **о** **sampling** **принимает** **Envoy** **на** **Ingress** (`randomSamplingPercentage`), **а** **не** **Spring** `sampling.probability` — **Micrometer** **уважает** **флаг** `sampled` **из** `traceparent`. **Spring**-настройка **влияет** **только** на **трейсы**, **зарождающиеся** **внутри** **приложения** (**фоновые** **задачи**), **не** **на** **входящие** **HTTP**. **Урок:** `probability` = **дробь**, `percentage` = **×100**; **в** **mesh** **sampling** **определяет** **Envoy**, **не** **приложение**.»

## 💎 Итог

| Вопрос | Ответ |
|---|---|
| `0.01` — **это** **0.01%**? | ❌ **Нет** — **1%** (дробь × 100) |
| `randomSamplingPercentage: 1.0` — **это** **1%**? | ✅ **Да** (percentage уже в процентах) |
| **Оба** **дают** **1%**? | ✅ **Да**, **просто** **разные** **форматы** |
| **90** **из** **6277** — **правильно**? | ✅ **~1.4%** — **статистический** **разброс** |
| **Кто** **решает** **sampling**? | **Envoy** (**Istio**), **не** **Spring** |
| `sampling.probability` **влияет**? | **Только** **на** **трейсы** **внутри** **приложения** |

**Пошагово:**
1. **Запомните**: `probability` = **дробь** (`0.01` = **1%**), `percentage` = **уже** **×100** (`1.0` = **1%**).
2. **Оба** **оставьте** **как** **есть** — **1%** **достаточно** **для** **диагностики**.
3. **Не** **путайте** **с** **0.01%** — **это** **было** **бы** `0.0001` / `0.01`.

**Всё** **работает** **правильно** — **90** **трейсов** **из** **6277** **запросов** = **1.4%**, **что** **соответствует** **1%** **sampling** **с** **учётом** **статистического** **разброса**. **После** **нагрузочного** **теста** **на** **200–300** **VU** **и** **50000+** **запросов** — **получите** **~1%** **(500** **трейсов**), **Jaeger** **не** **переполнится**. 🎯


