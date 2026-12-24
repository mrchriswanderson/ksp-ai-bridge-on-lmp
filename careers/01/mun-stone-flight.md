---
layout: page
title: "Mission 25: Matgel Kerman's first flight, the Mun stone"
permalink: /careers/01/mun-stone-flight/
---

# Mission 25: Matgel Kerman's first flight, the Mun stone

- **Flown:** yes, in a live flight: orbit, transfer, capture, a landing in the Lowlands of the Mun (a region nobody had visited), a flag, a walk of 296 m to a Mun stone, lift-off, return and splashdown; the crew and craft were recovered
- **Craft flown:** [B3C6](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3c6/), the one-seat Mun lander proven at [Missions 13 and 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/), rolled out again (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Senior Flight Director Jack G, in a live flight, with [Matgel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/matgel-kerman/) aboard on a first flight; rolled out at Y1 D214 00:54, lifted off at Y1 D214 00:55, splashed down at Y1 D217 00:41 and recovered at Y1 D217 00:41
- **Before this:** [Mission 24: the first docking, Dock Target 1 and Dock Chaser 2](/ksp-ai-bridge-on-lmp/careers/01/first-docking/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took just under 3 Kerbin days, from lift-off to splashdown. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Fly the proven one-seat Mun lander with the least-experienced pilot of the corps, on that pilot's first flight, and finish two contracts: "Plant flag on The Mun" and "Bring Mun Stone back with you". The program rule is that every flight after a first goes to the least-experienced astronaut. [Matgel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/matgel-kerman/), a level 0 pilot with no earlier flight, was the only astronaut assigned. Jack G directed the craft from the ground.

The standing rules for a site were: a region not visited before, a ground slope of at most 7 degrees, the Sun up at the arrival, a touchdown of at most 2 m/s, and the craft standing for 60 seconds. The site rehearsed in the simulator was Northwest Crater (latitude 0, longitude 20). By the time of the live capture the shared clock had moved on, and that crater was in darkness on arrival. The site search was run again at the capture: it moved the aim to the Lowlands at latitude 0, longitude 150, a new region, with a predicted slope of 4.7 degrees and the Sun high (69.9 degrees above the horizon).

## The vehicle, and why it was chosen

**B3C6** (59 parts, 91.87 metric tons, K$37,401 paid at roll-out) is the same design as at [Missions 14 and 15](/ksp-ai-bridge-on-lmp/careers/01/second-crewed-mun-landing/): a Mk1 Command Pod with a launch escape system, a Terrier pod stage, a descent stage with five landing legs and three instruments, a transfer stage and the Skipper and booster stages below. The full parts list is on the [B3C6 page](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3c6/). The craft file on the server was checked against the frozen design before the roll-out: 59 parts and 91.87 metric tons, the same.

**Why this craft again.** Nothing about the lander needed to change. It had landed three times and the crew had come home each time. The new things were the pilot, a first flight, and the task: a Mun stone to pick up and carry home, a walk away from the lander.

## What it takes to build it

| | B3C6, third crewed flight |
| --- | --- |
| Total cost | K$37,401, paid at roll-out |
| Buildings | None bought for this flight; the [buildings](/ksp-ai-bridge-on-lmp/careers/01/buildings/) stayed as they were |
| Crew | Matgel Kerman, pilot, level 0, no earlier flight (courage 0.75, stupidity 0.87) |
| Also needed | A roll-out check: the structure read "sound" (worst part 2.3 percent, the booster joints) and all 59 of 59 parts present, right after the launch call |

## Flight profile

Jack G alone, one live flight. The bridge's programs flew the ascent, the burns and the landing; single tool calls did the rest. Matgel Kerman did the walk.

| Phase | What happened |
| --- | --- |
| Pad | 59 of 59 parts present, structure "sound" (worst 2.3 percent), clocks in step. Escape system at 80 % thrust on the pad, read back |
| Launch | `ksp_launch` with the ascent program to 80 km. Escape system jettisoned at 30 km (MET 133 s). Peak 2.65 g on the climb |
| Orbit | 80.0 by 78.5 km, inclination 0.09 degrees, 4,055 m/s left |
| Transfer | Node planned at 857.5 m/s, flown 870.4 m/s; Mun periapsis 41.4 km at the sphere of influence (planned 30.2 km) |
| Capture | 270.8 m/s (planned 270.7) into a Mun orbit of 41.5 by 41.4 km, inclination 2.13 degrees; 2,914 m/s left |
| Gate | 2,914 m/s left against a bar of 2,083 m/s: passed |
| Site | Northwest Crater dark on arrival; Lowlands found with `ksp_land` in predict mode, aim moved 240 m to latitude -0.0153, longitude 149.933 |
| Landing | `ksp_land`: landed at latitude -0.0154, longitude 149.9328, 0 m from the aim, 1.5 m/s down and 0 sideways, first contact a leg, 4.6 degree ground slope. 754 m/s used, 2,095 m/s left. Stood through the whole walk, about 650 s |
| On the surface | Four experiments run from the pod, then the hatch; down to the ground by jetpack with no fall; flag planted; surface sample and EVA report; a walk of 296 m to the nearest Mun stone; the stone picked up; back to the lander by jetpack and aboard |
| Lift-off | Descent stage released (parts 32 to 10, read first), then `ksp_ascent` to 15 km: 15.6 by 14.0 km, inclination 0.22 degrees, 892 m/s left |
| Return | The first window, 3,000 s ahead, landed on land (the Highlands), so the one 8,000 s ahead, to water, was taken: burn of 332 m/s, then two correction burns near Kerbin; 560 m/s left |
| Entry and splashdown | Entry at 2,978 m/s in one pass. Parachutes out at 16.9 km and 491 m/s (2.6 g), open at 4.2 m/s. Splashed down at 3.7 m/s, peak 8.02 g per frame |

## Flight log, command by command

MET is in seconds after lift-off of B3C6. Jack G's warps in this flight (14 on the server's record) moved the shared clock forward by 60,601 s in all, about 2.8 Kerbin days. The program ran its programs and no manual takeover.

| MET (s) | Command | What happened | When (Kerbin) |
| --- | --- | --- | --- |
| before | `ksp_crew` | Crew read: Matgel Kerman, pilot, level 0, no experience, available | Y1 D214 00:53 |
| -10 | `ksp_launch`, roll-out | B3C6 rolled out (K$37,401). Roll-out check: structure "sound", worst 2.3 percent, 59 of 59 parts. Escape system set to 80 % | Y1 D214 00:54 |
| 0 | Program: ascent to 80 km | Lift-off | Y1 D214 00:55 |
| 133 | Action group 1 | Escape system jettisoned at 30 km; the ascent kept running | Y1 D214 00:57 |
| about 600 | Program ended | Orbit 80.0 by 78.5 km, inclination 0.09 degrees | Y1 D214 01:05 |
| after | Program: execute maneuver node | Transfer burn, planned 857.5 m/s, flown 870.4 m/s | Y1 D214 01:08 to Y1 D214 01:11 |
| after | Warp | To the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence); Mun periapsis 41.4 km | Y1 D214 to Y1 D215 |
| after | Program: execute maneuver node | Capture burn, 270.8 m/s, into 41.5 by 41.4 km | Y1 D215 04:12 to Y1 D215 04:13 |
| after | `ksp_land` predict | Northwest Crater in darkness; aim moved to the Lowlands, slope 4.7 degrees, Sun 69.9 degrees up | Y1 D215 04:13 |
| after | Program: `ksp_land` | Landing program started: de-orbit, braking, descent | Y1 D215 04:13 |
| after | Program ended | Landed at latitude -0.0154, longitude 149.9328, 0 m from the aim, 1.5 m/s | Y1 D215 05:13 |
| after | `ksp_science run`, `collect` | Crew report, materials study, Mystery Goo and temperature scan run from the pod; four results held | Y1 D215 05:13 |
| after | `ksp_eva` start | Matgel Kerman out of the hatch (8.7 m above the ground); `let_go`, jetpack on. Floated 3.8 m from the lander, then settled on the ground ("grounded"), no fall | Y1 D215 05:14 |
| after | `ksp_eva` flag | Flag planted, named "Jack-G Lowlands site", at latitude -0.02, longitude 149.93. Contract "Plant flag on The Mun" completed: +K$159,500, +11.93 reputation | Y1 D215 05:14 |
| after | `ksp_science run` | Surface sample and EVA report taken | Y1 D215 05:14 to Y1 D215 05:19 |
| after | `ksp_eva` walk | 296 m to the nearest Mun stone, on foot with the jetpack off, about 1 m/s in the Mun's low gravity; arrived 0.4 m from the stone | Y1 D215 05:20 to Y1 D215 05:24 |
| after | Pick-up | Stone picked up from 0.69 m; the jetpack could not be switched on for about 10 s | Y1 D215 05:24 |
| after | `ksp_eva` board | About 304 m back to the lander by jetpack; aboard with seven results | Y1 D215 05:24 |
| after | `ksp_control stage` | Descent stage and legs released; parts 32 to 10, 8.0 to 3.48 metric tons | Y1 D215 05:25 |
| after | Program: `ksp_ascent` to 15 km | Lift-off from the Mun; orbit 15.6 by 14.0 km reached | Y1 D215 05:25 to Y1 D215 05:27 |
| after | Warp | To the return window | Y1 D215 to Y1 D216 |
| after | Program: execute maneuver node | Return burn, 332 m/s (flown 332, residual 0.018) | Y1 D216 01:52 |
| after | Warp | Into Kerbin's sphere of influence; periapsis 40.1 km | Y1 D216 |
| after | Program: execute maneuver node | Far-out aim burn, 3.74 m/s, toward the sea | Y1 D216 03:18 |
| after | Program: execute maneuver node | Close-in re-trim, 1.72 m/s | Y1 D216 05:50 |
| after | `ksp_land`, no de-orbit | Landing program started; the batteries and pod stage dropped before the air (10 to 5 parts) | Y1 D217 |
| after | Entry | In Kerbin's air at 2,978 m/s, one pass | Y1 D217 00:31 |
| after | Parachutes | Out at 16.9 km and 491 m/s (2.6 g); open at 4.2 m/s | Y1 D217 00:31 to Y1 D217 00:41 |
| after | Program ended | Splashed down at about latitude -2.07, longitude 165.78, 3.7 m/s | Y1 D217 00:41 |
| after the flight | Recovery | B3C6 and Matgel Kerman recovered; "Bring Mun Stone back with you" completed | Y1 D217 00:41 |

## Mission results

- **The profile:** every phase flew: orbit, transfer, capture, a landing 0 m from the aim in a region of the Mun not visited before, a flag, a 296 m walk to a stone, lift-off to a 15 km orbit, return, an aimed one-pass entry, splashdown at sea and recovery.
- **Matgel Kerman afterward:** the Flight Director reads level 1 (the kerbal file gives no level number). Matgel Kerman was a level 0 pilot with no flights at lift-off. See [Matgel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/matgel-kerman/).
- **No first-time awards:** the landing, the walk and the flag on the Mun were all done at [Mission 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/).
- **Contracts:** "Plant flag on The Mun" completed at Y1 D215 05:14 (+K$159,500, +11.93 reputation, no science); "Bring Mun Stone back with you" completed at the recovery at Y1 D217 00:41 (+K$135,143, +2.24 reputation, no science).
- **Science:** 112.96 at the recovery before the results, 576.99 after: eight results worth +464.02: crew report 20, materials study 100, Mystery Goo 40, temperature scan 32, surface sample 120, EVA report 32, the Mun stone 120, and the recovery of a craft returned from the Mun's surface 0.02.
- **Research bought:** at Y1 D217 00:42 Jack G bought Nuclear Propulsion (300), Precision Engineering (160) and Propulsion Systems (90), 550 science in all; science went from 576.99 to 26.99.
- **Delta-v left:** 2,095 m/s after the landing; 892 m/s in the 15 km orbit; 560 m/s after the return burn.
- **Crew G budget:** 1,989 on the entry (3.3 % of the limit), peak 8.02 g per frame. Climb: peak 2.65 g.
- **Heat:** no heat figures were recorded for this flight. The ablator held 135.1 of 200 at splashdown, and the pod's charge 48.3 of 50.

### Program funds, from the server's record

Every change of funds the server recorded around this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B3C6 out to the pad | -K$37,401 | Y1 D214 00:54 |
| Contract "Plant flag on The Mun" | +K$159,500 | Y1 D215 05:14 |
| Contract "Bring Mun Stone back with you" | +K$135,143 | Y1 D217 00:41 |
| Recovery of B3C6 | +K$752 | Y1 D217 00:41 |
| **Net for the flight** | **+K$257,994** | |

Funds were K$2,665,373 after the roll-out and K$2,960,768 after the recovery. The warps, the capture and the landing changed nothing. There was no first-time award.

## What we learned in the simulator

The same profile was flown first in the simulator, with a level 0 pilot standing in and the simulator's experience settings switched on.

- **The level 0 pilot.** Every call of the profile worked with a level 0 pilot: the ascent, the burns, the landing, the walk and the pick-up. The pilot read level 1 afterward.
- **The numbers matched the live flight.** Orbit 4,063 m/s left (live 4,055), transfer 869.6 m/s flown (live 870.4), landing 1.5 m/s in both, lift-off orbit with 944 m/s left (live 892).
- **The stone.** The nearest stone was 366 m from the landing in the simulator. The pick-up needs the jetpack off and the kerbal standing within about a meter, facing the stone; the menu then offers "Pickup Mun Stone".
- **A short tumble.** In the simulator the jetpack flight to a landing leg ended in a 2.5 s tumble, with no injury and no damage. The live flight used no such flight.
- **The return.** The simulator splashdown came about 6.6 degrees of longitude west of the aim, the same offset seen before.

## Anomalies in the live flight, and lessons learned

- **The rehearsed site was dark.** The shared clock had moved by days since the simulator rehearsal. The rule now: run the Sun check again at the capture, with `ksp_land` in predict mode and a flatness limit, and take the site that is in daylight. The Lowlands were found at once.
- **A longer transfer burn.** The transfer burn ran 13 m/s above its plan (870.4 against 857.5), as at earlier missions, and put the Mun periapsis at 41.4 km instead of 30.2 km. No mid-course correction was needed: the capture orbit was 41 km and the landing cost 754 m/s.
- **`ksp_eva fly` takes a craft or part only.** Given a latitude and longitude, it quietly flew toward the hatch. The walk to the stone used `ksp_eva walk` with a position. After a walk, `ksp_eva stop` is needed before the jetpack can be switched.
- **The stone is chosen after the touchdown.** The terrain tool does not show stones; `ksp_raw rocks` lists them around the lander. The nearest stone was 305.5 m away.
- **The splashdown fell about 7 degrees of longitude west of the aim.** The far-out aim burn aimed at longitude 172.9; the craft came down at 165.78, on water. The sea stayed under it. The advice stands: aim well east of the sea and keep clear water to the west.
- **The first return window landed on land.** The window 3,000 s ahead gave the Highlands; 8,000 s ahead gave water.
- No new numbered issue was filed for this mission in the records read.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-25-b3c6-pad.png" alt="B3C6 on the launch pad in daylight">
  <figcaption>B3C6 on the launch pad, in daylight, before lift-off at Y1 D214 00:55.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-25-b3c6-landed-on-the-mun.png" alt="The lander B3C6 standing on the grey Lowlands of the Mun with its legs out">
  <figcaption>B3C6 standing on the Lowlands of the Mun, legs out, at Y1 D215 05:13.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-25-matgel-kerman-flag.png" alt="Matgel Kerman beside the planted flag in a dark scene, the lander's legs at the left">
  <figcaption>Matgel Kerman beside the flag "Jack-G Lowlands site", the lander's legs at the left.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-25-b3c6-splashdown.png" alt="The pod floating on the sea after splashdown">
  <figcaption>The pod floating on the sea after splashdown at Y1 D217 00:41.</figcaption>
</figure>

**What comes next:** Matgel Kerman now reads level 1; the next repeat flight goes to the least-experienced astronaut again.
