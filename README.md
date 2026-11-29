# Чат с нейросетью (YandexGPT) + камера 📷

Одностраничный сайт: приятный тёмный интерфейс, встроенная камера
(кнопка «Сфотографировать» делает снимок с телефона/веб-камеры и
прикрепляет его к вопросу) и чат с нейросетью.

## Как это устроено

- `index.html` — весь сайт целиком (стили, разметка, скрипт). Никаких сборщиков не нужно.
- Ответы нейросети идут **не из браузера**: API-ключ нельзя держать в клиентском коде —
  его увидит любой, кто откроет вкладку. Поэтому браузер шлёт запрос в вашу
  **serverless-функцию** (Yandex Cloud Functions / GitHub Actions / любой хостинг),
  а уже функция с ключом обращается к YandexGPT.
- Пока галочка «отправлять в YandexGPT» выключена — сайт отвечает локальной
  заглушкой. Так интерфейс можно посмотреть сразу, без ключа.

## Запуск локально

1. Открой `index.html` в браузере (двойной клик по файлу — уже работает).
2. Разреши доступ к камере, сфотографируй вопрос, отправь.
3. Включи галочку YandexGPT — и подключи функцию по шагам ниже.

## Развернуть на GitHub Pages

1. Создай репозиторий (пустой или с этим `index.html`).
2. Settings → Pages → Build and deployment → Deploy from branch → `main` (или `master`), папка `/ (root)`.
3. Через минуту сайт будет на `https://<твой-ник>.github.io/<репозиторий>/`.

Камера на GitHub Pages работает только по **https** — так и есть на Pages,
локальный файл `file://` камеру в некоторых браузерах не даёт.

## Подключить YandexGPT (безопасно, ключ не в коде сайта)

### 1. Получить ключ и каталог
- Зарегистрируйся в Yandex Cloud, создай каталог (Folder ID).
- В консоли: `Сервисы → API-ключи → Создать ключ` (тип — для сервисного аккаунта или API-ключ).
- Модель: `gpt://<folder_id>/yandexgpt-5.1`, OpenAI-совместимый адрес:
  `https://llm.api.cloud.yandex.net/v1`.

### 2. Самая простая безопасная схема — GitHub Actions как прокси
(ключ лежит в секрете репозитория, в браузер не попадает)

Добавь секрет в репозиторий: Settings → Secrets and variables → Actions →
New repository secret → `YANDEX_API_KEY` (значение ключа) и `YANDEX_FOLDER_ID`.

Файл `.github/workflows/chat.yml` (пример, упрощённо):

```yaml
name: chat-proxy
on:
  workflow_dispatch:
    inputs:
      message:
        description: 'Сообщение пользователя'
        required: true

jobs:
  reply:
    runs-on: ubuntu-latest
    steps:
      - name: Call YandexGPT
        env:
          KEY: ${{ secrets.YANDEX_API_KEY }}
          FOLDER: ${{ secrets.YANDEX_FOLDER_ID }}
        run: |
          curl -s -X POST https://llm.api.cloud.yandex.net/v1/chat/completions             -H "Authorization: Api-Key $KEY"             -H "Content-Type: application/json"             -d '{"model":"gpt://'$FOLDER'/yandexgpt-5.1","messages":[{"role":"user","content":"'"${{ github.event.inputs.message }}"'"}],"temperature":0.7,"max_tokens":512}'
```

Для полноценного чата удобнее **Yandex Cloud Functions** (HTTP-функция на Node.js/Python):
она получает POST из браузера, читает ключ из переменной окружения функции
(её тоже задают в консоли, а не в коде) и возвращает ответ. В `index.html`
уже есть готовый вызов `fetch('https://YOUR_FUNCTION_URL/YANDEX_FUNCTION', ...)`.

### 3. Что подставить в index.html
Замени `https://YOUR_FUNCTION_URL/YANDEX_FUNCTION` на URL своей функции.
Функция должна принимать `{message, photo}` и возвращать `{reply}`.

## Про фото и нейросеть

YandexGPT по этому API **не принимает изображения** — только текст.
Поэтому снимок в демо-режиме остаётся в браузере (base64 никуда не уходит),
а в «боевом» режиме функция передаёт в модель только текст вопроса.
Если нужна именно нейросеть по картинкам (распознать текст/объекты на фото),
подключай к функции **Yandex Vision** (OCR) или **Yandex Translate** — это
отдельные сервисы Yandex Cloud, ключ хранится так же (в секрете/переменной
окружения функции, не в сайте).

## Ограничения

- HTTPS обязателен для камеры (GitHub Pages даёт его сам).
- Локальный файл `file://` — камера может не открыться; запускай через
  `python3 -m http.server 8000` и открой `http://localhost:8000`.
- API YandexGPT платный (есть гранты и бесплатный уровень для теста) —
  тарифы смотри в Yandex Cloud AI Studio.
