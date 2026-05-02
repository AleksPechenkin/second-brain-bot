# Second Brain — Telegram-бот «Второй мозг» на n8n

Self-hosted версия Telegram-бота, который запоминает за вас всё, что не хочется держать в голове: рекомендации книг и фильмов от друзей, идеи из подкастов, заметки на потом. Текстом или голосом — бот сохраняет в **вашу личную Google-таблицу**, а потом отвечает на вопросы по этой таблице с помощью LLM.

> Это публичная версия workflow для тех, кто хочет поднять собственный экземпляр — на своём n8n, со своими ключами, со своими данными. Если просто хочется попробовать готовое — есть managed-версия в Telegram: [@minddroper_bot](https://t.me/minddroper_bot).

## Что под капотом

- **n8n** — оркестратор, на котором живут оба workflow.
- **Telegram Bot API** — приём входящих сообщений (текст, голосовые, аудио).
- **OpenAI API** — короткие голосовые транскрибируются через Whisper, заметки извлекаются и тегируются через GPT, ответы на запросы пользователя генерируются им же.
- **Yandex SpeechKit** — длинные голосовые (асинхронная транскрипция через `recognizeFileAsync`).
- **Google Sheets** + **Google Drive** — таблица под каждого пользователя создаётся через Sheets API и расшаривается ему через Drive API.
- **n8n Data Tables** — внутренняя таблица `users` для хранения trial-периода и онбординга.

## Workflow в этом репозитории

1. **`workflows/01_second_brain_main.json`** — основной workflow. Принимает сообщения от Telegram, проводит онбординг (имя → email → создание таблицы → шаринг), маршрутизирует сообщения (заметка / запрос / команда), транскрибирует голос, сохраняет заметки в Google Sheets.
2. **`workflows/02_second_brain_query.json`** — sub-workflow, который main вызывает, когда пользователь задаёт вопрос. Читает таблицу пользователя, отдаёт её в OpenAI с промптом «отвечай только по этим данным», возвращает ответ + источники.

## Быстрый старт

Если вы знаете, что делаете:

```bash
git clone https://github.com/<your-username>/second-brain-bot.git
cd second-brain-bot
cp .env.example .env
# Открой .env и впиши свои ключи (см. подробные инструкции в docs/)
```

Затем:
1. Импортируй оба JSON в свой n8n (Workflows → Import from File).
2. В n8n настрой credentials: Telegram, OpenAI, Google Sheets OAuth2, Google Drive OAuth2.
3. Создай Data Table `users` со схемой из [docs/06-import-and-run.md](docs/06-import-and-run.md).
4. Активируй оба workflow.

## Подробные инструкции

Если вы запускаете подобное впервые — лучше пройти по шагам:

| # | Шаг | Файл |
|---|---|---|
| 1 | Что нужно подготовить | [docs/01-prerequisites.md](docs/01-prerequisites.md) |
| 2 | Yandex SpeechKit: API-ключ и folder_id | [docs/02-yandex-speechkit.md](docs/02-yandex-speechkit.md) |
| 3 | OpenAI: API-ключ и пополнение | [docs/03-openai.md](docs/03-openai.md) |
| 4 | Google OAuth: проект, Sheets API, Drive API | [docs/04-google-oauth.md](docs/04-google-oauth.md) |
| 5 | Telegram-бот: создание через @BotFather | [docs/05-telegram-bot.md](docs/05-telegram-bot.md) |
| 6 | Импорт workflow в n8n и первый запуск | [docs/06-import-and-run.md](docs/06-import-and-run.md) |

## Стоимость

Для личного использования — копейки. Ориентир в месяц при ~50 заметок и ~30 запросов:

- **Yandex SpeechKit** — ~30-100 ₽ в месяц (платится посекундно).
- **OpenAI** — ~$1-3 в месяц (Whisper + gpt-4o для извлечения заметок).
- **Google Workspace** — бесплатно (хватает обычного Google-аккаунта).
- **Telegram** — бесплатно.
- **n8n** — бесплатно, если хостите сами; ~€20/мес на n8n Cloud.

## Безопасность и приватность

- В этих JSON **нет** реальных ключей и токенов — n8n при экспорте сохраняет только id-ссылки на credentials, сами секреты остаются в защищённом credential store вашего n8n.
- Workflow создаёт **отдельную таблицу под каждого пользователя** и расшаривает её на email пользователя — таблица сразу принадлежит ему, не вам как оператору бота.
- Если вы будете деплоить публично — добавьте rate limit и review онбординг-логики (создание таблицы — операция с расходом квоты Google Drive API).

## Лицензия

MIT — делайте что хотите, главное не забудьте упомянуть, что взяли отсюда.

## Контакты автора

- Канал про индустрию: [@pechadtech](https://t.me/pechadtech)
- Канал про этот бот и продуктивность: см. в статье на vc.ru
- Issues и pull requests — приветствуются прямо сюда, в репозиторий.
