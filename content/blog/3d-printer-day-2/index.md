---
title: "Is this the end of Spider-Man?"
description: "Day 2 with the Ender 3 Max: the strings weren't a retraction problem. The PTFE tube was deformed inside the hotend, and replacing it along with the nozzle fixed almost everything."
date: 2026-12-13
image: cover.png
keywords:
  - 3D printer
  - Ender 3 Max
  - Ender 3
  - Stringing
  - PTFE tube
  - Hotend
  - Retraction
readingTime: true
comments: true
categories:
  - 3D Printer
tags:
  - ender-3
  - 3d-printing
---
On [day 1](../3d-printer-first-day/) the printer was basically Spider-Man: strings everywhere. The retraction tower came out just as bad from 0 to 6 mm, and at the end of every print a string was left hanging from the nozzle. Today I'll tell you how I fixed it.

## What I thought was going on

The clue was that retraction changed nothing. If you pull the filament back and the nozzle keeps oozing just the same, the problem isn't the setting, it's something inside the hotend letting plastic out on its own. The string hanging at the end of each print said the same thing: plastic was coming out even with nothing pushing it.

On an Ender with a Bowden extruder, the PTFE tube runs from the extruder down to the hotend and has to reach all the way to the nozzle. If its tip gets deformed by heat or isn't pressed in properly, a small gap is left between the tube and the nozzle. That gap fills with molten plastic and works like a reservoir: when the printer retracts, the filament goes up, but that pool stays there and keeps oozing.

![Diagram of the inside of the hotend: with the deformed PTFE tube there's a gap full of molten plastic that oozes; with the new tube pressed against the nozzle, plastic only melts inside the nozzle](hotend-diagram-en.png)

So I ordered a nozzle kit (it comes with needles to unclog them and a wrench) and a new PTFE tube.

![The nozzle kit and the new PTFE tube on the bed](nozzle-kit-and-ptfe.jpg)

## The tests

First I ruled out the filament. The white PLA that came with the printer had spent a long time out in the open, so it could have been to blame. A spool of black Elegoo PLA+ arrived and I repeated a short retraction tower, from 3 to 6.5 mm. Same result: thick strings and blobs between the two columns. It wasn't the filament.

![Retraction tower with the new black PLA, still full of strings](retraction-before.jpg)

Then I opened up the print head. The silicone sock on the heater block was cracked, and when I pulled the tube out of the hotend I found what I suspected: the tip of the PTFE tube was deformed and covered in residue, and the heat break had plastic left inside.

![The PTFE tube pulled out of the hotend, with a damaged tip](ptfe-pulled-out.jpg)
![The deformed tip of the PTFE tube, held with tweezers](ptfe-deformed-tip.jpg)

## The fix

I replaced the tube and the nozzle with new ones and cleaned the inside of the hotend before putting it back together.

![The heater block seen from below, with the nozzle removed](heater-block-no-nozzle.jpg)

![The hotend reassembled with the blue PTFE tube and the new nozzle](hotend-new-ptfe.jpg)

The same retraction tower, right after: two or three strands and a clean base. Victory Royale.

![Retraction tower after replacing the tube, almost no strings](retraction-after.jpg)

Here they all are in a row: the white one at the back is the one from day 1, and the black one at the front is the one after the change.

![The retraction tests in a row, from worst to best](retraction-tests-lineup.jpg)

With a healthy hotend, I repeated the temperature tower with the black PLA. Now it's actually useful for choosing: at 195 and 200 °C the bridges come out clean, and at 210 and 215 they sag. I'm sticking with 200 °C.

![Temperature tower with the black PLA, from 195 to 215 °C](temperature-tower-black.jpg)

## The real test: my sister's part

My sister's part is a holder for a 30 mm fan that cools a chip on a test board in her lab. On day 1 it came out in white and looked like a boxing ring, ropes and all.

![The white part from day 1, full of strings](sister-part-white.jpg)

The new version, in black and with the new tube, comes out clean on the outside. Only the bridge of the top sags a bit underneath, but that's down to the part's overhang, not the printer.

![The new black part, fresh off the printer](sister-part-black.jpg)

And here it is in place, with the fan fitted. The white one sits next to it as a souvenir.

![The black part with the fan, next to the white one](sister-part-black-and-white.jpg)
![The part mounted on the test board](sister-part-installed.jpg)

## Conclusion

It wasn't retraction or temperature, it was the hotend: a tube and a nozzle worth a few euros. The main takeaway is the clue itself: when a setting changes nothing across its whole range, it's time to stop tweaking settings and open up the machine.

I've made more progress and have more things I want to show you, so see you in the next post.
