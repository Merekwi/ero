# ERO — личный ИИ-чат

Статический сайт для GitHub Pages, без Node.js на фронтенде и без регистрации для обычного общения.

## Возможности

- Чат с бесплатной моделью Kyrune Mini через OpenAI-compatible API.
- История без входа хранится локально в браузере.
- Необязательный вход через NettleGroup Verify (@Verify_NettleBOT).
- После входа переписки синхронизируются через Neon PostgreSQL и доступны на других устройствах.
- Список диалогов, создание нового диалога, открытие и удаление сохранённых чатов.

## Запуск

Сайт: https://merekwi.github.io/ero/

Для общения без аккаунта введи свой Kyrune API key в настройках ⚙. Ключ остаётся в локальном хранилище браузера.

Чтобы включить облачное сохранение, нажми «Войти» и подтверди Telegram через NettleGroup Verify.

## Архитектура

- Frontend: обычные HTML/CSS/JavaScript, GitHub Pages.
- Login page: https://www.nettlegroup.space/ero-login.html
- Identity: Telegram Login Widget от @Verify_NettleBOT; сервер проверяет подпись Telegram, не доверяя данным из браузера.
- API: Neon Function `eroapi` в проекте `ai-telegram-assistant`.
- Database: таблицы `ero_users`, `ero_chats`, `ero_messages` в Neon PostgreSQL.
- Session: подписанный сервером bearer token, срок действия 30 дней; хранится в браузере.
- CORS: разрешены только `https://merekwi.github.io` и `https://www.nettlegroup.space`.

## Развёртывание API

API исходники и workflow расположены в репозитории [Merekwi/nettlegroup](https://github.com/Merekwi/nettlegroup):

- `ero-function/` — Neon Function.
- `.github/workflows/deploy-ero-api.yml` — автоматическое развёртывание при изменениях API.

Workflow использует уже настроенные секреты репозитория Nettle Group:

- `NEON_API_KEY`
- `TELEGRAM_BOT_TOKEN` (передаётся функции как `NETTLE_VERIFY_BOT_TOKEN`)
- `SESSION_SECRET` (передаётся функции как `ERO_SESSION_SECRET`)

Ни один из этих секретов не находится в публичном frontend. Не добавляй токены или database URL в HTML, JavaScript или коммиты.

## API routes

- `POST /api/ero/auth/telegram` — проверка Telegram Login Widget и создание сессии.
- `GET /api/ero/me` — профиль текущего аккаунта.
- `GET/POST /api/ero/chats` — список и создание диалогов.
- `GET/POST /api/ero/chats/:id/messages` — загрузка и сохранение сообщений.
- `DELETE /api/ero/chats/:id` — удаление своего диалога.

Каждый запрос к данным проверяет подписанную сессию; все SQL-запросы параметризованы, а операции над чатом ограничены его владельцем.

## Приватность и ограничения

- Без входа переписка существует только в текущем браузере.
- После входа сообщения хранятся в облачной базе Neon и привязаны к Telegram ID.
- При входе можно перенести локальную переписку в аккаунт.
- API-ключ Kyrune не синхронизируется с аккаунтом и должен быть отдельно настроен на каждом устройстве.
- GitHub Pages не является backend; серверная часть размещается в Neon Function.
