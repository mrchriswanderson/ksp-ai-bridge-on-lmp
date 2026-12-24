---
layout: page
title: "Mission 13: the second uncrewed Mun lander proof (B3U12)"
permalink: /careers/01/mun-lander-proof-b3u12/
---

# Mission 13: the second uncrewed Mun lander proof (B3U12)

- **Flown:** yes, success: the whole profile flew (Mun landing on a 7.6 degree slope, lift-off, return and an aimed splashdown at sea) with every bar met, and the craft was recovered
- **Craft flown:** [B3U12, v1](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3u12/), the uncrewed twin of the crewed lander B3C6 (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Senior Flight Director Jack G, in a live flight; rolled out at Y1 D109 01:54 and recovered at Y1 D114 04:27
- **Before this:** [Mission 12: the uncrewed Mun lander proof (B3U4)](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof/), the first uncrewed proof, after which the lander was redesigned
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29); how they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). A Kerbin date is written Y1 D109 01:54: year 1, day 109, 01:54 on the Kerbin clock (a Kerbin day has 6 hours and a year 426 days). This flight took about 5 Kerbin days and 2 hours 30 minutes on the Kerbin clock, most of it warping and waiting on the shared clock. A Kerbin date in a flight log is the directing Flight Director's own clock. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs. Because the shared clock was moved forward and the craft was warped, MET runs far beyond the 637 seconds of the climb.

## Mission objective

Prove again, with no one aboard, the whole profile that the crewed Mun lander B3C6 will fly: climb to orbit, transfer to the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun), capture, land on a checked slope, lift off again to a low orbit, come home and land at sea under parachutes. The first proof, B3U4 (mission 12), flew the profile but dropped its descent stage at about 3 km, so it did not prove a landing on legs. B3U12 is the craft that followed the redesign, and the crewed lander flies only after this proof.

Jack G chose the landing spot at latitude 0.98, longitude -30.36, about 8.1 km off the orbit's ground track, where the terrain tool and the landing read a slope of 7.5 and 7.6 degrees. A slope between 5 and 8 degrees was wanted, steep enough to test the new legs.

(K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.) No contract was accepted for this flight, and no world first was awarded: B3U4 had already earned the Mun firsts, so the funds below are the roll-out, the recovery and other Flight Directors' contracts that were paid while the flight ran.

## The vehicle, and why it was chosen

**B3U12** (60 parts, 91.97 metric tons, K$37,816, paid at roll-out; lift-off [thrust-to-weight](https://wiki.kerbalspaceprogram.com/wiki/Thrust-to-weight_ratio) 1.74) is the crewed lander B3C6 (59 parts, 91.87 metric tons, K$37,401 at its own roll-out) with an OKTO probe core added so that it can fly with no one aboard. From the top:

| Part | Role |
| --- | --- |
| Launch Escape System on a decoupler | For the crewed twin; here a test of its limiter (set to 65 % at 200 m) and of its jettison at 30 km |
| OKTO probe core, command pod, 1.25 m heat shield and two [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) parachutes | Control, and the part that comes home |
| Pod stage: FL-T400 tank filled to 65 %, [LV-909 "Terrier"](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine) and two Z-100 batteries, on a TD-12 decoupler | The return engine; the batteries sit on this tank below the pod and are dropped with the stage before the entry |
| Descent stage: X200-16 tank at full fill with the Terrier straight under it, ten girders carrying five LT-1 landing legs, SC-9001 Science Jr., Mystery Goo and 2HOT thermometer | The landing, and the instruments that were to stay on the Mun |
| Transfer stage: FL-T400 tank and Terrier | Climb and transfer |
| Two X200-32 tanks with two RE-I5 "Skipper" engines, fins, and four BACC "Thumper" boosters on radial decouplers | The climb |

**Why this craft.** B3U4 ran its descent stage dry because the climb and the transfer had drained the tank under it. The redesign was worked out in the simulator, one step at a time, and the failures stay on the record:

- The first fix (B3U5) was a bigger descent tank and two boosters. It landed on its legs and lifted off, then fell over on a 6.5 degree slope in the simulator.
- B3U6 fell over as well. B3U7 put the five legs on girder outriggers, so the feet stand 4.8 m from the axis (against 2.2 m), and it stood on a 6.4 degree slope, but it tumbled in the climb at 83 s with its nose 42 degrees off the airflow.
- B3U8 added four fins on the second-stage tank and no longer tumbled, but the drag of the outriggers left too little energy and it crashed at 277 s. B3U9 added a third large tank and was too heavy for its single engine. B3U10 added four Thumper boosters and reached orbit.
- B3U11 filled the descent tank to 100 % so that the climb leaves it nearly full, and put a battery on the pod. In two runs from the pad it landed on slopes of 6.3 and 7.6 degrees, stood, lifted off, returned and splashed down.
- B3U12 is the build the server holds. The design called for a Brand Adapter 02 between the tank and the descent engine; it needs the Advanced Construction technology (90 science, with 85.3 held), so it is not researched, and the Terrier sits straight under the X200-16 tank instead. The batteries were moved from the pod to the pod-stage tank, so the long coast does not run the pod dry (in the simulator the pod's own 60 units of electric charge ran out at 6.5 km in a long entry) and the batteries leave before the entry heats the pod.

The probe core is the OKTO, as in mission 12: it was set to hibernate before every warp and the stability assist was left off in the coasts. By the build tool the stack tips over only on a slope steeper than 46.7 degrees full and 37.4 degrees empty (bar: 20), and its legs reach below the engine bell, so the first ground contact is a leg and not the engine.

## What it takes to build it

| | B3U12 |
| --- | --- |
| Total cost | K$37,816, paid at roll-out |
| Buildings | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 2 (limits 140 metric tons and 36 m) and [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) level 2 (255 parts), both bought for mission 12; nothing new bought for this flight; see [the buildings](/ksp-ai-bridge-on-lmp/careers/01/buildings/) |
| Also needed | No crew. No contract |

## Flight profile

Jack G alone, one live flight. After the roll-out, a flight plan (one `ksp_flight_plan`, four steps) handled the launch escape system; everything else was flown by the bridge's programs and single tool calls. Before the launch the pad check read the clock as in step with the other Flight Directors and the last clock jump 40 s old.

| Phase | What happened |
| --- | --- |
| Launch | `ksp_launch` uncrewed, with the ascent program to 80 km. Lift-off thrust-to-weight 1.74. Escape-system limiter set to 65 % at 200 m (flight time 5.2 s), read back as 65 |
| Climb | Nose off the airflow at most 9.6 degrees, no tumble. [Heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature): 64.0 % of the limit of the hottest part (from the percentage; the part's temperature was not recorded), under the 85 % bar. The four Thumpers burned out at 42 s and were dropped by the ascent program. Escape system jettisoned at 30 km (flight time 134 s) by the plan, and the ascent kept running |
| Orbit | 79.8 by 78.5 km, inclination 0.09 degrees, 4,038 m/s left (bar 3,177) |
| Wait | The craft stayed in this orbit while another Flight Director's satellite flew its own burns; the shared clock was moved forward six times in all (see the log) |
| Transfer | Node of 857.5 m/s (870.3 flown), then a warp to the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence). Planned Mun periapsis 20.1 km, 42.9 km on arrival (bar: at least 10) |
| Capture | 270.1 m/s into a Mun orbit of 42.9 by 42.8 km, inclination 2.19 degrees |
| Gate | 2,897 m/s left against a bar of 2,062 (1.15 times the 774 m/s landing need, the 677 m/s ascent and the 342 m/s return): passed |
| Landing | `ksp_land` at 0.98, -30.36: de-orbit burn of 49.1 m/s (26 m/s of it a plane change), braking from 38.3 km away at 565 m/s. Stopped 9 m from the aim at 3,886 m up, then descended, thrust limited to 86 % for the last part. Landed 1 m from the aim at 1.5 m/s down and 0 m/s sideways, on a 7.6 degree slope, first contact a leg. The descent used about 760 m/s. 2,088 m/s left |
| Stand | 60 s at rest with the stability assist off: pitch 81.7 degrees, speed 0, all 33 parts present (return engine, pod stage, pod and instruments intact) |
| Ascent | `ksp_control stage` released the descent stage (33 parts down to 11), then `ksp_ascent` to 15 km: 15.6 by 14.0 km, inclination 1.15 degrees, 975 m/s left |
| Return | `ksp_plan` return: node of 322.6 m/s (322.6 flown); the first window already landed in water. At Kerbin's sphere of influence the periapsis was 38.3 km; an aim burn of 2.57 m/s (2.56 flown) set the aim to 3.2 N, 21.0 W, predicted 2.90 N, 21.51 W, in water. 650 m/s left (22 % of the 2,888 m/s need) |
| Entry and splashdown | `ksp_land` without a de-orbit burn, one pass: the stack below the parachutes (both batteries and the pod stage) was dropped before the entry, entry at 2,980 m/s, parachutes out at 17.57 km and 343 m/s (2.3 g), fully open at 99 m/s and 994 m, 4.2 m/s on the open canopies. Splashed down at 2.83 N, 22.16 W at 4.0 m/s, peak 7.5 g |

## Flight log, command by command

MET is in seconds after lift-off. This flight ran 13 warps, one flight plan and no manual takeover.

| MET (s) | Command | What happened | When (Kerbin) |
| --- | --- | --- | --- |
| before 0 | Roll-out | B3U12 rolled out to the pad (K$37,816) | Y1 D109 01:54 |
| 0 | `ksp_launch`, program: ascent to 80 km | Stage 7 auto-staged; lift-off | Y1 D109 01:55 |
| 5.2 | Flight plan: `part_set` | Escape-system limiter set to 65 % at 200 m | Y1 D109 01:55 |
| 42 to 43 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The four Thumpers flamed out; stage 6 auto-staged and dropped them | Y1 D109 01:55 |
| 77 to 78 | Staging | The first Skipper flamed out; stage 5 auto-staged | Y1 D109 01:56 |
| 134 | Flight plan: `control` action group 1 | Escape system jettisoned at 30 km; the ascent kept running | Y1 D109 01:57 |
| 155 | Staging | The second Skipper flamed out; stage 4 auto-staged | Y1 D109 01:57 |
| 268 | Staging | A Terrier flamed out; stage 3 auto-staged and the next engine took over | Y1 D109 01:59 |
| 296 to 585 | Warps | 3 times (physics) twice, then 50 times: about 5 min of Kerbin time | Y1 D109 01:59 to Y1 D109 02:04 |
| 637 | Program ended | Ascent finished: 79.8 by 78.5 km, inclination 0.09 degrees | Y1 D109 02:05 |
| 5,854 | Shared clock | Moved forward 5,062 s to the newest time | Y1 D109 03:32 |
| 7,522 | Shared clock | Moved forward 1,470 s (the other Flight Director warped); then 313 s at MET 7,839 | Y1 D109 04:00 |
| 28,449 | Shared clock | Moved forward 20,587 s (the other Flight Director warped) | Y1 D110 03:49 |
| 33,989 | Shared clock | Moved forward 5,524 s (the other Flight Director warped) | Y1 D110 05:21 |
| 34,653 | Program: execute maneuver node | Transfer node of 857.5 m/s, 1,900 s ahead; no warp (the other Flight Director's flights held the shared warp) | Y1 D110 05:32 |
| 36,458 to 36,643 | Burn | Long burn of about 180 s. Done: 870.3 m/s given, 0.099 m/s residual. Orbit 11,390 by 79.5 km, inclination 0.09 degrees | Y1 D111 00:02 to Y1 D111 00:05 |
| 37,976 | Shared clock | Moved forward 1,332 s | Y1 D111 00:27 |
| 37,985 to 63,401 | Warp | 10,000 times, about 25,400 s (1 day 1 h 4 min) of Kerbin time | Y1 D111 00:28 to Y1 D112 01:31 |
| 63,401 | Situation | Enters the Mun's sphere of influence | Y1 D112 01:31 |
| 63,416 | Program: execute maneuver node | Capture node, 270 m/s retrograde, in 5,614 s | Y1 D112 01:31 |
| 63,430 to 68,932 | Warp | 1,000 times, 1 h 32 min of Kerbin time; stopped 60 s before the alarm "B3U12 burn" | Y1 D112 01:32 to Y1 D112 03:03 |
| 69,057 | Program ended | Capture done: 270.1 m/s, residual 0.018. Orbit 42.9 by 42.8 km, inclination 2.19 degrees | Y1 D112 03:05 |
| 69,071 | Program: `ksp_land` 0.98, -30.36 | Landing program started; de-orbit node of 49.1 m/s (prograde -23.3, normal 43.3) | Y1 D112 03:06 |
| 69,082 to 69,835 | Warp | 100 times, 13 min of Kerbin time | Y1 D112 03:06 to Y1 D112 03:18 |
| 69,920 | De-orbit burn done | 49.1 m/s given. Orbit 42.8 by 6.6 km, inclination 6.23 degrees | Y1 D112 03:20 |
| 69,922 to 70,912 | Warps | 100 times, then 50 times: 16 min of Kerbin time in all | Y1 D112 03:20 to Y1 D112 03:36 |
| 70,982 | Landing: braking burn | Started 38.3 km from the aim at 565 m/s | Y1 D112 03:38 |
| 71,136 | Landing | Stopped 9 m from the aim at 3,886 m up and descended | Y1 D112 03:40 |
| 71,192 | Landing | Thrust limited to 86 % for the final descent, restored after | Y1 D112 03:41 |
| 71,234 | Program ended | Landed at 0.9805, -30.3598, 4,057 m above sea level, 1 m from the aim, 1.5 m/s down, 0 sideways; first contact an LT-1 landing leg 2.9 m out; slope 7.6 degrees; 2,088 m/s left | Y1 D112 03:42 |
| 71,306 | `ksp_control stage` | Stage 2: the TD-12 above the descent stage fired and 22 parts (descent stage, legs and instruments) stayed on the Mun; parts 33 to 11, 8 t to 3.49 t; the return Terrier lit | Y1 D112 03:43 |
| 71,306 | Program: `ksp_ascent` to 15 km | Lift-off from the Mun | Y1 D112 03:43 |
| 71,331 to 71,433 | Warp | 10 times, 1 min 43 s of Kerbin time | Y1 D112 03:43 to Y1 D112 03:45 |
| 71,485 | Program ended | Orbit 15.6 by 14.0 km, inclination 1.15 degrees | Y1 D112 03:46 |
| 71,494 | Program: execute maneuver node | Return node, 322.6 m/s (prograde 320.2, normal -39.4), in 388 s | Y1 D112 03:46 |
| 71,876 to 71,893 | Burn | Return burn done: 322.6 m/s, residual 0.015. Leaves the Mun | Y1 D112 03:53 |
| 71,988 to 76,196 | Warp | 1,000 times, 1 h 10 min of Kerbin time | Y1 D112 03:54 to Y1 D112 05:05 |
| 76,635 | Situation | Enters Kerbin's sphere of influence | Y1 D112 05:12 |
| 76,669 to 77,248 | Program: execute maneuver node | Aim node of 2.57 m/s, in 575 s (no warp); done: 2.56 m/s given, residual 0.001. Orbit 12,882 by 37.8 km, inclination 7.24 degrees | Y1 D112 05:12 to Y1 D112 05:22 |
| 77,255 | Program: atmospheric landing | Landing program started | Y1 D112 05:22 |
| 77,257 to 116,527 | Warp | 10,000 times, 1 day 4 h 55 min of Kerbin time | Y1 D112 05:22 to Y1 D114 04:17 |
| 116,527 | Staging | The landing program dropped what is below the parachutes before the entry (stage 1: both batteries and the pod stage; 11 parts before) | Y1 D114 04:17 |
| 116,543 | Situation | Entered the atmosphere at 2,980 m/s | Y1 D114 04:17 |
| 116,617 | Entry heat peak | Heat shield at 62.6 % of its limit, at 38.6 km and 1.7 g (see below) | Y1 D114 04:18 |
| 116,741 | Parachutes | Out at 17,568 m and 343 m/s, 2.3 g | Y1 D114 04:20 |
| 116,844 | Parachutes | Fully deployed at 99 m/s, 994 m | Y1 D114 04:22 |
| 116,852 | Parachutes | Open: 4.2 m/s | Y1 D114 04:22 |
| 117,053 | Program ended | Splashed down at 2.827 N, 22.157 W, 4.0 m/s, peak 7.5 g; 5 parts jettisoned or lost on the way down | Y1 D114 04:25 |
| after the flight | Recovery | B3U12 recovered: K$1,684 and 5 science | Y1 D114 04:27 |

## Mission results

- **The profile:** every phase flew: orbit, transfer, capture, Mun landing 1 m from the aim, lift-off to a 15 km orbit, return, aimed splashdown at sea and recovery.
- **World firsts:** none. The landing and the return were paid to B3U4 in mission 12; see [the worlds and firsts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds).
- **Science:** 85.3 at the roll-out, 114.3 after the recovery: +5 at recovery and +24 from other Flight Directors' contracts (+9, +6 and +3 at Y1 D110 05:26, then +6 at Y1 D114 04:21).
- **Reputation:** 289.2 before, 319.1 after (+29.9), all of it from other Flight Directors' contracts (+9.1, +4.9 and +15.9); the flight earned none of its own.
- **Delta-v left:** 2,088 m/s after the landing, 975 m/s after the ascent, 650 m/s before the entry (22 % of the 2,888 m/s need; bar: at least 10 %).
- **Electric charge:** the pod and the OKTO read 50 and 10 units (full) at the stand; the pod held 33.7 of 60 units at splashdown, so control lasted to the end.
- **Heat at entry:** the hottest reading was the heat shield skin at 62.6 % of its 3,300 K limit: 2,066 K = 1,793 °C = 3,259 °F, a direct reading. The limit is 3,300 K = 3,027 °C = 5,480 °F. The ablator was 156.6 of 200 units at the end. The OKTO read 25.7 % of its limit later in the entry (from the percentage). No part that stayed with the craft passed 80 %, under the 85 % bar.
- **Heat in the climb:** 64.0 % of the limit of the hottest part, from the percentage only.
- **Not done:** no experiment was run, and the instruments (Science Jr., Goo, 2HOT) stayed on the Mun with the descent stage, so only the 5 science of the recovery came home.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered. The lines marked "other Flight Director" were paid to the shared program by the other Flight Director's contracts or changes while this flight ran; they are not earnings of this flight.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B3U12 out to the pad | -K$37,816 | Y1 D109 01:54 |
| Other Flight Director: contract "Position satellite in a specific orbit of Kerbin" accepted | +K$44,100 | Y1 D109 03:35 |
| Other Flight Director: contract "Position satellite in a specific orbit of The Mun" accepted | +K$55,566 | Y1 D109 03:35 |
| Other Flight Director: contract "Position satellite in a polar orbit of The Mun" completed | +K$94,048 | Y1 D110 05:26 |
| Other Flight Director: contract "Science data from space around The Mun" completed | +K$37,400 | Y1 D110 05:26 |
| Other Flight Director: Sat Probe 6 rolled out to the pad | -K$20,985 | Y1 D110 05:28 |
| Other Flight Director: contract "Position satellite in a specific orbit of Kerbin" completed | +K$124,307 | Y1 D114 04:21 |
| Recovery of B3U12 | +K$1,684 | Y1 D114 04:27 |
| **Net of this flight (roll-out and recovery)** | **-K$36,132** | |
| **Net of the other Flight Director's lines** | **+K$334,436** | |

Funds were K$1,195,054 before the roll-out, K$1,157,238 after it and K$1,493,358 after the recovery. The warps changed nothing by themselves: every change above arrived with a contract or the recovery.

## What we learned in the simulator

The same profile, step by step, was flown first in the simulator on the twin B3U13 (the same stack as B3U12) and on B3U11, the build before it. B3U11 flew two full runs from the pad: landings 1 m from the aim at 0.9 and 1.1 m/s on slopes of 6.3 and 7.6 degrees, both stood 60 s with 33 to 34 parts, both lifted off and splashed down 0.4 and 5 km from the aim at 4.1 and 4.0 m/s, with a peak of 7.3 and 7.4 g. B3U13 then checked the no-adapter layout: orbit 79.9 by 78.5 km, a landing 1 m from the aim at 1.5 m/s on a 7.6 degree slope with a leg as first contact, a stand of 60 s (pitch 81.9 degrees, 34 parts, return engine and pod stage intact) and a lift-off to 15.5 by 14.1 km. The live flight matched it.

The simulator also corrected an earlier habit. Entry tests that were started on a copy of the craft kept the escape system and its decoupler on the pod (1.1 metric tons more), so they skipped back out of the atmosphere and gave 15 g peaks. A real return drops the escape system at 30 km and enters in one pass: 7.3 to 7.5 g for the uncrewed craft, and for the crewed twin B3C6 a peak of 8.4 g and a crew g budget of 2,222 in the simulator (3.7 % of 60,000; bar 51,000). The crew's entry is a question for the crewed flight.

## Anomalies in the live flight, and lessons learned

- **The fix held.** The descent stage stayed attached all the way down, the landing was 1 m from the aim at 1.5 m/s on a steeper slope than B3U4's 2 degrees, the first contact was a leg and not the engine bell, and the craft stood for 60 s with all 33 parts. The stage was then released by one `ksp_control stage`, as designed: 22 parts stayed on the Mun and the return stage reached a 15.6 by 14.0 km orbit with 975 m/s left.
- **The craft was never near the Mun at the planned periapsis.** The planned periapsis was 20.1 km and the craft arrived at 42.9 km, so the capture orbit was 42.9 by 42.8 km instead of the 26 to 30 km of the simulator runs. The bar (at least 10 km) was met and the gate had 2,897 m/s against 2,062, so the landing took 760 m/s instead of about 745; the cause of the higher arrival was not read in the records.
- **The transfer burn gave more than planned.** The node was 857.5 m/s and the burn gave 870.3, because the long burn (about 180 s) also ends when the orbit reaches the planned energy; the 0.099 m/s residual shows the program stopped on its target.
- **The shared clock was moved forward six times,** by 5,062, 1,470, 313, 20,587, 5,524 and 1,332 s (34,288 s in all, 1 Kerbin day 3 h 31 min), mostly by the other Flight Director's warps while the craft waited in orbit. Each time the flight record said to re-read the craft, targets and plans; the transfer node, the capture and the later nodes were re-read and flown as planned. Waiting for the other Flight Director's flights to clear the warp is why the transfer was flown without a warp.
- **Alarms and warp turns worked for Jack G.** The shared clock named Jack G in each warp turn, the alarm "B3U12 burn" was set before every burn, and each warp stopped 60 s before an alarm.
- **Five booster pieces were destroyed** shortly after the Thumpers were dropped (51 to 71 m from the craft, 1.2 to 1.5 s after the staging); the flight data gave no cause. The climb was not affected: nose-off at most 9.6 degrees.
- **A steering note in the climb.** The flight data put the air's push 2.89 m ahead of the center of mass at Mach 0.76 (the craft is unstable there), against 2.65 m in the build estimate. The ascent held within 9.6 degrees, with no tumble.
- **A long descent lean.** The landing program noted the craft leans slowly at the final band's thrust (5.3 degrees per second squared), so it took the drift out over 6.1 s, not 2, and limited the thrust to 86 %. The touchdown was upright (0 degrees at first contact) and 7.9 degrees afterwards, on the 7.6 degree slope.
- **The aimed splashdown came down about 7 km west of the corrected prediction** (2.83 N, 22.16 W against 2.90 N, 21.51 W), the same chute drift as in earlier flights. Aim with that much slack.
- **The pod's electric charge held.** With the batteries on the pod-stage tank, the hibernating OKTO and no stability assist in the coasts, the pod finished with 33.7 of 60 units. The fix from the simulator worked.
- **The craft was recovered about 2 minutes of Kerbin time after the splashdown** and paid K$1,684 and 5 science, less than B3U4's recovery (K$2,211 and 30 science), because the instruments stayed on the Mun.
- No numbered issue was filed for this mission in the records read.

**What comes next:** the crewed twin B3C6 flies the same profile, after its abort tests and a rehearsal of the first walk on the Mun in the simulator.
