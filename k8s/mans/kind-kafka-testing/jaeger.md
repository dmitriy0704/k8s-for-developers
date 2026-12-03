# Установка и настройка Jaeger

> мне нужно установить jaeger в kind. есть два рекомендованных варианта: через helm или манифестом(deployment + sertvice). какой выбрать?
попробовал через helm, тут видимо нужно создать namespace
helm install jaeger jaegertracing/jaeger -n monitoring --set allInOne.enabled=true --set storage.type=memory
Error: INSTALLATION FAILED: create: failed to create: namespaces "monitoring" not found

Для локального стенда в kind (особенно для нагрузочного тестирования с Istio) я бы выбрал простой манифест (Deployment + Service) или готовый аддон из репозитория Istio вместо Helm-чарта.

Почему простой манифест здесь лучше Helm:

• В актуальном Helm-чарте jaegertracing/jaeger (v2+) сильно изменилась архитектура: старые параметры вроде --set allInOne.enabled=true там устарели или требуют громоздкого values.yaml с конфигурацией OpenTelemetry Collector.
• Для kind нужен режим all-in-one с хранением в памяти (memory) — он поднимается одним легким подом за 5 секунд и не требует Elasticsearch/Cassandra.
• Прозрачные имена сервисов и портов: в манифесте вы сразу видите точный DNS-адрес коллектора (например, jaeger-collector.istio-system:4317 или 9411 для Zipkin-формата Istio), который нужно прописать в настройках Istio (meshConfig).

Как исправить ошибку Helm (если всё же хотите через Helm)

Ошибка namespaces "monitoring" not found возникла потому, что не передан флаг --create-namespace. Но, как сказано выше, флаги --set allInOne.enabled=true в новой версии чарта jaegertracing/jaeger могут не сработать так, как в старых туториалах.

Рекомендуемый вариант: установка Jaeger одним манифестом в istio-system (или monitoring)

Istio поддерживает отправку трейсов в Jaeger по протоколам OpenTelemetry (OTLP, порт 4317) или Zipkin (порт 9411). Образ jaegertracing/all-in-one поддерживает оба протокола из коробки.

1. Разверните Jaeger (all-in-one в памяти)

Сохраните в файл jaeger.yaml и примените (kubectl apply -f jaeger.yaml):
```yaml
apiVersion: apps/v1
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
---
apiVersion: v1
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
```
Используйте код с осторожностью.

2. Подключите Jaeger к Istio (чтобы Istio начал слать трейсы)

Проверьте, включен ли провайдер трейсинга в istio-system (kubectl get cm istio -n istio-system -o yaml). Если не включен — добавьте extensionProviders (Zipkin или OpenTelemetry) и активируйте Telemetry ресурс:
```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  tracing:
  - randomSamplingPercentage: 100.0 # 100% для отладки; на время нагрузочного теста снизьте до 1.0 - 5.0!
```

Используйте код с осторожностью.

3. Откройте веб-интерфейс Jaeger

```bash
kubectl port-forward -n istio-system svc/tracing 16686:80
```

Используйте код с осторожностью.
Откройте в браузере http://localhost:16686.

Важный совет для вашего нагрузочного теста (k6)

• Не оставляйте randomSamplingPercentage: 100.0 на время замера максимального RPS: запись 100% трейсов в оперативную память all-in-one пода Jaeger быстро забьет его лимит памяти (1Gi) и добавит нагрузку на CPU Envoy-прокси. Для отладки цепочки запросов ставьте 100.0, а перед запуском k6 снижайте до 1.0 (1% запросов) или 5.0.
• Проброс заголовков в Spring Boot: Чтобы трейс не разрывался на spring-cloud-gateway и tasks-service, ваши Java-сервисы должны пробрасывать входящие trace-заголовки (traceparent для OTel или x-b3-traceid / x-b3-spanid для Zipkin) в исходящие HTTP-запросы.
Нужна ли помощь с:
• Настройкой extensionProviders в ConfigMap istio (если Istio еще не настроен на отправку трейсов в zipkin / tracing)
• Пробросом trace-заголовков в spring-cloud-gateway и tasks-service (Micrometer Tracing)

> итак, мне сначала нужно применить манифест(deployment+service) для jaeger. на втором шаге, применить команду kubectl get cm istio -n istio-system -o yaml и что я должен увидеть? что такое extensionProviders и как его добавить? дальше применить манифест kind Telemetry?

Да, порядок действий именно такой: сначала jaeger.yaml, затем проверка/настройка ConfigMap istio, и в конце применение ресурса Telemetry.

Шаг 1. Примените манифест Jaeger

```bash
kubectl apply -f jaeger.yaml
```
Используйте код с осторожностью.
Убедитесь, что под jaeger в istio-system перешел в статус Running (kubectl get pods -n istio-system).

Шаг 2. Что такое extensionProviders и что вы увидите в ConfigMap istio

extensionProviders — это глобальный «справочник» в настройках Istio (meshConfig), в котором перечислено, какие внешние системы (Jaeger, Prometheus, внешние авторизаторы) подключены к кластеру и по какому сетевому адресу/порту Envoy должен отправлять туда данные. Сам по себе он еще не включает отправку трейсов, а лишь объясняет Istio, куда их слать.
Когда вы выполните:
```bash
kubectl get cm istio -n istio-system -o yaml
```

Используйте код с осторожностью.
внутри блока data.mesh вы увидите базовые настройки Istio (accessLogFile, defaultConfig и т.д.). Скорее всего, блока extensionProviders там вообще не будет (или там будет только prometheus).

Как добавить extensionProviders в ConfigMap istio

Выполните эту команду — она откроет ConfigMap в редакторе (или используйте команду с патчем ниже):
```bash
kubectl edit cm istio -n istio-system
```
Используйте код с осторожностью.
Найдите секцию mesh: | и добавьте внутрь нее (соблюдая отступы YAML!) блок extensionProviders и defaultProviders:
```yaml
data:
  mesh: |-
    # ... ваши существующие настройки ...
    defaultProviders:
      tracing:
      - zipkin
    extensionProviders:
    - name: zipkin
      zipkin:
        service: zipkin.istio-system.svc.cluster.local
        port: 9411
```
Используйте код с осторожностью.
(Почему здесь указано zipkin: в нашем манифесте jaeger.yaml мы создали сервис с именем zipkin на порту 9411, который ведет на под Jaeger. В Istio провайдер типа zipkin является стандартным встроенным типом для отправки трейсов в Jaeger без лишних настроек).
Сохраните изменения и выйдите из редактора (:wq в vim). Затем перезапустите istiod, чтобы он подхватил изменения:
```bash
kubectl rollout restart deployment/istiod -n istio-system
```
Используйте код с осторожностью.

Шаг 3. Примените манифест kind: Telemetry

Ресурс Telemetry — это «рубильник», который включает саму запись трейсов и задает процент запросов (randomSamplingPercentage), попадающих в Jaeger.
Сохраните в файл telemetry.yaml и примените (kubectl apply -f telemetry.yaml):
```yaml
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  tracing:
  - providers:
    - name: zipkin
    randomSamplingPercentage: 100.0
```
Используйте код с осторожностью.
(После того как убедитесь, что трейсы появились в Jaeger, перед большим нагрузочным тестом k6 поменяйте 100.0 на 5.0, чтобы не переполнить память Jaeger).

Шаг 4. Проверьте работу в UI Jaeger

1. Откройте туннель до интерфейса Jaeger:bash
kubectl port-forward -n istio-system svc/tracing 16686:80
Используйте код с осторожностью.
2. Откройте http://localhost:16686, сделайте пару тестовых запросов через k6 или curl и выберите в выпадающем списке Service пункт istio-ingressgateway.istio-system -> Find Traces.
Когда примените настройки и откроете UI Jaeger, напишите:
• Появились ли трейсы от istio-ingressgateway
• Склеивается ли трейс дальше с spring-cloud-gateway и tasks-service (если нет — помогу включить проброс B3-заголовков в Spring Boot)


> объясни как это вообще все работает. хотя бы верхнеуровнево

Чтобы понять общую картину, представьте ваш кластер как многоэтажный офис с пропускным пунктом, видеонаблюдением и курьерами, где каждый инструмент отвечает строго за свою часть работы.
Вот как всё это связано между собой верхнеуровнево, шаг за шагом от момента запуска k6 до сохранения задачи в базу:

1. Кто есть кто в вашей системе

• kind (Kubernetes in Docker) — это ваш локальный мини-дата-центр, запущенный внутри Docker Desktop. Внутри него живут все приложения и их внутренняя виртуальная сеть.
• k6 — робот-нагрузчик. Он запускается прямо внутри этой виртуальной сети, чтобы не упираться в узкие горлышки вроде port-forward.
• Keycloak — «паспортный стол». Он проверяет логин/пароль (или client_id + client_secret) и выдает временный цифровой пропуск — JWT-токен, подписанный секретным криптографическим ключом.
• Istio (istio-ingressgateway + envoy-прокси) — «служба безопасности и дорожная полиция».
	• Главный вход в систему (istio-ingressgateway) проверяет паспорта на входе.
	• Рядом с каждым вашим сервисом (внутри того же пода) Istio автоматически подселяет невидимого помощника — sidecar-контейнер envoy. Весь сетевой трафик в под и из пода идет исключительно через него.
• Spring Cloud Gateway и tasks-service — ваши бизнес-приложения. Они вообще не знают, как проверять пароли и как собирать статистику по сети — они просто принимают запрос и пишут данные в PostgreSQL.
• Jaeger — «система видеонаблюдения с секундомером». Он собирает отчеты от всех прокси envoy и рисует таймлайн: сколько миллисекунд запрос провел на каждом этапе.

2. Как проходит один запрос во время нагрузочного теста


Этап А: Получение пропуска (делается 1 раз в начале теста)

1. k6 стучится в Keycloak и говорит: «Я k6-client, вот мой секретный ключ, дай пропуск».
2. Keycloak генерирует строку (JWT-токен), в которой зашито: «Выдал Keycloak, действует до 21:00», и ставит свою цифровую подпись.

Этап Б: Проход через охрану (Istio)

3. k6 начинает слать тысячи запросов POST /tasks/create на istio-ingressgateway, прикрепляя к каждому заголовок Authorization: Bearer <токен>.
4. На входе в istio-ingressgateway срабатывают ваши два правила:
	• RequestAuthentication берет публичный ключ Keycloak (который скачал заранее) и проверяет подпись токена. Подпись сходится, срок не истек -> «Паспорт настоящий».
	• AuthorizationPolicy смотрит, есть ли отметка о проверке паспорта. Отметка есть -> «Пускаем на /tasks/*».

Этап В: Путь по сервисам и работа Jaeger (самое интересное!)

5. istio-ingressgateway заводит «дело» (новый Trace с уникальным номером, например TraceID: 12345), засекает время начала и приклеивает к HTTP-запросу невидимый заголовок x-b3-traceid: 12345.
6. Запрос летит в spring-cloud-gateway. Местный sidecar envoy перехватывает его, видит заголовок 12345, засекает свое время и отправляет запрос дальше в tasks-service.
7. tasks-service получает запрос, его sidecar envoy тоже отмечает время, сам Java-сервис делает INSERT в PostgreSQL и возвращает ответ 201 Created.
8. Пока ответ летит обратно к k6, каждый envoy по цепочке в фоне отправляет в Jaeger короткую записку (Span): «По запросу 12345 я начал в 12:00:00.010, закончил в 12:00:00.045, статус 201».

3. Зачем всё это нужно в итоге для вашего теста?

Когда k6 закончит работу, он покажет общую картину: например, «Система выдержала 500 запросов в секунду, но 5% запросов тормозили до 800 мс».
Без Jaeger и Istio вы бы гадали, кто виноват в тормозах. А теперь вы открываете интерфейс Jaeger, находите самый медленный TraceID и видите наглядную лесенку:
• Проверка токена на istio-ingressgateway: 2 мс (не виноват).
• Проход через spring-cloud-gateway: 5 мс (не виноват).
• Работа внутри tasks-service + PostgreSQL: 793 мс (вот оно — узкое место, например, не хватает коннектов в пуле HikariCP или тормозит диск БД).
Именно ради этой прозрачности и разгрузки самих Java-сервисов от рутины (проверки JWT, сбора метрик и трейсов) в микросервисах и строят такую связку.
Хотите сейчас проверить отображение этой лесенки в UI Jaeger или разобрать, как прокинуть x-b3 заголовки внутри Spring Boot, чтобы трейс не обрывался на уровне Envoy?

> а как сам jaeger работает? все эти технологии вокруг него? я следовал инструкции по настройке, но не все понял

Чтобы понять, как устроен Jaeger и зачем вокруг него столько терминов (Zipkin, OTLP, B3, Trace, Span), проще всего представить его как систему учета посылок на почте, где у каждой посылки есть трек-номер, а на каждом сортировочном пункте ставят штамп со временем.
Вот как это работает изнутри и за что отвечает каждая технология.

1. Главные понятия: Trace и Span

• Trace (Трейс) — это весь путь одного запроса целиком от входа в систему (k6) до ответа от базы данных и обратно. У каждого трейса есть уникальный ID (например, a8f91c...).
• Span (Спан) — это один конкретный отрезок пути внутри трейса (один «штамп»).
	• Спан №1: istio-ingressgateway принял запрос (заняло 2 мс).
	• Спан №2: spring-cloud-gateway переслал запрос дальше (заняло 5 мс).
	• Спан №3: tasks-service обработал запрос и сходил в БД (заняло 40 мс).
• Parent-Child (Родитель и ребенок): Каждый спан знает ID своего родителя (parentSpanId). Благодаря этому Jaeger понимает, кто кого вызвал, и рисует ту самую «лесенку» (водопад) на экране.

2. Как сервисы передают друг другу «трек-номер»? (Context Propagation)

Это самая важная магия. Сам Jaeger не перехватывает сетевой трафик — он просто база данных и веб-интерфейс, куда присылают готовые отчеты.
Чтобы все участники поняли, что они работают над одним и тем же запросом, они передают трек-номер прямо внутри обычных HTTP-заголовков:
1. Когда запрос приходит на istio-ingressgateway, его встроенный прокси (Envoy) генерирует новый TraceID и приклеивает к HTTP-запросу заголовки формата B3 (придуманного в Zipkin) или W3C Trace Context:
	• x-b3-traceid: a8f91c... (общий номер всего пути)
	• x-b3-spanid: 112233... (номер текущего шага)
2. Дальше запрос идет в spring-cloud-gateway, затем в tasks-service.
3. Важный нюанс с Java/Spring: Sidecar-прокси (Envoy) видит входящий запрос в под и исходящий запрос из пода, но не знает, какой входящий запрос породил какой исходящий (ведь через под в секунду проходят сотни запросов параллельно). Поэтому сам код на Spring Boot должен просто скопировать заголовки x-b3-* из входящего запроса в исходящий (в Spring Boot 3 это делает библиотека Micrometer Tracing автоматически, если ее подключить).

3. Почему в инструкции были слова Zipkin, OTLP и all-in-one?

Вокруг трейсинга исторически сложилось несколько стандартов, и Jaeger умеет говорить сразу на нескольких «языках»:
• Zipkin (порт 9411): Это более старый популярный трейсер, формат которого стал стандартом де-факто. В Istio поддержка отправки данных в формате Zipkin встроена по умолчанию и работает максимально стабильно. Поэтому мы настроили Istio так: «Шли отчеты на адрес zipkin.istio-system:9411», а сам Jaeger запустили с переменной COLLECTOR_ZIPKIN_HOST_PORT=:9411, чтобы он притворился Zipkin-сервером и принял эти данные.
• OTLP / OpenTelemetry (порты 4317 и 4318): Это современный единый мировой стандарт для сбора логов, метрик и трейсов. Jaeger тоже умеет принимать данные по нему.
• jaegertracing/all-in-one: В большом продакшене Jaeger состоит из 4 отдельных микросервисов (Agent, Collector, Query, Ingester) и тяжелой базы данных (Elasticsearch или Cassandra). Для локальной разработки и тестов разработчики Jaeger сделали сборку all-in-one — один контейнер, внутри которого сразу крутятся и приемщик данных (Collector), и веб-интерфейс (UI), а все трейсы складываются прямо в оперативную память (memory).

4. Что происходит в фоновом режиме (почему Jaeger не тормозит ваши запросы)

Когда Envoy обрабатывает запрос от k6, он не ждет, пока Jaeger запишет спан:
1. Запрос пользователя пролетает через Envoy на максимальной скорости.
2. Envoy складывает информацию о спане в свой локальный буфер в памяти.
3. Раз в секунду (пачками по 100–500 штук) Envoy в фоновом режиме отправляет накопленные спаны по сети в Jaeger.
4. Jaeger склеивает разрозненные спаны от разных подов по одинаковому x-b3-traceid и сохраняет в память.
5. Когда вы открываете http://localhost:16686, веб-интерфейс просто делает запрос к API внутри этого же контейнера Jaeger и рисует график.

Итоговая шпаргалка по вашей связке:

• Envoy (Istio) = ставит штампы времени и приклеивает HTTP-заголовок x-b3-traceid.
• Zipkin-протокол (порт 9411) = язык, на котором Envoy отправляет эти штампы.
• Jaeger (all-in-one) = принимает штампы, склеивает их по traceid в единую лесенку и показывает в браузере.
Хотите сейчас проверить, склеивается ли трейс в вашем UI Jaeger в единую цепочку от istio-ingressgateway до tasks-service, или помочь добавить Micrometer Tracing в ваши Spring Boot сервисы, если цепочка разрывается?


> а что такое span и как запросы с traceid проходят через kafka? они же в топик приходят, там сохраняется объект и новый идет уже дальше/


1. Что такое Span (подробнее)

Span (спан) — это одна элементарная операция внутри большого запроса (трейса), у которой есть четкое начало и конец.
Если Trace — это вся поездка курьера от склада до клиента, то каждый Span — это отдельный этап: «взял со склада», «ехал по трассе», «поднялся на этаж».
Технически каждый спан — это небольшой JSON-объект, который отправляется в Jaeger и содержит:
• traceId — общий номер всей цепочки (одинаковый для всех участников).
• spanId — уникальный номер именно этого шага.
• parentSpanId — номер шага, который его породил (благодаря этому Jaeger строит дерево вложенности).
• operationName — название действия (например, POST /tasks/create или kafka.send tasks-topic).
• startTime и duration — во сколько началось и сколько микросекунд длилось.
• tags (теги) — полезные метаданные: HTTP-статус (201), имя сервиса, SQL-запрос или название топика Kafka.

2. Как traceId проходит через Kafka (асинхронно)

Вы абсолютно точно подметили: в Kafka нет HTTP-запросов, сообщение просто ложится в топик и может пролежать там хоть миллисекунду, хоть час, прежде чем его заберет другой сервис.
Но у каждого сообщения в Kafka (начиная с версии 0.11) есть Headers (мета-заголовки) — прямо как у HTTP-запроса, отдельно от самого тела сообщения (payload / JSON объекта). Трейсинг работает именно через них:

Шаг 1. Продюсер (Producer, например, tasks-service) отправляет сообщение

1. tasks-service обрабатывает HTTP-запрос с traceId = ABC.
2. Когда код вызывает kafkaTemplate.send("tasks-topic", taskEvent), библиотека трейсинга (например, Micrometer Tracing / OpenTelemetry в Spring Boot) перехватывает отправку.
3. Она создает новый спан (spanId = 222, родитель — HTTP-запрос 111, операция send to tasks-topic) и записывает в Kafka Headers сообщения:
	• traceparent: 00-ABC-222-01 (или x-b3-traceid: ABC, x-b3-spanid: 222).
4. В топик Kafka ложится сам объект задачи + эти невидимые заголовки.

Шаг 2. Консьюмер (Consumer, например, notification-service) читает сообщение

1. Другой сервис вычитывает сообщение из топика (через @KafkaListener).
2. Библиотека трейсинга на стороне консьюмера заглядывает в Kafka Headers, находит там traceId = ABC и parentSpanId = 222.
3. Она создает новый дочерний спан (spanId = 333, parentSpanId = 222, операция process from tasks-topic) и кладет этот контекст в текущий поток выполнения Java (ThreadLocal).
4. Если консьюмер дальше пойдет в свою базу или вызовет третий сервис по HTTP — traceId = ABC потянется и туда.

3. Важный нюанс для связки Istio + Kafka

В отличие от HTTP, Istio (Envoy) не умеет сам автоматически вскрывать бинарный протокол Kafka и подкладывать туда заголовки traceId. Envoy видит Kafka просто как сырой TCP-поток.
Поэтому для прохождения трейса через Kafka требуется участие самих приложений:
• В Spring Boot 3 достаточно добавить зависимости micrometer-tracing-bridge-brave (или otel) + zipkin-reporter-brave и включить в application.yml свойство:
spring.kafka.template.observation-enabled: true и spring.kafka.listener.observation-enabled: true.
• После этого Spring Boot сам будет упаковывать traceId в заголовки Kafka при отправке и распаковывать при чтении, а Jaeger покажет единую красивую цепочку:
istio-ingressgateway -> spring-cloud-gateway -> tasks-service -> Kafka (send) -> Kafka (receive) -> следующий сервис.
У вас в связке с tasks-service уже используется Kafka, и вы хотите настроить сквозной трейсинг через нее (помочь с настройками Spring Boot / application.yml), или пока тестируете только цепочку до PostgreSQL?
