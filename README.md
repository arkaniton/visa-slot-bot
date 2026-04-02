# visa-slot-bot

![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![aiogram](https://img.shields.io/badge/aiogram-3.x-blue.svg)
![Status](https://img.shields.io/badge/status-active-brightgreen.svg)

Telegram bot for monitoring Schengen visa appointment slots at VFS Global. Automatically polls the booking portal every 30–60 seconds, bypasses anti-bot protections using rotating proxies, and notifies users the moment a slot opens.

---

## Features

- **Real-time slot monitoring** — polls VFS Global every 30–60 seconds with randomised intervals to avoid detection
- **Anti-bot bypass** — rotates residential proxies, randomises User-Agent headers, and uses Playwright for full browser emulation
- **Multi-country support** — configurable for any Schengen country and VFS service centre
- **PostgreSQL queue** — stores found slots and delivery state; prevents duplicate notifications
- **User subscriptions** — users pick country, visa type, and preferred date range via inline keyboard
- **Admin panel** — broadcast messages, view stats, pause/resume monitoring
- **Fault tolerance** — automatic retry on network errors; dead proxy detection and removal

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Bot framework | [aiogram 3](https://docs.aiogram.dev/) |
| Browser automation | [Playwright](https://playwright.dev/python/) |
| Task scheduler | [APScheduler](https://apscheduler.readthedocs.io/) |
| Database | PostgreSQL + psycopg2 |
| Config | python-dotenv |
| Proxy rotation | Custom `ProxyPool` (see `core/proxy.py`) |

---

## Architecture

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

## Setup

### Prerequisites

- Python 3.11+
- PostgreSQL 14+
- A Telegram bot token from [@BotFather](https://t.me/BotFather)
- Residential proxies (HTTP/SOCKS5)

### Installation

```bash
git clone https://github.com/arkaniton/visa-slot-bot.git
cd visa-slot-bot

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
playwright install chromium
```

### Configuration

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

| Variable | Description |
|----------|-------------|
| `BOT_TOKEN` | Telegram bot token from BotFather |
| `DB_URL` | PostgreSQL connection string |
| `PROXY_LIST` | Comma-separated proxy URLs (`http://user:pass@host:port`) |

### Database

```bash
psql $DB_URL -f schema.sql
```

### Run

```bash
python main.py
```

---

## Environment Variables

See `.env.example` for all required and optional configuration options.

---

## License

MIT — see [LICENSE](LICENSE)
