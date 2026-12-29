---
layout: page
title: "Mun Outpost M6D"
permalink: /careers/01/crafts/mun-outpost-m6d/
---

**Mun Outpost M6D** is an uncrewed surface outpost of 68 parts on the pad, eight of them launch clamps, built to land on the Mun for a base contract. It is a new version of the [Mun Outpost M6](/ksp-ai-bridge-on-lmp/careers/01/crafts/mun-outpost-m6/) design of Mission 117: the same lander with two large batteries added, and its solar panel opened during the climb. Directed in a live flight by Flight Director Margaret H, it was rolled out at Y5 D414 05:02 for K$60,932.19, landed about 1.8 km from the outpost of Mission 117 and completed its contract at Y5 D417 00:06. It stays on the Mun. Nobody was aboard.

| Mun Outpost M6D | |
| --- | --- |
| Function | Uncrewed surface outpost for the Mun base contract: a landed vessel with an antenna, a docking port, a power generator and room for a crew of five |
| Version | v1 of the M6D version: the M6 lander with two large batteries added, flown with eight launch clamps |
| Country of origin | Kerbin (Kerbal Space Center) |
| Mass | 153.49 metric tons on the pad (the Flight Director's read of the saved craft file); 17.0 metric tons for the lander alone |
| Parts | 68 on the pad, eight of them launch clamps; 28 for the lander after the fairing and the upper stage had gone |
| Cost | K$60,932.19, paid at roll-out; K$1,600.00 came back for the eight clamps at lift-off |
| Delta-v | 1,827 m/s for the lander at the capture at the Mun, 1,798 m/s left after the landing (the Flight Director's figures) |
| Electricity | 1,110 units stored, against 310 in the M6 version |
| Crew | None; room for five, and no kerbal assigned |
| Launch site | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) |
| Launch history | 1 live flight (rolled out Y5 D414 05:02), rehearsals in the simulator |
| Outcome | Success: landed at latitude -0.0084, longitude -80.5070, contract paid at Y5 D417 00:06 |
| Flown in | [Mission 127: Mun Outpost M6D lands on the Mun and completes a new outpost contract](/ksp-ai-bridge-on-lmp/careers/01/mun-outpost-m6d/) |
| Craft file | [Mun-Outpost-M6D-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Mun-Outpost-M6D-v1.craft) |

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-127-landed.png" alt="Mun Outpost M6D standing in sunlight on the grey ground of the Mun, with its blue solar panel out, its legs and its shadow">
  <figcaption>Mun Outpost M6D in sunlight on the Mun, with its solar panel, its legs and its shadow, about Y5 D417 00:06.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-127-pad.png" alt="Mun Outpost M6D on the pad, held by its eight launch clamps">
  <figcaption>Mun Outpost M6D on the pad with its launch clamps, about Y5 D414 05:02.</figcaption>
</figure>

## Contents

1. [Background](#background)
2. [Design](#design)
3. [Testing and outcomes](#testing-and-outcomes)
4. [Fate](#fate)
5. [Versions](#versions)
6. [See also](#see-also)
7. [References](#references)

## Background

A base contract on the [Mun](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds) asks for a new vessel, launched after the contract was accepted, with an antenna, a docking port and a power generator, room for a crew of five, landed on the Mun and stable for 10 s. [Mission 117](/ksp-ai-bridge-on-lmp/careers/01/mun-outpost-m6/) completed one such contract with Mun Outpost M6, and a second one was accepted at Y5 D228 00:30. The program's rehearsals in the simulator found that the M6 version ran out of electricity on the way, with its solar panel still inside the fairing, so the craft was changed before it flew again. The flight ran on the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release), which lets an AI assistant fly the program's craft through tool calls, and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release), which lets two players share one career.

## Design

The lander is that of Mun Outpost M6, of 28 parts after separation here: a probe core, a Clamp-O-Tron docking port, a Cupola and a Hitchhiker cabin (together room for five), a Gigantor XL solar array, a Communotron 16 antenna, batteries, four RCS blocks and two monopropellant tanks, over a large S3-3600 tank with four Spark engines on a quad coupler and six LT-2 Landing Struts. The launcher has a Poodle upper stage and a fairing over the lander, and the stack stands on the pad in eight launch clamps. The full part list is in the craft file.

What changed from the M6 version:

- **Two large batteries were added.** The lander's stored electricity rises from 310 to 1,110 units.
- **The solar panel is opened during the climb.** It is opened about 135 s into the flight, right after the fairing has gone, so that the batteries charge for the rest of the trip.
- **The craft stands in eight launch clamps.** The M6 version flew without clamps.

Both electricity changes were needed: in the rehearsals the older version's electricity ran down to nothing with the panel still folded inside the fairing.

## Testing and outcomes

### Simulator

The rehearsals showed the older version running out of electricity, and showed that a correction of the transfer made straight after the burn costs far less than one made later. These are the program's and Margaret H's figures from the simulator.

### Live flight

Margaret H rolled the outpost out at Y5 D414 05:02 for K$60,932.19, and the eight launch clamps paid back K$1,600.00 at lift-off in the same minute. After a climb to 100.2 by 98.5 km, a transfer burn of 847 m/s and a correction of 0.12 m/s, and a capture burn of 266 m/s into 55.0 by 54.9 km, the lander waited in orbit for daylight at the site, with the Sun 60 degrees up. The landing was at 1 m/s down and 0 m/s sideways, 2 m from the aim and upright (the Flight Director's figures). The base contract completed at Y5 D417 00:06 by the server. The electricity read 1,110 of 1,110 units at all five checks.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the outpost out to the pad | -K$60,932.19 | Y5 D414 05:02 |
| Eight launch clamps paid back at lift-off | +K$1,600.00 | Y5 D414 05:02 |
| The base contract on the Mun completed | +K$191,099.99 | Y5 D417 00:06 |
| **Net of the flight** | **+K$131,767.80** | |

Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)). The mission page has the whole record: [Mission 127](/ksp-ai-bridge-on-lmp/careers/01/mun-outpost-m6d/).

## Fate

The outpost stands on the Mun at latitude -0.0084, longitude -80.5070 by the server's file, with its solar panel and antenna out, about 1.8 km from the outpost of Mission 117. Nothing was recovered.

## Versions

| Version | Date | Change | Flights |
| --- | --- | --- | --- |
| M6D v1 | Y5 D414 | A new version of the Mun Outpost M6 design: two large batteries added (1,110 units stored in place of 310), the solar panel opened during the climb, eight launch clamps. Craft file: [Mun-Outpost-M6D-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Mun-Outpost-M6D-v1.craft) | 1 live, rehearsals in the simulator |

The earlier version of the design is [Mun Outpost M6](/ksp-ai-bridge-on-lmp/careers/01/crafts/mun-outpost-m6/).

## See also

- [Mission 127: Mun Outpost M6D lands on the Mun and completes a new outpost contract](/ksp-ai-bridge-on-lmp/careers/01/mun-outpost-m6d/), the mission article
- [Mun Outpost M6](/ksp-ai-bridge-on-lmp/careers/01/crafts/mun-outpost-m6/), the earlier version of the design
- [The craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/)
- [Lunar lander](https://en.wikipedia.org/wiki/Lunar_lander) and [Space habitat](https://en.wikipedia.org/wiki/Space_habitat) on Wikipedia

## References

1. [Mission 127: Mun Outpost M6D lands on the Mun and completes a new outpost contract](/ksp-ai-bridge-on-lmp/careers/01/mun-outpost-m6d/), the mission article.
2. [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/), with the Kerbal Space Program wiki page for every part.
