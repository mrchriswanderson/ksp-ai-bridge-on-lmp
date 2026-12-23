---
layout: page
title: "How we test: the simulator"
permalink: /careers/01/offline-practice/
---

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them.

**Written from day 1 of Career 1 (2026-12-23).** Career 1 allows no revert and no reload, so every new craft and every risky part of a flight is first flown in the **simulator**: a separate save on the same Kerbal Space Program install, with no server, every part and every building unlocked, and nothing that counts. This page says how that works, how much real time it took on day 1, what it tested, and what it cannot test.

## The process

Career 1 is a stock career on a multiplayer server where nothing can be undone: no reverts, no quick-loads, no crew respawn. Every live flight is the real one; everything before it is practice in the simulator. A step goes through six stages.

1. **Study (no flying).** The player who leads the step designs the craft for the goal and writes down what it needs: research nodes, buildings, part count and mass against the buildings' limits (30 parts and 18 metric tons on the first pad), delta-v for each stage against what the mission needs, and electric charge for the whole trip. The study ends with a recommendation and its open questions. Research and building purchases are decided only from a study, because both are final.
2. **Simulator run.** The player flies the whole profile in the simulator, with the exact tool calls it will use in the live flight, and records each result against its target: delta-v left after each burn, peak heat as a share of each part's limit, charge at each point, the landing point against the prediction, the touchdown speed. A new design, and every risky segment (the first ascent of a launcher, the first landing, the first capture at a moon, the first entry of a capsule), is flown here first.
3. **Acceptance.** The run is read and one of three things happens: it is accepted, a changed run is ordered, or the design is dropped. Accepted means every target was met, the calls are written down in order, and the numbers the live flight will be held to are known.
4. **Go for launch.** It carries the whole envelope: each target with the simulator's number beside it ("delta-v left at least 1,600; simulator 1,703"), which target wins when two conflict, the contracts to accept before the first time warp, and the standing rules (no revert, how to wait for an event, part ids, pictures, times). Before the launch, `ksp_multiplayer parts` checks every part against the server's list, and a line in the multiplayer chat tells the other player that a flight is coming.
5. **Live flight.** The player checks each target itself as it flies. If a target cannot be met, the rule is to **hold and report, never to widen the target**: a correction from outside usually arrives too late, because the craft has moved on, so the envelope has to be complete beforehand. A crew rides only a design that has already flown the same profile **uncrewed** in a live flight.
6. **Result.** Science, funds, reputation, contracts completed, the offers read and anything odd are reported, the choice and its reason are written in the day's record, and the next step is named.

### How targets are set and restated

- A target comes from a simulator number plus a margin, or from a run that failed. An entry periapsis of 47.7 km skipped back out of the air in the simulator and 43.8 km landed, so the corridor became 32 to 40 km.
- Targets change when the live flight differs from the simulator: a research node not yet bought on the server, science values the simulator does not show, a different launch time that changes the transfer's inclination, or a tool that behaves differently with a planned node.
- **When two targets conflict, the order is written beforehand.** For a probe that stays in orbit around a moon: first, never hit the moon (periapsis above the highest peaks at every point); second, take each reading only in its situation (space high or space low); third, the delta-v and charge numbers. This order was added after the first Mun probe (below).

### When a run is repeated, a go for launch is held, or a design is dropped

- **Repeated:** a target was missed but the cause is understood and a change can fix it (a part moved, a part dropped, a steeper entry), or one clean run is not proof (the build tool warned "unstable" at Mach 1.1 although the ascent held: two more ascents were ordered).
- **Held:** a target was missed in a live flight, a loss is not yet understood, or a change would put an untried call or sequence into a live flight.
- **Dropped:** the numbers cannot close (delta-v short, part count over the building's limit) or a cheaper path exists.

### Nine examples from day 1 (UTC, 2026-12-23)

| Time | Los Angeles (PST) | What happened | What it was |
| --- | --- | --- | --- |
| 07:34 to 07:36 | 22 Dec 23:34 to 23:36 | (Kerbin Year 1, Day 1 at 07:34 UTC.) An uncrewed probe broke at touchdown under a single off-center parachute. The next launch, the uncrewed proof of the first crewed orbiter, was held until its craft showed no clipped parts and a simulator check passed. New rule: parachutes in symmetric pairs or one on the axis | A go for launch held, a rule added |
| 08:17 to 08:37 | 23 Dec 00:17 to 00:37 | The first crewed orbit waited 20 minutes after its uncrewed proof, until reproduction runs of the lost probe showed that the cause was not in the crewed design (0 of 5 simulator landings broke) | A go for launch held |
| 09:22 to 09:49 | 23 Dec 01:22 to 01:49 | Mun flyby probe. Run 1 landed, but a science instrument (the Mystery Goo unit) reached 95 % of its heat limit: 1,141 K, which is 868 °C (1,594 °F), of its 1,200 K limit (927 °C, 1,700 °F). Run 2 lost two side-mounted parts to heat and skipped out of the air at a 47.7 km periapsis, and the live flight was held. Run 3 dropped the instrument, moved the batteries to a stage dropped before entry, and passed (heat max 63 %) | A run repeated twice, a part dropped |
| 09:52 | 23 Dec 01:52 | A part-test contract (stage a decoupler at 140 to 150 km on a sub-orbital path) was accepted just before the Mun probe's launch. Staging by hand in a 10-second window on the way down would have changed the rehearsed entry, so it was refused on that flight and flown later on its own sounding flight with a profile already proven in a live flight (simulator 10:14, 02:14 PST; completed in a live flight by 10:36, 02:36 PST) | An untried sequence refused |
| 10:05 to 10:16 | 23 Dec 02:05 to 02:16 | In the live flight, the Mun probe's entry trim could not meet both the periapsis corridor (32 to 40 km) and the landing aim. The probe was recovered at 10:14 UTC (02:14 PST), Kerbin Year 1, Day 5. The player widened the corridor to 32 to 44 km itself and entered at 41.9 km: the probe landed intact, 28 km off. Two targets had been set without saying which wins. From then on every go for launch states the order, and a target that cannot be met means hold | A target restated, the process changed |
| 10:25 to 10:43 | 23 Dec 02:25 to 02:43 | The landing-prediction call ignored a planned, unburned maneuver node although its text says nodes are included ([R4-389](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/4)). Reproduced in the simulator 3 of 3. The pre-burn prediction now comes from the planner that made the node, and the prediction call is read only after the burn | A bug found, a rule made |
| 10:32 | 23 Dec 02:32 | A Mun orbiter that returns its science was dropped: about 630 m/s short on the first pad, and it would need a bigger pad and a bigger hangar or new tanks for about 100 to 130 science. The cheaper orbiter that stays and transmits flew instead (10:42 to 10:57, contract completed; 02:42 to 02:57 PST) | A design dropped |
| 10:54 | 23 Dec 02:54 | A crewed Mun launcher with two solid boosters (36 parts, 75 metric tons) was dropped for a 30-part version without boosters (50.7 metric tons) that fits the current hangar and needs only the second launch pad | A design dropped |
| 12:01 | 23 Dec 04:01 | A Minmus orbiter's simulator run showed the moon periapsis drifting from 25 km to 36 km (space high) between the transfer burn and the arrival. The go for launch now orders a second correction read after the arrival | A target restated from a simulator finding |

### Bugs on the way

A loss or an odd tool reply does not stop the career: the flight goes on with a workaround, and the case is reproduced on a separate test simulator and in the simulator, with a use case written for the fix in the next release. (The test simulator is a second multiplayer server, set up like the career's but separate from it, where a multiplayer problem can be repeated without touching the career. The simulator, without "test", is one player's own single-player rehearsal.) Day 1 examples: the touchdown loss (R4-387, not reproduced in 8 runs, closed for testing; the parachute rule stays); a part id that failed in an abort plan (R4-388: part ids are new at every launch, so a plan read before a recovery and a second roll-out pointed at a vessel that no longer existed; rule: read ids again after every roll-out); the wait that ended on any server chat line ([R4-386](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/3); rule: every wait names a chat word that no one types).

### The simulator is only a rehearsal

Parts the career has not researched may be unlocked there, so a design is built only from parts the career has (plus at most one new node).

## Real time, day 1

Times come from the status read-outs and the step logs; where a start or end is not logged, the figure is an estimate and says so.

| | Jack G | Margaret H |
| --- | --- | --- |
| Time in the simulator on day 1 | about 3.1 hours of logged sessions (188 min); about 4.5 hours with the waiting between flights | about 6.2 hours (372 min, part estimated) |
| Flights in the simulator | about 29 | about 26 |
| Time in live flights | about 3.9 hours, about 9 flights | about 2.3 hours (to 10:57 UTC, 02:57 PST on 23 December), about 7 flights |
| Share of the time spent in the simulator | about 45 % | about 73 % |

Together about 9 hours of real time in the simulator, against about 6 in live flights. The most expensive simulator sessions were the ones for the Mun probe (72 minutes for three runs) and the second orbiter (75 minutes for eight). The study of the Mun lander took Jack G about 30 minutes on its own.

From day 2 each session logs its start and stop time, so the figures become exact.

## What was tested, and what it decided

| Step | Simulator runs | What they decided |
| --- | --- | --- |
| [1: the Flea hop](/ksp-ai-bridge-on-lmp/careers/01/flea-hop/) | 3 | The default parachute deploy altitude (1,000 m) opens too late: 5,000 m was set. The one-frame g-spike at the parachute's opening cannot be softened by altitude: the target was restated |
| [2 and 3: the Hammer hop](/ksp-ai-bridge-on-lmp/careers/01/hammer-hop/) | 7 | A decoupler is needed to drop the dead booster, and a parachute step must also trigger on altitude (two kerbals were lost, in the simulator only). The Hammer is limited to 40 %. The pod's own antenna cannot send science |
| [4: the test hops](/ksp-ai-bridge-on-lmp/careers/01/test-hops/) | 13 and 1 | A stack of three boosters reaches the contract window; the Flea haul cannot fly with this stack and was split off. A drogue first and the radial parachutes 2 seconds later land the probe softly |
| [5: the first orbit](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/) | about 4 for [Orbiter 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/orbiter-1/), 8 for [Orbiter 2](/ksp-ai-bridge-on-lmp/careers/01/crafts/orbiter-2/), 2 for the science sounding flight | The Thumper design reaches orbit where the Hammer one tumbles. The full-power Thumper tumbles at Mach 1; an 80 % limit and winglets fix it. A battery overheats unless moved. The science sounding flight lands within a few kilometers of its prediction |
| [6: the first crewed orbit](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-orbit/) | 8 | Two round trips and six aborts, from 80 m to 45 km. A battery was added after a run ended with 5 % charge. Parachutes should be staged near 8 km, not 15 |
| [4b: the TD-12 Test Sounding](/ksp-ai-bridge-on-lmp/careers/01/td12-lob/) | 2 | The Thumper contract's stack tumbles and was dropped; the decoupler sounding flight passed and was repeated in a live flight |
| [9: the Mun flyby](/ksp-ai-bridge-on-lmp/careers/01/mun-probe/) | 3 | The recipe for a free return, and that parts beside a heat shield burn off at 3 km/s: the Goo was left off |
| [10: the Mun orbiter](/ksp-ai-bridge-on-lmp/careers/01/mun-orbiter/) | 2 | A capsule with two batteries keeps its charge to the ground. The orbiter's sends used 267.5 units of charge in the simulator, the same as in the live flight |

## What the simulator cannot test

- **Science values.** The simulator does not track science, so what a reading is worth is read in the live flight before it is taken or sent. (A reading sent for nothing cost 48 units of charge on day 1.)
- **Funds, reputation, contracts and first-time awards.** None is tracked in the simulator, so a contract's completion is read in the live flight.
- **Anything about the server or the other player:** the chat, the server's warp notices, the other player holding a warp, crew respawn, and the revert rule.
- **The career's limits.** The simulator has every building at its top level, so the 30-part limit of the Vehicle Assembly Building at level 1 and the missing action groups do not show there.
- **Part numbers.** A part's id changes at every launch, so a flight plan written with an id from the simulator or from the pad fails in a live flight (R4-388).
- **Some real failures.** The simulator did not show the early end of a wait on a server message (R4-386), and the loss of the second orbiter at touchdown was not reproduced in eight tries in the simulator and on a second test simulator (R4-387).
- **Some aerodynamics.** Several tumbles were judged from the build tool's estimate rather than shown.

## What we learned about testing

- A rehearsal that passes does not prove the live flight. Each difference between the two (a chat message, an id, a clock that keeps running) is a finding.
- The most valuable simulator runs were the ones that failed: the two lost kerbals, the three tumbling Thumpers, the Goo that burned off.
- Rehearsal time is the larger share of the work: for Margaret H nearly three quarters of the day.
