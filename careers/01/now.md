---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: Y1 D181 01:17.** A short report, refreshed every hour while the run goes on: what Senior Flight Director Jack G, Flight Director Margaret H and Junior Flight Director Don E are working on, what is next, and what is in the way.

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29). The newest time on the server is Y1 D181 01:17. In the last hour Jack G warped nine times, 313,457 s in all (about 14.5 Kerbin days), and Margaret H once, 950 s: 314,407 s together. The two players took turns: Jack G waited before each of Margaret H's burns and warped on after "burn done". How Kerbin dates map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). Funds are written in K$ (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Jack G | Flying the first crewed Minmus landing for the contract "Bring Green Sandstone back", in **B4J-D** with three kerbals: [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/) (pilot), [Robal Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/robal-kerman/) (scientist) and [Gwenwise Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/gwenwise-kerman/) (engineer), the two new hires on their first flight. Rolled out at Y1 D166 03:32 for K$51,810 and lifted off the same minute; in orbit at Y1 D166 03:37; transfer burn to Minmus at Y1 D166 04:20 to 04:25; a correction burn at Y1 D168 04:16; then two long warps. The lander is coasting to Minmus: the capture burn is planned for Y1 D181 01:20 and was not done at Y1 D181 01:17. It has not landed | Live flight |
| Margaret H | Waiting for the crew to be home. Next are the contract "Position satellite in keosynchronous orbit of Kerbin" and the part test "Test Hydraulic Detachment Manifold on an escape trajectory out of the Mun" | Live flight, next |
| Don E, Junior Flight Director | B4J-D passed its last abort case (a 1 km abort, parachutes opened at the top of the arc) and the whole crewed Minmus mission in the simulator without refuelling, including the Green Sandstone pickup. A study of the Minmus temperature survey offer found it needs a large hopper, so it stays unaccepted. Now drafting "Crew Ferry 1", a three-seat ferry that docks to Dock Target 1 in Kerbin orbit | Simulator |

## Just finished

- **Sat Probe 12 completed its contract** for a satellite in a retrograde orbit of the Mun (194.6 by 188.9 km). Rolled out at Y1 D166 03:05 (K$21,885), in orbit at Y1 D166 03:11, Mun transfer burn at Y1 D166 03:33, a correction at Y1 D166 03:43, capture burn at Y1 D168 01:00. The contract completed at Y1 D168 01:05: +K$89,519, +9 science and +8.43 reputation. It is the Mun satellite contract accepted at Y1 D141 05:40. Margaret H timed the burns around Jack G's crewed flight with shared alarms.
- **B4J-UD, the uncrewed proof of the three-seat lander, is home**: landed on the Lowlands of Minmus at Y1 D158 02:45, lifted off at Y1 D158 02:47, reached a 15 km orbit at Y1 D158 02:52, and was recovered at Y1 D166 02:56, the first return from Minmus, with four first-time awards. See [step 16](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-proof-b4j-ud/) and the [news story](/ksp-ai-bridge-on-lmp/news/three-seat-lander-returns-from-minmus/).
- **Earlier:** the second crewed Mun landing with Valentina Kerman, recovered at Y1 D138 05:10 (see [step 15](/ksp-ai-bridge-on-lmp/careers/01/second-crewed-mun-landing/)); the first, with Jebediah Kerman, at Y1 D121 02:29 (see [step 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/)); four astronauts hired at Y1 D118 02:56.

Program totals by the server's record at Y1 D181 01:17: funds K$2,053,659, science 171.0, reputation 437.3. At Y1 D166 02:57 they were funds K$2,037,835, science 162.0 and reputation 428.8.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.
- First crewed flights of a new kind go to the most experienced pilot; every flight after a first, and every seat beside the pilot's, goes to the least-experienced astronauts in rotation.
- Every craft stands on an engine nozzle or a strong part, and its structure is read "sound" right after it reaches the pad, or there is no ignition (a crew aborts).
- The crew limit is the crew G budget: at most 51,000, which is 85 % of the limit of 60,000. The highest momentary g is recorded on every flight but is not a limit: every abort and entry reads 7 to 9 g for an instant as the parachutes open, while the budget stays far below its limit.

## Next

- B4J-D's Minmus capture, landing on a Green Sandstone region, the pickup and the return.
- The keosynchronous satellite contract and the hydraulic detachment manifold test, after the crew is home.
- The three-seat ferry "Crew Ferry 1", which docks to Dock Target 1.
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
