# Правила работы с SalesDrive

## Стек и структура

Node.js 22, NestJS 10, TypeScript, Handlebars, Bootstrap 5.3, PostgreSQL 16 и TypeORM 0.3.20.

- `src/controllers/` — HTTP-маршруты; `src/services/game.service.ts` — начисление опыта, рейтинг, отказы и уведомления.
- `src/data/game-rules.ts` — типы событий, баллы и порог повышения уровня.
- `src/entities/` и `src/migrations/` — модель данных и история изменений схемы.
- `views/` — шаблоны страниц; `views/partials/` — общие элементы интерфейса.
- `docs/` — руководства и сценарий проверки; `docs/images/` — снимки работающей системы.

## Команды

| Задача | Команда или инструкция |
|---|---|
| Установить зависимости из lock-файла | `npm ci` |
| Собрать TypeScript | `npm run build` |
| Запустить изменённый код локально | Настроить отдельную БД и порт по `docs/development.md`, затем выполнить `npm start` |
| Запустить опубликованную версию | `docker compose up -d`, затем открыть http://localhost:8080 |
| Проверить поведение | Пройти `docs/testing.md` на чистой тестовой базе |

## Правила изменений

- Для изменения схемы добавляй новую миграцию и регистрируй её в `src/app.module.ts`. Сохраняй старые миграции и `synchronize: false`.
- При выпуске согласуй версию в `package.json`, `package-lock.json`, `views/index.hbs`, `views/partials/header.hbs`, `docker-compose.yml` и `CHANGELOG.md`.
- Собирай образ для `linux/amd64` и публикуй каждый выпуск под новым тегом. Сохраняй имя Compose-проекта, том `dbdata` и сервисы `backup` и `restore`.
- Для проверки используй отдельную тестовую базу: `docker compose down -v` удаляет том текущего Compose-проекта.
- Оставляй SQL-копии, рабочие пароли и локальные секреты за пределами Git. Если меняется поведение интерфейса, обновляй сценарий проверки и руководство пользователя.