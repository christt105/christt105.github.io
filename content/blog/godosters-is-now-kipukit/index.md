---
title: "Godosters is now Kipukit"
description: "Godosters has a new name and a new logo: it is now called Kipukit. Why it changed, how the name came about, the new logo and the new website at kipukit.github.io."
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
  - projects
  - branding
---
Hi again. This one is a short post: Godosters is no longer called Godosters. It is now **Kipukit**, with a new logo, its own [GitHub organization](https://github.com/kipukit) and its own website, [kipukit.github.io](https://kipukit.github.io). The [project page](/projects/kipukit/) has been renamed too.

It is the same project from [the story of Godosters](/blog/godosters-origin/) and [the Spinda post](/blog/spinda-godosters/), just with a different name.

## Why change it?

Because of the [Godot trademark policy](https://godot.foundation/policies-and-procedures/trademark-policy): you can't fold "Godot" into another word, like "Godosters" did, or use its logo or something derived from it as the logo of another project, and mine was literally the Godot head with Mudkip's fin and gills. You can't use the name for a game engine either.

What you can do is say that something is "for Godot", so the tagline is now **"Monster-taming RPG framework for Godot"**. And it is actually more accurate this way, because it is a framework that runs on top of Godot, not a separate engine. I have also added a notice on the website saying that Kipukit is not affiliated with or endorsed by the Godot Foundation.

## The name

I wanted to keep the nod to Mudkip, my favourite Pokémon. Besides, "kip" goes way back: before Godosters there was a Kip Engine and a Kip Unity Framework.

The first idea was **Kipsters** (kip + monsters, just like Godot + monsters). Then I liked **Kipkit**, and along the way others came up, like Marshkit:

![Test banners with Kipsters, Kipkit, Marshkit and two versions of Kipukit](nombres-comparativa.webp)

I even held a vote. My friends all voted Kipkit, and my sister voted Kipsters with the Kipukit colours. These were the three finalists on the boot splash:

![The "Made with" boot splash with Kipsters, Kipkit and Kipukit](nombres-finalistas.png)

In the end I went with **Kipukit**. The **u** is the one from *mud*, from Mudkip, and it is light blue, and the two **i**s are coral, so the name carries the three colours of the logo. Also, with three syllables it is easier to say than Kipkit, which on top of that is already the name of a travel neck pillow. And the monsters in the demo already have a name: they are called **kipus**.

## The logo

Goodbye to the Godot head with a fin. I drew the new one from scratch, and its only nod to Godot is the gear, with its pieces fitted into the gaps. It came out after seven rounds of sketches. It looks more serious than the old one, but I think it also looks more professional.

![The Godosters logo, the Godot head with a fin, next to the Kipukit gear](logos.png)

And it has an animation:

{{< video src="logo-animado" alt="Kipukit logo animation: the pieces slide out, the gear turns two teeth and the pieces lock back in" >}}

Obviously I consider myself a creative person, but with limited skills. The logo and the name could be much better, and a designer would probably have done a better job than me, but that is the fun of it being my project, and I am happy with the design.

## The website: kipukit.github.io

With the change I split the engine, the brand and the website into repos of the organization. The engine is still private, so for now the website is what you can see of Kipukit.

![The kipukit.github.io landing page: the tagline, the interactive editor and the events section](web-landing.webp)

The landing page is static HTML, with no build step at all. Each section is a panel of the Godot editor recreated in HTML, and it really works: you can hide map layers or change their height, edit an NPC's script, enable a pack and watch its monsters show up in the database, or see the git diff of every change.

The other half is the [documentation](https://kipukit.github.io/docs/), made with [Astro Starlight](https://starlight.astro.build) and generated from the engine repo. It is the guides plus a class reference built from the code comments with Godot's `--doctool`: around 300 pages, with search and a version selector.

![The event system guide in the documentation, with its diagram](web-docs.webp)

The guides live in the engine repo because whoever downloads Kipukit has to be able to use all of it without internet, so the same guides show up inside the editor and the website is just a mirror. It is published on GitHub Pages with GitHub Actions, and it rebuilds itself every time I change the engine or its guides.

## What changes if you follow it

From now on everything new will be in the [kipukit organization](https://github.com/kipukit) on GitHub and on [kipukit.github.io](https://kipukit.github.io).

The truth is I am making a lot of progress on the structure of the project. There are few new mechanics, but the idea is to have a solid base before making it public, and there is a lot of progress I will show little by little. Making it public is still pending, but I will do it when I know the base is not going to change much, that it is modular and scalable, and that it won't get in the way of whoever builds with it. When it comes out, the first version will run on Godot 4.8.

---

And that's all. See you in the next post, already as Kipukit.
