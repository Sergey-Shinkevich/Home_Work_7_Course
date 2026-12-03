# Платформа онлайн-обучения (DRF + Docker Compose)

Учебный проект на Django и Django REST Framework с асинхронными задачами и периодическим расписанием на Celery + Redis, упакованный в Docker Compose.

## Переменные окружения

Скопируйте `.env-example` в `.env` и заполните значения:

```bash
cp .env-example .env

```

Основные переменные:

* `SECRET_KEY` — секретный ключ Django
* `DEBUG` — режим отладки (`True` или `False`)
* `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` (`db`), `DB_PORT` (`5432`) — настройки PostgreSQL
* `REDIS_HOST` (`redis`), `REDIS_PORT` (`6379`) — настройки Redis для брокера и результатов Celery
* `STRIPE_SECRET_KEY` — ключ для работы с платежами Stripe

## Запуск через Docker Compose

Из корня проекта выполните:

```bash
docker compose up -d --build

```

Что поднимается единой командой:

* `db` — PostgreSQL 16 (внутренний порт `5432` через `expose`, данные сохраняются в томе `postgres_data`)
* `redis` — Redis 7 (внутренний порт `6379` через `expose`, данные сохраняются в томе `redis_data`)
* `web` — приложение Django/DRF (проброшен порт `8000:8000`, при старте применяет миграции и запускает сервер)
* `celery` — воркер Celery для фоновых задач
* `celery-beat` — планировщик периодических задач Celery

## Проверка работы и полезные команды

* Приложение и API доступны по адресу `http://localhost:8000/`
* Просмотр статуса контейнеров: `docker compose ps`
* Просмотр логов сервисов: `docker compose logs -f web celery celery-beat`
* Остановка контейнеров: `docker compose down`