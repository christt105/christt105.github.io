---
title: "Serà aquest el final de l'home aranya?"
description: "Dia 2 amb la Ender 3 Max: els fils no eren culpa de la retracció. El tub PTFE estava deformat dins del hotend, i canviar-lo juntament amb el broquet ho va arreglar gairebé tot."
date: 2026-12-13
image: cover.png
keywords:
  - Impressora 3D
  - Ender 3 Max
  - Ender 3
  - Stringing
  - Tub PTFE
  - Hotend
  - Retracció
readingTime: true
comments: true
categories:
  - Impressora 3D
tags:
  - ender-3
  - 3d-printing
---
Al [dia 1](../3d-printer-first-day/) la impressora semblava Spiderman: fils per tot arreu. La torre de retracció va sortir igual de malament de 0 a 6 mm, i en acabar cada impressió es quedava un fil penjant del broquet. Avui toca explicar com ho vaig arreglar.

## Què pensava que passava

Que la retracció no canviés res era la pista. Si estires el filament cap enrere i el broquet continua degotant igual, el problema no és l'ajust, sinó alguna cosa dins del hotend que deixa sortir plàstic pel seu compte. I el fil penjant en acabar deia el mateix: surt plàstic encara que ningú l'empenyi.

En una Ender amb extrusor Bowden, el tub PTFE baixa des de l'extrusor fins al hotend i ha d'arribar fins a tocar el broquet. Si la punta es deforma per la calor o no està ben premuda, queda un petit forat entre el tub i el broquet. Aquest forat s'omple de plàstic fos i fa de dipòsit: quan la impressora retreu, el filament puja, però aquell bassal continua allà i continua degotant.

![Esquema del hotend per dins: amb el tub PTFE deformat queda un forat ple de plàstic fos que degota; amb el tub nou premut contra el broquet, el plàstic només es fon dins del broquet](hotend-diagram-ca.png)

Així que vaig demanar un kit de broquets (ve amb agulles per desembussar-los i una clau) i un tub PTFE nou.

![El kit de broquets i el tub PTFE nou sobre el llit](nozzle-kit-and-ptfe.jpg)

## Les proves

Primer vaig descartar el filament. El PLA blanc que venia amb la impressora havia passat molt de temps a l'aire, així que podia ser cosa seva. Em va arribar una bobina d'Elegoo PLA+ negre i vaig repetir una torre de retracció curta, de 3 a 6,5 mm. Mateix resultat: fils gruixuts i grumolls entre les dues columnes. No era el filament.

![Torre de retracció amb el PLA negre nou, encara plena de fils](retraction-before.jpg)

Després vaig obrir el capçal. El mitjó de silicona del bloc calefactor estava esquerdat, i en treure el tub del hotend va sortir el que sospitava: la punta del tub PTFE estava deformada i amb restes, i la gola tenia residus de plàstic.

![El tub PTFE tret del hotend, amb la punta espatllada](ptfe-pulled-out.jpg)
![La punta del tub PTFE deformada, agafada amb unes pinces](ptfe-deformed-tip.jpg)

## La solució

Vaig canviar el tub i el broquet per uns de nous i vaig netejar el hotend per dins abans de tornar-lo a muntar.

![El bloc calefactor vist des de sota, sense el broquet](heater-block-no-nozzle.jpg)

![El hotend muntat de nou amb el tub PTFE blau i el broquet nou](hotend-new-ptfe.jpg)

La mateixa torre de retracció, just després: dos o tres fils i la base neta. Victoria Royale.

![Torre de retracció després de canviar el tub, gairebé sense fils](retraction-after.jpg)

Aquí les tens totes en fila: la blanca del fons és la del dia 1 i la negra del davant és la de després del canvi.

![Les proves de retracció en fila, de pitjor a millor](retraction-tests-lineup.jpg)

Amb el hotend ja sa, vaig repetir la torre de temperatura amb el negre. Ara sí que serveix per triar: a 195 i 200 °C els ponts surten nets i a 210 i 215 pengen. Em quedo amb 200 °C.

![Torre de temperatura amb el PLA negre, de 195 a 215 °C](temperature-tower-black.jpg)

## La prova de foc: la peça de la meva germana

La peça de la meva germana és un suport per a un ventilador de 30 mm que refreda un xip en una placa de proves del seu laboratori. Al dia 1 va sortir en blanc i semblava un ring de boxa, amb cordes i tot.

![La peça blanca del dia 1, plena de fils](sister-part-white.jpg)

La versió nova, en negre i amb el tub canviat, surt neta per fora. Només el pont de la tapa penja una mica per sota, però això és cosa del voladís de la peça, no de la impressora.

![La peça nova en negre, acabada d'imprimir](sister-part-black.jpg)

I ja al seu lloc, amb el ventilador posat. La blanca, al costat, de record.

![La peça negra amb el ventilador, al costat de la blanca](sister-part-black-and-white.jpg)
![La peça muntada sobre la placa de proves](sister-part-installed.jpg)

## Conclusió

No era la retracció ni la temperatura, era el hotend: un tub i un broquet de quatre euros. El que més m'emporto és la pista: quan un ajust no canvia res en tot el seu rang, toca deixar de tocar ajustos i obrir la màquina.

He fet més avenços i tinc més coses que us vull ensenyar, així que ens veiem al següent post.
