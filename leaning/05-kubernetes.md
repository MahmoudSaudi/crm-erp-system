# 05 — مجلد k8s/ (النشر على Kubernetes)

Namespace: `crm-erp` — كل ملف فيه resource مستقل.

## الملفات

| الملف | الـ Resource | الوظيفة |
|---|---|---|
| `namespace.yaml` | Namespace | إنشاء `crm-erp` |
| `configmap.yaml` | ConfigMap `app-config` | متغيرات Laravel (`APP_*`, `DB_*`, session/cache/queue) |
| `secret.yaml` | Secret `app-secrets` | `APP_KEY`, `DB_USERNAME`, `DB_PASSWORD`, `MYSQL_ROOT_PASSWORD` |
| `nginx-config.yaml` | ConfigMap `nginx-config` | `default.conf` للـ nginx (fastcgi_pass `127.0.0.1:9000`) |
| `pvc.yaml` | PVC `app-code` (1Gi, RWO) | تخزين الكود المشترك بين nginx و php-fpm |
| `deployment.yaml` | Deployment `crm-app` | initContainer + nginx + php-fpm |
| `service.yaml` | Service `crm-app` (NodePort) | `80 → 80` |
| `mysql.yaml` | PVC `mysql-data` + Deployment `mysql` + Service `db` (headless) | الداتابيز |
| `ingress.yaml` | Ingress `crm-erp-ingress` | host `crm-erp.local` |

## فكرة الـ Deployment (أهم جزء)

1. **initContainer `copy-code`** (`deployment.yaml:38`):
   - image `crm-erp:latest` بـ `imagePullPolicy: Never`
   - بينسخ `/var/www/html` → `/shared-code` (الـ PVC) ويعمل chmod للـ storage/cache.
2. **php-fpm**: mount الـ PVC على `/var/www/html` + env من ConfigMap و Secret.
3. **nginx**: نفس الـ PVC **read-only** + `default.conf` من ConfigMap عبر `subPath`.
4. أي rollout جديد → الـ initContainer يعيد النسخ → الكود في الـ PVC يطابق الـ image.

## ترتيب الـ apply (مهم)

`kubectl apply -f k8s/` بيرتّب أبجديًا، فممكن يعمل الموارد قبل الـ Namespace. استخدم:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml -f k8s/secret.yaml -f k8s/nginx-config.yaml
kubectl apply -f k8s/pvc.yaml
kubectl apply -f k8s/mysql.yaml
kubectl apply -f k8s/deployment.yaml -f k8s/service.yaml -f k8s/ingress.yaml
```

## التشغيل والوصول

```bash
minikube image build -t crm-erp:latest .   # لأن imagePullPolicy: Never
kubectl get all -n crm-erp
kubectl rollout status deploy/crm-app -n crm-erp

kubectl exec -it deploy/crm-app -n crm-erp -c php-fpm -- php artisan migrate --force

minikube service crm-app -n crm-erp --url                       # NodePort
kubectl port-forward svc/crm-app 8080:80 -n crm-erp            # port-forward
# Ingress: أضف في /etc/hosts → "$(minikube ip) crm-erp.local"
```

## تنبيهات (gotchas)

- **Secrets plaintext** في `secret.yaml` → Sealed/External Secrets قبل production.
- **`replicas: 1`** لأن الـ PVC من نوع `ReadWriteOnce` (مش هتـ scale غير بـ RWX).
- **`APP_ENV=local` / `APP_DEBUG=true`** في `configmap.yaml`.
- تغيير ConfigMap/Secret مش بيتطبق تلقائي → `kubectl rollout restart deploy/crm-app -n crm-erp`.
- `mysql` عنده `readinessProbe` بس (مفيش liveness)، والـ Service بتاعه headless (`clusterIP: None`).
- الـ Ingress محتاج ingress controller (`minikube addons enable ingress`).
