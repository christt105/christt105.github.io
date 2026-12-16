---
title: "Kipukit: cómo funcionan los packs"
description: "En Kipukit todo el contenido de un juego vive en packs, cajas de piezas que se apilan, se tapan unas a otras y se pueden compartir. Cómo funcionan y cómo se apoyan en Godot."
date: 2026-12-16
keywords:
  - kipukit
  - godot
  - game dev
  - packs
  - mods
  - framework
readingTime: true
comments: true
draft: true
categories:
  - Kipukit
tags:
  - godot
  - devlog
  - proyectos
---
Hola de nuevo. Hoy toca una de las partes de Kipukit de las que más contento estoy: los packs. Son lo que decide dónde vive cada cosa de tu juego, y lo que permite que otra gente haga contenido que tú puedas usar sin que todo acabe en un lío de archivos.

## El problema

Si has hecho un fangame con Essentials sabrás de qué hablo. La carpeta de plugins mejoró mucho las cosas, pero en el fondo siguen siendo scripts de Ruby que se enganchan a los del motor, y si dos tocan lo mismo depende del orden en que se carguen. Y cuando sale una versión nueva, actualizar es cruzar los dedos para que tus cambios no choquen con los suyos.

Yo quería que actualizar Kipukit fuera cambiar una carpeta por otra, y que meter el pack de otra persona fuera igual de fácil.

## Una pila de cajas

En Kipukit tu juego no es una carpeta enorme, es una pila de packs. Cada pack es una caja grande llena de cajas pequeñas: un monstruo, un mapa, una pantalla, las reglas del juego. Cada pieza tiene un id, y ahí está todo el truco. Si un pack trae una pieza con un id que nadie más tiene, se suma, y si trae una con el mismo id que la de un pack de más abajo, la tapa.

![Cómo funcionan los packs de Kipukit: cuatro packs apilados (tu juego, Pesca, Monstruos del desierto y defaults) con sus piezas en columnas por id; las piezas de arriba tapan a las de abajo con el mismo id, y el motor lo junta todo en lo que se juega](como-funcionan-los-packs.webp)

Abajo del todo está siempre el pack defaults, que viene con el motor: los tipos, las naturalezas, el menú de pausa, las pantallas, las reglas. Ese no se toca nunca, porque se sustituye entero en cada actualización. Si no te gusta su pantalla de título no la editas, pones la tuya en tu pack con el mismo id y la de defaults queda tapada. Sigue ahí, y cuando actualices Kipukit te llegará su versión nueva, pero tu juego usará la tuya.

Encima puedes poner packs de otra gente. En el ejemplo, Ana ha hecho un pack de monstruos del desierto y Leo uno con un minijuego de pesca y su caña. Los instalas desde un ZIP o los clonas con Git, los activas y sus piezas aparecen en tu juego. Y si te gusta el pack de Ana pero Cactusín te parece demasiado fuerte, no tocas su pack: lo retocas en el tuyo con el mismo id, y cuando Ana saque una versión nueva la puedes instalar sin perder tu cambio.

Arriba del todo está tu pack, que es tu juego. Ahí van tus mapas, tus monstruos, tus escenas y tus scripts, y es lo único que de verdad es tuyo.

## El motor lo junta todo

Al arrancar, el motor ordena los packs. Cada pack dice de qué otros depende, y las dependencias siempre se cargan antes que quien las necesita. Si dos packs no dependen entre sí, manda el orden que hayas elegido tú. Luego junta las piezas de todos por su id y, cuando dos coinciden, se queda con la del pack de más arriba. Lo que sale de ahí es lo que se juega.

No todo se junta igual. Los monstruos, los movimientos o los mapas van pieza a pieza, pero archivos como las reglas del juego o la tabla de tipos van enteros, y el pack más alto que traiga uno manda en todo ese archivo. Y como tapar no sirve para quitar, un pack también puede decir que reemplaza una categoría entera, por ejemplo para hacer un juego sin el tipo agua.

Lo que más me gusta es que nada de esto pasa en silencio. El panel de Packs te dice qué pack pone cada pieza, te avisa si un pack tapa algo de otro sin depender de él, y después de actualizar revisa que nada apunte a una pieza que ya no existe.

## Cómo se apoya en Godot

Para Godot un pack no tiene nada raro. Es una carpeta dentro de `content/` con un `pack.tres`, que es un recurso normal con el id del pack, su nombre y de qué packs depende. Dentro, cada monstruo, movimiento u objeto es un `.tres` en su carpeta de `data/`, los mapas son escenas y el código son scripts de GDScript con su `class_name`, que el motor descubre solo sin que tengas que apuntarlos en ninguna lista. Por eso dos packs no se pelean por editar el mismo archivo, cada uno añade los suyos.

El panel de Packs es un plugin del editor. Desde ahí creas un pack nuevo con todas sus carpetas, activas o desactivas packs, instalas un ZIP o bloqueas un pack para no editarlo sin querer. Cuando instalas un ZIP guarda una huella de cada archivo, así que el día que lo cambies por una versión nueva te avisa de lo que habías tocado a mano y se iba a perder.

<!-- Captura del panel de Packs -->

## Lo que falta

Todavía hay cosas por pulir, como que un pack pueda decir qué versión de otro necesita y no solo cuál. Pero la base ya está, y es lo que hace que todo lo demás de Kipukit se pueda cambiar sin tocar el motor. Cuando Kipukit sea público, la idea es que hacer y compartir packs sea lo más normal del mundo.
