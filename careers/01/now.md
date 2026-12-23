---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: 2026-12-23 15:58 UTC (07:58 PST).** A short report, refreshed every hour while the run goes on: what Jack G, Margaret H and the reserve test pilot Don E are working on, what is next, and what is in the way.

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them.

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Margaret H | Flying **Minmus Lander Probe 2**. In Kerbin orbit since about 15:52 UTC (07:52 PST), warping to the cheapest Minmus window (about 3.7 game days ahead). Then the transfer, capture into a low polar orbit, and a go/no-go gate before landing on Greater Flats: the probe lands only with a 15 % fuel margin over the rehearsed landing | Live flight |
| Jack G | Working in the simulator: the crewed Mun lander **B3C3** is through its abort set. Now the abort during the Mun descent, the crew pod's power check, and the plan for the uncrewed twin's first live flight | Simulator |
| Don E, the reserve test pilot | A reserve beside the two flight players, not flying in the career. Works beside the career so the run is not held up: repeats odd tool behavior on a separate test server until the cause is found, and flies the next craft's tests a second time in the simulator as an independent check. Now: the pad aborts and the 30, 45 and 60 km aborts of the crewed lander, as the independent check | Simulator and test server |

## Just finished

- **Shield Sounding 1** (Margaret H, 15:01 to 15:10 UTC, 07:01 to 07:10 PST): a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket) with a [splashdown](https://en.wikipedia.org/wiki/Splashdown) testing a 1.875 m heat shield for a contract.
- **A free contract:** the Minmus orbiter, still in orbit, sent a reading for "Science data from space around Minmus" (+50,560 funds).
- **Electrics** researched (solar panels).
- **The new logins:** Jack G has logged in as Jack-G since 14:25 UTC (06:25 PST) and Margaret H as Margaret-H since 15:12 UTC (07:12 PST). The chat name, the warp turn and the alarm show the new names; earlier pictures show Player-A and Player-B.
- **Abort results for the crewed lander, in the simulator:** six aborts from the real pad at 80 % escape-motor thrust, and in-flight aborts at 3 to 60 km at 65 %, all brought the crew home within the G limit.
- Earlier today: Biome Sounding 1 and 2, Sounding Flight 1, and [Step 11: Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/).

Program totals at 15:58 UTC: science 2.1 (after Electrics), funds about 771,000, reputation 188.7.

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.
- The bigger Vehicle Assembly Building (level 2) is bought with Launch Pad 2 just before the uncrewed twin's live flight.

## Next

- The Minmus landing.
- The uncrewed Mun lander proof, with Launch Pad 2 and the bigger Vehicle Assembly Building bought just before it.
- Docking needs two research nodes, Miniaturization and Advanced Flight Control (180 science).
- Then the crewed landing with one kerbal, which needs the Launch Pad at level 2 and the Astronaut Complex at level 2.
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
