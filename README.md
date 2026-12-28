## Владимир Строков

DevOps / Infrastructure Engineer. 8 лет с Linux, из них 3 года DevOps на продуктовом контуре из 50+ серверов.

Проекты ниже делались на реальных серверах, а не в Minikube. `ai-agent-platform` поднимается из кода
на ВМ Hetzner по требованию. Kubernetes-проекты работали на self-managed kubeadm-кластере со своим
GitLab Runner, доменами и сертификатами; в августе 2026 он выведен из эксплуатации, поэтому
доказательство по ним - манифесты и история пайплайнов.

---

### Проекты

**[ai-agent-platform](https://github.com/Anx28/ai-agent-platform)**

AI-агент на n8n, Ollama, PostgreSQL и Wiki.js на четырёх ВМ в Hetzner. Terraform создаёт инфраструктуру,
`ansible-playbook site.yml` одним прогоном настраивает пустые ВМ вместе с первичной настройкой
приложений: 366 с, повторный прогон - `changed=0`. n8n работает в queue mode: задания выполняет worker,
отклик web под нагрузкой не меняется. Второй путь настройки - bash-скриптами.

`Terraform · Ansible · Hetzner · Docker Compose · PostgreSQL · Redis · n8n · Ollama`

**[k8s-homelab](https://github.com/Anx28/k8s-homelab)**

Кластер kubeadm + Calico на публичном узле: ingress-nginx в `hostNetwork`, cert-manager с автовыпуском
и продлением TLS, динамические PVC, edge-слой Cloudflare, многосервисный stateful (n8n queue mode:
Postgres и Redis как StatefulSet, main + воркеры) и наблюдаемость - метрики, логи и оповещения одним
конфигом, со сторожем снаружи кластера. Есть раздел «Как я отлаживаю».

`Kubernetes · kubeadm · Calico · ingress-nginx · cert-manager · Prometheus · Loki`

**[gitlab-ci-demo](https://gitlab.com/serjkonn/gitlab-ci-demo)** · GitLab

Сквозной CI/CD: коммит → тесты → сборка образа через **kaniko** без docker-демона и `privileged` →
пуш в registry по commit SHA → деплой в Kubernetes под ограниченным ServiceAccount (RBAC только в
целевом namespace) → Ingress и автоматический HTTPS. Лежит на GitLab ради истории пайплайнов:
29 прогонов с логами, включая упавшие и намеренно сломанные.

`GitLab CI · kaniko · Kubernetes · RBAC · cert-manager`

**[ansible-django-deploy](https://github.com/Anx28/ansible-django-deploy)**

Плейбук, который одной командой провижинит Django + Gunicorn + Nginx + PostgreSQL на чистый Ubuntu,
вместе с systemd-юнитом и healthcheck-эндпоинтом.

`Ansible · Django · Gunicorn · Nginx · PostgreSQL · systemd`

---

### Практики

| Репозиторий | Что внутри |
|---|---|
| [docker-labs](https://github.com/Anx28/docker-labs) | multi-stage на Alpine, non-root, healthcheck: образ уменьшен с 1.62 ГБ до 98.8 МБ |
| [docker-compose-labs](https://github.com/Anx28/docker-compose-labs) | балансировка HAProxy + Nginx, Redmine с TLS, Vue + Node.js + MySQL, Vaultwarden за Caddy |
| [Linux_labs](https://github.com/Anx28/Linux_labs) | лаборатория по Linux CLI в Docker с автопроверкой, образ на Docker Hub |

---

### Стек

- **Оркестрация:** Kubernetes (kubeadm, Kubespray, k3s), Helm, Argo CD, Docker
- **IaC и конфигурация:** Terraform, Ansible, cloud-init
- **CI/CD:** GitLab CI, self-hosted Runner, kaniko, Container Registry
- **Наблюдаемость:** Prometheus, Grafana, Alertmanager, Loki, ELK
- **Данные и очереди:** PostgreSQL, Redis, RabbitMQ, ClickHouse
- **Сеть и безопасность:** Nginx, Cloudflare, WireGuard, HashiCorp Vault
- **Скрипты:** Bash, Python
