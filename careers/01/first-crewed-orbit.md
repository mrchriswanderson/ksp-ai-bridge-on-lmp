---
layout: page
title: "Career 1, step 6: the first crewed orbit"
permalink: /careers/01/first-crewed-orbit/
---

# Step 6: the first crewed orbit (Crew Orbiter 1)

- **Flown:** 2026-12-23, success: [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/) in orbit and home safely
- **Craft flown:** [Crew Orbiter 1, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Crew-Orbiter-1-v1.craft) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Jack G, in a live flight, 2026-12-23: the uncrewed proof 07:35 to 08:16 UTC (23:35 PST on 22 December to 00:16 PST on 23 December; Y1 D01 04:41 to 05:22 on the Kerbin clock), the crewed flight 08:38 to 09:18 UTC (00:38 to 01:18 PST on 23 December; Y1 D01 05:48 to Y1 D02 00:29)
- **Before this:** [Step 5: the first orbit](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Times are UTC (Earth), with Los Angeles time (PST, UTC minus 8 hours) beside them, and the [Kerbin date](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) where the flight record gives it. In the tables a Kerbin date reads "Y1 D01 05:48": Year 1, Day 1, 05:48 on the Kerbin clock (a Kerbin day has 6 hours, a year 426 days). A Kerbin date in a flight log is the flying player's own clock; elsewhere it is the newest time on the server. The two agree, except for the moments after another player's warp before this player has caught up. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

Put a kerbal in [orbit](https://wiki.kerbalspaceprogram.com/wiki/Orbit) and bring the kerbal back alive: orbit above 70 km, a de-orbit burn, a landing on the target land with no part lost, and a recovered pod, with the pilot's g-forces and the [heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature) under the limits we set. No contract of its own asked for it: the "Orbit [Kerbin](https://wiki.kerbalspaceprogram.com/wiki/Kerbin)!" contract had already been completed by the uncrewed probe of [step 5](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/). The reasons are the career's: it is the first step to bigger crews, and the first time a kerbal's life is at stake. A lost kerbal never comes back in Career 1.

So the rule is: **the same craft flies uncrewed first, and a crew rides only a launcher that has already made the whole trip.**

The [Astronaut Complex](https://wiki.kerbalspaceprogram.com/wiki/Astronaut_Complex) is still at level 1 ("Kerbals can disembark only on Kerbin"), so there is no spacewalk and no flag in orbit. Level 2 (K$75,000) was affordable, but nothing needed it before the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun), so it was not bought. (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## The vehicle, and why

**[Crew Orbiter 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/crew-orbiter-1/)** (24 parts, 16.38 metric tons, K$6,705 at roll-out; [delta-v](https://wiki.kerbalspaceprogram.com/wiki/Delta-v) 3,680 m/s in vacuum: [Thumper](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster) 970 and [Swivel](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine) 2,710; lift-off [thrust-to-weight](https://wiki.kerbalspaceprogram.com/wiki/Thrust-to-weight_ratio) 1.56; stages: Thumper; decoupler and Swivel; the pod's decoupler; the parachutes):

| Part | Role |
| --- | --- |
| [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core | Lets the same craft fly uncrewed for the proof flight. It has no top attachment point, so the [Mk16](https://wiki.kerbalspaceprogram.com/wiki/Mk16_Parachute) parachute could not go on top |
| Small Inline Reaction Wheel | Points the de-orbit burn and the entry attitude |
| [Mk1 Command Pod](https://wiki.kerbalspaceprogram.com/wiki/Mk1_Command_Pod), crew of one | The kerbal's seat |
| 2 x [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) radial parachutes, at 0 and 180 degrees | Placed away from the pod's hatch, and **in a symmetric pair** (see [step 5](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/)) |
| [Z-100](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) battery | Added after a practice run ended with 5 % of its electric charge at touchdown: the wheel, the probe and the pod all draw power |
| 1.25 m [heat shield](https://wiki.kerbalspaceprogram.com/wiki/Heat_Shield_%281.25m%29), 200 units of ablator, then a [TD-12](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) decoupler | The pod separates from the rest before entry, shield first |
| 5 x [FL-T200](https://wiki.kerbalspaceprogram.com/wiki/FL-T200_Fuel_Tank) tanks, 4 [Basic Fins](https://wiki.kerbalspaceprogram.com/wiki/Basic_Fin), the LV-T45 Swivel, a TD-12 decoupler | The second stage |
| BACC Thumper at full thrust, with 4 Basic Fins | The first stage |

The research behind it: **Flight Control** for the wheel (45 science) and **Stability** for the [winglets](https://wiki.kerbalspaceprogram.com/wiki/AV-T1_Winglet) (18 science, science 22.1 to 4.1). The launcher is the Thumper-and-Swivel line first flown by [Orbiter 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/orbiter-1/). [Orbiter 2](/ksp-ai-bridge-on-lmp/careers/01/crafts/orbiter-2/)'s practice runs had shown that a full-power Thumper tumbled at Mach 1.0 to 1.2, so the tumble had to be designed out before a crew rode it. The fins on the lowest tank did it: without them the second stage was "unstable" by 0.47 m; with them, "stable" in every stage (0.7 m margin at Mach 1 with the Thumper full, 0.76 to 0.84 m with the Swivel stage).

**Aborts.** The [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) at level 1 has no action groups, and no launch escape part is researched. An abort is therefore one flight plan of two steps run 0.1 seconds apart: decouple the pod, then open all parachutes (the ascent program is stopped first). Six aborts were flown in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/): at 170 m (31 m/s, 1.4 g), 2,100 m, 7,000 m (the last point with the Thumper still burning), 10,100 m (coasting), 20 km (with the Swivel burning, 3.44 g) and 45 km (after the Swivel burn). All six passed: parachutes fully open at least 500 m above ground, touchdown at 4.2 m/s or less, no part destroyed. There is **no abort from orbit**: the pod has no engine, so the Swivel stage must do the de-orbit burn before the pod leaves.

**Two practice round trips** (a simulator run, 06:40 to 07:25 UTC, 22:40 to 23:25 PST on 22 December; the simulator keeps its own Kerbin clock, so there is no Kerbin date):

| | Round trip 1 | Round trip 2 |
| --- | --- | --- |
| Orbit | 84.0 by 80.1 km, inclination 0.11 | 84.0 by 80.1 km |
| De-orbit | 43.9 m/s retrograde, [periapsis](https://wiki.kerbalspaceprogram.com/wiki/Orbit) 30 km | 95 m/s from a planned correction (periapsis 54.5 km) |
| Entry heat, max | 48 % | 45.8 % |
| Entry g, sampled | 2.6 | 2.65 |
| Chute staged at | 15.6 km, 430 m/s (too high: 7.36 g at the opening) | 8.6 km, 262 m/s |
| Touchdown | 0.2 m/s (in the sea, the track put the entry over water) | 0.8 m/s on land, 14 km west of the aim |

What the runs taught: stage the parachutes near 8 km, not 15; the retrograde attitude hold must be set again after each warp (20 to 30 degrees of error right after one); the pod separates about 100 seconds before the air.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-06-crew-orbiter-1-vab-side.png" alt="Crew Orbiter 1 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Crew Orbiter 1 in the Vehicle Assembly Building, side view.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-06-crew-orbiter-1-vab-3q.png" alt="Crew Orbiter 1 in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>The same craft, three-quarter view.</figcaption>
</figure>

Craft file: [Crew-Orbiter-1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Crew-Orbiter-1.craft) (save it as `Crew Orbiter 1.craft` in your save's `Ships/VAB` folder).

## What it takes to build it

| | Crew Orbiter 1 |
| --- | --- |
| Total cost | K$6,705 by the build tool, paid at roll-out; K$6,740 with Jebediah Kerman aboard (K$35 more). K$2,568 comes back at the uncrewed recovery, K$2,599 at the crewed one |
| Research | 153 science: Engineering 101 (5), Basic Rocketry (5), Survivability (15; heat shield, Mk2-R parachutes), Basic Science (45; probe core, battery), General Rocketry (20; Thumper, FL-T200), Flight Control (45; reaction wheel), Stability (18; winglets) |
| Buildings | Vehicle Assembly Building level 1 (24 of 30 parts); [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 1 (16.38 metric tons of 18). [Mission Control](https://wiki.kerbalspaceprogram.com/wiki/Mission_Control) and [Tracking Station](https://wiki.kerbalspaceprogram.com/wiki/Tracking_Station) level 2 for the de-orbit correction ([maneuver nodes](https://wiki.kerbalspaceprogram.com/wiki/Maneuver_node)). The Astronaut Complex stays at level 1: no spacewalk is needed |
| Also needed | A pilot (Jebediah Kerman), after the same craft has flown the whole trip uncrewed |

## Flight profile

### The uncrewed proof, Jack G, 07:35 to 08:16 UTC (23:35 PST on 22 December to 00:16 PST on 23 December; Y1 D01 04:41 to 05:22)

1. Roll the craft out with no crew (`crew` read back as 0), tell the other player in the chat, `ksp_ascent` to 80 km with no warp.
2. Orbit **84.2 by 80.0 km**, inclination 0.64, 275 m/s left, 229 seconds after launch.
3. `ksp_plan` with `correct` (aim: latitude -0.1, longitude -77, in 1,300 seconds, periapsis 20 to 60 km): a burn of **89.4 m/s**, periapsis 56.2 km, predicted landing -0.098 / -77.19 on land. `ksp_execute_node` with no warp, residual 0.014 m/s. (`ksp_land predict` before the burn answers "does not come down into any air"; it works after.)
4. Separate the pod at 08:02 (00:02 PST on 23 December; Y1 D01 05:08), about 100 seconds before the air, then `ksp_attitude` retrograde.
5. Entry: heat peak 445 °C (833 °F, 718 K), 59.8 % of the part's limit (limit 927 °C / 1,700 °F), from the percentage, on the battery (temperatures marked "from the percentage" are the logged percentage times the part's limit; the flight record keeps only the percentage, and the part is the one the flight's logs name as hottest); g 2.71 sampled. Parachutes staged at 8,105 m and 253 m/s; fully open 998 m above ground; touchdown **0.3 m/s**, 9 km west of the prediction. Recovered 08:16 (00:16 PST; Y1 D01 05:22).

### The crewed flight, 08:38 to 09:18 UTC (00:38 to 01:18 PST on 23 December; Y1 D01 05:48 to Y1 D02 00:29)

The pilot is **Jebediah Kerman**, level 0 with 1 experience. The craft was first rolled out at 08:18 (00:18 PST on 23 December; Y1 D01 05:24) and recovered from the pad at 08:20 (00:20 PST; Y1 D01 05:26): the wait could pass half an hour, the probe core drains about 0.03 units of charge a second (a full hour costs about 100 of the 160), and Margaret H needed the pad. Jebediah went back on the roster and the cost was refunded. The crewed flight went ahead at 08:37 (00:37 PST; Y1 D01 05:48).

The go rested on three points: the simulator landings of the same probe stage had not broken in five tries; the uncrewed proof landed upright at 0.3 m/s; and the craft has no clipped parts and carries two parachutes (see the loss of Orbiter 2 in step 5).

**An automatic abort watcher** ran beside the ascent: a second flight plan that waits for a part lost, or a turn rate above 25 degrees a second, or the nose more than 15 degrees off the airflow with dynamic pressure above 3 kPa below 30 km, and then stops the ascent, decouples the pod and opens the parachutes. **It fired falsely at 82.3 seconds** (about 30 km, the Swivel burning): the nose was 16 degrees off the airflow at 4.12 kPa, which is inside this craft's normal swing in the gravity turn at Mach 3.5. The first step stopped the ascent (throttle 0, stability assist on), the decouple step failed (see "Anomalies in the live flights, and lessons learned"), so nothing separated and Jebediah stayed at 0.03 g. Jack G restarted the ascent at once from 43 km ([apoapsis](https://wiki.kerbalspaceprogram.com/wiki/Orbit) 75.6 km), and dropped the watcher for the rest of the flight.

1. Orbit **82.2 by 77.8 km**, inclination 0.59, 227 m/s left, 228 seconds after launch; ascent g sampled at 5.29 to 5.46, peaking at circularization.
2. Coast in real time, no warp, with the stability assist on. The electric charge went from 160 to 131 in 17 minutes.
3. De-orbit: the same `ksp_plan` correction gave **78.8 m/s**, periapsis 57.0 km, predicted landing -0.099 / -77.206 (checked with `ksp_land predict` after the burn). Executed with no warp, residual 0.011 m/s.
4. Separate the pod about 100 seconds before the air, hold retrograde.
5. Entry: heat peak 416 °C (781 °F, 689 K), **57.4 %** of the part's limit (limit 927 °C / 1,700 °F), from the percentage, on the battery; g sampled at most **2.72**; per-frame peak 9.28 at the parachute's opening. Parachutes staged at 8,205 m and 259 m/s, fully open 995 m above ground. The pod hung straight under the pair.
6. Touchdown **0.2 m/s** on land at -0.053 / -78.217. Electric charge 98.5 of 160, ablator 170.8 of 200, no part lost. Recovered at 09:18 (01:18 PST on 23 December; Y1 D02 00:29).

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. The uncrewed proof used single calls and programs. The crewed flight also ran a flight plan, `crew-abort-watch`, beside the ascent.

### The uncrewed proof, 07:35 to 08:16 UTC (23:35 PST on 22 December to 00:16 PST on 23 December; Y1 D01 04:41 to 05:22)

| MET (s) | Command | What happened | When (UTC / PST / Kerbin date) |
| --- | --- | --- | --- |
| 0 | `ksp_ascent` | Ascent to 80 km started; the Thumper lights (auto-staged). Lift-off | 07:35:12<br>22 Dec 23:35:12<br>Y1 D01 04:41 |
| 43 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The Thumper burns out; the next stage lights (auto-staged) | 07:35:55<br>22 Dec 23:35:55<br>Y1 D01 04:42 |
| 89 | Coast | The craft turns 24 degrees off the airflow with the engine off (Mach 3.6); steered with the engine gimbal at 20 % | 07:36:41<br>22 Dec 23:36:41<br>Y1 D01 04:43 |
| 149 | Situation | Flying to [sub-orbital](https://en.wikipedia.org/wiki/Sub-orbital_spaceflight) | 07:37:41<br>22 Dec 23:37:41<br>Y1 D01 04:44 |
| 226 | Situation | In orbit | 07:38:58<br>22 Dec 23:38:58<br>Y1 D01 04:45 |
| 229 | Program ended | Ascent finished: 84.2 by 80 km, inclination 0.64 degrees. The stability assist cannot hold this craft and is left off | 07:39:01<br>22 Dec 23:39:01<br>Y1 D01 04:45 |
| 1,537 | `ksp_execute_node` | De-orbit burn, 89.4 m/s, in 26 s | 08:00:49<br>23 Dec 00:00:49<br>Y1 D01 05:07 |
| 1,569 | Program ended | Burn done: residual 0.014 m/s. Orbit 110 by 56.2 km | 08:01:21<br>23 Dec 00:01:21<br>Y1 D01 05:07 |
| 1,579 | `ksp_control` stage (1) | The pod separates: 11 parts off (decoupler, five tanks, four fins, the Swivel), 7 parts and 1.35 metric tons left | 08:01:32<br>23 Dec 00:01:32<br>Y1 D01 05:07 |
| 1,679 | Situation | Enters the atmosphere | 08:03:11<br>23 Dec 00:03:11<br>Y1 D01 05:09 |
| 2,233 | `ksp_control` stage (0) | The two parachutes at 253 m/s and 8,105 m | 08:12:25<br>23 Dec 00:12:25<br>Y1 D01 05:18 |
| 2,275 | Parachutes | Deployed at 111 m/s and 1,804 m | 08:13:08<br>23 Dec 00:13:08<br>Y1 D01 05:19 |
| 2,458 | Parachutes | Cut at 807 m. First-time award for the return from orbit (K$24,000) | 08:16:10<br>23 Dec 00:16:10<br>Y1 D01 05:22 |
| 2,468 | Recovery | Recovered: +K$2,568 | 08:16:30<br>23 Dec 00:16:30<br>Y1 D01 05:22 |

### A short pad session, 08:18 to 08:20 UTC (00:18 to 00:20 PST on 23 December; Y1 D01 05:24 to 05:26)

At 08:17:56 (00:17:56 PST on 23 December; Y1 D01 05:24) the craft was rolled out with Jebediah Kerman aboard (K$6,740), and at 08:18:42 (00:18:42 PST; Y1 D01 05:25) it was recovered from the pad with a full refund. It never lifted off (see the text above for why).

### The crewed flight, 08:38 to 09:18 UTC (00:38 to 01:18 PST on 23 December; Y1 D01 05:49 to Y1 D02 00:29)

| MET (s) | Command | What happened | When (UTC / PST / Kerbin date) |
| --- | --- | --- | --- |
| 0 | Plan `crew-abort-watch`, step 1 of 5 | A wait for any of the danger signs: the nose more than 15 degrees off the airflow, dynamic pressure above 3 kPa, altitude below 30,000 m | 08:37:58<br>23 Dec 00:37:58<br>Y1 D01 05:48 |
| 0 | `ksp_ascent` | Ascent to 80 km; the Thumper lights. Lift-off | 08:38:02<br>23 Dec 00:38:02<br>Y1 D01 05:49 |
| 43 | Staging | The Thumper burns out; the next stage lights | 08:38:45<br>23 Dec 00:38:45<br>Y1 D01 05:49 |
| 82.3 | Plan steps 1 to 3 | **The watch fires:** 16 degrees off the airflow at 4.12 kPa, inside this craft's normal swing. Step 2 stops the ascent (throttle 0, stability assist on). Step 3, the decoupling of the pod by a part id read on the pad, fails: "No part matches" | 08:39:25<br>23 Dec 00:39:25<br>Y1 D01 05:50 |
| 101 | `ksp_ascent` | The ascent is restarted at once from 43 km; the watch is dropped | 08:39:43<br>23 Dec 00:39:43<br>Y1 D01 05:50 |
| 154 | Situation | Flying to sub-orbital | 08:40:36<br>23 Dec 00:40:36<br>Y1 D01 05:51 |
| 226 | Situation | In orbit | 08:41:48<br>23 Dec 00:41:48<br>Y1 D01 05:52 |
| 228 | Program ended | Ascent finished: 82.2 by 77.8 km, inclination 0.59 degrees | 08:41:50<br>23 Dec 00:41:50<br>Y1 D01 05:52 |
| 1,506 | `ksp_execute_node` | De-orbit burn, 78.8 m/s, in 28 s | 09:03:08<br>23 Dec 01:03:08<br>Y1 D02 00:14 |
| 1,539 | Program ended | Burn done: residual 0.011 m/s. Orbit 104.5 by 57 km | 09:03:42<br>23 Dec 01:03:42<br>Y1 D02 00:14 |
| 1,542 | `ksp_control` stage (1) | The pod separates: 11 parts off, 7 parts and 1.44 metric tons left | 09:03:44<br>23 Dec 01:03:44<br>Y1 D02 00:14 |
| 1,636 | Situation | Enters the atmosphere | 09:05:18<br>23 Dec 01:05:18<br>Y1 D02 00:16 |
| 2,219 | `ksp_control` stage (0) | The two parachutes at 259 m/s and 8,205 m (1 g) | 09:15:01<br>23 Dec 01:15:01<br>Y1 D02 00:26 |
| 2,259 | Parachutes | Deployed at 119 m/s and 1,811 m | 09:15:41<br>23 Dec 01:15:41<br>Y1 D02 00:26 |
| 2,432 | Parachutes | Cut at 817 m (2.2 g) | 09:18:34<br>23 Dec 01:18:34<br>Y1 D02 00:29 |
| 2,434 | Situation | Landed | 09:18:36<br>23 Dec 01:18:36<br>Y1 D02 00:29 |
| 2,437 | Recovery | Recovered: +K$2,599, and Jebediah Kerman is promoted to level 1 | 09:18:49<br>23 Dec 01:18:49<br>Y1 D02 00:29 |

## Mission results

| Item | Result |
| --- | --- |
| Orbit | 82.2 by 77.8 km, above the 70 km line |
| Landing | on land, 0.2 m/s, no part lost, pod hanging straight |
| Heat and g | heat peak 416 °C (781 °F, 689 K), 57.4 % of the part's limit (from the percentage; limit 927 °C / 1,700 °F); 2.72 g sampled; the pilot's G budget used 6.9 % (limit we set 25 %) |
| Jebediah Kerman | level 0, 1 experience before; **level 1, 2 experience** after (next level at 8) |
| Program totals: funds, science and reputation | K$310,754 / 16.1 / (about 109) before; K$313,353 / 38.6 / 109 after |

The funds, science and reputation figures come from the read-outs before and after; the server's record of every change is below.

The uncrewed proof also earned a first-time award, "return from orbit".

### Program funds, from the server's record

Every change of funds the server recorded for this step's flights, in order. The two players share one budget, so the total in the read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (UTC / PST / Kerbin date) |
| --- | --- | --- |
| Rolling the craft out, uncrewed (the proof flight) | -K$6,705 | 07:34:54<br>22 Dec 23:34:54<br>Y1 D01 04:41 |
| First-time award (return from orbit) | +K$24,000 | 08:16:10<br>23 Dec 00:16:10<br>Y1 D01 05:22 |
| Recovering the uncrewed proof | +K$2,568 | 08:16:30<br>23 Dec 00:16:30<br>Y1 D01 05:22 |
| Rolling the craft out with Jebediah (first roll-out) | -K$6,740 | 08:17:57<br>23 Dec 00:17:57<br>Y1 D01 05:24 |
| Recovering it from the pad (full refund) | +K$6,740 | 08:18:42<br>23 Dec 00:18:42<br>Y1 D01 05:25 |
| Rolling the craft out with Jebediah (the flight) | -K$6,740 | 08:37:40<br>23 Dec 00:37:40<br>Y1 D01 05:48 |
| Recovering the pod and Jebediah | +K$2,599 | 09:18:49<br>23 Dec 01:18:49<br>Y1 D02 00:29 |
| **Net for the step** | **+K$15,722** | |

## What we learned in the simulator

- **The abort tests were run in the simulator only**, at 20 km and 45 km for the high ones, and not from the pad itself, because the abort needs the engine to lift the stack first.

## Anomalies in the live flights, and lessons learned

- **The abort watcher fired falsely.** Its limits (15 degrees off the airflow, 3 kPa) were copied from the tool's own example instead of from this craft's own swing in practice. No harm: the ascent was restarted. The decouple step also failed: it named the pod's decoupler by the **part id read on the pad at the first roll-out**, and part ids are new at every launch. In the simulator it was tested by name. **R4-388**: part ids are new at every launch, not a fault in the tool. Read them again after each roll-out, or choose the part by name. (The tool's message about this will be clearer in r5.)
- **A no-go until the Orbiter 2 loss was understood** (**R4-387**, see step 5): the crewed launch was held from 07:37 to 08:37 (23:37 PST on 22 December to 00:37 PST on 23 December; Y1 D01 04:43 to 05:48), then released on the three points above.
- **`ksp_crew list` does not show the g-force setting** for a kerbal on the pad. It shows the budget only for a kerbal in flight.
- **[R4-389](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/4):** `ksp_land` with `predict=true` before the burn ignores the planned, unburned node and answers "does not come down into any air". After the burn it works. Read the prediction from the planner that made the node, then check it with `ksp_land` once the burn is done.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-06-crew-orbiter-pad.png" alt="Crew Orbiter 1 on the launch pad in daylight, Jebediah Kerman aboard">
  <figcaption>On the pad with Jebediah Kerman aboard.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-06-crew-orbiter-orbit.png" alt="Crew Orbiter 1 in orbit, Kerbin&#x27;s horizon beside it">
  <figcaption>In orbit, 82 by 78 km.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-06-crew-orbiter-chutes.png" alt="The pod under its pair of parachutes above green hills">
  <figcaption>Under the pair of parachutes, 600 m above the ground.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-06-crew-orbiter-landed.png" alt="The pod landed on the grass">
  <figcaption>Down on the grasslands at 0.2 m/s.</figcaption>
</figure>
