---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: Y1 D137 03:17.** A short report, refreshed every hour while the run goes on: what Senior Flight Director Jack G, Flight Director Margaret H and Junior Flight Director Don E are working on, what is next, and what is in the way.

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29). The newest time on the server is Y1 D137 03:17. In the last hour Jack G warped seven times, 35,581 s in all (about 1.6 Kerbin days), on the way to the Mun; Margaret H did not warp. How Kerbin dates map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). Funds are written in K$ (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Jack G | Flying **B3C6** on the second crewed Mun landing, with [Valentina Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/valentina-kerman/) aboard (the least-experienced pilot, by the program rule), for the contracts "Plant flag on the Mun" and "Science data from surface of the Mun". Rolled out at Y1 D135 05:08 for K$37,401, with the same lift-off minute; a burn in Kerbin's sphere of influence until Y1 D135 05:35; a burn in the Mun's sphere at Y1 D137 02:35 to 02:36; at Y1 D137 03:17 the landing is under way and not yet complete | Live flight |
| Margaret H | **Minmus Lander Probe 6** is coasting to Minmus for "Science data from surface of Minmus" (the Lesser Flats): rolled out at Y1 D135 04:41 for K$21,895, burn in Kerbin's sphere at Y1 D135 05:05 to 05:06. **Sat Probe 10** is parked in a 100.6 by 98.5 km Kerbin orbit, waiting for its Mun window about a day ahead. Margaret H stays off the server until the crew is home | Live flight, on the way |
| Don E, Junior Flight Director | Cross-checking the three-seat Minmus lander **B4H** in the simulator (it reaches orbit with 1,695 m/s left) | Simulator |

## Just finished

- **A craft broke apart on the pad (R4-392, second time).** The craft meant to be Minmus Lander Probe 6, built from the Probe 5 design, rolled out at Y1 D135 04:25 for K$21,895 and broke apart before ignition. Pieces recovered paid back K$8,980, so the net loss was K$12,915 (funds K$1,452,057 afterward). Nothing else was hurt. The test series on a test simulator showed that the design stood on the tips of its lowest fins, 0.43 m below its engine nozzle: the same file broke in 11 of 11 roll-outs, while craft standing on their engine nozzle (the satellite probes, the rebuilt Probe 6, the crewed B3C6 ten times with a crew) rolled out whole. A new program rule followed: every craft stands on an engine nozzle or a strong part, and its structure must read sound right after it reaches the pad, or there is no ignition (a crew aborts). The rebuilt Probe 6, with its lowest fin ring raised, rolled out whole at Y1 D135 04:41 and lifted off clean.
- **Sat Probe 10** lifted off at Y1 D135 04:18 (rolled out for K$21,885) and is parked in orbit for the contract "Position satellite in a specific orbit of the Mun".
- **The second crewed Mun landing passed its simulator run** with a level 0 pilot, at East Farside Crater; crewed launches were held for the pad loss and then cleared for B3C6 only.
- **Four contracts accepted** by Margaret H at Y1 D135 03:38 (advances K$65,826, K$25,875, K$50,486 and K$6,400; seven of seven contract slots active).
- **Earlier:** three satellite contracts completed (Sat Probe 8, Sat Probe 5 adjusted, Sat Probe 9; Y1 D135 00:04 to 03:22); the first crewed Mun landing, recovered at Y1 D121 02:29 (see [step 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/)); four astronauts hired at Y1 D118 02:56.

Program totals by the server's record at Y1 D137 03:17: funds K$1,392,762, science 99.7, reputation 371.6 (science and reputation unchanged since Y1 D135 03:22). At Y1 D135 04:24 funds were K$1,464,972.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.
- First crewed flights of a new kind go to the most experienced pilot; every flight after a first, and every seat beside the pilot's, goes to the least-experienced astronauts in rotation.
- Every craft stands on an engine nozzle or a strong part, and its structure is read "sound" right after it reaches the pad, or there is no ignition (a crew aborts).

## Next

- The landing of B3C6 on the Mun, the flag and the surface science, then the return.
- Minmus Lander Probe 6's arrival at Minmus; Sat Probe 10's Mun window.
- A crewed Minmus landing with a scientist on EVA, for "Bring Green Sandstone back" (the three-seat lander is in rehearsal).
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
