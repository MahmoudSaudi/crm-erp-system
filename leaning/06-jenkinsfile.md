# 06 — Jenkinsfile (CI/CD)

## الهدف
Pipeline تصريحي (declarative) يبني الصورة ويختبرها تلقائيًا.

## الإعدادات
- `agent any` (لازم Docker CLI على الـ agent).
- `IMAGE_NAME=crm-erp` و `IMAGE_TAG=BUILD_NUMBER`.
- **Trigger**: `pollSCM('H/2 * * * *')` → يفحص الـ Git كل دقيقتين.

## المراحل (Stages)

| Stage | بيعمل إيه |
|---|---|
| Checkout | `checkout scm` + طباعة آخر 3 commits |
| Build Docker Image | `docker build -t crm-erp:<build> -t crm-erp:latest .` |
| Verify Image | `php artisan --version` + التأكد من الـ extensions |
| Run Tests | `php artisan test` مع `APP_KEY` عشوائي |
| Cleanup Old Images | `docker image prune -f --filter 'until=24h'` |
| post | يطبع النتيجة + `docker images` |

## تنبيهات

- **مفيش push لـ registry**: الصورة بتفضل على الـ agent فقط. لو محتاج Docker Hub/ECR ضيف
  `docker login` + `docker push`.
- **الاختبارات**: الـ `.dockerignore` بيستثني `tests` و `phpunit.xml`، و`|| echo 'No tests yet'`
  بتخلي الـ stage يعدّي حتى لو مفيش tests جوه الصورة → الاختبارات فعليًا مش بتتنفذ.
- مفيش security scan (Trivy) ولا deployment stage (kubectl/helm).
- `pollSCM` أبسط من Webhook لكن أبطأ وأستهلك للموارد.

## إعداد الـ Job
1. Pipeline job → يشاور على الريبو من SCM.
2. يستخدم `Jenkinsfile` من الـ repo.
3. Git credentials (SSH key أو PAT).
4. مستخدم الـ agent لازم يكون في مجموعة `docker`.
