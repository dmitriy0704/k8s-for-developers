```sh
history 0
    1* kubectl delete pod -l job-name=k6-loadtest --grace-period=0 --force --wait=false
    2* kubectl get pods
    3* kubectl apply -f k6-job.yaml
    4* kubectl get pods
    5* kubectl describe pods k6-loadtest-nhzlg
    6* kubectl get pods
    7* kubectl delete job k6-loadtest --ignore-not-found
    8* kubectl get pods
    9* kubectl delete pod -l job-name=k6-loadtest --grace-period=0 --force --wait=false
   10* kubectl get pods
   11* kubectl apply -f k6-job.yaml
   12* kubectl get pod -l job-name=k6-loadtest -o jsonpath='{.items[0].metadata.annotations}'
   13* kubectl get pod -l job-name=k6-loadtest -o jsonpath='{.spec.initContainers[*].name}'\n
   14* kubectl get pod -l job-name=k6-loadtest -o jsonpath='{.spec.containers[*].name}'\n
   15* kubectl get pods
   16* kubectl delete job k6-loadtest --ignore-not-found
   17* kubectl delete pod -l job-name=k6-loadtest --grace-period=0 --force --wait=false
   18* kubectl get pods
   19* kubectl apply -f k6-job.yaml
   20* kubectl get pods
   21* kubectl describe pod -l job-name=k6-loadtest
   22* kubectl logs k6-loadtest-9p8bs
   23* kubectl get pods
   24* kubectl logs -f job/k6-loadtest
   25* kubectl delete job k6-loadtest
   26* kubectl apply -f k6-job.yaml
   27* kubectl logs -f job/k6-loadtest
   28* kubectl delete job k6-loadtest
   29* kubectl -n istio-system logs deploy/istio-ingressgateway -f --tail=10
   30* kubectl apply -f k6-job.yaml
   31* kubectl logs -f job/k6-loadtest
   32* kubectl -n istio-system logs deploy/istio-ingressgateway -f --tail=10
   33* kubectl delete job k6-loadtest
   34* kubectl apply -f k6-job.yaml
   35* kubectl logs -f job/k6-loadtest
   36* kubectl -n istio-system logs deploy/istio-ingressgateway -f --tail=10
   37* kubectl delete job k6-loadtest
   38* istioctl proxy-config listener deploy/istio-ingressgateway -n istio-system | grep -i "http"\n
   39* istioctl proxy-config route deploy/istio-ingressgateway -n istio-system --name http.8080\n
   40* kubectl get configmap k6-script -o yaml | grep BASE_URL\n
   41* kubectl -n istio-system logs deploy/istio-ingressgateway -f --tail=10
   42* kubectl -n istio-system logs deploy/istio-ingressgateway -f\n
   43* kubectl exec -it deploy/tasks-service -c istio-proxy -- \\n  curl -s -o /dev/null -w "%{http_code}\n" \\n  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n  -H "Content-Type: application/json" \\n  -d '{"title":"istio-check","description":"text","completed":true}'
   44* kubectl apply -f k6-job.yaml
   45* kubectl logs -f job/k6-loadtest
   46* kubectl -n istio-system logs deploy/istio-ingressgateway -f
   47* istioctl install --set profile=default --set meshConfig.accessLogFile=/dev/stdout -y\n
   48* kubectl rollout restart deployment/istio-ingressgateway -n istio-system\n
   49* kubectl rollout status deployment/istio-ingressgateway -n istio-system\n
   50* kubectl logs -n istio-system deploy/istio-ingressgateway -f --tail=10\n
   51* kubectl apply -f k6-job.yaml
   52* kubectl logs -f job/k6-loadtest
   53* kubectl delete job k6-loadtest
   54* kubectl apply -f k6-job.yaml
   55* kubectl logs -f job/k6-loadtest
   56* kubectl delete job k6-loadtest
   57* istioctl install --set profile=default --set meshConfig.accessLogFile="" -y\n
   58* kubectl rollout restart deployment/istio-ingressgateway -n istio-system\n
   59* kubectl rollout status deployment/istio-ingressgateway -n istio-system\n
   60* kubectl logs -n istio-system deploy/istio-ingressgateway --tail=5\n
   61* kubectl apply -f k6-job.yaml
   62* kubectl logs -f job/k6-loadtest
   63* kubectl logs -n istio-system deploy/istio-ingressgateway --tail=5
   64* kubectl delete job k6-loadtest
   65* kubectl apply -f k6-job.yaml
   66* kubectl logs -f job/k6-loadtest
   67* kubectl delete job k6-loadtest
   68* kubectl apply -f k6-job.yaml
   69* kubectl logs -f job/k6-loadtest
   70* kubectl delete job k6-loadtest
   71* kubectl apply -f k6-job.yaml
   72* kubectl logs -f job/k6-loadtest
   73* kubectl delete job k6-loadtest
   74* kubectl apply -f k6-job.yaml
   75* kubectl logs -f job/k6-loadtest
   76* kubectl delete job k6-loadtest
   77* kubectl apply -f k6-job.yaml
   78* kubectl logs -f job/k6-loadtest
   79* kubectl delete job k6-loadtest
   80* kubectl apply -f k6-job.yaml
   81* kubectl logs -f job/k6-loadtest
   82* kubectl delete job k6-loadtest
   83* kubectl apply -f k6-job.yaml
   84* kubectl logs -f job/k6-loadtest
   85* kubectl delete job k6-loadtest
   86* kubectl apply -f k6-job.yaml
   87* kubectl logs -f job/k6-loadtest
   88* kubectl delete job k6-loadtest
   89* kubectl apply -f k6-job.yaml
   90* kubectl logs -f job/k6-loadtest
   91* kubectl delete job k6-loadtest
   92* kubectl apply -f k6-job.yaml
   93* kubectl logs -f job/k6-loadtest
   94* kubectl delete job k6-loadtest
   95* kubectl apply -f k6-job.yaml
   96* kubectl logs -f job/k6-loadtest
   97* kubectl delete job k6-loadtest
   98* kubectl apply -f k6-job.yaml
   99* kubectl logs -f job/k6-loadtest
  100* kubectl delete job k6-loadtest
  101* kubectl apply -f k6-job.yaml
  102* kubectl logs -f job/k6-loadtest
  103* kubectl delete job k6-loadtest
  104* kubectl apply -f k6-job.yaml
  105* kubectl logs -f job/k6-loadtest
  106* kubectl delete job k6-loadtest
  107* kubectl apply -f k6-job.yaml
  108* kubectl logs -f job/k6-loadtest
  109* kubectl delete job k6-loadtest
  110* kubectl apply -f k6-job.yaml
  111* kubectl logs -f job/k6-loadtest
  112* kubectl delete job k6-loadtest
  113* kubectl apply -f k6-job.yaml
  114* kubectl logs -f job/k6-loadtest
  115* kubectl get pods
  116* kubectl delete job k6-loadtest
  117* kubectl get pods
  118* kubectl rollout restart deploy/ratelimit\n
  119* kubectl rollout restart deploy/istio-ingressgateway -n istio-system\n
  120* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  curl -s localhost:15000/config_dump | grep -c "envoy.filters.http.ratelimit"
  121* kubectl get pods
  122* kubectl apply -f k6-job.yaml
  123* kubectl logs -f job/k6-loadtest
  124* kubectl delete job k6-loadtest
  125* kubectl apply -f k6-job.yaml
  126* kubectl logs -f job/k6-loadtest
  127* kubectl delete job k6-loadtest
  128* kubectl apply -f k6-job.yaml
  129* kubectl logs -f job/k6-loadtest
  130* kubectl delete job k6-loadtest
  131* kubectl apply -f k6-job.yaml
  132* kubectl logs -f job/k6-loadtest
  133* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"\n
  134* kubectl delete job k6-loadtest
  135* kubectl apply -f k6-job.yaml
  136* kubectl logs -f job/k6-loadtest
  137* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"
  138* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY;"\n
  139* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"
  140* kubectl delete job k6-loadtest
  141* kubectl apply -f k6-job.yaml
  142* kubectl logs -f job/k6-loadtest
  143* kubectl delete job k6-loadtest
  144* kubectl apply -f k6-job.yaml
  145* kubectl logs -f job/k6-loadtest
  146* kubectl delete job k6-loadtest
  147* kubectl apply -f k6-job.yaml
  148* kubectl logs -f job/k6-loadtest
  149* kubectl delete job k6-loadtest
  150* kubectl apply -f k6-job.yaml
  151* kubectl logs -f job/k6-loadtest
  152* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"
  153* kubectl delete job k6-loadtest
  154* kubectl apply -f k6-job.yaml
  155* kubectl logs -f job/k6-loadtest
  156* kubectl delete job k6-loadtest
  157* kubectl apply -f k6-job.yaml
  158* kubectl logs -f job/k6-loadtest
  159* kubectl delete job k6-loadtest
  160* kubectl apply -f k6-job.yaml
  161* kubectl logs -f job/k6-loadtest
  162* kubectl delete job k6-loadtest
  163* kubectl apply -f k6-job.yaml
  164* kubectl logs -f job/k6-loadtest
  165* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"
  166* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY;"
  167* kubectl delete job k6-loadtest
  168* kubectl apply -f k6-job.yaml
  169* kubectl logs -f job/k6-loadtest
  170* kubectl delete job k6-loadtest
  171* kubectl apply -f k6-job.yaml
  172* kubectl logs -f job/k6-loadtest
  173* kubectl delete job k6-loadtest
  174* kubectl apply -f k6-job.yaml
  175* kubectl logs -f job/k6-loadtest
  176* kubectl delete job k6-loadtest
  177* kubectl apply -f k6-job.yaml
  178* kubectl delete job k6-loadtest
  179* kubectl apply -f k6-job.yaml
  180* kubectl logs -f job/k6-loadtest
  181* kubectl delete job k6-loadtest
  182* kubectl apply -f k6-job.yaml
  183* kubectl logs -f job/k6-loadtest
  184* kubectl delete job k6-loadtest
  185* kubectl apply -f k6-job.yaml
  186* kubectl logs -f job/k6-loadtest
  187* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"
  188* kubectl delete job k6-loadtest
  189* kubectl apply -f k6-job.yaml
  190* kubectl logs -f job/k6-loadtest
  191* kubectl delete job k6-loadtest
  192* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"
  193* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY;"
  194* kubectl rollout restart deploy/ratelimit
  195* kubectl rollout restart deployment/istio-ingressgateway -n istio-system
  196* \nfor i in $(seq 1 10); do\n  echo -n "Request $i: "\n  curl -s -o /dev/null -w "%{http_code}\n" \\n    -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n    -H "Content-Type: application/json" \\n    -d '{"title":"test-'$i'","description":"desc","completed":true}'\ndone
  197* kubectl get pods
  198* \nfor i in $(seq 1 10); do\n  echo -n "Request $i: "\n  curl -s -o /dev/null -w "%{http_code}\n" \\n    -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n    -H "Content-Type: application/json" \\n    -d '{"title":"test-'$i'","description":"desc","completed":true}'\ndone
  199* kubectl get pods -l app=ratelimit\n
  200* kubectl get pods -l app=istio-ingressgateway -n istio-system\n
  201* kubectl logs deploy/ratelimit --tail=50\n
  202* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  curl -s localhost:15000/clusters | grep ratelimit
  203* kubectl delete envoyfilter ratelimit-filter -n istio-system\n
  204* kubectl rollout restart deploy/istio-ingressgateway -n istio-system\n
  205* for i in $(seq 1 10); do\n  echo -n "Request $i: "\n  curl -s -o /dev/null -w "%{http_code}\n" \\n    -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n    -H "Content-Type: application/json" \\n    -d '{"title":"test-'$i'","description":"desc","completed":true}'\ndone
  206* curl -X POST http://172.18.255.200/tasks/create \\n  -H "Content-Type: application/json" \\n  -d '{"title":"test","description":"description","completed":true}'
  207* curl -X POST http://172.18.255.200/tasks/create \\n  -H "Content-Type: application/json" \\n  -d '{"title":"test","description":"desc","completed":true}'\n
  208* kubectl get pods
  209* curl -X POST http://172.18.255.200/tasks/create \\n  -H "Content-Type: application/json" \\n  -d '{"title":"test","description":"desc","completed":true}'
  210* for i in $(seq 1 10); do\n  echo -n "Request $i: "\n  curl -s -o /dev/null -w "%{http_code}\n" \\n    -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n    -H "Content-Type: application/json" \\n    -d '{"title":"test-'$i'","description":"desc","completed":true}'\ndone
  211* kubectl logs deploy/ratelimit --tail=50\n
  212* kubectl rollout restart deploy/ratelimit
  213* kubectl rollout restart deployment/istio-ingressgateway -n istio-system
  214* kubectl get pods
  215* for i in $(seq 1 10); do\n  echo -n "Request $i: "\n  curl -s -o /dev/null -w "%{http_code}\n" \\n    -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n    -H "Content-Type: application/json" \\n    -d '{"title":"test-'$i'","description":"desc","completed":true}'\ndone
  216* kubectl delete job k6-loadtest
  217* kubectl apply -f k6-job.yaml
  218* kubectl logs -f job/k6-loadtest
  219* kubectl delete job k6-loadtest
  220* kubectl get pods -l app=ratelimit
  221* kubectl logs deploy/ratelimit\n
  222* kubectl logs deploy/ratelimit | grep error
  223* kubectl rollout restart deploy/ratelimit
  224* kubectl logs deploy/ratelimit | grep error
  225* curl localhost:15000/clusters | grep ratelimit
  226* kubectl rollout status deployment/istio-ingressgateway -n istio-system\n
  227* kubectl rollout status deployment/ratelimit\n
  228* kubectl rollout restart deploy/ratelimit\n
  229* kubectl rollout status deploy/ratelimit\n
  230* kubectl logs deploy/ratelimit --tail=20 | grep -i "error\|config"\n
  231* kubectl logs deploy/ratelimit --tail=20\n
  232* kubectl logs deploy/ratelimit --tail=20 | grep -i "error"\n
  233* kubectl port-forward deploy/ratelimit 6070:6070 &\ncurl http://localhost:6070/rlconfig | jq
  234* kubectl get pods -n istio-system\n
  235* # Убедиться, что цепочка работает (1 запрос)\nkubectl exec -it deploy/tasks-service -c istio-proxy -- \\n  curl -s -o /dev/null -w "%{http_code}\n" \\n  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n  -H "Content-Type: application/json" \\n  -d '{"title":"test","description":"desc","completed":true}'
  236* kubectl rollout restart deploy/ratelimit\n
  237* kubectl rollout status deploy/ratelimit\n
  238* \nfor i in $(seq 1 10); do\n  echo -n "Request $i: "\n  curl -s -o /dev/null -w "%{http_code}\n" \\n    -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n    -H "Content-Type: application/json" \\n    -d '{"title":"test-'$i'","description":"desc","completed":true}'\ndone\n
  239* for i in $(seq 1 10); do\n  echo -n "Request $i: "\n  curl -s -o /dev/null -w "%{http_code}\n" \\n    -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n    -H "Content-Type: application/json" \\n    -d '{"title":"test-'$i'"}'\ndone
  240* # Убедиться, что цепочка работает (1 запрос)\nkubectl exec -it deploy/tasks-service -c istio-proxy -- \\n  curl -s -o /dev/null -w "%{http_code}\n" \\n  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n  -H "Content-Type: application/json" \\n  -d '{"title":"test","description":"desc","completed":true}'
  241* for i in $(seq 1 10); do\n  echo -n "Request $i: "\n  curl -s -o /dev/null -w "%{http_code}\n" \\n    -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n    -H "Content-Type: application/json" \\n    -d '{"title":"test-'$i'","description":"desc","completed":true}'\ndone
  242* kubectl port-forward -n istio-system svc/istio-ingressgateway 8080:80\n
  243* for i in $(seq 1 10); do\n  echo -n "Request $i: "\n  curl -s -o /dev/null -w "%{http_code}\n" \\n    -X POST http://localhost:8080/tasks/create \\n    -H "Content-Type: application/json" \\n    -d '{"title":"test-'$i'","description":"desc","completed":true}'\ndone
  244* git add .
  245* git commit -m "Зафиксировать: пройдено тестирование в kind для слоев: сервис+бд, spring-cloud-gateway, istio, ratelimit"
  246* git push origin feature/testing_v2
  247* cd Devs/code/wiki/k8s-for-developers
  248* git add .
  249* git commit -m "Добавлена информация и тестировании в kind - разобрана по частям"
  250* git push origin master
  251* git switch -c feature/auth
  252* git add .
  253* git commit -m"init branch auth"
  254* git push origin feature/auth
  255* mkdir keycloak
  256* git add .
  257* git commit -m"Инициализирована ветка auth, создана папка keycloack и манифестом"
  258* git push origin feature/auth
  259* git add keycloak/k8s/keycloak-deployment.yaml
  260* git commit -m"FIX: обновлен манифест для использования не in-memory БД а postgres"
  261* git push origin feature/auth
  262* kubectl get pods
  263* kubectl get pods -n keycloak
  264* kubectl get pods
  265* kubectl get pods -n keycloak
  266* kubectl delete namespace keycloak
  267* kubectl get namespaces
  268* kubectl get pods
  269* git add keycloak/k8s/keycloak-deployment.yaml
  270* git commit -m"FIX: обновлен манифест для использования в namespace default"
  271* git push origin feature/auth
  272* kubectl get pods
  273* kubectl port-forward -n keycloak svc/keycloak 8080:80\n
  274* kubectl port-forward -n default svc/keycloak 8080:80
  275* kubectl run curl-test --image=curlimages/curl -i --tty --rm -- sh
  276* curl -i -X POST http://istio-ingressgateway.istio-system\n
  277* kubectl run curl-test --image=curlimages/curl -i --tty --rm -- sh
  278* uptime
  279* mvn clean package
  280* kubectl apply -f k8s/gateway/gateway-rbac.yaml
  281* kubectl apply -f k8s/gateway/gateway-deployment.yaml
  282* kubectl apply -f k8s/istio/istio-gateway.yaml
  283* kubectl apply -f k8s/istio/istio-virtualservice.yaml
  284* kubectl apply -f k8s/istio/istio-security.yaml
  285* kubectl apply -f k8s/ratelimit/ratelimit-config.yaml
  286* kubectl apply -f k8s/ratelimit/ratelimit-deployment.yaml
  287* kubectl apply -f k8s/ratelimit/ratelimit-envoyfilter.yaml
  288* kubectl apply -f k8s/ratelimit/ratelimit-config.yaml
  289* kubectl apply -f k8s/ratelimit/ratelimit-envoyfilter.yaml
  290* kubectl apply -f k8s/ratelimit/ratelimit-config.yaml
  291* kubectl apply -f k8s/istio/istio-auth.yaml
  292* kubectl apply -f k8s/keycloak-deployment.yaml
  293* cd Devs/code/cources/microservices-cource/sb-k8s-java/todos
  294* cd Devs/code/cources/microservices-cource/sb-k8s-java/todos/
  295* kubectl run curl-test --image=curlimages/curl -i --tty --rm -- sh
  296* kubectl get pods
  297* kubectl delete deployment curl-test
  298* kubectl delete pods curl-test
  299* kubectl run curl-test --image=curlimages/curl -i --tty --rm -- sh
  300* kubectl port-forward -n default svc/keycloak 8080:80
  301* kubectl get pods
  302* kubectl port-forward -n default svc/keycloak 8080:80
  303* kubectl run curl-test --image=curlimages/curl -i --tty --rm -- sh
  304* python3 -c '\np = "http://"\nh1 = "keycloak.default"\nh2 = "keycloak.default.svc.cluster.local"\nr = "/realms/loadtest"\nc = "/protocol/openid-connect/certs"\nprint(f"  jwtRules:\n    - issuer: \"{p}{h1}{r}\"\n      jwksUri: \"{p}{h2}{r}{c}\"\n      forwardOriginalToken: true")\n'\n
  305* kubectl rollout restart deploy/ratelimit
  306* kubectl rollout status deploy/ratelimit
  307* kubectl get pods
  308* kubectl delete deployment curl-test
  309* kubectl delete pods curl-test
  310* kubectl get pods
  311* cd tasks/k6/
  312* kubectl apply -f k6-auth-job.yaml
  313* kubectl logs -f job/k6-loadtest-auth\n
  314* kubectl delete -f k6-auth-job.yaml
  315* kubectl get pods
  316* kubectl apply -f k6-auth-job.yaml
  317* kubectl logs -f job/k6-loadtest-auth
  318* kubectl delete -f k6-auth-job.yaml
  319* kubectl apply -f k6-auth-job.yaml
  320* kubectl logs -f job/k6-loadtest-auth
  321* kubectl delete -f k6-auth-job.yaml
  322* kubectl apply -f k6-auth-job.yaml
  323* kubectl logs -f job/k6-loadtest-auth
  324* kubectl delete -f k6-auth-job.yaml
  325* kubectl apply -f k6-auth-job.yaml
  326* kubectl logs -f job/k6-loadtest-auth
  327* history 1000
  328* history 750
  329* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"
  330* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY;"\n
  331* kubectl apply -f k6-auth-job.yaml
  332* kubectl logs -f job/k6-loadtest-auth
  333* kubectl delete -f k6-auth-job.yaml
  334* kubectl apply -f k6-auth-job.yaml
  335* kubectl logs -f job/k6-loadtest-auth
  336* kubectl delete -f k6-auth-job.yaml
  337* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY;"
  338* kubectl apply -f k6-auth-job.yaml
  339* kubectl logs -f job/k6-loadtest-auth
  340* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  341* kubectl delete -f k6-auth-job.yaml
  342* kubectl apply -f k6-auth-job.yaml
  343* kubectl logs -f job/k6-loadtest-auth
  344* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  345* kubectl delete -f k6-auth-job.yaml
  346* kubectl apply -f k6-auth-job.yaml
  347* kubectl logs -f job/k6-loadtest-auth
  348* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  349* kubectl delete -f k6-auth-job.yaml
  350* kubectl apply -f k6-auth-job.yaml
  351* kubectl logs -f job/k6-loadtest-auth
  352* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  353* kubectl delete -f k6-auth-job.yaml
  354* kubectl apply -f k6-auth-job.yaml
  355* kubectl logs -f job/k6-loadtest-auth
  356* kubectl delete -f k6-auth-job.yaml
  357* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  358* kubectl apply -f k6-auth-job.yaml
  359* kubectl logs -f job/k6-loadtest-auth
  360* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  361* kubectl delete -f k6-auth-job.yaml
  362* kubectl apply -f k6-auth-job.yaml
  363* kubectl logs -f job/k6-loadtest-auth
  364* kubectl delete -f k6-auth-job.yaml
  365* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  366* kubectl apply -f k6-auth-job.yaml
  367* kubectl logs -f job/k6-loadtest-auth
  368* kubectl delete -f k6-auth-job.yaml
  369* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  370* kubectl apply -f k6-auth-job.yaml
  371* kubectl logs -f job/k6-loadtest-auth
  372* kubectl delete -f k6-auth-job.yaml
  373* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  374* kubectl apply -f k6-auth-job.yaml
  375* kubectl logs -f job/k6-loadtest-auth
  376* kubectl delete -f k6-auth-job.yaml
  377* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  378* kubectl apply -f k8s/keycloak-postgres-deployment.yaml
  379* kubectl apply -f k8s/istio/istio-auth.yaml
  380* kubectl apply -f k8s/ratelimit/ratelimit-config.yaml
  381* cd Devs/code/cources/microservices-cource/sb-k8s-java/todos/
  382* cd Devs/code/cources/microservices-cource/sb-k8s-java/todos/tasks/k6/
  383* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  curl -s localhost:15000/stats | grep -i "jwks\|jwt_authn"
  384* kubectl apply -f k6-auth-job.yaml
  385* kubectl logs -f job/k6-loadtest-auth
  386* kubectl delete -f k6-auth-job.yaml
  387* kubectl get pods
  388* kubectl apply -f k6-auth-job.yaml
  389* kubectl logs -f job/k6-loadtest-auth
  390* kubectl delete -f k6-auth-job.yaml
  391* kubectl port-forward -n default svc/keycloak 8080:80
  392* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"
  393* kubectl delete -f k6-auth-job.yaml
  394* kubectl apply -f k6-auth-job.yaml
  395* kubectl logs -f job/k6-loadtest-auth
  396* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  curl -s localhost:15000/stats | grep -i "jwks\|jwt_authn"
  397* kubectl top pods -l app=keycloak\n
  398* kubectl get pods
  399* kubectl top pods -l app=keycloak
  400* kubectl logs deploy/keycloak --tail=50 | grep -i "error\|timeout"\n
  401* kubectl delete -f k6-auth-job.yaml
  402* kubectl apply -f k6-auth-job.yaml
  403* kubectl logs -f job/k6-loadtest-auth
  404* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  405* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "SELECT count(*) FROM tasks;"
  406* kubectl delete -f k6-auth-job.yaml
  407* kubectl apply -f k6-auth-job.yaml
  408* kubectl logs -f job/k6-loadtest-auth
  409* kubectl logs deploy/keycloak --tail=100 | grep -c "POST /token"\n
  410* kubectl logs deploy/keycloak --tail=100
  411* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  412* kubectl delete -f k6-auth-job.yaml
  413* kubectl apply -f k6-auth-job.yaml
  414* kubectl logs -f job/k6-loadtest-auth
  415* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  curl -s localhost:15000/stats | grep -i "jwks\|jwt_authn"
  416* kubectl top pods -l app=keycloak\n
  417* kubectl delete -f k6-auth-job.yaml
  418* kubectl apply -f k6-auth-job.yaml
  419* kubectl logs -f job/k6-loadtest-auth
  420* kubectl logs deploy/keycloak --tail=100 | grep -c "POST /token"\n
  421* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  curl -s localhost:15000/stats | head -20
  422* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  pilot-agent request GET stats | head -20
  423* kubectl get requestauthentication -A
  424* kubectl get authorizationpolicy -A\n
  425* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  curl -s localhost:15000/stats | grep -i "jwt\|authn"
  426* kubectl exec -it deploy/tasks-service -c istio-proxy -- \\n  curl -s -o /dev/null -w "%{http_code}\n" \\n  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n  -H "Content-Type: application/json" \\n  -d '{"title":"no-token", "description":"desc","completed":true}'
  427* kubectl get authorizationpolicy -A -o yaml | grep -A10 "requestPrincipals"\n
  428* docker stats --no-stream
  429* kubectl describe pod:\n\n
  430* kubectl describe pod
  431* kubectl describe pod -l app=keycloak | grep -A5 "Limits\|Requests"\n
  432* kubectl get pods | grep -i key\n
  433* kubectl logs keycloak-84cd77df95-drrh8 --tail=100 | head -30\n
  434* kubectl describe pod keycloak-84cd77df95-drrh8 | grep -A5 "Liveness\|Last State"
  435* kubectl describe pod keycloak-84cd77df95-drrh8 | grep -B2 -A2 "Last State"\n
  436* kubectl describe pod keycloak-postgres-795654b985-cjs9l | grep -B2 -A2 "Last State"\n
  437* kubectl rollout restart deploy/keycloak\n
  438* kubectl rollout status deploy/keycloak\n
  439* kubectl rollout status deploy/keycloak
  440* kubectl delete deployment keycloak
  441* kubectl get pods
  442* kubectl describe pod keycloak-postgres-795654b985-cjs9l | grep -A5 "Volumes"\n
  443* kubectl logs keycloak-postgres-795654b985-cjs9l --previous --tail=50
  444* kubectl get deploy keycloak-postgres -o yaml | grep -A10 "livenessProbe\|readinessProbe"\n
  445* kubectl get deploy keycloak-postgres -o yaml
  446* kubectl rollout history deploy/keycloak-postgres\n
  447* kubectl describe node tasks-cluster-control-plane | grep -A5 "Conditions:"\n
  448* kubectl get pods | grep keycloak\n
  449* kubectl get pods
  450* kubectl delete -f k6-auth-job.yaml
  451* kubectl get pods
  452* kubectl rollout status deploy/keycloak\n
  453* kubectl delete deployment keycloak
  454* kubectl get pods
  455* watch -n 30 'kubectl get pods | grep keycloak'\n
  456* brew install watch
  457* watch -n 30 'kubectl get pods | grep keycloak'
  458* kubectl get pods
  459* kubectl apply -f k6-auth-job.yaml
  460* kubectl logs -f job/k6-loadtest-auth
  461* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  462* kubectl delete -f k6-auth-job.yaml
  463* kubectl apply -f k6-auth-job.yaml
  464* kubectl logs -f job/k6-loadtest-auth
  465* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  466* kubectl delete -f k6-auth-job.yaml
  467* kubectl logs -f job/k6-loadtest-auth
  468* kubectl apply -f k6-auth-job.yaml
  469* kubectl logs -f job/k6-loadtest-auth
  470* kubectl delete -f k6-auth-job.yaml
  471* kubectl apply -f k6-auth-job.yaml
  472* kubectl logs -f job/k6-loadtest-auth
  473* kubectl delete -f k6-auth-job.yaml
  474* kubectl apply -f k6-auth-job.yaml
  475* kubectl logs -f job/k6-loadtest-auth
  476* kubectl port-forward -n default svc/keycloak 8080:80
  477* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  478* kubectl delete -f k6-auth-job.yaml
  479* kubectl apply -f k6-auth-job.yaml
  480* kubectl logs -f job/k6-loadtest-auth
  481* kubectl delete -f k6-auth-job.yaml
  482* kubectl port-forward -n default svc/keycloak 8080:80
  483* kubectl apply -f k6-auth-job.yaml
  484* kubectl logs -f job/k6-loadtest-auth
  485* kubectl delete -f k6-auth-job.yaml
  486* kubectl delete deployment keycloak
  487* kubectl get pods
  488* kubectl port-forward -n default svc/keycloak 8080:80
  489* kubectl rollout restart deployment/istio-ingressgateway -n istio-system
  490* kubectl apply -f k6-auth-job.yaml
  491* kubectl logs -f job/k6-loadtest-auth
  492* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  493* kubectl delete -f k6-auth-job.yaml
  494* kubectl apply -f k6-auth-job.yaml
  495* kubectl logs -f job/k6-loadtest-auth
  496* kubectl delete -f k6-auth-job.yaml
  497* kubectl apply -f k6-auth-job.yaml
  498* kubectl logs -f job/k6-loadtest-auth
  499* kubectl exec -it tasks-postgres-deployment-7b878bf5-zbfwp -- psql -U admin -d tasksdb -c "TRUNCATE TABLE tasks RESTART IDENTITY CASCADE;"
  500* kubectl delete -f k6-auth-job.yaml
  501* kubectl apply -f k6-auth-job.yaml
  502* kubectl logs -f job/k6-loadtest-auth
  503* kubectl delete -f k6-auth-job.yaml
  504* kubectl apply -f k6-auth-job.yaml
  505* kubectl logs -f job/k6-loadtest-auth
  506* kubectl delete -f k6-auth-job.yaml
  507* kubectl apply -f k6-auth-job.yaml
  508* kubectl logs -f job/k6-loadtest-auth
  509* kubectl delete -f k6-auth-job.yaml
  510* kubectl apply -f k6-auth-job.yaml
  511* kubectl logs -f job/k6-loadtest-auth
  512* kubectl delete -f k6-auth-job.yaml
  513* git add .
  514* git commit -m "Настроена аутентификаци и проведено нагрузочное тестирование слоя с Keycloak"
  515* git push origin feature/auth
  516* git switch -c feature/kind-kafka-testing
  517* git push -u origin feature/kind-kafka-testing
  518* git add .
  519* git commit -m "В config-server для config-repo переключена ветка на feature/kind-kafka-testing(текущая)"
  520* git push -u origin feature/kind-kafka-testing
  521* helm repo add jaegertracing https://jaegertracing.github.io/helm-charts\n
  522* helm repo update
  523* helm install jaeger jaegertracing/jaeger -n monitoring --set allInOne.enabled=true --set storage.type=memory\n
  524* helm uninstall jaegertracing
  525* helm repo remove jaegertracing
  526* helm repo remove grafana
  527* helm repo remove prometheus-community
  528* helm repo list
  529* kubectl get pods -n istio-system\n
  530* kubectl get cm istio -n istio-system -o yaml
  531* kubectl edit cm istio -n istio-system
  532* kubectl get pods -n istio-system | grep jaeger\n
  533* kubectl get svc -n istio-system | grep -E "tracing|zipkin"\n
  534* kubectl logs -n istio-system deploy/istio-ingressgateway --tail=50 | grep -i "trace\|jaeger"\n
  535* kubectl port-forward -n istio-system svc/tracing 16686:16686\n
  536* kubectl port-forward -n istio-system svc/tracing 16686:80
  537* istioctl proxy-config bootstrap deploy/istio-ingressgateway -n istio-system | grep -A5 "tracing"
  538* kubectl get telemetry -n istio-system -o yaml\n
  539* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  pilot-agent request GET stats | grep -i "tracing\|zipkin\|otel"
  540* kubectl exec -it deploy/tasks-service -c istio-proxy -- \\n  curl -s -o /dev/null -w "%{http_code}\n" \\n  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n  -H "Content-Type: application/json" \\n  -d '{"title":"trace-test","description":"desc","completed":true}'
  541* kubectl rollout status deploy/istiod -n istio-system\n
  542* kubectl rollout restart deploy/istio-ingressgateway -n istio-system\n
  543* kubectl rollout status deploy/istio-ingressgateway -n istio-system\n
  544* kubectl get telemetry -A\n
  545* kubectl port-forward -n default svc/keycloak 8080:80
  546* kubectl rollout status deploy/istiod -n istio-system\n
  547* kubectl get configmap istio -n istio-system -o yaml | grep -A5 "extensionProviders"\n
  548* kubectl rollout restart deploy/istio-ingressgateway -n istio-system\n
  549* kubectl rollout status deploy/istio-ingressgateway -n istio-system\n
  550* kubectl get telemetry -A -o yaml | grep -A5 "providers"\n
  551* kubectl exec -it deploy/tasks-service -c istio-proxy -- \\n  curl -s -o /dev/null -w "%{http_code}\n" \\n  -X POST http://istio-ingressgateway.istio-system:80/tasks/create \\n  -H "Content-Type: application/json" \\n  -d '{"title":"trace-test","description":"desc","completed":true}'
  552* kubectl port-forward -n istio-system svc/tracing 16686:80\n
  553* kubectl get svc tracing -n istio-system\n
  554* kubectl get pods -n istio-system
  555* kubectl get pods
  556* kubectl rollout restart deploy/istio-ingressgateway -n istio-system\n
  557* kubectl rollout status deploy/istio-ingressgateway -n istio-system\n
  558* kubectl get configmap istio -n istio-system -o yaml | grep -A3 extensionProviders\n
  559* TOKEN=$(curl -s -X POST http://keycloak.default/realms/loadtest/protocol/openid-connect/token \\n  -H "Content-Type: application/x-www-form-urlencoded" \\n  -d "grant_type=client_credentials" \\n  -d "client_id=k6-client" \\n  -d "client_secret=XPHPJjP6VJhLGiqWWbsOxLzuDAOCnRn3" \\n  | jq -r '.access_token')
  560* echo "Token length: ${#TOKEN}"\n
  561* RESPONSE=$(curl -s -X POST "http://keycloak.default/realms/loadtest/protocol/openid-connect/token" -d "grant_type=client_credentials" -d "client_id=k6-client" -d "client_secret=XPHPJjP6VJhLGiqWWbsOxLzuDAOCnRn3")\n
  562* echo "$RESPONSE"
  563* curl -v -X POST "http://istio-ingressgateway.istio-system/tasks/create"\n
  564* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh\n
  565* kubectl port-forward -n default svc/keycloak 8081:80 &\n
  566* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  pilot-agent request GET stats | grep -i "tracing\|otel"
  567* kubectl rollout restart deploy/istio-ingressgateway -n istio-system\n
  568* kubectl rollout status deploy/istio-ingressgateway -n istio-system\n
  569* kubectl exec -it deploy/istio-ingressgateway -n istio-system -c istio-proxy -- \\n  pilot-agent request GET stats | grep -i "tracing\|otel"
  570* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  571* kubectl port-forward -n istio-system svc/tracing 16686:80\n
  572* kubectl port-forward -n default svc/keycloak 8081:80 &
  573* jobs
  574* lsof -i :8081
  575* kill 22245
  576* lsof -i :8081
  577* kubectl port-forward -n default svc/keycloak 8081:80 &
  578* kubectl port-forward -n default svc/keycloak 8081:80
  579* kubectl port-forward -n keycloak svc/keycloak 8080:80
  580* kubectl port-forward -n default svc/keycloak 8080:80
  581* kubectl port-forward -n istio-system svc/tracing 16686:80
  582*   kubectl exec -it deploy/tasks-service -c istio-proxy -- sh\n
  583* kubectl get pods
  584* kubectl delete secrets postgres-credentials
  585* kubectl delete deployment tasks-service
  586* kubectl delete deployment tasks-postgres-deployment
  587* git add config-repo/users-service.yaml
  588* git commit -m "Добавлен манифест users-service.yaml"
  589* git push -u origin feature/kind-kafka-testing
  590* cd ../../users/
  591* docker build -t myorg/users-service:1.0 .
  592* kind load docker-image myorg/users-service:1.0 --name tasks-cluster
  593* cd ../tasks
  594* docker build -t myorg/tasks-service:1.0 .
  595* kind load docker-image myorg/tasks-service:1.0 --name tasks-cluster\n
  596* kubectl get pods
  597* kubectl logs deploy/users-service
  598* kubectl delete deployment users-service
  599* dc ../users/
  600* cd ../users
  601* docker build -t myorg/users-service:1.0 .
  602* kind load docker-image myorg/users-service:1.0 --name tasks-cluster
  603* kubectl get pods
  604* kubectl logs deploy/users-service
  605* kubectl delete deployment users-service
  606* kubectl get pods
  607* kubectl logs deploy/users-service
  608* kubectl exec deploy/users-service -- \\n  curl -s http://localhost:8092/actuator/env | \\n  jq '.propertySources[] | select(.properties["spring.kafka.bootstrap-servers"]) | \n      {name, value}'
  609* kubectl get pods
  610* kubectl exec deploy/users-service -c istio-proxy -- \\n  curl -s http://localhost:8092/actuator/env | \\n  jq '.propertySources[] | select(.properties["spring.kafka.bootstrap-servers"]) | \n      {name, value}'
  611* kubectl port-forward deploy/users-service 8092:8092\n
  612* curl -s http://localhost:8092/actuator/env | \\n  jq '.propertySources[] | select(.properties["spring.kafka.bootstrap-servers"]) | \n      {name, value}'
  613* kubectl exec deploy/users-service -- \\n  wget -qO- http://localhost:8092/actuator/env
  614* kubectl logs deploy/users-service | grep -i "bootstrap.servers\|group.id\|kafka"
  615* kubectl logs deploy/users-service | grep -i "connected"
  616* kubectl logs deploy/users-service | grep -i "uccessfully connected"
  617* kubectl exec deploy/users-service -c istio-proxy -- \\n  curl -s http://localhost:8092/actuator/env | \\n  jq '.propertySources[] | select(.properties["spring.kafka.bootstrap-servers"]) | \n      {name, value}'
  618* kubectl port-forward deploy/users-service 8092:8092\n
  619* curl -s http://localhost:8092/actuator/env | \\n  jq '.propertySources[] | select(.properties["spring.kafka.bootstrap-servers"]) | \n      {name, value}'
  620* kubectl exec deploy/users-service -- \\n  wget -qO- http://localhost:8092/actuator/env
  621* kubectl exec deploy/users-service -c istio-proxy -- \\n  curl -s -w "\nHTTP_CODE: %{http_code}\n" \\n  http://localhost:8092/actuator/env | head -20
  622* docker build -t myorg/users-service:1.0 .
  623* kind load docker-image myorg/users-service:1.0 --name tasks-cluster
  624* kubectl delete deployment users-service
  625* kubectl get pods
  626* kubectl exec deploy/users-service -c istio-proxy -- \\n  curl -s -w "\nHTTP_CODE: %{http_code}\n" \\n  http://localhost:8092/actuator/env | head -20
  627* kubectl logs deploy/users-service | grep -iE "bootstrap.servers|group.id|connected to node"\n
  628* kubectl exec deploy/users-service -- env | grep -iE "SERVER_PORT|PORT"\n
  629* kubectl exec deploy/users-service -c istio-proxy -- \\n  curl -s -w "\nCODE: %{http_code}\n" http://localhost:<ПОРТ>/actuator/env | head -30
  630* kubectl exec deploy/users-service -c istio-proxy -- \\n  curl -s -w "\nCODE: %{http_code}\n" http://localhost:<8092>/actuator/env | head -30
  631* kubectl exec deploy/users-service -c istio-proxy -- \\n  curl -s -w "\nCODE: %{http_code}\n" http://localhost:8092/actuator/env | head -30
  632* kubectl logs deploy/users-service | grep -iE "bootstrap.servers|group.id|connected"\n
  633* pwgen 15
  634* kubectl logs deploy/users-service | grep -i "auto.offset.reset"\n
  635* docker build -t myorg/users-service:1.0 .
  636* kind load docker-image myorg/users-service:1.0 --name tasks-cluster
  637* kubectl delete deployment users-service
  638*   kubectl exec -it deploy/tasks-service -c istio-proxy -- sh\n
  639* kubectl port-forward -n default svc/keycloak 8080:80
  640* kubectl logs -f deploy/users-service
  641* kubectl delete deployment users-service
  642* docker build -t myorg/users-service:1.0 .
  643* kind load docker-image myorg/users-service:1.0 --name tasks-cluster
  644* kubectl logs -f deploy/users-service
  645* kubectl port-forward -n istio-system svc/tracing 16686:80\n
  646* git add .
  647* git commit -m"Зафиксировать: настроено отправка сообщения в tasks-service через кафку и получение в users-service"
  648* git push -u origin feature/kind-kafka-testing
  649* kubectl port-forward -n default svc/keycloak 8080:80
  650*   kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  651* kubectl logs -f deploy/users-service
  652* kubectl port-forward -n istio-system svc/tracing 16686:80
  653* kubectl get pods
  654* kubectl exec -it deploy/kafka-deployment -- \\n  kafka-console-consumer.sh --bootstrap-server localhost:9092 \\n  --topic tasks-events --from-beginning --max-messages 1 \\n  --property print.headers=true
  655* kubectl exec -it deploy/kafka-deployment -- \\n  kafka-console-consumer --bootstrap-server localhost:9092 \\n  --topic tasks-events --from-beginning --max-messages 1 \\n  --property print.headers=true
  656* kubectl exec deploy/tasks-service -c tasks-service -- \\n  ls /app/BOOT-INF/lib/ | grep -E "micrometer-tracing|opentelemetry"
  657* kubectl logs deploy/tasks-service | grep -i "observation-enabled\|observationEnabled"
  658* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o "spring.kafka.template.observation-enabled[^,]*"
  659* cd ../tasks
  660* docker build -t myorg/tasks-service:1.0 .
  661* kind load docker-image myorg/tasks-service:1.0 --name tasks-cluster
  662* kubectl delete deployment tasks-service
  663* kubectl get pods
  664* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  665* kubectl logs deploy/tasks-service
  666* kubectl logs deploy/tasks-service | grep -i "span"
  667* kubectl logs deploy/tasks-service
  668* kubectl exec deploy/tasks-service -c tasks-service -- \\n  ls /app/BOOT-INF/lib/ | grep -E "micrometer-tracing|opentelemetry"
  669* kubectl logs deploy/tasks-service | grep -iE "span|kafka.send|observation"\n
  670* grep -A2 "micrometer-tracing\|opentelemetry-exporter-otlp" tasks-service/pom.xml\n
  671* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  find / -name "micrometer-tracing*.jar" -o -name "opentelemetry-exporter-otlp*.jar" 2>/dev/null'
  672* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  find / -name "*.jar" 2>/dev/null | grep -E "micrometer-tracing|opentelemetry" | head -5\n'
  673* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o "management.tracing.sampling.probability[^,]*"
  674* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o "logging.level.io.micrometer.tracing[^,]*"
  675* docker run --rm myorg/tasks-service:1.0 sh -c '\n  find / -name "micrometer-tracing*.jar" 2>/dev/null | head -3\n'
  676* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  find / -name "micrometer-tracing*.jar" 2>/dev/null\n'
  677* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o "management.tracing.sampling.probability[^,]*"
  678* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o "logging.level.io.micrometer.tracing[^,]*"
  679* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  find / -name "micrometer-tracing*.jar" 2>/dev/null\n'
  680* docker build -t myorg/tasks-service:1.0 .
  681* kind load docker-image myorg/tasks-service:1.0 --name tasks-cluster
  682* kubectl rollout restart deploy/tasks-service
  683* kubectl get pods
  684* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  find / -name "micrometer-tracing*.jar" 2>/dev/null\n'
  685* kubectl rollout restart deploy/tasks-service\n
  686* kubectl get pods
  687* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o '"spring.kafka.bootstrap-servers":{"value":"[^"]*"'
  688* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o '"management.tracing.sampling.probability":{"value":"[^"]*"'
  689* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -A 2 -B 2 "management.tracing"
  690* kubectl logs deploy/tasks-service -c tasks-service --tail=100
  691* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o '"management.tracing.sampling.probability":{"value":"[^"]*"'
  692* kubectl exec deploy/tasks-service -c istio-proxy -- curl -s http://localhost:8091/actuator/env | grep -i tracing
  693* kubectl exec deploy/tasks-service -c istio-proxy -- curl -s http://localhost:8091/actuator/env | jq '.propertySources[]?.properties | with_entries(select(.key | contains("tracing")))'
  694* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o '"spring.kafka.template.observation-enabled":{"value":"[^"]*"'
  695* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o '"management.tracing.sampling.probability":{"value":"[^"]*"'
  696* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  grep -o '"spring.kafka.template.observation-enabled":{"value":"[^"]*"'
  697* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  find / -name "micrometer-tracing*.jar" 2>/dev/null\n'
  698* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  find / -name "application-k8s.yaml" 2>/dev/null\n'
  699* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  find / -name "application.yaml" 2>/dev/null\n'
  700* # imageID в поде\nkubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'\n\n# imageID в Docker\ndocker images myorg/tasks-service:1.0 --format "{{.ID}}"
  701* kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
  702* docker images myorg/tasks-service:1.0 --format "{{.ID}}"\n
  703* kubectl exec deploy/tasks-service -c tasks-service -- sh -c 'which find; echo "---"; ls /app'
  704* kubectl exec deploy/tasks-service -c tasks-service -- ls /app/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
  705* kubectl exec deploy/tasks-service -c tasks-service -- ls /app/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
  706* kubectl exec deploy/tasks-service -c tasks-service -- ls /workspace/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
  707* kubectl delete deployment tasks-service
  708* kubectl get pods
  709* kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
  710* docker images myorg/tasks-service:1.0 --format "{{.ID}}"
  711* kubectl delete deployment tasks-service
  712* docker build -t myorg/tasks-service:1.0 .
  713* kind load docker-image myorg/tasks-service:1.0 --name tasks-cluster
  714* kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
  715* docker images myorg/tasks-service:1.0 --format "{{.ID}}"
  716* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  jq '.propertySources[]?.properties | with_entries(select(.key | contains("kafka.template")))'
  717* kubectl logs deploy/tasks-service | grep -i "kafka.send"
  718* kubectl logs deploy/tasks-service
  719* kubectl port-forward -n default svc/keycloak 8080:80
  720* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  721* kubectl get pods
  722* kubectl port-forward -n default svc/keycloak 8080:80
  723* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  724* kubectl logs deploy/tasks-service | grep -i "kafka.send"
  725* kubectl port-forward -n default svc/keycloak 8080:80
  726* kubectl rollout restart deploy/tasks-service
  727* kubectl get pods
  728* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  729* kubectl logs deploy/tasks-service | grep -i "kafka.send"
  730* kubectl logs deploy/tasks-service
  731* kubectl exec deploy/tasks-service -c tasks-service -- \\n  ls /app/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
  732* kubectl exec deploy/tasks-service -c tasks-service -- ls /app/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
  733* kubectl exec deploy/tasks-service -c tasks-service -- ls /workspace/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
  734* kubectl exec deploy/tasks-service -c tasks-service -- ls -la /app/ 2>/dev/null
  735* kubectl exec deploy/tasks-service -c tasks-service -- \\n  ls /app/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
  736* kubectl exec deploy/tasks-service -c tasks-service -- ls /app/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
  737* kubectl exec deploy/tasks-service -c tasks-service -- ls /workspace/BOOT-INF/lib/ 2>/dev/null | grep -E "micrometer|opentelemetry"
  738* kubectl exec deploy/tasks-service -c tasks-service -- ls -la /app/ 2>/dev/null\n
  739* kubectl delete deployment tasks-service
  740* docker build --no-cache -t myorg/tasks-service:1.2 .\n
  741* kind load docker-image myorg/tasks-service:1.2 --name tasks-cluster
  742* kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.2\n
  743* kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.2
  744* docker build --no-cache -t myorg/tasks-service:1.2 .
  745* kind load docker-image myorg/tasks-service:1.2 --name tasks-cluster
  746* kubectl rollout restart deploy/tasks-service
  747* kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.2
  748* kubectl get pods
  749* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  750* kubectl logs deploy/tasks-service | grep -iE "span|observation|kafka.send|create.*scope"\n
  751* kubectl exec deploy/tasks-service -c tasks-service -- java -Djarmode=layertools -jar /app/app.jar list
  752* kubectl exec deploy/tasks-service -c tasks-service -- jar tf /app/app.jar | grep -E "micrometer|opentelemetry"
  753* kubectl exec deploy/tasks-service -c tasks-service -- unzip -l /app/app.jar | grep -E "micrometer|opentelemetry"
  754* kubectl logs deploy/tasks-service --tail=200
  755* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  jar tf /app/app.jar 2>/dev/null | grep -E "micrometer-tracing|opentelemetry" | head -20\n'
  756* kubectl exec deploy/tasks-service -c tasks-service -- sh -c '\n  unzip -l /app/app.jar 2>/dev/null | grep -E "micrometer-tracing|opentelemetry" | head -20\n'
  757* kubectl cp default/$(kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].metadata.name}'):/app/app.jar /tmp/app.jar\nunzip -l /tmp/app.jar | grep -E "micrometer-tracing|opentelemetry" | head -20
  758* kubectl logs deploy/tasks-service
  759* kubectl logs deploy/tasks-service | grep -iE "span|observation|kafka.send|scope"\n
  760* kubectl logs deploy/tasks-service | grep -iE "kafka.send|Observation started|Creating new span"\n
  761* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/env | \\n  jq '.propertySources[]?.properties | with_entries(select(.key | contains("logging.level")))'
  762* kubectl exec deploy/tasks-service -- curl -s http://localhost:8091/actuator/mappings | jq '.'
  763* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/beans | \\n  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|observation|kafka"
  764* kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].status.containerStatuses[0].imageID}'
  765* kubectl get pod -l app=tasks-service -o jsonpath='{.items[0].metadata.creationTimestamp}'\n
  766* kubectl delete deployment tasks-service
  767* docker build --no-cache -t myorg/tasks-service:1.5 .\n
  768* kind load docker-image myorg/tasks-service:1.5 --name tasks-cluster\n
  769* kubectl set image deploy/tasks-service tasks-service=myorg/tasks-service:1.5
  770* kubectl rollout status deploy/tasks-service\n
  771* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/beans | jq -r '.contexts[].beans | keys[]' | grep -i tracer
  772* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  773* kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span"\n
  774* kubectl logs deploy/tasks-service
  775* kubectl delete deployment tasks-service
  776* docker build --no-cache -t myorg/tasks-service:1.5 .
  777* kind load docker-image myorg/tasks-service:1.5 --name tasks-cluster
  778* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/beans | \\n  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|tracingObservationHandler"
  779* kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span|Observation started"
  780* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  781* kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span|Observation started"
  782* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/beans | \\n  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|tracingObservationHandler"
  783* kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span|Observation started"
  784* kubectl exec -it deploy/kafka-deployment -- \\n  kafka-console-consumer --bootstrap-server localhost:9092 \\n  --topic tasks-events --from-beginning --max-messages 1 \\n  --formatter-property print.headers=true
  785* docker build --no-cache -t myorg/tasks-service:1.5 .
  786* kind load docker-image myorg/tasks-service:1.5 --name tasks-cluster
  787* kubectl delete deployment tasks-service
  788* kubectl port-forward -n default svc/keycloak 8080:80
  789* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  790* kubectl port-forward -n default svc/keycloak 8080:80
  791* kubectl rollout restart deploy/tasks-service
  792* kubectl get pods
  793* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  794* kubectl port-forward -n default svc/keycloak 8080:80
  795* kubectl get pods
  796* kubectl rollout restart deploy/tasks-service
  797* kubectl get pods
  798* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  799* kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span|Observation started"\n
  800* kubectl logs deploy/tasks-service --tail=100
  801* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/beans | \\n  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|tracingObservationHandler"
  802* kubectl exec -it deploy/kafka-deployment -- \\n  kafka-console-consumer --bootstrap-server localhost:9092 \\n  --topic tasks-events --from-beginning --max-messages 1 \\n  --formatter-property print.headers=true
  803* kubectl exec deploy/tasks-service -c istio-proxy -- \\n  curl -s http://localhost:8091/actuator/beans | \\n  jq -r '.contexts[].beans | keys[]' | grep -iE "tracer|tracingObservationHandler"
  804* kubectl logs deploy/tasks-service | grep -iE "kafka.send|Creating new span|Observation started"
  805* kubectl exec -it deploy/kafka-deployment -- \\n  kafka-console-consumer --bootstrap-server localhost:9092 \\n  --topic tasks-events --from-beginning --max-messages 1 \\n  --formatter-property print.headers=true
  806* kubectl port-forward -n istio-system svc/tracing 16686:80
  807* kubectl exec deploy/users-service -c istio-proxy -- \\n  curl -s http://localhost:8092/actuator/env | \\n  jq '.propertySources[]?.properties | with_entries(select(.key | contains("tracing")))'
  808* kubectl exec deploy/users-service -c istio-proxy -- \\n  curl -s http://localhost:8092/actuator/env | \\n  jq '.propertySources[]?.properties | with_entries(select(.key | contains("kafka.listener")))'
  809* kubectl delete deployment users-service
  810* cd ../users
  811* docker build -t myorg/users-service:1.5 .
  812* kind load docker-image myorg/users-service:1.5 --name tasks-cluster
  813* kubectl get pods
  814* kubectl logs deploy/users-service
  815* kubectl delete deployment users-service
  816* kubectl delete deployment tasks-service
  817* docker build -t myorg/users-service:1.7 .
  818* kind load docker-image myorg/users-service:1.7 --name tasks-cluster
  819* cd ../tasks
  820* docker build -t myorg/tasks-service:1.7 .
  821* kind load docker-image myorg/tasks-service:1.7 --name tasks-cluster
  822* kubectl get pods
  823* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  824* kubectl port-forward -n istio-system svc/tracing 16686:80
  825* kubectl logs deploy/users-service
  826* kubectl logs deploy/tasks-service -c tasks-service --tail=100
  827* kubectl logs deploy/tasks-service
  828* kubectl logs deploy/tasks-service -c tasks-service --tail=150
  829* kubectl logs deploy/tasks-service -c tasks-service --tail=200
  830* kubectl logs deploy/tasks-service -c tasks-service --tail=200 | grep -i "bulkhead\|fallback\|415"
  831* kubectl logs deploy/tasks-service -c tasks-service --tail=300
  832* kubectl logs deploy/tasks-service
  833* kubectl logs deploy/users-service
  834* kubectl logs deploy/tasks-service -c tasks-service --tail=200 | grep -i "traceparent|415"
  835* kubectl logs deploy/tasks-service -c tasks-service --tail=200 | grep -i "traceparent"
  836* kubectl logs deploy/users-service
  837* kubectl delete deployment tasks-service
  838* kubectl delete deployment users-service
  839* docker build -t myorg/tasks-service:1.9 .
  840* kind load docker-image myorg/tasks-service:1.9 --name tasks-cluster
  841* cd ../users
  842* docker build -t myorg/users-service:1.9 .
  843* kind load docker-image myorg/users-service:1.9 --name tasks-cluster
  844* kubectl logs deploy/tasks-service | grep -i "415\|Failed to export"\n
  845* kubectl logs deploy/tasks-service
  846* kubectl get pods
  847* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  848* kubectl port-forward -n istio-system svc/tracing 16686:80
  849* kubectl logs deploy/tasks-service
  850* kubectl logs deploy/users-service
  851* kubectl logs deploy/tasks-service
  852* kubectl logs deploy/tasks-service -c tasks-service --tail=200 | grep -i "traceparent"
  853* kubectl port-forward -n istio-system svc/tracing 16686:80
  854* cd Devs/code/wiki/k8s-for-developers
  855* git add .
  856* git commit -m "Добавлено: отправка сообщений через кафку и отображение в Jaeger"
  857* git push origin master
  858* cd
  859* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  860* git add .
  861* git commit -m "Зафиксировать: настроено: отправка сообщений через кафку, трасировка и отображение в Jaeger"
  862* git push -u origin feature/kind-kafka-testing
  863* cd ../tasks/k6/
  864* kubectl apply -f k6-job.yaml\n
  865* kubectl delete job k6-loadtest
  866* kubectl apply -f k6-auth-job.yaml
  867* kubectl delete job k6-loadtest-auth
  868* kubectl port-forward -n default svc/keycloak 8080:80
  869* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
  870* kubectl rollout restart deploy/tasks-service
  871* kubectl get pods
  872* kubectl port-forward -n default svc/keycloak 8080:80
  873* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh\n
  874* kubectl apply -f k6-auth-job.yaml
  875* kubectl logs -f job/k6-loadtest-auth
  876* kubectl delete job k6-loadtest-auth
  877* kubectl apply -f k6-auth-job.yaml
  878* kubectl logs -f job/k6-loadtest-auth
  879* kubectl port-forward -n istio-system svc/tracing 16686:80
  880* kubectl delete job k6-loadtest-auth
  881* kubectl get pods
  882* kubectl apply -f k6-auth-job.yaml
  883* kubectl logs -f job/k6-loadtest-auth
  884* kubectl delete job k6-loadtest-auth
  885* kubectl apply -f k6-auth-job.yaml
  886* kubectl logs -f job/k6-loadtest-auth
  887* kubectl port-forward -n istio-system svc/tracing 16686:80
  888* kubectl delete job k6-loadtest-auth
  889* kubectl apply -f k6-auth-job.yaml
  890* kubectl logs -f job/k6-loadtest-auth
  891* kubectl port-forward -n istio-system svc/tracing 16686:80
  892* kubectl get pods
  893* kubectl delete job k6-loadtest-auth
  894* kubectl port-forward -n istio-system svc/tracing 16686:80
  895* kubectl delete job k6-loadtest-auth
  896* kubectl apply -f k6-auth-job.yaml
  897* kubectl logs -f job/k6-loadtest-auth
  898* kubectl delete job k6-loadtest-auth
  899* kubectl port-forward -n istio-system svc/tracing 16686:80
  900* kubectl get pods
  901* history 750
  902* kubectl rollout restart deploy/istio-ingressgateway -n istio-system
  903* kubectl get pods -n istio-system
  904* kubectl rollout restart deployment jaeger -n istio-system
  905* kubectl get pods -n istio-system
  906* kubectl apply -f k6-auth-job.yaml
  907* kubectl logs -f job/k6-loadtest-auth
  908* kubectl port-forward -n istio-system svc/tracing 16686:80
  909* kubectl delete job k6-loadtest-auth
  910* kubectl apply -f k6-auth-job.yaml
  911* kubectl logs -f job/k6-loadtest-auth
  912* kubectl delete job k6-loadtest-auth
  913* kubectl apply -f k6-auth-job.yaml
  914* kubectl logs -f job/k6-loadtest-auth
  915* kubectl delete job k6-loadtest-auth
  916* kubectl apply -f k6-auth-job.yaml
  917* kubectl logs -f job/k6-loadtest-auth
  918* kubectl delete job k6-loadtest-auth
  919* kubectl get pods
  920* kubectl get pods -n istio-system
  921* kubectl rollout restart deploy/istio-ingressgateway -n istio-system
  922* kubectl get pods -n istio-system
  923* kubectl rollout restart deployment jaeger -n istio-system
  924* kubectl port-forward -n istio-system svc/tracing 16686:80
  925* kubectl apply -f k6-auth-job.yaml
  926* kubectl logs -f job/k6-loadtest-auth
  927* kubectl delete job k6-loadtest-auth
  928* kubectl apply -f k6-auth-job.yaml
  929* kubectl logs -f job/k6-loadtest-auth
  930* kubectl port-forward -n istio-system svc/tracing 16686:80
  931* kubectl delete job k6-loadtest-auth
  932* kubectl apply -f k6-auth-job.yaml
  933* kubectl logs -f job/k6-loadtest-auth
  934* kubectl delete job k6-loadtest-auth
  935* git add .
  936* git commit -m"Проведено нагрузочное тестирование с k6. Подобраны настройки sampling - сколько запросов будет показывать трейсы"
  937* git push -u origin feature/kind-kafka-testing
  938* cd Devs/code/wiki/k8s-for-developers
  939* git add .
  940* git commit -m "Добавлена информация о результатах тестов в kind с jaeger"
  941* git push origin master
  942* uptime
  943* mvn clean package
  944* kubectl apply -f k8s/db/tasks-postgres-secret.yaml
  945* kubectl apply -f k8s/db/tasks-postgres-deployment.yaml
  946* kubectl apply -f k8s/tasks-deployment.yaml
  947* mvn clean package
  948* kubectl apply -f k8s/tasks-deployment.yaml
  949* grep -A2 "micrometer-tracing\|opentelemetry-exporter-otlp" tasks-service/pom.xml\n
  950* grep -A2 "micrometer-tracing\|opentelemetry-exporter-otlp" pom.xml\n
  951* grep -E "micrometer-tracing-bridge-otel|opentelemetry-exporter-otlp" pom.xml
  952* grep -E "micrometer-tracing|opentelemetry" pom.xml\n
  953* mvn clean package
  954* kubectl apply -f k8s/tasks-deployment.yaml
  955* mvn clean package
  956* kubectl apply -f k8s/tasks-deployment.yaml
  957* mvn clean package
  958* kubectl apply -f k8s/tasks-deployment.yaml
  959* mvn clean package
  960* grep -A2 "micrometer-tracing-bridge-otel" pom.xml\n
  961* grep -A1 "spring-boot-starter-parent" pom.xml\n
  962* mvn clean package
  963* kubectl apply -f k8s/tasks-deployment.yaml
  964* mvn clean package
  965* kubectl apply -f k8s/tasks-deployment.yaml
  966* mvn clean package
  967* kubectl apply -f k8s/tasks-deployment.yaml
  968* mvn clean package
  969* kubectl apply -f k8s/tasks-deployment.yaml
  970* kubectl apply -f k8s/auth/keycloak-deployment.yaml
  971* kubectl apply -f k8s/monitoring/jaeger.yaml
  972* kubectl apply -f k8s/monitoring/tracing.yaml
  973* istioctl install -f k8s/monitoring/tracing.yaml -y
  974* kubectl apply -f k8s/monitoring/telemetry.yaml
  975* istioctl install -f k8s/monitoring/tracing.yaml -y
  976* kubectl apply -f k8s/message/kafka.yaml
  977* mvn clean package
  978* kubectl apply -f k8s/db/users-postgres-secret.yaml
  979* kubectl apply -f k8s/db/users-postgres-deployment.yaml
  980* kubectl apply -f k8s/users-deployment.yaml
  981* mvn clean package
  982* kubectl apply -f k8s/users-deployment.yaml
  983* mvn clean package
  984* kubectl apply -f k8s/users-deployment.yaml
  985* mvn clean package
  986* kubectl apply -f k8s/users-deployment.yaml
  987* mvn clean package
  988* kubectl apply -f k8s/users-deployment.yaml
  989* grep -E "spring-boot-starter-opentelemetry|micrometer-tracing-bridge-otel|opentelemetry-exporter-otlp" pom.xml
  990* grep -E "spring-boot-starter-opentelemetry|micrometer-tracing-bridge-otel|opentelemetry-exporter-otlp" pom.xml\n
  991* mvn clean package
  992* kubectl apply -f k8s/users-deployment.yaml
  993* mvn clean package
  994* kubectl apply -f k8s/users-deployment.yaml
  995* mvn clean package
  996* kubectl apply -f k8s/users-deployment.yaml
  997* cd Devs/code/cources/microservices-cource/sb-k8s-java/todos
  998* cd
  999* cd tasks
 1000*  docker build -t myorg/tasks-service:1.11 .
 1001* kubectl delete deployment users-service
 1002* kubectl delete deployment tasks-service
 1003* kind load docker-image myorg/tasks-service:1.11 --name tasks-cluster
 1004* cd ../users
 1005* docker build -t myorg/users-service:1.11 .
 1006* kind load docker-image myorg/users-service:1.11 --name tasks-cluster
 1007* kubectl port-forward -n default svc/keycloak 8080:80
 1008* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
 1009* kubectl rollout restart deployment tasks-service
 1010* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
 1011* kubectl port-forward -n istio-system svc/tracing 16686:80
 1012  kubectl logs deploy/users-service | grep -c "🚀 Обработка"\n
 1013  kubectl logs deploy/users-service | grep -c "traceparent"\n
 1014* mvn clean package
 1015* kubectl apply -f k8s/users-deployment.yaml
 1016* grep -rn "batch.*true\|setBatchListener\|@Bean.*KafkaListenerContainerFactory\|@Bean.*KafkaTemplate" src/main/java/\n
 1017* mvn clean package
 1018* kubectl apply -f k8s/tasks-deployment.yaml
 1019* kubectl port-forward -n default svc/keycloak 8080:80
 1020* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
 1021* kubectl rollout restart deployment tasks-service
 1022* kubectl get pods
 1023* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
 1024* kubectl port-forward -n default svc/keycloak 8080:80
 1025* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
 1026* TOKEN=$(kubectl exec -it deploy/tasks-service -c istio-proxy -- sh -c '\n  curl -s -X POST http://keycloak.default/realms/loadtest/protocol/openid-connect/token \\n    -d "grant_type=client_credentials" \\n    -d "client_id=k6-client" \\n    -d "client_secret=RsckN5fIgfIYtFVUW2QKjUH6JQCynfAj"\n' | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p' | tr -d '\r')
 1027* echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | jq\n
 1028* TOKEN=$(kubectl exec -it deploy/tasks-service -c istio-proxy -- sh -c '\n  curl -s -X POST http://keycloak.default/realms/loadtest/protocol/openid-connect/token \\n    -d "grant_type=client_credentials" \\n    -d "client_id=k6-client" \\n    -d "client_secret=RsckN5fIgfIYtFVUW2QKjUH6JQCynfAj"\n' | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p' | tr -d '\r')
 1029* echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | jq\n
 1030* TOKEN=$(kubectl exec -it deploy/tasks-service -c istio-proxy -- sh -c '\n  curl -s -X POST http://keycloak.default/realms/loadtest/protocol/openid-connect/token \\n    -d "grant_type=client_credentials" \\n    -d "client_id=k6-client" \\n    -d "client_secret=RsckN5fIgfIYtFVUW2QKjUH6JQCynfAj"\n' | sed -n 's/.*"access_token":"\([^"]*\)".*/\1/p' | tr -d '\r')
 1031* echo "$TOKEN" | cut -d. -f2 | tr '_-' '/+' | awk '{l=length($0); while(l%4){$0=$0"=";l++}}1' | base64 -d 2>/dev/null | jq
 1032* echo "TOKEN_LEN=${#TOKEN}"\n
 1033* kubectl get requestauthentication -n istio-system -o yaml\n
 1034* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
 1035* kubectl exec -it deploy/istiod -n istio-system -- sh -c '\n  wget -qO- http://keycloak.default/realms/loadtest/protocol/openid-connect/certs 2>&1 | head -30\n'
 1036* kubectl logs -n istio-system deploy/istiod --tail=200 | grep -iE "jwt|jwks|issuer|audience|kid|verify" | tail -20
 1037* kubectl get svc keycloak -n default\n
 1038* kubectl get endpoints keycloak -n default\n
 1039* kubectl exec -it deploy/istiod -n istio-system -- sh -c '\n  wget -S -O- http://keycloak.default/realms/loadtest/protocol/openid-connect/certs 2>&1 | head -20\n'
 1040* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh
 1041* kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- \\n  curl -s http://keycloak.default/realms/loadtest/protocol/openid-connect/certs | jq '.keys[].kid'
 1042* kubectl logs -n istio-system deploy/istiod --since=1h | grep -iE "jwt|jwks|kid|issuer" | tail -30
 1043* kubectl get deploy keycloak-postgres -o yaml | grep -A5 "volumes:"\n
 1044* echo "$TOKEN" | cut -d. -f1 | tr '_-' '/+' | awk '{l=length($0); while(l%4){$0=$0"=";l++}}1' | base64 -d | jq
 1045* kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- \\n  curl -s http://keycloak.default/realms/loadtest/protocol/openid-connect/certs | jq '.keys[].kid'
 1046* kubectl logs -n istio-system deploy/istiod --since=1h | grep -iE "jwt|jwks|kid|issuer"
 1047* kubectl logs -n istio-system deploy/istiod --since=10h | grep -iE "jwt|jwks|kid|issuer"
 1048* kubectl logs -n istio-system deploy/istiod --since=5h | grep -iE "jwt|jwks|kid|issuer"
 1049* kubectl delete deployment keycloak
 1050* kubectl delete deployment keycloak-postgres
 1051* kubectl get pods
 1052* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh\n
 1053* kubectl port-forward -n default svc/keycloak 8080:80
 1054* kubectl rollout restart deployment keycloak
 1055* kubectl port-forward -n default svc/keycloak 8080:80
 1056* kubectl delete deployment keycloak
 1057* kubectl delete deployment keycloak-postgres
 1058* kubectl get pods
 1059* kubectl port-forward -n default svc/keycloak 8080:80
 1060* kubectl exec -it keycloak-6767656bcb-hcv2h -- bash
 1061* kubectl exec -it keycloak-postgres-d77478d66-vqzs4  -- psql -U keycloak -d keycloak
 1062* kubectl port-forward -n default svc/keycloak 8080:80
 1063* kubectl rollout restart deployment keycloak
 1064* kubectl get pods
 1065* kubectl port-forward -n default svc/keycloak 8080:80
 1066* kubectl exec -it keycloak-57c6df598b-rbvb8 -- bash -c '\n  /opt/keycloak/bin/kcadm.sh config credentials --server http://localhost:8080 --realm master --user admin --password admin &&\n  /opt/keycloak/bin/kcadm.sh update realms/master -s sslRequired=NONE\n'
 1067* kubectl get pods
 1068* kubectl delete deployment keycloak
 1069* kubectl delete deployment keycloak-postgres
 1070* kubectl get pods
 1071* kubectl exec -it keycloak-6767656bcb-w8mbv -- bash -c '\n  /opt/keycloak/bin/kcadm.sh config credentials --server http://localhost:8080 --realm master --user admin --password <ваш_пароль> &&\n  /opt/keycloak/bin/kcadm.sh update realms/master -s sslRequired=NONE\n'\n
 1072* kubectl exec -it keycloak-6767656bcb-w8mbv -- bash -c '\n  /opt/keycloak/bin/kcadm.sh config credentials --server http://localhost:8080 --realm master --user admin --password admin &&\n  /opt/keycloak/bin/kcadm.sh update realms/master -s sslRequired=NONE\n'
 1073* kubectl port-forward -n default svc/keycloak 8080:80
 1074* kubectl get pods
 1075* kubectl exec -it deploy/tasks-service -c istio-proxy -- sh\n
 1076  history 750
 1077  history 1750
 1078  history 1500
 1079  history 1000
 1080  history 1200
 1081  history 1100
 1082  history 1050
 1083  history 1070
 1084  history 70
 1085  history
 1086  history 10
 1087  history 1
```