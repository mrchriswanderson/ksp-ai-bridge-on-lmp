---
layout: page
title: "Career 1, step 4b: the TD-12 test sounding"
permalink: /careers/01/td12-lob/
---

# Step 4b: the TD-12 test sounding

- **Flown:** 2026-12-23, success: contract completed, recovered
- **Craft flown:** [TD-12 Test Sounding, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/TD12-Lob-v1.craft) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Jack G, in a live flight, 2026-12-23, 10:20 to 10:36 UTC (02:20 to 02:36 PST on 23 December; Kerbin Y1 D05 01:38 to 01:57)
- **Before this:** [Step 5: the first orbit](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/) (the same sounding-flight profile)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) and the [Kerbin date](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) beside them. A Kerbin date such as Y1 D05 01:38 reads Year 1, Day 5, 01:38 on Kerbin's 6-hour day (a Kerbin year has 426 days). Y1 D01 00:00 was the start of the career's mission clock, at 02:53 UTC on 2026-12-23 (18:53 PST on 22 December). By this flight the players' time warps had moved the Kerbin clock ahead of the Earth clock, so the Kerbin dates here are read from the flight record. A Kerbin date in a flight log is the flying player's own clock; elsewhere it is the newest time on the server. The two agree, except for the moments after another player's warp before this player has caught up. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

Complete the contract **Test [TD-12](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) Decoupler on a sub-orbital trajectory over [Kerbin](https://wiki.kerbalspaceprogram.com/wiki/Kerbin)**: stage a TD-12 decoupler between 140 and 150 km, on a [sub-orbital](https://en.wikipedia.org/wiki/Sub-orbital_spaceflight) path. It had been held since 04:10 UTC (20:10 PST on 22 December; Kerbin Y1 D01 01:16) because no craft type could do it. The reward: K$49,500, 10.9 reputation and 6 science. (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## The vehicle, and why

**[TD-12 Test Sounding](/ksp-ai-bridge-on-lmp/careers/01/crafts/td12-test-sounding/)** is [Science Orbiter 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/science-orbiter-1/) of [step 5](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/) rebuilt as a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket) (30 parts, 16.105 metric tons, K$14,455; [delta-v](https://wiki.kerbalspaceprogram.com/wiki/Delta-v) 3,904 m/s; "barely stable"): probe core, reaction wheel, [Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.), a **symmetric pair** of [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) parachutes, a [Z-100](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) battery, thermometer and [Mystery Goo](https://wiki.kerbalspaceprogram.com/wiki/Mystery_Goo%E2%84%A2_Containment_Unit), the [heat shield](https://wiki.kerbalspaceprogram.com/wiki/Heat_Shield_%281.25m%29), then **the TD-12 that is under test** (it is the pod's decoupler), 5 [FL-T200](https://wiki.kerbalspaceprogram.com/wiki/FL-T200_Fuel_Tank) tanks, 6 [winglets](https://wiki.kerbalspaceprogram.com/wiki/AV-T1_Winglet) and 2 fins, the [Swivel](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine), a second TD-12, the [Thumper](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster) limited to 85 % with 4 winglets. It reuses a profile already proven in a live flight.

**Option dropped: the Thumper contract.** A second contract, to stage the Thumper at 80 to 90 km, was tried with a stack that carried the empty Thumper under the Swivel. It tumbled (the nose 93 degrees off the airflow at 80 seconds) and hit the ground at 137 seconds. A 1.5-metric-ton dead booster under the Swivel makes the stack unstable. That contract needs a craft of its own.

**A clip, avoided.** A Mystery Goo at height 0.1 clipped into the battery (73 % inside); it sits lower, with no clipping warning.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-04b-td12-lob-vab-side.png" alt="TD-12 Test Sounding in the Vehicle Assembly Building, seen from the side">
  <figcaption>TD-12 Test Sounding in the Vehicle Assembly Building, side view.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-04b-td12-lob-vab-3q.png" alt="TD-12 Test Sounding in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>The same craft, three-quarter view.</figcaption>
</figure>

Craft file: [TD12-Lob.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/TD12-Lob.craft) (save it as `TD12 Lob.craft` in your save's `Ships/VAB` folder). (The craft kept its first name in the save's files, from before we called these flights soundings.)

## What it takes to build it

| | TD-12 Test Sounding |
| --- | --- |
| Total cost | K$14,455 by the build tool, paid at roll-out; K$5,382 comes back at recovery |
| Research | 153 science: Engineering 101 (5), Basic Rocketry (5), Survivability (15), Basic Science (45), General Rocketry (20; BACC Thumper and FL-T200 tanks), Flight Control (45; reaction wheel), Stability (18; winglets) |
| Buildings | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) at level 1 at its limit (30 parts); [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 1 (16.1 metric tons of 18). [Mission Control](https://wiki.kerbalspaceprogram.com/wiki/Mission_Control) level 2 and [Tracking Station](https://wiki.kerbalspaceprogram.com/wiki/Tracking_Station) level 2 for the aiming burn (a [maneuver node](https://wiki.kerbalspaceprogram.com/wiki/Maneuver_node)) |
| Also needed | No crew. The TD-12 contract accepted before launch |

## Flight profile

1. The whole ascent is one flight plan: the Thumper out at 49.5 seconds; the Swivel at 70 % throttle until the [apoapsis](https://wiki.kerbalspaceprogram.com/wiki/Orbit) passes 265,000 m (cut-off at 136.8 seconds, apoapsis 265.3 km, 696 m/s left).
2. Warp to 30 seconds before the apoapsis (242.6 seconds of Kerbin time, announced in the chat). A prograde node of 85 m/s, 22 seconds ahead, aims the fall at the grasslands. **The prediction tool did not include the unburned node** (it showed a landing on mountains), so the prediction is read again after the burn: -0.187 / -77.754, inside the planned envelope.
3. The test plan: wait until the altitude is below 146,000 m and the vertical speed below -1 m/s, stage the decoupler, then `ksp_land` with `deorbit=false`. The TD-12 fired at 632.7 seconds, at 146 km, falling and sub-orbital. The contract completed there.
4. Entry at 1,536 m/s; the parachutes semi-open at 12.3 km and 404 m/s (7.9 g), fully open 999 m above ground at 82 m/s.
5. Landing at 3.2 m/s on the grasslands at 0.181 / -77.747. Recovered at 10:36:08 (02:36:08 PST on 23 December; Kerbin Y1 D05 01:57).

The same flight plan was first flown in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/) (a separate save): TD-12 staged at 146 km, landing at 3.3 m/s.

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. The Kerbin date is Y1 D05 (Y1 D05) and the hour and minute on Kerbin's clock. Two flight plans flew this sounding flight. `lob-ascent-server` had eight steps: stage the Thumper; pitch 90, heading 270; wait for an altitude above 400 m; pitch 89, heading 270; wait for the Thumper to burn out; throttle 70 % and stage the Swivel; wait for an apoapsis above 265,000 m; throttle 0. `td12-stage-and-land` had three: wait for an altitude below 146,000 m and a vertical speed below -1 m/s; stage the TD-12; land. The flight record keeps each step and its result; the plan text itself was not saved.

| MET (s) | Command | What happened | When (UTC / PST / Kerbin) |
| --- | --- | --- | --- |
| 0 | Ascent plan, steps 1 and 2 | Stage 3: the Thumper lights (30 parts, 16.1 metric tons); pitch 90, heading 270. Lift-off | 10:21:44<br>23 Dec 02:21:44<br>Y1 D05 01:38 |
| 12.6 | Steps 3 and 4 | An altitude above 400 m reached; pitch 89, heading 270 | 10:21:57<br>23 Dec 02:21:57<br>Y1 D05 01:39 |
| 49.5 | Steps 5 and 6 | The Thumper has burned out; throttle 70 % and stage 2: six parts come off (decoupler, Thumper, four winglets) and the Swivel lights (24 parts, 8.26 metric tons) | 10:22:34<br>23 Dec 02:22:34<br>Y1 D05 01:39 |
| 136.8 | Steps 7 and 8 | Apoapsis above 265,000 m; throttle 0. Plan done. Flying to sub-orbital | 10:24:01<br>23 Dec 02:24:01<br>Y1 D05 01:41 |
| 141 to 357 | Warp | 50 times on rails, 5 s real, 3 min 36 s of Kerbin time | 10:24:06 to 10:24:11<br>23 Dec 02:24:06 to 02:24:11<br>Y1 D05 01:41 to 01:44 |
| 388 to 394 | `ksp_node` | The aiming node is set (twice) | 10:24:17 to 10:24:22<br>23 Dec 02:24:17 to 02:24:22<br>Y1 D05 01:45 |
| 406 | `ksp_execute_node` | 85 m/s prograde | 10:24:34<br>23 Dec 02:24:34<br>Y1 D05 01:45 |
| 422 | Program ended | Burn done: 85 m/s, residual 0.016. [Orbit](https://wiki.kerbalspaceprogram.com/wiki/Orbit) 265.3 km by minus 596.4 km (a sounding flight that falls into the atmosphere) | 10:24:50<br>23 Dec 02:24:50<br>Y1 D05 01:45 |
| 425 | Second plan, step 1 | Waits for an altitude below 146,000 m and a vertical speed below -1 m/s | 10:24:53<br>23 Dec 02:24:53<br>Y1 D05 01:45 |
| 633 | Step 1 done, step 2 | The altitude condition is met, falling at 146 km: the TD-12 is staged and 15 parts come off. "Test TD-12 Decoupler on a sub-orbital trajectory over Kerbin." completes (K$49,500) | 10:28:21<br>23 Dec 02:28:21<br>Y1 D05 01:49 |
| 633 | Step 3 | Atmospheric landing program started | 10:28:21<br>23 Dec 02:28:21<br>Y1 D05 01:49 |
| 690 | Situation | Enters the atmosphere at 1,536 m/s; 3 times physics warp for 22 s of Kerbin time | 10:29:18<br>23 Dec 02:29:18<br>Y1 D05 01:50 |
| 718.5 | [Heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature) peak | The Mystery Goo's skin is the hottest part of the flight, at 23.7 km: 660 °C (1,221 °F, 934 K), 77.8 % of the part's limit (limit 927 °C / 1,700 °F), from the percentage. (Temperatures marked "from the percentage" are the logged percentage times the part's limit; the flight record keeps only the percentage, and the part is the one the flight's logs name as hottest.) | 10:29:32<br>23 Dec 02:29:32<br>Y1 D05 01:50 |
| 731 | Parachutes | Out at 12,282 m and 405 m/s (7.9 g) | 10:29:44<br>23 Dec 02:29:44<br>Y1 D05 01:51 |
| 812 | Parachutes | Fully deployed at 82 m/s and 1,733 m | 10:31:06<br>23 Dec 02:31:06<br>Y1 D05 01:52 |
| 1,085 | Parachutes | Cut at 736 m | 10:35:38<br>23 Dec 02:35:38<br>Y1 D05 01:56 |
| 1,088 | Landing | Landed at 0.181 / -77.747, 3.2 m/s, peak 12.2 g. Plan done | 10:35:41<br>23 Dec 02:35:41<br>Y1 D05 01:57 |
| after | Recovery | Recovered: +K$5,382 | 10:36:05<br>23 Dec 02:36:05<br>Y1 D05 01:57 |

## Mission results

- **Contract:** completed (K$49,500, 10.9 reputation, 6 science).
- **Staged inside 140 to 150 km:** yes, at 146 km.
- **Heat:** the hottest part was the Mystery Goo, at 23.7 km on the way down: 660 °C (1,221 °F, 934 K), 77.8 % of the part's limit (from the percentage; limit 927 °C / 1,700 °F; the limit we set for the flight was 85 %). No part lost.
- **Peak g:** 12.23 at entry (a probe's profile), maximum q 37.5 kPa.
- **Program totals: funds, science and reputation:** K$445,115 / 126.6 / 129 before; K$499,998 / 132.8 / 139.9 after. No science experiment was run on the sounding flight.

Only this live flight was under way: a flying player holds the other player's warp, and one flight at a time was run.

### Program funds, from the server's record

Every change of funds the server recorded for this step's flights, in order. The two players share one budget, so the total in the read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (UTC / PST / Kerbin) |
| --- | --- | --- |
| Rolling the craft out to the pad | -K$14,455 | 10:21:26<br>23 Dec 02:21:26<br>Y1 D05 01:38 |
| Contract reward (the TD-12 test) | +K$49,500 | 10:28:21<br>23 Dec 02:28:21<br>Y1 D05 01:49 |
| Recovering the craft | +K$5,382 | 10:36:05<br>23 Dec 02:36:05<br>Y1 D05 01:57 |
| **Net for the step** | **+K$40,427** | |

## What we learned in the simulator

- **The Thumper contract needs its own craft.** The simulator run that carried the empty Thumper under the Swivel tumbled and hit the ground at 137 seconds, so we dropped that contract from this flight.
- **A Goo unit placed at height 0.1 clipped into the battery** (73 % inside). We moved it lower, with no clipping warning.
- **The same two-plan flight passed in the simulator** (the TD-12 staged at 146 km, landing at 3.3 m/s), and the live flight repeated it.

## Anomalies in the live flight, and lessons learned

- **[R4-389](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/4): the prediction tool (`ksp_land` with `predict=true`) ignores a planned but unburned node**, though its text says that maneuver nodes are included. We reproduced it in the simulator in 3 of 3 tries after it showed in the live flight. Our workaround: read the prediction from the planner that made the node, and use the prediction tool after the burn.
- **R4-388** (part ids are new at every launch): we now stage the decoupler by a flight plan's `stage` step, not by a part id read on the pad.
- **Goo heat:** the Goo on the Science Jr. reached 77.8 % of its limit (660 °C, 1,221 °F, 934 K, from the percentage). Next time we move it behind the instrument, or accept it.
- **Held contracts** (no craft that has flown can do them): a rendezvous of two vessels, five crew-report surveys off the flown tracks, atmospheric surveys at far waypoints, and the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun) surface science. We hold them until a craft can do them.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-04b-td12-lob-pad.png" alt="TD-12 Test Sounding on the launch pad at night">
  <figcaption>TD-12 Test Sounding on the pad, at night.</figcaption>
</figure>
