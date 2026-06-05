# Fly.io deploy — Xenevis Telegram Translator Bot

This is a 24/7 Telegram polling worker. It does not expose HTTP.

## 1. Install and login

```bash
fly auth login
```

## 2. Pick an app name

Edit `fly.toml` and change:

```toml
app = "xenevis-translator-bot"
```

to a globally unique name, for example:

```toml
app = "xenevis-translator-bot-zenon-001"
```

Closest region for Poland in Fly's current public region list is usually `fra` (Frankfurt). You can also use `ams`.

## 3. Create app without deploying yet

```bash
fly apps create xenevis-translator-bot-zenon-001
```

Use the same name as in `fly.toml`.

## 4. Set secrets

Use secrets for private values:

```bash
fly secrets set TELEGRAM_BOT_TOKEN="..." \
  GOOGLE_SHEET_ID="..." \
  GOOGLE_SERVICE_ACCOUNT_JSON='{"type":"service_account",...}' \
  GOOGLE_CLOUD_PROJECT="..."
```

Non-secret defaults are already in `fly.toml`:

```toml
GOOGLE_CLOUD_LOCATION = "global"
VERTEX_MODEL = "gemini-2.5-flash"
VERTEX_TIMEOUT_SECONDS = "30"
DELETE_TRANSLATIONS_AFTER_SECONDS = "120"
```

## 5. Deploy

```bash
fly deploy
```

## 6. Check logs

```bash
fly logs
```

Expected startup:

```text
Starting Xenevis Telegram Translator Bot — Vertex AI + auto-delete...
Translator provider: vertex
Use: reply to a message with /tr
telegram.polling.started
```

## 7. Keep it 24/7

This config intentionally has no `[http_service]`, because this bot is not a web server.

It uses:

```toml
[[restart]]
  policy = "always"
```

so Fly attempts to restart the machine when it exits.
