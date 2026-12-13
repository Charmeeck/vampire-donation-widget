# Vampire Donation Widget («Кровь»)

OBS-донат-бар с несколькими вариантами подключения DonationAlerts.

## Текущая версия

Старые установки продолжают работать со старой прямой OAuth-схемой и Worker sparkling-rice-c3e1.

Новая серверная схема по образцу «Сумерек» находится в отдельном backend-проекте:
- Панель подключения: https://charmeeck.github.io/vampire-donation-widget/admin.html
- Инструкция владельца: docs/VAMPIRE_INSTALL_RU.md
- Публичный виджет для личной ссылки: https://charmeeck.github.io/vampire-donation-widget/?key=...

## Важно

Не заменяй существующий Worker sparkling-rice-c3e1 и не меняй старые URL стримеров. Новый backend разворачивается отдельно как vampire-donations, с собственной D1-базой, Durable Object и OAuth-приложением DonationAlerts.

Секреты и OAuth-токены никогда не размещаются в GitHub или в OBS.
