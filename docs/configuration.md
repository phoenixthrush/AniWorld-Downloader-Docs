# Configuration

AniWorld Downloader loads startup settings from `.env` and the process environment:

| System | Location |
| --- | --- |
| Linux and macOS | `~/.aniworld/.env` |
| Windows | `%USERPROFILE%\.aniworld\.env` |

These are the default locations; `ANIWORLD_INSTALL_FOLDER` can select another app directory. The file is created on first start. Use one `NAME=value` setting per line and restart the app after editing it.

```dotenv
ANIWORLD_LANGUAGE="German Dub"
ANIWORLD_PROVIDER=VOE
ANIWORLD_DOWNLOAD_PATH=Downloads
```

## What survives a restart

| Data | Storage | Persists? |
| --- | --- | --- |
| Most general settings changed in the Web UI | Running process | No; save their environment values |
| Startup settings | `.env` or deployment environment | Yes |
| Local AniWorld and SerienStream browser logins | Separate Chromium profiles in the app data directory | Yes, while the site session is valid |
| Users, API keys, custom paths, queue records, Auto-Sync exclusions | `aniworld.db` | Yes |
| Discord and webhook settings saved in the Web UI | `.env` | Yes |
| Cached episode source tags | `episode-sources.db` | Yes, rebuilt on demand |
| Custom CSS and shader | `custom.css`, `custom.frag` | Yes |

**Settings → Administration → Export settings** exports the configurable Web UI settings as an `.env` file. Keep other startup settings when merging the export into your configuration. The export includes the webhook method and body. It omits the webhook URL and headers, Discord token, AniWorld and SerienStream account cookies, OIDC client secret, and administrator password.

AniWorld settings use the `ANIWORLD_` prefix. The MangaFire format setting is `ANIWORLD_MANGAFIRE_FORMAT`; the `.env` loader maps a saved `MANGAFIRE_FORMAT` value to that setting when the prefixed key is absent. OS and dependency variables such as `PATH`, `DISPLAY`, `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, `APPDATA`, `LOCALAPPDATA`, `PLAYWRIGHT_BROWSERS_PATH`, `PLAYWRIGHT_NODEJS_PATH`, `SSL_CERT_FILE`, `REQUESTS_CA_BUNDLE`, `CURL_CA_BUNDLE`, and `WERKZEUG_RUN_MAIN` keep the names required by those systems. They are not AniWorld settings.

At startup the app rewrites `.env` in UTF-8 from its bundled template, retaining existing values for template keys and the three CA variables. Other keys and custom comments are removed. Set dependency variables such as `PLAYWRIGHT_BROWSERS_PATH` in the process or container environment instead of relying on the app `.env` to retain them.

Certificate bundle paths can be set in the process environment or the app `.env`. The process environment wins for the same variable, and the three CA variables survive `.env` template updates. At startup, each explicit CA path expands a leading `~`; ordinary relative paths stay relative to the working directory. The first nonempty value in `REQUESTS_CA_BUNDLE`, `CURL_CA_BUNDLE`, then `SSL_CERT_FILE` order supplies the shared HTTP session's bundle and defaults for unset CA variables; otherwise certifi supplies the bundle. Different explicit bundle choices are preserved, so clients can intentionally use different trust settings. The app keeps the original `.env` values and expands paths in the running process. Setting only `SSL_CERT_FILE` also supplies the Requests/cURL defaults. These settings do not configure Chromium's trust store or guarantee that external tools such as FFmpeg, mpv, or Syncplay use that bundle.

Existing process environment variables override values loaded from `.env`. CLI options override the corresponding settings for that invocation. `--output` and `--episode-file` expand `~`, including when the argument is quoted; relative CLI paths use the current working directory. All backend models expand `~` and resolve relative `ANIWORLD_DOWNLOAD_PATH` or Python `selected_path` values beneath your home directory. Surrounding whitespace is trimmed from `ANIWORLD_DOWNLOAD_PATH`; spaces in an explicit Python path are preserved. An unset or blank download setting defaults to `~/Downloads`. MangaFire's explicit Python file/folder arguments also expand `~` and remain direct destinations, with ordinary relative paths based on the working directory. Explicit paths passed to archive, Anime4K, HLS, `.env`, download-check and template-root helpers follow the same rule. Only a leading home shortcut expands; `~` inside a filename remains literal. Restart after editing startup configuration.

MangaFire single-page downloads inherit their chapter's selected root when no explicit folder is passed. Chapters, pages and archives use the manga title for the enclosing folder; see the [Python API](./python-api#mangafire-downloads) for chapter URLs and destination options.

Set `ANIWORLD_INSTALL_FOLDER` before launch to use another app data directory. Empty or whitespace-only values use the default app directory. Relative values are resolved against your home directory. On first relocation, the app can copy the old `.env`; it does not migrate the database or theme files. Move those separately with the app stopped if you want to retain them.

## External tool directories

AniWorld places AniSkip scripts and Anime4K configuration beneath the mpv configuration directory. Its default Chromium setup selects a separate browser cache:

| Files | Windows | macOS | Linux |
| --- | --- | --- | --- |
| mpv configuration | `%APPDATA%/mpv` | `$XDG_CONFIG_HOME/mpv`, default `~/.config/mpv` | `$XDG_CONFIG_HOME/mpv`, default `~/.config/mpv` |
| Chromium binaries | `%LOCALAPPDATA%/ms-playwright` | `~/Library/Caches/ms-playwright` | `$XDG_CACHE_HOME/ms-playwright`, default `~/.cache/ms-playwright` |

`APPDATA`, `LOCALAPPDATA`, `XDG_CONFIG_HOME`, and `XDG_CACHE_HOME` must contain absolute paths. Missing, blank, or relative values use the platform default. On Windows, the app-data fallbacks are `~/AppData/Roaming` and `~/AppData/Local`. A literal `~/...` is relative in these OS variables; use an absolute path or expand `$HOME` in the shell. When a nonempty `XDG_CONFIG_HOME` is invalid, AniWorld replaces it with the default in its running process so older mpv builds read the same directory. Explicit `PLAYWRIGHT_BROWSERS_PATH` and `PLAYWRIGHT_NODEJS_PATH` values are passed through to Patchright without home expansion; use absolute paths there, or keep `PLAYWRIGHT_BROWSERS_PATH=0` for its special package-local mode.

Use the same `PLAYWRIGHT_BROWSERS_PATH` and `PLAYWRIGHT_NODEJS_PATH` values when installing Chromium manually and running the app.

## Everyday settings

| Setting | Default | Purpose |
| --- | --- | --- |
| `ANIWORLD_DOWNLOAD_PATH` | `Downloads` | Download folder, relative to your home folder or absolute |
| `ANIWORLD_LANGUAGE` | `German Dub` | `German Dub`, `English Sub`, `German Sub`, or `English Dub` |
| `ANIWORLD_PROVIDER` | `VOE` | Preferred stream host |
| `ANIWORLD_PROVIDER_FALLBACK_ORDER` | `VOE,Vidmoly,Vidoza,Doodstream` | Hosts to try when the preferred one fails |
| `ANIWORLD_UI_LANGUAGE` | `en` | Web UI language: `en` or `de` |
| `ANIWORLD_LANG_SEPARATION` | `0` | Put Web UI queue downloads into language folders |
| `ANIWORLD_DISABLE_ENGLISH_SUB` | `0` | Hide English Sub choices and reject them in Web UI/API submissions |
| `ANIWORLD_SEASON_EPISODE_NUMBERS` | `0` | Use each season's episode index for new AniWorld and SerienStream filenames |
| `ANIWORLD_SHOW_ALL_LANGUAGES` | `0` | Offer every preset for the site instead of restricting choices to the first-episode probe |
| `ANIWORLD_MOVIE_FOLDER` | `1` | Put movie-oriented backend downloads in their own title folders |
| `ANIWORLD_VIDEO_CODEC` | `copy` | Copy streams, or encode using a supported software/hardware codec |
| `ANIWORLD_MANGAFIRE_FORMAT` | `jpg` | `jpg`, `cbz`, or `epub` (requires `aniworld[epub]`); see [manga usage](./usage#mangafire-downloads) |
| `ANIWORLD_NO_AUTO_INSTALL` | `0` | Disable automatic dependency downloads and installs, including promptless helper downloads and browser installation |
| `ANIWORLD_HLS_CONCURRENCY` | `8` | Parallel HLS segments, from `1` to `32` |
| `ANIWORLD_DEBUG_MODE` | `0` | Enable detailed logging |
| `ANIWORLD_NO_MENU` | `0` | Skip the CLI menu; supply URLs or an episode file |
| `ANIWORLD_MENU_DOWNLOAD_ONLY` | `0`, Docker image uses `1` | Hide Watch and Syncplay in the terminal menu, independently of the download folder |
| `ANIWORLD_ENABLE_LIBRARY` | `1` | Show the Web UI Library tab |

Boolean values use `1` for on and `0` for off.

The fallback order is a preference list, not a host allowlist. Recognized providers omitted from it are appended automatically, and only providers available for the episode and selected language are tried.

`ANIWORLD_NO_AUTO_INSTALL=1` skips portable release lookup and automatic dependency downloads and installs. Existing tools on `PATH` or in the dependency folder remain usable. Cached archives with a known download URL can still be unpacked locally, but 7z archives require an already installed unpacker. This is not a network-offline mode: normal site and media requests still use the network.

Language separation is applied through the Web UI queue path resolver, including Discord requests; direct CLI/Python downloads do not use that resolver. The English Sub restriction is not enforced by direct CLI/Python downloads, Discord requests, or Auto-Sync, and does not apply to the fixed-language HentaiTV/HentaiHaven backends.

## File names

The default naming template is:

```dotenv
ANIWORLD_NAMING_TEMPLATE="{title} ({year}) [imdbid-{imdbid}]/Season {season}/{title} S{season}E{episode}.mkv"
```

Available placeholders are `{title}`, `{year}`, `{imdbid}`, `{season}`, `{episode}`, `{resolution}`, and `{language}`. AniWorld, SerienStream, Hanime, MegaKino, Moflix, HentaiTV, AnimeIDHentai, and HentaiHaven can fill `{resolution}` from the finished file; it falls back to `unknown` when there is not exactly one video stream. Kinox, BurningSeries, FilmPalast, and Filmo use fixed filename patterns and do not apply the resolution placeholder. Use brace placeholders for portability. AniWorld and SerienStream also accept legacy placeholders such as `%title%` in filenames and folder names. They reuse files in a folder that still contains a literal placeholder only when its source tag matches the episode. The file extension controls the output container. The Web UI's MKV/MP4 setting changes that extension in the running naming template; persist the template to keep it across restarts.

By default, AniWorld and SerienStream fill `{episode}` from an explicit `[Episode N]` or `[JP Episode N]` marker in the English title. A title consisting of `Episode N` or `JP Episode N` is also accepted. A title without an unambiguous positive marker uses the episode's index within the season, regardless of the selected audio language. Season numbers come from the source, so One Piece season 2, episode 1 uses `S02E062` with the default template. AniWorld film URLs use their film index in season `00` through the episode naming template. Other backends use their own numbering. In the Python models, `season_episode_number` holds the seasonal index and `episode_number` supplies the Web UI episode label.

Existing downloads under either numbering scheme can be reused when the template, destination, language and extension still match. Reused files keep their names. Downloads store the source episode URL in a global container `comment` tag with the value `aniworld_episode_url=<episode URL>`. Detection uses that URL before the filename, keeps the two backends separate, and accepts SerienStream domain aliases. The app reads this metadata with `ffprobe` and caches successful probes across restarts. It probes changed files again and can keep working if the cache is unavailable.

When filenames overlap and a source tag cannot identify the episode, the download dialog can show a badge based on the seasonal index. Auto-Sync skips ambiguous episodes. If the preferred output path belongs to a different episode or the app cannot verify the existing file, the download reports a conflict and keeps the file. Verify which episode it contains, then restore its source URL metadata or move it aside before retrying. Changes to the naming template or destination can prevent an existing file from being reused.

`copy` avoids re-encoding. Software codec choices include `h264`, `h265`, and `av1`; hardware options include `h264_nvenc`, `hevc_nvenc`, `h264_amf`, `hevc_amf`, `av1_amf`, `h264_qsv`, `hevc_qsv`, and `av1_qsv`. These require a compatible FFmpeg build and, for hardware encoding, the corresponding device and drivers.

The codec setting applies to download paths that encode video through FFmpeg. Direct HTTP downloads copy the source media regardless of this preference. Remuxing into MP4 may fall back to H.264/AAC if stream copy fails because the source codecs are incompatible with that container.

Model-specific naming can differ, particularly for manga and movies. MegaKino and Moflix format all template path components, including percent placeholders, and sanitize metadata. Their series paths use padded seasons and three-digit episode numbers; MegaKino treats its flat episode list as season 01. Neither model supplies an IMDb ID, so an empty default IMDb tag is omitted. Movies omit the default season folder and episode marker and respect `ANIWORLD_MOVIE_FOLDER`. An existing file at the configured template path takes priority over a fallback file at a supported model-specific path with the requested extension. Reused files retain their names. Keep `SxxEyy` or longer episode markers and matching title folders for Library and Auto-Sync recognition. Root-level movies saved with `ANIWORLD_MOVIE_FOLDER=0` are not listed by the Library scanner. Use **Settings → path preview** or the Python model's path attributes to inspect the result before a large batch.

AniWorld, SerienStream and Hanime currently retain only the first two folder components and the final filename; additional intermediate folders are dropped. MegaKino, Moflix and the HentaiTV family preserve deeper folder layouts. Empty optional metadata is not cleaned consistently across all formatters. Keep template components relative and avoid `..`: some formatters do not enforce containment beneath the chosen download root.

Library and Auto-Sync expect title folders directly beneath each download root or language folder. An extra category folder such as `Anime/{title}/...` is not understood as another title level. The path preview is an AniWorld series example plus a fixed movie example; it does not validate every backend's output.

### Switching an existing library to seasonal numbering

For AniWorld and SerienStream, enable **Number episodes per season** under **Settings → Downloads**, or set `ANIWORLD_SEASON_EPISODE_NUMBERS=1` in `.env` or your deployment environment. This uses the seasonal index for new filenames.

If another episode already uses the seasonal filename, the downloader keeps the existing file and stops the new download. For example, season 2 episode 1 might already be saved as `S02E002` because its English title used `[Episode 2]`. After the switch, season 2 episode 2 also needs `S02E002`. If you confirm that the existing file contains episode 1 and `S02E001` is free, rename the file to `S02E001` and retry the download.

## Sources and playback

| Setting | Default | Purpose |
| --- | --- | --- |
| `ANIWORLD_RANDOM_ANIME` | `0` | Choose a random anime |
| `ANIWORLD_USE_STO_SEARCH` | `0` | Prefer SerienStream for interactive search |
| `ANIWORLD_ANISKIP` | `0` | Skip intros and outros when timing data exists |
| `ANIWORLD_KEEP_WATCHING` | `0` | CLI Watch/Syncplay: continue from an episode URL through the rest of its season |
| `ANIWORLD_ENABLE_HTV` | `0` | Show Hanime's (`hanime.tv`) Web UI tab |
| `ANIWORLD_ENABLE_HENTAITV` | `0` | Show HentaiTV's (`hentai.tv`) Web UI tab |
| `ANIWORLD_ENABLE_HENTAIHAVEN` | `0` | Show HentaiHaven's (`hentaihaven.xxx`) Web UI tab |
| `ANIWORLD_ENABLE_KINOX` | `0` | Enable Kinox support |
| `ANIWORLD_ENABLE_BURNINGSERIES` | `0` | Enable BurningSeries support |
| `ANIWORLD_KINOX_DOMAIN` | Empty, uses `kinox.to` | Override the Kinox hostname, without `https://` |
| `ANIWORLD_USE_IINA` | `1` | Use IINA for ordinary watching on macOS; use `0` for mpv. Syncplay always uses mpv |

Site toggles control Web UI visibility. See [Supported Sites](./supported-sites) for every toggle and disabled default. They are not a guarantee that a backend works, and do not remove it from the Python package.

## Syncplay

| Setting | Default | Purpose |
| --- | --- | --- |
| `ANIWORLD_SYNCPLAY_HOST` | Empty, uses `syncplay.pl:8998` | Server hostname and port |
| `ANIWORLD_SYNCPLAY_ROOM` | Empty | Join this room, or generate one from the episode filename |
| `ANIWORLD_SYNCPLAY_USERNAME` | Empty, uses your system username | Display name |
| `ANIWORLD_SYNCPLAY_PASSWORD` | Empty | Hash the episode filename with this value to derive a private room name; ignored when a room is specified |

The password changes the generated room name; it is not a Syncplay server authentication password. CLI Syncplay flags override these values for that invocation.

## Auto-Sync

```dotenv
ANIWORLD_ENABLE_AUTOSYNC=1
ANIWORLD_AUTOSYNC_MODE=interval
ANIWORLD_AUTOSYNC_INTERVAL=24h
ANIWORLD_AUTOSYNC_NEW_ONLY=0
```

For fixed times, use `ANIWORLD_AUTOSYNC_MODE=cron` and `ANIWORLD_AUTOSYNC_CRON="0 3 * * *"`. See [Auto-Sync](./automation#auto-sync) for how library matching, exclusions, and scheduling work.

## Web authentication

Local authentication can be enabled with `aniworld -w -wA`. To create the first administrator without opening the setup page:

```dotenv
ANIWORLD_WEB_ADMIN_USER=admin
ANIWORLD_WEB_ADMIN_PASS=change-this-password
```

Authentication modes can also be set through `ANIWORLD_WEB_AUTH`, `ANIWORLD_WEB_SSO`, and `ANIWORLD_WEB_FORCE_SSO`. For local accounts plus SSO, set both `ANIWORLD_WEB_AUTH=1` and `ANIWORLD_WEB_SSO=1`. SSO alone does not enable authentication; forced SSO enables both.

### OIDC single sign-on

Install `aniworld[sso]`, then use `aniworld -w -wA -wS` to offer SSO beside local accounts, or `aniworld -w -wFS` for SSO only. Register `https://aniworld.example.com/oidc/callback` as the redirect URI at your identity provider, replacing the origin with your public app URL.

```dotenv
ANIWORLD_WEB_BASE_URL=https://aniworld.example.com
ANIWORLD_OIDC_ISSUER_URL=https://login.example.com/realms/main
ANIWORLD_OIDC_CLIENT_ID=aniworld
ANIWORLD_OIDC_CLIENT_SECRET=secret
ANIWORLD_OIDC_DISPLAY_NAME=SSO
ANIWORLD_OIDC_ADMIN_SUBJECT=
```

`ANIWORLD_OIDC_ADMIN_SUBJECT` matches the identity provider's subject (`sub`) to promote an SSO user to administrator. The older `ANIWORLD_OIDC_ADMIN_USER` matches the display username. Currently either match grants admin access, even when both settings are supplied; leave the username setting empty when using a subject. If no admin exists, the first successful SSO login becomes admin even when a different subject is configured. Restrict access at the identity provider during initial setup.

Set the issuer, client ID, and client secret before enabling SSO-only login. Missing OIDC values can leave an environment-configured SSO-only instance without a working login method; the CLI force flag rejects missing values. A missing SSO dependency aborts startup when SSO is forced.

### HTTPS reverse proxy

Set `ANIWORLD_WEB_BASE_URL` to the external origin, for example `https://aniworld.example.com`, for redirects and secure session cookies. `ANIWORLD_WEB_TRUSTED_PROXY` accepts the address of the proxy directly connected to Waitress; it trusts one proxy hop for `X-Forwarded-For` and `X-Forwarded-Proto`. Without it, forwarded headers are not trusted. This matters for client-IP login throttling as well as HTTPS detection.

Use the actual proxy address and prevent direct public access to the backend. The current setting supports one hop, so account for that when deploying multiple proxies.

## Discord bot

The Web UI can run a Discord bot beside the server.

| Setting | Purpose |
| --- | --- |
| `ANIWORLD_DISCORD_BOT_ENABLED` | Enable the bot |
| `ANIWORLD_DISCORD_TOKEN` | Discord bot token |
| `ANIWORLD_DISCORD_OWNER_ID` | Owner account ID |
| `ANIWORLD_DISCORD_MODE` | `standard` requires owner approval; `advanced` queues directly |
| `ANIWORLD_DISCORD_REQUEST_ROLE_ID` | Role allowed to create requests |
| `ANIWORLD_DISCORD_GUILD_ID` | Guild used for command registration |
| `ANIWORLD_DISCORD_LANGUAGE` | Bot response language |
| `ANIWORLD_DISCORD_ANNOUNCE_CHANNEL_ID` | Channel for announcements |

The Settings page is the easiest place to configure these values and saves them to `.env`. See [Discord requests](./automation#discord-request-bot) for the workflow.

## Queue webhook

Save a webhook in **Settings → Integrations** or set `ANIWORLD_WEBHOOK_URL`, `ANIWORLD_WEBHOOK_METHOD`, `ANIWORLD_WEBHOOK_HEADERS`, and `ANIWORLD_WEBHOOK_BODY` in the startup environment. See [queue webhook setup](./automation#queue-webhook) for the settings, trigger, and an example.

## AniWorld and SerienStream account sessions

| Where you run the downloader | Sign-in options |
| --- | --- |
| Local CLI on a desktop | Use a site token or sign in through the downloader's Chromium window |
| Web UI queue, including Docker | Use a site token. With the token empty, the queue uses a temporary browser for guest verification |

Both sites work as a guest with their token empty and the local browser session disabled. The downloader opens verification when the site requires it.

### Account use and restrictions

::: warning Use account tokens at your own risk
Site-token support was introduced in v5.8.0. We don't know how the sites handle high-volume downloads from signed-in accounts. Your account may be restricted or banned.

If you're unsure, leave the token unset or skip downloading. If the site allows multiple accounts, you can use a separate account for the downloader.

Account restrictions and bans are handled by the site and fall outside this project's support.
:::

### Use a token from your browser

| Site | Setting |
| --- | --- |
| `aniworld.to` | `ANIWORLD_ANIWORLD_REMEMBER_TOKEN` |
| `serienstream.to` | `ANIWORLD_SERIENSTREAM_REMEMBER_TOKEN` |

1. Sign in to your account on `https://aniworld.to` or `https://serienstream.to` in your regular browser.
2. Open developer tools and select the site's cookie storage. In Chrome, use **Application → Storage → Cookies**. In Firefox, use **Storage → Cookies**. [Chrome DevTools guide](https://developer.chrome.com/docs/devtools/application/cookies), [Firefox Storage Inspector guide](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/cookies/).
3. Find the row named `remember_token` and copy just its **Value**. Paste it after `=` for the matching setting in your private `.env`. Each site takes its own cookie value. Leave the other setting empty if you only use one site.
4. Restart the local app after editing its `.env`. In Docker, put the setting in the host file loaded by `env_file` and recreate the container. See [Docker account setup](./docker#configure-the-service).

The app sends each value only to the matching site's HTTPS player endpoint. If the site accepts the session, the downloader can open the hoster without a site verification window. Other mirrors and hosters can still request verification. Treat the cookie value like a password. If the site stops accepting it, sign in again, update the value, then restart the app or recreate the container.

### Sign in through the local CLI

1. Leave the site's token empty and set `ANIWORLD_BROWSER_SESSION=1` in the local app's `.env`. Run the CLI from a desktop session so you can interact with Chromium.
2. Start the download. When the player needs a browser, the downloader opens the site's login page. It returns to the episode after you sign in and tries to select your provider and language.
3. Keep `ANIWORLD_BROWSER_SESSION=1` and leave the token empty on future runs. The downloader reuses the site's saved Chromium profile across app restarts while the session is valid. To end the saved session, sign out in that browser.

The profiles are `aniworld-browser-profile` and `serienstream-browser-profile` under the app data directory. This mode uses full Chromium in headed mode. The automatic installer and Docker image use `--no-shell`, which skips the separate headless shell. See [Chromium installation and display troubleshooting](./troubleshooting#browser-or-captcha-problems).

### When verification times out

With a site token empty, the warning names the `.env` setting you can use for that site. In the Web UI, the queue error also shows the hint. For a guest attempt, use the verification window in the local CLI or the CAPTCHA viewer on the running queue item in the Web UI.

## Captcha solving

The app opens Chromium and tries supported checkbox challenges, including Turnstile, hCaptcha and reCAPTCHA, plus ALTCHA verification. Image challenges need your input in the CLI browser window or the Web UI queue viewer.

On **AniWorld and SerienStream**, the downloader tries to select the requested language and provider, complete verification and click **Weiter** automatically. It only interacts with the player on the requested episode page. If a challenge still needs your input, complete it in the browser or queue viewer.

In the CLI, leave `ANIWORLD_CAPTCHA_VISIBLE=auto` so you can see any prompt. In the Web UI, open **Solve captcha** on the running queue item.

| Setting | Default | Purpose |
| --- | --- | --- |
| `ANIWORLD_CAPTCHA_VISIBLE` | `auto` | `auto` shows CLI verification windows and keeps Web UI and background helper windows off-screen. `1` shows the window. `0` starts it off-screen. Chromium remains headed in every mode. |
| `ANIWORLD_CAPTCHA_TIMEOUT` | Empty | Positive seconds to wait for verification. The defaults are 120 seconds for the AniWorld and SerienStream player, 90 for older SerienStream modals, 300 for CAPTCHA/Hanime, and 30 for Moflix. |
| `ANIWORLD_CAPTCHA_MANUAL` | `0` | `1` leaves checkbox clicks, ALTCHA verification and player selection on AniWorld and SerienStream to you. Use `ANIWORLD_CAPTCHA_VISIBLE=1` if you need to interact with a background helper window. |
| `ANIWORLD_CAPTCHA_DEBUG_LOG` | `0` | `1` logs browser console warnings/errors, page errors and failed requests to the app log. |

Set these values in the app's `.env`, or in the Docker service's environment, and restart the app or recreate the container after changing them.

For example, to solve widgets yourself in a visible window and allow ten minutes:

```dotenv
ANIWORLD_CAPTCHA_VISIBLE=1
ANIWORLD_CAPTCHA_MANUAL=1
ANIWORLD_CAPTCHA_TIMEOUT=600
```

For Web UI or Docker use, leave `ANIWORLD_CAPTCHA_VISIBLE=auto` and interact through the queue's CAPTCHA viewer. A visible window opens on the machine running AniWorld; it does not open on a remote Web UI user's desktop.

## uBlock Origin Lite

`ANIWORLD_UBLOCK=1` enables uBlock Origin Lite in the app's Patchright Chromium sessions for verification and supported browser player fallbacks. The default is `0`.

For a Python installation, run `aniworld --setup-ublock` once to prepare the extension in the app data directory. With the setting enabled, the app can also prepare it the first time a supported browser session needs it. The Docker image already includes the extension. `ANIWORLD_NO_AUTO_INSTALL=1` prevents fetching a missing copy. An existing copy remains usable. If loading the extension fails, Chromium can continue without it.
