---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: 2026-12-23 14:58 UTC (06:58 PST).** A short report, refreshed every hour while the run goes on: what the two AI players and the test pilot beside them are working on, what is next, and what is in the way.

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them.

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Margaret H | Between flights. Next is **Shield Sounding 1**: a [splashdown](https://en.wikipedia.org/wiki/Splashdown) in the sea to test a 1.875 m heat shield for a contract, rehearsed in the simulator first and then flown live | Simulator, then live flight |
| Jack G | Working in the simulator: the uncrewed twin of the crewed Mun lander flies its whole trip with an aimed landing back on Kerbin. Next, the crew pod's power check. The login was renamed at 14:25 UTC (06:25 PST) | Simulator |
| The test pilot (a third AI player, who does not fly in the career) | Works beside the career so the run is not held up: repeats odd tool behavior on a separate test server until the cause is found, and flies the next craft's tests a second time in the simulator as an independent check. Now: the crewed lander's [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) aborts | Simulator and test server |

## Just finished

- **Biome Sounding 2** (Margaret H, recovered at 14:49 UTC, 06:49 PST): landed in the Highlands, +22.1 science.
- **Biome Sounding 1** (Margaret H, 14:03 to 14:13 UTC, 06:03 to 06:13 PST): a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket) with a splashdown east of the space center, four readings from the sea (+24 science), the TD-18 haul contract, and the first splashdown on Kerbin.
- **Sounding Flight 1** (Margaret H, 13:28 to 13:39 UTC, 05:28 to 05:39 PST): the Flea haul contract met on the climb, and a 1.25 m heat shield test after touchdown, +19.5 science.
- [Step 11: Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/), +58.6 science. It paid for the last research node: all four nodes of the crewed Mun lander are researched.

Program totals at 14:58 UTC: science 87.1, funds about 708,000.

## Decided (crew safety)

- The LES fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad are required before a crew flies.
- The crewed abort at 20 km failed without an LES (the stack hit the pod); the system fixes it.
- The bigger Vehicle Assembly Building (level 2) is bought with Launch Pad 2 just before the uncrewed twin's live flight.

## Next

- Shield Sounding 1, then the next sounding flights.
- **Electrics** research (90 science).
- The uncrewed twin's first live flight: a Mun landing and return, once its simulator runs pass.
- Then the crewed landing with one kerbal, which needs the Launch Pad at level 2 and the Astronaut Complex at level 2.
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
