# Vampire Donation Widget («Кровь»)

OBS-донат-бар с несколькими вариантами подключения DonationAlerts.

## Для стримеров

- **Инструкция по подключению и установке:** https://charmeeck.github.io/vampire-donation-widget/install.html
- **Панель подключения DonationAlerts:** https://charmeeck.github.io/vampire-donation-widget/admin.html

Старые установки продолжают работать со старой прямой OAuth-схемой и Worker sparkling-rice-c3e1.

## Для владельца проекта

- Новая серверная схема по образцу «Сумерек».
- Инструкция по настройке Cloudflare: docs/VAMPIRE_INSTALL_RU.md
- Worker: vampire-donations
- D1: vampire-donations-db

Не заменяй существующий Worker sparkling-rice-c3e1 и не меняй старые URL стримеров. Новый backend развёрнут отдельно со своей D1-базой, Durable Object и OAuth-приложением DonationAlerts.

Секреты и OAuth-токены никогда не размещаются в GitHub или в OBS.
