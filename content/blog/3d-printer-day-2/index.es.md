---
title: "¿Será este el fin del hombre araña?"
description: "Día 2 con la Ender 3 Max: los hilos no eran culpa de la retracción. El tubo PTFE estaba deformado dentro del hotend, y cambiarlo junto con la boquilla lo arregló casi todo."
date: 2026-12-13
image: cover.png
keywords:
  - Impresora 3D
  - Ender 3 Max
  - Ender 3
  - Stringing
  - Tubo PTFE
  - Hotend
  - Retracción
readingTime: true
comments: true
categories:
  - Impresora 3D
tags:
  - ender-3
  - 3d-printing
---
En el [día 1](../3d-printer-first-day/) la impresora parecía Spiderman: hilos por todas partes. La torre de retracción salió igual de mal de 0 a 6 mm, y al acabar cada impresión se quedaba un hilo colgando de la boquilla. Hoy toca contar cómo lo arreglé.

## Qué pensaba que pasaba

Que la retracción no cambiara nada era la pista. Si tiras del filamento hacia atrás y la boquilla sigue goteando igual, el problema no está en el ajuste, sino en algo dentro del hotend que deja salir plástico por su cuenta. Y el hilo colgando al terminar decía lo mismo: sale plástico aunque nadie lo empuje.

En una Ender con extrusor Bowden, el tubo PTFE baja desde el extrusor hasta el hotend y tiene que llegar hasta tocar la boquilla. Si su punta se deforma por el calor o no está bien apretada, queda un pequeño hueco entre el tubo y la boquilla. Ese hueco se llena de plástico fundido y hace de depósito: cuando la impresora retrae, el filamento sube, pero ese charco sigue ahí y sigue goteando.

![Esquema del hotend por dentro: con el tubo PTFE deformado queda un hueco lleno de plástico fundido que gotea; con el tubo nuevo apretado contra la boquilla, el plástico solo funde dentro de la boquilla](hotend-diagram.png)

Así que pedí un kit de boquillas (viene con agujas para desatascarlas y una llave) y un tubo PTFE nuevo.

![El kit de boquillas y el tubo PTFE nuevo sobre la cama](nozzle-kit-and-ptfe.jpg)

## Las pruebas

Primero descarté el filamento. El PLA blanco que venía con la impresora había pasado mucho tiempo al aire, así que podía ser cosa suya. Me llegó una bobina de Elegoo PLA+ negro y repetí una torre de retracción corta, de 3 a 6,5 mm. Mismo resultado: hilos gruesos y pegotes entre las dos columnas. No era el filamento.

![Torre de retracción con el PLA negro nuevo, todavía llena de hilos](retraction-before.jpg)

Luego abrí el cabezal. El calcetín de silicona del bloque calefactor estaba agrietado, y al sacar el tubo del hotend salió lo que sospechaba: la punta del tubo PTFE estaba deformada y con restos, y la garganta tenía residuos de plástico.

![El tubo PTFE sacado del hotend, con la punta estropeada](ptfe-pulled-out.jpg)
![La punta del tubo PTFE deformada, sujeta con unas pinzas](ptfe-deformed-tip.jpg)

## La solución

Cambié el tubo y la boquilla por unos nuevos y limpié el hotend por dentro antes de volver a montarlo.

![El bloque calefactor visto desde abajo, sin la boquilla](heater-block-no-nozzle.jpg)

![El hotend montado de nuevo con el tubo PTFE azul y la boquilla nueva](hotend-new-ptfe.jpg)

La misma torre de retracción, justo después: dos o tres hebras y la base limpia. Victoria Royale.

![Torre de retracción después de cambiar el tubo, casi sin hilos](retraction-after.jpg)

Aquí están todas en fila: la blanca del fondo es la del día 1 y la negra de delante es la de después del cambio.

![Las pruebas de retracción en fila, de peor a mejor](retraction-tests-lineup.jpg)

Con el hotend ya sano, repetí la torre de temperatura con el negro. Ahora sí sirve para elegir: a 195 y 200 °C los puentes salen limpios y a 210 y 215 cuelgan. Me quedo con 200 °C.

![Torre de temperatura con el PLA negro, de 195 a 215 °C](temperature-tower-black.jpg)

## La prueba de fuego: la pieza de mi hermana

La pieza de mi hermana es un soporte para un ventilador de 30 mm que enfría un chip en una placa de pruebas de su laboratorio. En el día 1 salió en blanco y parecía un ring de boxeo, con cuerdas y todo.

![La pieza blanca del día 1, llena de hilos](sister-part-white.jpg)

La versión nueva, en negro y con el tubo cambiado, sale limpia por fuera. Solo el puente de la tapa cuelga un poco por debajo, pero eso es cosa del voladizo de la pieza, no de la impresora.

![La pieza nueva en negro, recién impresa](sister-part-black.jpg)

Y ya en su sitio, con el ventilador puesto. La blanca, al lado, como recuerdo.

![La pieza negra con el ventilador, junto a la blanca](sister-part-black-and-white.jpg)
![La pieza montada sobre la placa de pruebas](sister-part-installed.jpg)

## Conclusión

No era la retracción ni la temperatura, era el hotend: un tubo y una boquilla de pocos euros. Lo que más me llevo es la pista: cuando un ajuste no cambia nada en todo su rango, toca dejar de tocar ajustes y abrir la máquina.

He hecho más avances y tengo más cosas que quiero enseñaros, así que nos vemos en el siguiente post.
