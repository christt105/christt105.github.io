---
title: "A la recerca del registre multimèdia definitiu: metrack"
description: "He tornat a reescriure el meu Media Tracker, aquesta vegada com un servei propi: metrack. Una web a Cloudflare amb un connector a casa que se sincronitza amb Jellyfin i Steam, avisa de les estrenes i publica tot el que veig, jugo i llegeixo."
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
Hola de nou. Sí, una altra vegada el Media Tracker. Ja són cinc posts de la sèrie "A la recerca del registre multimèdia definitiu" i en cadascun he dit que aquell era l'últim. Això és un projecte nou en què seguiré treballant durant molt de temps (aquesta vegada de veritat, us ho prometo). Es diu **metrack**.

{{< github-repo-card owner="christt105" repo="metrack" >}}

## D'on venim

Per a qui arribi de nou, un resum ràpid del camí:

- **2022, Twitter i [TvTime](https://www.tvtime.com).** Un fil de Twitter amb el que anava acabant i TvTime per portar els episodis. Funcionava, però els tuits no es poden editar, buscar res era impossible i les dades no eren meves.
- **[Stash](https://stash.games/) i [Backloggd](https://backloggd.com/)** per als videojocs, que TvTime no cobria. Backloggd prometia una API que mai va arribar.
- **2024, [Notion](https://www.notion.com).** La meva primera base de dades pròpia, amb web publicada i el [Media Cover Recap](/ca/projects/mediacoverrecap/) per fer collages. Senzill, poc personalitzable, afegir qualsevol cosa era una llauna i les dades seguien sense ser meves de veritat. Ho vaig explicar a [Els orígens](../media-tracker-origins).
- **2026, [Obsidian](../media-tracker-obsidian) i [Hugo](../media-tracker-hugo).** Cada pel·lícula, sèrie o joc com una nota en Markdown, scripts per buscar a TMDB i IGDB, i un cron al mini PC que cada matí convertia les notes en una web estàtica.
- **Juny de 2026, [el plugin i el tema](../media-tracker-plugin).** Els scripts van passar a ser un plugin d'Obsidian de veritat i el tema d'Hugo es va separar perquè qualsevol pogués muntar-se el seu.

I aquí ho vaig deixar. Funcionava i m'agradava. Llavors, quin problema tenia?

## Per què deixar Obsidian

Obsidian va molt bé, i el segueixo fent servir per a tota la resta. Però per al Media Tracker se li començaven a veure les costures.

La gota que va fer vessar el got va ser Lupin. Va sortir una temporada nova i me'n vaig assabentar una mica tard. No és cap drama, però em va fer pensar en tot el que tenia muntat al voltant de les notes: [Simkl](https://simkl.com/) perquè Jellyfin marqués el que veia, Obsidian per apuntar-ho a mà, Syncthing per portar les notes al mini PC, un script de Python per convertir-les, git per guardar-les, GitHub Actions per publicar-les i un cron a les 9:00 perquè tot això passés un cop al dia. Sis eines enganxades amb cinta per a una sola cosa: apuntar que he vist o jugat alguna cosa.

A més, investigant el de Lupin vaig descobrir que la temporada que acabava de sortir era la 3 per a TMDB i la 4 per a Jellyfin. Les meves notes feien servir una numeració i el meu servidor una altra, i no hi havia manera de creuar-les sense fer-ho a mà. Era incòmode, molt flexible, però incòmode.

El que volia era un **servei únic**: un lloc que sigui la font de la veritat, que se sincronitzi sol amb el que veig al meu [Jellyfin](https://jellyfin.org/) i el que jugo a Steam, que m'avisi de les estrenes i que publiqui una web amb tot el que he vist, jugat i llegit. Sense notes intermèdies, sense crons diaris i sense dependre que Syncthing hagi sincronitzat a temps.

## Què és metrack

metrack és un tracker de **pel·lícules, sèries, videojocs i llibres**. És una web (instal·lable al mòbil com una app) on afegeixes el que veus, jugues o llegeixes, li poses estat, dates, nota i ressenya, i una pàgina pública que ho ensenya a qui tu vulguis.

![Biblioteca de metrack](library.jpg)

Quan el vaig començar, a finals d'octubre, era un servei només per a mi, funcionant al mini PC amb SQLite i sense login, accessible únicament des de la meva xarxa. Vaig importar les 305 entrades que tenia a Obsidian i en un parell de dies ja el feia servir. A mitjans de novembre el vaig moure a Cloudflare i el vaig obrir a altres persones.

## L'arquitectura: una web al núvol i un connector a casa

metrack té dues parts.

**La web, a Cloudflare.** Un [Worker](https://developers.cloudflare.com/workers/) serveix l'aplicació, l'API i les pàgines públiques. Les dades són a [D1](https://developers.cloudflare.com/d1/), que és SQLite gestionat per Cloudflare, i les imatges a [R2](https://developers.cloudflare.com/r2/). Tot amb el pla gratuït. L'avantatge és enorme: la web està disponible sempre, encara que el meu mini PC estigui apagat, i no he d'obrir cap port de casa a internet.

**El connector, al meu mini PC.** És la mateixa imatge de Docker de metrack arrencada en un altre mode. No té base de dades pròpia: parla amb el núvol mitjançant un token i s'encarrega de tot el que el Worker no pot fer.

La primera raó és òbvia: el meu Jellyfin no està exposat a internet, així que Cloudflare no hi pot arribar. Però n'hi ha més, i tenen a veure amb el fet que soc pobre, perdó, diferent. Un Worker gratuït té molt poc temps de CPU per petició, només pot fer 50 peticions externes per invocació i no pot executar llibreries natives (per exemple, per convertir imatges). Així que el connector s'ocupa de:

- **Sincronitzar Jellyfin.** Rep un webhook cada vegada que veig alguna cosa, llegeix l'historial de reproduccions de [Jellystat](https://github.com/CyferShepard/Jellystat), calcula què ha canviat i ho puja.
- **Els avisos d'estrenes.** Pregunta a TMDB pel que segueixo i demana al núvol que enviï la notificació.
- **La còpia de seguretat diària.** D1 només guarda set dies d'historial i no es pot descarregar, així que cada dia el connector exporta la base de dades i les imatges noves al meu disc dur.
- **Manteniment pesat.** Esborrar imatges que ja no fa servir ningú, generar versions més petites de les portades perquè la web carregui ràpid i buidar les cues de feina que el Worker va fent a petits passos.
- **Vigilar la quota.** Cada 15 minuts mira el consum del compte de Cloudflare i m'avisa si alguna cosa s'acosta al límit gratuït.

M'agradaria que tot visqués al Worker i que el mini PC només fes falta per a Jellyfin, però amb el compte gratuït no és possible. De moment el connector fa aquesta feina, i si algun dia em compensa pagar el pla de pagament, part d'això podrà pujar al núvol.

Un detall del qual estic content: el núvol també vigila el connector. Si passen 13 hores sense que el connector doni senyals de vida, m'arriba una notificació avisant que probablement el servidor de casa ha caigut. Això realment ho hauria de fer global per a tot el meu servidor, però de moment ho tinc així.

## Què fa

### Pel·lícules, sèries, jocs i llibres

Per afegir alguna cosa busques pel nom i tries el resultat. metrack porta la sinopsi, els gèneres, el repartiment, la portada, el bàner i la resta de dades, i els guarda. Les fonts són:

- **[TMDB](https://www.themoviedb.org/)** per a pel·lícules i sèries.
- **[TheTVDB](https://www.thetvdb.com/)** per tenir més portades i bàners de sèries i pel·lícules on triar.
- **[IGDB](https://www.igdb.com/)** per a videojocs, i **[Steam](https://store.steampowered.com/)** i **[SteamGridDB](https://www.steamgriddb.com/)** per al seu art.
- **[Open Library](https://openlibrary.org/)** i **[Hardcover](https://hardcover.app/)** per a llibres.
- **[AnimeFillerList](https://www.animefillerlist.com/)** per saber quins episodis d'un anime són de farciment.

I si alguna cosa no existeix a cap base de dades, com els fangames que alguna vegada he jugat, es pot afegir a mà.

![Buscant un títol nou a TMDB](add-title.jpg)

Les imatges es guarden a metrack i no depenen que el proveïdor les segueixi tenint, així evito que Nintendo faci de les seves tombant alguna imatge a SteamGridDB. Per canviar una portada o un bàner hi ha un selector amb totes les opcions, agrupades per proveïdor i idioma, molt còmode.

### Sèries per temporada i per episodi

Això era el que pitjor resolia a Obsidian, on havia d'actualitzar la nota de la sèrie i la de la temporada alhora. A metrack la unitat és la temporada: cadascuna té el seu estat, les seves dates, la seva nota, la seva ressenya i els seus revisionats. I dins de cada temporada es porta el compte episodi a episodi, amb la data en què vas veure cadascun.

![Una temporada amb la seva ressenya](season.jpg)

Hi ha una pestanya **Següent** pensada per al dia a dia: acabes de veure un episodi, obres l'app i el marques com a vist en dos tocs, sense buscar la sèrie ni la temporada.

![La pestanya Següent](next.jpg)

I per als animes eterns hi ha un botó de **saltar el farciment** que marca com a saltats els episodis de farciment.

### Sincronització amb Jellyfin

Si ho veig al meu Jellyfin, no he d'apuntar res. El connector se n'assabenta, aparella cada episodi amb el de metrack i el marca com a vist amb la seva data. Una temporada passa a "Veient" amb el primer episodi i a "Acabada" amb l'últim. Mai toca la nota ni la ressenya, això continua sent cosa meva.

Per això, quan la sincronització acaba una pel·lícula o una temporada, no la publica tal qual: es queda **per ressenyar** i m'arriba una notificació. En tocar-la m'obre directament el camp de la ressenya, i si no tinc res a dir, la mateixa notificació té un botó per publicar-la sense ressenya. Si la marco com a acabada a mà, el recordatori arriba un parell d'hores després.

Hi ha un cas que em va costar més del que esperava: quan veig alguna cosa amb la meva parella. Normalment ho veiem al meu compte però hi ha vegades que, per portar-me una mica la contrària, ho posa al seu compte. Quan l'acabem, al meu compte la marco com a vista a mà a Jellyfin. El problema és que Jellystat només registra reproduccions reals, així que al meu compte aquell episodi no té cap data, només un "vist". Per això el connector té **comptes acompanyants**: li dic quins comptes de Jellyfin solen veure coses amb mi i, quan troba alguna cosa que he marcat com a vista sense reproduir-la, busca si algun d'ells la va veure sencera en els set dies anteriors. Si és així, fa servir aquell dia com la meva data. Si no el troba, l'episodi compta com a vist sense data, igual que si el marqués a metrack sense posar el dia, i una pel·lícula es queda com estava, perquè per donar-la per vista necessito saber quan. I si tinc una reproducció pròpia, sempre mana la meva.

### Steam

Pots connectar el teu compte de Steam i importar la teva biblioteca. metrack classifica els jocs (els que ja tens, els nous, els que no troba) i tries quins afegir. A més guarda els assoliments de cada joc, amb el dia en què vas desbloquejar cadascun, i les dates i hores de joc que dona Steam. És just la part que més fa servir el meu amic, el boig dels platins.

### Notificacions

Pots seguir una sèrie o una pel·lícula i metrack t'avisa amb una notificació al mòbil o a l'ordinador: el dia abans de l'estrena, el dia de l'estrena i quan arriba a una plataforma de streaming a Espanya. La notificació porta el pòster i en tocar-la t'obre la fitxa. Si TMDB anuncia una temporada nova d'una sèrie que segueixes, es crea sola. I amb les pel·lícules també avisa quan s'anuncia la data d'estrena, quan canvia o quan per fi hi ha data per a Espanya. També hi ha un calendari amb les properes estrenes del que segueixes.

![El que segueixo i les properes estrenes](following.jpg)

![El calendari d'estrenes](calendar.jpg)

Al principi les notificacions anaven per [ntfy](https://ntfy.sh/), que tinc muntat al servidor, però això només servia per a mi. Ara són notificacions Web Push estàndard, així que qualsevol les pot activar des del navegador sense instal·lar res més. A mi, com a administrador, també m'arriben per aquí els avisos que alguna cosa ha fallat.

### La web pública

Cada usuari pot tenir la seva pàgina pública, que és l'hereva de la web d'Hugo: la seva biblioteca amb filtres, una pàgina per a cada títol amb la seva ressenya, estadístiques, el generador de collages, comentaris amb [Giscus](https://giscus.app) (que vull canviar per uns de propis) i un feed RSS. La diferència és que ara s'actualitza al moment, no l'endemà al matí. La meva és a [metrack.hakulino.dpdns.org/u/christt105](https://metrack.hakulino.dpdns.org/u/christt105/).

![Pàgina pública](public.jpg)

![Fitxa d'una temporada a la pàgina pública](public-item.jpg)

![Estadístiques de la pàgina pública](public-stats.jpg)

### I més coses

- **Resum de l'any**, a l'estil dels "Wrapped": el que més has vist, jugat i llegit, les teves millors notes i el temps dedicat. Es pot compartir com a imatge, en format història o publicació.
- **Previsualitzacions d'enllaços**: si passes l'enllaç d'un títol per WhatsApp o Telegram, surt amb la seva portada, el teu estat, la teva nota i, als jocs, els assoliments.
- **Temps dedicat** a cada cosa, calculat amb la durada dels episodis i pel·lícules i les hores de Steam.
- **Castellà i anglès**, cada usuari tria l'idioma de l'app.
- **Funciona al mòbil** com una app instal·lada.
- **Tokens d'API** per llegir o modificar la teva biblioteca des d'altres programes.
- **Les teves dades són teves**: des dels ajustos pots descarregar-ho tot en un ZIP i esborrar el teu compte.

![Resum de l'any a la pàgina pública](public-wrapped.jpg)

![Biblioteca al mòbil](mobile-library.jpg) ![Següent al mòbil](mobile-next.jpg) ![Temporada al mòbil](mobile-season.jpg)

## Millor que Obsidian

Fent balanç, això és el que he guanyat respecte al sistema anterior:

- **Una sola font de la veritat.** Abans les dades eren en notes, a Simkl, a git i a la web generada. Ara són a metrack i prou.
- **Al moment.** Canvio alguna cosa i la web pública ja ho ensenya. Abans havia d'esperar el cron de les 9:00 de l'endemà, si és que no s'havia embolicat amb els commits i donava error.
- **Automàtic.** El que veig a Jellyfin s'apunta sol, episodi a episodi i amb data. Abans ho apuntava a mà en acabar cada temporada.
- **Les temporades ben fetes**, sense notes duplicades, tot en una base de dades homogènia.
- **Avisos d'estrenes**, que amb Obsidian no tenia.
- **Còmode al mòbil.** Editar propietats d'una nota d'Obsidian al mòbil és possible, però no és agradable. Amb metrack cada propietat té el seu control específic.
- **Per a més gent.** El que tenia a Obsidian només em servia a mi. Perquè algú ho fes servir era una odissea.

El que he perdut és tenir les dades en fitxers de text que puc obrir amb qualsevol editor. Ho compenso amb la còpia diària al meu disc dur i amb l'exportació en ZIP. I per poder referenciar pel·lícules, sèries i videojocs des d'altres notes, la versió autoallotjada ja escriu un mirall de només lectura a Obsidian amb les mateixes notes que tenia abans; em falta que funcioni també amb la versió al núvol.

## TMDB i la guerra de les temporades

TMDB és una bona base de dades gratuïta de cinema i sèries, però té un problema que m'ha donat més feina que qualsevol altra cosa: **cada proveïdor numera les temporades a la seva manera**.

Per exemple. Per a TMDB, Dan Da Dan és una sola temporada de 24 episodis; per a TheTVDB, que és el que se sol fer servir a Jellyfin, són dues temporades de 12, que és com objectivament és correcte. I la nova temporada de Lupin era la 3 per a TMDB i la 4 per a TheTVDB. Amb l'anime i les sèries partides en "Part 1" i "Part 2" això passa constantment. Si metrack fa servir la numeració de TMDB i Jellyfin la de TheTVDB, en sincronitzar no hi ha manera de saber quin episodi és quin.

Realment el problema és l'administració de TMDB, perquè molta gent es queixa de l'ordre però es neguen a canviar-lo. Passa amb gairebé tots els animes.

La solució té diverses capes:

- **Grups d'episodis.** TMDB permet que la comunitat creï ordenacions alternatives d'una sèrie. A metrack pots triar per a cada sèrie quina ordenació fer servir, i les seves temporades passen a ser les d'aquell grup. Així Dan Da Dan torna a tenir dues temporades.
- **Aparellar per identificadors, no per números.** En sincronitzar, cada episodi de Jellyfin es busca primer pel seu id de TMDB, després pel seu id de TheTVDB (traduït a TMDB amb la seva API), després per la data d'emissió i, només com a últim recurs, per posició.
- **Avisar en lloc d'inventar.** Si un episodi no es pot aparellar, no s'apunta a qualsevol lloc: surt un avís a la sèrie perquè el revisi.
- **TheTVDB com a segona font d'imatges**, perquè per a moltes sèries té més pòsters i bàners que TMDB.

## Obert, però només al meu cercle

Ja que el tenia al núvol, el vaig obrir a altres persones. Però no a qualsevol: **només s'hi entra amb invitació**. Jo creo un enllaç d'invitació, el passo a qui vulgui i aquella persona inicia sessió amb el seu **compte de Google**. Sense invitació, encara que tinguis compte de Google, no hi entres.

![Pantalla d'inici de sessió](login.jpg)

Ho he fet així per diversos motius. No vull que se m'ompli la base de dades de gent que no conec, i menys en un pla gratuït amb quotes diàries. Tampoc vull fer-me responsable de les dades de desconeguts. I sobretot, vull que el provin persones a qui pugui preguntar què els falta. Cada usuari té la seva biblioteca, les seves notes, les seves ressenyes i la seva pàgina pública, i ningú veu el dels altres. L'única cosa que es comparteix és el catàleg: si dues persones afegeixen la mateixa pel·lícula, hi ha una sola fitxa de TMDB i cadascú té la seva entrada.

Quanta gent el fa servir? Uns quants amics el van provar, però l'únic que el fa servir de veritat, a part de mi, és un, el friqui dels assoliments. I només per als videojocs, per no ferir un altre amic que va fer una aplicació similar, [CornPop](https://cornpop-app.web.app). Però bé, gràcies a ell existeix la importació de Steam amb els seus assoliments, així que ja ha valgut la pena.

## Open source i autoallotjable

metrack és **open source**, amb llicència MIT, i el codi és a [GitHub](https://github.com/christt105/metrack). Si vols alguna cosa semblant, o simplement prefereixes tenir les teves dades a casa teva, el pots muntar tu. Hi ha dues maneres:

- **Al teu servidor, sense Cloudflare.** Un sol contenidor de Docker amb SQLite. Amb un `docker compose up` el tens funcionant, amb les seves còpies de seguretat programades incloses. No l'he provat moltíssim però hauria de funcionar igual.
- **Al teu propi compte de Cloudflare**, com el tinc jo: el Worker amb D1 i R2, i el connector a casa si vols sincronitzar Jellyfin.

```sh
curl -O https://raw.githubusercontent.com/christt105/metrack/main/docker-compose.yml
DEV_LOGIN=true docker compose up -d
```

Tota la documentació és al [repositori](https://github.com/christt105/metrack/tree/main/docs), en anglès. I si et resulta útil, al repositori tens un enllaç a [Ko-fi](https://ko-fi.com/christt105) per si vols donar suport al desenvolupament.

## Fet amb IA

Òbviament, que aquest projecte sigui una realitat, i en tan poc temps, ha estat gràcies a la IA. Ja que ha vingut per quedar-se i ens ha fotut el preu de la RAM i dels discs durs, almenys aprofitem-la.

Des del primer commit, el 24 d'octubre, ja hi ha més de 760 commits, més de 230 Pull Requests i 66 versions en unes sis setmanes i mitja. Fent-ho jo sol a les tardes, això no hauria passat ni en un any.

El sistema és semblant al del [post del plugin](../media-tracker-plugin), però amb més gent a la cuina. [Claude](../one-month-with-claude) n'ha fet la major part: dissenyar, programar, provar en local i desplegar. Més endavant hi vaig ficar Codex per a les tasques més acotades, ja que em van donar un mes gratis de prova: la tasca quedava ben descrita a Obsidian, Codex obria la Pull Request i Claude la revisava abans de fer-ne el merge. I pràcticament tot des del mòbil.

El meu paper ha estat el de client pesat: decidir què vull, provar-ho al mòbil, queixar-me del que no m'agrada i dir que no a bastants propostes. El codi no l'he escrit jo, però les decisions importants sí que són meves. De tant en tant revisava alguna PR, però el ritme al qual es genera codi és, literalment, inhumà.

## El que queda

No està acabat, ni ho estarà. Hi ha coses que encara no fa i d'altres que vull millorar. Algunes de les properes:

- **Comentaris propis** a la web pública, en lloc de Giscus.
- **El mirall a Obsidian** també per a la versió al núvol.
- **Pujar feina del connector al Worker**, si algun dia em compensa el pla de pagament.

La idea és anar afegint el que necessitem tant jo com la gent que el faci servir. Si t'ha agradat i vols muntar-te el teu, dona-li una estrella al repositori i explica'm què et sembla als comentaris.

Aquesta vegada espero que sigui l'última solució a aquest problema.

Fins a la propera!
