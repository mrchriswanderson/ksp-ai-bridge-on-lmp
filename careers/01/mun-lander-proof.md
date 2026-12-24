---
layout: page
title: "Step 12: the uncrewed Mun lander proof (B3U4)"
permalink: /careers/01/mun-lander-proof/
---

# Step 12: the uncrewed Mun lander proof (B3U4)

- **Flown:** 2026-12-23, partly: the whole profile flew (Mun landing, return and splashdown) and the craft was recovered, but the descent stage ran dry and was dropped at about 3 km
- **Craft flown:** [B3U4, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/B3U4-v1.craft) (save it as `B3U4.craft` in your save's `Ships/VAB` folder), the uncrewed twin of the crewed lander B3C3 (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Jack G, in a live flight, 2026-12-23, 16:29 to 17:03 UTC (08:29 to 09:03 PST); on the Kerbin calendar, rolled out at Y1 D39 01:40 and recovered at Y1 D41 05:25
- **Before this:** [Step 10: the first Mun orbiter](/ksp-ai-bridge-on-lmp/careers/01/mun-orbiter/) and [Step 11: Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them. [Kerbin dates](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) are the Kerbin calendar, read from the Kerbin clock in the flight record: "Y1 D39 01:40" means Year 1, Day 39, 01:40 (a Kerbin day has 6 hours and a year 426 days). A warp moves the Kerbin clock far faster than the Earth clock, so the two drift apart during a flight: this flight took 33 minutes on the Earth clock and about 2 Kerbin days and 4 hours on the Kerbin clock. A Kerbin date in a flight log is the flying player's own clock. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

Prove, with no one aboard, the whole profile that a crewed Mun lander will fly: climb to orbit, transfer to the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun), capture, land on a checked flat spot, lift off again to a low orbit, come home and land at sea under parachutes. The crewed twin, B3C3, flies only after this proof. Jack G chose the flat spot at latitude -1.73, longitude 130.29, where the terrain tool reads a ground slope of 2 degrees.

(K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.) No contract was accepted: the contract "Explore the Mun" was no longer on offer, so the funds below come from the world firsts and from the recovery.

## The vehicle, and why

**B3U4** (36 parts, 53.83 metric tons, K$30,100, paid at roll-out; lift-off [thrust-to-weight](https://wiki.kerbalspaceprogram.com/wiki/Thrust-to-weight_ratio) 1.08 at 570 kN) is the crewed lander B3C3 with a probe core added so that it can fly with no one aboard. From the top:

| Part | Role |
| --- | --- |
| Launch Escape System on a decoupler | For the crewed twin; here only a test of its limiter (set to 65 % at 200 m) and of its jettison at 30 km |
| OKTO probe core, command pod, 1.25 m heat shield and two [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) parachutes | Control, and the part that comes home |
| Pod stage: FL-T400 tank and [LV-909 "Terrier"](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine), on a TD-12 decoupler | The return engine |
| Descent stage: FL-T400 tank and LV-909 "Terrier", five LT-1 landing legs, SC-9001 Science Jr., Mystery Goo and 2HOT thermometer | The landing, and the instruments that were to stay on the Mun |
| Transfer stage: FL-T400 tank and LV-909 "Terrier" | The transfer burn and, in the plan, the capture |
| Two RE-I5 "Skipper" stages, and four fins | The climb |

By the craft file the 36 parts are: the Mk1 Command Pod, the OKTO probe core, the Launch Escape System, the 1.25 m heat shield, two Mk2-R parachutes, one Z-100 battery, three FL-T400 tanks and three LV-909 "Terrier" engines (pod stage, descent stage and transfer stage), five TD-12 decouplers, five LT-1 landing legs, the Science Jr., the Mystery Goo and the 2HOT thermometer, and for the climb two Rockomax X200-32 tanks with two RE-I5 "Skipper" engines, a Rockomax adapter, one TD-25 decoupler and four Basic Fins.

**Why this craft.** B3U4 has the same stack as B3C3, so what it flies is what a crew would fly. A probe core in place of a pilot lets it fly uncrewed. The planned stage budget for the profile was a transfer of 855 m/s, a capture of 280, a landing of about 726, an ascent of about 675 and a return burn of about 333 (2,888 m/s after reaching low Kerbin orbit, with a 10 % margin as the bar).

**The probe core.** The design called for the RC-001S probe core. It is not researched on the career, so the OKTO flew in its place. The OKTO was not flown in the simulator before this flight; it caused no trouble in the climb, in the warps (about 2 units of electric charge per hour) or in the pointing.

## What it takes to build it

| | B3U4 |
| --- | --- |
| Total cost | K$30,100, paid at roll-out |
| Buildings | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 2 (K$50,000: limits 140 metric tons and 36 m) and [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) level 2 (K$225,000: 255 parts), both bought at the start of this flight; see [the buildings](/ksp-ai-bridge-on-lmp/careers/01/buildings/) |
| Also needed | No crew. No contract |

## Flight profile

Jack G alone, one live flight. After the roll-out, a flight plan (one `ksp_flight_plan`) handled the launch escape system; everything else was flown by the bridge's programs and single tool calls.

| Phase | What happened |
| --- | --- |
| Launch | `ksp_launch` uncrewed, with the ascent program to 80 km. Escape-system limiter set to 65 % at 200 m (flight time 13.9 s), read back as 65 |
| Climb | Nose off the airflow at most 6.5 degrees, no tumble. [Heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature): 69.0 % of the limit of the hottest part (the part was not recorded). Escape system jettisoned at 30 km (flight time 144.7 s) by the plan, and the ascent kept running |
| Orbit | 81.6 by 78.9 km, inclination 0.1 degrees, 3,533 m/s left (bar 3,177) |
| Transfer | Node of 855.2 m/s (859.6 flown), then a warp to the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence): 6 hours of Kerbin time in 3 seconds |
| Capture | 280.3 m/s into a Mun orbit of 15.7 by 15.7 km, inclination 2.16 degrees |
| Gate | 2,393 m/s left against a bar of 2,062: passed |
| Landing | `ksp_land` at -1.73, 130.29: de-orbit burn of 48.0 m/s, braking from 21.6 km away at 557 m/s. The landing stopped 7 m from the aim at about 3 km, then descended, thrust limited to 38.5 % for the last part. Landed 0 m from the aim at 0.5 m/s down and 0.1 m/s sideways, 1.3 degrees from upright, on a 2 degree slope. 1,640 m/s left |
| Ascent | `ksp_ascent` to 15 km: 15.6 by 14.0 km, inclination 1.73 degrees, 961 m/s left (679 m/s used) |
| Return | `ksp_plan` return: 312.2 m/s. The planner's prediction before the burn put the landing on dry land (the Highlands), so an aim burn of 6.41 m/s moved it to the sea. 643 m/s left (22 % of the 2,888 m/s need) |
| Entry and splashdown | Entry at 2,972 m/s. Parachutes out at 17.6 km and 358 m/s (2.3 g), fully open at 99 m/s and 998 m, 4.2 m/s on the open canopies. Splashed down at 0.40 N, 68.52 W at 3.5 m/s, peak 7.6 g |

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. This flight ran 13 warps, one flight plan and no player takeover.

| MET (s) | Command | What happened | When (UTC / PST / Kerbin) |
| --- | --- | --- | --- |
| -7 | Roll-out | B3U4 rolled out to the pad (K$30,100) | UTC 16:29:13<br>PST 23 Dec 08:29:13<br>Y1 D39 01:40 |
| 0 | `ksp_launch`, program: ascent to 80 km | Stage 6 auto-staged; lift-off | UTC 16:29:20<br>PST 23 Dec 08:29:20<br>Y1 D39 01:40 |
| 13.9 | Flight plan: `part_set` | Escape-system limiter set to 65 % | UTC 16:29:34<br>PST 23 Dec 08:29:34<br>Y1 D39 01:41 |
| 77 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The first Skipper flamed out; stage 5 auto-staged | UTC 16:30:37<br>PST 23 Dec 08:30:37<br>Y1 D39 01:42 |
| 144.7 | Flight plan: `control` action group 1 | Escape system jettisoned at 30 km; the ascent kept running | UTC 16:31:45<br>PST 23 Dec 08:31:45<br>Y1 D39 01:43 |
| 156 | Coast | The craft turned away from the airflow with the engine off (8 degrees at Mach 5) and was steered with the engine at 20 % | UTC 16:31:56<br>PST 23 Dec 08:31:56<br>Y1 D39 01:43 |
| 283 | Staging | The second Skipper flamed out; stage 4 auto-staged | UTC 16:33:16<br>PST 23 Dec 08:33:16<br>Y1 D39 01:45 |
| 356 | Program ended | Ascent finished: 81.6 by 78.9 km, inclination 0.1 degrees | UTC 16:34:29<br>PST 23 Dec 08:34:29<br>Y1 D39 01:46 |
| 363 | Program: execute maneuver node | Transfer node of 855.2 m/s, 801 s ahead | UTC 16:34:36<br>PST 23 Dec 08:34:36<br>Y1 D39 01:47 |
| 376 to 1,031 | Warp | 100 times, 15 s real, 11 min of Kerbin time; stopped 60 s before the shared alarm "B3U4 burn" | UTC 16:34:49 to 16:35:04<br>PST 23 Dec 08:34:49 to 08:35:04<br>Y1 D39 01:47 to 01:58 |
| 1,106 to 1,216 | Burn | Long burn of about 106 s. The Terrier ran dry at 1,146 s and stage 3 auto-staged. Done: 859.6 m/s given, 0.02 m/s residual. Orbit 11,418.5 by 79.1 km | UTC 16:36:18 to 16:38:09<br>PST 23 Dec 08:36:18 to 08:38:09<br>Y1 D39 01:59 to 02:01 |
| 1,222 to 1,225 | Warp | 10,000 times, 3 s real, 6 h 02 min of Kerbin time | UTC 16:38:14 to 16:38:17<br>PST 23 Dec 08:38:14 to 08:38:17<br>Y1 D39 02:01 to Y1 D40 02:03 |
| 28,074 | Situation | Enters the Mun's sphere of influence | UTC 16:38:18<br>PST 23 Dec 08:38:18<br>Y1 D40 03:28 |
| 28,080 | Program: execute maneuver node | Capture node, 280.2 m/s retrograde, in 5,569 s | UTC 16:38:23<br>PST 23 Dec 08:38:23<br>Y1 D40 03:29 |
| 28,088 to 33,560 | Warp | 1,000 times, 34 s real, 1 h 31 min of Kerbin time | UTC 16:38:32 to 16:39:06<br>PST 23 Dec 08:38:32 to 08:39:06<br>Y1 D40 03:29 to 05:00 |
| 33,666 | Program ended | Capture done: 280.3 m/s, residual 0.018. Orbit 15.7 by 15.7 km, inclination 2.16 degrees | UTC 16:40:53<br>PST 23 Dec 08:40:53<br>Y1 D40 05:02 |
| 33,676 | Program: `ksp_land` -1.73, 130.29 | Landing program started; de-orbit node of 48.1 m/s (mostly a plane change) | UTC 16:41:02<br>PST 23 Dec 08:41:02<br>Y1 D40 05:02 |
| 33,682 to 35,427 | Warp | 100 times, 27 s real, 29 min of Kerbin time | UTC 16:41:08 to 16:41:35<br>PST 23 Dec 08:41:08 to 08:41:35<br>Y1 D40 05:02 to 05:31 |
| 35,510 | De-orbit burn done | 48 m/s given. Orbit 15.7 by 6.2 km, inclination 6.56 degrees | UTC 16:42:58<br>PST 23 Dec 08:42:58<br>Y1 D40 05:32 |
| 35,512 to 36,414 | Warps | 50 times then 10 times, 34 s real in all, 14 min of Kerbin time | UTC 16:43:00 to 16:43:45<br>PST 23 Dec 08:43:00 to 08:43:45<br>Y1 D40 05:32 to 05:47 |
| 36,466 | Landing: braking burn | Started 21.6 km from the aim at 557 m/s | UTC 16:44:32<br>PST 23 Dec 08:44:32<br>Y1 D40 05:48 |
| 36,467 | World first | Suborbit (Mun): K$26,000, 2 science, 4 reputation | UTC 16:44:34<br>PST 23 Dec 08:44:34<br>Y1 D40 05:48 |
| 36,486 | Staging | The Terrier ran dry 20 s into the braking burn; the landing program fired the next stage, which released the descent stage (legs and instruments) | UTC 16:44:52<br>PST 23 Dec 08:44:52<br>Y1 D40 05:49 |
| 36,550 | Landing | Stopped 7 m from the aim and descended | UTC 16:45:57<br>PST 23 Dec 08:45:57<br>Y1 D40 05:50 |
| 36,639 | World first | Landing (Mun): K$31,200, 2 science, 5 reputation | UTC 16:47:25<br>PST 23 Dec 08:47:25<br>Y1 D40 05:51 |
| 36,644 | Program ended | Landed at -1.73, 130.2901, 3,660 m above sea level, 0 m from the aim; first ground contact was the return engine | UTC 16:47:31<br>PST 23 Dec 08:47:31<br>Y1 D40 05:51 |
| 36,656 | Program: `ksp_ascent` to 15 km | Lift-off from the Mun; one 10-times warp of 1 min 27 s | UTC 16:47:42<br>PST 23 Dec 08:47:42<br>Y1 D40 05:51 |
| 36,806 | Program ended | Orbit 15.6 by 14.0 km, inclination 1.73 degrees | UTC 16:48:50<br>PST 23 Dec 08:48:50<br>Y1 D40 05:54 |
| 36,813 | Program: execute maneuver node | Return node, 312.2 m/s, in 1,342 s | UTC 16:48:57<br>PST 23 Dec 08:48:57<br>Y1 D40 05:54 |
| 36,821 to 38,074 | Warp | 100 times, 21 s real, 21 min of Kerbin time | UTC 16:49:04 to 16:49:25<br>PST 23 Dec 08:49:04 to 08:49:25<br>Y1 D40 05:54 to Y1 D41 00:15 |
| 38,157 to 38,166 | Burn | Return burn done: 312.2 m/s, residual 0.019. Leaves the Mun | UTC 16:50:49 to 16:50:58<br>PST 23 Dec 08:50:49 to 08:50:58<br>Y1 D41 00:16 to 00:17 |
| 38,170 to 42,615 | Warp | 1,000 times, 5 s real, 1 h 14 min of Kerbin time | UTC 16:51:01 to 16:51:06<br>PST 23 Dec 08:51:01 to 08:51:06<br>Y1 D41 00:17 to 01:31 |
| 43,046 | Situation | Enters Kerbin's sphere of influence | UTC 16:51:07<br>PST 23 Dec 08:51:07<br>Y1 D41 01:38 |
| 43,073 | Program: execute maneuver node | Aim node of 6.41 m/s, to move the landing from land to sea | UTC 16:51:34<br>PST 23 Dec 08:51:34<br>Y1 D41 01:38 |
| 43,078 to 43,574 | Warp | 100 times, 12 s real, 8 min 17 s of Kerbin time | UTC 16:51:38 to 16:51:50<br>PST 23 Dec 08:51:38 to 08:51:50<br>Y1 D41 01:38 to 01:47 |
| 43,654 | Program ended | Aim burn done: 6.41 m/s. Orbit 11,938 by 41 km, inclination 1.02 degrees | UTC 16:53:10<br>PST 23 Dec 08:53:10<br>Y1 D41 01:48 |
| 43,659 | Program: atmospheric landing | Landing program started | UTC 16:53:15<br>PST 23 Dec 08:53:15<br>Y1 D41 01:48 |
| 43,661 to 55,433 | Warp | 1,000 times, 12 s real, 3 h 16 min of Kerbin time | UTC 16:53:17 to 16:53:29<br>PST 23 Dec 08:53:17 to 08:53:29<br>Y1 D41 01:48 to 05:05 |
| 55,962 | Staging | The landing program dropped what is below the parachutes before the entry (stage 1) | UTC 16:53:30<br>PST 23 Dec 08:53:30<br>Y1 D41 05:13 |
| 55,987 | Situation | Entered the atmosphere at 2,972 m/s | UTC 16:53:56<br>PST 23 Dec 08:53:56<br>Y1 D41 05:14 |
| 56,035 | Entry heat peak | Heat shield skin at 58.5 % of its limit (see below) | UTC about 16:54<br>PST about 08:54<br>Y1 D41 05:14 |
| 56,235 | Parachutes | Out at 17,582 m and 358 m/s, 2.3 g | UTC 16:56:00<br>PST 23 Dec 08:56:00<br>Y1 D41 05:18 |
| 56,337 | Parachutes | Fully deployed at 99 m/s, 998 m | UTC 16:57:42<br>PST 23 Dec 08:57:42<br>Y1 D41 05:19 |
| 56,544 | World firsts | Return from the surface (Mun): K$31,200, 2 science, 5 reputation; return from orbit (Mun): K$24,960, 2 science, 4 reputation | UTC 17:01:09<br>PST 23 Dec 09:01:09<br>Y1 D41 05:23 |
| 56,547 | Program ended | Splashed down at 0.402 N, 68.516 W, 3.5 m/s | UTC 17:01:12<br>PST 23 Dec 09:01:12<br>Y1 D41 05:23 |
| after the flight | Recovery | B3U4 recovered: K$2,211 and 30 science | UTC 17:02:54<br>PST 23 Dec 09:02:54<br>Y1 D41 05:25 |

## Mission results

- **The profile:** every phase flew: orbit, transfer, capture, Mun landing 0 m from the aim, lift-off to a 15 km orbit, return, aimed splashdown at sea and recovery.
- **Four world firsts:** Suborbit (Mun), Landing (Mun), Return from the surface (Mun) and Return from orbit (Mun). See [the worlds and firsts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds).
- **Science:** 69.8 before, 107.8 after: +8 from the four firsts and +30 at recovery.
- **Reputation:** 197.7 before, 215.6 after (+17.9) by the server's record: the four awards gave 3.99, 4.99, 4.98 and 3.99.
- **Delta-v left:** 643 m/s after the aim burn, 22 % of the 2,888 m/s need (bar: at least 10 %).
- **Electric charge:** 159.9 at lift-off, 112.5 at the return coast, 60.0 after the stack was dropped and 46.5 at splashdown (the pod stage's own 60 units).
- **Heat at entry:** the hottest reading was the heat shield skin at 58.5 % of its 3,300 K limit: 1,930 K = 1,657 °C = 3,014 °F, a direct reading. The limit is 3,300 K = 3,027 °C = 5,480 °F.
- **Not done:** the instruments (Science Jr., Goo, 2HOT) did not stay on the Mun with the craft, so no readings were taken there. See the lessons.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (UTC / PST / Kerbin) |
| --- | --- | --- |
| Launch Pad level 2 and Vehicle Assembly Building level 2 (K$50,000 and K$225,000), bought before the roll-out | -K$275,000 | 16:28:05 UTC<br>08:28:05 PST<br>Y1 D39 01:39 |
| Rolling B3U4 out to the pad | -K$30,100 | UTC 16:29:13<br>PST 23 Dec 08:29:13<br>Y1 D39 01:40 |
| First-time award (Suborbit, Mun) | +K$26,000 | UTC 16:44:34<br>PST 23 Dec 08:44:34<br>Y1 D40 05:48 |
| First-time award (Landing, Mun) | +K$31,200 | UTC 16:47:25<br>PST 23 Dec 08:47:25<br>Y1 D40 05:51 |
| First-time awards: Return from the surface (Mun), then Return from orbit (Mun) | +K$31,200 and +K$24,960 | UTC 17:01:09<br>PST 23 Dec 09:01:09<br>Y1 D41 05:23 |
| Recovery of B3U4 | +K$2,211 | UTC 17:02:54<br>PST 23 Dec 09:02:54<br>Y1 D41 05:25 |
| **Net for the flight, without the buildings** | **+K$85,471** | |
| **Net with the two buildings** | **-K$189,529** | |

Funds before the roll-out were K$559,658; after the recovery, K$645,129. The warps changed nothing: no payment arrived while time was warped.

## What we learned in the simulator

The same profile was flown first in the simulator with the twin B3U3 (an offline copy of the career, with the same stack and the RC-001S core). It landed 1 m from the chosen spot at 1.5 m/s, lifted off, returned and splashed down at 1.7 m/s, about 22 km west of the aimed point under the canopies; electric charge fell from 164.8 to 42.4 on the pod stage at 580 m above the sea. A separate set of simulator aborts on B3C3 (pad, 10 to 60 km, and two aborts during the Mun descent at 2.2 km and 236 m above the ground) all passed.

Two things the simulator did not show. The simulator runs of B3U3 and B3C3 had also released the descent stage on the way down, and nobody noticed until the live flight. And the OKTO core was never flown there.

## Anomalies in the live flight, and lessons learned

- **The descent stage ran dry and was dropped at about 3 km. The cause was the fuel split between the stages, not the software.** The transfer stage had about 375 m/s taken from it already by the end of the climb, leaving 278 m/s of its 653. The transfer burn then used 278 m/s from that stage and 577 m/s from the descent stage. The capture (280 m/s) and the de-orbit burn (48 m/s) came from the descent stage too: 905 m/s asked of a stage that held 884. The braking burn ended 20 seconds after it began. The landing program then did what its text says and fired the next stage, which carries the decoupler under the pod stage. The descent stage, with the five legs, the Science Jr., the Goo and the 2HOT, came off at about 3 km, and the pod stage landed on the bell of its own return engine, 0.5 m/s, 0 m from the aim. A crew would have been sitting on an engine bell, and the instruments did not stay on the Mun.
- **The proof counts only for what it flew.** B3U4 proved the route, the planning tools and the clocks. It did not prove a landing on legs, so it does not clear B3C3. The design is being reworked before any crew flies.
- **What the rework looks like so far.** In the simulator a re-fueled version (a larger descent tank, a fuller transfer stage, two extra boosters for the climb, 40 parts, 70.8 metric tons) landed on its legs with the descent stage still attached, lifted off by releasing it, and returned, with 785 m/s left. It then fell over on a 6.5 degree slope, so a wider and lower descent stage is the next design. No live flight of it has been made yet.
- **The probe core was a substitute.** The OKTO flew in place of the unresearched RC-001S, with no trouble, but the proof was for a craft that was not exactly the crewed one.
- **A steering note in the climb.** After the escape system left, the craft turned away from the airflow with the engine off (8 degrees at Mach 5) and held only under thrust, as in earlier flights of this stack. The flight data put the air's push 4.09 m ahead of the center of mass at Mach 0.8, against 2.52 m in the build estimate. The ascent stayed within 6.5 degrees.
- **The aim burn worked, with slack.** The corrected prediction put the splashdown at 0.43 N, 66.48 W; the craft came down at 0.40 N, 68.52 W, 22.6 km west of it, the same drift as in the simulator. Aim with that much slack.
- **A reputation entry that looked like a loss was not one.** At the last two awards the flight record shows +4 reputation and then an entry of -4 from the server at the same moment. The server's own record shows no loss: it credited 4.98 and then 3.99, and reputation stood at 215.6 afterwards. The -4 was the player's display catching up with the server's total between the two awards.
- **Warp turns and alarms work for Jack G.** The shared clock named Jack G in each warp turn and in the "B3U4 burn" alarms set before every burn and the de-orbit, and each warp stopped 60 seconds before an alarm.
- No numbered issue was filed for this step in the records read.

**What comes next:** a wider, lower descent stage, a simulator proof that it stands on a 6 to 8 degree slope, then a new uncrewed proof in a live flight, and only then the crewed lander.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-12-b3u4-editor.png" alt="B3U4 in the Vehicle Assembly Building: a tall stack with a launch escape tower on top, the lander stages in the middle and two large tanks below">
  <figcaption>B3U4 in the Vehicle Assembly Building just before roll-out, with the builder's part list and stage list showing. No picture was taken during the flight.</figcaption>
</figure>
