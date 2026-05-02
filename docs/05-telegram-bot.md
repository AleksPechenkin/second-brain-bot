# 05. Telegram-бот: создание через @BotFather

Самый короткий шаг во всей настройке.

## Шаг 1. Создайте бота через @BotFather

1. В Telegram откройте чат с [@BotFather](https://t.me/BotFather).
2. Команда: `/newbot`.
3. **Имя бота** (как отображается в чате): `Second Brain` (любое).
4. **Username бота** (в Telegram-handle): должен заканчиваться на `bot`. Например, `mybrain_xyz_bot`. Username должен быть уникальным во всём Telegram.
5. BotFather пришлёт сообщение с **API-токеном**. Выглядит так: `1234567890:AAHR...`. Это ваш `TG_BOT_TOKEN`.

## Шаг 2. Запишите в .env

```bash
TG_BOT_TOKEN=1234567890:AAHR...your_token_here
```

## Шаг 3. Настройте бота (опционально, но рекомендуется)

Всё там же, в @BotFather:

```
/setdescription
→ выберите бота
→ Бот, который запоминает за вас то, что не хочется держать в голове.
  Кидайте сюда текст или голосовые — я сохраню в вашу личную Google-таблицу.

/setabouttext
→ выберите бота
→ Личный «второй мозг» в Telegram. Self-hosted на n8n.

/setcommands
→ выберите бота
→ start - начать работу
→ help - помощь по командам
→ status - проверить состояние (квота, подписка)
```

## Шаг 4. Добавьте credential в n8n

1. n8n → **Credentials** → **+ Add Credential** → **Telegram API**.
2. Назовите credential: `Minddropper_bot - токен доступа` (или любое — главное, не забыть имя, оно будет видно в нодах).
3. Вставьте токен.
4. **Save**.

## Шаг 5. Webhook vs Polling

n8n при импорте этого workflow автоматически создаст вебхук-URL для Telegram Trigger ноды (`Пришло сообщение`). Чтобы Telegram стал отправлять сообщения боту, n8n нужно быть доступным **извне** по HTTPS.

- Если у вас self-hosted n8n за NAT — используйте Cloudflare Tunnel или ngrok.
- Если у вас n8n Cloud — он уже доступен извне, ничего настраивать не надо.

После активации workflow в n8n проверьте, что Telegram «увидел» webhook:

```bash
curl "https://api.telegram.org/bot${TG_BOT_TOKEN}/getWebhookInfo"
```

Должны увидеть в ответе `"url": "https://<ваш-n8n>/webhook/..."`. Если url пустой — workflow не активирован или n8n недоступен снаружи.

## Шаг 6. Проверка живости

Откройте чат с вашим ботом в Telegram и отправьте `/start`. Если активирован первый workflow — должен прийти ответ онбординга («Как мне вас называть?»).

Если не приходит:

- Проверьте n8n → **Executions** — есть ли там попытка выполнения?
- Если есть, но с ошибкой — открывайте execution и смотрите, на какой ноде упало.
- Если попыток нет — Telegram не может достучаться до вашего n8n. Проверьте `getWebhookInfo` (см. выше).

---

Дальше: [docs/06-import-and-run.md](06-import-and-run.md).
