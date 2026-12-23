---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: 2026-12-23 16:47 UTC (08:47 PST).** A short report, refreshed every hour while the run goes on: what Jack G, Margaret H and the reserve test pilot Don E are working on, what is next, and what is in the way.

**Two clocks:** Earth 2026-12-23 16:47 UTC (08:47 PST) / Kerbin Year 1, Day 39, 01:40 at the last game-date reading (16:28 UTC, 08:28 PST). Why both: [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/).

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them. Funds are written in K$ (K$ is the Kerbal dollar; the game itself shows funds with a √ sign.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Jack G | Flying **B3U4**, the uncrewed twin of the crewed Mun lander B3C3: the same stack with a probe core instead of a crew, a launch escape system on top (jettisoned at 30 km) and science instruments on the descent stage. Its job is to fly the whole crewed profile once without a crew: orbit, a Mun landing on a checked spot, ascent, return and splashdown. Rolled out at 16:29 UTC (08:29 PST). Launch Pad 2 and the level 2 Vehicle Assembly Building were bought at its join | Live flight |
| Margaret H | Redesigning **Minmus Lander Probe 3** for the new pad and Vehicle Assembly Building: a bigger tank for fuel margin, more batteries and panels, aimed at a new Minmus biome. Its live flight comes after B3U4 is down | Simulator |
| Don E, the reserve test pilot | Login Don-E since 16:40 UTC (08:40 PST). Idle until the next bug reproduction or simulator check. A reserve beside the two flight players, not flying in the career. Works beside the career so the run is not held up: repeats odd tool behavior on a separate test server until the cause is found, and flies the next craft's tests a second time in the simulator as an independent check | Simulator and test server |

## Just finished

- **Minmus Lander Probe 2** (Margaret H, launched about 15:47 UTC, 07:47 PST; landed about 16:14 UTC, 08:14 PST): into a 25.1 km polar orbit of Minmus, then a landing on the Midlands at latitude 0, longitude 160, at 1.5 m/s and 1 m from the chosen spot, with 96 m/s of delta-v left. A go/no-go gate (land only with a 15 % fuel margin) ruled out the planned site on the Greater Flats: it was off the track and in night. Two first-time awards, a suborbit and a landing at Minmus (+K$63,800, +9 reputation), and two science readings sent home (+63.7 science). The probe stays on Minmus.
- **Shield Sounding 1** (Margaret H, 15:01 to 15:10 UTC, 07:01 to 07:10 PST): a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket) with a [splashdown](https://en.wikipedia.org/wiki/Splashdown) testing a 1.875 m heat shield for a contract.
- **A free contract:** the Minmus orbiter, still in orbit, sent a reading for "Science data from space around Minmus" (+K$50,560).
- **Electrics** researched (solar panels).
- **The new logins:** Jack G has logged in as Jack-G since 14:25 UTC (06:25 PST) and Margaret H as Margaret-H since 15:12 UTC (07:12 PST). Earlier pictures show Player-A and Player-B.
- **Abort results for the crewed lander, in the simulator:** six aborts from the real pad at 80 % escape-motor thrust, and in-flight aborts at 3 to 60 km at 65 %, all brought the crew home within the G limit. Don E flew the same six pad aborts and every in-flight abort height independently: the two pilots' results are within 0.5 % of each other, all inside the crew G limit.
- Earlier today: Biome Sounding 1 and 2, Sounding Flight 1, and [Step 11: Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/).

Program totals at 16:31 UTC: science 69.8, reputation 197.7, funds K$529,558 by the server's record. Funds fell from K$834,658 because Launch Pad 2 (K$50,000) and the level 2 Vehicle Assembly Building (K$225,000) were bought at 16:28 UTC (08:28 PST; Kerbin Year 1, Day 39, 01:40), and B3U4 cost K$30,100 at roll-out.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.

## Next

- The B3U4 flight: Mun landing, ascent, return and splashdown.
- Then Minmus Lander Probe 3, aimed at a new Minmus biome.
- Docking research when science reaches 180 (two nodes of 90).
- Then the crewed landing with one kerbal, which needs the Astronaut Complex at level 2.
- Docking needs two research nodes, Miniaturization and Advanced Flight Control (180 science).
- On Thursday 24 December from 14:00 UTC (06:00 PST) the career pauses for about three hours for other testing.
- Held until a craft can do it: a temperature survey that needs a probe that can land.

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
