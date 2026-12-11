---
showTranslations: false
title: "metrack"
image: cover.webp
banner: banner.webp
description: "Tracker de pel·lícules, sèries, videojocs i llibres: una web a Cloudflare amb un connector a casa que se sincronitza amb Jellyfin i Steam, avisa de les estrenes i publica la teva biblioteca."
tags: ["Media Tracker", "Self-hosted", "Cloudflare", "Jellyfin", "Tracking", "TypeScript", "Vue"]
filters: ["tool", "docker", "web"]
repo: "christt105/metrack"
githubDownload: false
page: "https://metrack.hakulino.dpdns.org/u/christt105/"
weight: 20
categories:
  - Media Tracker
---

`metrack` és un tracker de pel·lícules, sèries, videojocs i llibres, successor del [Media Tracker](/ca/projects/mediatracker/). És una web instal·lable al mòbil on apuntes el que veus, jugues o llegeixes, amb el seu estat, dates, nota i ressenya, i una pàgina pública per usuari que ho ensenya al moment. És de codi obert amb llicència MIT i funciona a Cloudflare (un Worker amb D1 i R2) o autoallotjat en un sol contenidor de Docker amb SQLite.

Característiques principals:

- **Sèries per temporada i per episodi**: cada temporada té el seu estat, dates, nota, ressenya i revisionats, amb el registre de cada episodi i una pestanya *Següent* per marcar el que has vist en dos tocs.
- **Sincronització amb Jellyfin**: un connector a casa llegeix l'historial de Jellystat i marca el que has vist amb la seva data, aparellant episodis per id de TMDB i TheTVDB encara que cada proveïdor numeri les temporades a la seva manera.
- **Metadades de diverses fonts**: TMDB, TheTVDB, IGDB, Steam, SteamGridDB, Open Library, Hardcover i AnimeFillerList, amb un selector de portades i bàners agrupat per proveïdor i idioma.
- **Steam**: importa la biblioteca, els assoliments amb la seva data i les hores de joc.
- **Notificacions Web Push**: estrenes del que segueixes, dates d'estrena anunciades o canviades, títols pendents de ressenya i avisos de manteniment.
- **Web pública**: biblioteca amb filtres, fitxes amb ressenya, estadístiques, generador de collages, resum de l'any compartible com a imatge i feed RSS.
- **Multiusuari per invitació** amb inici de sessió de Google, tokens d'API, exportació en ZIP i còpies de seguretat diàries.

![La biblioteca de metrack](./preview.webp)
