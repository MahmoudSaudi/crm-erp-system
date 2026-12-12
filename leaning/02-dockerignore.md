# 02 — .dockerignore (تصغير الـ build context)

## الهدف
يمنع إرسال ملفات مش محتاجينها للـ Docker daemon → build أسرع وصورة أنظف.

## اللي بيستثنيه
- `.git`, `.gitignore`, `.gitattributes`
- `.env` وكل `.env.*` (ما عدا `.env.example`)
- `node_modules`, `vendor` (هيتبنوا جوه الصورة)
- `public/build`, `public/hot`, `public/storage`
- محتوى `storage/*` و `bootstrap/cache/*.php` (بيتولد جوه الحاوية)
- أدوات الـ IDE وملفات النظام واللوجز
- **ملفات Docker نفسها** (`Dockerfile`, `docker-compose*.yml`) → مش محتاجينها جوه الصورة
- **`tests/` و `phpunit.xml`** و `README.md`

## تنبيه (نقطة مهمة للـ CI)
بما إن `tests` و `phpunit.xml` مستثنين من الصورة:
```
docker run crm-erp:latest php artisan test
```
مش هيلاقي اختبارات. والـ Jenkinsfile بيلفّها بـ `|| echo 'No tests yet'` فمش بيفشل،
لكن فعليًا الـ tests **مش بتتنفذ جوه الصورة**. الحل: تشيلهم من الـ ignore، أو تشغّل الاختبارات في stage منفصلة على الـ workspace.
