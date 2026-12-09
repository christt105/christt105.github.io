---
title: "In search of the ultimate media tracker: metrack"
description: "I rewrote my Media Tracker once again, this time as a service of my own: metrack. A web app on Cloudflare with a connector at home that syncs with Jellyfin and Steam, alerts me about releases and publishes everything I watch, play and read."
date: 2026-12-07
image: cover-en.jpg
keywords:
  - metrack
  - Media Tracker
  - Cloudflare Workers
  - Jellyfin
  - Steam
  - TMDB
  - TheTVDB
  - IGDB
  - Self-hosted
  - Open source
readingTime: true
comments: true
draft: true
categories:
  - Media Tracker
tags:
  - Media Tracker
  - Self-hosted
  - Cloudflare
  - Jellyfin
  - Tracking
---
Hello again. Yes, the Media Tracker again. This is the fifth post in the "In search of the ultimate media tracker" series, and in every one of them I said it was the last. This is a new project I'm going to keep working on for a long time (for real this time, I promise). It's called **metrack**.

{{< github-repo-card owner="christt105" repo="metrack" >}}

## Where we come from

For newcomers, a quick summary of the journey:

- **2022, Twitter and [TvTime](https://www.tvtime.com).** A Twitter thread with whatever I finished and TvTime to keep track of episodes. It worked, but tweets can't be edited, finding anything was impossible and the data wasn't mine.
- **[Stash](https://stash.games/) and [Backloggd](https://backloggd.com/)** for video games, which TvTime didn't cover. Backloggd promised an API that never came.
- **2024, [Notion](https://www.notion.com).** My first database of my own, with a published website and [Media Cover Recap](/projects/mediacoverrecap/) to make collages. Simple, not very customizable, adding anything was a chore and the data still wasn't really mine. I told that story in [The origins](../media-tracker-origins).
- **2026, [Obsidian](../media-tracker-obsidian) and [Hugo](../media-tracker-hugo).** Every movie, series or game as a Markdown note, scripts to search TMDB and IGDB, and a cron on the mini PC that turned the notes into a static website every morning.
- **June 2026, [the plugin and the theme](../media-tracker-plugin).** The scripts became a proper Obsidian plugin and the Hugo theme was split out so anyone could set up their own.

And there I left it. It worked and I liked it. So what was the problem?

## Why leave Obsidian

Obsidian works great, and I still use it for everything else. But for the Media Tracker the seams were starting to show.

The last straw was Lupin. A new season came out and I found out a bit late. It's no big deal, but it made me think about everything I had built around the notes: [Simkl](https://simkl.com/) so Jellyfin would mark what I watched, Obsidian to write it down by hand, Syncthing to carry the notes to the mini PC, a Python script to convert them, git to store them, GitHub Actions to publish them and a cron at 9:00 so all of that happened once a day. Six tools taped together for one single thing: writing down that I've watched or played something.

On top of that, while looking into the Lupin thing I found out that the season that had just come out was season 3 for TMDB and season 4 for Jellyfin. My notes used one numbering and my server another, and there was no way to match them other than by hand. It was awkward: very flexible, but awkward.

What I wanted was a **single service**: one place that is the source of truth, that syncs on its own with what I watch on my [Jellyfin](https://jellyfin.org/) and what I play on Steam, that alerts me about releases and that publishes a website with everything I've watched, played and read. No notes in between, no daily crons and no depending on Syncthing having synced in time.

## What metrack is

metrack is a tracker for **movies, series, video games and books**. It's a web app (installable on your phone like an app) where you add what you watch, play or read, set its status, dates, rating and review, plus a public page that shows it to whoever you want.

![metrack library](library-en.jpg)

When I started it, at the end of October, it was a service just for me, running on the mini PC with SQLite and no login, reachable only from my network. I imported the 305 entries I had in Obsidian and within a couple of days I was already using it. In mid-November I moved it to Cloudflare and opened it up to other people.

## The architecture: a web app in the cloud and a connector at home

metrack has two parts.

**The web app, on Cloudflare.** A [Worker](https://developers.cloudflare.com/workers/) serves the application, the API and the public pages. The data lives in [D1](https://developers.cloudflare.com/d1/), which is SQLite managed by Cloudflare, and the images in [R2](https://developers.cloudflare.com/r2/). All on the free plan. The advantage is huge: the website is always available, even if my mini PC is off, and I don't have to open any port at home to the internet.

**The connector, on my mini PC.** It's the same metrack Docker image started in another mode. It has no database of its own: it talks to the cloud with a token and takes care of everything the Worker can't do.

The first reason is obvious: my Jellyfin isn't exposed to the internet, so Cloudflare can't reach it. But there's more, and it has to do with me being cheap (sorry, I mean frugal). A free Worker gets very little CPU time per request, can only make 50 external requests per invocation and can't run native libraries (to convert images, for example). So the connector takes care of:

- **Syncing Jellyfin.** It gets a webhook every time I watch something, reads the playback history from [Jellystat](https://github.com/CyferShepard/Jellystat), works out what has changed and uploads it.
- **Release alerts.** It asks TMDB about what I follow and asks the cloud to send the notification.
- **The daily backup.** D1 only keeps seven days of history and can't be downloaded, so every day the connector exports the database and the new images to my hard drive.
- **Heavy maintenance.** Deleting images nobody uses anymore, generating smaller versions of the covers so the website loads fast, and draining the work queues the Worker processes in small steps.
- **Watching the quota.** Every 15 minutes it checks the usage of the Cloudflare account and warns me if something is getting close to the free limit.

I'd like everything to live in the Worker and only need the mini PC for Jellyfin, but with the free account it isn't possible. For now the connector does that work, and if someday paying for the paid plan is worth it, part of this can move to the cloud.

One detail I'm happy with: the cloud also keeps an eye on the connector. If 13 hours go by without the connector showing any sign of life, I get a notification warning me that the home server has probably gone down. I should really do this globally for my whole server, but for now this is how it is.

## What it does

### Movies, series, games and books

To add something you search by name and pick the result. metrack brings the synopsis, the genres, the cast, the cover, the banner and the rest of the data, and stores them. The sources are:

- **[TMDB](https://www.themoviedb.org/)** for movies and series.
- **[TheTVDB](https://www.thetvdb.com/)** to have more covers and banners for series and movies to choose from.
- **[IGDB](https://www.igdb.com/)** for video games, and **[Steam](https://store.steampowered.com/)** and **[SteamGridDB](https://www.steamgriddb.com/)** for their art.
- **[Open Library](https://openlibrary.org/)** and **[Hardcover](https://hardcover.app/)** for books.
- **[AnimeFillerList](https://www.animefillerlist.com/)** to know which episodes of an anime are filler.

And if something doesn't exist in any database, like the fangames I've played now and then, it can be added by hand.

![Searching for a new title on TMDB](add-title-en.jpg)

Images are stored in metrack and don't depend on the provider still having them, so Nintendo can't pull one of its moves by taking down some image on SteamGridDB. To change a cover or a banner there's a picker with all the options, grouped by provider and language, which is really handy.

### Series by season and by episode

This was what Obsidian handled worst, where I had to update the series note and the season note at the same time. In metrack the unit is the season: each one has its status, its dates, its rating, its review and its rewatches. And within each season it keeps count episode by episode, with the date you watched each one.

![A season with its review](season-en.jpg)

There's an **Up next** tab meant for day-to-day use: you've just watched an episode, you open the app and mark it as watched in two taps, without looking for the series or the season.

![The Up next tab](next-en.jpg)

And for never-ending anime there's a **skip the filler** button that marks the filler episodes as skipped.

### Jellyfin sync

If I watch it on my Jellyfin, I don't have to write anything down. The connector finds out, matches each episode with the one in metrack and marks it as watched with its date. A season moves to "Watching" with the first episode and to "Completed" with the last one. It never touches the rating or the review, that's still my job.

That's why, when the sync finishes a movie or a season, it doesn't publish it as is: it stays **pending review** and I get a notification. Tapping it takes me straight to the review field, and if I have nothing to say, the notification itself has a button to publish it without a review. If I mark it as completed by hand, the reminder arrives a couple of hours later.

There's one case that took more work than expected: when I watch something with my partner. We usually watch it on my account, but sometimes, just to be a little contrary, my partner puts it on their own. When we finish it, I mark it as watched by hand on my account in Jellyfin. The problem is that Jellystat only records real playbacks, so on my account that episode has no date at all, just a "watched". For that the connector has **companion accounts**: I tell it which Jellyfin accounts usually watch things with me and, when it finds something I marked as watched without playing it, it checks whether one of them watched it in full during the previous seven days. If so, it uses that day as my date. If it doesn't find one, the episode counts as watched with no date, just like marking it in metrack without setting the day, and a movie stays as it was, because to count it as watched I need to know when. And if I have a playback of my own, mine always wins.

### Steam

You can connect your Steam account and import your library. metrack sorts the games (the ones you already have, the new ones, the ones it can't find) and you choose which to add. It also stores each game's achievements, with the day you unlocked each one, and the play dates and hours Steam provides. That's exactly the part my friend, the platinum trophy maniac, uses the most.

### Notifications

You can follow a series or a movie and metrack alerts you with a notification on your phone or computer: the day before the release, on release day and when it arrives on a streaming platform in Spain. The notification shows the poster and tapping it opens the title page. If TMDB announces a new season of a series you follow, it's created automatically. For movies it also lets you know when the release date is announced, when it changes or when there's finally a date for Spain. There's also a calendar with the upcoming releases of what you follow.

![What I follow and upcoming releases](following-en.jpg)

![The release calendar](calendar-en.jpg)

At first notifications went through [ntfy](https://ntfy.sh/), which I have running on the server, but that only worked for me. Now they're standard Web Push notifications, so anyone can turn them on from the browser without installing anything else. As the admin, I also get the warnings when something has failed that way.

### The public website

Every user can have their public page, which is the heir of the Hugo website: their library with filters, a page for each title with its review, stats, the collage generator, comments with [Giscus](https://giscus.app) (which I want to replace with my own) and an RSS feed. The difference is that it now updates instantly, not the next morning. Mine is at [metrack.hakulino.dpdns.org/u/christt105](https://metrack.hakulino.dpdns.org/u/christt105/).

![Public page](public-en.jpg)

![A season's page on the public website](public-item-en.jpg)

![Stats on the public page](public-stats-en.jpg)

### And more

- **Year in review**, in the style of "Wrapped": what you watched, played and read the most, your best ratings and the time spent. It can be shared as an image, in story or post format.
- **Link previews**: if you send a title's link over WhatsApp or Telegram, it shows up with its cover, your status, your rating and, for games, the achievements.
- **Time spent** on each thing, calculated from the length of episodes and movies and the Steam hours.
- **Spanish and English**, each user picks the app's language.
- **Works on your phone** as an installed app.
- **API tokens** to read or modify your library from other programs.
- **Your data is yours**: from the settings you can download everything in a ZIP and delete your account.

![Year in review on the public page](public-wrapped-en.jpg)

![Library on a phone](mobile-library-en.jpg) ![Up next on a phone](mobile-next-en.jpg) ![Season on a phone](mobile-season-en.jpg)

## Better than Obsidian

Taking stock, this is what I've gained compared to the previous system:

- **A single source of truth.** Before, the data was in notes, in Simkl, in git and in the generated website. Now it's in metrack and that's it.
- **Instant.** I change something and the public website already shows it. Before I had to wait for the 9:00 cron the next day, assuming it hadn't tangled itself up with the commits and failed.
- **Automatic.** What I watch on Jellyfin gets logged on its own, episode by episode and with its date. Before I wrote it down by hand after finishing each season.
- **Seasons done right**, no duplicate notes, everything in one consistent database.
- **Release alerts**, which I didn't have with Obsidian.
- **Comfortable on the phone.** Editing the properties of an Obsidian note on the phone is possible, but not pleasant. With metrack every property has its own dedicated control.
- **For more people.** What I had in Obsidian only worked for me. Getting someone else to use it was an odyssey.

What I've lost is having the data in text files I can open with any editor. I make up for it with the daily copy to my hard drive and the ZIP export. And to be able to reference movies, series and video games from other notes, the self-hosted version already writes a read-only mirror into Obsidian with the same notes I had before; I still need to make it work with the cloud version too.

## TMDB and the season wars

TMDB is a good free movie and TV database, but it has a problem that has given me more work than anything else: **every provider numbers seasons its own way**.

For example: for TMDB, Dan Da Dan is a single season of 24 episodes; for TheTVDB, which is what Jellyfin usually uses, it's two seasons of 12, which is objectively correct. And the new season of Lupin was season 3 for TMDB and season 4 for TheTVDB. With anime and series split into "Part 1" and "Part 2" this happens all the time. If metrack uses TMDB's numbering and Jellyfin uses TheTVDB's, when syncing there's no way to know which episode is which.

The real problem is TMDB's moderation, because lots of people complain about the ordering but they refuse to change it. It happens with almost every anime.

The solution has several layers:

- **Episode groups.** TMDB lets the community create alternative orderings of a series. In metrack you can choose which ordering to use for each series, and its seasons become the ones of that group. That way Dan Da Dan has two seasons again.
- **Match by ids, not by numbers.** When syncing, each Jellyfin episode is looked up first by its TMDB id, then by its TheTVDB id (translated to TMDB through its API), then by air date and, only as a last resort, by position.
- **Warn instead of guessing.** If an episode can't be matched, it doesn't get logged just anywhere: a warning shows up on the series so I can check it.
- **TheTVDB as a second image source**, because for many series it has more posters and banners than TMDB.

## Open, but only to my circle

Since it was in the cloud, I opened it to other people. But not to just anyone: **you can only get in with an invitation**. I create an invitation link, pass it to whoever wants it and that person signs in with their **Google account**. Without an invitation, even with a Google account, you can't get in.

![Sign-in screen](login-en.jpg)

I did it this way for several reasons. I don't want my database filling up with people I don't know, least of all on a free plan with daily quotas. I also don't want to be responsible for strangers' data. And above all, I want it to be tried by people I can ask what they're missing. Each user has their library, their ratings, their reviews and their public page, and nobody sees anyone else's. The only shared thing is the catalog: if two people add the same movie, there's a single TMDB entry and each one has their own record.

How many people use it? A few friends tried it, but the only one who really uses it, apart from me, is one: the achievements geek. And only for video games, so as not to hurt another friend who made a similar app, [CornPop](https://cornpop-app.web.app). But hey, thanks to him the Steam import with its achievements exists, so it's already been worth it.

## Open source and self-hostable

metrack is **open source**, under the MIT license, and the code is on [GitHub](https://github.com/christt105/metrack). If you want something similar, or you just prefer to keep your data at home, you can set it up yourself. There are two ways:

- **On your server, without Cloudflare.** A single Docker container with SQLite. With a `docker compose up` you have it running, scheduled backups included. I haven't tested it that much, but it should work just the same.
- **On your own Cloudflare account**, like I have it: the Worker with D1 and R2, and the connector at home if you want to sync Jellyfin.

```sh
curl -O https://raw.githubusercontent.com/christt105/metrack/main/docker-compose.yml
DEV_LOGIN=true docker compose up -d
```

All the documentation is in the [repository](https://github.com/christt105/metrack/tree/main/docs). And if you find it useful, the repository has a [Ko-fi](https://ko-fi.com/christt105) link in case you want to support its development.

## Made with AI

Obviously, this project becoming a reality, and in so little time, is thanks to AI. Since it's here to stay and it has wrecked the price of RAM and hard drives for us, we might as well make the most of it.

Since the first commit, on October 24th, there have been more than 760 commits, more than 230 Pull Requests and 66 releases in about six and a half weeks. Doing it on my own in the evenings, this wouldn't have happened in a year.

The system is similar to the one in the [plugin post](../media-tracker-plugin), but with more cooks in the kitchen. [Claude](../one-month-with-claude) did most of it: designing, coding, testing locally and deploying. Later I brought in Codex for the more contained tasks, since they gave me a free month to try it: the task was well described in Obsidian, Codex opened the Pull Request and Claude reviewed it before merging it. And practically all of it from my phone.

My role has been that of the annoying client: deciding what I want, trying it on my phone, complaining about what I don't like and saying no to quite a few proposals. I didn't write the code, but the important decisions are mine. Every now and then I reviewed a PR, but the pace at which code gets generated is, literally, inhuman.

## What's left

It isn't finished, and it never will be. There are things it doesn't do yet and others I want to improve. Some of the next ones:

- **My own comments** on the public website, instead of Giscus.
- **The Obsidian mirror** for the cloud version too.
- **Moving work from the connector to the Worker**, if someday the paid plan is worth it.

The idea is to keep adding what both I and the people using it need. If you liked it and want to set up your own, give the repository a star and tell me what you think in the comments.

This time I hope it's the final solution to this problem.

See you next time!
