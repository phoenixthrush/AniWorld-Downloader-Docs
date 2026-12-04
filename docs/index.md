---
layout: home

hero:
  name: "AniWorld Downloader"
  text: "Watch, download, and keep your library current."
  tagline: Use the Web UI, terminal menu, CLI, or Docker. Pick the one that fits your setup.
  image:
    src: /logo.png
    alt: AniWorld Downloader
  actions:
    - theme: brand
      text: Get Started
      link: /quick-start
    - theme: alt
      text: Open on GitHub
      link: https://github.com/phoenixthrush/AniWorld-Downloader
    - theme: alt
      text: Join Discord
      link: https://discord.gg/BfDvrKd8V5

features:
  - title: Web UI
    details: Search supported sites, choose episodes, manage the queue, and browse completed downloads.
  - title: Terminal and CLI
    details: Use the interactive menu or pass URLs directly for scripts and headless systems.
  - title: Automation
    details: Keep AniWorld series updated with Auto-Sync, accept Discord requests, or trigger a library scan when the queue finishes.
  - title: Flexible setup
    details: Install the recommended Python package or run the ready-made Docker image on a server or NAS.
---

## Where to begin

| I want to... | Go here |
| --- | --- |
| Install and run the app | [Get Started](./quick-start) |
| Use the browser interface | [Web UI](./web-ui) |
| Run commands or scripts | [Command Line](./usage) |
| Change paths, languages, providers, or auth | [Configuration](./configuration) |
| Run a server or NAS setup | [Docker](./docker) |
| Automate requests over HTTP | [HTTP API](./http-api) |
| Customize the interface | [Themes and Appearance](./theming) |
| Schedule updates, set up Discord, or send queue webhooks | [Automation and Integrations](./automation) |
| Check site support | [Supported Sites](./supported-sites) |
| Filter genres in Python | [Genre Search](./genre-search) |
| Run tests or contribute | [Contributing](./contributing) |
| Import AniWorld Downloader in Python | [Python API](./python-api) |
| Fix a problem | [Troubleshooting](./troubleshooting) |

::: info A quick note
These guides follow the application's `models` development branch. Features can differ from an older installed PyPI or standalone release; check `aniworld --version` and `aniworld --help` for your installation.

AniWorld Downloader is an independent project, unaffiliated with the supported sites and stream providers. Those services can change without an AniWorld Downloader update. See the [account-use notice](./configuration#account-use-and-restrictions) before using a site token.
:::
