---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: Y1 D141 05:36.** A short report, refreshed every hour while the run goes on: what Senior Flight Director Jack G, Flight Director Margaret H and Junior Flight Director Don E are working on, what is next, and what is in the way.

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29). The newest time on the server is Y1 D141 05:36. In the last hour the two players warped nineteen times, 91,133 s in all (about 4.2 Kerbin days): Jack G thirteen times (26,569 s) and Margaret H six times (64,565 s). How Kerbin dates map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). Funds are written in K$ (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Margaret H | Flying two probes. **Sat Probe 10** made its Mun transfer burn at Y1 D140 01:16, was captured at the Mun at Y1 D141 05:04, and has a plane-change burn next for "Position satellite in a specific orbit of the Mun". **Minmus Lander Probe 6** made a course correction at Y1 D141 01:41 on the way to Minmus ("Science data from surface of Minmus") | Live flight |
| Jack G | Not flying on the server; working on the redesign of the three-seat lander as **B4J** on a bigger launcher, in the simulator. A new satellite contract in a keosynchronous orbit of Kerbin is accepted | Simulator |
| Don E, Junior Flight Director | Cross-checked the three-seat lander B4H in the simulator: it passed every abort with a crew of three (worst case 7.4 % of the crew limit), but a full Minmus mission run found its descent stage about 430 m/s short, because that stage also does the climb to orbit. That is why B4J gets a bigger launcher | Simulator |

## Just finished

- **The second crewed Mun landing is complete: [Valentina Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/valentina-kerman/) is home.** Flown by Jack G in B3C6. Lift-off Y1 D135 05:08; landing in East Farside Crater, on the far side of the Mun, at Y1 D137 03:41, 1 m from the aim at 1.5 m/s; spacewalk with a jetpack descent, a surface sample, an EVA report and a flag; lift-off from the Mun at Y1 D137 03:46; splashdown at Y1 D138 05:10 and recovery the same minute. Valentina Kerman is now level 1. No first-time awards were paid (the landing, the walk and the flag were done on the [first crewed landing](/ksp-ai-bridge-on-lmp/news/first-crewed-mun-landing/)). Rewards: "Plant flag on the Mun" paid K$182,596 and 16.19 reputation at Y1 D137 03:45; "Science data from surface of the Mun" paid K$49,887, 3 science and 6.56 reputation at Y1 D138 05:10; the recovery paid K$1,626 and +344.14 science from seven results (science 99.65 to 446.79). See the [news story](/ksp-ai-bridge-on-lmp/news/second-crewed-mun-landing/).
- **Research bought** at Y1 D138 05:14: Advanced Construction (90 science), Heavier Rocketry (160) and Advanced Fuel Systems (160), taking science from 446.79 to 36.79.
- **Contracts accepted:** Jack G accepted a satellite contract at Y1 D138 05:11 (advance K$61,122); Margaret H accepted a part test at the Mun at Y1 D138 05:14 (advance K$27,000).
- **Earlier:** a craft built from the Probe 5 design broke apart on the pad at Y1 D135 04:25 (R4-392, second time); Sat Probe 10 lifted off at Y1 D135 04:18; the first crewed Mun landing, recovered at Y1 D121 02:29 (see [step 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/)); four astronauts hired at Y1 D118 02:56.

Program totals by the server's record at Y1 D141 05:36: funds K$1,714,992, science 36.8, reputation 394.4. At Y1 D137 03:17 they were funds K$1,392,762, science 99.7 and reputation 371.6.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.
- First crewed flights of a new kind go to the most experienced pilot; every flight after a first, and every seat beside the pilot's, goes to the least-experienced astronauts in rotation.
- Every craft stands on an engine nozzle or a strong part, and its structure is read "sound" right after it reaches the pad, or there is no ignition (a crew aborts).

## Next

- Sat Probe 10's plane-change burn and its orbit of the Mun; Minmus Lander Probe 6's arrival at Minmus.
- The three-seat lander (B4J) and a crewed Minmus landing with a scientist on EVA, for "Bring Green Sandstone back".
- The new research (Advanced Construction, Heavier Rocketry, Advanced Fuel Systems) put to use.
- The career pauses for about three hours for other testing; the Kerbin date of the pause depends on the warps until then and will follow.

## Open bugs found in the run

| Issue | What | Severity |
| --- | --- | --- |
| [R4-385](https://github.com/mrchriswanderson/LunaMultiplayer/issues/9) | The server's no-revert setting has no effect in this warp mode, so the run relies on a rule the players keep themselves | medium |
| [R4-386](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/3) | A tool wait ends early on a server message | medium |
| R4-387 | An uncrewed probe destroyed at a 4.3 m/s parachute touchdown; not reproduced in eight tries | medium |
| R4-388 | Part ids are new at every launch; the tool's message will be clearer | low |
| [R4-389](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/4) | The landing prediction ignores a planned, unburned node | medium |
| [R4-390](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/5) | A flight-plan `science` step only reads the status; `science_run` runs the experiment | low |
| [R4-391](https://github.com/mrchriswanderson/LunaMultiplayer/issues/10) | An award paid twice when the server and a player both see a probe enter a moon's sphere of influence | medium |
| R4-392 | A craft breaks apart on the launch pad at roll-out: first an uncrewed docking target, then a lander built from the Probe 5 design. The craft that broke stood on the tips of its lowest winglets, 0.43 m below its booster nozzle, and the same file broke in 11 of 11 roll-outs on a test simulator, while craft standing on their nozzle rolled out whole; but the same design also rolled out whole twice earlier (Y1 D41 05:41 and Y1 D63 03:03, step 18). Cause not confirmed. The run's guard: craft stand on an engine nozzle or a strong part, and the structure must read sound before ignition | medium, high for crewed launches |
| R4-393 | A probe landed on Minmus was found destroyed after a player switched to it and away within seconds while it still read sub-orbital; being reproduced. The run's rule: wait for "landed" before switching away | medium |

## The numbers

Funds, science and reputation, the buildings and the roster are on the [career record pages](/ksp-ai-bridge-on-lmp/careers/01/); the clocks are on the [timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/).
