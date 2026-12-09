---
title: "En busca del registro multimedia definitivo: metrack"
description: "He vuelto a reescribir mi Media Tracker, esta vez como un servicio propio: metrack. Una web en Cloudflare con un conector en casa que se sincroniza con Jellyfin y Steam, avisa de los estrenos y publica todo lo que veo, juego y leo."
date: 2026-12-07
image: cover.jpg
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
Hola de nuevo. Sí, otra vez el Media Tracker. Ya van cinco posts de la serie "En busca del registro multimedia definitivo" y en cada uno he dicho que ese era el último. Esto es un proyecto nuevo en el que voy a seguir trabajando durante mucho tiempo (esta vez de verdad, os lo prometo). Se llama **metrack**.

{{< github-repo-card owner="christt105" repo="metrack" >}}

## De dónde venimos

Para quien llegue nuevo, un resumen rápido del camino:

- **2022, Twitter y [TvTime](https://www.tvtime.com).** Un hilo de Twitter con lo que iba acabando y TvTime para llevar los episodios. Funcionaba, pero los tuits no se pueden editar, buscar algo era imposible y los datos no eran míos.
- **[Stash](https://stash.games/) y [Backloggd](https://backloggd.com/)** para los videojuegos, que TvTime no cubría. Backloggd prometía una API que nunca llegó.
- **2024, [Notion](https://www.notion.com).** Mi primera base de datos propia, con web publicada y el [Media Cover Recap](/es/projects/mediacoverrecap/) para hacer collages. Sencillo, poco personalizable, añadir algo era un rollo y los datos seguían sin ser míos de verdad. Lo conté en [Los orígenes](../media-tracker-origins).
- **2026, [Obsidian](../media-tracker-obsidian) y [Hugo](../media-tracker-hugo).** Cada película, serie o juego como una nota en Markdown, scripts para buscar en TMDB e IGDB, y un cron en el mini PC que cada mañana convertía las notas en una web estática.
- **Junio de 2026, [el plugin y el tema](../media-tracker-plugin).** Los scripts pasaron a ser un plugin de Obsidian de verdad y el tema de Hugo se separó para que cualquiera pudiera montarse el suyo.

Y ahí lo dejé. Funcionaba y me gustaba. Entonces, qué problema tenía?

## Por qué dejar Obsidian

Obsidian va muy bien, y lo sigo usando para todo lo demás. Pero para el Media Tracker se le empezaban a ver las costuras.

La gota que colmó el vaso fue Lupin. Salió una temporada nueva y me enteré algo tarde. No es un drama, pero me hizo pensar en todo lo que tenía montado alrededor de las notas: [Simkl](https://simkl.com/) para que Jellyfin marcara lo que veía, Obsidian para apuntarlo a mano, Syncthing para llevar las notas al mini PC, un script de Python para convertirlas, git para guardarlas, GitHub Actions para publicarlas y un cron a las 9:00 para que todo eso pasara una vez al día. Seis herramientas pegadas con cinta para una sola cosa: apuntar que he visto o jugado algo.

Además, al investigar lo de Lupin descubrí que la temporada que acababa de salir era la 3 para TMDB y la 4 para Jellyfin. Mis notas usaban una numeración y mi servidor otra, y no había forma de cruzarlas sin hacerlo a mano. Era algo incómodo, muy flexible, pero incómodo.

Lo que quería era un **servicio único**: un sitio que sea la fuente de la verdad, que se sincronice solo con lo que veo en mi [Jellyfin](https://jellyfin.org/) y lo que juego en Steam, que me avise de los estrenos y que publique una web con todo lo que he visto, jugado y leído. Sin notas intermedias, sin crons diarios y sin depender de que Syncthing haya sincronizado a tiempo.

## Qué es metrack

metrack es un tracker de **películas, series, videojuegos y libros**. Es una web (instalable en el móvil como una app) donde añades lo que ves, juegas o lees, le pones estado, fechas, nota y reseña, y una página pública que lo enseña a quien tú quieras.

![Biblioteca de metrack](library.jpg)

Cuando lo empecé, a finales de octubre, era un servicio para mí solo, corriendo en el mini PC con SQLite y sin login, accesible únicamente desde mi red. Importé las 305 entradas que tenía en Obsidian y en un par de días ya lo estaba usando. A mediados de noviembre lo moví a Cloudflare y lo abrí a otras personas.

## La arquitectura: una web en la nube y un conector en casa

metrack tiene dos partes.

**La web, en Cloudflare.** Un [Worker](https://developers.cloudflare.com/workers/) sirve la aplicación, la API y las páginas públicas. Los datos están en [D1](https://developers.cloudflare.com/d1/), que es SQLite gestionado por Cloudflare, y las imágenes en [R2](https://developers.cloudflare.com/r2/). Todo en el plan gratuito. La ventaja es enorme: la web está disponible siempre, aunque mi mini PC esté apagado, y no tengo que abrir ningún puerto de casa a internet.

**El conector, en mi mini PC.** Es la misma imagen de Docker de metrack arrancada en otro modo. No tiene base de datos propia: habla con la nube mediante un token y se encarga de todo lo que el Worker no puede hacer.

La primera razón es obvia: mi Jellyfin no está expuesto a internet, así que Cloudflare no puede llegar a él. Pero hay más, y tienen que ver con que soy pobre diferente é. Un Worker gratuito tiene muy poco tiempo de CPU por petición, solo puede hacer 50 peticiones externas por invocación y no puede ejecutar librerías nativas (por ejemplo, para convertir imágenes). Así que el conector se ocupa de:

- **Sincronizar Jellyfin.** Recibe un webhook cada vez que veo algo, lee el historial de reproducciones de [Jellystat](https://github.com/CyferShepard/Jellystat), calcula qué ha cambiado y lo sube.
- **Los avisos de estrenos.** Pregunta a TMDB por lo que sigo y le pide a la nube que mande la notificación.
- **La copia de seguridad diaria.** D1 solo guarda siete días de historial y no se puede descargar, así que cada día el conector exporta la base de datos y las imágenes nuevas a mi disco duro.
- **Mantenimiento pesado.** Borrar imágenes que ya no usa nadie, generar versiones más pequeñas de las portadas para que la web cargue rápido y vaciar las colas de trabajo que el Worker va haciendo a pequeños pasos.
- **Vigilar la cuota.** Cada 15 minutos mira el consumo de la cuenta de Cloudflare y me avisa si algo se acerca al límite gratuito.

Me gustaría que todo viviera en el Worker y que el mini PC solo hiciera falta para Jellyfin, pero con la cuenta gratuita no es posible. De momento el conector hace ese trabajo, y si algún día me compensa pagar el plan de pago, parte de esto podrá subir a la nube.

Un detalle del que estoy contento: la nube también vigila al conector. Si pasan 13 horas sin que el conector dé señales de vida, me llega una notificación avisando de que probablemente el servidor de casa se ha caído. Esto realmente debería hacerlo global para todo mi servidor, pero de momento lo tengo así.

## Qué hace

### Películas, series, juegos y libros

Para añadir algo buscas por nombre y eliges el resultado. metrack trae la sinopsis, los géneros, el reparto, la portada, el banner y el resto de datos, y los guarda. Las fuentes son:

- **[TMDB](https://www.themoviedb.org/)** para películas y series.
- **[TheTVDB](https://www.thetvdb.com/)** para tener más portadas y banners de series y películas donde elegir.
- **[IGDB](https://www.igdb.com/)** para videojuegos, y **[Steam](https://store.steampowered.com/)** y **[SteamGridDB](https://www.steamgriddb.com/)** para su arte.
- **[Open Library](https://openlibrary.org/)** y **[Hardcover](https://hardcover.app/)** para libros.
- **[AnimeFillerList](https://www.animefillerlist.com/)** para saber qué episodios de un anime son relleno.

Y si algo no existe en ninguna base de datos, como los fangames que alguna vez he jugado, se puede añadir a mano.

![Buscando un título nuevo en TMDB](add-title.jpg)

Las imágenes se guardan en metrack y no dependen de que el proveedor las siga teniendo, así evito que Nintendo haga de las suyas tumbando alguna imagen en steamgriddb. Para cambiar una portada o un banner hay un selector con todas las opciones, agrupadas por proveedor e idioma, muy cómodo.

### Series por temporada y por episodio

Esto era lo que peor resolvía en Obsidian, donde tenía que actualizar la nota de la serie y la de la temporada a la vez. En metrack la unidad es la temporada: cada una tiene su estado, sus fechas, su nota, su reseña y sus revisionados. Y dentro de cada temporada se lleva la cuenta episodio a episodio, con la fecha en la que viste cada uno.

![Una temporada con su reseña](season.jpg)

Hay una pestaña **Siguiente** pensada para el día a día: acabas de ver un episodio, abres la app y lo marcas como visto en dos toques, sin buscar la serie ni la temporada.

![La pestaña Siguiente](next.jpg)

Y para los animes eternos hay un botón de **saltar el relleno** que marca como saltados los episodios de relleno.

### Sincronización con Jellyfin

Si lo veo en mi Jellyfin, no tengo que apuntar nada. El conector se entera, empareja cada episodio con el de metrack y lo marca como visto con su fecha. Una temporada pasa a "Viendo" con el primer episodio y a "Acabada" con el último. Nunca toca la nota ni la reseña, eso sigue siendo cosa mía.

Por eso, cuando la sincronización acaba una película o una temporada, no la publica tal cual: se queda **por reseñar** y me llega una notificación. Al tocarla me abre directamente el campo de la reseña, y si no tengo nada que decir, la propia notificación tiene un botón para publicarla sin reseña. Si lo marco como acabado a mano, el recordatorio llega un par de horas después.

Hay un caso que me costó más de lo esperado: cuando veo algo con mi pareja. Normalmente lo vemos en mi cuenta pero hay veces, que por llevarme un poco la contraria, lo pone en su cuenta. Cuando la acabamos, en mi cuenta lo marco como visto a mano en Jellyfin. El problema es que Jellystat solo registra reproducciones reales, así que en mi cuenta ese episodio no tiene ninguna fecha, solo un "visto". Para eso el conector tiene **cuentas acompañantes**: le digo qué cuentas de Jellyfin suelen ver cosas conmigo y, cuando encuentra algo que he marcado como visto sin reproducirlo, busca si alguna de ellas lo vio entero en los siete días anteriores. Si es así, usa ese día como mi fecha. Si no lo encuentra, el episodio cuenta como visto sin fecha, igual que si lo marcara en metrack sin poner el día, y una película se queda como estaba, porque para darla por vista necesito saber cuándo. Y si tengo una reproducción propia, siempre manda la mía.

### Steam

Puedes conectar tu cuenta de Steam e importar tu biblioteca. metrack clasifica los juegos (los que ya tienes, los nuevos, los que no encuentra) y eliges cuáles añadir. Además guarda los logros de cada juego, con el día en que desbloqueaste cada uno, y las fechas y horas de juego que da Steam. Es justo la parte que más usa mi amigo, el loco de los platinos.

### Notificaciones

Puedes seguir una serie o una película y metrack te avisa con una notificación en el móvil o en el ordenador: el día antes del estreno, el día del estreno y cuando llega a una plataforma de streaming en España. La notificación lleva el póster y al tocarla te abre la ficha. Si TMDB anuncia una temporada nueva de una serie que sigues, se crea sola. Y con las películas también avisa cuando se anuncia la fecha de estreno, cuando cambia o cuando por fin hay fecha para España. También hay un calendario con los próximos estrenos de lo que sigues.

![Lo que sigo y los próximos estrenos](following.jpg)

![El calendario de estrenos](calendar.jpg)

Al principio las notificaciones iban por [ntfy](https://ntfy.sh/), que tengo montado en el servidor, pero eso solo servía para mí. Ahora son notificaciones Web Push estándar, así que cualquiera puede activarlas desde el navegador sin instalar nada más. A mí, como administrador, también me llegan por ahí los avisos de que algo ha fallado.

### La web pública

Cada usuario puede tener su página pública, que es la heredera de la web de Hugo: su biblioteca con filtros, una página por cada título con su reseña, estadísticas, el generador de collages, comentarios con [Giscus](https://giscus.app) (que quiero cambiar por unos propios) y un feed RSS. La diferencia es que ahora se actualiza al momento, no a la mañana siguiente. La mía está en [metrack.hakulino.dpdns.org/u/christt105](https://metrack.hakulino.dpdns.org/u/christt105/).

![Página pública](public.jpg)

![Ficha de una temporada en la página pública](public-item.jpg)

![Estadísticas de la página pública](public-stats.jpg)

### Y más cosas

- **Resumen del año**, al estilo de los "Wrapped": lo que más has visto, jugado y leído, tus mejores notas y el tiempo dedicado. Se puede compartir como imagen, en formato historia o publicación.
- **Vistas previas de enlaces**: si pasas el enlace de un título por WhatsApp o Telegram, sale con su portada, tu estado, tu nota y, en los juegos, los logros.
- **Tiempo dedicado** a cada cosa, calculado con la duración de los episodios y películas y las horas de Steam.
- **Español e inglés**, cada usuario elige el idioma de la app.
- **Funciona en el móvil** como una app instalada.
- **Tokens de API** para leer o modificar tu biblioteca desde otros programas.
- **Tus datos son tuyos**: desde los ajustes puedes descargar todo en un ZIP y borrar tu cuenta.

![Resumen del año en la página pública](public-wrapped.jpg)

![Biblioteca en el móvil](mobile-library.jpg) ![Siguiente en el móvil](mobile-next.jpg) ![Temporada en el móvil](mobile-season.jpg)

## Mejor que Obsidian

Haciendo balance, esto es lo que he ganado respecto al sistema anterior:

- **Una sola fuente de la verdad.** Antes los datos estaban en notas, en Simkl, en git y en la web generada. Ahora están en metrack y ya.
- **Al momento.** Cambio algo y la web pública ya lo enseña. Antes tenía que esperar al cron de las 9:00 del día siguiente, si es que no se había liado con los commits y daba error.
- **Automático.** Lo que veo en Jellyfin se apunta solo, episodio a episodio y con fecha. Antes lo apuntaba a mano al acabar cada temporada.
- **Las temporadas bien hechas**, sin notas duplicadas, todo en una base de datos homogénea.
- **Avisos de estrenos**, que con Obsidian no tenía.
- **Cómodo en el móvil.** Editar propiedades de una nota de Obsidian en el móvil es posible, pero no es agradable. Con metrack toda propiedad tiene su control específico.
- **Para más gente.** Lo que tenía en Obsidian solo me servía a mí. Para que alguien lo usara era una odisea.

Lo que he perdido es tener los datos en archivos de texto que puedo abrir con cualquier editor. Lo compenso con la copia diaria a mi disco duro y con la exportación en ZIP. Y para poder referenciar películas, series y videojuegos desde otras notas, la versión autoalojada ya escribe un espejo de solo lectura en Obsidian con las mismas notas que tenía antes; me falta que funcione también con la versión en la nube.

## TMDB y la guerra de las temporadas

TMDB es una buena base de datos gratuita de cine y series, pero tiene un problema que me ha dado más trabajo que cualquier otra cosa: **cada proveedor numera las temporadas a su manera**.

Por ejemplo. Para TMDB, Dan Da Dan es una sola temporada de 24 episodios; para TheTVDB, que es lo que se suele usar en Jellyfin, son dos temporadas de 12, que es como objetivamente es correcto. Y la nueva temporada de Lupin era la 3 para TMDB y la 4 para TheTVDB. Con el anime y las series partidas en "Parte 1" y "Parte 2" esto pasa constantemente. Si metrack usa la numeración de TMDB y Jellyfin la de TheTVDB, al sincronizar no hay forma de saber qué episodio es cuál.

Realmente el problema es la administración de TMDB porque mucha gente se queja del orden pero se niegan a cambiarlo. Pasa con casi todos los animes.

La solución tiene varias capas:

- **Grupos de episodios.** TMDB permite que la comunidad cree ordenaciones alternativas de una serie. En metrack puedes elegir para cada serie qué ordenación usar, y sus temporadas pasan a ser las de ese grupo. Así Dan Da Dan vuelve a tener dos temporadas.
- **Emparejar por identificadores, no por números.** Al sincronizar, cada episodio de Jellyfin se busca primero por su id de TMDB, luego por su id de TheTVDB (traducido a TMDB con su API), luego por la fecha de emisión y, solo como último recurso, por posición.
- **Avisar en vez de inventar.** Si un episodio no se puede emparejar, no se apunta en cualquier sitio: sale un aviso en la serie para que lo revise.
- **TheTVDB como segunda fuente de imágenes**, porque para muchas series tiene más pósters y banners que TMDB.

## Abierto, pero solo a mi círculo

Ya que lo tenía en la nube, lo abrí a otras personas. Pero no a cualquiera: **solo se entra con invitación**. Yo creo un enlace de invitación, se lo paso a quien quiera y esa persona inicia sesión con su **cuenta de Google**. Sin invitación, aunque tengas cuenta de Google, no entras.

![Pantalla de inicio de sesión](login.jpg)

Lo he hecho así por varios motivos. No quiero que se me llene la base de datos de gente que no conozco, y menos en un plan gratuito con cuotas diarias. Tampoco quiero hacerme responsable de los datos de desconocidos. Y sobre todo, quiero que lo prueben personas a las que pueda preguntar qué les falta. Cada usuario tiene su biblioteca, sus notas, sus reseñas y su página pública, y nadie ve lo de los demás. Lo único que se comparte es el catálogo: si dos personas añaden la misma película, hay una sola ficha de TMDB y cada uno tiene su entrada.

¿Cuánta gente lo usa? Unos cuantos amigos lo probaron, pero el único que lo usa de verdad, aparte de mí, es uno, el friki de los logros. Y solo para los videojuegos para no herir a otro amigo que hizo una aplicación similar, [CornPop](https://cornpop-app.web.app). Pero oye, gracias a él existe la importación de Steam con sus logros, así que ya ha valido la pena.

## Open source y autoalojable

metrack es **open source**, con licencia MIT, y el código está en [GitHub](https://github.com/christt105/metrack). Si quieres algo parecido, o simplemente prefieres tener tus datos en tu casa, lo puedes montar tú. Hay dos formas:

- **En tu servidor, sin Cloudflare.** Un solo contenedor de Docker con SQLite. Con un `docker compose up` lo tienes funcionando, con sus copias de seguridad programadas incluidas. No lo he probado muchísimo pero debería de funcionar igual.
- **En tu propia cuenta de Cloudflare**, como lo tengo yo: el Worker con D1 y R2, y el conector en casa si quieres sincronizar Jellyfin.

```sh
curl -O https://raw.githubusercontent.com/christt105/metrack/main/docker-compose.yml
DEV_LOGIN=true docker compose up -d
```

Toda la documentación está en el [repositorio](https://github.com/christt105/metrack/tree/main/docs), en inglés. Y si te resulta útil, en el repositorio tienes un enlace a [Ko-fi](https://ko-fi.com/christt105) por si quieres apoyar el desarrollo.

## Hecho con IA

Obviamente, que este proyecto sea una realidad, y en tan poco tiempo, ha sido gracias a la IA. Ya que ha venido para quedarse y nos ha jodido el precio de la RAM y de los discos duros, por lo menos vamos a aprovecharla.

Desde el primer commit, el 24 de octubre, van más de 760 commits, más de 230 Pull Requests y 66 versiones en unas seis semanas y media. Haciéndolo yo solo por las tardes, esto no habría pasado ni en un año.

El sistema es parecido al del [post del plugin](../media-tracker-plugin), pero con más gente en la cocina. [Claude](../one-month-with-claude) ha hecho la mayor parte: diseñar, programar, probar en local y desplegar. Más adelante metí a Codex para las tareas más acotadas, ya que me dieron un mes gratis de prueba: la tarea se quedaba bien descrita en Obsidian, Codex abría la Pull Request y Claude la revisaba antes de mergearla. Y prácticamente todo desde el móvil.

Mi papel ha sido el de cliente pesado: decidir qué quiero, probarlo en el móvil, quejarme de lo que no me gusta y decir que no a bastantes propuestas. El código no lo he escrito yo, pero las decisiones importantes sí son mías. De vez en cuando revisaba alguna PR, pero el ritmo al que se genera código es, literalmente, inhumano.

## Lo que queda

No está acabado, ni lo estará. Hay cosas que aún no hace y otras que quiero mejorar. Algunas de las próximas:

- **Comentarios propios** en la web pública, en lugar de Giscus.
- **El espejo en Obsidian** también para la versión en la nube.
- **Subir trabajo del conector al Worker**, si algún día me compensa el plan de pago.

La idea es ir añadiendo lo que necesitemos tanto yo como la gente que lo use. Si te ha gustado y quieres montarte el tuyo, dale una estrella al repositorio y cuéntame qué te parece en los comentarios.

Esta vez espero que sea la última solución a este problema.

¡Hasta la próxima!
