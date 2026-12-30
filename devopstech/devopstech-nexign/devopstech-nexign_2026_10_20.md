## Лекция 8. Kubernetes Dashboard и масштабирование

### Kubernetes Dashboard

Для управления Kubernetes есть веб-приложение [Kubernetes Dashboard](https://github.com/kubernetes-retired/dashboard), который предоставляет веб-интерфейс для просмотра объектов, журналов и событий в Kubernetes

Kubernetes Dashboard можно поставить двумя способами:

*   Старые версии 2.7.0 и старше можно поставить через применение манифеста:

    ```bash
    kubectl apply -f https://raw.githubusercontent.com/kubernetes-retired/dashboard/v2.7.0/aio/deploy/recommended.yaml
    kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard 8443:443
    ```

*   Новые версии можно поставить через Helm - пакетный менеджер Kubernetes:

    ```bash
    helm repo add kubernetes-dashboard https://kubernetes-retired.github.io/dashboard/
    helm repo update
    helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard --create-namespace -n kubernetes-dashboard

    kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard-kong-proxy 8443:443
    ```

Важно заметить, что с 2026 года Dashboard заархивирован и больше не поддерживается, вместо него рекомендуется использовать [Headlamp](https://github.com/kubernetes-sigs/headlamp). Headlamp можно установить через применение манифеста (или через Helm):

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/headlamp/main/kubernetes-headlamp.yaml
kubectl -n kube-system port-forward svc/headlamp 8080:80
```

Для работы Dashboard существует компонент dashboard-metrics-scraper, который собирает метрики нагруженности ЦПУ и ОЗУ у другого компонента Metrics Server и недолго хранит их для Dashboard

---

Для доступа к Dashboard нужно создать аккаунт и токен:

```bash
kubectl -n kubernetes-dashboard create serviceaccount имя-аккаунта

kubectl create clusterrolebinding имя-аккаунта \
  --clusterrole=view \
  --serviceaccount=kubernetes-dashboard:имя-аккаунта

kubectl -n kubernetes-dashboard create token имя-аккаунта
```

Здесь создается привязка аккаунта к роли `view`, которая дает чтение большинства объектов (кроме секретов). После выполнения выводится токен, который является временным - время можно увеличить аргументом `--duration=1h1m1s`

### Масштабирование

Масштабирование в Kubernetes существует:

*   Горизонтальное (Horizontal Pod Autoscaler, HPA) - при таком изменяется число подов приложения, если повысилась нагрузка

    Для HPA обязательно нужен Metrics Server, а у контейнеров в манифесте развертывания должен быть задан параметр `resources.requests`

    Например, так выглядит манифест для горизонтального автомасштабирования

    ```yaml
    apiVersion: autoscaling/v2
    kind: HorizontalPodAutoscaler
    metadata:
      name: web
    spec:
      scaleTargetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: web
      minReplicas: 2
      maxReplicas: 10
      metrics:
        - type: Resource
          resource:
            name: cpu
            target:
              type: Utilization
              averageUtilization: 70
    ```

*   Вертикальное (Vertical Pod Autoscaler, VPA) - при таком меняются ограничения ресурсов для подов

    Компонент VPA не входит в Kubernetes по умолчанию, поэтому его нужно устанавливать отдельно

    Например, так выглядит манифест для вертикального автомасштабирования:

    ```yaml
    apiVersion: autoscaling.k8s.io/v1
    kind: VerticalPodAutoscaler
    metadata:
      name: web
    spec:
      targetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: web
      updatePolicy:
        updateMode: "Off"
    ```

    `updateMode` задает политику обновления ограничений:

    * `Off` - только сбор метрик и сохранение рекомендации, сами поды не меняются. Рекомендации можно посмотреть с помощью `kubectl describe vpa web`
    * `Initial` - использует сохраненные рекомендации при создании нового пода, не меняя уже работающие поды
    * `Recreate` - VPA пытается вытеснить под, чтобы контроллер создал новый с другими ограничениями
    * `InPlaceOrRecreate` - сначала пытается обновить ресурсы на лету, а если нельзя, то пересоздает под

Важно, чтобы HPA и VPA не ориентировались одновременно на одну метрику, иначе они будут конфликтовать

Также существует третий тип масштабирования, кластерное (Cluster Autoscaler), - при таком меняется число узлов в кластере

