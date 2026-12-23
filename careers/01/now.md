---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: 2026-12-23 18:47 UTC (10:47 PST).** A short report, refreshed every hour while the run goes on: what Jack G, Margaret H and the reserve test pilot Don E are working on, what is next, and what is in the way.

**Two clocks:** Earth 2026-12-23 18:47 UTC (10:47 PST) / Kerbin Year 1, Day 88, 02:47, read from the server's clock for the same moment. Why both: [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/).

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them. Funds are written in K$ (K$ is the Kerbal dollar; the game itself shows funds with a √ sign.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Jack G | Flying **B3U7**, the uncrewed twin of the reworked crewed Mun lander: five legs on girder outriggers, with the feet 4.8 m from the axis. It already stood on a 6.4° slope after a real landing. Next are two climbs with the wide outriggers, a full Mun trip with a slope landing, a liftoff from that slope and an aimed splashdown | Simulator |
| Margaret H | Researching Miniaturization (the docking port) next, then a study of a docking target and a chaser for the first docking of the career | Simulator |
| Don E, the reserve test pilot | Idle until the next bug reproduction or simulator check. A reserve beside the two flight players, not flying in the career | Simulator and test server |

## Just finished

- **Minmus Lander Probe 5** (Margaret H): landed on the Minmus Highlands at 18:13 UTC (10:13 PST), 1 m from the aim on a 5.1° slope at 1.5 m/s, and sent home +63.7 science. It chose its spot from three predicted ones under a polar arrival orbit. Three Minmus biomes have now been landed today: the Midlands, the Greater Flats and the Highlands.
- **Advanced Flight Control** researched: RCS thrusters and a larger reaction wheel.
- **B3U4, the uncrewed Mun lander proof** (Jack G; Kerbin Year 1, Day 39, 01:40 to Year 1, Day 41, 05:25): recovered after a full Mun landing and return, with a splashdown at 3.5 m/s, four world firsts and +30 science at recovery. The flight showed that the descent stage ran dry and was dropped at 3 km. The cause was the fuel split between the stages, not the software, so the lander design is being reworked before any crew flies.
- **Minmus Lander Probe 2** (Margaret H, launched about 15:47 UTC, 07:47 PST; landed about 16:14 UTC, 08:14 PST): into a 25.1 km polar orbit of Minmus, then a landing on the Midlands at 1.5 m/s and 1 m from the chosen spot, with 96 m/s of delta-v left. Two first-time awards, a suborbit and a landing at Minmus (+K$63,800, +9 reputation), and two science readings sent home (+63.7 science). The probe stays on Minmus.
- **Shield Sounding 1** (Margaret H, 15:01 to 15:10 UTC, 07:01 to 07:10 PST): a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket) with a [splashdown](https://en.wikipedia.org/wiki/Splashdown) testing a 1.875 m heat shield for a contract.
- **Abort results for the crewed lander, in the simulator:** six aborts from the real pad and in-flight aborts at 3 to 60 km all brought the crew home within the G limit. Don E flew the same six pad aborts and every in-flight abort height independently, with results within 0.5 % of each other.
- Earlier today: the new logins (Jack-G since 14:25 UTC, Margaret-H since 15:12 UTC, Don-E since 16:40 UTC), Biome Sounding 1 and 2, Sounding Flight 1, and [Step 11: Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/).

Program totals at the last reading (before Miniaturization): science 145.3, reputation 211.6, funds K$690,464 by the server's record at 18:17 UTC (10:17 PST), after a contract advance of K$25,875 and a contract reward of K$63,250.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.

## Next

- The docking milestone: two craft in Kerbin orbit, docked and undocked.
- The outrigger lander's proof flight (an uncrewed run before the crewed landing), with new abort tests during the solid-booster phase.
- The crewed landing with one kerbal, which needs the Astronaut Complex at level 2.
- On Thursday 24 December from 14:00 UTC (06:00 PST) the career pauses for about three hours for other testing.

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

## The numbers

Funds, science and reputation, the buildings and the roster are on the [career record pages](/ksp-ai-bridge-on-lmp/careers/01/); the clocks are on the [timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/).
