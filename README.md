# CISIA Exam Date Tracker

A Python service that monitors CISIA calendar pages for newly available home-based TOLC and CEnT-S seats and sends Telegram notifications.

> **Status:** Public source with no verified live deployment. The tracker depends on CISIA page markup and Telegram credentials; validate it against current pages before relying on alerts.

## Monitored exams

The checked-in configuration targets the English calendar pages for:

- TOLC-I (Engineering)
- TOLC-E (Economics)
- CEnT-S (English)

Only rows identified as `@HOME` or `@CASA` are eligible for alerts.

## Capabilities

- Detects newly listed seats and transitions from unavailable to available
- Sends broadcast alerts to configured Telegram chat IDs
- Runs an interactive Telegram bot for exam, university, date-range, and duration filters
- Stores users, filters, expiration state, and alert cooldown history in SQLite
- Supports fuzzy university matching with word-boundary safeguards
- Exposes a lightweight health server for long-running hosts
- Supports one-shot checks for schedulers and a continuous Rome-time loop

## Requirements

- Python 3.11
- Network access to the configured CISIA pages and Telegram Bot API
- A Telegram bot token for notifications

Install the checked-in dependencies:

```sh
pip install -r requirements.txt
```

## Configuration

Create an environment file using `.env.example` as the starting point.

Required for broadcast alerts:

- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID` — accepts comma-separated chat IDs

Optional settings supported by the source include:

- `FILTER_BOT_TOKEN` — dedicated interactive-bot token; otherwise the broadcast token is reused
- `DEVELOPER_CHAT_ID` — destination for throttled error reports
- `DB_PATH` — SQLite file, default `subscriptions.db`
- `STATE_FILE` — scrape state file, default `state.json`
- `REQUEST_TIMEOUT`, `ERROR_THROTTLE_SECONDS`, and `ALERT_COOLDOWN_SECONDS`

Keep tokens out of commits and logs.

## Run

Continuous service:

```sh
python tracker.py
```

One check cycle:

```sh
python tracker.py --once
```

Send a test notification:

```sh
python tracker.py --test-notify
```

Other supported flags are `--test-error` and `--reset-state`. The continuous loop checks every minute from 06:00 through 22:00 in `Europe/Rome` and sleeps outside that window.

## Test

```sh
python -m unittest discover -s . -p "test_*.py"
```

The repository includes focused tests for scraping and state transitions, Telegram-bot behavior, matching, dispatch, and SQLite persistence.

## Deployment options in the repository

- `Dockerfile` runs `python tracker.py` on Python 3.11.
- `Procfile` declares `worker: python tracker.py`.
- `.github/workflows/tracker.yml` runs `python tracker.py --once` on a UTC schedule and by manual dispatch.

A scheduler must preserve or deliberately replace `state.json`; otherwise repeated one-shot runs cannot reliably distinguish new availability from prior observations. A long-running deployment must persist the SQLite database if personalized filters should survive restarts.

## Operational limits

Scraping is inherently coupled to third-party HTML. Review the target site's usage policies, use a reasonable interval, and monitor parsing failures. Alerts are advisory; confirm availability directly with CISIA before making plans.
