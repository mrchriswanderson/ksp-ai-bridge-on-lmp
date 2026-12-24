---
layout: page
title: "Mission 14: the first crewed Mun landing (B3C6)"
permalink: /careers/01/first-crewed-mun-landing/
---

# Mission 14: the first crewed Mun landing (B3C6)

- **Flown:** yes, in a live flight: the whole profile flew (orbit, transfer, capture, landing, surface walk, flag, lift-off, return and splashdown) and the crew and craft were recovered
- **Craft flown:** [B3C6, v1](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3c6/), the crewed twin of the uncrewed lander B3U12, proved in [Mission 13](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof-b3u12/) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Senior Flight Director Jack G, in a live flight, with [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/) aboard; rolled out and lifted off at Y1 D118 03:02, splashed down at Y1 D121 02:28 and recovered at Y1 D121 02:29
- **Before this:** [Mission 13: the second uncrewed Mun lander proof (B3U12)](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof-b3u12/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took 2 Kerbin days and 23 hours, from lift-off to splashdown. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

Put a crew on the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun) and bring it home: climb to orbit, transfer, capture, land on a checked spot, step out, plant a flag, bring the science home, lift off, return and land at sea under parachutes. The program rule is that a first of its kind goes to the most experienced pilot, so Jack G directed the flight with Jebediah Kerman aboard.

Before the build, the [Astronaut Complex](/ksp-ai-bridge-on-lmp/careers/01/buildings/) and Research and Development were raised to level 2 (spacewalks and flags away from Kerbin need the first; surface samples need the second) and four astronauts were hired. See [the four astronauts hired](/ksp-ai-bridge-on-lmp/news/four-astronauts-hired/) and [all astronauts](/ksp-ai-bridge-on-lmp/careers/01/astronauts/).

Jack G chose the landing spot at latitude 0.94, longitude -30.36, where the terrain tool reads a ground slope of 6.4 to 6.5 degrees, in daylight with the Sun 14.8 degrees above the horizon. The spot lies 8.2 km off the ground track of the Mun orbit, so the landing program turned the orbit plane to reach it (32 of the 48 m/s of the de-orbit burn).

(K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.) No contract was completed by this flight: none of the offers on the board matched what it flew.

## The vehicle, and why it was chosen

**B3C6** (59 parts, 91.87 metric tons, K$37,401 paid at roll-out; lift-off [thrust-to-weight](https://wiki.kerbalspaceprogram.com/wiki/Thrust-to-weight_ratio) 1.74) is the crewed twin of B3U12, the uncrewed lander proved in Mission 13. The design was reworked after the first uncrewed proof (B3U4, Mission 12) so that the landing stays on its legs with the descent stage attached. On the server it was checked part for part against the design that had been tested in the simulator: same 59 parts, names, counts, stage numbers, escape-system thrust, parachute and decoupler settings and action groups.

By the craft file the 59 parts are:

| Parts | Role |
| --- | --- |
| Launch Escape System on a TD-12 decoupler, above the Mk1 Command Pod | The crew's way out of a failed climb; jettisoned at 30 km |
| Mk1 Command Pod, 1.25 m heat shield, two [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) parachutes | The part that comes home |
| FL-T400 tank and [LV-909 "Terrier"](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine), two batteries | The pod stage: the engine for the lift-off from the Mun and the return |
| Rockomax X200-16 tank and a Terrier, five LT-1 landing legs, Science Jr., Mystery Goo, 2HOT thermometer | The descent stage: the landing, and the instruments that stay on the Mun |
| FL-T400 tank and a Terrier | The transfer stage |
| Two Rockomax X200-32 tanks, two RE-I5 "Skipper" engines, two adapters, a TD-25 decoupler | The first climb stages |
| Four BACC "Thumper" boosters on radial decouplers, eight Basic Fins, ten truss pieces | The boosters and the structure around the stack |

**Why this craft.** B3C6 is what the simulator and the uncrewed proof left standing. The uncrewed run had dropped its descent stage early because the fuel was split badly between the stages; B3C6 has a larger descent stage with the Terrier straight on the X200-16 tank (no adapter between them), and the batteries sit on the pod-stage tank. It has no probe core: the pod flies it. Jack G directed it uncrewed on the server first, as the twin B3U12 (the same stack plus a probe core), and every bar was met there before any crew flew. Before this flight, B3C6 passed six of six abort tests at the launch pad (three by Jack G, three by Junior Flight Director Don E) and aborts on the climb at 35 and 50 km, in the simulator, with a crew G budget under the bar of 51,000 each time (see below).

## What it takes to build it

| | B3C6 |
| --- | --- |
| Total cost | K$37,401, paid at roll-out |
| Buildings | [Astronaut Complex](https://wiki.kerbalspaceprogram.com/wiki/Astronaut_Complex) level 2 (K$75,000) and Research and Development level 2 (K$451,000), both bought just before the build; see [the buildings](/ksp-ai-bridge-on-lmp/careers/01/buildings/) |
| Crew | Jebediah Kerman, pilot; four new astronauts were hired at the same time and did not fly: Lisa Kerman and Robal Kerman (scientists), Gwenwise Kerman (engineer), Matgel Kerman (pilot) |
| Also needed | No contract |

## Flight profile

Jack G alone, one live flight, with Jebediah Kerman flying the surface walk. After the roll-out, a flight plan (one `ksp_flight_plan`) set the escape-system limiter and jettisoned the escape system; the rest was flown by the bridge's programs and single tool calls.

| Phase | What happened |
| --- | --- |
| Pad | 59 of 59 parts present, clocks in step, no jump in the last 15 s, Jebediah aboard. Escape system at 80 % thrust on the pad, read back |
| Launch | `ksp_launch` with the ascent program to 80 km. Escape-system limiter set to 65 % at 200 m (MET 5.2 s). [Heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature): 58.5 % of the limit of the exposed top of the stack on the climb (about 1,170 K = 897 °C = 1,646 °F, from the percentage). Nose off the airflow at most 9.6 degrees. Escape system jettisoned at 30 km (MET 133.8 s). Peak 2.78 g, crew G budget 0 |
| Orbit | 79.9 by 78.5 km, inclination 0.1 degrees, 4,053 m/s left |
| Transfer | Node planned at 857.5 m/s, flown 870.4 m/s; warp to the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence); Mun periapsis 29.9 km (bar: at least 10 km) |
| Capture | 274.6 m/s (planned 274.5) into a Mun orbit of 30.0 by 29.9 km, inclination 2.31 degrees; 2,908 m/s left |
| Gate | 2,908 m/s left against a bar of 2,061 m/s: passed |
| Landing | `ksp_land` at 0.94, -30.36 (plane turn, de-orbit, braking, descent): landed 1 m from the aim at 1.5 m/s down and 0 sideways, first contact a leg, 6.3 degree slope. 748 m/s used, 2,112 m/s left. Stood 60 s with 32 parts, the return engine and pod stage intact |
| On the surface | Four experiments run from the pod and collected, Jebediah out of the hatch, three more results, flag planted, back aboard by jetpack. About 1 min 20 s outside |
| Lift-off | Descent stage released with `ksp_control stage` (parts 32 to 10, read first), then `ksp_ascent` to 15 km: 15.6 by 14.0 km, inclination 1.08 degrees, 908 m/s left |
| Return | The first two return windows landed on land, so the third, 2.75 h later, was taken, to the eastern sea: burn of 336.1 m/s, aim burn of 2.25 m/s |
| Entry and splashdown | Entry at 2,978 m/s in one pass, no skip. Parachutes out at 17.3 km and 497 m/s (2.4 g), fully open at 995 m, 4.2 m/s on the open canopies. Splashed down at latitude -0.056, longitude 166.033 at 3.9 m/s, peak 8.2 g per frame |

## Flight log, command by command

MET is in seconds after lift-off of B3C6. This flight ran 13 warps, one flight plan and no manual takeover. Long warps are summed as Kerbin time.

| MET (s) | Command | What happened | When (Kerbin) |
| --- | --- | --- | --- |
| before | Buy, Astronaut Complex | Level 1 to 2 (K$75,000) | Y1 D118 02:56 |
| before | Buy, Research and Development | Level 1 to 2 (K$451,000); funds K$1,157,620 after the two buildings | Y1 D118 02:56 |
| before | `ksp_crew` hire, four times | Lisa Kerman (scientist), Robal Kerman (scientist), Gwenwise Kerman (engineer), Matgel Kerman (pilot): K$298,543 in all, no flags | Y1 D118 02:56 |
| before | Save in the Vehicle Assembly Building | B3C6 saved, 59 parts, checked part for part against the tested design | Y1 D118 03:01 |
| -7 | Roll-out | B3C6 rolled out to the pad (K$37,401) | Y1 D118 03:02 |
| 0 | `ksp_launch`, program: ascent to 80 km | Stage 7 auto-staged; lift-off | Y1 D118 03:02 |
| 5.2 | Flight plan: `part_set` | Escape-system limiter set to 65 % at 200 m | Y1 D118 03:02 |
| 43 | [Staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) | The four Thumper boosters dropped, stage 6 | Y1 D118 03:03 |
| 77.9 | Staging | The first Skipper flamed out; stage 5 auto-staged | Y1 D118 03:04 |
| 133.8 | Flight plan: `control` action group 1 | Escape system jettisoned at 30 km; the ascent kept running | Y1 D118 03:04 |
| 155.6 | Staging | The second Skipper flamed out; stage 4 auto-staged | Y1 D118 03:05 |
| 268.8 | Staging | The first Terrier stage flamed out; stage 3 auto-staged | Y1 D118 03:07 |
| 291 to 580 | Warps | 3x then 4x physics warp, 1 min 22 s then 3 min 23 s of Kerbin time | Y1 D118 03:07 to Y1 D118 03:12 |
| 610 | Program ended | Ascent finished: 79.9 by 78.5 km, inclination 0.1 degrees | Y1 D118 03:12 |
| 624 | Program: execute maneuver node | Transfer node; per the workaround for R4-394 the node was set 5 min ahead and run with `execute_node warp=false` | Y1 D118 03:13 |
| 1,019 | Program ended | Burn done: 857.5 m/s planned, 870.4 flown, residual 0.099 m/s | Y1 D118 03:19 |
| 1,027 to 27,765 | Warp | 10,000 times on rails; the shared clock moved forward by 26,745 s of Kerbin time, to the Mun's sphere of influence | Y1 D118 03:19 to Y1 D119 04:45 |
| 27,765 | Situation | Enters the Mun's sphere of influence | Y1 D119 04:45 |
| 27,782 to 33,076 | Warp | 1,000 times; the shared clock moved forward by 5,294 s of Kerbin time | Y1 D119 04:45 to Y1 D120 00:14 |
| 33,085 | Program: execute maneuver node | Capture node, retrograde | Y1 D120 00:14 |
| 33,409 | Program ended | Capture done: 274.6 m/s, residual 0.019. Orbit 30.0 by 29.9 km, inclination 2.31 degrees | Y1 D120 00:19 |
| 33,426 | Program: `ksp_land` 0.94, -30.36 | Landing program started | Y1 D120 00:19 |
| 33,438 to 35,125 | Warps | 100 times, 100 times, then 50 times: 26 min of Kerbin time in all | Y1 D120 00:20 to Y1 D120 00:48 |
| 35,199 | Situation | Orbit leaves the circle: the de-orbit burn is done and the descent begins | Y1 D120 00:49 |
| 35,441.5 | Program ended | Landed at 0.9403, -30.3597, 4,069 m above sea level, 1 m from the aim, 1.5 m/s | Y1 D120 00:53 |
| 35,522 | `ksp_eva` out, walk | Jebediah Kerman steps onto the surface. World first: Surface EVA (Mun): K$12,480, 1 science, 1.9 reputation | Y1 D120 00:54 |
| about 35,546 | `ksp_eva` flag | Flag planted, named "Kerbin Space Program Career 1 first crewed Mun landing". World first: Flag Plant (Mun): K$12,480, 1 science, 1.9 reputation | Y1 D120 00:55 |
| about 35,563 to 35,581 | `ksp_eva` jetpack, board | Back aboard B3C6 with all six results in the pod | Y1 D120 00:55 |
| 35,625 | `ksp_control stage` | Descent stage and legs released; parts 32 to 10 | Y1 D120 00:56 |
| 35,628 | Program: `ksp_ascent` to 15 km | Lift-off from the Mun | Y1 D120 00:56 |
| 35,773 | Program ended | Orbit 15.6 by 14.0 km, inclination 1.08 degrees | Y1 D120 00:58 |
| 35,801 to 44,892 | Warp | 1,000 times, 2 h 31 min of Kerbin time, to the third return window | Y1 D120 00:59 to Y1 D120 03:30 |
| 45,410 | Program: execute maneuver node | Return node | Y1 D120 03:39 |
| 45,719 | Program ended | Return burn done: 336.1 m/s, residual 0.018. Leaves the Mun | Y1 D120 03:44 |
| 45,725 to 49,774 | Warp | 1,000 times, 1 h 07 min of Kerbin time | Y1 D120 03:44 to Y1 D120 04:52 |
| 50,227 | Situation | Enters Kerbin's sphere of influence; path home | Y1 D120 04:59 |
| 50,239 to 50,838 | Program: execute maneuver node | Aim burn, 2.25 m/s, to the sea corridor at 38.2 km periapsis | Y1 D120 05:00 to Y1 D120 05:10 |
| 50,847 | Program: atmospheric landing | Landing program started | Y1 D120 05:10 |
| 50,849 to 62,197 | Warp | 1,000 times; the shared clock moved forward by 11,348 s of Kerbin time | Y1 D120 05:10 to Y1 D121 02:19 |
| 62,209 | Staging | The landing program dropped what is below the parachutes, stage 1 (10 parts) | Y1 D121 02:19 |
| 62,234 to 62,304 | Warp | 3x physics warp into the atmosphere, 1 min 09 s of Kerbin time | Y1 D121 02:19 to Y1 D121 02:21 |
| 62,234 | Entry | Entered the atmosphere at 2,978 m/s, one pass | Y1 D121 02:19 |
| 62,465 | Parachutes | Out at 17.3 km and 497 m/s (2.4 g) | Y1 D121 02:23 |
| 62,562 | Parachutes | Fully deployed at 106 m/s, 995 m; open at 4.2 m/s | Y1 D121 02:25 |
| 62,769 | Program ended | Splashed down at latitude -0.056, longitude 166.033, 3.9 m/s | Y1 D121 02:28 |
| after the flight | Recovery | B3C6 and Jebediah Kerman recovered: K$756 and 344.8 science | Y1 D121 02:29 |

## Mission results

- **The profile:** every phase flew: orbit, transfer, capture, a landing 1 m from the aim, a surface walk, a flag, lift-off to a 15 km orbit, return, an aimed one-pass entry, splashdown at sea and recovery.
- **First crewed Mun landing and walk:** see the news story [the first crewed Mun landing](/ksp-ai-bridge-on-lmp/news/first-crewed-mun-landing/).
- **Two world firsts:** Surface EVA (Mun) and Flag Plant (Mun), each K$12,480, 1 science and 1.9 reputation. See [the worlds and firsts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds). There was no award for the landing itself: Landing (Mun) was already earned by the uncrewed proof.
- **Science:** 137.3 before the recovery, 482.2 after: +344.8 at recovery for six results: the surface sample (120), the materials study (100), Mystery Goo (40), the temperature scan (32), the EVA report (32) and the crew report (20). Flight start was 135.3, so the two world firsts added 2.0.
- **Reputation:** 336 at lift-off, 339.8 after the two firsts (+3.8) by the server's record.
- **Delta-v left:** 2,112 m/s after the landing; 908 m/s in the 15 km orbit.
- **Crew G budget:** 2,199 on the entry (3.7 % of the 60,000 limit; bar 51,000), peak 8.2 g per frame. Climb: budget 0, peak 2.78 g.
- **Heat at entry:** the hottest part was the heat shield at 62.3 % of its limit: 2,056 K = 1,783 °C = 3,242 °F, a direct reading, against a limit of 3,300 K = 3,027 °C = 5,480 °F. The pod skin reached about 540 K = 267 °C = 513 °F, 25 % of its 2,200 K limit. Ablator 141.1 of 200 left.
- **Electric charge:** the pod held 50 of 50 on the surface before the walk, 117 of 250 across the pod and batteries afterward, and 48.4 of 50 at splashdown.
- **Jebediah Kerman afterward:** level 1, experience 7 of the 8 needed for level 2, available for another flight. The four new astronauts, at level 0, have not flown.

### Program funds, from the server's record

Every change of funds the server recorded around this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Astronaut Complex level 2 | -K$75,000 | Y1 D118 02:56 |
| Research and Development level 2 | -K$451,000 | Y1 D118 02:56 |
| Four new astronauts (K$62,113, K$71,031, K$79,054, K$86,345) | -K$298,543 | Y1 D118 02:56 |
| Rolling B3C6 out to the pad | -K$37,401 | Y1 D118 03:02 |
| First-time award (Surface EVA, Mun) | +K$12,480 | Y1 D120 00:54 |
| First-time award (Flag Plant, Mun) | +K$12,480 | Y1 D120 00:55 |
| Recovery of B3C6 | +K$756 | Y1 D121 02:29 |
| **Net for the flight, without the buildings and the hires** | **-K$11,685** | |

Funds were K$838,896 at lift-off (after the roll-out) and K$864,612 after the recovery. The warps, the capture and the landing changed nothing: no payment arrived while time was warped, and no award came with the landing.

## What we learned in the simulator

The same profile was flown first in the simulator, and the rehearsal found what the live flight then confirmed.

- **The abort set.** On the pad, three aborts with the escape system at 80 % thrust gave crew G budgets of 41,508, 41,239 and 40,170 (peaks 16.6 to 16.8 g, apex about 120 m above the ground, parachutes fully open about 113 m above the ground, touchdown 0.0 to 1.7 m/s), against a bar of 51,000. A second pilot's three gave 41,523, 41,459 and 41,444. Aborts without the escape system, after it is jettisoned at 30 km, were flown at 35 km (budget 2,414) and 50 km (2,125), with the pod separated alone, turned shield-first, and landing at 3.8 m/s on its parachutes.
- **The surface walk.** On a copy of the lander standing on a 6.4 degree slope, the crew report and the three descent-stage instruments ran from the pod and were collected into it, the hatch was clear, the EVA report, the surface sample and the flag were done, and the kerbal boarded again by jetpack: about 133 s on the surface, no fall, no slide, no propellant used outbound.
- **Two findings from that rehearsal.** The hatch is 8.7 m above the ground and the lander has no ladder, so the kerbal lets go of the hatch ladder, comes to rest on the lander's own structure and walks off. And right after boarding, the first stage command was refused (staging locked) and the ascent program then flew with the descent stage still attached. The live flight therefore waited 35 s after boarding and read the part count fall from 32 to 10 before starting the ascent.
- **The uncrewed run on the server.** B3U12, the same stack with a probe core, flew the whole profile with every bar met, landed on a 7.6 degree slope, and was recovered before B3C6 was built.

## Anomalies in the live flight, and lessons learned

- **One tumble on the surface.** After letting go of the ladder, Jebediah Kerman fell into one brief tumbling phase, a low-gravity drop off the structure 5.2 m from the stack. No damage was seen, and the kerbal got up and walked on. The lander has no ladder to the ground; a ladder on the next lander is the fix noted.
- **The return window.** From a 15 km Mun orbit the first two return windows landed on land, so the third, 2.75 h later, was taken. The aim burn that followed cost 2.25 m/s. Plan the sea window before the lift-off.
- **The touchdown point drifted.** The aimed splashdown at latitude -0.08, longitude 167.77 became latitude -0.056, longitude 166.033: about 18 km west of the aim, the same westward drift as in earlier flights. Keep slack for it.
- **The decoupler above the pod.** The TD-12 that carried the escape system stayed on the pod top (state "decoupled") through the whole flight and the entry, and survived with the shield on the pod. No action needed.
- **The transfer needed a workaround.** Every maneuver node ran with an explicit warp to about 5 min before it and then `execute_node warp=false`, as the workaround for R4-394.
- **Surface science offer after the flight.** The offers "Science data from surface of the Mun" and "Bring Green Sandstone back" appeared on the board only after the flight, so no award was lost; the flight completed none of the offers that were open before it.
- **Warp turns and alarms worked for Jack G.** The shared clock named Jack G in each warp turn and in the burn alarm set before every burn.
- No new numbered issue was filed for this mission in the records read.

**What comes next:** Jebediah Kerman needs 1 more experience for level 2; the four new astronauts have not flown; the next lander gets a ladder.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-14-b3c6-on-the-mun.png" alt="Jebediah Kerman standing beside the lander B3C6 on the dark surface of the Mun">
  <figcaption>Jebediah Kerman beside B3C6 on the Mun, during the surface walk. The lander stands on its legs on the slope.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-14-b3c6-splashdown.png" alt="The pod of B3C6 floating on the sea after splashdown">
  <figcaption>The pod on the sea after splashdown, with Jebediah Kerman aboard, shortly before recovery.</figcaption>
</figure>
