# مراجعة DevOps — فهرس سريع

الملفات مرتبة بترتيب شغل الـ DevOps الطبيعي (من الكود لحد الـ CI/CD).

| # | الملف | الموضوع | الملف الأصلي |
|---|---|---|---|
| 01 | [01-dockerfile.md](01-dockerfile.md) | بناء صورة Docker | `Dockerfile` |
| 02 | [02-dockerignore.md](02-dockerignore.md) | تصغير الـ build context | `.dockerignore` |
| 03 | [03-docker-compose.md](03-docker-compose.md) | تشغيل محلي (nginx + app + db) | `docker-compose.yml` |
| 04 | [04-nginx.md](04-nginx.md) | إعدادات nginx للـ Compose | `docker/nginx/default.conf` |
| 05 | [05-kubernetes.md](05-kubernetes.md) | النشر على Kubernetes | `k8s/` |
| 06 | [06-jenkinsfile.md](06-jenkinsfile.md) | خط الـ CI/CD | `Jenkinsfile` |
| 07 | [07-misc-files.md](07-misc-files.md) | ملفات DevOps ناسيتها | `.env.*` / `phpunit.xml` / `.gitignore` |

## الخط السريع (Pipeline ذهني)

```
الكود  →  Dockerfile (يبني image)  →  .dockerignore (يقلل الـ context)
      →  docker-compose (تجربة محلية)  →  nginx/default.conf (web server)
      →  k8s/ (نشر على الكلاستر)  →  Jenkinsfile (أتمتة build/test)
```

## أهم 5 ملاحظات للمراجعة

1. `Dockerfile` multi-stage: Node (frontend) → Composer (vendor) → php:8.2-fpm (runtime)، ويشتغل بـ `www-data` مش root.
2. `k8s/deployment.yaml` فيه **initContainer** ينسخ الكود من الـ image على PVC، و nginx + php-fpm في **نفس الـ Pod**.
3. `k8s/secret.yaml` فيه الأسرار **plaintext** — لازم Sealed/External Secrets قبل production.
4. `imagePullPolicy: Never` معناها الـ image لازم تكون موجودة على الـ node (`minikube image build`).
5. Jenkins **مش بيرفع الصورة** على registry، والـ `.dockerignore` بيستثني `tests` — فخطوة `php artisan test` في الـ image مش هتلاقي tests.
