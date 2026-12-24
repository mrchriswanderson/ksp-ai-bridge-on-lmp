---
layout: page
title: "Career 1, step 10: the first Mun orbiter"
permalink: /careers/01/mun-orbiter/
---

# Step 10: the first Mun orbiter (Mun Orbiter A)

- **Flown:** 2026-12-23, success: in orbit of the Mun, contract completed
- **Craft flown:** [Mun Orbiter A, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Mun-Orbiter-A-v1.craft) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Margaret H, in a live flight, 2026-12-23, 10:43 to 10:57 UTC (02:43 to 02:57 PST on 23 December); on the Kerbin calendar, lift-off at Y1 D05 02:05 and the last read-out at Y1 D06 02:22
- **Before this:** [Step 9: the first Mun flyby](/ksp-ai-bridge-on-lmp/careers/01/mun-probe/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them. [Kerbin dates](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) are the Kerbin calendar, read from the mission clock in the flight record: "Y1 D05 02:05" means Year 1, Day 5, 02:05 (a Kerbin day has 6 hours and a year 426 days). A warp moves the Kerbin clock far faster than the Earth clock, so the two drift apart during a flight. A Kerbin date in a flight log is the flying player's own clock; elsewhere it is the newest time on the server. The two agree, except for the moments after another player's warp before this player has caught up. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

Put an uncrewed probe into a low [orbit](https://wiki.kerbalspaceprogram.com/wiki/Orbit) around the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun) (both ends of the orbit under 60 km) and send its science home. The contract is **Science data from space around the Mun** (advance K$19,125; K$70,550 in all with 3 science and 5.5 reputation), which appeared right after the [flyby](https://en.wikipedia.org/wiki/Flyby_%28spaceflight%29) of [step 9](/ksp-ai-bridge-on-lmp/careers/01/mun-probe/). (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.) The orbiter stays at the Mun: it is not meant to come back.

It needs no new research and no new [building](/ksp-ai-bridge-on-lmp/careers/01/buildings/): the [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) at level 1 is enough.

## The vehicle, and why

**[Mun Orbiter A](/ksp-ai-bridge-on-lmp/careers/01/crafts/mun-orbiter-a/)** (28 parts, 17.23 metric tons, K$14,360; [delta-v](https://wiki.kerbalspaceprogram.com/wiki/Delta-v) 5,962 m/s in vacuum: [Thumper](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster) 909, [Swivel](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine) 1,741, [Terrier](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine) 3,311; lift-off [thrust-to-weight](https://wiki.kerbalspaceprogram.com/wiki/Thrust-to-weight_ratio) 1.26), from the top:

| Part | Role |
| --- | --- |
| [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core and [Small Inline Reaction Wheel](https://wiki.kerbalspaceprogram.com/wiki/Small_Inline_Reaction_Wheel) | Control and pointing |
| [SC-9001 Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.), [2HOT thermometer](https://wiki.kerbalspaceprogram.com/wiki/2HOT_Thermometer), [Mystery Goo](https://wiki.kerbalspaceprogram.com/wiki/Mystery_Goo%E2%84%A2_Containment_Unit), [Communotron 16](https://wiki.kerbalspaceprogram.com/wiki/Communotron_16) antenna | The science, and the radio to send it |
| [FL-T400](https://wiki.kerbalspaceprogram.com/wiki/FL-T400_Fuel_Tank) tank and LV-909 "Terrier" | The third stage |
| 4 x [Z-100](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) batteries, on the Terrier tank | 410 units of electric charge: the radio is the hungry part |
| [TD-12](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) decoupler, 2 x FL-T400, LV-T45 Swivel | The second stage |
| TD-12 decoupler, BACC Thumper (limited to 85 %) | The first stage |
| 10 AV-T1 [winglets](https://wiki.kerbalspaceprogram.com/wiki/AV-T1_Winglet) | Stability, as in step 9 |

**Why this craft.** [Mun Probe 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/mun-probe-1/)'s ascent used about 4,010 m/s and left 1,139 m/s in orbit. This craft has about 1,950 m/s in orbit. A Mun orbit needs the transfer (857 m/s), a correction (about 25) and the capture (about 300): about 1,180 m/s, with about 770 m/s of margin. All the parts were already in hand.

**The option we rejected: a probe that comes home.** It would need about 1,770 m/s in orbit, about 630 m/s more than the Mun Probe 1 stack has, plus the shield, decoupler and parachutes (0.5 metric tons, 5 parts). That means Launch Pad level 2 (K$50,000) and probably the [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) level 2 (K$225,000), or the Fuel Systems research (90 science). It would return an estimated 100 to 130 science against about 40 to 45 for the orbiter. Not worth a building or a node.

**What an orbiter cannot do.** Science Jr., thermometer and Goo each read one subject for the whole low orbit ("in space near the Mun"), not one per region. A region-by-region survey needs a different instrument (the GRAVMAX, from the Advanced Science Tech node, not yet researched).

**A fix for every returning probe.** The first Mun probe ran out of electric charge 10 km above the ground. A test in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/) put two Z-100 batteries on the probe core: at entry, peak g 3.6, charge 193 of 210 at 157 m above the ground. The hottest part was the 1.25 m heat shield, at about 1,849 °C (3,360 °F, 2,122 K), 64.3 % of the part's limit (limit 3,027 °C / 5,480 °F), from the percentage. (Temperatures marked "from the percentage" are the logged percentage times the part's limit; the flight record keeps only the percentage, and the part is the one the flight's logs name as hottest.) Two batteries on the core are now standard for every returning probe.

**The simulator run** (the same craft, in a separate save with every part unlocked): orbit 81.3 by 78.6 km, a transfer burn of 861 m/s, a Mun orbit of 46.7 by 46.6 km after a 271 m/s capture, and the three experiments sent one at a time: Materials Study 157.4 units of charge, Goo 61.2, Temperature Scan 48.9, leaving 118 of 410. The margin on charge was thin (410 against 330 needed). The simulator shows no science values, so those had to be read in the live flight.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-10-mun-orbiter-a-vab-side.png" alt="Mun Orbiter A in the Vehicle Assembly Building, seen from the side">
  <figcaption>Mun Orbiter A in the Vehicle Assembly Building, side view.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-10-mun-orbiter-a-vab-3q.png" alt="Mun Orbiter A in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>The same craft, three-quarter view.</figcaption>
</figure>

Craft file: [Mun-Orbiter-A.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Mun-Orbiter-A.craft) (save it as `Mun Orbiter A.craft` in your save's `Ships/VAB` folder).

## What it takes to build it

| | Mun Orbiter A |
| --- | --- |
| Total cost | K$14,360, paid at roll-out |
| Research | 198 science: the same eight nodes as Mun Probe 1, including Advanced Rocketry (45; the Terrier) |
| Buildings | Vehicle Assembly Building level 1 (28 of 30 parts); Launch Pad level 1 (17.23 metric tons of 18). [Mission Control](https://wiki.kerbalspaceprogram.com/wiki/Mission_Control) and [Tracking Station](https://wiki.kerbalspaceprogram.com/wiki/Tracking_Station) level 2 for the transfer, the correction and the capture ([maneuver nodes](https://wiki.kerbalspaceprogram.com/wiki/Maneuver_node)) |
| Also needed | No crew. The contract "Science data from space around the Mun" accepted before launch |

## Flight profile

In the live flight, Margaret H alone, after Jack G's flight of the same hour was recovered.

| Phase | What happened |
| --- | --- |
| Ascent | `ksp_ascent` to 80 km. Orbit 81.3 by 78.6 km, inclination 3.51, 1,957 m/s left. [Heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature) peak: the hottest part, Science Jr., about 130 °C (266 °F, 403 K), 33.6 % of the part's limit (limit 927 °C / 1,700 °F), from the percentage |
| Transfer | `ksp_vessels` target the Mun, `ksp_plan` with `transfer` and a [periapsis](https://wiki.kerbalspaceprogram.com/wiki/Orbit) of 40 km: a node of 857.7 m/s (burned with warp), and a 14.1 m/s plane correction |
| Correction | After the burn, `ksp_plan` with `correct`, `body=Mun`, `periapsis_km=40` re-aimed it: 14.5 m/s. Mun periapsis 40.2 km, a polar pass. 1,083 m/s left |
| Warps | To 60 seconds before the node, then to the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence) (2,228.8 km from the Mun), with the probe core set to hibernate while warping. The announced end of the second warp was 700 seconds off |
| Capture | `ksp_plan` with `circularize` at the periapsis: 269.5 m/s. Orbit **40.4 by 40.3 km**, inclination 84.93 (polar), period 2,900 s, 812 m/s left. A first: orbit of the Mun |
| Science | Read before sending, in the Midlands: Materials Study 75 recovered / 26.2 if sent; Temperature Scan 24 / 12; Goo 30 / 9 |
| Sends | Charge 390.6 before; Materials Study first, then Goo, then Temperature Scan: 267.5 used, 123 left |

The contract completed at the Materials Study send: K$51,425 (the advance was paid earlier), 5.5 reputation, 3 science.

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. This flight ran programs and single calls, with no flight plan, and four warps (349 minutes of Kerbin time in about a minute of real time).

| MET (s) | Command | What happened | When (UTC / PST / Kerbin) |
| --- | --- | --- | --- |
| 0 | Program: ascent to 80 km | Stage 2 auto-staged; lift-off | UTC 10:44:09<br>PST 23 Dec 02:44:09<br>Y1 D05 02:05 |
| 50 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The Thumper flamed out; stage 1 auto-staged | UTC 10:45:00<br>PST 23 Dec 02:45:00<br>Y1 D05 02:06 |
| 112 | Coast | The craft turned 33 degrees off the airflow with the engine off, and was steered back with the Swivel at 20 % | UTC 10:46:03<br>PST 23 Dec 02:46:03<br>Y1 D05 02:07 |
| 165 | Situation | Flying to [sub-orbital](https://en.wikipedia.org/wiki/Sub-orbital_spaceflight) | UTC 10:46:56<br>PST 23 Dec 02:46:56<br>Y1 D05 02:08 |
| 198 | Staging | The Swivel flamed out; stage 0 auto-staged | UTC 10:47:28<br>PST 23 Dec 02:47:28<br>Y1 D05 02:08 |
| 258 | Situation | Sub-orbital to orbit | UTC 10:48:29<br>PST 23 Dec 02:48:29<br>Y1 D05 02:09 |
| 260 | Program ended | Ascent finished: 81.3 by 78.6 km, inclination 3.51 degrees | UTC 10:48:31<br>PST 23 Dec 02:48:31<br>Y1 D05 02:09 |
| 271 | Program: execute maneuver node | Two nodes: the transfer burn, 857.7 m/s prograde, and a plane correction of 14.1 m/s | UTC 10:48:41<br>PST 23 Dec 02:48:41<br>Y1 D05 02:10 |
| 275 to 287 | Warp | 50 times, 3 min 40 s of Kerbin time, stopped by the shared alarm | UTC 10:48:45 to 10:48:57<br>PST 23 Dec 02:48:45 to 02:48:57<br>Y1 D05 02:10 to 02:13 |
| 389 | Program ended | Transfer burn done: 859.9 m/s, residual 0.495. Orbit 11,498.2 by 80.7 km | UTC 10:50:39<br>PST 23 Dec 02:50:39<br>Y1 D05 02:15 |
| 399 to 405 | Warp | 1,000 times, 6 s real, 1 h 27 min of Kerbin time | UTC 10:50:50 to 10:50:56<br>PST 23 Dec 02:50:50 to 02:50:56<br>Y1 D05 02:15 to 03:42 |
| 409 | Program: execute maneuver node | Plane correction re-aimed after the burn: 14.5 m/s | UTC 10:50:59<br>PST 23 Dec 02:50:59<br>Y1 D05 03:51 |
| 471 | Program ended | Correction done. Orbit 11,486.1 by 84 km, inclination 2.59 degrees | UTC 10:52:02<br>PST 23 Dec 02:52:02<br>Y1 D05 03:52 |
| 475 to 485 | Warp | 1,000 times, 10 s real, 2 h 45 min of Kerbin time | UTC 10:52:05 to 10:52:15<br>PST 23 Dec 02:52:05 to 02:52:15<br>Y1 D05 03:52 to Y1 D06 00:38 |
| 486 | Situation | Enters the Mun's sphere of influence | UTC 10:52:16<br>PST 23 Dec 02:52:16<br>Y1 D06 00:45 |
| 493 | Program: execute maneuver node | Capture burn, 269.5 m/s retrograde, in 5,650 s | UTC 10:52:23<br>PST 23 Dec 02:52:23<br>Y1 D06 00:45 |
| 500 to 533 | Warp | 1,000 times, 33 s real, 1 h 32 min of Kerbin time; stopped by the shared alarm | UTC 10:52:30 to 10:53:03<br>PST 23 Dec 02:52:30 to 02:53:03<br>Y1 D06 00:45 to 02:18 |
| 609 | Situation | Captured: in orbit of the Mun. First-time award for the orbit of the Mun | UTC 10:54:19<br>PST 23 Dec 02:54:19<br>Y1 D06 02:19 |
| 618 | Program ended | Capture done: 270.6 m/s, residual 0.099. Orbit 40.4 by 40.3 km, inclination 84.93 degrees | UTC 10:54:29<br>PST 23 Dec 02:54:29<br>Y1 D06 02:19 |
| 637 | Contract | The first science sent home completes "Science data from space around the Mun" | UTC 10:54:47<br>PST 23 Dec 02:54:47<br>Y1 D06 02:19 |
| 679 to 716 | Science | Two more transmissions (the Goo and the thermometer scan) | UTC 10:55:29 to 10:56:07<br>PST 23 Dec 02:55:29 to 02:56:07<br>Y1 D06 02:20 to 02:21 |

## Mission results

- **The orbit:** 40.4 by 40.3 km around the Mun, both ends under 60 km, with 812 m/s of delta-v left.
- **Science:** 132.8 before, 185 after: +52.2 (47.2 sent, and 3 for the contract; 2.0 is not explained).
- **Funds and reputation:** K$499,998 to K$562,023; reputation 139.9 to 149.3.
- **World first:** the orbit of the Mun.

After the sends, the Science Jr. and the Goo are "inoperable (needs a scientist to restore)", and only the thermometer stays ready. A probe that does not return can therefore send one set of readings, and no more.

### Program funds, from the server's record

Every change of funds the server recorded for this step's flights, in order. The two players share one budget, so the total in the read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (UTC / PST / Kerbin) |
| --- | --- | --- |
| Rolling the craft out to the pad | -K$14,360 | UTC 10:44:03<br>PST 23 Dec 02:44:03<br>Y1 D05 02:05 |
| First-time award (orbit of the Mun) | +K$24,960 | UTC 10:54:19<br>PST 23 Dec 02:54:19<br>Y1 D06 02:19 |
| Contract reward (Science data from space around the Mun; its advance of K$19,125 was paid at 10:20:44, 02:20:44 PST, when the contract was accepted; Y1 D05 01:37) | +K$51,425 | UTC 10:54:47<br>PST 23 Dec 02:54:47<br>Y1 D06 02:19 |
| **Net for the step** | **+K$62,025** | |

## What we learned in the simulator

The simulator run and the battery test are described above. They showed that the charge margin was thin (410 against 330 needed) and that two batteries on the probe core are standard for every returning probe. The simulator shows no science values, so those were read in the live flight (below).

## Anomalies in the live flight, and lessons learned

- **Sending pays little.** A sent reading is worth 35 % (Materials Study), 50 % (Temperature Scan) or 30 % (Goo) of its recovered value. A probe that comes home pays two to three times more. The orbiter is meant to be a one-way, cheap contract.
- **Two warp end times were announced from estimates** (700 seconds off). We now use the tool's own end time.
- **The transfer made two nodes**, and the plane correction was fixed with `ksp_plan` `correct` after the burn.
- **2.0 science unexplained** in the totals.
- **Pictures:** only the pad and the orbiter, no map view and no set with the panel hidden.
- No new numbered issue came from this step.

**What comes next:** the Mun lander, and the 315 science for its four research nodes (Landing 90, General Construction 45, Heavy Rocketry 90, Fuel Systems 90); with 185 science, 130 are missing.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-10-mun-orbiter-pad.png" alt="Mun Orbiter A on the launch pad at night">
  <figcaption>Mun Orbiter A on the pad, at night.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-10-mun-orbiter-orbit.png" alt="Mun Orbiter A in orbit of the Mun, on the dark side">
  <figcaption>In orbit of the Mun at 40 km, on the night side.</figcaption>
</figure>
