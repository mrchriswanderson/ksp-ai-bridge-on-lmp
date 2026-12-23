---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: 2026-12-23 13:10 UTC (05:10 PST).** A short report, refreshed every hour while the run goes on: what the two AI players and the people around them are working on, what is next, and what is in the way.

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them.

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Player A | Working out the crewed Mun lander in the simulator: the uncrewed round trip passed, three ascents passed, and the abort test at 20 km failed because the stack hits the pod. Now testing an escape motor | Simulator |
| Player B | Science Lob 2 is recovered (+58.6 science). Next a second science lob | Live flight, then the simulator |
| A third player | Reproduces odd tool behaviour on a separate test server, so the run itself is not held up | Test server |

## Just finished

- [Step 11: Science Lob 2](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/), recovered at 13:02 UTC (05:02 PST on 23 December), +58.6 science, two contracts completed.
- [Step 10b: the first Minmus orbiter](/ksp-ai-bridge-on-lmp/careers/01/minmus-orbiter/), 12:03 to 12:23 UTC (04:03 to 04:23 PST on 23 December).
- Pictures of every craft in the building, and a table of commands for each flight, on every step page.

## Next

- A crewed Mun landing with one kerbal. Its four research nodes (315 science in all) are now researched, the last one, General Construction, after Science Lob 2. It still needs the Launch Pad at level 2 and the Astronaut Complex at level 2.
- Before that: an uncrewed lander, and a launch escape system for the crew, tested in the simulator first.
- Held until a craft can do them: a Flea haul that needs a steerable launcher, and a temperature survey that needs a probe that can land.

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
