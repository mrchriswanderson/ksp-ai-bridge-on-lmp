---
layout: page
title: "How we test: the offline practice game"
permalink: /careers/01/offline-practice/
---

**Status: draft, written from day 1 of Career 1 (2026-12-23).** Career 1 allows no revert and no reload, so every new craft and every risky part of a flight is first flown in an **offline practice game**: a separate save on the same game install, with no server, every part and every building unlocked, and nothing that counts. This page says how that works, how much real time it took on day 1, what it tested, and what it cannot test.

## The process

1. **A design is flown once offline before it flies on the server.** This is the rule for every new craft, and for every risky segment (the first ascent, the first landing, the first entry). The server flight is the one that counts.
2. **Each run is judged against targets set before the flight.** For example: parachute fully open at least 500 m above the ground, touchdown at 8 m/s or less, g-forces at 6 or less (later restated for a single-frame peak), heat at 85 % of a part's limit or less, electric charge above zero at the parachute, parts in symmetric pairs, no part clipped into another, at most 30 parts and 18 tonnes. When a target cannot be met, the rule is to stop and report, not to widen it.
3. **A passed run is accepted, or a failed one changes the design.** The design then goes to the server with the same build call. Before the launch: `ksp_multiplayer parts` checks every part against the server's list, and a line in the multiplayer chat tells the other player that a flight is coming.
4. **Uncrewed before crewed.** A launcher that will carry a kerbal first flies the whole trip uncrewed on the server.
5. **The offline game is only a rehearsal.** Parts the career has not researched may be unlocked there, so a design is built only from parts the career has (plus at most one new node).

## Real time, day 1

Times come from the status read-outs and the step logs; where a start or end is not logged, the figure is an estimate and says so.

| | Player A | Player B |
| --- | --- | --- |
| Time in the offline practice game on day 1 | about 3.1 hours of logged sessions (188 min); about 4.5 hours with the waiting between flights | about 6.2 hours (372 min, part estimated) |
| Flights offline | about 29 | about 26 |
| Time on the server | about 3.9 hours, about 9 flights | about 2.3 hours (to 10:57 UTC), about 7 flights |
| Share of the time spent offline | about 45 % | about 73 % |

Together about 9 hours of real time in the offline practice game, against about 6 on the server. The most expensive offline sessions were the ones for the Mun probe (72 minutes for three runs) and the second orbiter (75 minutes for eight). The study of the Mun lander took Player A about 30 minutes on its own.

From day 2 each session logs its start and stop time, so the figures become exact.

## What was tested, and what it decided

| Step | Offline runs | What they decided |
| --- | --- | --- |
| [1: the Flea hop](/ksp-ai-bridge-on-lmp/careers/01/flea-hop/) | 3 | The default parachute deploy altitude (1,000 m) opens too late: 5,000 m was set. The one-frame g-spike at the parachute's opening cannot be softened by altitude: the target was restated |
| [2 and 3: the Hammer hop](/ksp-ai-bridge-on-lmp/careers/01/hammer-hop/) | 7 | A decoupler is needed to drop the dead booster, and a parachute step must also trigger on altitude (two kerbals were lost, in the practice game only). The Hammer is limited to 40 %. The pod's own antenna cannot send science |
| [4: the test hops](/ksp-ai-bridge-on-lmp/careers/01/test-hops/) | 13 and 1 | A stack of three boosters reaches the contract window; the Flea haul cannot fly with this stack and was split off. A drogue first and the radial parachutes 2 seconds later land the probe softly |
| [5: the first orbit](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/) | about 4 for Orbiter 1, 8 for Orbiter 2, 2 for the science lob | The Thumper design reaches orbit where the Hammer one tumbles. The full-power Thumper tumbles at Mach 1; an 80 % limit and winglets fix it. A battery overheats unless moved. The science lob lands within a few kilometres of its prediction |
| [6: the first crewed orbit](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-orbit/) | 8 | Two round trips and six aborts, from 80 m to 45 km. A battery was added after a run ended with 5 % charge. Parachutes should be staged near 8 km, not 15 |
| [4b: the TD-12 lob](/ksp-ai-bridge-on-lmp/careers/01/td12-lob/) | 2 | The Thumper contract's stack tumbles and was dropped; the decoupler lob passed and was repeated on the server |
| [9: the Mun flyby](/ksp-ai-bridge-on-lmp/careers/01/mun-probe/) | 3 | The recipe for a free return, and that parts beside a heat shield burn off at 3 km/s: the Goo was left off |
| [10: the Mun orbiter](/ksp-ai-bridge-on-lmp/careers/01/mun-orbiter/) | 2 | A capsule with two batteries keeps its charge to the ground. The orbiter's sends used 267.5 units of charge in practice, the same as on the server |

## What the practice game cannot test

- **Science values.** The offline game does not track science, so what a reading is worth is read on the server before it is taken or sent. (A reading sent for nothing cost 48 units of charge on day 1.)
- **Funds, reputation, contracts and first-time awards.** None is tracked offline, so a contract's completion is read on the server.
- **Anything about the server or the other player:** the chat, the server's warp notices, the other player holding a warp, crew respawn, and the revert rule.
- **The career's limits.** The practice game has every building at its top level, so the 30-part limit of the Vehicle Assembly Building at level 1 and the missing action groups do not show there.
- **Part numbers.** A part's id changes at every launch, so a flight plan written with an id from the practice game or from the pad fails on the server (R4-388).
- **Some real failures.** The practice game did not show the early end of a wait on a server message (R4-386), and the loss of the second orbiter at touchdown was not reproduced in eight tries in the practice game and on a second server (R4-387).
- **Some aerodynamics.** Several tumbles were judged from the build tool's estimate rather than shown.

## What we learned about testing

- A rehearsal that passes does not prove the server flight. Each difference between the two (a chat message, an id, a clock that keeps running) is a finding.
- The most valuable offline runs were the ones that failed: the two lost kerbals, the three tumbling Thumpers, the Goo that burned off.
- Rehearsal time is the larger share of the work: for Player B nearly three quarters of the day.
