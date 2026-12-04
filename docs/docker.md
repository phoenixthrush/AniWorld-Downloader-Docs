# Docker

The image runs the Web UI with FFmpeg, Patchright Chromium, Xvfb for browser challenges, and the optional EPUB (Pillow), SSO, and Discord dependencies included through `aniworld[all]`. It also bundles uBlock Origin Lite, which is off by default.

The terminal menu is also usable in the container. The image sets `ANIWORLD_MENU_DOWNLOAD_ONLY=1` to hide Watch and Syncplay there, regardless of the download folder. Save Location uses `ANIWORLD_DOWNLOAD_PATH`.

The image entrypoint runs the command through `tini` and `xvfb-run`, which starts a virtual display before the application. This also applies when overriding the container command. Keep that entrypoint when supplying a custom command that may need CAPTCHA handling.

## Start with Compose

Save [`docker-compose.yaml`](https://github.com/phoenixthrush/AniWorld-Downloader/blob/models/docker-compose.yaml) in a folder on your machine. Run these commands from that folder:

```bash
mkdir -p Downloads
docker compose up -d
```

Open `http://localhost:8080`. For a remote server, use its address instead of `localhost`.

Create `Downloads` first: on Linux, a directory created automatically by Docker may belong to root and be unwritable by the app's unprivileged user.

## Everyday commands

```bash
# Follow logs
docker compose logs -f

# Pull the latest image and recreate the container
docker compose pull
docker compose up -d

# Stop and remove the container, keeping its data
docker compose down
```

Do not add `-v` to `down` unless you intend to remove named volumes, including the app's configuration and database.

## Persistent data

| Container path | Supplied Compose storage | Contents |
| --- | --- | --- |
| `/app/Downloads` | `./Downloads` on the host | Downloaded media |
| `/home/aniworld/.aniworld` | `aniworld-data` named volume | `.env`, database, authentication data, and custom CSS/shader |
| `/ms-playwright` | Built into the image | Chromium browser installation |

Chromium and the extension ship with the image. The app data volume stores the optional episode source tag cache alongside the main database.

To change where downloads live on the host, change the left side of the download volume mapping. Keep `/app/Downloads` on the container side unless you also change `ANIWORLD_DOWNLOAD_PATH`. Additional custom paths need their own mounts and must use container paths in the Web UI.

Stop the service before making a consistent backup of its database and app data. Back up the download folder separately. Restoring the named volume preserves users, API keys, custom paths, queue records, Auto-Sync exclusions, and themes.

## Configure the service

The supplied Compose file keeps its environment overrides commented out. Uncomment `environment:` and the settings you want to override under `services.aniworld`:

```yaml
environment:
  ANIWORLD_LANGUAGE: "German Dub"
  ANIWORLD_PROVIDER: "VOE"
  ANIWORLD_WEB_AUTH: "1"
```

For seasonal filenames on AniWorld and SerienStream, add `ANIWORLD_SEASON_EPISODE_NUMBERS: "1"` to `environment`. Before enabling it for a library with existing files, see [switching an existing library to seasonal numbering](./configuration#switching-an-existing-library-to-seasonal-numbering).

Alternatively, save environment variables in a host file and add this under `services.aniworld`:

```yaml
env_file:
  - ./.env
```

`env_file` injects environment variables; it does not mount the file. Explicit `environment:` values take precedence over `env_file`, and process environment values take precedence over the app's own `.env`.

The Compose example lists `ANIWORLD_ANIWORLD_REMEMBER_TOKEN` and `ANIWORLD_SERIENSTREAM_REMEMBER_TOKEN` under **Browser and CAPTCHA**. For signed-in queue jobs, put the site's token in the private host file loaded by `env_file` and leave the matching line in `environment:` commented out. With the token empty, the Docker Web UI uses a temporary browser for guest verification. See [how to get the token and choose the matching setting](./configuration#use-a-token-from-your-browser).

After changing the Compose configuration or its environment file, run `docker compose up -d` to apply it. If the values do not refresh, recreate the service with `docker compose up -d --force-recreate`.

Most settings changed through the Web UI last only until the app process restarts. Keep those settings in your deployment configuration. Discord and [queue webhook](./automation#queue-webhook) settings saved through the UI are written to the app's `.env`. Leave those keys out of the Compose environment if you want the saved values to control startup.

### CAPTCHA interaction

Use the CAPTCHA action on the running queue item to open the browser screenshot and click the challenge. The container's virtual display handles Chromium; setting `ANIWORLD_CAPTCHA_VISIBLE=1` does not expose that display to your desktop.

For manual widget solving with a longer timeout and browser error logging, add these values to the service's `environment:` block:

```yaml
  ANIWORLD_CAPTCHA_MANUAL: "1"
  ANIWORLD_CAPTCHA_TIMEOUT: "600"
  ANIWORLD_CAPTCHA_DEBUG_LOG: "1"
```

Leave `ANIWORLD_CAPTCHA_VISIBLE` at `auto` for the normal Docker flow. See [CAPTCHA configuration](./configuration#captcha-solving) for all four controls and their defaults.

Set `ANIWORLD_UBLOCK: "1"` in the service's `environment:` block and recreate the container to enable the bundled [uBlock Origin Lite](./configuration#ublock-origin-lite) extension.

## Build locally

Clone the application repository and enter it:

```bash
git clone --branch models https://github.com/phoenixthrush/AniWorld-Downloader.git
cd AniWorld-Downloader
mkdir -p Downloads
```

Replace the Compose service's `image:` line with `build: .`, then run:

```bash
docker compose up -d --build
```

The build downloads dependencies and browser files. It can take longer than starting the published image.

## Remote access

The service listens on container port `8080`, which Compose publishes on the host. To restrict it to the host machine, use `127.0.0.1:8080:8080` as the port mapping.

For access from other users or networks, enable [authentication](./web-ui#local-accounts). For a public domain, use an HTTPS reverse proxy and set `ANIWORLD_WEB_BASE_URL` to the external address. Configure the [trusted proxy address](./configuration#https-reverse-proxy) when forwarding client IPs and HTTPS information. See [Configuration](./configuration) for OIDC settings and [Troubleshooting](./troubleshooting) for filesystem or captcha problems.
