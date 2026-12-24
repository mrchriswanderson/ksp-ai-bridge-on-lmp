---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: Y1 D135 04:24.** A short report, refreshed every hour while the run goes on: what Senior Flight Director Jack G, Flight Director Margaret H and Junior Flight Director Don E are working on, what is next, and what is in the way.

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29). The newest time on the server is Y1 D135 04:24. Nobody warped in the last hour, so the clock ran at one Kerbin second per Earth second. How Kerbin dates map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). Funds are written in K$ (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Margaret H | Launched a craft on the server at Y1 D135 04:17 (rolled out for K$21,885) and by Y1 D135 04:24 it had finished a burn in Kerbin's sphere of influence. The plan is Minmus Lander Probe 6 and Sat Probe 10, both rehearsed in the simulator, with no time warp until Jack G's crew is home | Live flight |
| Jack G | The second crewed Mun landing is still in the simulator, at a region of the Mun not yet landed on, for the contracts "Plant flag on the Mun" and "Science data from the surface of the Mun". A check found that the simulator saves gave every kerbal every skill, so a level 0 pilot could not be rehearsed: crew experience was switched on in that save and the run restarted. No flight on the server yet | Simulator |
| Don E, Junior Flight Director | Drafting a three-seat Minmus lander, "B4", in the simulator for the Green Sandstone contract | Simulator |

## Just finished

- **Four contracts accepted** by Margaret H at Y1 D135 03:38, with advances of K$65,826, K$25,875, K$50,486 and K$6,400 (K$148,587 in all); seven of seven contract slots are active. By the program's contract list they are "Plant flag on the Mun" (for Jack G), "Science data from surface of Minmus", a satellite in a specific orbit of the Mun, and an adjusted orbit of Kerbin for Sat Probe 1.
- **Don E's Green Sandstone study** in the simulator is done. The bridge lists sandstones within 2 km of a landing: 13 to 20 in each of seven landings (in the Lowlands, the Greater Flats and the Great Flats), the nearest 94 to 632 m away. Any kerbal, even at level 0, can pick one up, and a pod carries one sandstone.
- **Margaret H's simulator runs:** Minmus Lander Probe 6 landed on the Lesser Flats of Minmus, a region not yet visited, at 1.5 m/s with 222 m/s left, and Sat Probe 10 reached the contract's Mun orbit (494 by 394 km, inclination 25.4) with 501 m/s left.
- **Three satellite contracts completed** by Margaret H:
  - **Sat Probe 8**, a retrograde orbit of Minmus (inclination 176.63, 343 km), completed at Y1 D135 00:04: K$113,006, +9 science and +9.1 reputation. Its science contract, completed at Y1 D134 03:46 after the readings were sent (+7.5 science), paid K$45,451, +3 science and +5.1 reputation. Rolled out at Y1 D121 02:31 for K$20,985.
  - **Sat Probe 5**, adjusted to a new orbit of the Mun, completed at Y1 D135 01:11: K$35,855 and +3.1 reputation.
  - **Sat Probe 9**, in a keosynchronous orbit of Kerbin (3,372 by 2,346 km, inclination 19.77), completed at Y1 D135 03:22: K$139,471, +8 science and +14.6 reputation. Rolled out at Y1 D135 01:31 for K$20,985.
- **Research bought** at Y1 D121 02:38: Command Modules (160 science, the three-seat pod), Space Exploration (90) and Advanced Landing (160), taking science from 482.2 to 72.2.
- **Contracts accepted:** Margaret H accepted three contracts at Y1 D121 02:31 (advances K$12,720, K$49,480 and K$17,708), Jack G accepted one (advance K$19,437), and Margaret H accepted another at Y1 D121 02:38 (advance K$82,500).
- **The first crewed Mun landing** is complete: [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/) landed on the Mun at Y1 D120 00:53, walked and planted the flag, and was recovered at Y1 D121 02:29. See [step 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/) and the [news story](/ksp-ai-bridge-on-lmp/news/first-crewed-mun-landing/).
- **Earlier:** four astronauts hired and the Astronaut Complex and Research and Development raised to level 2 (Y1 D118 02:56), eight satellite contracts by Y1 D118 02:56, the first docking (Y1 D89 02:30), B3U12 recovered (Y1 D114 04:27), B3U4 recovered (Y1 D41 05:25).

Program totals by the server's record at Y1 D135 04:24: funds K$1,464,972, science 99.7, reputation 371.6 (science and reputation unchanged since Y1 D135 03:22). At Y1 D135 03:22 funds were K$1,338,271.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.
- First crewed flights of a new kind go to the most experienced pilot; every flight after a first, and every seat beside the pilot's, goes to the least-experienced astronauts in rotation.

## Next

- The second crewed Mun landing, at a new region of the Mun, after its simulator rehearsal.
- A crewed Minmus landing with a scientist on EVA, for "Bring Green Sandstone back".
- The new research (Command Modules, Space Exploration, Advanced Landing) put to use.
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
| R4-392 | An uncrewed docking target broke apart on the launch pad at ignition. Reproduced once on a test simulator after a large clock catch-up by the multiplayer mod while the craft stood on the pad; cause not confirmed. The run's guard: a pad check before ignition, and a recover and roll-out again if the craft reads wrong | medium |
| R4-393 | A probe landed on Minmus was found destroyed after a player switched to it and away within seconds while it still read sub-orbital; being reproduced. The run's rule: wait for "landed" before switching away | medium |

## The numbers

Funds, science and reputation, the buildings and the roster are on the [career record pages](/ksp-ai-bridge-on-lmp/careers/01/); the clocks are on the [timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/).
