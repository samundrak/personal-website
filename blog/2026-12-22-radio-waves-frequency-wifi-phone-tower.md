---
title: "Radio Waves for Beginners: Frequency, 2.4 vs 5 GHz, and How a Phone Reaches a Tower"
slug: radio-waves-frequency-wifi-phone-tower
date: 2026-12-22
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [technology, wireless, how-it-works, wifi, mobile]
---

import ThemedImage from '@theme/ThemedImage';

Wi-Fi, phone calls, television and Bluetooth all use radio waves. The terms around them, such as GHz, bands, channels and spectrum, are used all the time and explained rarely. This post starts from the discovery of radio waves and works up to how a small battery-powered phone can talk to a tower miles away.

<!-- truncate -->

This is part of a series on wireless and signals. The previous post is [How TV Signals Reach You](/blog/how-tv-signals-reach-you).

## Before radio

Long-distance messages once depended on line of sight: smoke, mirrors (heliographs) and optical telegraph towers. In the 1830s and 1840s, Samuel Morse's wired electrical telegraph replaced them.

## Who found radio waves

- **1864, James Clerk Maxwell.** The Scottish physicist proved mathematically that oscillating electric charges radiate invisible electromagnetic waves that travel at the speed of light.
- **1886 to 1889, Heinrich Hertz.** The German physicist proved it physically in a series of experiments, with the key papers published in 1887 and 1888. He used a high-voltage spark transmitter and a copper detector ring with a microscopic gap.

Hertz also found a way to "see" the waves. In a dark room he watched tiny 0.01 mm sparks jump across his copper loop. He reflected the waves off a zinc wall to form standing waves, then walked across the lab with a ruler, mapping where the sparks were bright (wave crests) and where they vanished (nodes). He also bent the waves through asphalt prisms.

## Speed and frequency

Radio waves are electromagnetic radiation, the same phenomenon as light. They travel at about 299,792 km per second (186,000 miles per second). That is 7.5 times around the Earth in one second.

**Frequency** is the number of wave ripples that pass a point each second. It is measured in hertz (Hz). A 2.1 GHz signal means 2.1 billion ripples per second.

Frequency also sets the physical size of each ripple, and that explains most of how a signal behaves.

| | Low frequency (600 to 900 MHz) | High frequency (3.5 to 28 GHz and above) |
|---|---|---|
| Wave size | Long, from a beach ball to a car | Tiny, like a coin or fingernail |
| Range | 5 to 15 miles | Short |
| Walls | Passes through concrete easily | Blocked by walls, hands or rain |
| Data | Lower speeds | Very high speeds |

## Where does the wave go in a room?

In a room with a 10-foot ceiling, 2.4 GHz and 5 GHz waves do not sit at a particular height. They expand outward from the router as a 3D bubble that fills the whole room, passing through furniture, walls and people.

- **2.4 GHz:** each ripple is about 12 cm long. It is large enough to pass through doors and walls into the next room.
- **5 GHz:** each ripple is about 6 cm long. It carries far more data in the same room and is easily blocked when a door is closed.

<ThemedImage alt="Diagram: a 2.4 GHz wave with 12 cm ripples passing through a wall, and a 5 GHz wave with 6 cm ripples mostly blocked" sources={{light: '/images/tech-history/wifi-wavelengths.svg', dark: '/images/tech-history/wifi-wavelengths-dark.svg'}} />

## The 2.4 GHz unlicensed band

The band from 2.400 to 2.4835 GHz was opened as free public spectrum by the FCC in 1985. Regulators gave it away because microwave ovens operate at 2.45 GHz and leak static, which made the band unattractive to the military and to TV broadcasters.

Think of it as a free public highway that anyone may use without a licence. It is divided into 11 narrow lanes, called channels. Wi-Fi signals are wider than one lane and spill into the neighbouring ones. Only channels 1, 6 and 11 do not overlap.

Wi-Fi, Bluetooth, Zigbee devices, baby monitors and drones all share this highway. When several transmit in the same lane at once, their signals collide. This is interference, and devices have to pause and send again. The 5 GHz and 6 GHz bands are newer and wider, with no microwave ovens in them. Wi-Fi 7 can use the 5 GHz and 6 GHz bands at the same time through Multi-Link Operation (MLO).

<ThemedImage alt="Diagram: the 11 overlapping channels of the 2.4 GHz band, with channels 1, 6 and 11 not overlapping" sources={{light: '/images/tech-history/wifi-24ghz-channels.svg', dark: '/images/tech-history/wifi-24ghz-channels-dark.svg'}} />

## How data sits on a wave

Modern wireless uses QAM (Quadrature Amplitude Modulation). It changes two properties of the wave together: its height (amplitude) and its timing shift (phase).

1024-QAM defines 1,024 distinct wave shapes. Each shape stands for 10 binary bits, so every ripple carries 10 bits.

## Wi-Fi and cellular compared

| | Wi-Fi | Cellular |
|---|---|---|
| Spectrum | Free, unlicensed (2.4, 5, 6 GHz), shared with neighbours | Licensed bands that carriers pay billions for |
| Power and range | Strict low power limits, about 100 feet | High power, 10 miles or more |
| Movement | Each router is an isolated bubble | Towers hand over calls at highway speed |
| Battery | A router 20 feet away needs very little power | Reaching a tower miles away needs much more |

## How a phone reaches a tower miles away

A phone runs on a 3.8 V battery. Four things make the link possible.

1. **The tower does most of the work.** Its grid-powered receivers can detect signals measured in picowatts, which are trillionths of a watt.
2. **Short waves suit small antennas.** 4G and 5G waves (800 MHz to 3.5 GHz) are only a few inches long, so millimetre-sized antennas inside the phone match them efficiently.
3. **Beamforming.** Several tiny antennas shift the timing of their signals to focus the outgoing wave toward the tower.
4. **Dynamic power.** The modem adjusts transmit power about 1,500 times per second. It uses around 1 milliwatt near a tower and rises to its legal maximum of 200 to 250 milliwatts only where the signal is weak.

### How the tower hears so well

- **Large aperture.** Tower panels are 4 to 8 feet tall. Like a wide bucket in the rain compared with a thimble, they collect far more energy than a phone antenna.
- **Low-noise amplifiers.** Mounted directly behind the panels and built from semiconductors such as gallium arsenide, they boost picowatt signals without adding heat noise of their own.
- **Combining several panels.** Each panel receives the wave at a slightly different moment. Computers combine the inputs so random static cancels out and the real signal adds up.

## Can someone listen to a call from the air?

In the 1980s and early 1990s, yes. Analog mobile calls could be heard with a radio scanner.

Modern 4G and 5G calls are protected in two ways.

- **Encryption.** Voice is converted to binary and encrypted before it leaves the phone's antenna. Anyone intercepting the wave receives unreadable noise. Only the connected tower has the matching key.
- **Rotating identities.** 5G hides the permanent SIM identity (IMSI) inside constantly changing encrypted aliases (SUCI), so an eavesdropper cannot tell which wave belongs to whom.

Legal wiretaps are done with a court warrant inside the carrier's wired core network, after the tower has decrypted the signal. They are not done over the air.

## Summary

A radio wave is a ripple moving at the speed of light. Its frequency sets its size, and its size decides how far it travels, what it passes through and how much data it carries. Low frequencies give range and high frequencies give speed, and Wi-Fi, cellular and television each use the part of the spectrum that suits what they need.
