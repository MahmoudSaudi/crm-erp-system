# 04 — docker/nginx/default.conf (nginx للـ Compose)

## الهدف
إعداد nginx اللي بيستقبل الـ HTTP ويحوّل PHP لـ PHP-FPM.

## أهم الأسطر

| السطر | المعنى |
|---|---|
| `root /var/www/html/public;` | Laravel يخدم من `public/` فقط |
| `try_files $uri $uri/ /index.php?$query_string;` | أي route مش ملف → `index.php` (front controller) |
| `fastcgi_pass app:9000;` | يبعت PHP لخدمة `app` (اسم service في Compose) |
| `try_files $uri =404;` | لو ملف PHP مش موجود → 404 بدل ما يتبعت لـ FPM |
| `location ~* \.(css\|js\|...)$` | cache للملفات الثابتة 30 يوم |
| `location ~ /\.(?!well-known)` | منع الوصول لـ `.env`, `.git` ... |
| `location ~* /storage/.*\.php$` | منع تنفيذ PHP في مجلد الـ uploads |
| `access_log /dev/stdout; error_log /dev/stderr` | اللوجز تظهر في `docker logs` |

## تنبيه
- ده خاص بالـ **Compose** (`fastcgi_pass app:9000`).
- نسخته الخاصة بـ **Kubernetes** موجودة في `k8s/nginx-config.yaml` وبتستخدم `127.0.0.1:9000`
  لأن nginx و php-fpm في نفس الـ Pod.
