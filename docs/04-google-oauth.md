# 04. Google OAuth: проект, Sheets API, Drive API

Это **самый муторный** шаг во всей настройке — но единоразовый. После того как OAuth-credentials получены и подключены к n8n, к ним больше не возвращаются.

## Зачем нужен OAuth

Workflow делает три вещи с Google-сервисами:

1. **Создаёт Google-таблицу** для каждого нового пользователя бота (Google Sheets API).
2. **Расшаривает таблицу** на email пользователя (Google Drive API — изменение прав доступа).
3. **Записывает в эту таблицу новые строки** при каждой новой заметке (Google Sheets API).

Все три действия делаются **от вашего имени** как владельца бота. То есть таблицы изначально создаются в **вашем** Google Drive и потом расшариваются пользователю.

> **Важно:** есть второй вариант — использовать сервисный аккаунт вместо OAuth (это когда у бота свой собственный Google-«аккаунт»). Но в n8n OAuth-credentials проще настраивать, и в этом workflow используется именно OAuth. Для масштабного публичного развёртывания лучше переписать на сервисный аккаунт + Domain-Wide Delegation, но это — отдельная история.

## Шаг 1. Создайте проект в Google Cloud

1. Зайдите в [console.cloud.google.com](https://console.cloud.google.com/).
2. Сверху слева — селектор проектов. **«New Project»**.
3. Имя: `second-brain-bot` (или любое). Organization можете оставить пустой.
4. После создания — выберите этот проект в селекторе.

## Шаг 2. Включите два API

В этом проекте нужно включить два API:

1. Левое меню → **APIs & Services** → **Library**.
2. Найдите **Google Sheets API** → **Enable**.
3. Вернитесь в Library, найдите **Google Drive API** → **Enable**.

## Шаг 3. Настройте OAuth Consent Screen

Это экран, который пользователи видят при первом входе. Поскольку бот — для вашего личного использования (или ограниченного круга), достаточно режима «External + Testing».

1. **APIs & Services → OAuth consent screen**.
2. **User Type: External** → **Create**.
3. Заполните только обязательные поля:
   - **App name**: `Second Brain Bot`
   - **User support email**: ваш email
   - **Developer contact**: ваш email
4. **Save and Continue**.
5. **Scopes** — пропустите (n8n запросит нужные scopes сам при подключении). **Save and Continue**.
6. **Test users** — добавьте сюда email-адрес, под которым будете подключать credentials в n8n. Можно добавить и других людей, которые будут тестировать. До 100 тестовых пользователей в режиме Testing.
7. **Save and Continue** → **Back to Dashboard**.

> Если хотите выпустить бота широкой публике — позже придётся пройти Google Verification, которая займёт от недели до месяца. Для личного использования — оставайтесь в Testing-режиме навсегда.

## Шаг 4. Создайте OAuth Client ID

1. **APIs & Services → Credentials** → **+ Create Credentials** → **OAuth client ID**.
2. **Application type: Web application**.
3. **Name**: `n8n second-brain client` (любое).
4. **Authorized redirect URIs**: ⚠️ **САМОЕ ВАЖНОЕ.**
   - Сюда нужно вписать redirect URI от вашего n8n. Найти его можно так: в n8n создайте новые credentials типа **Google Sheets OAuth2 API** — там будет показан **«OAuth Redirect URL»**.
   - Обычно это: `https://<ваш-n8n-домен>/rest/oauth2-credential/callback`
   - Скопируйте его и впишите в это поле в Google Cloud.
   - **Если URL не совпадает с тем, что Google ожидает — OAuth не сработает, и Google покажет ошибку `redirect_uri_mismatch`.**
5. **Create**.
6. Появится модальное окно с **Client ID** и **Client Secret**. Скопируйте оба значения — они нужны для n8n.

## Шаг 5. Подключите credentials в n8n

В n8n нужно создать **две** OAuth-credentials, использующих одни и те же Client ID + Client Secret, но с разными scopes:

### 5.1. Google Sheets OAuth2 API

1. В n8n → **Credentials** → **+ Add Credential** → **Google Sheets OAuth2 API**.
2. Вставьте Client ID и Client Secret из Google Cloud.
3. Scopes (по умолчанию n8n запрашивает корректные): `https://www.googleapis.com/auth/spreadsheets`.
4. Нажмите **«Sign in with Google»** — откроется окно Google, выберите аккаунт (тот, что добавили в Test Users), подтвердите доступ.
5. Если всё ок — увидите **«Connected»**.

### 5.2. Google Drive OAuth2 API

То же самое, но тип credential — **Google Drive OAuth2 API**. Scopes: `https://www.googleapis.com/auth/drive`. Авторизуемся под тем же аккаунтом.

## Возможные ошибки

| Симптом | Причина | Решение |
|---|---|---|
| `redirect_uri_mismatch` | URL в Google Cloud не совпадает с n8n | Проверьте URL в Authorized redirect URIs до символа |
| `Access blocked: This app's request is invalid` | OAuth Consent Screen не настроен или вы не добавлены в Test users | Settings → OAuth consent screen → Test users |
| Все настроил, но нода в workflow возвращает 403 | Credential подключен под одним аккаунтом, а тестируете под другим | Перезайдите в credential под нужным аккаунтом |
| `invalid_grant` через неделю-две после настройки | В Testing-режиме токен живёт 7 дней | Просто переподключите credential — это нормальное поведение Testing-режима. Для постоянной работы — пройдите Verification |

## Безопасность

- **Client Secret** — это секрет, не публикуйте в репозитории. Хранится только в n8n credentials, не в `.env`.
- В Testing-режиме до 100 пользователей — этого хватает на «бот для друзей».
- Каждая создаваемая таблица — в **вашем** Drive, расшарена пользователю как Editor. Пользователь может удалить шаринг со своей стороны (тогда вы потеряете доступ записывать новые строки) — рассмотрите эту edge case при реальной эксплуатации.

---

Дальше: [docs/05-telegram-bot.md](05-telegram-bot.md).
