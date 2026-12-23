---
layout: page
title: "Crew Orbiter 1"
permalink: /careers/01/crafts/crew-orbiter-1/
---

**Crew Orbiter 1** was the one-seat capsule launcher that took the first kerbal into orbit in Career 1 and brought the kerbal home alive. A 24-part vehicle with a Thumper booster and a Swivel second stage, it flew uncrewed first, to prove the whole trip, and then crewed with the pilot [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/). Both flights were flown by Jack G on 23 December 2026. The crewed flight reached an orbit of 82.2 by 77.8 km and landed on land at 0.2 m/s with no part lost.

| Crew Orbiter 1 | |
| --- | --- |
| Function | First crewed orbital flight of the career, flown uncrewed first |
| Version | v1 |
| Country of origin | Kerbin (Kerbal Space Center) |
| Mass | 16.38 metric tons at lift-off |
| Height | not recorded |
| Parts | 24 |
| Cost | K$6,705 by the build tool; K$6,740 with the kerbal aboard (K$ is the Kerbal dollar) |
| Delta-v | 3,680 m/s in vacuum (Thumper 970, Swivel 2,710) |
| Lift-off thrust-to-weight | 1.56 |
| Stages | 4: the Thumper, the decoupler and the Swivel, the pod's decoupler, the parachutes |
| Crew | 1 (pilot Jebediah Kerman) on the crewed flight; none on the uncrewed proof flight |
| Launch site | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad), level 1 |
| Built in | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building), level 1 |
| Launch history | 2 live flights (uncrewed proof, then crewed), 1 short pad session, 2 practice round trips and 6 abort tests in the simulator |
| Outcome | Success: in orbit at 82.2 by 77.8 km, landed on land at 0.2 m/s, no part lost, recovered |
| Flown in | [Step 6: the first crewed orbit](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-orbit/) |

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-06-crew-orbiter-1-vab-side.png" alt="Crew Orbiter 1 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Side view in the Vehicle Assembly Building.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-06-crew-orbiter-1-vab-3q.png" alt="Crew Orbiter 1 in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>Three-quarter view.</figcaption>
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

No contract asked for a crewed orbit: the "Orbit Kerbin!" contract had already been completed by the uncrewed probe [Orbiter 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/orbiter-1/). The reason was the career's own: a crewed orbit is the first step to bigger crews, and the first time a kerbal's life is at stake. A lost kerbal never comes back in Career 1. The rule for the flight was therefore that the same craft flies uncrewed first, and a crew rides only a launcher that has already made the whole trip.

The launcher is the Thumper and Swivel line first flown by Orbiter 1. The practice runs of [Orbiter 2](/ksp-ai-bridge-on-lmp/careers/01/crafts/orbiter-2/) had shown that a full-power Thumper tumbled at Mach 1.0 to 1.2, so the tumble had to be designed out before a crew rode it. The Astronaut Complex stayed at level 1, so there was no spacewalk and no flag in orbit; nothing before the [Mun](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds) needed level 2.

## Design

Crew Orbiter 1 was built from the top in these groups:

- Control: a [Probodobodyne Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core, so the same craft could fly uncrewed for the proof flight; a [Small Inline Reaction Wheel](https://wiki.kerbalspaceprogram.com/wiki/Small_Inline_Reaction_Wheel) to point the de-orbit burn and the entry attitude; and a [Mk1 Command Pod](https://wiki.kerbalspaceprogram.com/wiki/Mk1_Command_Pod) with one seat.
- Electrics: one [Z-100 Rechargeable Battery Pack](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack), added after a practice run ended with 5 % of its electric charge left at touchdown. The wheel, the probe core and the pod all draw power.
- Landing: a symmetric pair of [Mk2-R Radial-Mount Parachutes](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) at 0 and 180 degrees, placed away from the pod's hatch, and a [Heat Shield (1.25m)](https://wiki.kerbalspaceprogram.com/wiki/Heat_Shield_%281.25m%29) with 200 units of ablator. The Stayputnik has no top attachment point, so the Mk16 parachute could not go on top.
- Separation: two [TD-12 Decoupler](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) units. One separates the pod from the rest before entry, shield first; the other separates the second stage.
- Second stage: five [FL-T200 Fuel Tanks](https://wiki.kerbalspaceprogram.com/wiki/FL-T200_Fuel_Tank) and one [LV-T45 "Swivel" Liquid Fuel Engine](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine), which also does the de-orbit burn.
- First stage: one [BACC "Thumper" Solid Fuel Booster](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster) at full thrust.
- Stability: eight [Basic Fins](https://wiki.kerbalspaceprogram.com/wiki/Basic_Fin), four on the Thumper and four on the lowest tank. Without the fins on the lowest tank the second stage was "unstable" by 0.47 m; with them it was "stable" in every stage (0.7 m margin at Mach 1 with the Thumper full, 0.76 to 0.84 m with the Swivel stage).

The research behind the craft was 153 science in all: Engineering 101, Basic Rocketry, Survivability (heat shield, Mk2-R parachutes), Basic Science (probe core, battery), General Rocketry (Thumper, FL-T200), Flight Control (reaction wheel) and Stability. The craft used 24 of the 30 parts the Vehicle Assembly Building at level 1 allows and 16.38 of the 18 metric tons of the Launch Pad.

Aborts were designed around the buildings: the Vehicle Assembly Building at level 1 has no action groups, and no launch escape part was researched. An abort was one flight plan of two steps run 0.1 seconds apart: decouple the pod, then open all parachutes, after the ascent program is stopped. There is no abort from orbit, because the pod has no engine, so the Swivel stage must do the de-orbit burn before the pod leaves.

## Testing and outcomes

### Simulator

Six aborts were flown in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/): at 170 m (31 m/s, 1.4 g), 2,100 m, 7,000 m (the last point with the Thumper still burning), 10,100 m (coasting), 20 km (with the Swivel burning, 3.44 g) and 45 km (after the Swivel burn). All six passed: parachutes fully open at least 500 m above the ground, touchdown at 4.2 m/s or less, no part destroyed. The tests were run in the simulator only, and not from the pad itself, because the abort needs the engine to lift the stack first.

Two practice round trips were flown in the simulator from 06:40 to 07:25 UTC (22:40 to 23:25 PST on 22 December; the simulator keeps its own Kerbin clock, so there is no Kerbin date). Both reached an orbit of 84.0 by 80.1 km. In round trip 1 the de-orbit burn was 43.9 m/s retrograde, the entry heat peaked at 48 % and the parachutes were staged too high (15.6 km, 430 m/s, 7.36 g at the opening); the touchdown was at 0.2 m/s in the sea. In round trip 2 a planned correction of 95 m/s gave a periapsis of 54.5 km, the heat peaked at 45.8 %, the parachutes were staged at 8.6 km and 262 m/s, and the touchdown was at 0.8 m/s on land, 14 km west of the aim. The runs taught three things: stage the parachutes near 8 km, not 15; set the retrograde attitude hold again after each warp; and expect the pod to separate about 100 seconds before the air.

### Live flights

**Uncrewed proof.** Jack G rolled the craft out with no crew and launched at 07:35:12 UTC (23:35:12 PST on 22 December; Year 1, Day 1, 04:41 on the Kerbin clock). The orbit was 84.2 by 80.0 km, reached 229 seconds after launch, with 275 m/s left. A de-orbit burn of 89.4 m/s brought the periapsis to 56.2 km. The pod separated at 08:02 UTC (00:02 PST on 23 December; Year 1, Day 1, 05:08), about 100 seconds before the air. The entry heat peaked at 445 °C (833 °F, 718 K), 59.8 % of the part's limit (limit 927 °C / 1,700 °F), from the percentage, on the battery. The parachutes were staged at 8,105 m and 253 m/s and fully open 998 m above the ground, and the pod landed on land at 0.3 m/s, 9 km west of the prediction. It was recovered at 08:16:30 UTC (00:16:30 PST on 23 December; Year 1, Day 1, 05:22), and the flight earned a first-time award for the return from orbit.

**A short pad session.** At 08:17:57 UTC (00:17:57 PST on 23 December; Year 1, Day 1, 05:24) the craft was rolled out with Jebediah Kerman aboard, and at 08:18:42 UTC (00:18:42 PST; Year 1, Day 1, 05:25) it was recovered from the pad with a full refund. It never lifted off: a wait of half an hour would have drained the probe core's charge (about 0.03 units a second, a full hour about 100 of the 160), and Margaret H needed the pad. Jebediah went back on the roster.

**Crewed flight.** The go rested on three points: the simulator landings of the same probe stage had not broken in five tries; the uncrewed proof had landed upright at 0.3 m/s; and the craft has no clipped parts and carries two parachutes, after the loss of Orbiter 2 (R4-387). Jack G launched Jebediah Kerman, level 0 with 1 experience, at 08:38:02 UTC (00:38:02 PST on 23 December; Year 1, Day 1, 05:49 on the Kerbin clock).

An automatic abort watcher ran beside the ascent. It fired falsely at 82.3 seconds, about 30 km up: the nose was 16 degrees off the airflow at 4.12 kPa, which is inside the craft's normal swing in the gravity turn at Mach 3.5. The first step stopped the ascent, but the decoupling step failed, because it named the pod's decoupler by a part id read on the pad and part ids are new at every launch (R4-388, not a fault in the tool). Nothing separated and Jebediah stayed at 0.03 g. Jack G restarted the ascent at once from 43 km and dropped the watcher for the rest of the flight.

The orbit was 82.2 by 77.8 km, reached 228 seconds after launch, with 227 m/s left. The de-orbit burn was 78.8 m/s, to a periapsis of 57.0 km. The entry heat peaked at 416 °C (781 °F, 689 K), 57.4 % of the part's limit (limit 927 °C / 1,700 °F), from the percentage, on the battery, and the sampled g was at most 2.72. The parachutes were staged at 8,205 m and 259 m/s and fully open 995 m above the ground, and the pod hung straight under the pair. The pod landed on land at -0.053 / -78.217 at 0.2 m/s, with 98.5 of 160 units of charge and 170.8 of 200 units of ablator left, and no part lost. It was recovered at 09:18:49 UTC (01:18:49 PST on 23 December; Year 1, Day 2, 00:29 on the Kerbin clock). Jebediah Kerman was promoted to level 1 with 2 experience. The pilot's g budget used was 6.9 %, against the limit of 25 % that was set. The recovery paid K$2,599 (K$2,568 at the uncrewed recovery). The command-by-command record is in the flight log of Step 6.

## Fate

Recovered after the uncrewed proof and again after the crewed flight. The craft file stays on the site as version 1.

## Versions

| Version | Date | Change | Flights |
| --- | --- | --- | --- |
| v1 | 2026-12-23 | As flown: Stayputnik and Mk1 pod, one battery, a symmetric pair of Mk2-R parachutes, eight fins | 2 live, 1 pad session, 2 practice round trips and 6 abort tests in the simulator |

Later versions will be listed here, each with its own craft file.

## See also

- [Step 6: the first crewed orbit](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-orbit/), the mission article
- [The craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/)
- [How we test: the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/)
- [Flea Hop 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/flea-hop-1/), the career's first crewed craft

## References

1. [Step 6: the first crewed orbit](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-orbit/), the mission article, with the simulator runs, the flight log and the funds record.
2. [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/), with the Kerbal Space Program wiki page for every part.
3. Craft file: [Crew-Orbiter-1-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Crew-Orbiter-1-v1.craft). Save it as `Crew Orbiter 1.craft` in your save's `Ships/VAB` folder.
