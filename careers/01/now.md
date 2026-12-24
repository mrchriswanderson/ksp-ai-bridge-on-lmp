---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: Y1 D166 02:57.** A short report, refreshed every hour while the run goes on: what Senior Flight Director Jack G, Flight Director Margaret H and Junior Flight Director Don E are working on, what is next, and what is in the way.

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29). The newest time on the server is Y1 D166 02:57. In the last hour Jack G warped seventeen times, 486,134 s in all (about 22.5 Kerbin days), on the way to Minmus and back; Margaret H did not warp. How Kerbin dates map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). Funds are written in K$ (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Jack G | Back from the uncrewed proof of the three-seat lander **B4J-UD** (below). The crewed version, **B4J-D**, is next, after its cross-check | Between flights |
| Margaret H | Two satellite contracts that passed their simulator rehearsals fly on the server after Jack G's recovery: a keosynchronous orbit of Kerbin and an equatorial orbit of the Mun. A **Sat Probe 1** burn was done at Y1 D146 05:34 | Live flight, next |
| Don E, Junior Flight Director | Flying the whole crewed Minmus mission of **B4J-D** in the simulator. B4J-D passed all eight abort cases with a crew of three, the worst at 5.5 % of the crew limit | Simulator |

## Just finished

- **The uncrewed proof of the three-seat lander, B4J-UD, is home** (Jack G). Transfer burns at Y1 D144 00:22 to 00:26, a correction at Y1 D146 00:00, capture at Minmus at Y1 D158 01:32 (46 s burn); the landing lies between Y1 D158 02:45 and 02:52, and by the player's report the lander touched down on the Lowlands of Minmus (latitude -16, longitude -166, a Green Sandstone region), 1 m from the aim at 1.5 m/s, with 507 and 749 m/s left in its two stages; lift-off from Minmus at Y1 D158 02:52; return burn at Y1 D158 04:17; in Kerbin's air at Y1 D166 02:46; down at Y1 D166 02:55; recovered at Y1 D166 02:56 (+37.5 science and +K$4,090). Four first-time awards for Minmus were paid, together +K$112,520, +7 science and +14.39 reputation (one at Y1 D159 00:31, three at Y1 D166 02:55); their names are not on the server's lines and will follow. No award was paid for the landing itself: landing on Minmus was first done in [step 17](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-probe/).
- **Minmus Lander Probe 6's readings** were sent at Y1 D144 00:22 (a materials study, +43.75 science) and Y1 D144 00:23 (a temperature scan, +20 science). The contract "Science data from surface of Minmus" completed at Y1 D144 00:22: +K$66,413, +3 science and +5.95 reputation. No first-time award for it.
- **Sat Probe 1's adjusted orbit** was done with a 10 s burn at Y1 D146 05:34, and its contract completed at Y1 D146 05:35: +K$16,400 and +1.82 reputation.
- **Sat Probe 10** completed its contract at Y1 D141 05:39 (+K$142,305, +14 science, +12.3 reputation).
- **Earlier:** the second crewed Mun landing with Valentina Kerman, recovered at Y1 D138 05:10 (see [step 15](/ksp-ai-bridge-on-lmp/careers/01/second-crewed-mun-landing/)); the first, with Jebediah Kerman, at Y1 D121 02:29 (see [step 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/)); four astronauts hired at Y1 D118 02:56.

Program totals by the server's record at Y1 D166 02:57: funds K$2,037,835, science 162.0, reputation 428.8. At Y1 D143 04:55 they were funds K$1,838,412, science 50.8 and reputation 406.7.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.
- First crewed flights of a new kind go to the most experienced pilot; every flight after a first, and every seat beside the pilot's, goes to the least-experienced astronauts in rotation.
- Every craft stands on an engine nozzle or a strong part, and its structure is read "sound" right after it reaches the pad, or there is no ignition (a crew aborts).
- The crew limit is the crew G budget: at most 51,000, which is 85 % of the limit of 60,000. The highest momentary g is recorded on every flight but is not a limit: every abort and entry reads 7 to 9 g for an instant as the parachutes open, while the budget stays far below its limit.

## Next

- B4J-D's cross-check in the simulator, then a crewed Minmus landing with a scientist on EVA, for "Bring Green Sandstone back".
- The two rehearsed satellite contracts on the server.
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
