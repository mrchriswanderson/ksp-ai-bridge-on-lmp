---
layout: page
title: "Mission 15: the second crewed Mun landing (B3C6 again)"
permalink: /careers/01/second-crewed-mun-landing/
---

# Mission 15: the second crewed Mun landing (B3C6 again)

- **Flown:** yes, in a live flight: the whole profile flew again (orbit, transfer, capture, landing in a new region of the Mun, a spacewalk by jetpack, a flag, lift-off, return and splashdown) and the crew and craft were recovered
- **Craft flown:** [B3C6](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3c6/), the same design as in [Mission 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/), rolled out again (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Senior Flight Director Jack G, in a live flight, with [Valentina Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/valentina-kerman/) aboard; rolled out and lifted off at Y1 D135 05:08, splashed down at Y1 D138 05:10 and recovered at Y1 D138 05:10
- **Before this:** [Mission 14: the first crewed Mun landing (B3C6)](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took 3 Kerbin days and 2 minutes, from lift-off to splashdown. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

Fly the proven crewed Mun profile a second time, with a crew member who has never flown, and land in a region of the Mun that nobody has visited. Mission 14 was a first, so it went to the most experienced pilot. The program rule is that every flight after a first goes to the least-experienced astronaut: Valentina Kerman, a pilot at level 0 when the craft lifted off, was the only astronaut assigned. Jack G directed the craft from the ground.

The landing site was East Farside Crater on the far side of the Mun, at latitude 0, longitude -140. The standing rules for a site were: a region not visited before, a ground slope of at most 7 degrees, the Sun up at the arrival, a touchdown of at most 2 m/s, and the craft standing for 60 seconds. The crater met them all (predicted slope 4.2 degrees, Sun 32.2 degrees above the horizon at the arrival). The site lies only about 0.1 km off the ground track of the Mun orbit, so the de-orbit burn was 17.1 m/s, against 48 m/s at mission 14.

(K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.) Two contracts were open for this flight: "Plant flag on the Mun" and "Science data from surface of the Mun". Both paid, and no first-time award was earned: the first landing, the first surface walk and the first flag on the Mun were all done at mission 14.

## The vehicle, and why it was chosen

**B3C6** (59 parts, 91.87 metric tons, K$37,401 paid at roll-out) is the same design as at mission 14: a Mk1 Command Pod with a launch escape system, a Terrier pod stage, a descent stage with five landing legs and three instruments, a transfer stage and the Skipper and booster stages below. The full parts list is on the [B3C6 page](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3c6/) and in [Mission 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/). The craft file on the server was read back before the roll-out and was equal to the one flown at mission 14.

**Why this craft again.** The program rule for a second landing is to change one thing at a time. The craft stayed the same, so the one new thing was the crew: a level 0 pilot in a pod that has no probe core. At level 0 the stock stability aid is the only hold mode the pod will take, and the bridge's own steering does the pointing. That was checked first, in the simulator (see below), before the live flight.

## What it takes to build it

| | B3C6, second flight |
| --- | --- |
| Total cost | K$37,401, paid at roll-out |
| Buildings | None bought for this flight; the [buildings](/ksp-ai-bridge-on-lmp/careers/01/buildings/) stayed as at mission 14 |
| Crew | Valentina Kerman, pilot, level 0 at lift-off. Read before the roll-out: [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/) level 1, every other astronaut level 0 (see [the astronauts](/ksp-ai-bridge-on-lmp/careers/01/astronauts/)) |
| Also needed | A roll-out check: the structure read "sound" (worst part 2.5 percent) and all 59 of 59 parts present, right after the launch call |

## Flight profile

Jack G alone, one live flight. After the roll-out, a flight plan (one `ksp_flight_plan`) set the escape-system limiter and jettisoned the escape system; the rest was flown by the bridge's programs and single tool calls. Valentina Kerman flew the surface walk by jetpack.

| Phase | What happened |
| --- | --- |
| Pad | 59 of 59 parts present, structure "sound" (worst 2.5 percent), clocks in step, no jump in the last 76 s, Valentina Kerman aboard. Escape system at 80 % thrust on the pad, read back |
| Launch | `ksp_launch` with the ascent program to 80 km. Escape-system limiter set to 65 % at 200 m (MET 5.2 s). [Heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature): 65.8 % of the limit of the exposed top of the stack on the climb (about 1,316 K = 1,043 °C = 1,909 °F, from the percentage). Nose off the airflow at most 9.7 degrees. Escape system jettisoned at 30 km (MET 133.3 s). Peak 2.78 g, crew G budget 0 |
| Orbit | 79.9 by 78.5 km, inclination 0.09 degrees, 4,055 m/s left |
| Transfer | Node planned at 856.4 m/s, flown 869.4 m/s; warp to the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence); Mun periapsis 30.2 km (bar: at least 10 km) |
| Capture | 274.8 m/s (planned 274.7) into a Mun orbit of 30.2 by 30.1 km, inclination 0.06 degrees; 2,911 m/s left |
| Gate | 2,911 m/s left against a bar of 2,026 m/s: passed |
| Landing | `ksp_land` at latitude 0, longitude -140: de-orbit burn 17.1 m/s, braking, descent, landed 1 m from the aim at 1.5 m/s down and 0 sideways, first contact a leg, 4 degree ground slope, 4.5 degree tilt. 733 m/s used, 2,160 m/s left. Stood 60 s with 32 parts. The site is on the far side of the Mun: no radio signal, but the pod kept full control |
| On the surface | Four experiments run from the pod and collected, Valentina Kerman out of the hatch (8.8 m above the ground), down by jetpack with no fall, surface sample, EVA report, flag planted, back aboard by jetpack. About 2 min 25 s from leaving the hatch to being aboard again |
| Lift-off | Descent stage released with `ksp_control stage` (parts 32 to 10, read first), then `ksp_ascent` to 15 km: 15.7 by 13.9 km, inclination 1.38 degrees, 972 m/s left |
| Return | The first two return windows landed on land, so the third, 8,136 s ahead, was taken, to the western sea: burn of 314.9 m/s, then two correction burns near Kerbin (0.96 m/s and 3.38 m/s) |
| Entry and splashdown | Entry at 2,973 m/s in one pass, no skip. Parachutes out at 16.9 km and 492 m/s (2.6 g), fully open at 994 m, 4.2 m/s on the open canopies. Splashed down at latitude 0.992, longitude -100.391 at 3.8 m/s, peak 8.12 g per frame |

## Flight log, command by command

MET is in seconds after lift-off of B3C6. Jack G's warps in this flight (20 on the server's record) moved the shared clock forward by 62,150 s in all, about 2.9 Kerbin days; the table groups the warps by stretch. The program ran one flight plan and no manual takeover. Long warps are given as Kerbin time.

| MET (s) | Command | What happened | When (Kerbin) |
| --- | --- | --- | --- |
| before | `ksp_crew` | Crew read: Valentina Kerman level 0, Jebediah Kerman level 1, every other astronaut level 0. Valentina Kerman assigned under the least-experienced rule | Y1 D135 05:07 |
| before | Check of the craft file | B3C6 on the server equal to the tested design: 59 parts | Y1 D135 05:07 |
| -10 | `ksp_launch`, roll-out | B3C6 rolled out to the pad (K$37,401). Roll-out check: structure "sound", worst 2.5 percent, 59 of 59 parts | Y1 D135 05:08 |
| 0 | Program: ascent to 80 km | Stage 7 auto-staged; lift-off | Y1 D135 05:08 |
| 5.2 | Flight plan: `part_set` | Escape-system limiter set to 65 % at 200 m | Y1 D135 05:08 |
| 43 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The four Thumper boosters dropped, stage 6 | Y1 D135 05:09 |
| 77.9 | Staging | The first Skipper flamed out; stage 5 auto-staged | Y1 D135 05:09 |
| 133.3 | Flight plan: `control` action group 1 | Escape system jettisoned at 30 km; the ascent kept running | Y1 D135 05:10 |
| 155.6 | Staging | The second Skipper flamed out; stage 4 auto-staged | Y1 D135 05:11 |
| 268.8 | Staging | The first Terrier stage flamed out; stage 3 auto-staged | Y1 D135 05:13 |
| 291 to 576 | Warps | 3x then 4x physics warp, to the edge of space | Y1 D135 05:13 to Y1 D135 05:18 |
| 606 | Program ended | Ascent finished: 79.9 by 78.5 km, inclination 0.09 degrees | Y1 D135 05:18 |
| 612 to 1,338 | Warp | 100 times on rails, 12 min of Kerbin time, to the transfer window | Y1 D135 05:18 to Y1 D135 05:30 |
| 1,393 | Program: execute maneuver node | Transfer node, 856.4 m/s | Y1 D135 05:31 |
| 1,601 | Program ended | Burn done: 856.4 m/s planned, 869.4 flown, residual 0.101 m/s | Y1 D135 05:35 |
| 1,655 to 23,360 | Warp | 10,000 times on rails; the shared clock moved forward by 21,692 s of Kerbin time | Y1 D135 05:36 to Y1 D136 05:37 |
| 28,423 | Situation | Enters the Mun's sphere of influence | Y1 D137 01:02 |
| 28,455 to 33,388 | Warp | 1,000 times, 1 h 22 min of Kerbin time | Y1 D137 01:02 to Y1 D137 02:25 |
| 33,920 | Program: execute maneuver node | Capture node, 274.7 m/s retrograde | Y1 D137 02:33 |
| 34,071 | Program ended | Capture done: 274.8 m/s given, residual 0.019. Orbit 30.2 by 30.1 km, inclination 0.06 degrees | Y1 D137 02:36 |
| 34,080 | Program: `ksp_land` 0, -140 | Landing program started: de-orbit node of 17.1 m/s planned. The shared clock held the warp for the landing, "coming down to the ground of Mun", until the touchdown | Y1 D137 02:36 |
| 34,087 to 37,701 | Warps | 100 times, 100 times, then 10 times: about 58 min of Kerbin time in all. The first stopped 60 s before the burn alarm | Y1 D137 02:36 to Y1 D137 03:36 |
| 36,584 | De-orbit burn done | 17.0 m/s given, residual 0.049; orbit 30.2 by 6 km | Y1 D137 03:18 |
| 37,750 | Braking burn | Started 41.5 km from the aim at 568 m/s | Y1 D137 03:37 |
| 37,912 | Landing program | Stopped 9 m from the aim, 2,479 m up, descending | Y1 D137 03:40 |
| 37,996 | Program ended | Landed at latitude 0.0002, longitude -139.9998, 3,412 m above sea level, 1 m from the aim, 1.5 m/s. Landing hold ended | Y1 D137 03:41 |
| about 38,000 to 38,080 | `ksp_science run`, `collect` | Crew report and the three descent-stage instruments run from the pod; four results held | Y1 D137 03:41 to Y1 D137 03:43 |
| 38,080 | `ksp_eva` start | Valentina Kerman out of the hatch, 8.8 m above the ground; hatch clear. `let_go`, then the jetpack on at once: no fall, resting on the lander's structure 7.1 m up | Y1 D137 03:43 |
| 38,088 to 38,193 | `ksp_eva` fly to a landing leg | The first try parked Valentina Kerman on the structure 5.2 m from the leg. After a stop, a second try with the leg's part number took Valentina Kerman down to 1.9 m and then to the ground. Jetpack used: 0.74 of 5 | Y1 D137 03:43 to Y1 D137 03:45 |
| about 38,195 | `ksp_science run` | Surface sample and EVA report taken at East Farside Crater | Y1 D137 03:45 |
| 38,198 | `ksp_eva` flag | Flag planted, named "Jack-G Farside Crater site". Contract "Plant flag on the Mun" completed: +K$182,596, +16.19 reputation | Y1 D137 03:45 |
| 38,210 to 38,225 | `ksp_eva` jetpack, board | Back aboard B3C6 in 13.5 s with all six results in the pod | Y1 D137 03:45 |
| 38,262 | `ksp_control stage` | After a 30 s wait: descent stage and legs released; parts 32 to 10, 8.16 to 3.48 metric tons | Y1 D137 03:46 |
| 38,264 | Program: `ksp_ascent` to 15 km | Lift-off from the Mun | Y1 D137 03:46 |
| 38,436 | Program ended | Orbit 15.7 by 13.9 km, inclination 1.38 degrees | Y1 D137 03:49 |
| 38,500 to 45,952 | Warp | 1,000 times, 2 h 04 min of Kerbin time, to the return window | Y1 D137 03:50 to Y1 D137 05:54 |
| 46,467 | Program: execute maneuver node | Return node, 314.9 m/s (prograde 314.8, normal 8.7) | Y1 D138 00:03 |
| 46,580 to 46,596 | Burn | Return burn done: 314.9 m/s given, residual 0.017. Leaves the Mun; 657 m/s left | Y1 D138 00:04 to Y1 D138 00:05 |
| 46,651 to 51,016 | Warp | 1,000 times, 1 h 13 min of Kerbin time | Y1 D138 00:06 to Y1 D138 01:19 |
| 51,444 | Situation | Enters Kerbin's sphere of influence; periapsis 40.1 km | Y1 D138 01:26 |
| 51,509 to 51,934 | Warp | 100 times, 7 min of Kerbin time | Y1 D138 01:27 to Y1 D138 01:34 |
| 51,989 to 52,054 | Program: execute maneuver node | Far-out aim burn, 0.96 m/s (5 s), toward the western sea near latitude 1.2, longitude -95; periapsis 40 km | Y1 D138 01:36 |
| 52,121 to 60,754 | Warp | 1,000 times, 2 h 24 min of Kerbin time | Y1 D138 01:37 to Y1 D138 04:01 |
| 61,295 to 61,775 | Warp | 100 times, 8 min of Kerbin time, to 3,000 s before the air | Y1 D138 04:10 to Y1 D138 04:18 |
| 61,829 to 61,893 | Program: execute maneuver node | Close-in correction, 3.38 m/s (7 s); predicted splashdown at latitude 1.124, longitude -95.217, on water | Y1 D138 04:20 |
| 61,895 | Program: atmospheric landing | `ksp_land` with the de-orbit left out: landing program started | Y1 D138 04:20 |
| 61,897 to 64,225 | Warps | 100 times, 39 min of Kerbin time | Y1 D138 04:20 to Y1 D138 04:58 |
| 64,261 | Staging | The landing program dropped what is below the parachutes, stage 1 (10 parts): the batteries and the pod stage | Y1 D138 04:59 |
| 64,286 | Entry | Entered the atmosphere at 2,973 m/s, one pass; 3x physics warp through the entry | Y1 D138 05:00 |
| 64,586 | Parachutes | Out at 16.9 km and 492 m/s (2.6 g) | Y1 D138 05:04 |
| 64,682 | Parachutes | Fully deployed at 105 m/s, 994 m | Y1 D138 05:06 |
| 64,690 | Parachutes | Open: 4.2 m/s | Y1 D138 05:06 |
| 64,893 | Program ended | Splashed down at latitude 0.992, longitude -100.391, 3.8 m/s | Y1 D138 05:10 |
| after the flight | Recovery | B3C6 and Valentina Kerman recovered: +K$1,626 and science +344.14 for seven results. Contract "Science data from surface of the Mun" completed | Y1 D138 05:10 |

## Mission results

- **The profile:** every phase flew: orbit, transfer, capture, a landing 1 m from the aim in a region of the Mun not visited before, a spacewalk down by jetpack, a flag, lift-off to a 15 km orbit, return, an aimed one-pass entry, splashdown at sea and recovery.
- **Valentina Kerman afterward:** level 1 from the Flight Director's reading, available for another flight. Valentina Kerman was a level 0 pilot at lift-off, so this flight also shows what a level 0 pilot can do in a pod with no probe core (see the findings below). See [Valentina Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/valentina-kerman/).
- **No first-time awards:** the landing, the surface walk and the flag were all earned at mission 14 (see [the worlds and firsts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds)).
- **Contracts:** "Plant flag on the Mun" completed at Y1 D137 03:45 (+K$182,596, +16.19 reputation); "Science data from surface of the Mun" completed at the recovery at Y1 D138 05:10 (+K$49,887, +3 science, +6.56 reputation).
- **Science:** 99.65 at lift-off, 446.79 after the recovery: +344.14 at recovery for seven results, plus +3 from the second contract. The six main results are the surface sample (120), the materials study (100), Mystery Goo (40), the temperature scan (32), the EVA report (32) and the crew report taken at East Farside Crater (20); the seventh, the recovery of a craft that had stood on the Mun, added 0.14 (a repeat of the mission 14 recovery).
- **Reputation:** 371.6 at lift-off, 387.8 after the flag contract, 394.4 after the second contract.
- **Delta-v left:** 2,160 m/s after the landing; 972 m/s in the 15 km orbit; 657 m/s after the return burn.
- **Crew G budget:** 2,074 on the entry (3.5 % of the 60,000 limit; bar 51,000), peak 8.12 g per frame. Climb: budget 0, peak 2.78 g.
- **Heat at entry:** the hottest part was the heat shield at 62.5 % of its limit: about 2,062 K = 1,789 °C = 3,253 °F, a sampled reading, against a limit of 3,300 K = 3,027 °C = 5,480 °F. The pod skin reached 25.6 % of its limit at most. Ablator 137.2 of 200 left.
- **Electric charge:** the pod held 126.9 of 250 on the surface, and 48.4 of 50 at splashdown.

### Program funds, from the server's record

Every change of funds the server recorded around this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B3C6 out to the pad | -K$37,401 | Y1 D135 05:08 |
| Contract "Plant flag on the Mun" | +K$182,596 | Y1 D137 03:45 |
| Contract "Science data from surface of the Mun" | +K$49,887 | Y1 D138 05:10 |
| Recovery of B3C6 | +K$1,626 | Y1 D138 05:10 |
| **Net for the flight** | **+K$196,708** | |

Funds were K$1,430,162 before the roll-out, K$1,392,762 at lift-off, K$1,575,357 after the flag contract and K$1,626,870 after the recovery. The warps, the capture and the landing changed nothing. There were no first-time awards and no purchases. Right after the recovery the program accepted the contract "Position satellite in keosynchronous orbit of Kerbin" (advance +K$61,122, Y1 D138 05:11), which belongs to a later mission.

## What we learned in the simulator

The same profile was flown first in the simulator, with a level 0 pilot and with the simulator's experience and G-limit settings switched on, so that the pilot's level counted.

- **The level 0 check.** The stock hold mode "Prograde" is refused for a level 0 pilot, with the reply that the pilot or probe core cannot hold it and that the `attitude` command should be used instead. Every other call of the profile worked: `ksp_ascent`, `ksp_plan` (transfer, circularize, return, correct), `ksp_execute_node`, `ksp_land`, `ksp_control stage` and `abort`, `ksp_flight_plan`. The ascent, the burns and the landing hold their attitude with the bridge's own controller, so nothing in the profile needs a stock hold mode.
- **The numbers matched the live flight.** Orbit 4,054 m/s left (live 4,055), transfer 869.2 m/s flown (live 869.4), landing 1 m from the aim at 1.5 m/s in both, 2,116 m/s left after the landing (live 2,160), lift-off orbit with 975 m/s left (live 972).
- **The spacewalk.** The jetpack was switched on at once after letting go of the hatch ladder: no fall. The kerbal came to rest on the lander's own structure, then flew to a landing leg and stood on the ground; the surface sample, EVA report and flag followed, and the kerbal boarded again by jetpack. About 2 minutes outside.
- **The aborts, with level 0 pilots.** A pad abort with the escape system at 80 % thrust gave a crew G budget of 40,250 (bar 51,000); an abort without the escape system at 35 km gave 2,322. Both landed safely.
- **One miss.** The return came down on land, 5.3 degrees of longitude (about 55 km) west of the prediction, because the aim was not corrected again close in. The fix for the live flight: run the aim correction a second time about 3,000 s before the air.
- **The site.** East Farside Crater lies on the far side of the Mun, with no radio signal. The simulator read the crew's results as coming home in the pod, as at mission 14.

## Anomalies in the live flight, and lessons learned

- **A new roll-out check (R4-392).** Before this flight, crewed launches were held for a while because another craft lost parts at the moment of its roll-out on a test simulator, in 6 of 6 tries. B3C6 with a crew then rolled out clean in 10 of 10 tries there, run by Junior Flight Director Don E, and the hold was lifted for B3C6 only. A new check was added for every launch: read the structure ("sound") and that all parts are present right after the launch call. On this flight it read "sound", worst part 2.5 percent, 59 of 59 parts.
- **The jetpack flight to a landing leg needed two tries.** The first `ksp_eva fly` to a leg parked Valentina Kerman on the lander's structure 5.2 m from the leg. After a `stop`, a second call naming the leg's part number brought Valentina Kerman down. There was no fall and no tumble, unlike the one tumble at mission 14.
- **The splashdown fell 55 km west of the prediction.** The close-in correction predicted latitude 1.124, longitude -95.217; the craft came down at latitude 0.992, longitude -100.391, about 5.2 degrees of longitude (about 55 km) to the west, on water. The same offset showed in the simulator. The cause is not found; the advice is to keep 55 km of sea to the west of the aim, aim about 5 degrees east, and always re-correct about 3,000 s before the air.
- **Two return windows landed on land.** The search for a sea window at 13,500 s and 17,000 s ahead gave land; the third, 8,136 s ahead, gave water at latitude 1.23, longitude -94.96.
- **A level 0 pilot can fly this craft.** Only the stock "Prograde" mode was refused; every flown call used the bridge's attitude command or a program. Valentina Kerman reads level 1 afterward, so the next flight has the prograde and retrograde modes.
- **The far side has no radio signal.** At East Farside Crater the pod kept full control, and all six results came home in the pod, to be recovered.
- **Surface science offer paid.** The contract "Science data from surface of the Mun", offered after mission 14, was completed at the recovery.
- No new numbered issue was filed for this mission in the records read, apart from the check noted above (R4-392).

**What comes next:** Valentina Kerman is now level 1; the next repeat flight goes to the least-experienced astronaut again.
