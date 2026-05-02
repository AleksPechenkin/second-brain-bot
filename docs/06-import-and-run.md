# 06. Импорт workflow в n8n и первый запуск

К этому моменту у вас должны быть:

- [ ] Запущенный n8n с публичным HTTPS.
- [ ] `.env` с заполненными `YA_SPEECHKIT_API_KEY`, `YA_FOLDER_ID`, `OPENAI_API_KEY`, `TG_BOT_TOKEN`.
- [ ] Подключенные в n8n credentials:
  - [ ] Telegram API
  - [ ] Google Sheets OAuth2 API
  - [ ] Google Drive OAuth2 API

OpenAI API в этом workflow используется через HTTP-ноды с предопределённым типом credentials `openAiApi` — поэтому в n8n тоже создайте credential **OpenAI API** и впишите туда тот же ключ, что в `.env`. (Дублирование — потому что разные ноды используют ключ по-разному: где-то через credential, где-то через `$env`.)

## Шаг 1. Создайте Data Table `users`

В n8n с версии 1.84 появился встроенный тип хранилища Data Tables. Workflow использует одну такую таблицу — `users` — для хранения trial-периодов, имён, sheet_id, состояния онбординга.

1. В n8n: левое меню → **Data Tables** → **+ New Data Table**.
2. Имя: **`users`** (важно — название должно быть точно таким).
3. Создайте следующие колонки (тип у всех — `string`, кроме `quota_left`):

   | Колонка | Тип | Назначение |
   |---|---|---|
   | `tg_id` | string | Telegram user ID |
   | `chat_id` | string | Telegram chat ID |
   | `plan` | string | `trial` / `paid` |
   | `created_at` | string | ISO-дата создания |
   | `trial_ends_at` | string | ISO-дата окончания триала |
   | `quota_left` | number | Сколько заметок осталось в триале |
   | `paid_until` | string | ISO-дата окончания оплаченного периода |
   | `onboarding_step` | string | Шаг онбординга |
   | `name` | string | Имя пользователя |
   | `email` | string | Email пользователя |
   | `sheet_id` | string | ID Google-таблицы пользователя |
   | `sheet_url` | string | Ссылка на Google-таблицу |

   > Если что-то не сходится — откройте ноду `Создаем пользователя` в импортированном workflow, там видна полная схема.

## Шаг 2. Импортируйте workflow

В n8n:

1. **Workflows** → **+ Add workflow** → **Import from File**.
2. Загрузите `workflows/01_second_brain_main.json`.
3. После импорта пройдите по всем нодам и привяжите credentials:
   - Telegram-ноды (`Пришло сообщение`, `Send a text message`, и т.д.) — выберите ваш `Telegram API` credential.
   - OpenAI-ноды (`6.3 OpenAI Responses`, `2.4) OpenAI Transcribe`, `Определятор намерения`, и т.д.) — credential `OpenAI API`.
   - Google Sheets-ноды (`3.3 Append Note Row`, `[Onboarding] 1.1 Сразу создаем таблицу`, и т.д.) — credential `Google Sheets OAuth2 API`.
   - Google Drive-нода (`[Onboarding] Share Spreadsheet`) — credential `Google Drive OAuth2 API`.
   - Data Table-ноды — выберите вашу таблицу `users`.
4. **Сохраните** workflow.

5. **Workflows** → **Import from File** ещё раз → загрузите `workflows/02_second_brain_query.json`.
6. Пройдитесь по credentials и здесь.
7. Сохраните.

## Шаг 3. Свяжите main с query

В первом workflow есть нода **`Call 'Второй мозг отвечает на запрос'`** (тип `executeWorkflow`). Откройте её и в поле **Workflow** выберите импортированный второй workflow `Second Brain — Query`. Без этой связки запросы пользователя не будут обрабатываться.

## Шаг 4. Активируйте оба workflow

В правом верхнем углу каждого workflow — переключатель **Active**. Включите оба.

## Шаг 5. Проверка

1. В Telegram напишите боту `/start`.
2. Бот должен ответить и провести через онбординг: имя → email → создание таблицы.
3. После онбординга — отправьте боту: `Посмотреть фильм Аннигиляция, советовал Иван`.
4. Бот должен подтвердить, что заметка сохранена. Откройте свою Google-таблицу — там должна появиться новая строка.
5. Спросите бота: `Что мне рекомендовали посмотреть?`.
6. Бот должен ответить со списком и источником.

## Если что-то не работает

### Бот не отвечает на /start
- n8n → **Executions** → есть ли попытки запуска?
- Если нет: webhook не настроен. См. [05-telegram-bot.md, Шаг 5](05-telegram-bot.md).
- Если есть с ошибкой: посмотрите, на какой ноде упало.

### Онбординг прошёл, но таблица не создалась
- Проверьте, что Google Sheets OAuth2 credential подключен и авторизован.
- В n8n executions откройте execution с ошибкой → нода `[Onboarding] 1.1 Сразу создаем таблицу` → посмотрите ошибку.
- Частая причина: scope OAuth не включает создание файлов. Переподключите credential.

### Таблица создалась, но не расшарилась
- Проверьте Google Drive OAuth2 credential — он отдельный от Sheets.
- Email пользователя должен быть валидным Google-аккаунтом (на @yandex.ru расшаривать тоже можно, но только с правом view-link).

### Голосовые не транскрибируются
- Короткие (до 30 сек): проверьте OpenAI API ключ и баланс.
- Длинные: проверьте `YA_SPEECHKIT_API_KEY` и `YA_FOLDER_ID` в `.env`. Перезапустите n8n после изменения `.env`.

### Ответы на запросы пустые или неосмысленные
- Откройте sub-workflow `Second Brain — Query`.
- Найдите ноду `HTTP: OpenAI Chat Completions` → откройте последнее execution → посмотрите, что ушло в `messages`.
- Если контекст из таблицы пустой — проблема в чтении таблицы. Если контекст есть, а ответ странный — проблема в промпте, отредактируйте `Set: Prompt parts`.

## Что делать дальше

- **Уберите biling-логику**, если бот для личного пользования. Ноды `Billing Context`, `If аккаунт оплачен`, `Сообщение. Кончился оплаченный период`, `Показываем планы подписки` можно удалить, а ветку из `Билинг Decision` сразу пускать в основную логику.
- **Замените `gpt-4o` на `gpt-4o-mini`** — экономия в 30 раз без существенной потери качества.
- **Добавьте /export** — команду, которая выгружает всю таблицу в CSV и шлёт пользователю файлом.
- **Подключите второй STT-провайдер** — например, локальный Whisper через faster-whisper, чтобы вообще убрать зависимость от облачных API.

Удачи. Если что-то сломается — открывайте issue, помогу.
