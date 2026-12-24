---
layout: page
title: "B3U4"
permalink: /careers/01/crafts/b3u4/
---

**B3U4** was the uncrewed twin of the crewed Mun lander B3C3: a 36-part, multi-stage lander with a probe core in place of a pilot, built to prove with no one aboard the whole profile that a crewed lander will fly. Directed by Senior Flight Director Jack G in a live flight, rolled out on Y1 D39 01:40 and recovered on Y1 D41 05:25, it climbed to orbit, transferred to the [Mun](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds), captured, landed 0 m from the chosen spot, lifted off to a low orbit, came home and splashed down at sea under parachutes. It earned four first-time awards. The descent stage ran dry and was dropped at about 3 km, so the proof counts only for what it flew. (K$ is the Kerbal dollar.)

| B3U4 | |
| --- | --- |
| Function | Uncrewed proof of the crewed Mun lander profile: landing, lift-off and return |
| Version | v1 |
| Country of origin | Kerbin (Kerbal Space Center) |
| Mass | 53.83 metric tons at lift-off |
| Height | not recorded |
| Parts | 36 |
| Cost | K$30,100, paid at roll-out |
| Delta-v | 3,533 m/s left in the first orbit (81.6 by 78.9 km); total in a vacuum not recorded |
| Stages | not recorded as a count: climb stages (two Skipper tanks), transfer stage, descent stage, pod stage |
| Crew | None |
| Launch site | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad), level 2 |
| Built in | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building), level 2 |
| Launch history | 1 live flight (Y1 D39); the simulator runs were flown with the twins B3U3 and B3C3 |
| Outcome | Whole profile flown and recovered; the descent stage was dropped at about 3 km, and the pod stage landed on the bell of its return engine at 0.5 m/s |
| Flown in | [Mission 12: the uncrewed Mun lander proof](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof/) |

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-12-b3u4-editor.png" alt="B3U4 in the Vehicle Assembly Building: a tall stack with a launch escape tower on top, the lander stages in the middle and two large tanks below">
  <figcaption>B3U4 in the Vehicle Assembly Building just before roll-out, with the builder's part list and stage list showing.</figcaption>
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

The crewed lander B3C3 was to fly only after an uncrewed proof. B3U4 has the same stack as B3C3, so what it flies is what a crew would fly, and a probe core in place of a pilot lets it fly with no one aboard. The profile to prove was: climb to orbit, transfer to the Mun, capture, land on a checked flat spot, lift off again to a low orbit, come home and land at sea under parachutes. Jack G chose the flat spot at latitude -1.73, longitude 130.29, where the terrain tool reads a ground slope of 2 degrees.

The planned stage budget for the profile was a transfer of 855 m/s, a capture of 280, a landing of about 726, an ascent of about 675 and a return burn of about 333, which is 2,888 m/s after reaching low Kerbin orbit, with a 10 % margin as the bar. No contract was accepted: the contract "Explore the Mun" was no longer on offer, so the funds of the flight came from the world firsts and from the recovery.

The craft needed a [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) at level 2 (K$50,000: limits 140 metric tons and 36 m) and a [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) at level 2 (K$225,000: 255 parts), both bought at the start of the flight.

## Design

The design is a tall stack with a launch escape system on top. The lift-off [thrust-to-weight ratio](https://wiki.kerbalspaceprogram.com/wiki/Thrust-to-weight_ratio) is 1.08 at 570 kN. From the top:

- **Launch escape system:** a Launch Escape System on a decoupler. It is there for the crewed twin; on B3U4 it served only as a test of its limiter (set to 65 % at 200 m) and of its jettison at 30 km.
- **Control and return:** the Mk1 Command Pod, the OKTO probe core, a 1.25 m heat shield, two [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) parachutes and one Z-100 battery. This is the part that comes home. The design called for the RC-001S probe core, which is not researched on the career, so the OKTO flew in its place.
- **Pod stage:** an FL-T400 tank and an [LV-909 "Terrier"](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine) engine, on a TD-12 decoupler: the return engine.
- **Descent stage:** an FL-T400 tank and an LV-909 "Terrier", five LT-1 landing legs, the SC-9001 Science Jr., a Mystery Goo and a 2HOT thermometer: the landing, and the instruments that were to stay on the Mun.
- **Transfer stage:** an FL-T400 tank and an LV-909 "Terrier": the transfer burn and, in the plan, the capture.
- **Climb:** two Rockomax X200-32 tanks with two RE-I5 "Skipper" engines, a Rockomax adapter, one TD-25 decoupler and four Basic Fins.

By the craft file the 36 parts are: the Mk1 Command Pod, the OKTO probe core, the Launch Escape System, the 1.25 m heat shield, two Mk2-R parachutes, one Z-100 battery, three FL-T400 tanks and three LV-909 "Terrier" engines, five TD-12 decouplers, five LT-1 landing legs, the Science Jr., the Mystery Goo, the 2HOT thermometer, two Rockomax X200-32 tanks, two RE-I5 "Skipper" engines, a Rockomax adapter, one TD-25 decoupler and four Basic Fins. Mass of each part: not recorded.

## Testing and outcomes

### Simulator

B3U4 itself was not flown in the simulator. The same profile was flown first in the simulator with the twin B3U3, an offline copy of the career with the same stack and the RC-001S core. It landed 1 m from the chosen spot at 1.5 m/s, lifted off, returned and splashed down at 1.7 m/s, about 22 km west of the aimed point under the canopies; electric charge fell from 164.8 to 42.4 on the pod stage at 580 m above the sea. A separate set of simulator aborts on B3C3 (pad, 10 to 60 km, and two aborts during the Mun descent at 2.2 km and 236 m above the ground) all passed.

Two things the simulator did not show. The simulator runs of B3U3 and B3C3 had also released the descent stage on the way down, and nobody noticed until the live flight. And the OKTO core was never flown there; it caused no trouble in the climb, in the warps (about 2 units of electric charge per hour) or in the pointing.

### Live flight

Jack G launched B3U4 alone, on Y1 D39 01:40, with the ascent program to 80 km. The escape-system limiter was set to 65 % at 200 m (flight time 13.9 s) and the escape system was jettisoned at 30 km (flight time 144.7 s). The nose stayed within 6.5 degrees of the airflow, with no tumble. The hottest part during the climb reached 69.0 % of its limit (the part was not recorded). The orbit was 81.6 by 78.9 km at an inclination of 0.1 degrees, with 3,533 m/s left (bar 3,177).

The transfer node was 855.2 m/s (859.6 flown). The craft entered the Mun's sphere of influence on Y1 D40 03:28, and the capture burn of 280.3 m/s gave an orbit of 15.7 by 15.7 km at an inclination of 2.16 degrees, with 2,393 m/s left against a bar of 2,062. The landing program aimed at latitude -1.73, longitude 130.29: a de-orbit burn of 48.0 m/s, then a braking burn from 21.6 km away at 557 m/s. The Terrier ran dry 20 seconds into the braking burn. The landing program fired the next stage, which carried the decoupler under the pod stage, and the descent stage with the legs and instruments came off at about 3 km. The pod stage landed on the bell of its own return engine on Y1 D40 05:51: 0 m from the aim at 0.5 m/s down and 0.1 m/s sideways, 1.3 degrees from upright, on a 2 degree slope, at 3,660 m above sea level, with 1,640 m/s left.

The lift-off from the Mun reached an orbit of 15.6 by 14.0 km (679 m/s used, 961 m/s left). The return burn was 312.2 m/s. The planner's prediction before the burn put the landing on dry land (the Highlands), so an aim burn of 6.41 m/s moved it to the sea, with 643 m/s left (22 % of the 2,888 m/s need). Entry was at 2,972 m/s. The parachutes came out at 17.6 km and 358 m/s (2.3 g) and were fully open at 99 m/s and 998 m. B3U4 splashed down at 0.40 N, 68.52 W at 3.5 m/s, peak 7.6 g, on Y1 D41 05:23, and was recovered on Y1 D41 05:25. The hottest reading at entry was the heat shield skin at 58.5 % of its 3,300 K limit: 1,930 K = 1,657 °C = 3,014 °F, a direct reading (the limit is 3,300 K = 3,027 °C = 5,480 °F). The flight ran 13 warps, one flight plan and no manual takeover. The mission page holds the flight log, command by command.

The four world firsts were Suborbit (Mun), Landing (Mun), Return from the surface (Mun) and Return from orbit (Mun). Science rose from 69.8 to 107.8 (+8 from the four firsts and +30 at recovery); reputation rose from 197.7 to 215.6 (+17.9). The instruments did not stay on the Mun with the craft, so no readings were taken there.

Why the descent stage ran dry: the fuel split between the stages. The transfer stage had about 375 m/s taken from it already by the end of the climb, leaving 278 m/s of its 653. The transfer burn then used 278 m/s from that stage and 577 m/s from the descent stage. The capture (280 m/s) and the de-orbit burn (48 m/s) came from the descent stage too: 905 m/s asked of a stage that held 884. A crew would have been sitting on an engine bell.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Launch Pad level 2 and Vehicle Assembly Building level 2, bought before the roll-out | -K$275,000 | Y1 D39 01:39 |
| Rolling B3U4 out to the pad | -K$30,100 | Y1 D39 01:40 |
| First-time award (Suborbit, Mun) | +K$26,000 | Y1 D40 05:48 |
| First-time award (Landing, Mun) | +K$31,200 | Y1 D40 05:51 |
| First-time awards: Return from the surface (Mun), then Return from orbit (Mun) | +K$31,200 and +K$24,960 | Y1 D41 05:23 |
| Recovery of B3U4 | +K$2,211 | Y1 D41 05:25 |
| **Net for the flight, without the buildings** | **+K$85,471** | |
| **Net with the two buildings** | **-K$189,529** | |

## Fate

Recovered after a full Mun landing and return. B3U4 proved the route, the planning tools and the clocks, but not a landing on legs, so it does not clear B3C3. The design is being reworked before any crew flies. In the simulator a re-fueled version (a larger descent tank, a fuller transfer stage, two extra boosters for the climb, 40 parts, 70.8 metric tons) landed on its legs with the descent stage still attached, lifted off by releasing it, and returned, with 785 m/s left. It then fell over on a 6.5 degree slope, so a wider and lower descent stage is the next design. No live flight of it has been made yet.

## Versions

| Version | Date | Change | Flights |
| --- | --- | --- | --- |
| v1 | Y1 D39 | The design as flown: 36 parts, OKTO probe core, three Terrier stages, five landing legs, two Skipper engines for the climb | 1 live |

Later versions will be listed here, each with its own craft file.

## See also

- [Mission 12: the uncrewed Mun lander proof](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof/), the mission article, with the flight log and the funds record
- [The craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/)
- [Mun Orbiter A](/ksp-ai-bridge-on-lmp/careers/01/crafts/mun-orbiter-a/), the first craft to orbit the Mun, flown in [Mission 10](/ksp-ai-bridge-on-lmp/careers/01/mun-orbiter/)
- [Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/crafts/science-sounding-2/), flown in [Mission 11](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/), the mission before this one
- [Apollo Lunar Module](https://en.wikipedia.org/wiki/Apollo_Lunar_Module) on Wikipedia, for the kind of craft

## References

1. [Mission 12: the uncrewed Mun lander proof](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof/), the mission article.
2. [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/), with the Kerbal Space Program wiki page for every part.
3. Craft file: [B3U4-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/B3U4-v1.craft). Save it as `B3U4.craft` in your save's `Ships/VAB` folder.
