---
layout: page
title: "Step 18: Minmus Lander Probes 4 and 5"
permalink: /careers/01/minmus-lander-probes-4-5/
---

# Step 18: two more Minmus landings (Minmus Lander Probes 4 and 5)

- **Flown:** 2026-12-23, success: two uncrewed landers rolled out for the new Launch Pad 2 and Vehicle Assembly Building 2. Probe 4 landed on the Greater Flats of Minmus 0 m from the aim at 1.5 m/s, with 255 m/s left, and sent two readings (+63.8 science). Probe 5 landed on the Minmus Highlands 1 m from the aim on a 5.1 degree slope at 1.5 m/s, with 272 m/s left, and sent two readings (+63.7 science). A science contract paid +K$89,125. Probe 4 was lost later, after a player switched to it and away within seconds while it still read sub-orbital (R4-393)
- **Craft flown:** [Minmus Lander Probe 4, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Minmus-Lander-Probe-4-v1.craft) and [Minmus Lander Probe 5, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Minmus-Lander-Probe-5-v1.craft), the same design flown twice (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Margaret H, in two live flights on 2026-12-23. Probe 4: rolled out 17:19:25 UTC (09:19:25 PST; Kerbin Y1 D41 05:41), lift-off 17:19:33 UTC (09:19:33 PST; Kerbin Y1 D41 05:41), landing 17:47:11 UTC (09:47:11 PST; Y1 D63 03:00). Probe 5: rolled out 17:49:46 UTC (09:49:46 PST; Y1 D63 03:03), lift-off 17:49:54 UTC (09:49:54 PST; Y1 D63 03:03), landing 18:13:48 UTC (10:13:48 PST; Y1 D88 02:14)
- **Before this:** [Step 17: the first Minmus landing](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-probe/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

(K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them. [Kerbin dates](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) are the Kerbin calendar, read from the mission clock in the flight record: "Y1 D41 05:41" means Year 1, Day 41, 05:41 (a Kerbin day has 6 hours and a year 426 days). A warp moves the Kerbin clock far faster than the Earth clock: Probe 4's flight took about 28 minutes of Earth time and 22 Kerbin days, and Probe 5's about 24 minutes and 25 Kerbin days. A Kerbin date in a flight log is the flying player's own clock; elsewhere it is the newest time on the server. The two agree, except for the moments after another player's warp before this player has caught up. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

Land two more uncrewed [space probes](https://en.wikipedia.org/wiki/Space_probe) on [Minmus](https://wiki.kerbalspaceprogram.com/wiki/Minmus), each in a Minmus biome that no lander had reached on the live career server, and send two science readings home from the ground each time. [Step 17](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-probe/) had landed Minmus Lander Probe 2 on the Midlands. A reading is worth about 64 science per biome (Materials Study 43.8 and Temperature Scan 20 when sent), the best science for the funds that the board offered: the craft cost about K$22,000.

The new [buildings](/ksp-ai-bridge-on-lmp/careers/01/buildings/) were part of the aim. The program's Launch Pad 2 and Vehicle Assembly Building 2 lift the limits that held Probe 2 to 30 parts and 18 metric tons, so the craft could carry more fuel and charge. Probe 4 was the first craft built for them.

- **Probe 4:** the Greater Flats, the equator flats of Minmus (aim: latitude 0, longitude 0). Probe 2 had been sent there in the plan but missed it (step 17), so it was a new biome for the live flights.
- **Probe 5:** the same craft again, to a third biome. The spot was chosen in orbit from three predicted ones (see the flight profile).

First-time awards for Suborbit and Landing of Minmus had been paid to Probe 2, so none was expected here. The funds were read before the warp to Minmus and at the entry to its [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence), and did not change, so no award was paid twice.

No offered contract fitted a landing when Probe 4 rolled out (10 offers were read: satellite orbits, a splashdown test, surveys and part tests). After Probe 5 landed, Margaret H accepted the offer "Science data from surface of Minmus", with its advance paid at once and a reward when the data was sent (see the funds record).

## The vehicle, and why

**Minmus Lander Probe 4 and Probe 5** (the same design: 41 parts, 19.77 metric tons, 20.5 m tall, K$21,895 each; lift-off thrust-to-weight 1.29; 1,599 m/s of [delta-v](https://wiki.kerbalspaceprogram.com/wiki/Delta-v) left in the 80 km orbit of [Kerbin](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds) for Probe 4 and 1,596 m/s for Probe 5), from the top:

| Part | Role |
| --- | --- |
| [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core and [Small Inline Reaction Wheel](https://wiki.kerbalspaceprogram.com/wiki/Small_Inline_Reaction_Wheel) | Control and pointing |
| 3 Z-200 batteries | 600 units of electric charge, 610 with the core's own 10: the only supply at night |
| [SC-9001 Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.) with 4 OX-STAT photovoltaic panels | The Materials Study, and charge in daylight |
| [FL-T400](https://wiki.kerbalspaceprogram.com/wiki/FL-T400_Fuel_Tank) and FL-T200 tanks with an LV-909 "[Terrier](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine)" | The landing stage |
| 4 LT-1 landing struts, on the FL-T200 | The legs |
| [2HOT thermometer](https://wiki.kerbalspaceprogram.com/wiki/2HOT_Thermometer), [Communotron 16](https://wiki.kerbalspaceprogram.com/wiki/Communotron_16) antenna | The Temperature Scan, and the radio to send both readings |
| [TD-12](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) decoupler, 2 x FL-T400, LV-T45 "[Swivel](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine)" | The second stage |
| TD-12 decoupler, BACC "[Thumper](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster)" at 100 percent thrust | The first stage |
| 16 AV-R8 winglets | Stability: 4 on the FL-T200, 4 on the lowest tank, 8 on the Thumper |

By stage the build tool gave 768 and 640 m/s (the Thumper, at sea level and in a vacuum), 1,375 m/s (the Swivel) and 3,278 m/s (the Terrier, in a vacuum). Lift-off thrust-to-weight was 1.29 against the bar of 1.2. Mass of each part: not recorded.

**Why this craft.** It is Minmus Lander Probe 2 redesigned for the new buildings. Probe 2 had only 1,417 m/s in Kerbin orbit and 333 m/s in Minmus orbit, so the landing site had to be chosen around the fuel. The new craft carries 3 Z-200 batteries in place of 2 Z-100, 4 panels in place of 2, 4 legs in place of 3, more fuel in the landing stage and 16 winglets in place of 10. It reaches Minmus orbit with 510 to 518 m/s, against 333.

**The options we tried in the simulator** (a separate save, with every part unlocked):

| Craft | Parts | Mass, price | What it showed |
| --- | --- | --- | --- |
| Minmus Lander Probe 3 | 30 | 17.97 t, K$16,830 | Probe 2 with two Z-200 batteries, 410 units of charge. Landed on the Greater Flats 0 m from the spot at 1.5 m/s, but with only 19 m/s left: the descent used 285 to 296 m/s against the 263 predicted. Not flown live: too thin. About 140 units of charge were lost over about 10 hours of Kerbin time on the ground. The first radio link home came about 15,000 s after touchdown |
| First Probe 4 try | 35 | 20.39 t, K$18,720 | An FL-T800 as the Terrier tank, 3 Z-200, 4 panels, 4 legs. The Swivel stage burned out at 18.8 km and 706 m/s with the Terrier stage's thrust-to-weight about 1.03: the Terrier skimmed along at 38 km and 1,830 m/s, and the Stayputnik reached 80 percent of its heat limit (skin 1,442 K of 1,800 K) with about 28 s to destruction. The climb failed in the simulator and the flight was reverted |
| A Kickback booster instead of the Thumper | 36 | 36.7 t, K$20,570 | Lift-off thrust-to-weight 1.65, 28.6 m tall. The aerodynamic estimate called stage 2 unstable (-2.18 m). Not flown |
| Minmus Lander Probe 4 (the FL-T400 plus FL-T200 Terrier tank) | 41 | 19.77 t, K$21,895 | 200 more units of fuel than Probe 3 for only 1.1 t more at the top. Two climbs, both clean. A full Minmus trip: 510 m/s in Minmus orbit, landed on the Greater Flats 0 m from the spot at 1.5 m/s, 145 m/s left, 610 units of charge at landing. Flew live |

The landing stance measured 22.9 degrees of tip angle when full and 24.7 degrees nearly empty, against the 25 the planner asks for: the legs cannot spread wider on a 1.25 m tank. It was accepted for sites with a slope under 8 degrees. Both landings stood upright.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-18-minmus-lander-probe-4-vab-side.png" alt="Minmus Lander Probe 4 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Minmus Lander Probe 4 in the Vehicle Assembly Building 2, side view.</figcaption>
</figure>

Craft files: [Minmus-Lander-Probe-4-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Minmus-Lander-Probe-4-v1.craft) and [Minmus-Lander-Probe-5-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Minmus-Lander-Probe-5-v1.craft) (save each as `<name>.craft` in your save's `Ships/VAB` folder).

## What it takes to build it

| | Minmus Lander Probe 4 and 5 |
| --- | --- |
| Total cost | K$21,895 each, paid at roll-out |
| Research | Not recorded for each part. Every part was available on the live career server when the craft was built |
| Buildings | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) 2: 41 parts of 255 allowed, 4.1 m by 20.5 m of 28 m by 36 m. [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) 2: 19.77 metric tons of 140. Level 1 of both would have stopped the build (30 parts, 18 metric tons). Maneuver nodes are needed for the transfer and the landing |
| Also needed | No crew. The antenna must be extended before the landing (the landing program did this), and `ksp_comms` must say the craft can transmit before a send. Read `ksp_land` with `predict=true` before choosing the site. Research (Probe 5's Advanced Flight Control) can only be done at the Space Center, not in flight |

## Flight profile

In the live flight, Margaret H alone on the career server. Both craft were flown with single calls and programs, announcing each warp in the multiplayer chat first, with no flight plan.

**Probe 4** (17:19 to 17:47 UTC)

| Phase | What happened |
| --- | --- |
| Ascent | `ksp_ascent` with `altitude_km=80`, `max_q_kpa=30`, `turn_start_speed=80`, `warp=false`. The Thumper burned out at flight time 42 s (4.0 km), the Swivel at 101 s (21.1 km, 853 m/s), 62 km at 283 s. Orbit **80 by 78.5 km**, inclination 0.09, 1,599 m/s left. Pointing error at most 0.3 degrees; the nose stayed within 3.3 degrees of the airflow in the rows read (the bar was 15) |
| Heat | The hottest part was the Stayputnik: skin peak **72.7 percent** at flight time 206 s, 48.9 km up at 2,093 m/s: 1,309 K = 1,036 °C = 1,897 °F of its 1,800 K = 1,527 °C = 2,780 °F limit. Inside peak 42.2 percent at 229 s: 760 K = 487 °C = 908 °F. The bar was 85 percent |
| Transfer | `ksp_plan` with `transfer`, the cheapest window, then `ksp_execute_node` with warp: 921.6 m/s planned, about 922.2 given. 677 m/s left. A mid-course node of 0.063 m/s was burned too |
| Warp to Minmus | One warp of 51 hours 56 minutes of Kerbin time in 19 seconds. The entry to Minmus's sphere of influence paid no award, and funds were unchanged at K$623,234 |
| Correction | `ksp_plan` with `correct`: 0.32 m/s. Periapsis 25.0 km, inclination 10.09 |
| Capture | `ksp_plan` with `circularize` at the periapsis: 159.1 m/s. Orbit **25.1 by 25.0 km**, inclination 10.09, 518 m/s left |
| The gate | The spot, latitude 0, longitude 0 on the Greater Flats, lay 2 km off the track, with the sun 55.8 degrees above the horizon. `ksp_land` with `predict=true` priced the de-orbit at 24 m/s and the landing at 275 m/s. The bar was 1.3 times (the landing need plus 30 m/s), 397 m/s: 518 m/s passed it with 1.7 times |
| Landing | `ksp_land` with `lat=0`, `lon=0`. De-orbit 24 m/s, one warp of 19 minutes and one of 18 minutes. Braking burn from 1.3 km at 170 m/s; stopped 6 m from the spot at 2,768 m; final descent with the thrust limited to 6.5 percent. Touchdown **1.5 m/s** down, 0 m/s sideways, **0 m from the spot**, slope 0, 255 m/s left |
| Sends | `ksp_science` with `action=run`, then `transmit` one reading at a time, the higher value first: Materials Study (worth 125 if recovered, 43.8 sent), then Temperature Scan (worth 40, 20 sent). Charge 610 at landing, 414 at the end |

**Probe 5** (17:49 to 18:14 UTC). The same craft and the same calls. Its ascent matched Probe 4's: the Thumper out at 42 s, the Swivel at 101 s (21.0 km, 851 m/s), orbit at 514 s, 1,596 m/s left, pointing error at most 0.2 degrees, the nose within 3.2 degrees of the airflow. The Stayputnik's skin peak was 71.9 percent at 202.6 s, 48.3 km up: 1,294 K = 1,021 °C = 1,870 °F of its 1,800 K limit, and 42.2 percent inside (760 K = 487 °C = 908 °F).

| Phase | What happened |
| --- | --- |
| Research | With Probe 5 parked in the 80 km orbit, Margaret H left the flight for the Space Center and researched **Advanced Flight Control** (cost 90 science: 171.6 to 81.6), then returned to the craft in orbit. Research cannot be done in flight. Funds did not change. The node brought a Mk1 Lander Can, a Mk2 command pod, RCS blocks and other parts |
| Transfer | The cheapest window: 921.1 m/s planned, 921.8 given, 674 m/s left. A mid-course node of 0.17 m/s was burned |
| Warp to Minmus | A warp of 50 hours 39 minutes in 19 seconds. Funds unchanged at K$601,339 at the entry |
| Correction | 0.005 m/s, not burned (periapsis 25.0 km) |
| Capture | 159 m/s. Orbit **25.1 by 25.1 km** at inclination **91.19**, polar: this window put the arrival over the poles. 515 m/s left |
| Choosing a spot | A polar orbit passes every longitude, so the three predicted spots (table below) were new-biome candidates; the one nearest the track was taken: the Highlands at latitude -8, longitude 40, 0.7 km off the track, de-orbit 11.4 m/s, landing need 256 m/s. The bar was 1.3 times (256 plus 30) = 372 m/s against 515: 1.8 times. The sun stood 2.1 degrees below the horizon, so the landing was in the dark; the sends do not need the sun |
| Landing | `ksp_land` with `lat=-8`, `lon=40`. De-orbit 11.3 m/s given. Braking burn from 1.4 km at 171 m/s; stopped 6 m from the spot at 2,770 m; final descent at 6 percent thrust. Touchdown **1.5 m/s** down, 0 m/s sideways, **1 m from the spot**, slope **5.1 degrees**, altitude 4,716 m, 272 m/s left. Upright to 0.1 degrees at touchdown, then 5 degrees as the craft settled on the slope. The first contact was one leg, then the rest |
| Sends | Materials Study 43.8, Temperature Scan 20 (science 81.6 to 145.3, +63.7). Charge 608.7 at landing, 403.2 at the end |
| Contract | At the Space Center: the offer "Science data from surface of Minmus" accepted (advance K$25,875), then completed 35 seconds after the return to the flight (reward K$63,250, +7 reputation, +3 science) |

**The spots we weighed for Probe 5** (polar orbit, inclination 91.19, 515 m/s left):

| Spot (latitude, longitude) | Biome | Slope | Off the track | De-orbit, landing need | Result |
| --- | --- | --- | --- | --- | --- |
| -10, 19 | Lowlands | 5 degrees | 9.2 km | 30.8 m/s, 278 m/s | Not taken |
| **-8, 40** | **Highlands** | **5.1 degrees** | **0.7 km** | **11.4 m/s, 256 m/s** | **Taken** |
| -5, 100 | Lowlands | 7.1 degrees | 62.6 km | 139.9 m/s, 387 m/s | Not taken |

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. Each flight ran programs and single calls, and seven warps. Some short warps are folded into the row of the program they served.

### Minmus Lander Probe 4

| MET (s) | Command | What happened | When (UTC / PST / Kerbin) |
| --- | --- | --- | --- |
| not recorded | Roll-out | The craft was paid for and rolled out to Launch Pad 2: -K$21,895 (funds K$645,129 to K$623,234) | UTC 17:19:25<br>PST 23 Dec 09:19:25<br>Y1 D41 05:41 |
| 0 | Program: ascent to 80 km | Settled 5 s on the pad; stage 2 auto-staged; lift-off | UTC 17:19:33<br>PST 23 Dec 09:19:33<br>Y1 D41 05:41 |
| 42 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The Thumper flamed out; stage 1 auto-staged | UTC 17:20:15<br>PST 23 Dec 09:20:15<br>Y1 D41 05:42 |
| 101 | Staging | The Swivel flamed out; stage 0 auto-staged | UTC 17:21:15<br>PST 23 Dec 09:21:15<br>Y1 D41 05:43 |
| 343 | Situation | Flying to [sub-orbital](https://en.wikipedia.org/wiki/Sub-orbital_spaceflight) | UTC 17:25:16<br>PST 23 Dec 09:25:16<br>Y1 D41 05:47 |
| 514 | Program ended | Ascent finished: 80 by 78.5 km, inclination 0.09 degrees; orbit reached at 17:28:05 | UTC 17:28:08<br>PST 23 Dec 09:28:08<br>Y1 D41 05:50 |
| 522 | Program: execute maneuver node | Transfer node, 921.6 m/s (prograde 921.6, radial -3.38), in 259,995 s | UTC 17:28:15<br>PST 23 Dec 09:28:15<br>Y1 D41 05:50 |
| 525 to 260,422 | Warp | 10,000 times, 1 min 13 s real, 72 h 11 min of Kerbin time; cut 60 s before the shared alarm of the burn | UTC 17:28:18 to 17:29:31<br>PST 23 Dec 09:28:18 to 09:29:31<br>Y1 D41 05:50 to Y1 D54 00:02 |
| 260,540 | Program ended | Transfer burn done: 921.6 m/s planned, about 922.2 given, residual 0.019. Orbit 46,251.2 by 79.4 km | UTC 17:31:29<br>PST 23 Dec 09:31:29<br>Y1 D54 00:04 |
| 261,143 | Program ended | Mid-course burn done: 0.063 m/s planned, 0.061 given (at most 5 percent throttle, about 4 s) | UTC 17:33:01<br>PST 23 Dec 09:33:01<br>Y1 D54 00:14 |
| 261,148 to 447,848 | Warp | 10,000 times, 19 s real, 51 h 56 min of Kerbin time | UTC 17:33:05 to 17:33:24<br>PST 23 Dec 09:33:05 to 09:33:24<br>Y1 D54 00:14 to Y1 D62 04:10 |
| 453,112 | Situation | Enters the sphere of influence of Minmus; no award paid, funds K$623,234 unchanged | UTC 17:33:25<br>PST 23 Dec 09:33:25<br>Y1 D62 05:33 |
| 453,129 | Program: execute maneuver node | Correction, 0.32 m/s (radial -0.32), node in 598 s. Done: periapsis 25 km, inclination 10.09 degrees | UTC 17:33:29 to 17:35:01<br>PST 23 Dec 09:33:29 to 09:35:01<br>Y1 D62 05:33 to Y1 D62 05:43 |
| 453,739 to 462,628 | Warp | 1,000 times, 37 s real, 2 h 28 min of Kerbin time | UTC 17:35:11 to 17:35:48<br>PST 23 Dec 09:35:11 to 09:35:48<br>Y1 D62 05:44 to Y1 D63 02:12 |
| 462,706 | Program ended | Captured: 159.1 m/s, residual 0.016. Orbit 25.1 by 25.0 km, inclination 10.09 degrees; 518 m/s left | UTC 17:37:06 to 17:37:12<br>PST 23 Dec 09:37:06 to 09:37:12<br>Y1 D63 02:13 |
| 462,721 | Program: landing at latitude 0, longitude 0 | De-orbit node 24 m/s (prograde -13, normal 20.2), in 1,222 s; the gate is read here | UTC 17:37:22<br>PST 23 Dec 09:37:22<br>Y1 D63 02:13 |
| 462,727 to 463,867 | Warp | 100 times, 19 s real, 19 min of Kerbin time | UTC 17:37:27 to 17:37:46<br>PST 23 Dec 09:37:27 to 09:37:46<br>Y1 D63 02:13 to Y1 D63 02:32 |
| 463,948 | De-orbit burn done | 24 m/s, residual 0.048. Orbit 25.1 by 2.5 km, inclination 1.37 degrees | UTC 17:39:07<br>PST 23 Dec 09:39:07<br>Y1 D63 02:34 |
| 465,356 | Landing program | Braking burn started 1.3 km from the spot at 170 m/s (a warp of 18 minutes before it) | UTC 17:44:16<br>PST 23 Dec 09:44:16<br>Y1 D63 02:57 |
| 465,379 | Landing program | Stopped 6 m from the spot, 2,768 m up; descending | UTC 17:44:39<br>PST 23 Dec 09:44:39<br>Y1 D63 02:58 |
| 465,480 | Landing program | Thrust limited to 6.5 percent for the final descent (thrust-to-weight 4 instead of 62.7) | UTC 17:46:20<br>PST 23 Dec 09:46:20<br>Y1 D63 02:59 |
| 465,521 | Situation | Landed | UTC 17:47:11<br>PST 23 Dec 09:47:11<br>Y1 D63 03:00 |
| 465,534 | Program ended | Landed at latitude 0, longitude 0.0005, altitude 6 m, 0 m from the spot; 255 m/s left; 1.5 m/s down, 0 sideways, 0 degrees from upright; all four legs on the ground, slope 0; the descent used about 238 m/s (estimate 251) | UTC 17:47:14<br>PST 23 Dec 09:47:14<br>Y1 D63 03:00 |
| 465,552 | Science | Send 1: Materials Study +43.8 (science 107.8 to 151.6) | UTC 17:47:32<br>PST 23 Dec 09:47:32<br>Y1 D63 03:00 |
| 465,564 | Science | Send 2: Temperature Scan +20.0 (science 151.6 to 171.6); charge 610 to 414 | UTC 17:47:44<br>PST 23 Dec 09:47:44<br>Y1 D63 03:01 |
| not recorded | Switch | Margaret H switched to Probe 4 from the Space Center to send the contract reading; it read landed for an instant, then sub-orbital at 7 m, with an orbit whose low point was 59.9 km below the surface, and no radio link | UTC 18:16:23 to 18:16:25<br>PST 23 Dec 10:16:23 to 10:16:25<br>Y1 D88 02:17 |
| not recorded | Switch | Margaret H switched to Probe 5 ten seconds later and left Probe 4 in that state | UTC 18:16:33<br>PST 23 Dec 10:16:33<br>Y1 D88 02:17 |
| not recorded | Loss | Probe 4 was found destroyed in the vessel list, at the moment the shared clock caught up with Margaret H's next join. The server recorded the removal as "Destroyed" six seconds after the join at 19:04:55 UTC; the vessel list gives UT 1,890,360 | UTC 19:05:01<br>PST 23 Dec 11:05:01<br>Y1 D88 03:06 |

### Minmus Lander Probe 5

| MET (s) | Command | What happened | When (UTC / PST / Kerbin) |
| --- | --- | --- | --- |
| not recorded | Roll-out | The craft was paid for and rolled out to Launch Pad 2: -K$21,895 (funds K$623,234 to K$601,339) | UTC 17:49:46<br>PST 23 Dec 09:49:46<br>Y1 D63 03:03 |
| 0 | Program: ascent to 80 km | Settled 6 s on the pad; stage 2 auto-staged; lift-off | UTC 17:49:54<br>PST 23 Dec 09:49:54<br>Y1 D63 03:03 |
| 42 | Staging | The Thumper flamed out; stage 1 auto-staged | UTC 17:50:36<br>PST 23 Dec 09:50:36<br>Y1 D63 03:04 |
| 101 | Staging | The Swivel flamed out; stage 0 auto-staged | UTC 17:51:36<br>PST 23 Dec 09:51:36<br>Y1 D63 03:05 |
| 343 | Situation | Flying to sub-orbital | UTC 17:55:37<br>PST 23 Dec 09:55:37<br>Y1 D63 03:09 |
| 514 | Program ended | Ascent finished: 79.9 by 78.5 km, inclination 0.09 degrees (orbit reached at 17:58:25) | UTC 17:58:28<br>PST 23 Dec 09:58:28<br>Y1 D63 03:11 |
| about 520 | Research | Left the flight for the Space Center; Advanced Flight Control researched: science -90.0, 171.6 to 81.6 | UTC 17:58:47 to 17:58:49<br>PST 23 Dec 09:58:47 to 09:58:49<br>Y1 D63 03:12 |
| 522 | Switch | Back on Probe 5 in orbit | UTC 17:58:56<br>PST 23 Dec 09:58:56<br>Y1 D63 03:12 |
| 560 | Program: execute maneuver node | Transfer node, 921.1 m/s (prograde 921.1, radial -2.98), in 336,473 s | UTC 17:59:14<br>PST 23 Dec 09:59:14<br>Y1 D63 03:12 |
| 565 to 336,937 | Warp | 10,000 times, 1 min 23 s real, 93 h 26 min of Kerbin time; cut 60 s before the shared alarm | UTC 17:59:19 to 18:00:42<br>PST 23 Dec 09:59:19 to 10:00:42<br>Y1 D63 03:12 to Y1 D79 00:38 |
| 337,055 | Program ended | Transfer burn done: 921.1 m/s planned, about 921.8 given, residual 0.015. Orbit 46,302.2 by 78.9 km | UTC 18:02:40<br>PST 23 Dec 10:02:40<br>Y1 D79 00:40 |
| 337,659 | Program ended | Mid-course burn done: 0.17 m/s planned, 0.18 given | UTC 18:05:03<br>PST 23 Dec 10:05:03<br>Y1 D79 00:50 |
| 337,663 to 519,966 | Warp | 10,000 times, 19 s real, 50 h 39 min of Kerbin time | UTC 18:05:07 to 18:05:26<br>PST 23 Dec 10:05:07 to 10:05:26<br>Y1 D79 00:51 to Y1 D87 03:30 |
| 525,110 | Situation | Enters the sphere of influence of Minmus; no award paid, funds K$601,339 unchanged | UTC 18:05:27<br>PST 23 Dec 10:05:27<br>Y1 D87 04:55 |
| 525,116 to 534,623 | Program and warp | Capture node, 159 m/s in 9,584 s; warps of 1,000 times, 36 s real, 2 h 38 min of Kerbin time | UTC 18:05:33 to 18:06:15<br>PST 23 Dec 10:05:33 to 10:06:15<br>Y1 D87 04:55 to Y1 D88 01:33 |
| 534,707 | Program ended | Captured: 159 m/s, residual 0.019. Orbit 25.1 by 25.1 km, inclination 91.19 degrees; 515 m/s left | UTC 18:07:33 to 18:07:39<br>PST 23 Dec 10:07:33 to 10:07:39<br>Y1 D88 01:35 |
| 534,720 | Program: landing at latitude -8, longitude 40 | De-orbit node 11.4 m/s (prograde -8.91, normal 7.08), in 711 s; the three spots were weighed here | UTC 18:07:53<br>PST 23 Dec 10:07:53<br>Y1 D88 01:35 |
| 535,436 | De-orbit burn done | 11.4 m/s planned, about 11.3 given, residual 0.046. Orbit 25.1 by 7.3 km, inclination 88.22 degrees | UTC 18:09:31<br>PST 23 Dec 10:09:31<br>Y1 D88 01:47 |
| 535,438 to 536,827 | Warp | Two warps: 100 times, 19 min of Kerbin time; 50 times, 3 min 33 s | UTC 18:09:34 to 18:09:54<br>PST 23 Dec 10:09:34 to 10:09:54<br>Y1 D88 01:47 to Y1 D88 02:10 |
| 536,905 | Landing program | Braking burn started 1.4 km from the spot at 171 m/s | UTC 18:10:47<br>PST 23 Dec 10:10:47<br>Y1 D88 02:11 |
| 536,928 | Landing program | Stopped 6 m from the spot, 2,770 m up; descending | UTC 18:11:10<br>PST 23 Dec 10:11:10<br>Y1 D88 02:12 |
| 537,033 | Landing program | Thrust limited to 6 percent for the final descent (thrust-to-weight 4 instead of 72.5) | UTC 18:12:56<br>PST 23 Dec 10:12:56<br>Y1 D88 02:13 |
| 537,085 | Situation | Landed | UTC 18:13:48<br>PST 23 Dec 10:13:48<br>Y1 D88 02:14 |
| 537,089 | Program ended | Landed at latitude -8.0005, longitude 40.0005, 4,716 m, 1 m from the spot; 272 m/s left; 1.5 m/s down, 0 sideways, 0.1 degrees from upright (5 degrees after: the slope is 5.1); first contact on one leg; the descent used about 232 m/s (estimate 244) | UTC 18:13:51<br>PST 23 Dec 10:13:51<br>Y1 D88 02:14 |
| 537,108 | Science | Send 1: Materials Study +43.8 (science 81.6 to 125.3) | UTC 18:14:10<br>PST 23 Dec 10:14:10<br>Y1 D88 02:15 |
| 537,134 | Science | Send 2: Temperature Scan +20.0 (science to 145.3); charge 608.7 to 403.2 | UTC 18:14:37<br>PST 23 Dec 10:14:37<br>Y1 D88 02:15 |
| not recorded | Research | Left the flight for the Space Center; Miniaturization researched: science -90.0 (145.3 to 55.3) | UTC 18:16:03 to 18:16:04<br>PST 23 Dec 10:16:03 to 10:16:04<br>Y1 D88 02:16 to 02:17 |
| not recorded | Contract | "Science data from surface of Minmus" accepted: advance +K$25,875 (funds K$601,339 to K$627,214) | UTC 18:16:14<br>PST 23 Dec 10:16:14<br>Y1 D88 02:17 |
| not recorded | Switch | Switched to Probe 4 and away again (see above), then back to Probe 5. The record shows Probe 5 flickering sub-orbital at 18:16:35 and landed again at 18:16:39, 4 seconds later | UTC 18:16:33 to 18:16:39<br>PST 23 Dec 10:16:33 to 10:16:39<br>Y1 D88 02:17 |
| 537,286 | Contract | The contract's objective is met: reward +K$63,250 (funds K$627,214 to K$690,464), +7 reputation, +3 science | UTC 18:17:08<br>PST 23 Dec 10:17:08<br>Y1 D88 02:18 |
| not recorded | | Margaret H left the flight; Probe 5 stays on Minmus | UTC 18:17:52<br>PST 23 Dec 10:17:52<br>Y1 D88 02:18 |

## Mission results

- **Probe 4:** Minmus, Greater Flats, latitude 0, longitude 0.0005, altitude 6 m, slope 0. Touchdown 1.5 m/s, 0 m from the chosen spot, 0 degrees from upright, all four legs down, 255 m/s of delta-v left. A new biome for the live flights. Science 107.8 before, 171.6 after: +63.8 (43.8 and 20.0). Charge 610 at landing, 414 after the sends.
- **Probe 5:** Minmus, Highlands, latitude -8.0005, longitude 40.0005, altitude 4,716 m, slope 5.1 degrees, in the dark. Touchdown 1.5 m/s, 1 m from the chosen spot, 272 m/s of delta-v left. A new biome. Science 81.6 before (after the research), 145.3 after: +63.7. Charge 608.7 at landing, 403.2 after the sends.
- **The bars:** a safe landing on a spot under 8 degrees of slope at 3 m/s or less; at least 265 units of charge before the first send (1.2 times the 204 the two sends need, plus a floor of 20 units); at least 1.3 times (landing need plus 30) in delta-v before the landing; and the climb's heat under 85 percent. All were met in both flights. The charge floor that Probe 2 broke (3.4 units left) held: 414 and 403 units were left.
- **Minmus biomes landed today:** Midlands (Probe 2), Greater Flats (Probe 4) and Highlands (Probe 5).
- **Science after the step:** 58.3. The two landings sent +127.5; the two research nodes, Advanced Flight Control and Miniaturization, cost 90 each; the contract paid +3.
- **Reputation:** 215.6 to 222.6 (+7, from the contract). The landings paid none.
- **Fate of the craft:** Probe 5 stays on Minmus. Probe 4 stood on the Greater Flats until it was destroyed (see the anomalies).

### Program funds, from the server's record

Every change of funds the server recorded for these two flights, in order. The two players share one budget, so the total in the read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered (these probes stay on Minmus, so nothing comes back).

| What | Funds | When (UTC / PST / Kerbin) |
| --- | --- | --- |
| Rolling Probe 4 out to the pad | -K$21,895 | UTC 17:19:25<br>PST 23 Dec 09:19:25<br>Y1 D41 05:41 |
| Rolling Probe 5 out to the pad | -K$21,895 | UTC 17:49:46<br>PST 23 Dec 09:49:46<br>Y1 D63 03:03 |
| Contract advance (Science data from surface of Minmus) | +K$25,875 | UTC 18:16:14<br>PST 23 Dec 10:16:14<br>Y1 D88 02:17 |
| Contract reward | +K$63,250 | UTC 18:17:08<br>PST 23 Dec 10:17:08<br>Y1 D88 02:18 |
| **Net for the step** | **+K$45,335** (K$645,129 to K$690,464) | |

The landings themselves paid no funds: the first-time awards for Minmus had gone to Probe 2. The funds were unchanged at both entries to Minmus's sphere of influence, so nothing was paid twice.

## What we learned in the simulator

- **The big tank was the wrong answer.** A bigger Terrier tank (an FL-T800) made the upper stage so heavy that the Swivel stage ended low and slow, and the climb ended in a flat skim at 38 km with the Stayputnik at 80 percent of its heat limit. Splitting the tank in two (FL-T400 plus FL-T200) kept the weight low and gave the fuel. Both live climbs then peaked at 72.7 and 71.9 percent, the same as the simulator's 70.1 percent within about 2.6 points.
- **The climb is the hard part.** The Thumper and the Swivel have to carry the bigger upper stage; the extra winglets (16 against 10) kept the nose within 2.1 degrees of the airflow in the simulator, against a bar of 15.
- **The arrival plane decides the landing.** In the simulator's window the arrival at Minmus was steep (inclination 67 degrees) and the best the planner could do was a spot 24 km off the track, costing 58.6 m/s to reach it. The live window gave 10.1 degrees for Probe 4, which put the equator flats 2 km from the track at a cost of 24 m/s. The lesson from step 17 held: read the live arrival orbit and choose the spot under it.
- **Charge for the sends.** The two readings need about 156 and 48 units of charge (6.25 units of charge for each Mit of data: 25 Mits and 8 Mits), 204 in all; three Z-200 batteries and four panels held 610 units, so there is room.
- **Another craft within 100 m of the aim stops the landing program.** The aim must be 100 m or more from any craft.
- **A polar arrival** was not rehearsed, since the simulator's window differed from the live one. It turned out to be handy: every longitude comes under a polar track once per half turn, so the spot nearest the track can be chosen in orbit.

## Anomalies in the live flight, and lessons learned

- **Probe 4 was lost after a switch (R4-393).** At 18:16:23 UTC (Y1 D88 02:17) Margaret H switched to the landed Probe 4 from the Space Center, to send the contract reading. For a moment it read landed, then sub-orbital at 7 m altitude, with no radio link and an orbit whose low point lay 59.9 km below the surface. Margaret H switched to Probe 5 at once, ten seconds later, and left Probe 4 in that state. When the shared clock caught up at the next join, 19:04:55 UTC, the unloaded Probe 4 followed that sub-orbital orbit into the ground, and the vessel list showed it destroyed at Kerbin time UT 1,890,360 (Y1 D88 03:06); the server recorded the removal at 19:05:01 UTC (11:05:01 PST). Its science had been sent, so the loss was the craft itself (K$21,895). The records do not show a change of funds for the loss. The lesson, now a standing rule: after switching to a landed craft, wait until it reads landed before switching away, and do not switch to a landed probe without a job. Probe 5 showed the same flicker at 18:16:35 UTC and settled within 4 seconds.
- **The flicker followed the switch.** Both landed craft read sub-orbital for a moment after a switch to them, and Probe 5 settled again while Probe 4 was left in it. The cause of the flicker is not known; the low point of Probe 4's orbit (-59.9 km) is what made it fatal.
- **Research needs the Space Center.** Advanced Flight Control could be researched without losing flight time, because Margaret H left the flight at the space center and returned to the same craft, still in its stable 80 km orbit. The return cleared the program state and the shared alarm, so it is best done in a quiet orbit.
- **The charge floor held.** Probe 2 left only 3.4 units of charge; Probes 4 and 5 left 414 and 403, because the sends were priced first and the batteries tripled.
- **The same stack flew twice with no change.** The two climbs matched: the same burnout times (42 s and 101 s), the Swivel's burnout speed within 2 m/s, and orbit at 514 s.
- **Every warp stops 60 seconds before a shared alarm.** Each `ksp_execute_node` with warp therefore needs a short wait more. Alarms were set before each burn on the career server's shared clock.
- **R4-391 did not recur.** The funds read the same before and at each entry to Minmus's sphere of influence.
- **Pictures:** one in the Vehicle Assembly Building with the panel hidden, two on the pad per craft (panel hidden and shown) and two on the ground per craft (panel shown and hidden). Probe 5's pictures on the ground show only the night sky.

**What comes next:** Probe 5 stays on the Highlands with 272 m/s left. A rehearsal in the simulator of a docking pair follows.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-18-minmus-lander-probe-4-landed.png" alt="Minmus Lander Probe 4 standing on its four legs on the Greater Flats of Minmus">
  <figcaption>Probe 4 on the Greater Flats, seconds after touchdown, with the antenna out.</figcaption>
</figure>

No picture shows Probe 5 on the ground: it landed in the dark, and the two pictures taken after touchdown show only the sky.
