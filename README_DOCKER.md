# Xenevis Telegram Translator Bot — Docker deploy

This version is not tied to Railway/Railpack. It runs as a plain long-running Docker worker.

## Local Docker test

Create `.env` from `.env.example`, then run:

```bash
docker compose up --build
```

Or without compose:

```bash
docker build -t xenevis-translator-bot .
docker run --rm --env-file .env xenevis-translator-bot
```

## Required environment variables

```env
TELEGRAM_BOT_TOKEN=...
GOOGLE_SHEET_ID=...
GOOGLE_SERVICE_ACCOUNT_JSON={"type":"service_account",...}
GOOGLE_CLOUD_PROJECT=
GOOGLE_CLOUD_LOCATION=global
VERTEX_MODEL=gemini-2.5-flash
VERTEX_TIMEOUT_SECONDS=30
DELETE_TRANSLATIONS_AFTER_SECONDS=120
```

For local development you can also use:

```env
GOOGLE_SERVICE_ACCOUNT_FILE=service-account.json
```

Do not put `service-account.json` into a public repo or Docker image.

## Render

Create a new **Background Worker** and choose Docker. Use this repo/folder as the source and keep the default Dockerfile path:

```text
Dockerfile
```

Start command is already in Dockerfile:

```text
python main.py
```

Set all env vars in the Render dashboard.

## Fly.io

Install `flyctl`, then from this folder:

```bash
fly launch --no-deploy
fly secrets set TELEGRAM_BOT_TOKEN="..."
fly secrets set GOOGLE_SHEET_ID="..."
fly secrets set GOOGLE_SERVICE_ACCOUNT_JSON='{"type":"service_account",...}'
fly secrets set GOOGLE_CLOUD_LOCATION="global"
fly secrets set VERTEX_MODEL="gemini-2.5-flash"
fly secrets set VERTEX_TIMEOUT_SECONDS="30"
fly secrets set DELETE_TRANSLATIONS_AFTER_SECONDS="120"
fly deploy
```

If `fly.toml` app name is already taken, change:

```toml
app = "xenevis-translator-bot"
```

## Any VPS / Hetzner / DigitalOcean droplet

```bash
docker compose up -d --build
```

Then logs:

```bash
docker compose logs -f
```
