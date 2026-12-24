---
layout: page
title: "Career 1, step 5: the first orbit, a lost probe, and a science sounding flight"
permalink: /careers/01/first-orbit/
---

# Step 5: the first orbit (Orbiter 1), the lost Orbiter 2, and Science Orbiter 1

- **Flown:** 2026-12-23, partly: the first orbit reached and a science sounding flight recovered; Orbiter 2 was lost at touchdown
- **Craft flown:** [Orbiter 1, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Orbiter-1-v1.craft); [Orbiter 2, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Orbiter-2-v1.craft); [Science Orbiter 1, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Science-Orbiter-1-v1.craft) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Margaret H, in a live flight, 2026-12-23, 05:20 to 08:36 UTC (21:20 PST on 22 December to 00:36 PST on 23 December; Y1 D01 02:26 to 05:47 on the Kerbin clock)
- **Before this:** [Step 4: the uncrewed test hops](/ksp-ai-bridge-on-lmp/careers/01/test-hops/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Times are UTC (Earth), with Los Angeles time (PST, UTC minus 8 hours) beside them, and the [Kerbin date](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) where the flight record gives it. In the tables a Kerbin date reads "Y1 D01 02:47": Year 1, Day 1, 02:47 on the Kerbin clock (a Kerbin day has 6 hours, a year 426 days). A Kerbin date in a flight log is the flying player's own clock; elsewhere it is the newest time on the server. The two agree, except for the moments after another player's warp before this player has caught up. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

Reach [orbit](https://wiki.kerbalspaceprogram.com/wiki/Orbit) around [Kerbin](https://wiki.kerbalspaceprogram.com/wiki/Kerbin) with no crew aboard, and prove a round trip (de-orbit, entry, parachute, recovery) before any kerbal rides the same launcher. The contract is **Orbit Kerbin!** (advance K$16,800; K$31,200, 10 reputation and 6 science on completion). (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

Three craft were flown, each for a different reason:

| Craft | Purpose | Result |
| --- | --- | --- |
| [Orbiter 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/orbiter-1/) | First orbit | Orbit reached, contract completed. No way to come home: it stays in orbit |
| [Orbiter 2](/ksp-ai-bridge-on-lmp/careers/01/crafts/orbiter-2/) | Orbit and a full return, recovered | Orbit and entry worked. **The probe was destroyed at touchdown, at 4.3 m/s** |
| [Science Orbiter 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/science-orbiter-1/) | New science from high above Kerbin, and a recovery | Recovered about 1 km from the aim. +65.8 science |

## Orbiter 1: the first orbit

**What the mission needs.** About 4,200 m/s of [delta-v](https://wiki.kerbalspaceprogram.com/wiki/Delta-v) to a low orbit, a control unit that needs no crew (the [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core), and as few parts as possible, because the [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) at level 1 allows 30. The newest research was spent on the part that allows the design: **General Rocketry** (20 science, bought at about 05:34 UTC, 21:34 PST on 22 December; Y1 D01 02:40; science 32.7 to 12.7), which gives the BACC [Thumper](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster) booster, the Reliant engine and the [FL-T200](https://wiki.kerbalspaceprogram.com/wiki/FL-T200_Fuel_Tank) tank.

**Options weighed.** The same 28 to 30 science could buy only one node:

- **Stability** (18 science): [winglets](https://wiki.kerbalspaceprogram.com/wiki/AV-T1_Winglet) and a nose cone, to build the launcher from the [Hammer](https://wiki.kerbalspaceprogram.com/wiki/RT-10_%22Hammer%22_Solid_Fuel_Booster) boosters the career already has.
- **General Rocketry** (20 science): the Thumper first stage with a [Swivel](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine) engine and FL-T200 tanks.

Flown in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/), the Hammer stack tumbled at Mach 1 and used all 30 parts on 13 small tanks. The Thumper design reached orbit as flown (79.7 by 75.5 km), and it leads on to Advanced Rocketry (the [Terrier](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine) engine). General Rocketry was chosen. A second variant could not send its [Mystery Goo](https://wiki.kerbalspaceprogram.com/wiki/Mystery_Goo%E2%84%A2_Containment_Unit) reading home for lack of electric charge, so the final one carries three [Z-100](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) batteries.

**The craft** (30 of 30 parts, 15.51 metric tons of the 18-metric-ton pad limit, K$7,365, delta-v 4,270 m/s in vacuum: Thumper 1,040, Swivel 3,229; lift-off [thrust-to-weight](https://wiki.kerbalspaceprogram.com/wiki/Thrust-to-weight_ratio) 1.64), from the top:

| Part | Role |
| --- | --- |
| Stayputnik probe core | Control. No reaction wheel, so it cannot be pointed for a burn |
| [2HOT](https://wiki.kerbalspaceprogram.com/wiki/2HOT_Thermometer) thermometer, Mystery Goo, [Communotron 16-S](https://wiki.kerbalspaceprogram.com/wiki/Communotron_16-S) antenna | Science, and a way to send it |
| [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) radial parachute | Carried, not used on this flight |
| 3 x Z-100 batteries | 310 units of electric charge |
| 1.25 m [heat shield](https://wiki.kerbalspaceprogram.com/wiki/Heat_Shield_%281.25m%29), [TD-12](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) decoupler | The entry end of the probe |
| 5 x FL-T200 tanks and the LV-T45 Swivel | The second stage |
| TD-12 decoupler, BACC Thumper | The first stage, fired alone |
| 12 [Basic Fins](https://wiki.kerbalspaceprogram.com/wiki/Basic_Fin) | Keep the long thin stack straight |

**How it was flown.** `ksp_ascent` to 80 km (`max_q_kpa` 30, `turn_start_speed` 80, no warp). Every `ksp_wait` also carried a condition that a server message cannot satisfy (see [step 4](/ksp-ai-bridge-on-lmp/careers/01/test-hops/)). The build tool called the stack aerodynamically unstable, and so it was: at Mach 1.28 it was 14 degrees off the airflow and recovered, and in the coast at 52 km it tumbled by 59 degrees. The circularization burn turned the craft 134 degrees off for 5 seconds with the engine's steering, and still worked. No part was lost.

**Mission results.** Orbit **87.5 by 79.8 km**, inclination 6.06 degrees, 180 m/s left; peak g 7.22 (the Swivel starting after the tumble); the contract completed 264 seconds after launch (05:41 UTC, 21:41 PST on 22 December; Y1 D01 02:47 on the Kerbin clock). The probe has no reaction wheel to point a de-orbit burn, so it **stays in orbit**.

**A science lesson.** At 83 km the thermometer reading had a recovered value of 0 and a sent value of 0, yet it was sent, spending 48 units of charge for nothing; the Goo reading was worth 2.3 if recovered and nothing if sent, and the probe cannot come home. The two subjects, "in space near Kerbin", had already been taken by earlier flights. From then on the value of a reading is read before it is taken or sent, and only new subjects are taken.

## Orbiter 2: a round trip, and a loss

**Why.** Before a crew rides a launcher, the whole trip down must be proven uncrewed. That needs a reaction wheel to point the de-orbit burn, which is the Small Inline Reaction Wheel of **Flight Control** (45 science, bought by Jack G at about 06:36 UTC, 22:36 PST on 22 December; Y1 D01 03:42; science 67.1 to 22.1). Orbiter 2 is Orbiter 1 with the Goo replaced by the wheel (30 parts, 15.52 metric tons, K$7,110, lift-off thrust-to-weight 1.31) and with the Thumper's thrust limited to 80 %.

**The simulator showed why the limit.** With the Thumper at full thrust, three runs tumbled at Mach 1.0 to 1.2, at 9 to 10 km, right after the Thumper was dropped, even with the wheel working. The 80 % limit is a patch; the real cure is the winglets of **Stability**. In two limited runs the craft reached orbit (80.0 by 78.5 km), de-orbited (42.7 m/s, the wheel pointing within 1 degree, [periapsis](https://wiki.kerbalspaceprogram.com/wiki/Orbit) 30 km), opened its parachute (fully open about 997 m above ground), and landed at 1.1 to 1.2 m/s. The only target missed was [heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature): a battery reached 95 % of its limit on the way up. Moving the battery, the thermometer and the antenna onto the wheel, clipped into the probe and the shield, passed every target (hottest kept part 68 %), and that is the design that flew.

**Flown in the live flight** by Margaret H, launched at 06:59 UTC (22:59 PST on 22 December; Y1 D01 04:05 on the Kerbin clock). Orbit 79.9 by 78.5 km, inclination 0.73. The de-orbit burn (42.7 m/s at Kerbin time 15,960) was pointed within 1 degree, the periapsis 31.1 km; the probe separated, entered shield first, and opened its parachute at 167 m/s and 8,996 m (fully open 652 m above the ground at 58 m/s).

**The loss.** At 07:34:27 UTC (23:34:27 PST on 22 December; Y1 D01 04:40 on the Kerbin clock), at 346 m above sea level and 4.3 m/s under a fully open parachute, the bridge reported "structural failure at Small Inline Reaction Wheel" and the flight data reported that the vessel "crashed through terrain". The probe core exploded and the mission was lost. The landing was also far from the intended place (about 700 km west of the space center): a rule of thumb for where a burn lands, used instead of the planner's own prediction, was wrong for a burn at that point of the orbit.

**What we know about the cause:**

- The flight recorder shows the probe hanging **about 32 degrees off vertical** under a single parachute mounted off the center line, down to 2.7 m above the ground at 4.2 m/s.
- The parts clipped into each other (battery, thermometer, antenna) are a suspect, but the same design had landed three times in the simulator, at 1.1 to 4.8 m/s.
- The wheel is rated to survive 9 m/s, above the touchdown speed.
- The flight was not warping, and the server's clock was steady to the last second.

**Eight tries to repeat it, none broke:** the simulator (vertical set-downs from 500 m at 4.5 to 4.8 m/s, with parts clipped and not clipped, a spawn at 58 degrees pitch, a control with two chutes, the real craft as flown, probe stage only) and a run of the real craft on a second multiplayer server (hanging 57 degrees off vertical, landed intact at 4.6 to 4.7 m/s). The loss is filed as **R4-387**: an uncrewed probe was destroyed at a 4.3 m/s parachute touchdown, not reproduced in eight tries, cause not found. It is open for the next release, r5, and will be looked at again if a second landing is lost.

**What we changed.** Returning craft now carry parachutes **in symmetric pairs, or one on the center line**, never a single off-center parachute, and no part is clipped into another (the build tool's warning is read). Landings are aimed with the planner's prediction at ground where earlier hops have landed, or at water. There is no Orbiter 3: the round trip is proven instead by the uncrewed proof flight of the crewed orbiter ([step 6](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-orbit/)).

Funds: K$313,771 before launch, K$300,011 after.

## Science Orbiter 1: a sounding flight for new science

A [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket), as with a real sounding rocket, goes up to the edge of space on an arc with its instruments and comes back down without going into orbit.

**Why a sounding flight and not an orbit.** The Orbiter 2 line with a science instrument and winglets would reach orbit with only 33 m/s left, too little for a higher [apoapsis](https://wiki.kerbalspaceprogram.com/wiki/Orbit) and a de-orbit burn. A straight sounding flight up to **265 km** needs less delta-v, passes through "space low" and "space high" (which pays more), and lands near the space center by itself.

**The craft** (30 parts, 16.1 metric tons, K$14,455, delta-v 3,904 m/s, lift-off thrust-to-weight 1.35; **Stability**, 18 science, bought for the winglets): Stayputnik, reaction wheel, an SC-9001 [Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.), the heat shield, a decoupler, 5 FL-T200 tanks, the Swivel, a decoupler, the Thumper limited to 85 %, 12 winglets and fins, a **symmetric pair** of Mk2-R parachutes, a Z-100 battery, a thermometer and a Mystery Goo. With only basic fins instead of winglets the same craft tumbled at Mach 1.

**The flight.** Thumper out at 49.5 s; the Swivel at 70 % throttle until the apoapsis reached 265,000 m (cut-off at 137 s, about 698 m/s left); a 240-second coast; at the top, run the science and close the instrument door and the Goo's cover; then a small prograde burn of 85 m/s placed 20 seconds ahead to aim the fall at the space center (the tool `ksp_land` with `predict=true` shows where it lands; the planner's own correction refuses a steep sounding flight). `ksp_land` with `deorbit=false` and `stage=true` separates, holds the shield forward and opens the parachutes.

| | Simulator run 1 | Simulator run 2 | Live flight |
| --- | --- | --- | --- |
| Apoapsis | 265.4 km | 265.2 km | 265.3 km |
| Landing aimed at | -0.50 / -78.01 | -0.38 / -78.25 | -0.39 / -78.20 |
| Landed | -0.49 / -78.01 | -0.37 / -78.24 | -0.38 / -78.19 |
| Touchdown | 3.1 m/s | 3.1 m/s | 3.2 m/s |
| Parachutes fully open | 997 m above ground | 996 m | 998 m |
| Peak g | 12.3 | 12.3 | 12.3 (7.9 at the opening) |

The live flight, 08:22 to 08:36 UTC (00:22 to 00:36 PST on 23 December; Y1 D01 05:28 to 05:47 on the Kerbin clock), was flown after the crewed orbit flight had landed, because the server's clock runs in real time and only one flight should be in the air at a time.

**Science taken at 263.6 km** ("in space high over Kerbin"), all recovered:

| Experiment | Recovered | If sent |
| --- | --- | --- |
| Materials Study (Science Jr.) | 37.5 | 13.1 |
| Temperature Scan | 12 | 6 |
| Mystery Goo | 15 | 4.5 |

Science went from 16.1 to 81.9 (+65.8). Funds K$326,579 to K$317,494 (the craft cost K$14,455); reputation stayed at 109. A 12 g peak at entry is a probe's profile, not a crew's.

**Findings.** "Space low" subjects are now worth nothing; "space high" is new, and worth about three times as much when recovered. A sounding flight needs no de-orbit burn: one degree of pitch moves the landing about three degrees of longitude, and a small prograde burn does the rest.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-05-orbiter-1-vab-side.png" alt="Orbiter 1 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Orbiter 1 in the Vehicle Assembly Building, side view.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-05-orbiter-2-vab-side.png" alt="Orbiter 2 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Orbiter 2 in the Vehicle Assembly Building, side view.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-05-science-orbiter-1-vab-side.png" alt="Science Orbiter 1 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Science Orbiter 1 in the Vehicle Assembly Building, side view.</figcaption>
</figure>

Craft files: [Orbiter-1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Orbiter-1.craft) (save it as `Orbiter 1.craft` in your save's `Ships/VAB` folder); [Orbiter-2.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Orbiter-2.craft) (save it as `Orbiter 2.craft` in your save's `Ships/VAB` folder); [Science-Orbiter-1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Science-Orbiter-1.craft) (save it as `Science Orbiter 1.craft` in your save's `Ships/VAB` folder).

### Program funds, from the server's record

Every change of funds the server recorded for this step's flights, in order. The two players share one budget, so the total in the read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (UTC / PST / Kerbin date) |
| --- | --- | --- |
| Rolling Orbiter 1 out to the pad | -K$7,365 | 05:36:18<br>22 Dec 21:36:18<br>Y1 D01 02:42 |
| First-time award | +K$9,600 | 05:38:20<br>22 Dec 21:38:20<br>Y1 D01 02:44 |
| First-time award | +K$9,600 | 05:39:19<br>22 Dec 21:39:19<br>Y1 D01 02:45 |
| Contract reward | +K$48,000 | 05:40:54<br>22 Dec 21:40:54<br>Y1 D01 02:47 |
| Contract reward | +K$31,200 | 05:40:54<br>22 Dec 21:40:54<br>Y1 D01 02:47 |
| First-time award | +K$24,000 | 05:40:54<br>22 Dec 21:40:54<br>Y1 D01 02:47 |
| Rolling Orbiter 2 out to the pad (lost at touchdown: nothing recovered) | -K$7,055 | 06:59:00<br>22 Dec 22:59:00<br>Y1 D01 04:05 |
| Rolling Science Orbiter 1 out to the pad | -K$14,455 | 08:22:11<br>23 Dec 00:22:11<br>Y1 D01 05:28 |
| Recovering Science Orbiter 1 | +K$5,370 | 08:36:22<br>23 Dec 00:36:22<br>Y1 D01 05:47 |
| **Net for the step** | **+K$98,895** | |

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. Orbiter 1 ran the ascent program and single calls, with no flight plan. Orbiter 2 ran the ascent program and the burn, then a seven-step flight plan named `orbiter2-server-entry`. Science Orbiter 1 ran an eight-step plan named `sci-lob-server`. The flight record keeps each step and its result; the plan text itself was not saved.

### Orbiter 1

| MET (s) | Command | What happened | When (UTC / PST / Kerbin date) |
| --- | --- | --- | --- |
| 0 | Program: ascent to 80 km | Stage 3 auto-staged; lift-off | 05:36:29<br>22 Dec 21:36:29<br>Y1 D01 02:42 |
| 42 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The Thumper flamed out; stage 2 auto-staged | 05:37:12<br>22 Dec 21:37:12<br>Y1 D01 02:43 |
| 47 | Warning | Aerodynamically unstable at Mach 1.28; the ascent held below Mach 1.21 until the pressure dropped to 8.2 kPa | 05:37:18<br>22 Dec 21:37:18<br>Y1 D01 02:43 |
| 108 | Coast | 25 degrees off the airflow at Mach 4.3; steered back with the engine gimbal | 05:38:18<br>22 Dec 21:38:18<br>Y1 D01 02:44 |
| 130 | Coast | 59 degrees off the airflow for 3 s at 52 km; steered back | 05:38:40<br>22 Dec 21:38:40<br>Y1 D01 02:45 |
| 169 | Situation | Flying to [sub-orbital](https://en.wikipedia.org/wiki/Sub-orbital_spaceflight) | 05:39:19<br>22 Dec 21:39:19<br>Y1 D01 02:45 |
| 243 | Circularization | The craft was 134 degrees off for 5 s, steering with the gimbal at a small throttle | 05:40:33<br>22 Dec 21:40:33<br>Y1 D01 02:46 |
| 264 | Situation | In orbit. "Orbit Kerbin!" completes (K$31,200); first-time award for the orbit of Kerbin | 05:40:54<br>22 Dec 21:40:54<br>Y1 D01 02:47 |
| 267 | Program ended | Ascent finished: 87.5 by 79.8 km, inclination 6.06 degrees. The stability assist cannot hold this craft | 05:40:57<br>22 Dec 21:40:57<br>Y1 D01 02:47 |

### Orbiter 2

| MET (s) | Command | What happened | When (UTC / PST / Kerbin date) |
| --- | --- | --- | --- |
| 0 | Program: ascent to 80 km | Stage 3 auto-staged; lift-off | 06:59:09<br>22 Dec 22:59:09<br>Y1 D01 04:05 |
| 53 | Staging | The Thumper flamed out; stage 2 auto-staged | 07:00:02<br>22 Dec 23:00:02<br>Y1 D01 04:06 |
| 58 | Warning | Unstable at Mach 1.12, 11 degrees off the airflow; held below Mach 1.05 until the pressure eased to 6.7 kPa | 07:00:07<br>22 Dec 23:00:07<br>Y1 D01 04:06 |
| 124 | Heat | A Basic Fin reached 475 °C (887 °F, 748 K), 80 % of the part's limit (limit 661 °C / 1,222 °F) | 07:01:14<br>22 Dec 23:01:14<br>Y1 D01 04:07 |
| 292 | Situation | In orbit | 07:04:01<br>22 Dec 23:04:01<br>Y1 D01 04:10 |
| 294 | Program ended | Ascent finished: 79.9 by 78.5 km, inclination 0.73 degrees | 07:04:03<br>22 Dec 23:04:03<br>Y1 D01 04:10 |
| 371 | Program: execute [maneuver node](https://wiki.kerbalspaceprogram.com/wiki/Maneuver_node) | De-orbit burn, 42.7 m/s retrograde, in 855 s | 07:05:20<br>22 Dec 23:05:20<br>Y1 D01 04:11 |
| 1,231 | Program ended | Burn done: 42.7 m/s, residual 0.018. Orbit 78.6 by 31.1 km | 07:19:41<br>22 Dec 23:19:41<br>Y1 D01 04:26 |
| 1,240 | Staging | Stage 1 fired: 17 parts came off (decoupler, five tanks, the Swivel, ten fins); 7 parts, 0.52 metric tons left | 07:19:49<br>22 Dec 23:19:49<br>Y1 D01 04:26 |
| 1,242 | Flight plan started | Step 1 (attitude retrograde) done; step 2 waits for an altitude below 60,000 m | 07:19:51<br>22 Dec 23:19:51<br>Y1 D01 04:26 |
| 1,473 | Situation | Entry: sub-orbital to flying | 07:23:42<br>22 Dec 23:23:42<br>Y1 D01 04:30 |
| 1,602 | Plan steps 2 to 4 | Altitude below 60,000 m reached; surface retrograde set; step 4 waits for an altitude below 9,000 m and a vertical speed below -20 m/s | 07:25:51<br>22 Dec 23:25:51<br>Y1 D01 04:32 |
| 1,882 | Plan steps 4 to 7 | Altitude below 9,000 m; stage 0 fired: the Mk2-R parachute semi-deployed at 167 m/s and 8,996 m (1.3 g). Step 7 waits for landing | 07:30:31<br>22 Dec 23:30:31<br>Y1 D01 04:36 |
| 1,985 | Parachute | Fully deployed at 58 m/s and 998 m height; open at 4.3 m/s | 07:32:14<br>22 Dec 23:32:14<br>Y1 D01 04:38 |
| 2,118 | Plan failed | At 346 m, 4 m/s, the probe core hit Kerbin and the reaction wheel came off. The plan's "stop if a part is lost" rule fired. The mission is lost | 07:34:27<br>22 Dec 23:34:27<br>Y1 D01 04:40 |

### Science Orbiter 1

| MET (s) | Command | What happened | When (UTC / PST / Kerbin date) |
| --- | --- | --- | --- |
| 0 | Plan steps 1 and 2 | Step 1 (control): stage 3 fired and the Thumper lit. Step 2 (attitude): pitch 90, heading 270. Lift-off | 08:22:19<br>23 Dec 00:22:19<br>Y1 D01 05:28 |
| 13 | Plan steps 3 and 4 | Step 3 (wait for an altitude above 400 m) done. Step 4 (attitude): pitch 89, heading 270 | 08:22:32<br>23 Dec 00:22:32<br>Y1 D01 05:28 |
| 50 | Plan steps 5 and 6 | Step 5 (wait for flameout) done. Step 6 (control): throttle 70 % and stage 2 fired; six parts came off (decoupler, the Thumper, four winglets) and the Swivel lit | 08:23:09<br>23 Dec 00:23:09<br>Y1 D01 05:29 |
| 137 | Plan done | Step 7 (wait for an apoapsis above 265,000 m) done; step 8 (throttle 0) done | 08:24:36<br>23 Dec 00:24:36<br>Y1 D01 05:31 |
| 137 | Situation | Flying to sub-orbital | 08:24:37<br>23 Dec 00:24:37<br>Y1 D01 05:31 |
| 383 | Program: execute maneuver node | The aiming burn, 85 m/s prograde, in 16 s | 08:28:43<br>23 Dec 00:28:43<br>Y1 D01 05:35 |
| 405 | Program ended | Burn done: 85 m/s, residual 0.016. Orbit 266.3 km by minus 597 km (a sounding flight that falls into the atmosphere) | 08:29:04<br>23 Dec 00:29:04<br>Y1 D01 05:35 |
| 411 to 416 | Program: landing, with a warp | The landing program started; 100 times on rails, 3 s real, 3 min 33 s of Kerbin time | 08:29:11 to 08:29:15<br>23 Dec 00:29:11 to 00:29:15<br>Y1 D01 05:35 to 05:39 |
| 678 | Staging | Stage 1 fired before entry: the probe separates from what is below | 08:29:16<br>23 Dec 00:29:16<br>Y1 D01 05:40 |
| 703 | Situation | Enters the atmosphere at 1,539 m/s | 08:29:41<br>23 Dec 00:29:41<br>Y1 D01 05:40 |
| 744 | Parachutes | Two Mk2-R parachutes out at 12,280 m and 404 m/s (7.9 g) | 08:30:07<br>23 Dec 00:30:07<br>Y1 D01 05:41 |
| 826 | Parachutes | Fully deployed at 83 m/s and 1,661 m; open at 3.3 m/s | 08:31:30<br>23 Dec 00:31:30<br>Y1 D01 05:42 |
| 1,101 | Situation | Landed at -0.378 / -78.192, 3.2 m/s, peak 12.3 g | 08:36:04<br>23 Dec 00:36:04<br>Y1 D01 05:47 |
| after | Recovery | Recovered: +K$5,370 and the science aboard | 08:36:22<br>23 Dec 00:36:22<br>Y1 D01 05:47 |

## What it takes to build each craft

| | Orbiter 1 | Orbiter 2 | Science Orbiter 1 |
| --- | --- | --- | --- |
| Total cost | K$7,365, paid at roll-out | K$7,055 paid at roll-out (the build tool said K$7,110) | K$14,455 paid at roll-out; K$5,370 comes back at recovery |
| Research | 90 science: Engineering 101 (5), Basic Rocketry (5), Survivability (15), Basic Science (45), General Rocketry (20; Thumper, FL-T200) | 135: the same, and Flight Control (45; reaction wheel) | 153: the same, and Stability (18; winglets) |
| Buildings | Vehicle Assembly Building level 1 at its limit (30 parts); [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 1 (15.51 metric tons of 18) | The same (15.52 metric tons) | The same (16.1 metric tons). [Mission Control](https://wiki.kerbalspaceprogram.com/wiki/Mission_Control) and [Tracking Station](https://wiki.kerbalspaceprogram.com/wiki/Tracking_Station) level 2 for the aiming burn |
| Also needed | No crew; the "Orbit Kerbin!" contract accepted before launch | No crew | No crew |

## What we learned in the simulator

- **The first Orbiter 1 design** (Hammer boosters) showed that the stack could not pass Mach 1: it tumbled. We changed to the Thumper design.

## Anomalies in the live flights, and lessons learned

- **The thermometer reading was sent for nothing**, and a reading was carried by a probe that cannot come home. New rule: read the recovered and sent values before taking or sending a reading.
- **R4-387, Orbiter 2 lost at touchdown**, cause not found (above). We now fly returning craft with parachutes in symmetric pairs or one on the center line.
- **The landing aim was wrong**: a rule of thumb was used in place of the planner's prediction. We now use the prediction.
- **[R4-386](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/3), a tool wait ended early on a server message**, and **R4-388** (part ids are new at every launch, not a fault: read them again after each roll-out), both found on other flights of the day.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-05-orbiter-1-pad.png" alt="Orbiter 1 on the launch pad at night">
  <figcaption>Orbiter 1 on the pad, at night.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-05-orbiter-2-pad.png" alt="Orbiter 2 on the launch pad before dawn">
  <figcaption>Orbiter 2 on the pad, before its only flight.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-05-science-orbiter-chutes.png" alt="Science Orbiter 1 under its pair of parachutes at 11 km, the coast below">
  <figcaption>Science Orbiter 1 coming home under its symmetric pair of parachutes, at 11 km.</figcaption>
</figure>
