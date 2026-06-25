# visa-slot-bot

![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![aiogram](https://img.shields.io/badge/aiogram-3.x-blue.svg)
![Status](https://img.shields.io/badge/status-active-brightgreen.svg)

Telegram-бот для мониторинга свободных слотов записи на шенгенскую визу в VFS Global.
Автоматически опрашивает портал записи каждые 30–60 секунд, обходит анти-бот защиту через
ротацию прокси и уведомляет пользователя в момент появления слота.

---

## Возможности

- **Мониторинг слотов в реальном времени** — опрос VFS Global каждые 30–60 секунд со случайными интервалами, чтобы избежать детекта
- **Обход анти-бот защиты** — ротация резидентных прокси, рандомизация User-Agent и полная эмуляция браузера через Playwright
- **Поддержка нескольких стран** — настраивается под любую страну Шенгена и сервисный центр VFS
- **Очередь в PostgreSQL** — хранит найденные слоты и статус доставки; исключает повторные уведомления
- **Подписки пользователей** — выбор страны, типа визы и диапазона дат через inline-клавиатуру
- **Админ-панель** — рассылки, статистика, пауза/возобновление мониторинга
- **Отказоустойчивость** — автоматический повтор при сетевых ошибках; детект и удаление «мёртвых» прокси

---

## Стек

| Слой | Технология |
|-------|-----------|
| Bot framework | [aiogram 3](https://docs.aiogram.dev/) |
| Автоматизация браузера | [Playwright](https://playwright.dev/python/) |
| Планировщик задач | [APScheduler](https://apscheduler.readthedocs.io/) |
| База данных | PostgreSQL + psycopg2 |
| Конфигурация | python-dotenv |
| Ротация прокси | собственный `ProxyPool` (см. `core/proxy.py`) |

---

## Архитектура

```
┌─────────────────────────────────────────────────────┐
│                  Telegram Users                      │
└─────────────────────────┬───────────────────────────┘
                          │ Webhook / Long Polling
┌─────────────────────────▼───────────────────────────┐
│               aiogram 3 Bot Handler                  │
│  /start  /subscribe  /status  /unsubscribe  /admin   │
└─────────────────────────┬───────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────┐
│              APScheduler (AsyncIOScheduler)          │
│   IntervalTrigger: 30–60 s (randomised jitter)       │
└─────────────────────────┬───────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────┐
│           Playwright Scraper (async)                 │
│   BrowserContext per proxy → navigate → parse DOM    │
└────────────┬────────────────────────┬───────────────┘
             │ slots found            │ proxy rotated
┌────────────▼───────────┐  ┌────────▼───────────────┐
│   PostgreSQL            │  │   ProxyPool             │
│   - subscriptions       │  │   - health checks       │
│   - slot_queue          │  │   - weighted selection  │
│   - notifications_log   │  └────────────────────────┘
└────────────┬────────────┘
             │
┌────────────▼───────────┐
│   Notifier              │
│   sends Telegram alerts │
└────────────────────────┘
```

---

## Установка

### Требования

- Python 3.11+
- PostgreSQL 14+
- Токен Telegram-бота от [@BotFather](https://t.me/BotFather)
- Резидентные прокси (HTTP/SOCKS5)

### Установка зависимостей

```bash
git clone https://github.com/arkaniton/visa-slot-bot.git
cd visa-slot-bot

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
playwright install chromium
```

### Конфигурация

Скопируйте `.env.example` в `.env` и заполните значения:

```bash
cp .env.example .env
```

| Переменная | Описание |
|----------|-------------|
| `BOT_TOKEN` | токен Telegram-бота от BotFather |
| `DB_URL` | строка подключения к PostgreSQL |
| `PROXY_LIST` | список прокси через запятую (`http://user:pass@host:port`) |

### База данных

```bash
psql $DB_URL -f schema.sql
```

### Запуск

```bash
python main.py
```

---

## Переменные окружения

Все обязательные и опциональные параметры — в `.env.example`.

---

## Лицензия

MIT — см. [LICENSE](LICENSE)
