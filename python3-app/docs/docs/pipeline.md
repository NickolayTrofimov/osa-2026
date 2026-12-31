# CI/CD Pipeline

Стадии: `build → test → lint → quality → security → deploy → release → pages → notify`.

## Переменные
- `APP_VERSION` — версия приложения (в `.gitlab-ci.yml`)
- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` — для уведомлений (Settings → CI/CD → Variables, masked)
- `DEPLOY_ENABLED=true` — ручной запуск matrix-деплоя

## Деплой
Matrix-джоба `deploy:stub` запускается вручную для `dev/stage/prod`.
Контуры привязаны к веткам/тегам: `develop`, `release/*`, теги `v*`.

## Релизы
Пуш тега `v*.*.*` создаёт GitLab Release с Release Notes из `git log`.

## Pages
Документация доступна по GitLab Pages после включения в настройках проекта.