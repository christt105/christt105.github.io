---
title: "Godosters ahora es Kipukit"
description: "Godosters cambia de nombre y de logo: ahora se llama Kipukit. Por qué el cambio, cómo salió el nombre, el logo nuevo y la web nueva en kipukit.github.io."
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
  - proyectos
  - branding
---
Hola de nuevo. Este post es cortito: Godosters ya no se llama Godosters. Ahora es **Kipukit**, con logo nuevo, su propia [organización en GitHub](https://github.com/kipukit) y su propia web, [kipukit.github.io](https://kipukit.github.io). La [página del proyecto](/es/projects/kipukit/) también ha cambiado de nombre.

El proyecto es el mismo de [la historia de Godosters](/es/blog/godosters-origin/) y [el post de Spinda](/es/blog/spinda-godosters/), solo que con otro nombre.

## ¿Por qué cambiar?

Por la [política de marca de Godot](https://godot.foundation/policies-and-procedures/trademark-policy): no se puede meter "Godot" dentro de otra palabra, como hacía "Godosters", ni usar su logo o algo derivado de él como logo de otro proyecto, y el mío era literalmente la cabeza de Godot con la aleta y las branquias de Mudkip. Tampoco se puede usar el nombre para un motor de juegos.

Lo que sí se puede es decir que algo es "for Godot", así que el lema ahora es **"Monster-taming RPG framework for Godot"**. Y en realidad es más correcto así, porque es un framework que funciona sobre Godot, no un motor aparte. En la web también he puesto el aviso de que Kipukit no está afiliado ni respaldado por la Godot Foundation.

## El nombre

Quería mantener el guiño a Mudkip, que es mi Pokémon favorito. Además "kip" ya venía de lejos: antes de Godosters hubo un Kip Engine y un Kip Unity Framework.

La primera idea fue **Kipsters** (kip + monsters, igual que Godot + monsters). Luego me gustó **Kipkit**, y por el camino salieron otros como Marshkit:

![Banners de prueba con Kipsters, Kipkit, Marshkit y dos versiones de Kipukit](nombres-comparativa.webp)

Hasta hice votación. Mis amigos votaron todos Kipkit y mi hermana, Kipsters con los colores de Kipukit. Estos fueron los tres finalistas en la pantalla de arranque:

![Pantalla de arranque "Made with" con Kipsters, Kipkit y Kipukit](nombres-finalistas.png)

Al final me quedé con **Kipukit**. La **u** es la de *mud*, de Mudkip, y va en azul claro, y las dos **i** van en coral, así que el nombre lleva los tres colores del logo. Además, con tres sílabas se pronuncia mejor que Kipkit, que encima ya es el nombre de un cojín de viaje para el cuello. Y los monstruos de la demo ya tienen nombre: se llaman **kipus**.

## El logo

Adiós a la cabeza de Godot con aleta. El nuevo lo he dibujado desde cero y el único guiño a Godot es el engranaje, con sus piezas encajadas en los huecos. Salió después de siete rondas de bocetos. Se ve más serio que el anterior, pero creo que también más profesional.

![El logo de Godosters, la cabeza de Godot con aleta, frente al engranaje de Kipukit](logos.png)

Y tiene animación:

{{< video src="logo-animado" alt="Animación del logo de Kipukit: las piezas se separan, el engranaje gira dos dientes y las piezas vuelven a encajar" >}}

Obviamente me considero una persona creativa, pero con unas capacidades limitadas. El logo y el nombre son muy mejorables y seguramente un diseñador lo habría hecho mejor que yo, pero esa es la gracia de que sea mi proyecto, y estoy contento con el diseño.

## La web: kipukit.github.io

Con el cambio separé el motor, la marca y la web en repos de la organización. El motor todavía es privado, así que por ahora la web es lo que se puede ver de Kipukit.

![Portada de kipukit.github.io: el lema, el editor interactivo y la sección de eventos](web-landing.webp)

La portada es HTML estático, sin ningún paso de build. Cada sección es un panel del editor de Godot recreado en HTML, y funciona de verdad: puedes ocultar capas del mapa o cambiar su altura, editar el script de un NPC, activar un pack y ver cómo sus monstruos aparecen en la base de datos, o ver el diff de git de cada cambio.

La otra mitad es la [documentación](https://kipukit.github.io/docs/), hecha con [Astro Starlight](https://starlight.astro.build) y generada desde el repo del motor. Son las guías más una referencia de clases sacada de los comentarios del código con el `--doctool` de Godot: unas 300 páginas, con buscador y selector de versión.

![Guía del sistema de eventos en la documentación, con su diagrama](web-docs.webp)

Las guías viven en el repo del motor porque quien se baje Kipukit tiene que poder usarlo todo sin internet, así que las mismas guías salen dentro del editor y la web es solo un espejo. Se publica en GitHub Pages con GitHub Actions, y se reconstruye sola cada vez que cambio el motor o sus guías.

## Qué cambia si lo sigues

A partir de ahora todo lo nuevo estará en la [organización kipukit](https://github.com/kipukit) de GitHub y en [kipukit.github.io](https://kipukit.github.io).

La verdad es que estoy avanzando mucho en la estructura del proyecto. Hay pocas mecánicas nuevas, pero la idea es tener una base sólida antes de hacerlo público, y hay muchos avances que iré enseñando poco a poco. Sigue pendiente hacerlo público, pero lo haré cuando sepa que la base no la voy a cambiar mucho, que sea modular y escalable, y que no fastidie a quien desarrolle con él. Cuando salga, la primera versión funcionará sobre Godot 4.8.

---

Y eso es todo. Nos vemos en el próximo post, ya como Kipukit.
