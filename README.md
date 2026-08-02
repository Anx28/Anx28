## Владимир Строков

DevOps / инфраструктура. Kubernetes, CI/CD, Linux.

Всё ниже работает на **своей инфраструктуре** - self-managed kubeadm-кластер на публичном узле,
свой GitLab Runner, свои домены. Не minikube и не скриншоты из курса. Где нет боевого трафика -
это написано прямо в README проекта.

---

### Проекты

**[gitlab-ci-demo](https://gitlab.com/serjkonn/gitlab-ci-demo)** · GitLab
Сквозной CI/CD-пайплайн: коммит → тесты → сборка образа через **kaniko** (без docker-демона и
`privileged`) → пуш в registry по commit SHA → деплой в Kubernetes под **скоупленным
ServiceAccount** (RBAC только в целевом namespace) → Ingress + автоматический HTTPS.
Живой результат: `https://ci-demo.mistops.xyz`. Лежит на GitLab, потому что там реальная история
пайплайнов, включая упавшие.
`GitLab CI · kaniko · Kubernetes · RBAC · cert-manager`

**[k8s-homelab](https://github.com/Anx28/k8s-homelab)**
Self-managed кластер kubeadm + Calico на одном публичном узле: ingress-nginx в `hostNetwork`,
cert-manager с автовыпуском и продлением TLS, динамические PVC. Путь от манифеста до реального
stateful-сервиса под HTTPS. Есть раздел «как я отлаживаю» - изоляция по слоям, а не догадки.
`Kubernetes · kubeadm · Calico · ingress-nginx · cert-manager · Let's Encrypt`

**[ansible-django-deploy](https://github.com/Anx28/ansible-django-deploy)**
Плейбук, который провижинит Django + Gunicorn + Nginx + PostgreSQL на чистый Ubuntu одной
командой, вместе с systemd-юнитом и healthcheck-эндпоинтом для проверки стека.
`Ansible · Django · Gunicorn · Nginx · PostgreSQL · systemd`

**[Linux_labs](https://github.com/Anx28/Linux_labs)** · **[docker-compose-labs](https://github.com/Anx28/docker-compose-labs)**
Лаборатории и мини-стенды: Docker-окружения с автопроверкой под тренировку CLI, сборки на
docker-compose (HAProxy + Nginx балансировка, Redmine + certbot, многосервисный стек).
`Docker · docker-compose · Bash · HAProxy · Nginx`

---

### Стек

**Оркестрация:** Kubernetes (kubeadm, self-managed), Helm, Ingress-nginx, cert-manager
**CI/CD:** GitLab CI, self-hosted Runner (docker-executor), kaniko, Container Registry
**Инфраструктура:** Linux, Docker, Ansible, Nginx, PostgreSQL, Cloudflare
**Прочее:** Bash, Python, Git

---

### Чем занят сейчас

Stateful-нагрузки в Kubernetes (Postgres → Redis → очереди → HA) и observability.
Курсы закрываю до капстоуна с работающим результатом, а не до последнего видео.
