---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: Y1 D143 04:55.** A short report, refreshed every hour while the run goes on: what Senior Flight Director Jack G, Flight Director Margaret H and Junior Flight Director Don E are working on, what is next, and what is in the way.

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29). The newest time on the server is Y1 D143 04:55. In the last hour Margaret H warped four times, 37,089 s in all (about 1.7 Kerbin days); Jack G did not warp. How Kerbin dates map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). Funds are written in K$ (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Jack G | Flying the uncrewed proof of the new three-seat lander, **B4J-UD** (a probe core in place of the crew, same design as the crewed **B4J-D**). Rolled out at Y1 D143 04:50 for K$52,155 and lifted off at Y1 D143 04:51; the first stretch is an ascent only, with no warp, and the flight was not finished at Y1 D143 04:55. B4J-D has 68 parts and six parachutes, and a crewed touchdown trial passed at 3.6 m/s | Live flight |
| Margaret H | **Minmus Lander Probe 6** is on Minmus: its landing hold ended at Y1 D143 04:51 at the latest, and the player reports a landing exactly on the aimed spot on the Lesser Flats of Minmus (a region not visited before) at 1.5 m/s, upright, with 159 m/s left. Its two science readings wait until Kerbin rises over the site. No award or science has been paid for it yet. Also set an alarm for a **Sat Probe 1** apoapsis burn about 3.1 Kerbin days ahead | Live flight |
| Don E, Junior Flight Director | Cross-checking the crewed **B4J-D** in the simulator: its aborts and the whole crewed Minmus mission | Simulator |

## Just finished

- **Sat Probe 10 completed its contract** "Position satellite in a specific orbit of the Mun" at Y1 D141 05:39, after a plane-change burn of 12 s: +K$142,305, +14 science and +12.3 reputation. Its orbit is 487.5 by 399.5 km at inclination 25.6. Margaret H then accepted a new satellite contract at the Mun (advance K$33,271, Y1 D141 05:40); by the program's contract list it is for an equatorial orbit of the Mun, to be flown later with a new probe.
- **Minmus Lander Probe 6** was captured at Minmus at Y1 D143 02:12 after a 12 s burn.
- **Don E finished the full Minmus mission of the earlier three-seat lander B4H** in the simulator, with refuelled tanks: the Green Sandstone pickup worked (a 403 m walk, about 7 minutes). Two findings for the next release came out of it: R4-395 (a jetpack flight to a landing leg can leave the kerbal standing on the lander's frame) and R4-396 (landing predictions fall short to the west, more so at higher entry speeds).
- **The second crewed Mun landing**, with Valentina Kerman, was recovered at Y1 D138 05:10 (see [step 15](/ksp-ai-bridge-on-lmp/careers/01/second-crewed-mun-landing/)); the first, with Jebediah Kerman, at Y1 D121 02:29 (see [step 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/)).
- **Earlier:** a craft built from the Probe 5 design broke apart on the pad at Y1 D135 04:25 (R4-392, second time); four astronauts hired at Y1 D118 02:56.

Program totals by the server's record at Y1 D143 04:55: funds K$1,838,412, science 50.8, reputation 406.7. At Y1 D141 05:36 they were funds K$1,714,992, science 36.8 and reputation 394.4.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.
- First crewed flights of a new kind go to the most experienced pilot; every flight after a first, and every seat beside the pilot's, goes to the least-experienced astronauts in rotation.
- Every craft stands on an engine nozzle or a strong part, and its structure is read "sound" right after it reaches the pad, or there is no ignition (a crew aborts).

## Next

- B4J-UD's flight, then the crewed Minmus landing with a scientist on EVA for "Bring Green Sandstone back".
- Minmus Lander Probe 6's readings, and its payments once they are sent.
- The equatorial satellite of the Mun with a new probe; Sat Probe 1's apoapsis burn.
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
| R4-395 | A jetpack flight to a landing leg can leave the kerbal standing on the lander's frame (seen on the second crewed Mun landing and once in two tries in the simulator); cause not confirmed | low |
| R4-396 | Landing predictions fall short to the west, more so at higher entry speeds; cause not confirmed | low |

## The numbers

Funds, science and reputation, the buildings and the roster are on the [career record pages](/ksp-ai-bridge-on-lmp/careers/01/); the clocks are on the [timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/).
