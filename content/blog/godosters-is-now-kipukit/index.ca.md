---
title: "Godosters ara és Kipukit"
description: "Godosters canvia de nom i de logo: ara es diu Kipukit. Per què el canvi, com va sortir el nom, el logo nou i la web nova a kipukit.github.io."
date: 2026-12-15
image: cover.png
keywords:
  - kipukit
  - godosters
  - godot
  - game dev
  - branding
  - framework
readingTime: true
comments: true
draft: false
categories:
  - Kipukit
tags:
  - godot
  - devlog
  - projectes
  - branding
---
Hola de nou. Aquest post és curtet: Godosters ja no es diu Godosters. Ara és **Kipukit**, amb logo nou, la seva pròpia [organització a GitHub](https://github.com/kipukit) i la seva pròpia web, [kipukit.github.io](https://kipukit.github.io). La [pàgina del projecte](/ca/projects/kipukit/) també ha canviat de nom.

El projecte és el mateix de [la història de Godosters](/ca/blog/godosters-origin/) i [el post de Spinda](/ca/blog/spinda-godosters/), només que amb un altre nom.

## Per què canviar?

Per la [política de marca de Godot](https://godot.foundation/policies-and-procedures/trademark-policy): no es pot ficar "Godot" dins d'una altra paraula, com feia "Godosters", ni fer servir el seu logo o una cosa derivada com a logo d'un altre projecte, i el meu era literalment el cap de Godot amb l'aleta i les brànquies de Mudkip. Tampoc es pot fer servir el nom per a un motor de jocs.

El que sí que es pot és dir que una cosa és "for Godot", així que ara el lema és **"Monster-taming RPG framework for Godot"**. I en realitat és més correcte així, perquè és un framework que funciona sobre Godot, no un motor a part. A la web també he posat l'avís que Kipukit no està afiliat ni avalat per la Godot Foundation.

## El nom

Volia mantenir la picada d'ullet a Mudkip, que és el meu Pokémon preferit. A més, "kip" ja venia de lluny: abans de Godosters hi va haver un Kip Engine i un Kip Unity Framework.

La primera idea va ser **Kipsters** (kip + monsters, igual que Godot + monsters). Després em va agradar **Kipkit**, i pel camí en van sortir d'altres com Marshkit:

![Bàners de prova amb Kipsters, Kipkit, Marshkit i dues versions de Kipukit](nombres-comparativa.webp)

Fins i tot vaig fer una votació. Els meus amics van votar tots Kipkit i la meva germana, Kipsters amb els colors de Kipukit. Aquests van ser els tres finalistes a la pantalla d'arrencada:

![Pantalla d'arrencada "Made with" amb Kipsters, Kipkit i Kipukit](nombres-finalistas.png)

Al final em vaig quedar amb **Kipukit**. La **u** és la de *mud*, de Mudkip, i va en blau clar, i les dues **i** van en corall, així que el nom porta els tres colors del logo. A més, amb tres síl·labes es pronuncia millor que Kipkit, que a sobre ja és el nom d'un coixí de viatge per al coll. I els monstres de la demo ja tenen nom: es diuen **kipus**.

## El logo

Adéu al cap de Godot amb aleta. El nou l'he dibuixat des de zero i l'única picada d'ullet a Godot és l'engranatge, amb les seves peces encaixades als buits. Va sortir després de set rondes d'esbossos. Es veu més seriós que l'anterior, però crec que també més professional.

![El logo de Godosters, el cap de Godot amb aleta, davant de l'engranatge de Kipukit](logos.png)

I té animació:

{{< video src="logo-animado" alt="Animació del logo de Kipukit: les peces se separen, l'engranatge gira dues dents i les peces tornen a encaixar" >}}

Òbviament em considero una persona creativa, però amb unes capacitats limitades. El logo i el nom són molt millorables i segurament un dissenyador ho hauria fet millor que jo, però aquesta és la gràcia que sigui el meu projecte, i estic content amb el disseny.

## La web: kipukit.github.io

Amb el canvi vaig separar el motor, la marca i la web en repos de l'organització. El motor encara és privat, així que de moment la web és el que es pot veure de Kipukit.

![Portada de kipukit.github.io: el lema, l'editor interactiu i la secció d'esdeveniments](web-landing.webp)

La portada és HTML estàtic, sense cap pas de build. Cada secció és un panell de l'editor de Godot recreat en HTML, i funciona de debò: pots amagar capes del mapa o canviar-ne l'altura, editar l'script d'un NPC, activar un pack i veure com els seus monstres apareixen a la base de dades, o veure el diff de git de cada canvi.

L'altra meitat és la [documentació](https://kipukit.github.io/docs/), feta amb [Astro Starlight](https://starlight.astro.build) i generada des del repo del motor. Són les guies més una referència de classes treta dels comentaris del codi amb el `--doctool` de Godot: unes 300 pàgines, amb cercador i selector de versió.

![Guia del sistema d'esdeveniments a la documentació, amb el seu diagrama](web-docs.webp)

Les guies viuen al repo del motor perquè qui es baixi Kipukit ha de poder fer-lo servir tot sense internet, així que les mateixes guies surten dins de l'editor i la web només és un mirall. Es publica a GitHub Pages amb GitHub Actions, i es reconstrueix sola cada vegada que canvio el motor o les seves guies.

## Què canvia si el segueixes

A partir d'ara tot el que sigui nou serà a l'[organització kipukit](https://github.com/kipukit) de GitHub i a [kipukit.github.io](https://kipukit.github.io).

La veritat és que estic avançant molt en l'estructura del projecte. Hi ha poques mecàniques noves, però la idea és tenir una base sòlida abans de fer-lo públic, i hi ha molts avenços que aniré ensenyant a poc a poc. Encara està pendent fer-lo públic, però ho faré quan sàpiga que la base no la canviaré gaire, que sigui modular i escalable, i que no fastiguegi qui hi desenvolupi. Quan surti, la primera versió funcionarà sobre Godot 4.8.

---

I això és tot. Ens veiem al proper post, ja com a Kipukit.
