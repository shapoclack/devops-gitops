# devops-gitops

GitOps-деплой приложения в Kubernetes. Практическая работа № 15, дисциплина
«Инструменты DevOps».

Argo CD читает манифесты из этого репозитория и приводит к ним кластер
`k3d-devops15`. Любое изменение приложения делается через Git, а не через
`kubectl apply`.

## Состав

| Путь | Назначение |
|---|---|
| `k8s/deployment.yml` | Deployment `demo-web`, 2 реплики, образ `nginx:1.31.10-alpine` |
| `k8s/service.yml` | Service `demo-web`, тип ClusterIP, порт 80 |
| `argocd/application.yml` | ресурс Argo CD Application: связь Git с кластером |

Версия приложения задаётся переменной окружения `APP_VERSION` в Deployment.
При старте контейнер записывает её в `index.html`, поэтому смена версии — это
правка одной строки в YAML, а не пересборка образа.

## Схема

```
GitHub (main)  ──►  Argo CD (pull)  ──►  Kubernetes API
                                            │
                                  Deployment → ReplicaSet → Pod
```

В отличие от push-модели (GitHub Actions → Ansible → VM), здесь Argo CD сам
опрашивает репозиторий и сам применяет изменения.

## Кластер

```bash
k3d cluster create devops15 --servers 1 --agents 0 \
  --image rancher/k3s:v1.35.9-k3s1 \
  --api-port 127.0.0.1:6550 \
  --k3s-arg '--disable=traefik@server:0' \
  --k3s-arg '--disable=servicelb@server:0' \
  --wait --timeout 180s

kubectl config use-context k3d-devops15
kubectl get nodes          # ожидается один узел Ready
```

Образ в кластер импортируется отдельно: хранилище образов K3s не совпадает
с Docker.

## Проверка приложения

```bash
kubectl -n devops-demo get deploy,rs,pods,svc
kubectl -n devops-demo get endpointslice -l kubernetes.io/service-name=demo-web

# в отдельном терминале
kubectl -n devops-demo port-forward --address 127.0.0.1 svc/demo-web 8080:80

curl --fail http://127.0.0.1:8080/                                          # через Pod
kubectl -n devops-demo exec deployment/demo-web -- wget -qO- http://demo-web/  # через Service
```

Оба запроса должны вернуть `version=<APP_VERSION>`.

`port-forward` подключается к конкретному Pod, поэтому после обновления
приложения его нужно запустить заново.

## Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f /tmp/devops15-argocd.yaml
kubectl -n argocd rollout status deployment/argocd-server --timeout=300s

kubectl apply -f argocd/application.yml
```

Доступ к UI:

```bash
kubectl -n argocd port-forward --address 127.0.0.1 svc/argocd-server 8081:443
```

Логин `admin`, начальный пароль:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o go-template='{{.data.password | base64decode}}{{"\n"}}'
```

## Параметры синхронизации

| Параметр | Значение | Смысл |
|---|---|---|
| `automated` | включено | применять изменения из Git автоматически |
| `selfHeal` | `true` | откатывать ручные изменения управляемых ресурсов |
| `prune` | `false` | не удалять ресурсы, убранные из Git |

`Synced` означает соответствие кластера Git, `Healthy` — работоспособность
ресурсов. Это разные статусы: Deployment с несуществующим образом будет
`Synced`, но не `Healthy`.

## Обновление версии

1. Изменить `APP_VERSION` в `k8s/deployment.yml`.
2. `git commit` + `git push`.
3. Argo CD обнаружит коммит (до трёх минут) и применит его без ручного Sync.
4. Deployment выполнит RollingUpdate: новый ReplicaSet, старый уменьшается.

## Безопасность

Пароль Argo CD, kubeconfig и Secret в репозиторий не добавляются.
Учебная установка Argo CD имеет широкие полномочия в кластере и не является
промышленной схемой разграничения доступа.
