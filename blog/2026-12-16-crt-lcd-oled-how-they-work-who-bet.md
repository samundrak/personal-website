---
title: "CRT, LCD, OLED: How Each Works and Who Bet on It"
slug: crt-lcd-oled-how-they-work-who-bet
date: 2026-12-16
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [technology, displays, television, how-it-works, history]
---

import ThemedImage from '@theme/ThemedImage';

Television screens have gone through three main technologies: CRT, LCD and OLED. Each one makes a picture in a different way, and each change of technology also changed which country's companies led the industry. This post explains how the three work and who won each era.

<!-- truncate -->

This is the first post in a series on screens and television. The business background is in [How Samsung Took the TV Crown from Sony](/blog/how-samsung-took-tv-crown-from-sony).

## How each technology works

<ThemedImage alt="Diagram: a CRT beam hitting phosphor, LCD layers over a backlight, and self-lit OLED pixels" sources={{light: '/images/tech-history/crt-lcd-oled.svg', dark: '/images/tech-history/crt-lcd-oled-dark.svg'}} />

### CRT: cathode-ray tube

A CRT is a heavy glass vacuum tube. At the back, an electron gun fires beams of electrons at the front of the tube, which is coated with phosphor. The phosphor glows where the beam hits. The beam sweeps across the screen line by line to build the picture.

The gun needs physical distance to cover a wide screen. That is why CRT sets were so deep. A 40-inch CRT was a boxy unit weighing about 300 pounds.

The scanning process is described step by step in [How a CRT TV Painted a Picture Line by Line](/blog/how-crt-tv-painted-picture-line-by-line).

### LCD: liquid crystal display

An LCD has a backlight that is always on. In front of it is a layer of liquid crystals. When electricity is applied, the crystals twist, a bit like microscopic window blinds, and either block the light or let it pass through red, green and blue colour filters.

Because the backlight never switches off, some light always leaks through. An LCD cannot show a true pitch black.

### OLED: organic light-emitting diode

OLED has no backlight at all. Every pixel is made of an organic carbon compound that produces its own light when electricity passes through it.

To show black, the pixel simply switches off. That gives OLED its very deep black levels.

| | Light source | Black level | Depth |
|---|---|---|---|
| CRT | Electron beam on phosphor | Good | Very deep, heavy |
| LCD | Always-on backlight | Limited by light leak | Thin |
| OLED | Each pixel lights itself | Pixels turn fully off | Very thin |

## Who bet on what

### The CRT era (1970s to 1990s): Japan

Sony and Panasonic mastered analog CRT engineering. Sony's Trinitron, with its aperture grille, is the best-known example. They won this era completely. Samsung and Goldstar (now LG) were low-cost assemblers at the time.

### The LCD era (2000s to 2010s): South Korea

Sharp, a Japanese company, built the first commercial LCD calculator in 1973, so Japan had the early lead here too. It then under-invested in LCD in order to protect its profitable CRT business.

Samsung spent over 20 billion dollars on very large LCD factories. Panel costs fell, and Samsung won the era.

### The OLED era (2010s to present): LG

Sony and Panasonic showed OLED prototypes in 2007 and then abandoned mass production as too expensive.

LG took a different route:

1. In 2009, as Eastman Kodak moved toward bankruptcy, LG bought Kodak's entire OLED patent portfolio.
2. Both Samsung and LG tried to launch OLED televisions in the early 2010s. Samsung used "RGB OLED", with separate red, green and blue pixels. It suffered factory defect rates above 70% and fast burnout of the blue pixels. Samsung abandoned OLED TVs in 2015.
3. LG used Kodak's "White OLED" (WOLED) approach, which passes white OLED light through colour filters. This was far easier to scale to 55 to 85 inch screens.

LG Display spent billions and ended up with a near-monopoly on large OLED TV panels. It came to supply OLED screens to Sony and, from 2023, to Samsung. Kodak's part in this is one more example of a company inventing something and not benefiting from it, as in [Why Kodak and Konica Lost Film and Fujifilm Survived](/blog/why-kodak-konica-lost-film-fujifilm-survived).

## The next round: China

Chinese companies such as BOE, TCL and Hisense are now using against South Korea the same playbook of scale and state support that South Korea used against Japan.

- **Subsidised factories.** With free land, tax breaks and state funding, BOE built huge LCD plants and pushed panel prices down. Samsung Display planned to stop making LCD panels in 2020, delayed the exit when demand rose during the pandemic, and ended LCD production in June 2022.
- **Mini-LED.** TCL and Hisense adopted Mini-LED, which uses thousands of very small backlight zones behind an LCD to get close to OLED quality at about half the price, in sizes from 85 to over 100 inches.
- **Market share.** TCL and Hisense now trade the number two position in global TV shipments behind Samsung. BOE is the world's largest flat-panel display supplier. Korean companies have moved up into ultra-premium OLED and rollable displays.

## Apple and the panel suppliers

Apple buys OLED screens for the iPhone and did not want to depend on Samsung Display alone. It gave funding and engineering support to LG Display and to China's BOE so that three suppliers would compete on price.

BOE has had quality-control setbacks and patent lawsuits from Samsung. As a result, Apple's flagship and Pro models still rely mainly on Samsung Display and LG Display.

## The pattern

In each era, the leader of the previous technology was slow to move, because the old product was still profitable. The newcomer had nothing to protect and invested heavily.

| Era | Leader that hesitated | Challenger that invested |
|---|---|---|
| CRT to LCD | Japan (Sony, Panasonic) | South Korea (Samsung) |
| LCD to OLED | Samsung, Sony, Panasonic | LG |
| LCD today | South Korea | China (BOE, TCL, Hisense) |

The technology that may come after OLED is covered next: [MicroLED and the Mass Transfer Problem](/blog/microled-mass-transfer-problem).
