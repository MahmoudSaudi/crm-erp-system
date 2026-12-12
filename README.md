# Nexus CRM & ERP System — DevOps Guide

[![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![Docker](https://img.shields.io/badge/Docker-multi--stage-2496ED?logo=docker&logoColor=white)](https://www.docker.com)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-manifests-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![Jenkins](https://img.shields.io/badge/CI-Jenkins-D24939?logo=jenkins&logoColor=white)](https://www.jenkins.io)

Infrastructure, containerization, Kubernetes manifests and CI/CD documentation for the
**Nexus CRM & ERP** application (Laravel 11 / PHP 8.2 / MySQL 8.0).
For application features and business logic, see [`docs/`](docs/).

---

## Table of Contents

1. [Architecture](#architecture)
2. [Tech Stack](#tech-stack)
3. [Repository Layout](#repository-layout)
4. [Prerequisites](#prerequisites)
5. [Configuration](#configuration)
6. [Run Locally with Docker Compose](#run-locally-with-docker-compose)
7. [Docker Image](#docker-image)
8. [Kubernetes Deployment](#kubernetes-deployment)
9. [CI/CD — Jenkins](#cicd--jenkins)
10. [Testing](#testing)
11. [Operations Runbook](#operations-runbook)
12. [Production Hardening & Known Limitations](#production-hardening--known-limitations)
13. [Documentation](#documentation)
14. [Demo Accounts](#demo-accounts)

---

## Architecture

```text
                          ┌───────────────────────────────────────────────┐
  Browser                 │                  Kubernetes                   │
    │                     │                                               │
    │  crm-erp.local      │   Ingress (nginx)                             │
    └───────┬─────────────┼──► Service crm-app (NodePort :80)             │
            │             │          │                                    │
            │             │          ▼                                    │
            │             │   ┌─────────────────────────────┐             │
            │             │   │ Pod: crm-app                │             │
            │             │   │  ┌───────────┐  ┌────────┐  │             │
            │             │   │  │  nginx    │─►│php-fpm │  │             │
            │             │   │  │  :80      │  │ :9000  │  │             │
            │             │   │  └─────┬─────┘  └───┬────┘  │             │
            │             │   │        └────┬───────┘       │             │
            │             │   │             ▼               │             │
            │             │   │     PVC app-code (1Gi, RWO)  │             │
            │             │   └─────────────┬───────────────┘             │
            │             │                 │                             │
            │             │                 ▼                             │
            │             │      Service db (headless)                     │
            │             │      Pod: mysql + PVC mysql-data (2Gi)          │
            │             └───────────────────────────────────────────────┘

  Local dev (Docker Compose): nginx :8090 ──► app (php-fpm :9000) ──► db (mysql :3306)
                              phpMyAdmin :8081
```

- **Local development** uses `docker-compose.yml` with bind-mounted source code.
- **Kubernetes** builds a self-contained image, copies the code into a shared PVC via an
  `initContainer`, and runs **nginx + php-fpm as two containers in one Pod**.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | PHP 8.2-FPM |
| Framework | Laravel 11 |
| Database | MySQL 8.0 |
| Web server | nginx 1.27-alpine |
| Container build | Multi-stage Dockerfile (Node 20 → Composer 2 → php:8.2-fpm) |
| Orchestration (local) | Docker Compose v2 |
| Orchestration (cluster) | Kubernetes (Deployment / Service / Ingress / PVC) |
| CI | Jenkins (declarative pipeline, poll SCM) |

---

## Repository Layout

```text
.
├── Dockerfile                 # Multi-stage production image (non-root www-data)
├── .dockerignore
├── docker-compose.yml         # Local stack: nginx, app, db, phpmyadmin
├── .env.docker.example        # Compose env template
├── .env.example               # Local (non-Docker) env template
├── Jenkinsfile                # CI pipeline (build, verify, test, cleanup)
├── docker/
│   └── nginx/default.conf     # nginx config for Compose (fastcgi_pass app:9000)
├── k8s/                       # Kubernetes manifests (one resource per file)
│   ├── namespace.yaml
│   ├── configmap.yaml         # app-config  (Laravel env vars)
│   ├── secret.yaml            # app-secrets (APP_KEY, DB credentials)
│   ├── nginx-config.yaml      # nginx-config ConfigMap (default.conf)
│   ├── pvc.yaml               # app-code PVC (shared code volume)
│   ├── deployment.yaml        # crm-app Deployment (php-fpm + nginx)
│   ├── service.yaml           # crm-app Service (NodePort)
│   ├── mysql.yaml             # mysql PVC + Deployment + headless Service (db)
│   └── ingress.yaml           # crm-erp.local Ingress
├── app/ config/ database/ ... # Application source
├── docs/                      # Architecture, DB schema, plans
└── phases/                    # Historical phase reports
```

---

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Docker Engine | 24+ | Build images, run Compose |
| Docker Compose | v2+ | Local stack |
| kubectl | 1.27+ | Apply K8s manifests |
| minikube / kind / cluster | any | Kubernetes target |
| Jenkins | 2.x + Docker on agent | CI pipeline |
| Git + SSH key | — | GitHub access for CI |

> The pipeline agent must have the Docker CLI available and permission to run it.

---

## Configuration

Two environment templates are provided:

| File | Used by | Notes |
|---|---|---|
| `.env.docker.example` | `docker compose` | Copied to `.env.docker`; mounted read-only into the `app` container |
| `.env.example` | `php artisan serve` (no Docker) | Standard local Laravel setup |

Create and generate an app key for Compose:

```bash
cp .env.docker.example .env.docker
KEY="base64:$(openssl rand -base64 32)"
sed -i "s|^APP_KEY=.*|APP_KEY=$KEY|" .env.docker
```

Compose defaults (defined in `docker-compose.yml`):

| Setting | Value |
|---|---|
| Database | `crm_erp` |
| DB user / password | `crm_user` / `crm_secret_2026` |
| MySQL root password | `root_secret_2026` |
| App URL | `http://localhost:8090` |

> These defaults are for local development only. Never reuse them in shared or production environments.

---

## Run Locally with Docker Compose

```bash
# 1. Configure environment (see Configuration above)
cp .env.docker.example .env.docker
# set APP_KEY

# 2. Build and start the stack
docker compose up -d --build

# 3. Run migrations
docker compose exec app php artisan migrate --force

# 4. Seed demo data (optional)
docker compose exec app php artisan db:seed --force
```

### Exposed services

| Service | Container | Host port | URL |
|---|---|---|---|
| nginx | `crm-nginx` | `8090` | http://localhost:8090 |
| phpMyAdmin | `crm-phpmyadmin` | `8081` | http://localhost:8081 |
| app (php-fpm) | `crm-app` | internal `9000` | — |
| db (MySQL) | `crm-db` | internal `3306` | — |

### Volumes

| Volume | Mount | Purpose |
|---|---|---|
| `app_vendor` | `/var/www/html/vendor` | Composer deps from image (host source is bind-mounted) |
| `app_build` | `/var/www/html/public/build` | Vite/Tailwind assets from image |
| `db_data` | `/var/lib/mysql` | MySQL data persistence |

The `app` container runs as UID/GID `1000:1000`; the host source tree is bind-mounted
read-write while `nginx` mounts it read-only.

### Useful Compose commands

```bash
docker compose ps                           # service status
docker compose logs -f app                  # follow app logs
docker compose exec app php artisan tinker  # shell
docker compose exec db mysql -u crm_user -pcrm_secret_2026 crm_erp
docker compose down                         # stop (keeps volumes)
docker compose down -v                      # stop and delete volumes (destroys DB)
```

---

## Docker Image

`Dockerfile` is a three-stage build:

1. **frontend** (`node:20-alpine`) — `npm ci` + `npm run build` → `public/build`
2. **vendor** (`composer:2`) — production-only `composer install --no-dev --optimize-autoloader`
3. **runtime** (`php:8.2-fpm`) — installs extensions (`pdo_mysql`, `mbstring`, `zip`, `gd`, `intl`, `opcache`, `bcmath`, `exif`, `pcntl`), copies app + artifacts, tunes OPcache/FPM, drops to `www-data`, exposes `9000`.

Build and run manually:

```bash
docker build -t crm-erp:latest .

docker run --rm crm-erp:latest php artisan --version
docker run --rm crm-erp:latest php -m | grep -E 'pdo_mysql|mbstring|zip|gd|intl|opcache'
```

> Inside Kubernetes the image is expected to be present **on the node** because the
> Deployment uses `imagePullPolicy: Never`. For minikube build directly into it:
> `minikube image build -t crm-erp:latest .` (or `eval $(minikube docker-env) && docker build ...`).

---

## Kubernetes Deployment

All manifests live in [`k8s/`](k8s/). Namespace: **`crm-erp`**.

| File | Resources |
|---|---|
| `namespace.yaml` | Namespace `crm-erp` |
| `configmap.yaml` | ConfigMap `app-config` — Laravel env (`APP_*`, `DB_*`, session/cache/queue) |
| `secret.yaml` | Secret `app-secrets` — `APP_KEY`, `DB_USERNAME`, `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD` |
| `nginx-config.yaml` | ConfigMap `nginx-config` — `default.conf` mounted via `subPath` |
| `pvc.yaml` | PVC `app-code` (1Gi, RWO) — shared source code |
| `deployment.yaml` | Deployment `crm-app` (initContainer `copy-code`, containers `php-fpm` + `nginx`) |
| `service.yaml` | Service `crm-app` (NodePort, `80 → 80`) |
| `mysql.yaml` | PVC `mysql-data` (2Gi) + Deployment `mysql` + headless Service `db` |
| `ingress.yaml` | Ingress `crm-erp-ingress` — host `crm-erp.local` |

### How the app Deployment works

- **`initContainer` (`copy-code`)** copies `/var/www/html` from the image into the
  `app-code` PVC and fixes permissions on `storage` / `bootstrap/cache`.
- **`php-fpm`** serves PHP from `/var/www/html` (the PVC) and loads env from
  `app-config` (ConfigMap) + `app-secrets` (Secret).
- **`nginx`** mounts the same PVC read-only, and its `default.conf` from the
  `nginx-config` ConfigMap. `fastcgi_pass` targets `127.0.0.1:9000` (same Pod).
- A new Pod rollout re-runs the initContainer, so the PVC always reflects the
  image's code.

### Apply (order matters)

`kubectl apply -f k8s/` sorts files alphabetically, so the Namespace/ConfigMaps/Secret
may be created *after* resources that reference them. Apply in this order:

```bash
# 1. Namespace first
kubectl apply -f k8s/namespace.yaml

# 2. Config & secrets (referenced by workloads)
kubectl apply -f k8s/configmap.yaml \
              -f k8s/secret.yaml \
              -f k8s/nginx-config.yaml

# 3. Storage
kubectl apply -f k8s/pvc.yaml

# 4. Database, then the app
kubectl apply -f k8s/mysql.yaml
kubectl apply -f k8s/deployment.yaml \
              -f k8s/service.yaml \
              -f k8s/ingress.yaml
```

Run migrations and seed data inside the running Pod:

```bash
kubectl exec -it deploy/crm-app -n crm-erp -c php-fpm -- php artisan migrate --force
kubectl exec -it deploy/crm-app -n crm-erp -c php-fpm -- php artisan db:seed --force
```

### Access the application

```bash
# Option A — NodePort
minikube service crm-app -n crm-erp --url

# Option B — Ingress (recommended)
minikube addons enable ingress
echo "$(minikube ip) crm-erp.local" | sudo tee -a /etc/hosts
# open http://crm-erp.local

# Option C — local port-forward
kubectl port-forward svc/crm-app 8080:80 -n crm-erp
# open http://localhost:8080
```

### Verify the rollout

```bash
kubectl get all -n crm-erp
kubectl get pvc -n crm-erp
kubectl rollout status deploy/crm-app -n crm-erp
kubectl rollout status deploy/mysql -n crm-erp
kubectl logs deploy/crm-app -n crm-erp -c php-fpm --tail=100
kubectl logs deploy/crm-app -n crm-erp -c nginx --tail=100
```

### Update the application

```bash
# Rebuild the image on the node (imagePullPolicy: Never)
minikube image build -t crm-erp:latest .

# Restart to re-run initContainer and refresh the PVC code
kubectl rollout restart deploy/crm-app -n crm-erp
kubectl rollout status deploy/crm-app -n crm-erp
```

### Tear down

```bash
kubectl delete -f k8s/ingress.yaml -f k8s/service.yaml -f k8s/deployment.yaml \
               -f k8s/mysql.yaml -f k8s/pvc.yaml \
               -f k8s/nginx-config.yaml -f k8s/secret.yaml -f k8s/configmap.yaml
kubectl delete -f k8s/namespace.yaml
```

---

## CI/CD — Jenkins

Pipeline definition: [`Jenkinsfile`](Jenkinsfile) (declarative).

| Stage | What it does |
|---|---|
| Checkout | `checkout scm` + prints last 3 commits |
| Build Docker Image | `docker build -t crm-erp:${BUILD_NUMBER} -t crm-erp:latest .` |
| Verify Image | Runs `php artisan --version` and checks installed PHP extensions |
| Run Tests | Runs `php artisan test` with a generated `APP_KEY` |
| Cleanup Old Images | `docker image prune -f --filter 'until=24h'` |

- **Trigger:** SCM polling every 2 minutes (`pollSCM('H/2 * * * *')`).
- **Agent requirement:** Docker CLI access.
- **Image tagging:** `crm-erp:<BUILD_NUMBER>` and `crm-erp:latest`, built locally on the agent.
- The pipeline currently **does not push to a registry**. To publish images, add a
  `docker login` + `docker push` stage (and credentials in Jenkins).

Jenkins job setup checklist:

1. Create a Pipeline job and point it at this repository (`https://github.com/MahmoudSaudi/crm-erp-system`).
2. Use the `Jenkinsfile` from SCM.
3. Configure the Git credential (SSH deploy key or PAT) in Jenkins credentials.
4. Ensure the agent user is in the `docker` group.

---

## Testing

The application ships with an automated PHPUnit suite (142 tests / 414 assertions).

```bash
# Local
php artisan test

# Inside Compose
docker compose exec app php artisan test

# Ad-hoc against the built image (used by CI)
docker run --rm -e APP_ENV=testing \
  -e APP_KEY=base64:$(openssl rand -base64 32) \
  crm-erp:latest php artisan test
```

---

## Operations Runbook

### Logs

```bash
docker compose logs -f app nginx db          # Compose
kubectl logs deploy/crm-app -n crm-erp -c php-fpm -f
kubectl logs deploy/crm-app -n crm-erp -c nginx -f
kubectl logs deploy/mysql -n crm-erp -f
```

### Shell access

```bash
docker compose exec app bash
kubectl exec -it deploy/crm-app -n crm-erp -c php-fpm -- bash
```

### Database

```bash
# Compose
docker compose exec db mysql -u crm_user -pcrm_secret_2026 crm_erp

# Kubernetes (external access via port-forward)
kubectl port-forward svc/db 3306:3306 -n crm-erp
mysql -h 127.0.0.1 -P 3306 -u crm_user -pcrm_secret_2026 crm_erp
```

### Common issues

| Symptom | Cause / Fix |
|---|---|
| `ImagePullBackOff` / `ErrImageNeverPull` | Image not on node. Build with `minikube image build -t crm-erp:latest .` |
| Pods stuck `Pending` | Check PVC binding (`kubectl get pvc -n crm-erp`) and storage class |
| `502 Bad Gateway` from nginx | php-fpm not ready or `fastcgi_pass` mismatch — check `php-fpm` container logs |
| `SQLSTATE[HY000] [2002]` | DB not ready / wrong `DB_HOST`. In K8s the host is `db`; ensure `mysql` Pod is Ready |
| Migrations fail on missing `sessions` table | Run `php artisan migrate` (session driver is `database`) |
| Config changes not applied | Edit ConfigMap/Secret then `kubectl rollout restart deploy/crm-app -n crm-erp` |
| App shows stale code | InitContainer copies at Pod start — restart the Deployment after rebuilding |

---

## Production Hardening & Known Limitations

The current setup is **development-oriented**. Before production:

- **Secrets are committed in plaintext** in `k8s/secret.yaml`. Move to Sealed Secrets,
  External Secrets, or a managed secret store; rotate `APP_KEY` and DB credentials.
- **`imagePullPolicy: Never`** works only with a locally loaded image. For a real
  cluster, push to a registry and switch to `IfNotPresent`.
- **`APP_ENV=local` / `APP_DEBUG=true`** in `app-config` must be changed for production.
- **Single replica + `ReadWriteOnce` PVC** (`app-code`). The code volume is RWO and shared
  between the two containers in one Pod — scaling beyond `replicas: 1` needs an RWX
  volume or a build-time image (drop the initContainer copy pattern).
- **No resource requests/limits, liveness probes, HPA, or PodDisruptionBudget** are defined.
- **MySQL runs as a single Deployment** without a StatefulSet or replication/backups.
  Consider a managed database or an operator.
- **Jenkins pipeline does not publish images** or run security scans; extend it with
  registry push, image scanning, and deployment stages.
- **TLS** is not configured on the Ingress; add cert-manager / TLS secrets for HTTPS.

---

## Documentation

- [`docs/PLAN.md`](docs/PLAN.md) — master project plan.
- [`docs/DATABASE_SCHEMA.md`](docs/DATABASE_SCHEMA.md) — relational schema.
- [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md) — project case study.
- [`docs/plans/`](docs/plans/) — per-feature implementation plans.
- [`phases/`](phases/) — historical phase/sprint reports.

### Application modules (summary)

CRM (leads, customers, opportunities, activities), Sales & Invoicing (orders, invoices,
payments, expenses), Procurement & Inventory (suppliers, purchase orders, products,
multi-warehouse stock movements), Support Desk (tickets), HR & Payroll, Analytics &
Reporting, and RBAC with audit logging.

---

## Demo Accounts

Password for all demo accounts: `password`

| Role | Email |
|---|---|
| System Administrator | `admin@crm.test` |
| Sales Manager | `manager@crm.test` |
| Sales Representative | `rep@crm.test` |
| Support Specialist | `support@crm.test` |
| Accountant | `accountant@crm.test` |
| Warehouse Clerk | `warehouse@crm.test` |
| Purchasing Officer | `purchasing@crm.test` |
| HR Specialist | `hr@crm.test` |
