# Подключение донат-бара «Кровь» через браузер и личную ссылку OBS

Новая схема повторяет архитектуру «Сумерек». Старый режим «Крови» остаётся доступен: прежняя ссылка без параметра ?key= продолжает использовать существующую авторизацию. Новый режим использует отдельный Worker, D1 и отдельное OAuth-приложение.

## Что получит стример

1. Открывает панель https://charmeeck.github.io/vampire-donation-widget/admin.html в обычном Chrome или Яндекс Браузере.
2. Указывает начальную сумму и цель.
3. Нажимает «Подключить DonationAlerts» и авторизуется на сайте DonationAlerts обычным способом (в том числе через VK Play Live, если этот способ доступен аккаунту).
4. После возврата попадает в панель, где получает персональную ссылку вида https://charmeeck.github.io/vampire-donation-widget/?key=...
5. Вставляет ссылку в OBS как обычный источник «Браузер». Никакой авторизации в OBS нет.

## Что нужно сделать владельцу проекта один раз

### 1. Создать отдельную D1 базу

Cloudflare → Storage & databases → D1 SQL Database → Create database.
Имя: vampire-donations-db.

Скопируй Database ID и вставь его вместо PASTE_YOUR_NEW_D1_DATABASE_ID_HERE в worker/wrangler.toml.

### 2. Создать отдельное OAuth-приложение DonationAlerts

Создай новое приложение, не используй старое приложение «Крови» и приложение «Сумерек».

Callback / Redirect URL:
https://vampire-donations.charmwizard.workers.dev/oauth/callback

Scopes:
- oauth-user-show
- oauth-donation-subscribe

Вставь Client ID вместо PASTE_YOUR_NEW_DONATIONALERTS_CLIENT_ID_HERE в worker/wrangler.toml. Client Secret в GitHub не добавляй.

### 3. Сгенерировать ключи шифрования

Открой https://charmeeck.github.io/vampire-donation-widget/generate-vampire-secrets.html.
Нажми «Сгенерировать новые ключи». Получишь APP_ENCRYPTION_KEY и INTERNAL_SECRET.

Не присылай эти значения и не коммить их в GitHub.

### 4. Создать отдельный Cloudflare Worker через GitHub

Cloudflare → Workers & Pages → Create → Workers → Connect to Git.

Выбери:
- Repository: Charmeeck/vampire-donation-widget
- Production branch: main
- Root directory: worker
- Build command: npm install
- Deploy command: npm run deploy

Это создаст отдельный Worker vampire-donations. Он не заменяет старый sparkling-rice-c3e1.

### 5. Добавить Secrets

В Cloudflare → Worker vampire-donations → Settings → Variables and Secrets добавь как Secrets:
- DA_CLIENT_SECRET — Client Secret OAuth-приложения DonationAlerts;
- APP_ENCRYPTION_KEY — из генератора;
- INTERNAL_SECRET — из генератора.

В worker/wrangler.toml уже заданы публичные параметры Worker, D1 и Durable Object. После создания D1 и Client ID проверь, что их значения заполнены.

### 6. Указать адрес Worker в панели

Файл admin-config.js уже содержит предполагаемый адрес:
https://vampire-donations.charmwizard.workers.dev.

Если Cloudflare выдаст другой адрес, замени URL в admin-config.js и worker/wrangler.toml (WORKER_BASE_URL), затем отправь изменения в GitHub. Также обязательно укажи новый адрес в OAuth-приложении DonationAlerts как Callback URL с окончанием /oauth/callback.

### 7. Проверить сервер

Открой:
https://vampire-donations.charmwizard.workers.dev/health.

Ожидаемый ответ содержит ok: true и Vampire DonationAlerts Worker.

Затем открой панель:
https://charmeeck.github.io/vampire-donation-widget/admin.html.
Подключи свой аккаунт, проверь имя аккаунта, суммы, статус слушателя и скопируй личную ссылку OBS.

## Установка для стримера

1. Открой панель в обычном браузере: https://charmeeck.github.io/vampire-donation-widget/admin.html.
2. Введи начальную сумму, цель и валюту.
3. Нажми «Подключить DonationAlerts».
4. Авторизуй нужный аккаунт и подтверди разрешения.
5. В панели скопируй готовую персональную ссылку.
6. В OBS создай источник «Браузер», вставь ссылку целиком, выключи «Локальный файл» и установи размер 1672 × 941.
7. Готово. Для управления суммами снова открой панель в обычном браузере.

## Безопасность и совместимость

- OAuth-токены хранятся зашифрованными на сервере; они не находятся в OBS и GitHub Pages.
- Для каждого аккаунта выдаётся индивидуальный ключ виджета. Не публикуй персональную ссылку.
- При создании нового ключа старый URL перестаёт работать.
- Старые установки без ?key= не переводятся автоматически и продолжают работать через прежний Worker.
- Тестовый донат обязателен: успешный вход подтверждает OAuth, но не гарантирует доставку событий до OBS.
