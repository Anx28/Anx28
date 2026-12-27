## Владимир Строков

DevOps / инфраструктура. Kubernetes, CI/CD, Linux.

Всё ниже делалось на реальной инфраструктуре, а не в Minikube. Kubernetes-проекты - на
self-managed kubeadm-кластере на публичном узле, со своим GitLab Runner, доменами и сертификатами.
Кластер принадлежал работодателю и в августе 2026 отключён при сокращении расходов, поэтому
живых URL сейчас нет: проверяемое доказательство - манифесты и история пайплайнов в репозиториях.
`ai-agent-platform` поднимается из кода на ВМ Hetzner по требованию.

---

### Проекты

**[ai-agent-platform](https://github.com/Anx28/ai-agent-platform)**
Стенд AI-агента на четырёх ВМ в Hetzner из кода: Terraform и cloud-init, n8n и Wiki.js на PostgreSQL,
Ollama только в приватной сети. Поднимается из дампа одной командой; в README - схема доступа и разбор
того, что ломалось.
`Terraform · Hetzner · cloud-init · Docker Compose · n8n · Ollama · PostgreSQL`

**[gitlab-ci-demo](https://gitlab.com/serjkonn/gitlab-ci-demo)** · GitLab
Сквозной CI/CD-пайплайн: коммит → тесты → сборка образа через **kaniko** (без docker-демона и
`privileged`) → пуш в registry по commit SHA → деплой в Kubernetes под **скоупленным
ServiceAccount** (RBAC только в целевом namespace) → Ingress + автоматический HTTPS.
Доводился до живого HTTPS-эндпоинта на реальном кластере. Лежит на GitLab, потому что там
сохранилась история пайплайнов - 28 прогонов с логами, включая упавшие и намеренно сломанные.
`GitLab CI · kaniko · Kubernetes · RBAC · cert-manager`

**[k8s-homelab](https://github.com/Anx28/k8s-homelab)**
Кластер kubeadm + Calico на публичном узле: ingress-nginx в `hostNetwork`, cert-manager с
автовыпуском и продлением TLS, динамические PVC, edge-слой Cloudflare, многосервисный stateful
(n8n queue-mode: Postgres + Redis как StatefulSet, main + воркеры) и слой наблюдаемости -
метрики, логи и оповещения одним конфигом, со сторожем снаружи кластера на случай смерти самого
мониторинга. Есть раздел «как я отлаживаю» - изоляция по слоям, а не догадки, и разбор того,
как мониторинг показывает порядок при живой аварии.
`Kubernetes · kubeadm · Calico · ingress-nginx · cert-manager · Prometheus · Loki · Let's Encrypt`

**[ansible-django-deploy](https://github.com/Anx28/ansible-django-deploy)**
Плейбук, который провижинит Django + Gunicorn + Nginx + PostgreSQL на чистый Ubuntu одной
командой, вместе с systemd-юнитом и healthcheck-эндпоинтом для проверки стека.
`Ansible · Django · Gunicorn · Nginx · PostgreSQL · systemd`

**[docker-labs](https://github.com/Anx28/docker-labs)**
Практические сценарии и production-ready стандарты контейнеризации: multi-stage сборка на Alpine с выносом сборочного venv в минимальный рантайм, запуск от non-root пользователя (`appuser`, UID 10001), нативные healthcheck на Python (`urllib.request`) без лишних утилит в образе, оптимизация кэширования слоев (сжатие с 1.62 ГБ до 98.8 МБ, в 16.4 раза).
`Docker · Multi-stage · Security (non-root) · Alpine · Healthcheck · Python`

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

Observability (Prometheus / Grafana / Loki) и отказоустойчивость stateful-нагрузок.
Курсы закрываю до капстоуна с работающим результатом, а не до последнего видео.
