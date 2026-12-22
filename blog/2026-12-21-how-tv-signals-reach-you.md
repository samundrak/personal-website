---
title: "How TV Signals Reach You: Broadcast, Satellite, Cable and Digital"
slug: how-tv-signals-reach-you
date: 2026-12-21
author: samundrak
author_title: JavaScript Dev
author_url: https://github.com/samundrak
author_image_url: 
 https://avatars1.githubusercontent.com/u/3079452?s=460&u=e5bd48488cb71b665ea5403192c6b8a963644a08&v=4
tags: [technology, television, wireless, how-it-works]
---

import ThemedImage from '@theme/ThemedImage';

A television picture can reach a home in three ways: through the air from a tower, from a satellite in orbit, or through a cable. All three start with the same idea, which is to put the picture onto a wave. This post follows each route and then explains how the cable built for television ended up carrying the internet.

<!-- truncate -->

This is the first post in a series on wireless and signals. What the set does with the signal once it arrives is covered in [How a CRT TV Painted a Picture Line by Line](/blog/how-crt-tv-painted-picture-line-by-line).

<ThemedImage alt="Diagram: broadcast, satellite and cable routes from source to television" sources={{light: '/images/tech-history/tv-signal-routes.svg', dark: '/images/tech-history/tv-signal-routes-dark.svg'}} />

## Over the air: sending

### 1. Modulation

Sound and picture from the studio cannot travel far on their own. They are placed onto a high-frequency radio wave called a carrier wave. In analog television, the audio was carried using FM and the video brightness and colour using AM.

### 2. Amplification and filtering

Industrial amplifiers boost the wave to 100,000 watts or more. Filters keep it inside its assigned channel band, in the VHF or UHF range.

### 3. Radiation

An alternating current makes electrons move back and forth in the broadcast tower's antenna. That movement radiates electromagnetic waves outward at the speed of light.

## Over the air: receiving

1. **Antenna.** The passing wave pushes and pulls electrons in the roof antenna. This creates a tiny electrical copy of the original signal.
2. **Tuner.** The tuner filters out every other channel and keeps the selected frequency.
3. **Demodulator.** It strips away the carrier wave and separates the raw audio and video voltages.
4. **Synchronisation.** The audio drives the speaker cones. Sync pulses guide the display circuitry to paint the video line by line.

## How can hundreds of antennas receive the same wave?

It seems as if a wave caught by one antenna should be used up. It is not, because a radio wave is not a bullet that hits one target.

A radio wave is an expanding ripple in the electromagnetic field, like the ripples from a rock dropped in a pond. When the wave passes a metal antenna, the antenna absorbs only a microscopic fraction of a percent of its energy, enough to produce a tiny current. The rest of the wave carries on and washes over millions of other antennas at the same time.

## From space: satellite TV

| Step | What happens |
|---|---|
| Uplink | A ground uplink centre beams compressed digital channels into space on high-frequency Ku and Ka band microwaves (12 to 18 GHz). |
| Geostationary orbit | The satellite sits 35,786 km (22,236 miles) up. At that height it orbits at the same rate the Earth rotates, so it stays over one spot and home dishes never need to move. |
| Transponder and downlink | Transponders on the satellite shift the frequency, amplify the signal using solar power, and beam a wide "footprint" covering a continent back down. Parabolic home dishes focus the waves onto an LNBF receiver. |

## Through a wire: cable TV

Cable television avoids the air completely.

1. **Master headend.** A central facility collects hundreds of satellite, local and premium feeds.
2. **Multiplexing.** More than 200 channels are stacked into distinct frequency slots inside one combined signal.
3. **Fibre-optic backbone (HFC).** Electrical signals are converted into pulses of laser light that travel through glass fibre across cities, with no weather static.
4. **Neighbourhood optical node.** On street poles, the light pulses are converted back into electrical radio-frequency signals.
5. **Shielded coaxial drop.** The signal enters the home on a copper core wrapped in an insulator and woven aluminium or copper shielding. The shielding blocks outside radio interference and lightning noise.

## Digital TV: more channels in the same space

Old analog television needed an entire 6 MHz radio channel for one fuzzy standard-definition broadcast.

Digital TV (DTV) changes three things:

- Video is converted into binary ones and zeros.
- MPEG-2 or H.264 compression sends only the pixels that change between frames.
- Multiplexing slices the same 6 MHz band into several sub-channels, for example 4.1 in HD, 4.2 for weather and 4.3 for classics.

One slot of spectrum that used to carry one fuzzy channel now carries several sharp ones.

## From video pipes to broadband

Cable companies noticed that their shielded coaxial lines had a great deal of unused bandwidth.

Two changes turned the TV network into an internet network:

- **DOCSIS.** A two-way standard that splits the cable into downstream and upstream lanes.
- **Shutting down analog channels.** Analog TV used a lot of bandwidth. Switching those channels off freed the space.

Cable operators converted more than 80% of their capacity to high-speed broadband internet and IPTV. The wire installed to deliver television became the main internet connection for many homes.

## Summary

| Route | Medium | Main advantage |
|---|---|---|
| Broadcast | Radio waves from a tower | No wire, reaches every antenna in range |
| Satellite | Microwaves from orbit | Covers a continent from one transmitter |
| Cable | Fibre and coaxial wire | No weather interference, large capacity |

All three do the same thing. They put information onto a wave and take it off again at the other end. The next post explains the wave itself: [Radio Waves for Beginners](/blog/radio-waves-frequency-wifi-phone-tower).
