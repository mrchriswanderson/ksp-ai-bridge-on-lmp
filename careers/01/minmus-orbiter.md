---
layout: page
title: "Career 1, step 10b: the first Minmus orbiter"
permalink: /careers/01/minmus-orbiter/
---

# Step 10b: the first Minmus orbiter (Minmus Orbiter M3)

- **Flown:** 2026-12-23, success: in orbit of Minmus, two sets of science sent, three first-time awards (Flyby, Science and Orbit of Minmus), +89.9 science
- **Craft flown:** [Minmus Orbiter M3, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Minmus-Orbiter-M3-v1.craft) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Margaret H, in a live flight, 2026-12-23, 12:02 to 12:23 UTC (04:02 to 04:23 PST on 23 December); the flight itself: lift-off 12:03:50, 04:03:50 PST (Kerbin Year 1, Day 6, 03:28), capture 12:17:01, 04:17:01 PST (Kerbin Year 1, Day 13, 04:10)
- **Before this:** [Step 10: the first Mun orbiter](/ksp-ai-bridge-on-lmp/careers/01/mun-orbiter/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them. [Kerbin dates](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) are the Kerbin calendar, read from the mission clock in the flight record: "Y1 D6 03:28" means Year 1, Day 6, 03:28 (a Kerbin day has 6 hours and a year 426 days). A warp moves the Kerbin clock far faster than the Earth clock: this flight took about 14 minutes of Earth time and about 7 Kerbin days. A Kerbin date in a flight log is the flying player's own clock; elsewhere it is the newest time on the server. The two agree, except for the moments after another player's warp before this player has caught up.

## Mission objective

Put an uncrewed probe into a low [orbit](https://wiki.kerbalspaceprogram.com/wiki/Orbit) around [Minmus](https://wiki.kerbalspaceprogram.com/wiki/Minmus) (both ends of the orbit between 10 and 30 km) and send two sets of science home: one from high above Minmus on the way in, one from the low orbit. The orbiter stays at Minmus: it is not meant to come back.

Three first-time awards were in reach on the way: [Flyby](https://en.wikipedia.org/wiki/Flyby_%28spaceflight%29) (Minmus) at the entry to Minmus's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence), Science (Minmus) at the first send, and Orbit (Minmus) at the capture.

It needs no new research and no new [building](/ksp-ai-bridge-on-lmp/careers/01/buildings/): the [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) at level 1 is enough.

## The vehicle, and why

(K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

**[Minmus Orbiter M3](/ksp-ai-bridge-on-lmp/careers/01/crafts/minmus-orbiter-m3/)** (30 parts, 17.39 metric tons, K$15,520; 1,808 m/s of [delta-v](https://wiki.kerbalspaceprogram.com/wiki/Delta-v) left in the 80 km orbit), from the top:

| Part | Role |
| --- | --- |
| [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core and [Small Inline Reaction Wheel](https://wiki.kerbalspaceprogram.com/wiki/Small_Inline_Reaction_Wheel) | Control and pointing |
| 2 x [SC-9001 Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.), [2HOT thermometer](https://wiki.kerbalspaceprogram.com/wiki/2HOT_Thermometer), [Communotron 16](https://wiki.kerbalspaceprogram.com/wiki/Communotron_16) antenna | The science, and the radio to send it: one Science Jr. for each set |
| [FL-T400](https://wiki.kerbalspaceprogram.com/wiki/FL-T400_Fuel_Tank) tank and LV-909 "[Terrier](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine)" | The third stage |
| 6 x [Z-100](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) batteries, on the Terrier tank | 610 units of electric charge with the core's own 10: the radio is the hungry part |
| [TD-12](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) decoupler, 2 x FL-T400, LV-T45 [Swivel](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine) | The second stage |
| TD-12 decoupler, BACC [Thumper](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster) | The first stage |
| 10 AV-T1 [winglets](https://wiki.kerbalspaceprogram.com/wiki/AV-T1_Winglet) | Stability, as in steps [9](/ksp-ai-bridge-on-lmp/careers/01/mun-probe/) and [10](/ksp-ai-bridge-on-lmp/careers/01/mun-orbiter/) |

**Why this craft.** A Science Jr. can be read once: after a send it is "inoperable (needs a scientist to restore)". Two sets of readings, one high above Minmus and one in the low orbit, therefore need two Science Jr. The thermometer stays ready after a send, so one is enough. The radio is the limit: the first set (Materials Study, Goo and Temperature Scan) cost 267.6 units of charge in the simulator, and a second one did not fit in 410 units. So M3 drops the two [Mystery Goo](https://wiki.kerbalspaceprogram.com/wiki/Mystery_Goo%E2%84%A2_Containment_Unit) (the worst science per unit of charge) and uses their two part slots for two more batteries.

**The options we tried in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/)** (a separate save, with every part unlocked):

| Craft | Parts | Mass | Price | What it showed |
| --- | --- | --- | --- | --- |
| Minmus Orbiter M ([Mun Orbiter A](/ksp-ai-bridge-on-lmp/careers/01/crafts/mun-orbiter-a/) with a second Science Jr. and a second Goo, 4 batteries) | 30 | 17.48 t | K$16,960 | 1,551 m/s left after the ascent; one full set cost 267.6 charge and left 94 of 362: a second set does not fit |
| Minmus Orbiter M2 (M with the HG-5 relay antenna) | 31 | not read | not read | Rejected: the Communotron 16 reaches Minmus once it is extended, so the extra part is not worth its weight and price |
| Minmus Orbiter M3 (no Goo, 6 batteries) | 30 | 17.39 t | K$15,520 | Two sets of Materials Study and Temperature Scan, 4 items in all; 176 of 610 charge left after the practice run |

The Minmus trip needs about 1,100 m/s after the ascent (transfer about 920, a correction, the capture about 160 to 190), so 1,808 m/s leaves a large margin.

**A haul offer we left for another flight.** A contract offered a Stack Separator to carry through 14 to 20 km of altitude at 100 to 1,890 m/s. Our ascent passes that window on every flight, but it needs one free part slot, and M3 has all 30 used. A second offer (a [heat shield](https://wiki.kerbalspaceprogram.com/wiki/Heat_Shield_%281.25m%29) at 58 to 68 km and 1,840 to 2,290 m/s) fits neither an ascent nor a [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun) return. Neither was flown on this craft.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-10b-minmus-orbiter-m3-vab-side.png" alt="Minmus Orbiter M3 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Minmus Orbiter M3 in the Vehicle Assembly Building, side view.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-10b-minmus-orbiter-m3-vab-3q.png" alt="Minmus Orbiter M3 in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>The same craft, three-quarter view.</figcaption>
</figure>

Craft file: [Minmus-Orbiter-M3.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Minmus-Orbiter-M3.craft) (save it as `Minmus Orbiter M3.craft` in your save's `Ships/VAB` folder).

## What it takes to build it

| | Minmus Orbiter M3 |
| --- | --- |
| Total cost | K$15,520, paid at roll-out |
| Research | None new: the same parts as Mun Orbiter A (step 10) |
| Buildings | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) level 1 (30 parts); Launch Pad level 1 (17.39 metric tons of 18). [Mission Control](https://wiki.kerbalspaceprogram.com/wiki/Mission_Control) and [Tracking Station](https://wiki.kerbalspaceprogram.com/wiki/Tracking_Station) level 2 for the [maneuver nodes](https://wiki.kerbalspaceprogram.com/wiki/Maneuver_node) |
| Also needed | No crew. The antenna must be extended before the first send (`ksp_part_action` with `do=Extend`), and `ksp_comms` should say `can_transmit` is true |

## Flight profile

In the live flight, Margaret H alone. The craft was not in the server's craft library, because the simulator keeps its own saves: it was rebuilt in the server's Vehicle Assembly Building with `ksp_build`, from the part layout of the practice craft (about two minutes).

| Phase | What happened |
| --- | --- |
| Ascent | `ksp_ascent` to 80 km. Orbit 80.4 by 78.5 km, inclination 0.17, 1,808 m/s left |
| Transfer | `ksp_vessels` target Minmus, `ksp_plan` with `transfer` and a [periapsis](https://wiki.kerbalspaceprogram.com/wiki/Orbit) of 25 km: a node of 921.8 m/s (burned with warp: 922.2 given, residual 0.017) |
| First correction | `ksp_plan` with `correct`, `body=Minmus`, `periapsis_km=25` planned 0.019 m/s and was not flown |
| Warps | The probe core set to hibernate while warping. To the transfer node, then `ksp_warp` to the sphere of influence of Minmus (the first-time award Flyby), 38 h 29 min of Kerbin time in 14 s |
| Second correction | Inside the sphere of influence the periapsis read 22.1 km. `ksp_plan` with `correct` again: 0.35 m/s, flown. Periapsis 25 km, inclination 83.17 |
| Antenna | Extended with `ksp_part_action`; `ksp_comms` read first. The server's station reaches 158.1 Mm: signal 0.8 at 45.6 Mm. Charge about 594 of 610 |
| Send 1 (space high, Lowlands, about 2,007 to 2,040 km) | Science Jr. 1 and the 2HOT, with the value read before each send: Materials Study 21.9 and Temperature Scan 10 (worth 62.5 and 20 if recovered). Also the first-time award Science (Minmus) |
| Capture | `ksp_plan` with `circularize` at the periapsis: 169.8 m/s. Orbit **25.04 by 24.99 km**, inclination 83.17, 716 m/s left. The first-time award Orbit (Minmus) |
| Send 2 (space low, Poles) | Science Jr. 2 and the 2HOT: Materials Study 35 and Temperature Scan 16 (worth 100 and 32 if recovered). Charge 174 of 610 afterwards |

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. This flight ran programs and single calls, with no flight plan, and four warps (about 2,465 minutes of Kerbin time in about 1.3 minutes of real time).

| Flight time (s) | Command | What happened | When (UTC / PST / Kerbin) |
| --- | --- | --- | --- |
| 0 | Program: ascent to 80 km | Stage 2 auto-staged; lift-off | UTC 12:03:50<br>PST 23 Dec 04:03:50<br>Y1 D6 03:28 |
| 43 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The Thumper flamed out; stage 1 auto-staged | UTC 12:04:34<br>PST 23 Dec 04:04:34<br>Y1 D6 03:29 |
| 102 | Staging | The Swivel flamed out; stage 0 auto-staged | UTC 12:05:32<br>PST 23 Dec 04:05:32<br>Y1 D6 03:30 |
| 174 | Situation | Flying to [sub-orbital](https://en.wikipedia.org/wiki/Sub-orbital_spaceflight) | UTC 12:06:44<br>PST 23 Dec 04:06:44<br>Y1 D6 03:31 |
| 257 | Situation | Sub-orbital to orbit | UTC 12:08:08<br>PST 23 Dec 04:08:08<br>Y1 D6 03:33 |
| 260 | Program ended | Ascent finished: 80.4 by 78.5 km, inclination 0.17 degrees | UTC 12:08:11<br>PST 23 Dec 04:08:11<br>Y1 D6 03:33 |
| 267 | Program: execute maneuver node | Transfer burn, 921.8 m/s (prograde 921.8, radial 3.02), node in 978 s | UTC 12:08:17<br>PST 23 Dec 04:08:17<br>Y1 D6 03:33 |
| 275 to 292 | Warp | 100 times, 17 s real, 15 min of Kerbin time; cut 60 s before the shared alarm of the burn | UTC 12:08:25 to 12:08:42<br>PST 23 Dec 04:08:25 to 04:08:42<br>Y1 D6 03:33 to 03:48 |
| 1,264 | Program ended | Transfer burn done: 922.2 m/s given, residual 0.017. Orbit 48,604.8 by 78.9 km | UTC 12:10:32<br>PST 23 Dec 04:10:32<br>Y1 D6 03:49 |
| 1,269 to 139,573 | Warp | 10,000 times, 14 s real, 38 h 29 min of Kerbin time | UTC 12:10:37 to 12:10:51<br>PST 23 Dec 04:10:37 to 04:10:51<br>Y1 D6 03:49 to Y1 D13 00:19 |
| 144,628 | Situation | Enters the sphere of influence of Minmus. First-time award for the flyby of Minmus | UTC 12:10:55<br>PST 23 Dec 04:10:55<br>Y1 D13 01:39 |
| 144,635 | Program: execute maneuver node | Correction, 0.35 m/s (prograde 0.006, normal 0.075, radial 0.34), node in 597 s | UTC 12:11:01<br>PST 23 Dec 04:11:01<br>Y1 D13 01:39 |
| 144,641 to 145,158 | Warp | 100 times, 13 s real, 8 min 38 s of Kerbin time | UTC 12:11:07 to 12:11:20<br>PST 23 Dec 04:11:07 to 04:11:20<br>Y1 D13 01:39 to 01:48 |
| 145,235 | Program ended | Correction done: 0.35 m/s, residual 0.002. Minmus periapsis 25 km, inclination 83.17 degrees | UTC 12:12:36<br>PST 23 Dec 04:12:36<br>Y1 D13 01:49 |
| 145,251 | Science | Send 1: Materials Study +21.9. First-time award for science at Minmus | UTC 12:12:52<br>PST 23 Dec 04:12:52<br>Y1 D13 01:49 |
| 145,254 | Science | Send 1: Temperature Scan +10.0 | UTC 12:12:56<br>PST 23 Dec 04:12:56<br>Y1 D13 01:49 |
| 145,376 | Program: execute maneuver node | Capture burn, 169.8 m/s retrograde, node in 8,307 s | UTC 12:14:58<br>PST 23 Dec 04:14:58<br>Y1 D13 01:51 |
| 145,381 to 153,607 | Warp | 1,000 times, 35 s real, 2 h 17 min of Kerbin time | UTC 12:15:03 to 12:15:38<br>PST 23 Dec 04:15:03 to 04:15:38<br>Y1 D13 01:51 to 04:08 |
| 153,684 | Situation | Captured: in orbit of Minmus. First-time award for the orbit of Minmus | UTC 12:16:55<br>PST 23 Dec 04:16:55<br>Y1 D13 04:10 |
| 153,690 | Program ended | Capture done: 169.8 m/s, residual 0.02. Orbit 25 by 25 km, inclination 83.17 degrees | UTC 12:17:01<br>PST 23 Dec 04:17:01<br>Y1 D13 04:10 |
| 153,704 | Science | Send 2: Materials Study +35.0 | UTC 12:17:15<br>PST 23 Dec 04:17:15<br>Y1 D13 04:10 |
| 153,708 | Science | Send 2: Temperature Scan +16.0 | UTC 12:17:19<br>PST 23 Dec 04:17:19<br>Y1 D13 04:10 |

## Mission results

- **The orbit:** 25.04 by 24.99 km around Minmus, inclination 83.17, both ends inside the 10 to 30 km bar, with 716 m/s of delta-v left (the bar was 400).
- **Charge:** 174 of 610 units left at the end (the bar was 100).
- **Science:** 185 before, 274.9 after: +89.9. The four sends gave 82.9 (21.9, 10, 35 and 16). The rest, 7.0, came with the three first-time awards (the flyby award's 2 science was paid twice: see [R4-391](https://github.com/mrchriswanderson/LunaMultiplayer/issues/10) below).
- **Funds and reputation:** K$562,023 to K$646,263 (+K$84,240 after the K$15,520 for the craft); reputation 149.3 to 163.3 (+14).
- **World firsts:** Flyby (Minmus), Science (Minmus) and Orbit (Minmus).

After this flight, a re-send of the thermometer from the low orbit read a value of 0 (its recovered value was 16): a subject that has already been sent gives nothing more here, so it was not sent.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. The two players share one budget, so the total in the read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered (this orbiter stays at Minmus, so nothing comes back).

| What | Funds | When (UTC / PST / Kerbin) |
| --- | --- | --- |
| Rolling the craft out to the pad | -K$15,520 | UTC 12:03:43<br>PST 23 Dec 04:03:43<br>Y1 D6 03:28 |
| First-time award (flyby of Minmus), from Margaret H's client | +K$29,000 | UTC 12:10:55<br>PST 23 Dec 04:10:55<br>Y1 D13 01:39 |
| The same award a second time, from the server's own session (R4-391: paid twice) | +K$29,000 | UTC 12:10:55<br>PST 23 Dec 04:10:55<br>Y1 D13 01:39 |
| First-time award (science at Minmus) | +K$13,920 | UTC 12:12:52<br>PST 23 Dec 04:12:52<br>Y1 D13 01:49 |
| First-time award (orbit of Minmus) | +K$27,840 | UTC 12:16:55<br>PST 23 Dec 04:16:55<br>Y1 D13 04:10 |
| **Net for the step** | **+K$84,240** | |

Of the net, K$29,000 is the double payment. After the flight, at 12:21 UTC, 04:21 PST (Kerbin Year 1, Day 13, 04:14), Margaret H accepted two new contracts (advances of K$7,881 and K$1,800) and one contract paid K$20,228; they are not part of this flight.

## What we learned in the simulator

- **The antenna must be extended.** At first the practice craft could not transmit at Minmus: the radio read said "aerials not out". After `ksp_part_action` with `do=Extend` on the Communotron 16, the signal was 0.96 at 45 Mm and the reach 353.6 Mm. So the relay antenna of M2 is not needed.
- **Transmitting costs the same as at the Mun:** the three-instrument set cost 267.6 units of charge. Per unit of charge the thermometer pays best (12 per 48.9 at the Mun), then Materials Study (26.2 per 157.4), then Goo (9 per 61.2).
- **Two sets need two Science Jr.** After a send the Science Jr. and the Goo are inoperable; the 2HOT stays ready.
- **Read the correction again inside the sphere of influence.** In the practice run the periapsis went from 25 km after the burn to 36.1 km at the entry, which would have missed the low-orbit subject; a second correction inside the sphere of influence (1.25 m/s) put it back at 25.04 km.
- **The practice run of M3:** capture 159.6 m/s, orbit 25.09 by 25.04 km, 620 m/s left, 176 of 610 charge left after four items in two sends.
- The simulator shows no science values, so these had to be read in the live flight before each send.

## Anomalies in the live flight, and lessons learned

- **The craft was not in the server's craft library.** The simulator keeps separate saves, so M3 was rebuilt with `ksp_build` (11 calls to find the layout, about two minutes). A way to import a craft from another save would save that.
- **The periapsis moved again after the entry.** It read 22.1 km in the live flight (36.1 km in the simulator). The second `ksp_plan` with `correct` inside the sphere of influence, 0.35 m/s, is what pins it, as the practice run had shown.
- **Every warp stops 60 seconds before a shared alarm.** Each `ksp_execute_node` with warp therefore needs one more short wait.
- **The server's station reaches less than the simulator's.** 158.1 Mm against 353.6 Mm. It was still far more than the 45.6 Mm needed, with signal 0.8.
- **R4-391: the flyby award was paid twice.** The career server keeps a session of its own running, which holds the clock and the craft while no player is on. During the warp both that session and Margaret H's client saw the probe enter Minmus's sphere of influence, each reported the first-time award, and the server added both: K$29,000, 2 science and 4 reputation too many. The server's log shows the two lines in the same second. It is the only award of the career so far that was paid twice. The career's totals include it: the release is not patched during the run and the save is not edited. Medium, open for the next release, r5: an award must be credited once.
- **Pictures:** one picture at the pad and one in orbit; no map view and no set with the panel hidden.

**What comes next:** the four research nodes planned next cost 315 science in all; with 274.9 science, 40.1 were missing.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-10b-minmus-orbiter-orbit.png" alt="Minmus Orbiter M3 in orbit of Minmus, after the second send">
  <figcaption>In orbit of Minmus at 25 km, after the second send. The flight screen is shown, with the AI Bridge panel.</figcaption>
</figure>
