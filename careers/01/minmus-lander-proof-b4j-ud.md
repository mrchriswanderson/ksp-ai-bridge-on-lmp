---
layout: page
title: "Mission 16: the uncrewed proof of the three-seat lander (B4J-UD)"
permalink: /careers/01/minmus-lander-proof-b4j-ud/
---

# Mission 16: the uncrewed proof of the three-seat lander (B4J-UD)

- **Flown:** yes, success: the whole profile flew (orbit, transfer, correction, capture at Minmus, a landing 1 m from the aim in a Green Sandstone region, lift-off, return and an aimed splashdown at sea) with every bar met, and the craft was recovered
- **Craft flown:** [B4J-UD](/ksp-ai-bridge-on-lmp/careers/01/crafts/b4j-ud/), the uncrewed version of the three-seat lander B4J-D (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Senior Flight Director Jack G, in a live flight with no one aboard; rolled out at Y1 D143 04:50, lift-off at Y1 D143 04:51, splashed down at Y1 D166 02:55 and recovered at Y1 D166 02:56
- **Before this:** [Mission 15: the second crewed Mun landing (B3C6 again)](/ksp-ai-bridge-on-lmp/careers/01/second-crewed-mun-landing/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took 22 Kerbin days and 4 hours, from the roll-out to the recovery, almost all of it warping. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs. Because the clock was warped forward, MET runs far beyond the 277 seconds of the climb.

## Mission objective

Prove again, with no one aboard, the whole profile that the three-seat crewed lander B4J-D will fly to [Minmus](https://wiki.kerbalspaceprogram.com/wiki/Minmus): climb to orbit, transfer, capture, land in a lit region of Green Sandstone, lift off to a low orbit, come home and land at sea under parachutes. The crewed flight comes only after this proof.

The landing site was set by the standing rules for a site: a ground slope of at most 7 degrees, the Sun at least 20 degrees above the horizon at the arrival, a touchdown of at most 2 m/s and the craft standing for 60 seconds. Three regions were read at the arrival. Great Flats had the Sun only 14.2 degrees up, so it was turned down; Greater Flats was in darkness; the Lowlands of Minmus (latitude -16, longitude -166) had the Sun 73.6 degrees up and a predicted slope of 2.1 degrees, and were approved before the de-orbit burn.

(K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.) No contract was accepted for this flight. Four first-time awards for Minmus were paid on the way, and other Flight Directors' contracts were paid while the flight ran; the funds are listed below.

## The vehicle, and why it was chosen

**B4J-UD** (69 parts, 129.02 metric tons, K$52,155 paid at roll-out) is the crewed lander B4J-D (68 parts, 128.92 metric tons, K$51,705) with an OKTO probe core above the pod, so that it can fly with no one aboard. The craft file on the server was compared with the tested file part by part before the roll-out and matched line for line, once the numbers that the editor gives each part were set aside. From the top:

| Part | Role |
| --- | --- |
| OKTO probe core (uncrewed version only) | Control, in place of the crew |
| Mk1-3 command pod, 1.875 m heat shield, six Mk2-R radial parachutes in two rings | The part that comes home; the six chutes are the change from the first design |
| Launch escape system on a TD-12 decoupler, mounted upside down so that it leaves with the tower | For the crewed twin; here a test of its limiter (set to 65 % at 200 m) and its jettison at 30 km |
| Return stage: X200-8 tank filled to 32 % with an LV-909 "Terrier" | Lift-off from Minmus, the return burn and the trims |
| Descent stage: X200-16 tank with a Terrier, six girder arms carrying six LT-2 landing struts | The landing; it stays on Minmus |
| Upper stage: X200-32 tank with an RE-I5 "Skipper" and four fins | The last part of the climb; dropped in orbit |
| Rockomax Jumbo-64 tank with an RE-M3 "Mainsail" and six BACC "Thumper" boosters | The first stage of the climb |

By the build tool the stack tips over only on a slope steeper than 48.9 degrees full and 41.6 degrees empty (bar: 25), and the Mainsail's bell is the lowest part, so the climb stands on it on the pad. The stage table (vacuum delta-v, in m/s) for the six stages from the bottom is 1,432 for the Mainsail and boosters, 602 for the Mainsail alone, 1,563 for the Skipper, 1,775 for the descent Terrier (1,960 once read in orbit, because the upper stage runs short) and 602 for the return stage.

**Why this craft.** The first three-seat design, B4H, was turned down in the simulator: its descent stage had only 917 m/s in orbit, because the same tank also did the orbit insertion, against about 1,340 m/s needed after orbit. A run in the simulator with the descent stage refueled in Minmus orbit (marked as a test shortcut) then set the real need, and the bar became at least 1,650 m/s in the descent stage after orbit and at least 550 m/s in the return stage. B4J is the redesign on the larger launcher parts (Jumbo-64, Mainsail, Thumpers), with the lander unchanged from B4H. The bars it met in the simulator were: the descent stage 1,963 m/s in orbit (bar 1,650), the return stage 629 m/s (bar 550), the nose off the airflow at most 13.8 degrees in the climb (bar 15), the hottest part 40.4 % of its limit (bar 85 %), and a pad abort with a crew G budget of 2,777 (bar 51,000).

The chutes were the open question. With four Mk2-R parachutes the crewed craft was predicted to touch down at about 4.8 m/s, against 4.0 m/s flown by the uncrewed B4J-U in the simulator. The larger Mk25 and Mk16 parachutes do not mount on the side of a part (the build tool says so), so a second ring of two Mk2-R was added, six in all. A crewed entry trial in the simulator with six canopies gave a touchdown of 3.6 m/s (predicted 3.9), 2.6 g at the canopy opening and a peak of 9.0 g per frame. The six-chute pair B4J-D and B4J-UD was frozen then, and B4J and B4J-U (four chutes) were set aside.

## What it takes to build it

| | B4J-UD |
| --- | --- |
| Total cost | K$52,155, paid at roll-out |
| Buildings | None bought for this flight |
| Crew | None; the OKTO probe core flies it |
| Also needed | A roll-out check: the structure read "sound" (worst part 2.5 percent) and all 69 of 69 parts present, right after the launch call; a climb of the frozen design in the simulator first (nose-off 13.8 degrees, heat 43.4 %, descent stage 1,960 m/s in orbit) because two chutes were added after the last full climb |

## Flight profile

Jack G alone, one live flight. After the roll-out, one flight plan handled the launch escape system and a second set Minmus as the target; everything else was flown by the bridge's programs and single tool calls. The flight took no manual takeover and no hold.

| Phase | What happened |
| --- | --- |
| Pad | 69 of 69 parts present, structure "sound" (worst 2.5 percent), clocks in step. Escape-system limiter at 80 % on the pad, read back |
| Launch | `ksp_launch` uncrewed with the ascent program to 80 km, no warp. Escape-system limiter set to 65 % at 200 m (MET 4 s). Nose off the airflow at most 13.7 degrees (bar 15). [Heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature): 43.2 % of the limit of the hottest part on the climb (from the percentage; the part's temperature was not recorded). Escape system jettisoned at 30 km (MET 79 s). Peak dynamic pressure 45.8 kPa |
| Orbit | 81.3 by 78.3 km, inclination 0.1 degrees. The empty upper stage was dropped in orbit (parts 50 to 42, 23.75 to 18.19 metric tons). Descent stage 1,960 m/s, return stage 749 m/s, electric charge 359.8 of 360 |
| Transfer | The first window's node passed 2,432 km from the center of the Mun, 2 km outside its sphere of influence: not allowed. The next window passed 3,781 km clear. Node 921.5 m/s, flown about 948 m/s |
| Correction | 16.5 m/s, about 11 Kerbin hours after the transfer, to set the Minmus periapsis |
| Capture | Warp to the [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence) of Minmus, periapsis 27.7 km. 179.8 m/s into a Minmus orbit of 27.8 by 27.7 km, inclination 156.74 degrees |
| Gate | Descent stage 816 m/s against a bar of 341 (1.15 times the 297 m/s landing need), return stage 749 against 466: passed |
| Landing | `ksp_land` at latitude -16, longitude -166: de-orbit burn 49.7 m/s, braking from 5.2 km away at 179 m/s, stopped 14 m from the aim at 3,622 m up, then descended with the thrust limited to 35 % for the last part. Landed 1 m from the aim at 1.5 m/s down and 0 sideways, first contact an LT-2 landing strut, 2.3 degree ground slope. The descent used about 259 m/s (estimate 247). Left: 507 m/s in the descent stage and 749 m/s in the return stage. No radio signal there, and the programs flew on partial control |
| Stand | At rest on Minmus for more than 55 s, pitch 86.8 degrees, 42 parts, no part lost; electric charge 211 of 360 |
| Lift-off | `ksp_control stage` released the descent stage (parts 42 to 16, 11.84 to 6.43 metric tons), then `ksp_ascent` to 15 km: 15.2 by 14.3 km, inclination 16 degrees |
| Return | `ksp_plan` return node of 197.9 m/s (flown 197.9), 329 m/s left. A far-out trim of 0.41 m/s, then a close-in trim of 6.5 m/s about 3,000 s before the air, predicting a splashdown at latitude 23.4, longitude 10.7, on water |
| Entry and splashdown | `ksp_land` without a de-orbit burn, one pass: stages below the parachutes dropped before the entry, entry at 3,209 m/s, six parachutes out at 17,570 m and 493 m/s (2.6 g), fully deployed at 99 m/s and 994 m, 3.6 m/s on the open canopies. Splashed down at latitude 19.852, longitude 10.448 at 3.5 m/s (bar 5), peak 8 g per frame |

## Flight log, command by command

MET is in seconds after lift-off of B4J-UD. The flight record shows 17 warps by Jack G, two flight plans, no hold and no manual takeover. Every burn had a shared alarm set before it, and each warp stopped 60 s before an alarm. Long warps are given as Kerbin time.

| MET (s) | Command | What happened | When (Kerbin) |
| --- | --- | --- | --- |
| before | Build and file check | B4J-UD on the server compared with the tested design: equal line for line, 69 parts. A climb of the frozen design in the simulator first | before the roll-out at Y1 D143 04:50 |
| before | `ksp_launch`, roll-out | B4J-UD rolled out to the pad (K$52,155). Roll-out check: structure "sound", worst 2.5 percent, 69 of 69 parts, clocks in step. Limiter read back at 80 % | Y1 D143 04:50 |
| 0 | Program: ascent to 80 km | Stage 6 auto-staged; lift-off | Y1 D143 04:51 |
| 4 | Flight plan: `part_set` | Escape-system limiter set to 65 % at 200 m | Y1 D143 04:51 |
| 42 to 43 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The six Thumpers flamed out; stage 5 auto-staged and dropped them | Y1 D143 04:51 |
| 65 to 66 | Staging | The Mainsail flamed out; stage 4 auto-staged | Y1 D143 04:52 |
| 79 | Flight plan: `control` action group 1 | Escape system jettisoned at 30 km; the ascent kept running | Y1 D143 04:52 |
| 277 | Program ended | Ascent finished: 81.3 by 78.3 km, inclination 0.1 degrees | Y1 D143 04:55 |
| 279 | `ksp_control stage` | Upper stage dropped in orbit (parts 50 to 42, 23.75 to 18.19 metric tons); descent stage 1,960 m/s, return stage 749 | Y1 D143 04:55 |
| 279 | Flight plan: `set_target` | Minmus set as the target | Y1 D143 04:55 |
| 431 to 4,923 | Warp | 1,000 times on rails, 1 h 14 min of Kerbin time | Y1 D143 04:58 to Y1 D144 00:13 |
| 5,442 | Program: execute maneuver node | Transfer node, 921.5 m/s, in 115 s, from the window that passes the Mun 3,781 km clear | Y1 D144 00:22 |
| 5,709 | Program ended | Long burn (about 264 s) ended on the planned orbit's energy: 921.5 m/s planned, about 948 given, residual 1.96 m/s. Orbit 50,435 by 78.5 km, inclination 0.1 degrees | Y1 D144 00:26 |
| 5,787 to 45,735 | Warp | 10,000 times, 1 day 5 h 6 min of Kerbin time | Y1 D144 00:27 to Y1 D145 05:33 |
| 47,284 to 47,351 | Program: execute maneuver node | Correction, 16.5 m/s; done: 16.5 m/s given, residual 0.02. Orbit 51,031 by 131.7 km | Y1 D146 00:00 |
| 47,420 to 66,968 | Warp | 1,000 times, 5 h 25 min of Kerbin time | Y1 D146 00:01 to Y1 D146 05:27 |
| 67,122 to 67,436 | Shared clock | Another Flight Director's burn alarm was 299 s ahead, so this flight waited without a warp until it had passed. That Flight Director's contract "Position Sat Probe 1 in an adjusted orbit of Kerbin" paid +K$16,400 | Y1 D146 05:29 to Y1 D146 05:35 |
| 67,600 to 298,304 | Warp | 10,000 times, 10 days 4 h 9 min of Kerbin time | Y1 D146 05:37 to Y1 D157 03:47 |
| 303,464 | Situation | Enters Minmus's sphere of influence; periapsis 27.7 km | Y1 D157 05:08 |
| 303,544 to 311,436 | Warp | 1,000 times, 2 h 12 min of Kerbin time | Y1 D157 05:10 to Y1 D158 01:22 |
| 311,972 | Program: execute maneuver node | Capture node, 179.8 m/s retrograde, in 118 s | Y1 D158 01:30 |
| 312,114 | Program ended | Capture burn (46 s) done: 179.8 m/s given, residual 0.019. Orbit 27.8 by 27.7 km, inclination 156.74 degrees. Gate passed: descent stage 816 m/s, return stage 749 | Y1 D158 01:32 to Y1 D158 01:33 |
| 312,129 | Program: `ksp_land` -16, -166 | Landing program started: de-orbit node of 49.7 m/s planned (prograde -19.1, normal 45.9); landing under way. The shared clock held the warps for the landing until the touchdown | Y1 D158 01:33 |
| 312,137 to 314,785 | Warp | 1,000 times, 44 min of Kerbin time, cut 60 s before the alarm "B4J-UD burn" | Y1 D158 01:33 to Y1 D158 02:17 |
| 314,873 | De-orbit burn done | 49.7 m/s given, residual 0.05; orbit 27.8 by 5.3 km | Y1 D158 02:19 |
| 314,875 to 316,122 | Warps | 100 times, then 50 times: 20 min of Kerbin time in all | Y1 D158 02:19 to Y1 D158 02:40 |
| 316,204 | Landing: braking burn | Started 5.2 km from the aim at 179 m/s | Y1 D158 02:41 |
| 316,283 | Landing | Stopped 14 m from the aim, 3,622 m up, descending | Y1 D158 02:42 |
| 316,392 | Landing | Thrust limited to 35 % for the final descent (a thrust-to-weight of 4 instead of 11.6), restored after | Y1 D158 02:44 |
| 316,454 | Program ended | Landed at latitude -15.9996, longitude -165.9996, 2,841 m above sea level, 1 m from the aim, 1.5 m/s down, 0 sideways, 0 degrees from upright (3.1 at rest); first contact an LT-2 landing strut 3.5 m out; slope 2.3 degrees; 1,256 m/s left; the descent used about 259 m/s | Y1 D158 02:45 |
| 316,455 to 316,575 | Stand | At rest for more than 55 s, pitch 86.8 degrees, 42 parts, no part lost | Y1 D158 02:45 to Y1 D158 02:47 |
| 316,575 | `ksp_control stage` | Descent stage released: 26 parts came off; parts 42 to 16, 11.84 to 6.43 metric tons; the return Terrier lit | Y1 D158 02:47 |
| 316,577 | Program: `ksp_ascent` to 15 km | Lift-off from Minmus | Y1 D158 02:47 |
| 316,869 | Program ended | Orbit 15.2 by 14.3 km, inclination 16 degrees | Y1 D158 02:52 |
| 316,940 to 321,333 | Warp | 1,000 times, 1 h 13 min of Kerbin time | Y1 D158 02:53 to Y1 D158 04:06 |
| 321,851 | Program: execute maneuver node | Return node, 197.9 m/s (prograde 185.5, normal 69), in 115 s | Y1 D158 04:15 |
| 321,982 | Program ended | Return burn (26 s) done: 197.9 m/s given, residual 0.017. Leaves Minmus; 329 m/s left | Y1 D158 04:17 |
| 322,042 to 329,588 | Warp | 1,000 times, 2 h 6 min of Kerbin time | Y1 D158 04:18 to Y1 D159 00:24 |
| 330,030 | Situation | Leaves Minmus's sphere of influence and enters Kerbin's. First-time award for the first escape from Minmus: +K$20,880, +1 science, +2.72 reputation | Y1 D159 00:31 |
| 330,108 to 330,686 | Program: execute maneuver node | Far-out trim, 0.41 m/s; a 100 times warp of 8 min before it; periapsis 40.2 km | Y1 D159 00:42 |
| 330,693 to 481,003 | Warp | 10,000 times, 6 days 5 h 47 min of Kerbin time | Y1 D159 00:43 to Y1 D166 00:30 |
| 486,258 to 486,839 | Program: execute maneuver node | Close-in trim, 6.5 m/s, about 3,000 s before the air; after a 100 times warp of 8 min; periapsis 40.3 km; predicted splashdown at latitude 23.4, longitude 10.7, on water | Y1 D166 02:05 |
| 486,846 | Program: atmospheric landing | `ksp_land` with the de-orbit left out: landing program started | Y1 D166 02:05 |
| 486,849 to 489,218 | Warp | 100 times, 40 min of Kerbin time | Y1 D166 02:05 to Y1 D166 02:45 |
| 489,270 | Staging | The landing program dropped what is below the parachutes, stage 1 (16 parts), before the entry | Y1 D166 02:45 |
| 489,296 | Entry | Entered the atmosphere at 3,209 m/s, one pass; 3 times physics warp through the entry | Y1 D166 02:46 |
| 489,542 | Parachutes | All six out at 17,570 m and 493 m/s (2.6 g) | Y1 D166 02:50 |
| 489,643 | Parachutes | Fully deployed at 99 m/s, 994 m (1.1 g) | Y1 D166 02:51 |
| 489,651 | Parachutes | Open: 3.6 m/s | Y1 D166 02:51 |
| 489,890 | Program ended | Splashed down at latitude 19.852, longitude 10.448, 3.5 m/s; peak 8 g. Three more first-time awards, for the first return to Kerbin from a fly-by, from an orbit and from the surface of Minmus: +K$34,800, +K$29,000 and +K$27,840 | Y1 D166 02:55 |
| after the flight | Recovery | B4J-UD recovered: +K$4,090 and +37.5 science | Y1 D166 02:56 |

## Mission results

- **The profile:** every phase flew: orbit, transfer, correction, capture, a landing 1 m from the aim at 1.5 m/s on a 2.3 degree slope in a Green Sandstone region, lift-off to a 15 km orbit, return, an aimed one-pass entry, splashdown at sea and recovery. All bars were met: the touchdown at most 2 m/s (1.5), the slope at most 7 degrees (2.3), the Sun at least 20 degrees up (73.6), the splashdown at most 5 m/s (3.5), the climb's nose off the airflow at most 15 degrees (13.7) and heat at most 85 % (43.2 %).
- **First-time awards:** four, all for Minmus. For the first escape from Minmus: +K$20,880, +1 science and +2.72 reputation at Y1 D159 00:31. Then, for the first return to Kerbin from a fly-by, from an orbit and from the surface of Minmus (the server's lines do not say which amount belongs to which): +K$34,800, +2 science and +4.51 reputation, +K$29,000, +2 and +3.59, and +K$27,840, +2 and +3.57 at Y1 D166 02:55. In all +K$112,520, +7 science and +14.39 reputation. The landing itself earned no award: the first landing on Minmus was done at [Mission 17](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-probe/) (see also [Mission 18](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-probes-4-5/) and [the worlds and firsts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds)).
- **Science:** 50.8 at lift-off, 162 after the recovery: +37.5 at recovery, +7 from the awards, and +66.8 from other Flight Directors' contracts and readings (+43.8, +3 and +20).
- **Reputation:** 406.7 at lift-off, 428.8 after the recovery: +14.39 from the awards and +7.7 from other Flight Directors' contracts (+5.9 and +1.8).
- **Delta-v left:** 1,256 m/s after the landing (507 in the descent stage, 749 in the return stage); 329 m/s after the return burn.
- **Heat at entry:** about 70 % of the limit of the hottest part, from the percentage only; the heat shield's ablator was 343.7 of 500 at the end.
- **G at entry:** peak 8 g per frame (7.98), the highest of the flight.
- **Electric charge:** 359.8 of 360 in orbit, 258.7 after the capture, 211 on the surface, 157 before the entry and 139 at splashdown, so control lasted to the end.
- **Warps:** 17 warps moved the shared clock forward by 486,134 s in all on the server's record, about 22.5 Kerbin days; the rest (about 3,800 s) is the climb, the burns and the landings.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered. The lines marked "other Flight Director" were paid to the shared program by the other Flight Director's contracts while this flight ran; they are not earnings of this flight.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B4J-UD out to the pad | -K$52,155 | Y1 D143 04:50 |
| Other Flight Director: contract "Science data from surface of Minmus" completed | +K$66,413 | Y1 D144 00:22 |
| Other Flight Director: contract "Position Sat Probe 1 in an adjusted orbit of Kerbin" completed | +K$16,400 | Y1 D146 05:35 |
| First-time award: first escape from Minmus | +K$20,880 | Y1 D159 00:31 |
| First-time award: first return from Minmus (fly-by, orbit or surface) | +K$34,800 | Y1 D166 02:55 |
| First-time award: first return from Minmus (fly-by, orbit or surface) | +K$29,000 | Y1 D166 02:55 |
| First-time award: first return from Minmus (fly-by, orbit or surface) | +K$27,840 | Y1 D166 02:55 |
| Recovery of B4J-UD | +K$4,090 | Y1 D166 02:56 |
| **Net of this flight (roll-out, awards and recovery)** | **+K$64,455** | |
| **Net of the other Flight Director's lines** | **+K$82,813** | |

Funds were K$1,838,412 at lift-off, after the roll-out, and K$2,037,835 after the recovery. The warps, the capture and the landing changed nothing by themselves: every change above arrived with a contract, an award or the recovery.

## What we learned in the simulator

The same profile was flown first in the simulator on B4J-U, the four-chute uncrewed twin, and the crewed twin was flown there for its abort set and a chute trial.

| Phase | In the simulator (B4J-U) | Live (B4J-UD) |
| --- | --- | --- |
| Orbit | 81.3 by 78.3 km | 81.3 by 78.3 km |
| Transfer burn | 947.5 m/s flown | about 948 m/s flown |
| Capture | 164.6 m/s | 179.8 m/s |
| Landing | 1 m from the aim at 1.5 m/s | 1 m from the aim at 1.5 m/s |
| Descent used | 273 m/s | 259 m/s |
| Lift-off orbit | 15.2 by 14.3 km | 15.2 by 14.3 km |
| Return burn | 167.0 m/s | 197.9 m/s |
| Parachutes out | 17.6 km, 491 m/s (2.5 g) | 17.6 km, 493 m/s (2.6 g) |
| Touchdown | 4.0 m/s, peak 8.42 g | 3.5 m/s, peak 7.98 g |

The simulator flew a different Minmus site (Great Flats) and a different encounter, so the capture and return burns differ by the geometry, not by the craft. The live flight matched it where the craft decides: the orbit, the landing, the lift-off orbit and the entry.

- **The crewed twin's aborts.** B4J-D was flown by a second pilot in the simulator with a level 0 crew of three. Three pad aborts with the escape system at 80 % thrust gave crew G budgets of 2,309, 2,302 and 2,224; climb aborts at 1 km, 3 km and 5 km gave 1,127, 2,030 and 2,385, and an abort at 30 km gave 2,424; an abort with no escape system at 35 km gave 3,280. The worst was 5.5 % of the 51,000 bar.
- **The chute trial.** The crewed entry with six canopies touched down at 3.6 m/s in the simulator (see the vehicle section), 1.2 m/s softer than the estimate for four.
- **The aim for the entry.** Entries in the simulator and in earlier live flights landed about 5 degrees of longitude west of the prediction at an entry speed near 3,000 m/s, so this flight aimed about 5 degrees east.

## Anomalies in the live flight, and lessons learned

- **The first transfer window was not allowed.** The first window's plan passed 2,432 km from the center of the Mun, only 2 km outside its sphere of influence. A margin of 2 km is no margin, so the next window with a clear pass (at least 3,000 km; flown: 3,781 km) was taken, and the Mun was never entered.
- **The transfer burn gave more than planned.** The node was 921.5 m/s and the burn gave about 948, because a long burn (about 264 s) also ends when the orbit reaches the planned energy; the residual of 1.96 m/s shows the program stopped on its target. The correction of 16.5 m/s then set the Minmus periapsis.
- **The descent stage's margin.** The descent stage left orbit with 1,960 m/s and was down to 816 m/s at the capture, after 948 for the transfer, 16.5 for the correction and 179.8 for the capture; the landing then used 259 m/s against an estimate of 247, leaving 507 m/s in that stage. The bar was met with margin.
- **One site was turned down for the Sun.** Great Flats had the Sun 14.2 degrees up at the arrival, under the bar of 20, and Greater Flats was in darkness. The Lowlands were chosen because the bar is checked at the time of arrival, not by the map.
- **No radio signal at the landing site.** The programs flew the descent and the lift-off on partial control, as in the simulator.
- **The aimed splashdown fell about 3.5 degrees of latitude south of the prediction** (latitude 19.852, longitude 10.448 against 23.4, 10.7) with little error in longitude. The aim 5 degrees east of the wanted spot was about right for the longitude. The sideways drift of aimed entries is filed as R4-396 (low).
- **The warps were cut 60 s before every alarm and went on by themselves.** No extra command was needed after an alarm. The flight also waited without a warp while another Flight Director's burn alarm came up, so that Flight Director's burn was not disturbed.
- **Three awards showed twice on the Flight Director's side at the splashdown.** The Flight Director's flight record shows the three later first-time awards twice, with a correction of -K$56,840 between them. The server recorded each award once, and the totals in this page are the server's.
- **The craft was recovered 24 s of Kerbin time after the splashdown** and paid K$4,090 and 37.5 science.
- No numbered issue was filed for this mission in the records read, apart from the drift noted above (R4-396).

**What comes next:** the crewed twin B4J-D flies the same profile with a crew of three, after its aborts and a whole crewed run in the simulator.
