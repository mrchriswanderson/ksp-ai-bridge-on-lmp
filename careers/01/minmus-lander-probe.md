---
layout: page
title: "Career 1, step 17: the first Minmus landing"
permalink: /careers/01/minmus-lander-probe/
---

# Step 17: the first Minmus landing (Minmus Lander Probe 2)

- **Flown:** 2026-12-23, success: landed on Minmus 1 m from the chosen spot at 1.5 m/s, two readings sent, two first-time awards (Suborbit and Landing of Minmus), +K$63,800, +9 reputation
- **Craft flown:** [Minmus Lander Probe 2, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Minmus-Lander-Probe-2-v1.craft) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Margaret H, in a live flight, 2026-12-23, 15:46 to 16:17 UTC (07:46 to 08:17 PST on 23 December); the flight itself: lift-off 15:47:21, 07:47:21 PST (Kerbin Y1 D14 02:00), landing 16:14:14, 08:14:14 PST (Kerbin Y1 D38 04:18)
- **Before this:** [Step 11: the second science sounding](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

(K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them. [Kerbin dates](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) are the Kerbin calendar, read from the mission clock in the flight record: "Y1 D14 02:00" means Year 1, Day 14, 02:00 (a Kerbin day has 6 hours and a year 426 days). A warp moves the Kerbin clock far faster than the Earth clock: this flight took about 30 minutes of Earth time and about 25 Kerbin days. A Kerbin date in a flight log is the flying player's own clock; elsewhere it is the newest time on the server. The two agree, except for the moments after another player's warp before this player has caught up. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

Land an uncrewed [space probe](https://en.wikipedia.org/wiki/Space_probe) on [Minmus](https://wiki.kerbalspaceprogram.com/wiki/Minmus), as a [lander](https://en.wikipedia.org/wiki/Lander_%28spacecraft%29) that touches down gently on a flat spot, and send two science readings home from the ground. The probe stays on Minmus: it is not meant to come back.

Two first-time awards were in reach: Suborbit (Minmus), paid when the descent begins, and Landing (Minmus), paid at touchdown. [Step 10b](/ksp-ai-bridge-on-lmp/careers/01/minmus-orbiter/) had already given the flyby and the orbit of Minmus, so the entry to Minmus's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence) paid nothing this time.

The planned site was the Greater Flats of Minmus (latitude -32.58, longitude 19.10), a flat plain that had been rehearsed in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/). A go/no-go gate stood before the landing: land only with a 15 percent fuel margin over the landing burn that the planner predicted. The gate ruled that site out in the live flight (see the flight profile), and the probe landed on the Midlands at latitude 0, longitude 160 instead.

No contract was offered for a landing, so none was accepted for this flight.

## The vehicle, and why

**Minmus Lander Probe 2** (30 parts, 17.96 metric tons, K$16,270; 5,323 m/s of [delta-v](https://wiki.kerbalspaceprogram.com/wiki/Delta-v) in a vacuum by the build tool's count, 1,417 m/s left in the 80 km orbit of [Kerbin](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds)), from the top:

| Part | Role |
| --- | --- |
| [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core and [Small Inline Reaction Wheel](https://wiki.kerbalspaceprogram.com/wiki/Small_Inline_Reaction_Wheel) | Control and pointing |
| [SC-9001 Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.) with 2 OX-STAT photovoltaic panels | The Materials Study, and a trickle of power in daylight (about 0.7 units of charge a second) |
| [FL-T400](https://wiki.kerbalspaceprogram.com/wiki/FL-T400_Fuel_Tank) tank and LV-909 "[Terrier](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine)" | The landing stage |
| 3 LT-1 landing struts, on the Terrier tank | The legs |
| 2 [Z-100](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) batteries | 210 units of electric charge with the core's own 10: the only supply at night |
| [2HOT thermometer](https://wiki.kerbalspaceprogram.com/wiki/2HOT_Thermometer), [Communotron 16](https://wiki.kerbalspaceprogram.com/wiki/Communotron_16) antenna | The Temperature Scan, and the radio to send both readings |
| [TD-12](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) decoupler, 2 x FL-T400, LV-T45 "[Swivel](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine)" | The second stage |
| TD-12 decoupler, BACC "[Thumper](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster)" | The first stage (the build record lists it at 85 percent) |
| 10 AV-R8 winglets | Stability: 3 on the Terrier tank, 3 on the lowest tank, 4 on the Thumper |

By stage the build tool gave 863, 1,631 and 2,829 m/s. Mass of each part: not recorded.

**Why this craft.** It is the one-way Minmus orbiter of step 10b ([Minmus Orbiter M3](/ksp-ai-bridge-on-lmp/careers/01/crafts/minmus-orbiter-m3/)) with a lander's changes. The three legs and two solar panels take the place of the second Science Jr. and four of the batteries, and the Mystery Goo of M3 is not carried. One Science Jr. can be read once: after its Materials Study is sent it is "inoperable (needs a scientist to restore)", so the landed probe gives one Materials Study and one Temperature Scan, and the 2HOT stays ready. Charge is the limit on the ground: the batteries are the only supply at night, and the panels give 0.7 units a second in daylight. A third battery would need a free part slot, and all 30 are used.

**The options we tried in the simulator** (a separate save, with every part unlocked):

| Craft | Parts | Mass | Price | What it showed |
| --- | --- | --- | --- | --- |
| Minmus Lander Probe 1 (10 AV-T1 winglets) | 30 | 17.33 t | K$14,870 | One rehearsal: landed on the Greater Flats 0 m from the spot at 1.5 m/s, 357 m/s left on the ground, both readings sent one at a time. Rejected for the live flight: in the coast after the Swivel burned out it turned 31 degrees off the airflow (Mach 3.3), past the 15 degree bar. It held on the Terrier's tilting nozzle, so the ascent still reached orbit, but the bar was missed |
| Minmus Lander Probe 2 (10 AV-R8 winglets) | 30 | 17.96 t | K$16,270 | The same line with larger winglets (K$1,400 more, 0.63 t more). Two climbs to 62 km, each with the nose-off angle under 15 degrees, no tumble, the two climbs matching to 1 m/s and 0.1 s. Stage estimates stable at the start; flew live |

The landing stance of Probe 2 measured 24.1 degrees of tip angle against the 25 the planner asks for: the legs cannot spread wider on a 1.25 m tank, and raising them put the Terrier below the feet. The craft landed 0.1 degrees from upright all the same.

The Minmus trip needs about 1,100 m/s after the ascent (transfer about 920, a correction, the capture about 160), and the landing about 250 more, so 1,417 m/s leaves little spare. That is why the gate stood before the landing.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-17-minmus-lander-probe-2-vab-side.png" alt="Minmus Lander Probe 2 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Minmus Lander Probe 2 in the Vehicle Assembly Building, side view.</figcaption>
</figure>

Craft file: [Minmus-Lander-Probe-2-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Minmus-Lander-Probe-2-v1.craft) (save it as `Minmus Lander Probe 2.craft` in your save's `Ships/VAB` folder).

## What it takes to build it

| | Minmus Lander Probe 2 |
| --- | --- |
| Total cost | K$16,270, paid at roll-out |
| Research | Not recorded for each part. Every part was available on the live career server when the craft was built |
| Buildings | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) level 1 (30 parts of 30); [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 1 (17.96 metric tons of 18). [Mission Control](https://wiki.kerbalspaceprogram.com/wiki/Mission_Control) and [Tracking Station](https://wiki.kerbalspaceprogram.com/wiki/Tracking_Station) level 2 for the [maneuver nodes](https://wiki.kerbalspaceprogram.com/wiki/Maneuver_node) |
| Also needed | No crew. The antenna must be extended before the landing (`ksp_part_action` with `do=Extend`), and `ksp_comms` must say `can_transmit` is true before a send. Read `ksp_terrain` and `ksp_land` with `predict=true` before choosing the site |

## Flight profile

In the live flight, Margaret H alone, on the career server. The craft was rolled out at 15:47:13 UTC (07:47:13 PST; Y1 D14 02:00) and the program flew it with single calls, announcing each warp in the multiplayer chat first.

| Phase | What happened |
| --- | --- |
| Ascent | `ksp_ascent` with `altitude_km=80`, `max_q_kpa=30`, `turn_start_speed=80`, `warp=false`, as in the simulator. The Thumper burned out at flight time 49 s, the Swivel at 109 s; pointing error 0.2, 0.3 and 0.1 degrees on the three stages, and no "turns away from the airflow" event. Orbit **81.4 by 78.4 km**, inclination 0.1, 1,417 m/s left |
| Wait in orbit | The probe stayed in orbit about 2 minutes 40 seconds of real time (the program planned the node first), then warped to the cheapest window: a wait of 88 hours 32 minutes of Kerbin time, to save fuel |
| Transfer | `ksp_plan` with `transfer`, then `ksp_execute_node` with warp: 922.6 m/s planned, about 923 given, residual 0.011. Orbit 46,315.9 by 81.3 km. 494 m/s left, funds unchanged |
| Warp to Minmus | `ksp_warp` with `to=soi`: 52 hours 2 minutes of Kerbin time in 19 seconds. The entry to Minmus's sphere of influence paid no award |
| Correction | `ksp_plan` with `correct`, `body=Minmus`, `periapsis_km=25`: 2.2 m/s, flown. Periapsis 44.9 km before, 25.1 km after, inclination 7.39 |
| Capture | `ksp_plan` with `circularize` at the periapsis: 159 m/s. Orbit **25.2 by 25.1 km**, inclination 7.39, 333 m/s left |
| The gate | The planned site, the Greater Flats, lies at latitude -32.6. The capture orbit is nearly equatorial and never passes under it, so `ksp_land` with `predict=true` priced the de-orbit at 105.1 m/s (31.4 in the simulator), of which 56 m/s was a plane change. With the descent itself at about 250 m/s the landing needed 356 m/s, 409 with the 15 percent margin, against 333 left. The site was also in night. No-go for that site |
| Choosing a new site | `ksp_terrain` and `ksp_land` with `predict=true` on candidate spots under the track (table below). Chosen: latitude 0, longitude 160, the Midlands, slope 4.7 degrees, daylight; de-orbit 13.6 m/s, landing need 260 m/s, 299 with the margin, within the 333 |
| Landing | `ksp_land` with `lat=0`, `lon=160` (antenna extended first). De-orbit 13.6 m/s, one warp of 59 minutes and one of 20. Braking burn from 1.1 km at 164 m/s; stopped 6 m from the spot at 2,588 m; final descent with the thrust limited to 5 percent. Touchdown **1.5 m/s** down, 0 m/s sideways, **1 m from the spot**, 96 m/s left |
| Wait for the radio | `can_transmit` was false on the ground: Kerbin was below Minmus's horizon at longitude 160. Two warps (51 minutes and 1 hour 59 minutes of Kerbin time) brought it round; signal 0.79 |
| Sends | `ksp_science` with `action=run` to read the values first, then `transmit` one reading at a time, the higher value first: Materials Study (worth 125 if recovered, 43.8 sent), then Temperature Scan (worth 40, 20 sent) |

**The sites we weighed** (in the capture orbit, inclination 7.39, with 333 m/s left):

| Spot (latitude, longitude) | Biome | Slope | Sun at arrival | De-orbit | Landing need, with 15 percent | Result |
| --- | --- | --- | --- | --- | --- | --- |
| -32.58, 19.10 | Greater Flats | 0 degrees | night | 105.1 m/s | 356, 409 | No-go: not enough fuel |
| 0, 0 | Greater Flats | 0 degrees | night (sun 29.7 below) | 24.5 m/s | 275, 317 | Within the fuel, in night: not taken |
| 5, 100 | Midlands | 2.5 degrees | day | 53.3 m/s | 298, 343 | Refused: over 333 |
| **0, 160** | **Midlands** | **4.7 degrees** | **day (sun 33 above)** | **13.6 m/s** | **260, 299** | **Taken** |

About fifteen more spots near the equator were probed with `ksp_terrain` and left out: most had slopes of 8 to 34 degrees (the bar was 8), and none of the gentler ones was a better choice than the spot taken.

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. This flight ran programs and single calls, with no flight plan, and eight warps (about 147 hours of Kerbin time in 3.5 minutes of real time; the whole flight took 30 minutes).

| MET (s) | Command | What happened | When (UTC / PST / Kerbin) |
| --- | --- | --- | --- |
| 0 | Program: ascent to 80 km | Settled 1 s on the pad; stage 2 auto-staged; lift-off | UTC 15:47:21<br>PST 23 Dec 07:47:21<br>Y1 D14 02:00 |
| 49 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The Thumper flamed out; stage 1 auto-staged | UTC 15:48:11<br>PST 23 Dec 07:48:11<br>Y1 D14 02:01 |
| 109 | Staging | The Swivel flamed out; stage 0 auto-staged | UTC 15:49:10<br>PST 23 Dec 07:49:10<br>Y1 D14 02:02 |
| 232 | Situation | Flying to [sub-orbital](https://en.wikipedia.org/wiki/Sub-orbital_spaceflight) | UTC 15:51:13<br>PST 23 Dec 07:51:13<br>Y1 D14 02:04 |
| 329 | Situation | Sub-orbital to orbit | UTC 15:52:50<br>PST 23 Dec 07:52:50<br>Y1 D14 02:06 |
| 332 | Program ended | Ascent finished: 81.4 by 78.4 km, inclination 0.1 degrees | UTC 15:52:53<br>PST 23 Dec 07:52:53<br>Y1 D14 02:06 |
| 491 | Program: execute maneuver node | Transfer node, 922.4 m/s (prograde 922.4, radial -1.81), in 318,836 s | UTC 15:55:33<br>PST 23 Dec 07:55:33<br>Y1 D14 02:09 |
| 494 to 319,237 | Warp | 10,000 times, 1 min 22 s real, 88 h 32 min of Kerbin time; cut 60 s before the shared alarm of the burn | UTC 15:55:35 to 15:56:57<br>PST 23 Dec 07:55:35 to 07:56:57<br>Y1 D14 02:09 to Y1 D29 00:41 |
| 319,346 | Program ended | Transfer burn done: 922.6 m/s planned, about 923 given, residual 0.011. Orbit 46,315.9 by 81.3 km | UTC 15:58:46<br>PST 23 Dec 07:58:46<br>Y1 D29 00:43 |
| 319,352 to 506,656 | Warp | 10,000 times, 19 s real, 52 h 02 min of Kerbin time | UTC 15:58:53 to 15:59:12<br>PST 23 Dec 07:58:53 to 07:59:12<br>Y1 D29 00:43 to Y1 D37 04:45 |
| 511,691 | Situation | Enters the sphere of influence of Minmus; no award paid | UTC 15:59:13<br>PST 23 Dec 07:59:13<br>Y1 D38 00:09 |
| 511,696 | Program: execute maneuver node | Correction, 2.2 m/s (prograde -0.073, normal -0.081, radial -2.2), node in 597 s | UTC 15:59:19<br>PST 23 Dec 07:59:19<br>Y1 D38 00:09 |
| 511,701 to 512,218 | Warp | 100 times, 13 s real, 8 min 37 s of Kerbin time | UTC 15:59:24 to 15:59:36<br>PST 23 Dec 07:59:24 to 07:59:36<br>Y1 D38 00:09 to 00:17 |
| 512,297 | Program ended | Correction done: 2.2 m/s, residual 0.001. Minmus periapsis 25.1 km, inclination 7.39 degrees | UTC 16:00:55<br>PST 23 Dec 08:00:55<br>Y1 D38 00:19 |
| 512,301 | Program: execute maneuver node | Capture, 159 m/s retrograde, node in 8,975 s | UTC 16:00:59<br>PST 23 Dec 08:00:59<br>Y1 D38 00:19 |
| 512,306 to 521,199 | Warp | 1,000 times, 36 s real, 2 h 28 min of Kerbin time | UTC 16:01:04 to 16:01:40<br>PST 23 Dec 08:01:04 to 08:01:40<br>Y1 D38 00:19 to 02:47 |
| 521,276 | Situation | Captured: in orbit of Minmus | UTC 16:02:57<br>PST 23 Dec 08:02:57<br>Y1 D38 02:48 |
| 521,282 | Program ended | Capture done: 159 m/s, residual 0.017. Orbit 25.2 by 25.1 km, inclination 7.39 degrees; 333 m/s left. The gate is read here, then the site search | UTC 16:03:03<br>PST 23 Dec 08:03:03<br>Y1 D38 02:48 |
| 521,361 | Program: landing at latitude 0, longitude 160 | De-orbit node 13.6 m/s (prograde -9.84, normal -9.43), in 3,642 s | UTC 16:04:21<br>PST 23 Dec 08:04:21<br>Y1 D38 02:50 |
| 521,363 to 524,927 | Warp | 1,000 times, 32 s real, 59 min of Kerbin time | UTC 16:04:24 to 16:04:56<br>PST 23 Dec 08:04:24 to 08:04:56<br>Y1 D38 02:50 to 03:49 |
| 525,007 | De-orbit burn done | 13.6 m/s, residual 0.046. Orbit 25.1 by 5.9 km, inclination 11.36 degrees | UTC 16:06:16<br>PST 23 Dec 08:06:16<br>Y1 D38 03:51 |
| 525,009 to 526,192 | Warp | 100 times, 14 s real, 20 min of Kerbin time | UTC 16:06:18 to 16:06:32<br>PST 23 Dec 08:06:18 to 08:06:32<br>Y1 D38 03:51 to 04:10 |
| 526,512 | Landing program | Braking burn started 1.1 km from the spot at 164 m/s | UTC 16:11:27<br>PST 23 Dec 08:11:27<br>Y1 D38 04:16 |
| 526,513 | Award | First-time award Suborbit (Minmus): +K$29,000, +2 science, +4 reputation | UTC 16:11:28<br>PST 23 Dec 08:11:28<br>Y1 D38 04:16 |
| 526,532 | Landing program | Stopped 6 m from the spot, 2,588 m up; descending | UTC 16:11:47<br>PST 23 Dec 08:11:47<br>Y1 D38 04:16 |
| 526,630 | Landing program | Thrust limited to 5 percent for the final descent (thrust-to-weight 4 instead of 87.7) | UTC 16:13:25<br>PST 23 Dec 08:13:25<br>Y1 D38 04:18 |
| 526,678 | Award | First-time award Landing (Minmus): +K$34,800, +2 science, +5 reputation | UTC 16:14:12<br>PST 23 Dec 08:14:12<br>Y1 D38 04:18 |
| 526,680 | Situation | Landed | UTC 16:14:14<br>PST 23 Dec 08:14:14<br>Y1 D38 04:18 |
| 526,683 | Program ended | Landed at latitude 0, longitude 160.0009, 3,374 m, 1 m from the spot; 96 m/s left; 1.5 m/s down, 0 sideways, 0.1 degrees from upright (5 degrees after: the slope is 4.7); first contact on two legs; the descent used about 223 m/s (estimate 246) | UTC 16:14:18<br>PST 23 Dec 08:14:18<br>Y1 D38 04:18 |
| not recorded | Pictures | Two shots, panel shown and hidden | UTC 16:14:26 to 16:14:28<br>PST 23 Dec 08:14:26 to 08:14:28<br>Y1 D38 04:19 |
| 526,705 to 529,777 | Warp | 1,000 times, 4 s real, 51 min of Kerbin time: the radio link still down | UTC 16:14:39 to 16:14:42<br>PST 23 Dec 08:14:39 to 08:14:42<br>Y1 D38 04:19 to 05:10 |
| 530,295 to 537,427 | Warp | 1,000 times, 8 s real, 1 h 59 min of Kerbin time; link up (signal 0.79) | UTC 16:14:54 to 16:15:01<br>PST 23 Dec 08:14:54 to 08:15:01<br>Y1 D38 05:19 to Y1 D39 01:18 |
| 537,958 | Science | Send 1: Materials Study +43.8; charge 209.5 to 149.3 | UTC 16:15:15<br>PST 23 Dec 08:15:15<br>Y1 D39 01:26 |
| 537,988 | Science | Send 2: Temperature Scan +20.0; charge 149.3 to 3.4 | UTC 16:15:46<br>PST 23 Dec 08:15:46<br>Y1 D39 01:27 |
| not recorded | | Margaret H left the flight; the probe stays on Minmus | UTC 16:17:28<br>PST 23 Dec 08:17:28<br>Y1 D39 01:29 |

## Mission results

- **The landing:** Minmus, Midlands, latitude 0, longitude 160, altitude 3,374 m, slope 4.7 degrees, in daylight. Touchdown 1.5 m/s, 1 m from the chosen spot, 0.1 degrees from upright, with 96 m/s of delta-v left. The bar was a safe landing on a spot under 8 degrees of slope at 3 m/s or less.
- **Charge:** 3.4 of 210 units at the end, below the floor of 20 that the program sets (see the lessons).
- **Science:** 2.1 before, 69.8 after: +67.7. The two sends gave 63.8 (43.8 and 20). The other 4.0 came with the two first-time awards (2 each).
- **Funds and reputation:** K$787,128 to K$834,658 (+K$47,530 after the K$16,270 for the craft); reputation 188.7 to 197.7 (+9).
- **World firsts:** Suborbit (Minmus) and Landing (Minmus).

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. The two players share one budget, so the total in the read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered (this probe stays on Minmus, so nothing comes back).

| What | Funds | When (UTC / PST / Kerbin) |
| --- | --- | --- |
| Rolling the craft out to the pad | -K$16,270 | UTC 15:47:13<br>PST 23 Dec 07:47:13<br>Y1 D14 02:00 |
| First-time award (Suborbit of Minmus) | +K$29,000 | UTC 16:11:28<br>PST 23 Dec 08:11:28<br>Y1 D38 04:16 |
| First-time award (Landing on Minmus) | +K$34,800 | UTC 16:14:12<br>PST 23 Dec 08:14:12<br>Y1 D38 04:18 |
| **Net for the step** | **+K$47,530** | |

Both awards were paid once.

## What we learned in the simulator

- **Winglets that held the coast.** Probe 1's 31 degrees off the airflow came from AV-T1 winglets high on the stack. Ten AV-R8 winglets (three at the top of the stack, three on the lowest tank, four on the Thumper) kept both climbs under 15 degrees. The climbs ended at 62 km, flight time about 201 s, and repeated to 1 m/s: the simulator is repeatable.
- **Two sends together need more charge than the batteries hold.** Together the two readings needed about 204 units; the probe had 194.8, and the send was refused. Sent one at a time, they went through (195 down to 38.6 units). The landing came in darkness in the simulator too.
- **One Materials Study per flight on the ground.** The Science Jr. is inoperable after it is sent.
- **The landing line works.** Probe 1 landed on the Greater Flats 0 m from the spot at 1.5 m/s, with a de-orbit of 31.4 m/s (17 m/s of it a plane turn, the spot 6.3 km off the track), a braking burn from 1.2 km at 176 m/s, and a descent that used about 250 m/s. It left 357 m/s on the ground.
- **The orbit plane was not rehearsed.** The simulator's transfer window left a polar Minmus orbit (inclination 90.6); the live flight's cheapest window left a nearly equatorial one (7.4). That is the difference that closed the Greater Flats.
- The simulator shows no science values, so these had to be read in the live flight before each send.

## Anomalies in the live flight, and lessons learned

- **The rehearsed site was out of reach.** The cheapest transfer window gives an equatorial orbit at Minmus, and the Greater Flats lie at latitude -32.6, away from the track: the plane turn alone cost 56 m/s. The gate caught it before any fuel was spent on the descent. The lesson: rehearse the landing in the same transfer window as the live flight, or choose the site under the track.
- **A daylight landing is not a clear link.** `can_transmit` was false at touchdown: Kerbin was below the horizon at longitude 160. The view of Kerbin comes round with Minmus's rotation (about 11 hours); two warps of 3,100 and 7,100 seconds of Kerbin time brought it. Read `ksp_comms` before planning the sends, or choose a spot under Kerbin.
- **One rule was broken: the charge floor.** The program asks for at least 20 units of charge at the end. Margaret H did not read the charge cost of each send first. The Materials Study cost about 60 units and the Temperature Scan about 146 (149.3 to 3.4), far more than expected. Nothing failed: the probe sits at rest on the ground, in night, and recharges by its panels at sunrise (about 12,500 s of Kerbin time). The player reported the breach. The lesson: ask the tool what a send costs (the "needs about N units" reply) and send one reading per sunrise if the charge is short.
- **The situation flickered after each warp on the ground.** Right after a warp the readout showed "sub-orbital" for 1 to 3 seconds, then "landed" again. It paid no second Suborbit award: no funds, science or reputation changed.
- **Every warp stops 60 seconds before a shared alarm.** Each `ksp_execute_node` with warp therefore needs a short wait more. Alarms were set before each burn on the career server's shared clock.
- **[R4-391](https://github.com/mrchriswanderson/LunaMultiplayer/issues/10) did not recur.** In step 10b the flyby award was paid twice. Here the two first-time awards were each paid once, as the server's record shows.
- **Pictures:** one in the Vehicle Assembly Building with the panel hidden, and two on the ground (panel shown and hidden). The pad shot has no hidden twin.

**What comes next:** the probe stays on Minmus with 96 m/s left. A study for a third lander follows.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-17-minmus-lander-probe-2-landed.png" alt="Minmus Lander Probe 2 standing on its legs on the Midlands of Minmus">
  <figcaption>On the Midlands of Minmus, seconds after touchdown, with the antenna out.</figcaption>
</figure>
