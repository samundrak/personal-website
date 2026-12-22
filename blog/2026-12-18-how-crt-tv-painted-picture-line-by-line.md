---
title: "How a CRT TV Painted a Picture Line by Line"
slug: how-crt-tv-painted-picture-line-by-line
date: 2026-12-18
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [technology, displays, television, how-it-works]
---

import ThemedImage from '@theme/ThemedImage';

A CRT television has no pixels that switch on and off the way a modern screen does. It has a beam of electrons that draws the picture from left to right and top to bottom, so fast that the eye sees a complete moving image. This post follows the signal through the set in five steps.

<!-- truncate -->

This is part of a series on screens and television. The previous post is [MicroLED and the Mass Transfer Problem](/blog/microled-mass-transfer-problem). For a comparison of CRT with later screens, see [CRT, LCD, OLED: How Each Works and Who Bet on It](/blog/crt-lcd-oled-how-they-work-who-bet).

## The five steps

<ThemedImage alt="Diagram: side view of a CRT with electron guns, deflection yoke and phosphor screen, and front view of the scan lines" sources={{light: '/images/tech-history/crt-scan.svg', dark: '/images/tech-history/crt-scan-dark.svg'}} />

```text
antenna/cable -> tuner -> electron guns -> deflection yoke -> phosphor screen -> your eye
```

### 1. Receiving and decoding the signal

The picture arrives as an analog voltage wave, by radio or by cable. A tuner inside the set decodes that wave into three kinds of information:

- **Video:** how bright each point should be
- **Colour:** the red, green and blue components
- **Sync pulses:** timing signals that act as a metronome and tell the set when a new line and a new frame begin

How the wave gets to the antenna in the first place is covered in [How TV Signals Reach You](/blog/how-tv-signals-reach-you).

### 2. The electron gun

At the narrow back neck of the glass tube sit heated metal cathodes. A colour set has three guns, one each for red, green and blue.

When heated, the cathodes release electrons. The guns fire these forward as continuous, invisible streams toward the front of the tube.

### 3. Magnetic steering

Left alone, the beams would hit the centre of the screen and stay there. Around the neck of the tube are heavy copper coils called the deflection yoke.

The coils produce magnetic fields that change very rapidly. These fields bend the electron beams and steer them left to right across the screen, then down a little, then left to right again, from the top of the screen to the bottom.

The sync pulses from step 1 keep this steering in time with the incoming picture.

### 4. Lighting the phosphors

The inside of the front glass is coated with millions of microscopic phosphor dots in red, green and blue.

A phosphor dot glows the instant electrons strike it. A stronger beam gives a brighter glow. Each of the three beams lights its own colour of dot, and the mix of the three makes every other colour.

### 5. The illusion of motion

At any instant, the beams are lighting only a tiny spot. A full picture is never on the screen at once.

The beams scan the entire screen 30 to 60 times every second. Two effects turn this into a steady image:

- **Phosphor persistence:** each dot keeps glowing for a moment after the beam has moved on.
- **Persistence of vision:** the human eye holds on to an image briefly.

Together they join the glowing lines into smooth moving video.

## The parts at a glance

| Part | Job |
|---|---|
| Tuner | Splits the incoming wave into video, colour and sync |
| Cathodes / electron guns | Produce and fire the electron beams |
| Deflection yoke | Steers the beams with magnetic fields |
| Phosphor coating | Turns electron hits into visible light |
| Sync pulses | Keep the scanning in step with the broadcast |

## Why CRTs were so big and heavy

The design explains the shape of old televisions.

- The tube is a vacuum, so the glass has to be thick enough to hold against air pressure.
- The guns need distance from the screen so the beams can be bent far enough to reach the corners. A wider screen needs a deeper tube.
- The deflection yoke is made of heavy copper coils.

A 40-inch CRT ended up as a boxy unit of about 300 pounds. LCD removed the gun and the distance, which is why flat screens became possible.

## A note on the design

A CRT is an analog device from end to end. The incoming voltage controls the beam strength directly, and the timing pulses control the steering directly. Nothing in the path stores a frame.

It also depends on a limitation of human sight. The picture exists only because the eye is too slow to see the single moving spot.

The people who worked this out, starting in the 1890s, are the subject of the next post: [Who Invented Television, and How the First Viewers Reacted](/blog/who-invented-television-first-reactions).
