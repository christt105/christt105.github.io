---
showTranslations: false
title: "metrack"
image: cover.webp
banner: banner.webp
description: "Tracker for movies, series, video games and books: a web app on Cloudflare with a connector at home that syncs with Jellyfin and Steam, alerts you about releases and publishes your library."
tags: ["Media Tracker", "Self-hosted", "Cloudflare", "Jellyfin", "Tracking", "TypeScript", "Vue"]
filters: ["tool", "docker", "web"]
repo: "christt105/metrack"
githubDownload: false
page: "https://metrack.hakulino.dpdns.org/u/christt105/"
weight: 20
categories:
  - Media Tracker
---

`metrack` is a tracker for movies, series, video games and books, the successor of [Media Tracker](/projects/mediatracker/). It's a web app you can install on your phone to log what you watch, play or read, with its status, dates, rating and review, plus a public page per user that shows it instantly. It's open source under the MIT license and runs on Cloudflare (a Worker with D1 and R2) or self-hosted in a single Docker container with SQLite.

Key features:

- **Series by season and by episode**: each season has its own status, dates, rating, review and rewatches, with every episode logged and an *Up next* tab to mark what you watched in two taps.
- **Jellyfin sync**: a connector at home reads the Jellystat history and marks what you watched with its date, matching episodes by TMDB and TheTVDB ids even when each provider numbers seasons its own way.
- **Metadata from several sources**: TMDB, TheTVDB, IGDB, Steam, SteamGridDB, Open Library, Hardcover and AnimeFillerList, with a cover and banner picker grouped by provider and language.
- **Steam**: imports the library, the achievements with their unlock dates and the playtime.
- **Web Push notifications**: releases of what you follow, announced or changed release dates, titles pending review and maintenance warnings.
- **Public website**: library with filters, title pages with reviews, stats, a collage generator, a year in review you can share as an image and an RSS feed.
- **Invite-only multi-user** with Google sign-in, API tokens, ZIP export and daily backups.

![The metrack library](./preview-en.webp)
