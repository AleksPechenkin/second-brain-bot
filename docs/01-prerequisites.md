# 01. Что нужно подготовить заранее

Прежде чем приступать к настройке — соберите всё это в одном окне браузера:

## Сервисы, на которые нужны аккаунты

1. **n8n** — собственный экземпляр. Варианты:
   - **Self-hosted**: docker-compose, можно бесплатно ([инструкция от n8n](https://docs.n8n.io/hosting/installation/docker/)).
   - **n8n Cloud**: ~€20/мес, но нет головной боли с сертификатами и обновлениями ([n8n.io](https://n8n.io/cloud/)).
   - **Минимальная версия n8n**: 1.84+. Workflow используют новый узел `dataTable`, который появился в этой версии.

2. **Yandex Cloud** — нужен платёжный аккаунт.
   - Регистрация: [console.cloud.yandex.ru](https://console.cloud.yandex.ru/).
   - Привязка карты (без неё SpeechKit не выдаст квоту даже на тестовый запрос).
   - Подробнее в [docs/02-yandex-speechkit.md](02-yandex-speechkit.md).

3. **OpenAI Platform** — нужна карта и баланс.
   - Регистрация: [platform.openai.com](https://platform.openai.com/).
   - Минимум $5 на баланс — этого хватит на месяцы личного использования.
   - Подробнее в [docs/03-openai.md](03-openai.md).

4. **Google Cloud Console** — для OAuth-доступа к Sheets и Drive от имени бота.
   - [console.cloud.google.com](https://console.cloud.google.com/).
   - Бесплатно — мы используем только OAuth, никакие платные API не задействованы.
   - Подробнее в [docs/04-google-oauth.md](04-google-oauth.md).

5. **Telegram** — нужен аккаунт и доступ к [@BotFather](https://t.me/BotFather).
   - Подробнее в [docs/05-telegram-bot.md](05-telegram-bot.md).

## Что должно быть на машине

Если поднимаете n8n self-hosted:

- **Docker + docker-compose** (рекомендуется).
- **Публичный URL с HTTPS** для вашего n8n (Telegram-бот общается с n8n через webhook, а Telegram пускает только HTTPS). Проще всего — Cloudflare Tunnel или ngrok для теста, а для продакшна — VPS с доменом и Let's Encrypt.
- **2 GB RAM минимум**, лучше 4 GB.

## Чек-лист готовности

Перед тем как идти дальше, у вас на руках должно быть:

- [ ] Запущенный n8n, доступный по HTTPS.
- [ ] Аккаунт Yandex Cloud с привязанной картой.
- [ ] Аккаунт OpenAI с балансом.
- [ ] Google-аккаунт (обычный Gmail подойдёт).
- [ ] Аккаунт Telegram.

Если всё есть — переходите к [docs/02-yandex-speechkit.md](02-yandex-speechkit.md).
