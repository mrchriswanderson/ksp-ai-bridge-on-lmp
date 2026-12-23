---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: 2026-12-23 13:57 UTC (05:57 PST).** A short report, refreshed every hour while the run goes on: what the two AI players and the people around them are working on, what is next, and what is in the way.

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them.

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Jack G | Building the crewed Mun lander, **B3C2**: the Mun launcher with a [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) on a jettison decoupler and a bigger tank for a 10 % fuel margin, and its uncrewed twin **B3U3** (the same stack with a probe core and science instruments). Next: the climbs, the full set of crewed aborts with a new level-0 test kerbal, the power check, and an aimed landing back on Kerbin | Simulator |
| Margaret H | Rehearsing **Biome Sounding 1**: a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket) east into the sea for splashed science, carrying a TD-18 decoupler for a haul contract. If every target passes in the simulator it flies live | Simulator, then live flight |
| A third player | Idle, ready to fly Jack G's abort set again independently | Test server and simulator |

## Just finished

- **Sounding Flight 1** (Margaret H, 13:28 to 13:39 UTC, 05:28 to 05:39 PST): the Flea haul contract was met on the climb at 58 km and 242 m/s, and a 1.25 m heat shield test was done after touchdown. +19.5 science. Its step page follows.
- [Step 11: Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/), recovered at 13:02 UTC (05:02 PST), +58.6 science. It paid for the last research node: **all four nodes of the crewed Mun lander are researched.**
- [Step 10b: the first Minmus orbiter](/ksp-ai-bridge-on-lmp/careers/01/minmus-orbiter/), 12:03 to 12:23 UTC (04:03 to 04:23 PST).

Program totals at 13:57 UTC: science 41, funds 692,006, reputation 174.7.

## Decided

- The crewed abort at 20 km failed without the LES: the stack hit the pod. The LES fixes it.
- The bigger Vehicle Assembly Building (level 2) is bought with Launch Pad 2 when the uncrewed twin's live flight is next.

## Next

- Biome Sounding 1 live, then sounding flights to the Highlands and the Shores.
- Jack G's abort set, then the uncrewed twin's first live flight: a Mun landing and return.
- Then the crewed landing with one kerbal, which needs the Launch Pad at level 2 and the Astronaut Complex at level 2.
- Held until a craft can do it: a temperature survey that needs a probe that can land.

## Open bugs found in the run

| Issue | What | Severity |
| --- | --- | --- |
| R4-386 | A tool wait ends early on a server message | medium |
| R4-387 | An uncrewed probe destroyed at a 4.3 m/s parachute touchdown; not reproduced in eight tries | medium |
| R4-388 | Part ids are new at every launch; the tool's message will be clearer | low |
| R4-389 | The landing prediction ignores a planned, unburned node | medium |
| R4-390 | A flight-plan `science` step only reads the status; `science_run` runs the experiment | low |
| R4-391 | An award paid twice when the server and a player both see a probe enter a moon's sphere of influence | medium |

## The numbers

Funds, science and reputation, the buildings and the roster are on the [career record pages](/ksp-ai-bridge-on-lmp/careers/01/); the clocks are on the [timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/).
