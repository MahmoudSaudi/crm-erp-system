# 07 — ملفات DevOps ناسيتها

## 1) قوالب البيئة

| الملف | المستخدم | أهم الفروق |
|---|---|---|
| `.env.docker.example` | `docker compose` | `DB_HOST=db`, `APP_URL=http://localhost:8090`, `APP_KEY` فاضي |
| `.env.docker` | الـ Compose فعليًا | بيتعمله mount read-only جوه `app` → `.env` |
| `.env.example` | تشغيل محلي بـ `php artisan serve` | `DB_HOST=127.0.0.1`, `APP_URL=http://localhost` |

```bash
cp .env.docker.example .env.docker
KEY="base64:$(openssl rand -base64 32)"
sed -i "s|^APP_KEY=.*|APP_KEY=$KEY|" .env.docker
```

ملاحظة أمنية: `.env.docker` و `.env` مش المفروض يتـ commit (الـ `.gitignore` بيهمّل `.env.docker`).

## 2) phpunit.xml (اختبارات الـ CI)

- يحدد `APP_ENV=testing` و DB منفصلة `crm_erp_testing`.
- `CACHE_STORE=array` و `SESSION_DRIVER=array` و `QUEUE_CONNECTION=sync` و `MAIL_MAILER=array`.
- `BCRYPT_ROUNDS=4` (أسرع في الاختبارات).
- Testsuites: `Unit` و `Feature`.
- ده اللي الـ Jenkins بيعتمد عليه في `php artisan test` (لو الـ tests كانت موجودة في الصورة).

## 3) .gitignore (نقاط DevOps)

- بيستثني `vendor/`, `node_modules/`, `public/build`, `.env*` → مفيش artifacts/deps في الـ repo.
- **بيستثني `docker-compose.yml` و `.env.docker`** — غلط شائع: الملفات دي جزء من إعدادات النشر
  (هما tracked حاليًا، لكن أي clone جديد ممكن يلخبط).
- بيستثني `.idea`, `.vscode`, cache الملفات.

## 4) .gitattributes / .editorconfig

- `.gitattributes`: ضبط نهايات الأسطر (line endings) بين الأنظمة.
- `.editorconfig`: توحيد الـ indentation والـ charset بين المحررين (ساعد الـ team).

## 5) ملفات الـ dependencies (مرتبطة بالـ build)

- `composer.json` / `composer.lock` → مرحله `vendor` في الـ Dockerfile.
- `package.json` / `package-lock.json` + `vite.config.js` / `tailwind.config.js` / `postcss.config.js`
  → مرحله `frontend` في الـ Dockerfile.

## الخلاصة السريعة
- قلّب بين `.env.docker` (compose) و `.env.example` (local) قبل أي run.
- أي تعديل على `.dockerignore` بيأثر مباشرة على الصورة والـ CI.
- خلي بالك إن files الإعداد (compose/env) مستثناة في الـ gitignore = مخاطرة للـ team.
