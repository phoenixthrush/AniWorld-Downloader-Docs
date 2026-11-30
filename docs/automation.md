# Automation and Integrations

Keep the Web UI server running to process scheduled checks, Discord requests, and queue webhooks.

## Auto-Sync

Auto-Sync checks **AniWorld's new-episode feed** for titles already present in your download library. It is not a general subscription service for every supported site, and you do not create a separate job for each series.

1. Download a series into a configured library location.
2. Enable Auto-Sync in Settings.
3. Choose an interval or fixed schedule.
4. Open Auto-Sync to inspect its status, exclusions, and run a manual check.

The library acts as the list of followed titles. When a feed entry matches a title on disk, the default behavior queues its missing episodes. Enable **only new episodes** if you want to keep deliberate gaps: that mode limits the work to episodes announced in the feed.

Exclude a series when you want to keep it in your library without having Auto-Sync update it. Exclusions are saved in the database and apply to the series URL across library locations. Matching relies on title folder names and `SxxEyy`/`SxxEyyy` episode markers. Custom naming without those markers can cause episodes already on disk to be queued again. With language separation enabled, the language folder determines the preset; otherwise detection probes one existing video file per title folder.

AniWorld episode detection accepts both English-title episode numbers and existing seasonal filenames, including numbers above 999. Supported title markers include `[Episode N]`, `[JP Episode N]` and standalone `Episode N` or `JP Episode N` titles. Both gap filling and **only new episodes** resolve the backend's numbering. The latter reads only the announced seasons. Each library and language copy is checked separately, using [source metadata and filenames](./configuration#file-names) to find completed video downloads. When an overlapping filename cannot be assigned to one episode, Auto-Sync reports the affected episodes as skipped and can still queue the other missing episodes.

Title folders must sit directly beneath a configured root or language folder. An extra category level such as `Anime/{title}/...` is not followed when matching feed entries. Auto-Sync and Discord submissions also bypass the Web UI's English Sub restriction; see [language settings](./configuration#everyday-settings) for its current scope.

Auto-Sync detects the languages of your existing files and checks availability for incoming episodes. If it cannot detect a language, or the new episodes are only available in another language, it skips the title instead of switching languages automatically.

Each matching library copy is handled separately. If an unseparated copy contains several presets, one is selected per run in this order: German Dub, German Sub, English Dub, English Sub. Feed language flags filter announced episodes; older gaps are queued without checking every episode's available streams first and can still fail during download.

### Interval schedule

```dotenv
ANIWORLD_ENABLE_AUTOSYNC=1
ANIWORLD_AUTOSYNC_MODE=interval
ANIWORLD_AUTOSYNC_INTERVAL=24h
ANIWORLD_AUTOSYNC_NEW_ONLY=0
```

Intervals accept values such as `6h`, `90m`, or `1h30m`. A bare number means hours; the minimum is five minutes. On an installation without a previous run, interval mode is due immediately. Later intervals are counted from the previous run's start time, which is saved in the database.

### Fixed schedule

```dotenv
ANIWORLD_ENABLE_AUTOSYNC=1
ANIWORLD_AUTOSYNC_MODE=cron
ANIWORLD_AUTOSYNC_CRON="0 3 * * *"
```

This example runs at 03:00 in the server's local timezone. Separate multiple cron expressions with semicolons, for example `0 3 * * *; 0 15 * * *`. Without a previous run, a fixed schedule waits for its next scheduled time. If a stored previous run makes the schedule overdue, it can run immediately. The settings editor also accepts supported phrases such as `every monday, friday at 10pm` and previews the resulting schedule. For Docker, check the container's timezone rather than assuming it matches the host.

Settings changed in the browser apply to the running process. Save the environment values to keep the feature and its schedule enabled after a restart. The scheduler may take up to five minutes to notice a changed setting.

## Discord request bot

Install the optional dependency for a Python installation:

```bash
python -m pip install "aniworld[discord]"
```

The Docker image includes it. Open **Settings → Integrations → Discord Request Bot**, enter its token and your Discord user ID, then enable and save it. Check the reported connection status.

Users can search for movies or series and select a result. In **standard** mode, requests go to the owner for approval. In **advanced** mode, selections are queued directly.

| Setting | Purpose |
| --- | --- |
| `ANIWORLD_DISCORD_BOT_ENABLED` | `1` enables the bot; default `0` |
| `ANIWORLD_DISCORD_TOKEN` | Bot token |
| `ANIWORLD_DISCORD_OWNER_ID` | Discord user ID for request approvals |
| `ANIWORLD_DISCORD_MODE` | `standard` or `advanced` |
| `ANIWORLD_DISCORD_REQUEST_ROLE_ID` | Restrict requests to a role; empty allows everyone |
| `ANIWORLD_DISCORD_GUILD_ID` | Register commands in one server for quicker availability; empty registers globally |
| `ANIWORLD_DISCORD_LANGUAGE` | Bot language: `en` or `de` |
| `ANIWORLD_DISCORD_ANNOUNCE_CHANNEL_ID` | Optional channel for completed-download announcements |

Unlike most Web UI settings, bot settings saved in the browser are written to `.env`. Preserve the app data directory in Docker. Explicit container environment values still take precedence at startup.

The bot needs to be added to your Discord server with application-command support and permissions for the interactions and channels you use. If approvals fail, check that the owner can receive its direct messages. Do not post the bot token in issues or logs.

## Queue webhook

Open **Settings → Integrations → Webhook** to send an HTTP request whenever the download queue becomes empty after at least one queue item has completed. A batch with some episode failures can still count as completed. Runs containing only failed or cancelled items leave the webhook idle.

1. Enter the target URL, choose a method, and add any headers or body the receiving service expects.
2. Choose **Save and send test** to save the configuration and send a real request immediately. For a library refresh endpoint, this starts a refresh.
3. Leave the URL empty and save to disable future deliveries.

| Setting | Default | Purpose |
| --- | --- | --- |
| `ANIWORLD_WEBHOOK_URL` | Empty | Target URL beginning with `http://` or `https://` |
| `ANIWORLD_WEBHOOK_METHOD` | `POST` | `POST`, `GET`, `PUT`, or `PATCH` |
| `ANIWORLD_WEBHOOK_HEADERS` | Empty | One line of `Name: value` pairs separated by `\|` |
| `ANIWORLD_WEBHOOK_BODY` | Empty | Optional one-line request body |

For example, to refresh a Jellyfin library, send a `POST` to `http://jellyfin:8096/Library/Refresh` with the header `Authorization: MediaBrowser Token="YOUR_API_KEY"` and an empty body. Use an address reachable from the app or its container.

A JSON object or array in the body defaults to `application/json`. Other nonempty bodies default to `text/plain; charset=utf-8`. Add a `Content-Type` header to override that choice. The URL, headers, and body must fit on one line each. The settings editor rejects `${` sequences because the app's `.env` loader expands variable references.

Saved webhook settings persist in the app's `.env`. The UI masks saved headers. Leave the placeholder as-is to keep them, or clear the field and save to remove them. Explicit process environment settings still take precedence at startup. Delivery uses a 10-second timeout and logs failures without changing queue results. An integration can also [send a test through the HTTP API](./http-api#test-the-queue-webhook).
