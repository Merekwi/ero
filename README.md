# ero — простой ИИ-чат

Статический сайт для GitHub Pages. Без Node.js, сервера приложения, регистрации или базы данных.

## Подключение
1. Открой сайт и нажми ⚙.
2. Вставь личный Kyrune API key.
3. Оставь модель `kyrune-mini-1.0-free` и нажми «Сохранить».
4. Начни переписку.

API endpoint: `https://kyrune.com/api/v1/chat/completions`

Ключ сохраняется в localStorage только в текущем браузере. История переписки тоже хранится локально.

## Важно о GitHub Secrets
GitHub Pages — статический хостинг. HTML/JavaScript сайта не может читать GitHub Actions Secrets. Не добавляй Kyrune API key в публичный файл и не пытайся встроить его в собранный JavaScript: такой ключ станет виден всем посетителям. Поэтому для текущей версии ключ вводится в настройках сайта и хранится в браузере.

Если браузер выдаёт CORS / Failed to fetch, значит API не разрешает прямые запросы с домена GitHub Pages. Для решения понадобится отдельный serverless proxy (например, Cloudflare Worker); сам GitHub Pages его не запускает.

## Публикация через GitHub Pages
1. В репозитории открой **Settings → Pages**.
2. В **Build and deployment** выбери **Deploy from a branch**.
3. Выбери ветку **main** и папку **/(root)**, затем нажми **Save**.
4. После публикации сайт будет доступен по адресу `https://merekwi.github.io/ero/`.

## Бесплатный тариф Kyrune
В документации Kyrune для модели `kyrune-mini-1.0-free` указано 100 запросов в сутки на бесплатном аккаунте. Лимиты и доступность определяет сам провайдер: https://kyrune.com/docs
