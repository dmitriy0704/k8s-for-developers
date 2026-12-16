# Порядок запуска сервисов для тестирования и мониторинга

## Запуск Jaeger

```shell
kubectl port-forward -n istio-system svc/tracing 16686:80
```

## Запуск Promethus

```shell
# Из папки, в которой лежит файл prometheus.yaml
prometheus --config.file=prometheus.yml --web.enable-remote-write-receiver
```

## Запуск Alloy

```shell
alloy run /opt/homebrew/etc/alloy/config.alloy
```

## Запуск k6

```shell
kubectl apply -f k6-auth-job.yaml
kubectl logs -f job/k6-loadtest-auth
kubectl delete job k6-loadtest-auth
```