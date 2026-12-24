---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: Y1 D189 01:10.** A short report, refreshed every hour while the run goes on: what Senior Flight Director Jack G, Flight Director Margaret H and Junior Flight Director Don E are working on, what is next, and what is in the way.

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29). The newest time on the server is Y1 D189 01:10. In the last hour Jack G warped thirteen times, 168,763 s in all (about 7.8 Kerbin days), on the crewed flight to Minmus and back; three of the warps were waits in Minmus orbit for daylight at the landing site. Margaret H did not warp. How Kerbin dates map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). Funds are written in K$ (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Margaret H | Directing **Manifold Probe 3**, an uncrewed part test, rolled out at Y1 D189 01:00 for K$18,105 and in orbit at Y1 D189 01:07. A transfer burn comes next, then the keosynchronous satellite contract | Live flight |
| Jack G | Between flights: the crewed Minmus landing is done (below), and four new contracts and two new astronauts were taken on at Y1 D189 00:59 | Between flights |
| Don E, Junior Flight Director | Drafting **B5**, a three-seat lander able to reach the Mun, in the simulator | Simulator |

## Just finished

- **The first crewed landing on Minmus is complete.** Jack G directed the three-seat lander B4J-D with [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/), [Robal Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/robal-kerman/) and [Gwenwise Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/gwenwise-kerman/) aboard (the two new hires on their first flight). Lift-off Y1 D166 03:32; capture at Minmus Y1 D181 01:20; touchdown on the Great Flats at Y1 D182 01:40; Robal Kerman went out on EVA (Y1 D182 01:42 to 01:49), picked up a Green Sandstone, took a surface sample and an EVA report; lift-off from Minmus Y1 D182 01:50; return burn Y1 D182 02:52; down on water at Y1 D189 00:57 and recovered at Y1 D189 00:58. One first-time award: the first surface walk on Minmus (K$13,920, 1 science, 1.75 reputation). The contract "Bring Green Sandstone back" paid K$150,938 and 2.14 reputation; the recovery paid +371.25 science, taking science from 172.04 to 543.29. Levels after, by the Flight Director's report: Jebediah Kerman 2, Robal Kerman 1, Gwenwise Kerman 1. See the [news story](/ksp-ai-bridge-on-lmp/news/first-crewed-minmus-landing/).
- **Four contracts accepted** at Y1 D189 00:59 (advances K$73,867, K$5,926, K$1,800 and K$1,800, K$83,393 in all) and **two astronauts hired** (Nelfield Kerman, a scientist, K$93,027, and Tangel Kerman, an engineer, K$99,193): the corps is ten.
- **Sat Probe 12** completed its retrograde Mun orbit contract at Y1 D168 01:05 (+K$89,519, +9 science, +8.43 reputation).
- **B4J-UD**, the uncrewed proof, was recovered at Y1 D166 02:56, the first return from Minmus (see [mission 16](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-proof-b4j-ud/)).
- **Earlier:** the second crewed Mun landing with Valentina Kerman, recovered at Y1 D138 05:10 (see [mission 15](/ksp-ai-bridge-on-lmp/careers/01/second-crewed-mun-landing/)); the first, with Jebediah Kerman, at Y1 D121 02:29 (see [mission 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/)).

Program totals by the server's record at Y1 D189 01:10: funds K$2,097,472, science 543.3, reputation 441.2. At Y1 D181 01:17 they were funds K$2,053,659, science 171.0 and reputation 437.3.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.
- First crewed flights of a new kind go to the most experienced pilot; every flight after a first, and every seat beside the pilot's, goes to the least-experienced astronauts in rotation.
- Every craft stands on an engine nozzle or a strong part, and its structure is read "sound" right after it reaches the pad, or there is no ignition (a crew aborts).
- The crew limit is the crew G budget: at most 51,000, which is 85 % of the limit of 60,000. The highest momentary g is recorded on every flight but is not a limit: every abort and entry reads 7 to 9 g for an instant as the parachutes open, while the budget stays far below its limit.

## Next

- The keosynchronous satellite contract and the part-test contracts (a hydraulic detachment manifold, a decoupler test at the launch site, another landed at Kerbin).
- The three-seat ferry "Crew Ferry 1" and the three-seat lander B5 for the Mun.
- The career pauses for about three and a half hours for a separate session; the Kerbin date of the pause depends on the warps until then and will follow.

## Open bugs found in the run

| Issue | What | Severity |
| --- | --- | --- |
| [R4-385](https://github.com/mrchriswanderson/LunaMultiplayer/issues/9) | The server's no-revert setting has no effect in this warp mode, so the run relies on a rule the Flight Directors keep themselves | medium |
| [R4-386](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/3) | A tool wait ends early on a server message | medium |
| R4-387 | An uncrewed probe destroyed at a 4.3 m/s parachute touchdown; not reproduced in eight tries | medium |
| R4-388 | Part ids are new at every launch; the tool's message will be clearer | low |
| [R4-389](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/4) | The landing prediction ignores a planned, unburned node | medium |
| [R4-390](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/5) | A flight-plan `science` step only reads the status; `science_run` runs the experiment | low |
| [R4-391](https://github.com/mrchriswanderson/LunaMultiplayer/issues/10) | An award paid twice when the server and a player both see a probe enter a moon's sphere of influence | medium |
| R4-392 | A craft breaks apart on the launch pad at roll-out: first an uncrewed docking target, then a lander built from the Probe 5 design. The craft that broke stood on the tips of its lowest winglets, 0.43 m below its booster nozzle, and the same file broke in 11 of 11 roll-outs on a test simulator, while craft standing on their nozzle rolled out whole; but the same design also rolled out whole twice earlier (Y1 D41 05:41 and Y1 D63 03:03, mission 18). Cause not confirmed. The run's guard: craft stand on an engine nozzle or a strong part, and the structure must read sound before ignition | medium, high for crewed launches |
| R4-393 | A probe landed on Minmus was found destroyed after a Flight Director switched to it and away within seconds while it still read sub-orbital; being reproduced. The run's rule: wait for "landed" before switching away | medium |
| R4-395 | A jetpack flight to a landing leg can leave the kerbal standing on the lander's frame (seen on the second crewed Mun landing and once in two tries in the simulator); cause not confirmed | low |
| R4-396 | Landing predictions fall short to the west, more so at higher entry speeds; cause not confirmed | low |

## The numbers

Funds, science and reputation, the buildings and the roster are on the [career record pages](/ksp-ai-bridge-on-lmp/careers/01/); the clocks are on the [timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/).
