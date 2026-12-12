# Kittygram

Веб-приложение для публикации фотографий котов. React работает через Nginx, API и админка обслуживаются Django через Gunicorn, данные хранятся в PostgreSQL.

## Локальный запуск

```bash
cp .env.example .env
docker compose up --build -d
docker compose ps -a
```

Приложение доступно на [localhost:9000](http://127.0.0.1:9000/). Контейнер `frontend` копирует сборку в общий том и завершается с кодом 0. Бэкенд применяет миграции и собирает статику при запуске. Для админки создайте пользователя командой `docker compose exec backend python manage.py createsuperuser`.

Тома `static`, `media` и `pg_data` хранят соответственно статику, загруженные файлы и базу. Команда `docker compose down` останавливает проект с сохранением томов.

## Тестирование

```bash
docker compose exec backend python manage.py test cats
cd frontend
npm ci
npm test -- --watchAll=false
```

## GitHub Actions

В переменных GitHub Actions задайте `DOCKERHUB_USERNAME`, в секретах — `DOCKERHUB_TOKEN`, `TELEGRAM_BOT_TOKEN` и `TELEGRAM_CHAT_ID`.

Пуш в `main` запускает линтер и тесты обоих приложений. После успешных проверок workflow публикует три образа с тегами `latest` и SHA коммита, затем отправляет уведомление в Telegram. Корневая копия workflow находится в `kittygram_workflow.yml`.

Локальная конфигурация использует PostgreSQL 16, совместимый с Django 5.2.
