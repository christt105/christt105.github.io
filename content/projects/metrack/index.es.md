---
showTranslations: false
title: "metrack"
image: cover.webp
banner: banner.webp
description: "Tracker de películas, series, videojuegos y libros: una web en Cloudflare con un conector en casa que se sincroniza con Jellyfin y Steam, avisa de los estrenos y publica tu biblioteca."
tags: ["Media Tracker", "Self-hosted", "Cloudflare", "Jellyfin", "Tracking", "TypeScript", "Vue"]
filters: ["tool", "docker", "web"]
repo: "christt105/metrack"
githubDownload: false
page: "https://metrack.hakulino.dpdns.org/u/christt105/"
weight: 20
categories:
  - Media Tracker
---

`metrack` es un tracker de películas, series, videojuegos y libros, sucesor del [Media Tracker](/es/projects/mediatracker/). Es una web instalable en el móvil donde apuntas lo que ves, juegas o lees, con su estado, fechas, nota y reseña, y una página pública por usuario que lo enseña al momento. Es de código abierto con licencia MIT y funciona en Cloudflare (un Worker con D1 y R2) o autoalojado en un solo contenedor de Docker con SQLite.

Características principales:

- **Series por temporada y por episodio**: cada temporada tiene su estado, fechas, nota, reseña y revisionados, con el registro de cada episodio y una pestaña *Siguiente* para marcar lo visto en dos toques.
- **Sincronización con Jellyfin**: un conector en casa lee el historial de Jellystat y marca lo visto con su fecha, emparejando episodios por id de TMDB y TheTVDB aunque cada proveedor numere las temporadas a su manera.
- **Metadatos de varias fuentes**: TMDB, TheTVDB, IGDB, Steam, SteamGridDB, Open Library, Hardcover y AnimeFillerList, con un selector de portadas y banners agrupado por proveedor e idioma.
- **Steam**: importa la biblioteca, los logros con su fecha y las horas de juego.
- **Notificaciones Web Push**: estrenos de lo que sigues, fechas de estreno anunciadas o cambiadas, títulos pendientes de reseña y avisos de mantenimiento.
- **Web pública**: biblioteca con filtros, fichas con reseña, estadísticas, generador de collages, resumen del año compartible como imagen y feed RSS.
- **Multiusuario por invitación** con inicio de sesión de Google, tokens de API, exportación en ZIP y copias de seguridad diarias.

![La biblioteca de metrack](./preview.webp)
