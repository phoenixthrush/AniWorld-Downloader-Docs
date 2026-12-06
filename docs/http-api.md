# HTTP API

The Web UI exposes JSON endpoints for search, title metadata, downloads, the queue, library, and settings. Use API keys for scripts and integrations. The routes are not versioned; check **Settings → API Keys → Endpoints and examples** against the app version you run.

For direct use inside Python, see the [Python API](./python-api).

The title/season/episode/provider endpoints and queued downloads normalize supported URL aliases before model construction. This includes SerienStream's `/serie/stream/SLUG` paths and Moflix browser links with title slugs; supported episode query parameters and fragments are preserved. See [accepted source URLs](./supported-sites#current-backend-coverage).

## Create and use a key

Open **Settings → API Keys**, create a key with the permissions your integration needs, and copy it when shown. The app stores a hash, so the original key cannot be retrieved later.

```bash
curl -H "X-API-Key: YOUR_API_KEY" http://localhost:8080/api/queue
```

`Authorization: Bearer YOUR_API_KEY` also works. Keys authenticate `/api/` requests; they do not provide a browser login. Enabling keys does not itself enable login protection for the whole instance: configure [authentication](./web-ui#local-accounts) too if other people can reach it.

| Scope | API value | Access |
| --- | --- | --- |
| Read | `read` | Non-admin read endpoints and search |
| Read and download | `write` | Also queue downloads, cancel, retry, and reorder |
| Full access | `admin` | Also settings, Auto-Sync administration, custom paths, and library deletion |

Even a full-access key cannot list, create, or revoke API keys. Manage keys through Settings. Send JSON request bodies with `Content-Type: application/json`.

## Search

```bash
curl -H "X-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword":"example","site":"aniworld"}' \
  http://localhost:8080/api/search
```

The response has a `results` list with title, URL, and poster information. Site keys include `aniworld`, `sto`, `megakino`, `moflix`, `filmo`, `filmpalast`, `mangafire`, `htv`, `hentaitv`, `hentaihaven`, `kinox`, and `burningseries`. An implemented backend does not guarantee a currently working source; check the [supported sites](./supported-sites).

Resolve relative `poster_url` values against the Web UI origin. Proxied posters require a public HTTP(S) image URL serving AVIF, GIF, JPEG, PNG, or WebP directly, up to 8 MiB. Treat a failed image request as a missing poster.

Genre browsing uses `GET /api/genres?site=SITE` to list `{name, slug}` entries and `GET /api/genre?site=SITE&slug=SLUG&page=1` to return `results` and `has_more`. Both default to `site=aniworld`. Supported site keys are `aniworld`, `sto`, `burningseries`, `megakino`, `kinox`, `filmpalast`, `filmo`, `htv`, `mangafire`, and `moflix`. Filmo and MangaFire use numeric genre IDs as their slugs.

```bash
curl -H "X-API-Key: YOUR_API_KEY" \
  "http://localhost:8080/api/genres?site=filmpalast"

curl -H "X-API-Key: YOUR_API_KEY" --get \
  --data-urlencode "site=filmpalast" \
  --data-urlencode "slug=action" \
  --data-urlencode "page=1" \
  http://localhost:8080/api/genre
```

Use a slug returned by the genre list. Each page contains up to 30 results. AniWorld follows the site's pages; other backends are sliced into pages within their available listing scope. Moflix requests at most 12 recommendations for a genre and does not paginate further. See [Genre Search](./genre-search) for those limits and additional Python filters.

HentaiTV and HentaiHaven support keyword search through `hentaitv` and `hentaihaven`, but are not in the genre registry. AnimeIDHentai is available through CLI/Python only. Unknown keyword-search site keys return an empty `results` list. Exceptions propagated by a search backend return `502` with an `error` message; a backend that handles its own failure by returning no hits can still produce an empty success response.

## Series metadata

`GET /api/series?url=SERIES_URL` returns the title, poster URL, description, genres, release year, and `imdb`. The `imdb` field contains an IMDb title ID such as `"tt3742982"`, or `null` when the source has no IMDb ID available.

## Episode metadata and numbering

`GET /api/episodes?url=SEASON_URL&series_url=SERIES_URL` returns an `episodes` list with each episode's `url`, `episode_number`, titles, `downloaded` flag and available languages.

For AniWorld and SerienStream, `episode_number` uses an explicit number from the English title when available, with the seasonal index as fallback. For example, One Piece season 2, episode 1 has `episode_number: 62`, while its URL ends in `/staffel-2/episode-1`. Season numbers retain the source's season index. Submit the returned episode URLs to `/api/download`; do not construct a URL from the displayed episode number.

The `downloaded` flag recognises current and seasonal filenames across configured library copies. Source episode metadata takes precedence over filename numbers. When an overlapping filename has no readable source tag, this flag can fall back to the seasonal index. A download still checks ownership before reusing the file. See [file naming and detection](./configuration#file-names).

AniWorld and SerienStream use the season listing's language flags when available. For missing flags, AniWorld reads the individual episode's provider data. SerienStream reuses the result of a single episode probe for rows without flags.

## Queue a download

Use actual URLs returned by the site's episode lookup. This example contains placeholders:

```bash
curl -H "X-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title":"Example","series_url":"SERIES_URL","episodes":["EPISODE_URL"],"language":"German Dub","provider":"VOE"}' \
  http://localhost:8080/api/download
```

The response contains `queue_id`. Completion is asynchronous. The request requires a nonempty `episodes` array and accepts an optional `custom_path_id` to select a configured download location. For MangaFire, use provider `MangaFire` and `mangafire_format` set to `jpg`, `cbz`, or `epub`; to limit pages within a chapter or volume, send an episode object such as `{"url":"CHAPTER_OR_VOLUME_URL","selected_pages":[1,2]}` in the `episodes` array. HentaiTV and HentaiHaven use language `English Sub` and providers `HentaiTV` and `HentaiHaven`, respectively. The worker can still report failures for individual URLs, languages, providers, or paths.

For Hanime, use language `Japanese` and provider `HanimeTV`; the global download defaults do not select these automatically.

For manga, `/api/seasons?url=TITLE_URL&mangafire_format=cbz` (or `epub`) lists available English volumes with chapter fallback; entries include `is_volume`. `/api/episodes?url=UNIT_URL&series_url=TITLE_URL` lists their pages. Queue the returned chapter or volume URL with optional 1-based `selected_pages`; explicit chapter URLs stay chapter downloads. EPUB requires the [optional extra](./quick-start#optional-features).

Chapter URLs returned by these lookups and equivalent URLs with an optional title slug resolve to the same chapter. A manga page's `downloaded` flag checks loose image files and does not inspect CBZ/EPUB archives.

## Read and filter the queue

Without parameters, `GET /api/queue` returns the full `items` list, including episode lists, plus `ffmpeg_progress`. Each item's `episodes` field is a JSON-encoded string. The `errors` field is also JSON-encoded when errors are present; decode these fields before inspecting their entries.

Supplying any of the following parameters switches to a paginated response:

| Parameter | Default | Meaning |
| --- | --- | --- |
| `limit` | `25` | Positive number of queue items per page; rows are capped at 200 |
| `offset` | `0` | Number of matching items to skip |
| `status` | All | `queued`, `running`, `completed`, `failed`, `cancelled`, `active`, or `finished` |
| `q` | Empty | Search queue titles |
| `sort` | `smart` | `smart`, `newest`, `oldest`, or `title` |

```bash
curl -H "X-API-Key: YOUR_API_KEY" \
  "http://localhost:8080/api/queue?status=failed&limit=25&offset=0&sort=newest"
```

Paged responses include `items`, `total`, `limit`, `offset`, `counts`, and `ffmpeg_progress`. The response reports the effective `limit` after the 200-item cap. Paged items omit `episodes`. Fetch the unpaged queue when you need those lists. `/api/queue/counts` returns counts without loading all items.

## Common endpoints

All paths below start with `/api`.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/search` | Search a site's catalogue |
| `GET` | `/series`, `/seasons`, `/episodes`, `/providers` | Read title and provider metadata |
| `POST` | `/download` | Add a download to the queue |
| `GET` | `/queue`, `/queue/counts` | Read queue state |
| `POST` | `/queue/{id}/cancel` | Request cancellation |
| `POST` | `/queue/{id}/force-cancel` | Request a force stop, including during [FFmpeg and parallel HLS downloads](./web-ui#everyday-workflow) |
| `POST` | `/queue/{id}/retry` | Retry a failed or cancelled item |
| `POST` | `/queue/{id}/move` | Reorder an item with a `direction` value |
| `DELETE` | `/queue/{id}` | Remove an eligible queue item |
| `DELETE` | `/queue/completed` | Clear all finished entries: completed, failed, and cancelled |
| `GET` | `/library/locations`, `/library/titles`, `/library/title` | Browse downloaded video folders |
| `POST` | `/library/delete` | Delete a library title, season, or episode; full access required |
| `GET`, `PUT` | `/settings` | Read or change settings; full access required |
| `GET` | `/settings/env` | Export settings; full access required |
| `POST` | `/webhook/test` | Send the configured queue webhook immediately; full access required |
| `GET` | `/autosync/status` | Read Auto-Sync state; full access required |
| `POST` | `/autosync/run` | Start a sync cycle; full access required |

Use the in-app endpoint examples for required fields and additional routes. Library and Auto-Sync routes may return `404` when those features are disabled.

`GET /api/settings` returns `season_episode_numbers` as a boolean. Send `{"season_episode_numbers": true}` to `PUT /api/settings` to use seasonal indices in new AniWorld and SerienStream filenames. The change applies until the app restarts. To keep it, set `ANIWORLD_SEASON_EPISODE_NUMBERS=1` in `.env` or your deployment environment. See [seasonal numbering and existing libraries](./configuration#switching-an-existing-library-to-seasonal-numbering).

## Test the queue webhook

`GET /api/settings` returns a `webhook` object with `url`, `method`, `body`, `headers_set`, and `methods`. To update the configuration, send a `webhook` object containing the fields you want to change to `PUT /api/settings`. Writable fields are `url`, `method`, `headers`, and `body`. Omit `headers` to keep saved headers or send an empty string to clear them. See [queue webhook setup](./automation#queue-webhook) for the field syntax and persistence.

Send `POST /api/webhook/test` with a full-access key to deliver the configured request immediately:

```bash
curl -H "X-API-Key: YOUR_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{}' http://localhost:8080/api/webhook/test
```

Once the test handler runs, it returns HTTP `200` even if delivery fails. Check the JSON `ok` field. If the target responds, `status` contains its HTTP status as text and `body` contains up to 200 characters of its response. A configuration or connection failure gives you an `error` and may include `detail`.

## Handle errors

Check the HTTP status before reading a success payload. Common responses are `400` for invalid inputs, `401` for invalid or expired keys, and `403` for insufficient permissions. Some operations return `409` when work is already running. Error responses commonly contain an `error` string.

Nonempty JSON mutation bodies sent with the wrong content type return `415`. Some malformed download requests are accepted and fail later in the queue. Propagated search failures return `502`; backends that suppress their own errors can still return an empty success response.

Genre requests return `404` for unavailable genres, `502` for upstream HTTP/request failures or Moflix verification/JSON errors, and `400` for invalid site, slug, or nonnumeric page input. Pages below 1 are treated as page 1. Other uncaught failures can still return `500`. Search results are not cached. Browse/genre fetches that raise or return `None` are not cached; successful results, including empty lists, are cached for an hour.

Polling the queue is appropriate for download progress. A `completed` batch may still contain episode failures; inspect its errors. See [Web UI queue behavior](./web-ui#everyday-workflow) for cancellation and retry limits. Avoid blindly retrying download submissions: a request can have queued work even if your client lost the response.
