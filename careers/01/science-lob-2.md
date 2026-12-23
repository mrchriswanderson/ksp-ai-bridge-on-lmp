---
layout: page
title: "Career 1, step 11: Science Sounding 2"
permalink: /careers/01/science-lob-2/
---

# Step 11: Science Sounding 2

- **Flown:** 2026-12-23, success: recovered at 13:02:49 UTC (05:02:49 PST on 23 December; Kerbin Year 1, Day 13, 05:03) with +58.6 science; 2 contracts completed
- **Craft flown:** [Science Sounding 2, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Science-Lob-2-v1.craft) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Margaret H, in a live flight, 2026-12-23, 12:52 to 13:03 UTC (04:52 to 05:03 PST on 23 December); on the Kerbin calendar, lift-off at Year 1, Day 13, 04:46 and recovery at Year 1, Day 13, 05:03
- **Before this:** [Step 10b: the Minmus orbiter](/ksp-ai-bridge-on-lmp/careers/01/minmus-orbiter/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them. [Kerbin dates](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) are the Kerbin calendar, read from the mission clock in the flight record: "Y1 D13 04:46" means Year 1, Day 13, 04:46 (a Kerbin day has 6 hours and a year 426 days). This flight had almost no warp, so the two clocks ran side by side. A Kerbin date in a flight log is the flying player's own clock; elsewhere it is the newest time on the server. The two agree, except for the moments after another player's warp before this player has caught up.

## Mission objective

Earn new science from subjects no earlier flight had taken, and finish two part-test [contracts](https://wiki.kerbalspaceprogram.com/wiki/Contract) on the same flight:

- **Test [TD-12](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) Decoupler landed at [Kerbin](https://wiki.kerbalspaceprogram.com/wiki/Kerbin)** (contract id f9015fbd): stage a TD-12 decoupler on the ground. Reward K$4,725, 1 science and 0.9 reputation. (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)
- **Test Heat Shield (1.25m) at the Launch Site** (contract id e4131ad6): test the 1.25 m [heat shield](https://wiki.kerbalspaceprogram.com/wiki/Heat_Shield_%281.25m%29) on the pad. Reward K$4,725, 1 science and 0.9 reputation.
- **Science from a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket)**, all of it recovered: Materials Study in space near Kerbin, Materials Study flying at Kerbin, Temperature Scan over the Grasslands, and Atmospheric Pressure Scan flying at Kerbin. The values read before launch were 25, 17.5, 5.6 and 8.4, together 56.5.

## The vehicle, and why

**[Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/crafts/science-sounding-2/)** is [Science Orbiter 1](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/) and [TD-12 Test Sounding](/ksp-ai-bridge-on-lmp/careers/01/td12-lob/) changed for four readings and a spare decoupler (30 parts, 16.28 metric tons, K$16,485 by the build tool; [delta-v](https://wiki.kerbalspaceprogram.com/wiki/Delta-v) 3,792 m/s in vacuum; the build tool calls it "barely stable", with the air's push 0.23 m behind the center of mass; no clipping warning). From the top:

| Part | Role |
| --- | --- |
| [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core, [Small Inline Reaction Wheel](https://wiki.kerbalspaceprogram.com/wiki/Small_Inline_Reaction_Wheel) | Control, and a way to point the craft |
| SC-9001 [Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.) A, with a PresMat [Barometer](https://wiki.kerbalspaceprogram.com/wiki/PresMat_Barometer) | Science A: Materials Study in space. The barometer reads the air on the way down |
| 2 x [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) radial parachutes | A symmetric pair, at 0 and 180 degrees |
| SC-9001 Science Jr. B, with a [2HOT](https://wiki.kerbalspaceprogram.com/wiki/2HOT_Thermometer) thermometer and a [Z-100](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) battery | Science B: Materials Study and Temperature Scan under the parachutes; the battery supplies the charge |
| A spare TD-12 decoupler | The one staged on the ground for the contract. It sits below Science Jr. B |
| 1.25 m heat shield, TD-12 decoupler | The entry end of the probe, and the pod decoupler |
| 5 x [FL-T200](https://wiki.kerbalspaceprogram.com/wiki/FL-T200_Fuel_Tank) tanks, the LV-T45 [Swivel](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine) | The second stage |
| TD-12 decoupler, BACC [Thumper](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster) (limited to 85 %) | The first stage, fired alone |
| 4 AV-T1 [winglets](https://wiki.kerbalspaceprogram.com/wiki/AV-T1_Winglet) on the Thumper, 6 on the lowest tank | Keep the stack straight |

**Why this craft.** The Kerbin subjects "in space near Kerbin" (taken at about 100 km on the way up), "flying at Kerbin", "over the Grasslands" and the barometer reading were still untouched in this save, so one sounding flight that had already been proven in a live flight could earn all of them. The spare TD-12 lets the same flight complete the "TD-12 landed at Kerbin" contract.

**What changed from [Science Orbiter 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/science-orbiter-1/) and [TD-12 Test Sounding](/ksp-ai-bridge-on-lmp/careers/01/crafts/td12-test-sounding/).** The [Mystery Goo](https://wiki.kerbalspaceprogram.com/wiki/Mystery_Goo%E2%84%A2_Containment_Unit) and two [basic fins](https://wiki.kerbalspaceprogram.com/wiki/Basic_Fin) came out. A second Science Jr., the barometer and the spare TD-12 went in, which is 30 parts again. The extra instruments cost delta-v: after the ascent cut-off 574 m/s were left, against 698 m/s on Science Orbiter 1.

**Options tried in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/).**

- **Spare decoupler above both instruments (run 1).** Staged after touchdown, it threw off 9 parts, both Science Jr. units and all their data. A recovery would have lost the science. In run 2 the spare sits below Science Jr. B and above the shield: staged on the ground, only the decoupler and the shield came off (11 to 9 parts, 1.05 to 0.72 metric tons), and every instrument kept its data.
- **Cut-off by a wait and a separate throttle call (run 1).** The apoapsis overshot to 303 km and the landing fell on mountains. In run 2 the whole ascent is a flight plan, with the cut-off at 265.23 km and 575 m/s left.
- **Aim burns.** In run 2 three nodes (85, 40 and 50 m/s, 175 m/s in all) moved the landing from the Highlands to the Grasslands.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-11-science-lob-2-vab-side.png" alt="Science Sounding 2 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Science Sounding 2 in the Vehicle Assembly Building, side view.</figcaption>
</figure>

Craft file: [Science-Lob-2.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Science-Lob-2.craft) (save it as `Science Lob 2.craft` in your save's `Ships/VAB` folder). (The craft kept its first name in the save's files, from before we called these flights soundings.)

## What it takes to build it

| | Science Sounding 2 |
| --- | --- |
| Total cost | K$16,485 by the build tool, paid at roll-out; K$6,926 comes back at recovery |
| Research | 153 science: Engineering 101 (5), Basic Rocketry (5), Survivability (15), Basic Science (45), General Rocketry (20; BACC Thumper and FL-T200 tanks), Flight Control (45; reaction wheel), Stability (18; winglets). No new research was bought for this craft |
| Buildings | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) level 1 at its limit (30 parts); [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 1 (16.28 metric tons of 18). [Mission Control](https://wiki.kerbalspaceprogram.com/wiki/Mission_Control) level 2 and [Tracking Station](https://wiki.kerbalspaceprogram.com/wiki/Tracking_Station) level 2 for the aiming burn (a [maneuver node](https://wiki.kerbalspaceprogram.com/wiki/Maneuver_node)) |
| Also needed | No crew. The two part-test contracts accepted before launch. The multiplayer parts check refused 0 parts |

## Flight profile

1. Before launch, test the heat shield on the pad with the part action `Run Test`. The "Launch Site" contract completes at once. A part-menu button does the test here; [staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) does not.
2. The whole ascent is one flight plan: the Thumper out at 49.5 seconds; the Swivel at 70 % throttle until the apoapsis passes 265,000 m (cut-off at 139.3 seconds, apoapsis 265.26 km, 574 m/s left).
3. On the way up, wait for an altitude above 120,000 m, then take Science Jr. A with a **tool call** (`ksp_science run`) and close its doors. It was taken at 100,039 m in the live flight. Do not take it with a flight plan step of type `science` (see [R4-390](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/5) below): a plan step that runs an experiment is `science_run`.
4. Warp to the apoapsis (announced in the chat). One prograde node of 175 m/s, about 20 seconds ahead, aims the fall. Read the landing with `ksp_land` and `predict=true` after the burn: it showed the Grasslands at -0.092 / -77.22, ground at 728 m.
5. `ksp_land` with `deorbit=false` and `stage=true`: the pod decoupler fires before the entry and the shield is held forward.
6. Under the parachutes, at 130 m/s, about 5.8 km above sea level and 5.1 km above the ground, take the three flying readings with three `ksp_science run` calls: Science Jr. B, the 2HOT and the barometer. Wait until the speed is below 130 m/s first. That wait ends on every flight event, so repeat it if it ends early.
7. After touchdown press `stage` twice (`ksp_control stage=true`). The first press fires the parachute stage, which does nothing because the chutes are already cut. The second fires the spare TD-12: the decoupler and the shield come off, and the contract completes.
8. Recover the craft and read the science.

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. One flight plan, `sci-lob-2-ascent-server`, flew the ascent. It had eight steps: (1) control: stage the Thumper; (2) attitude: pitch 90, heading 270; (3) wait for an altitude above 400 m; (4) attitude: pitch 89, heading 270; (5) wait for the Thumper to burn out (thrust below 5); (6) control: throttle 70 % and stage the Swivel; (7) wait for an apoapsis above 265,000 m; (8) control: throttle 0. Everything else was a tool call. The flight record keeps each step and its result; the plan text itself was not saved.

| Flight time (s) | Command | What happened | When (UTC / PST / Kerbin) |
| --- | --- | --- | --- |
| before lift-off | `ksp_part_action` Run Test (heat shield) | "Test Heat Shield (1.25m) at the Launch Site." completes: +K$4,725, +1 science, +0.9 reputation | UTC 12:52:48<br>PST 23 Dec 04:52:48<br>Y1 D13 04:46 |
| 0 | Plan steps 1 and 2 | Stage 4: the Thumper lights (30 parts, 16.28 metric tons); pitch 90, heading 270. Lift-off | UTC 12:52:58<br>PST 23 Dec 04:52:58<br>Y1 D13 04:46 |
| 12.8 | Plan steps 3 and 4 | An altitude above 400 m reached; pitch 89, heading 270 | UTC 12:53:11<br>PST 23 Dec 04:53:11<br>Y1 D13 04:46 |
| 49.5 | Plan steps 5 and 6 | The Thumper has burned out; throttle 70 % and stage 3: six parts come off (decoupler, the Thumper, four winglets) and the Swivel lights (24 parts, 8.44 metric tons) | UTC 12:53:48<br>PST 23 Dec 04:53:48<br>Y1 D13 04:47 |
| 139.3 | Plan steps 7 and 8 | Apoapsis above 265,000 m; throttle 0. Plan done. Flying to [sub-orbital](https://en.wikipedia.org/wiki/Sub-orbital_spaceflight) | UTC 12:55:17<br>PST 23 Dec 04:55:17<br>Y1 D13 04:48 |
| not recorded | `ksp_science run`, then Close Doors | Science Jr. A: "Materials Study while in space near Kerbin", taken at 100,039 m on the way up, value if recovered 25 | UTC not recorded<br>PST not recorded<br>not recorded |
| 170 to 389 | Warp | 50 times on rails, 5 s real, 3 min 40 s of Kerbin time | UTC 12:55:48 to 12:55:53<br>PST 23 Dec 04:55:48 to 04:55:53<br>Y1 D13 04:49 to 04:52 |
| 423.5 | `ksp_node` and execute | The aiming node: 175 m/s prograde, 17 s ahead | UTC 12:56:02<br>PST 23 Dec 04:56:02<br>Y1 D13 04:53 |
| 447 | Program ended | Burn done: 175 m/s, residual 0.019 m/s. Orbit apoapsis 270.7 km, periapsis -595.3 km (a sounding flight that falls into the atmosphere) | UTC 12:56:26<br>PST 23 Dec 04:56:26<br>Y1 D13 04:53 |
| 454 | `ksp_land` with `deorbit=false` and `stage=true` | The atmospheric landing program started | UTC 12:56:32<br>PST 23 Dec 04:56:32<br>Y1 D13 04:53 |
| 456 to 619 | Warp | 50 times on rails, 4 s real, 2 min 43 s of Kerbin time | UTC 12:56:34 to 12:56:38<br>PST 23 Dec 04:56:34 to 04:56:38<br>Y1 D13 04:53 to 04:56 |
| 644.5 | Staging | Stage 2 fired before the entry: the part below the parachutes dropped (24 parts before) | UTC 12:56:39<br>PST 23 Dec 04:56:39<br>Y1 D13 04:57 |
| 669.6 | Situation | Enters the atmosphere at 1,551 m/s; 3 times physics warp for 22 s of Kerbin time | UTC 12:57:04<br>PST 23 Dec 04:57:04<br>Y1 D13 04:57 |
| 711 | Parachutes | Two Mk2-R parachutes out at 11,137 m and 384 m/s (7.5 g) | UTC 12:57:31<br>PST 23 Dec 04:57:31<br>Y1 D13 04:58 |
| not recorded | `ksp_science run` three times | The three flying readings at 130 m/s, 5,801 m above sea level, 5,076 m above the ground, over the Grasslands: Materials Study 17.5, Temperature Scan 5.6, Atmospheric Pressure Scan 8.4 | UTC not recorded<br>PST not recorded<br>not recorded |
| 776.5 | Parachutes | Fully deployed at 95 m/s and 997 m above the ground; open at 3.8 m/s | UTC 12:58:36<br>PST 23 Dec 04:58:36<br>Y1 D13 04:59 |
| 1,005 | Parachutes | Cut at 728 m above sea level (3 m above the ground) | UTC 13:02:25<br>PST 23 Dec 05:02:25<br>Y1 D13 05:03 |
| 1,007 | Situation, `stage` | Landed. Stage 1 fired: "nothing separated, deployed or ignited" (the parachutes were already cut) | UTC 13:02:27<br>PST 23 Dec 05:02:27<br>Y1 D13 05:03 |
| 1,008 | `stage` | Stage 0: two parts come off (TD-12 decoupler, heat shield; 11 to 9 parts, 1.05 to 0.72 metric tons). "Test TD-12 Decoupler landed at Kerbin." completes: +K$4,725, +1 science, +0.9 reputation | UTC 13:02:28<br>PST 23 Dec 05:02:28<br>Y1 D13 05:03 |
| 1,011 | Program ended | Landed at -0.089 / -77.217 (Grasslands, 728 m above sea level), 3.6 m/s, peak 13.0 g | UTC 13:02:31<br>PST 23 Dec 05:02:31<br>Y1 D13 05:03 |
| after | Recovery | Recovered: +K$6,926 and the science aboard | UTC 13:02:49<br>PST 23 Dec 05:02:49<br>Y1 D13 05:03 |

## Mission results

- **Contracts:** 2 completed. "Test Heat Shield (1.25m) at the Launch Site" (id e4131ad6) completed on the pad at 12:52:48 (04:52:48 PST on 23 December; Y1 D13 04:46). "Test TD-12 Decoupler landed at Kerbin" (id f9015fbd) completed at 13:02:28 (05:02:28 PST; Y1 D13 05:03), when the spare TD-12 was staged on the ground.
- **Ascent:** apoapsis 265.26 km, 574 m/s left (the plan was to stay between 255 and 275 km with at least 520 m/s).
- **Aim:** one burn of 175 m/s, then the prediction read after it. The landing was on the Grasslands, at -0.089 / -77.217, where the prediction (-0.092 / -77.22) had put it.
- **Touchdown:** 3.6 m/s (the limit we set was 5 m/s). Max q 47.2 kPa; peak g 13.0, a probe's profile.
- **[Heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature):** the hottest part in the flight record was the 1.25 m heat shield during the entry, at 12:57:19 UTC (04:57:19 PST, Y1 D13 04:57): about 1,499 °C (2,730 °F, 1,772 K), 53.7 % of the part's limit (limit 3,027 °C / 5,480 °F), from the percentage. (Temperatures marked "from the percentage" are the logged percentage times the part's limit; the flight record keeps only the percentage, and the part is the one the flight's logs name as hottest.) The airstream lines show Science Jr. at 25 °C (77 °F, 298 K), against its limit of 927 °C (1,700 °F, 1,200 K). No part was lost.
- **Science per experiment**, all recovered:

| Experiment and subject | Recovered |
| --- | --- |
| Materials Study, in space near Kerbin (Science Jr. A) | 25 |
| Materials Study, flying at Kerbin (Science Jr. B) | 17.5 |
| Temperature Scan, flying over Kerbin's Grasslands (2HOT) | 5.6 |
| Atmospheric Pressure Scan, flying at Kerbin (barometer) | 8.4 |
| Two contract rewards | 2 |

- **Program totals: funds, science and reputation:** K$661,487 / 7.9 / 167.9 at the start of the flight record; K$677,863 / 66.5 / 169.7 at the end. Science: +58.6 (+2 from the two contracts, then +56.5 at recovery, shown as 56.6 by rounding in the read-outs).
- **Afterwards:** 45 science was spent on a new research node (General Construction) at 13:03:53 UTC (05:03:53 PST on 23 December; Y1 D13 05:04), taking science to 21.5.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. The two players share one budget, so the total in the read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (UTC / PST / Kerbin) |
| --- | --- | --- |
| Contract advance (accepted before the launch) | +K$1,800 | UTC 12:52:15<br>PST 23 Dec 04:52:15<br>Y1 D13 04:45 |
| Rolling the craft out to the pad | -K$16,485 | UTC 12:52:39<br>PST 23 Dec 04:52:39<br>Y1 D13 04:45 |
| Contract reward (heat shield test at the launch site) | +K$4,725 | UTC 12:52:48<br>PST 23 Dec 04:52:48<br>Y1 D13 04:46 |
| Contract reward (TD-12 landed at Kerbin) | +K$4,725 | UTC 13:02:28<br>PST 23 Dec 05:02:28<br>Y1 D13 05:03 |
| Recovering Science Sounding 2 | +K$6,926 | UTC 13:02:46<br>PST 23 Dec 05:02:46<br>Y1 D13 05:03 |
| Contract advance (the new contract, see below) | +K$1,800 | UTC 13:02:56<br>PST 23 Dec 05:02:56<br>Y1 D13 05:03 |
| **Net for the step** | **+K$3,491** | |

New contract accepted after the recovery: **Test Heat Shield (1.25m) landed at Kerbin**. It needs a landing with the 1.25 m shield and its Run Test button there, which a science sounding flight flies.

## What we learned in the simulator

- **Where the spare decoupler sits decides what survives.** Above the instruments, one stage after touchdown threw away every reading. Below them and above the shield, only the shield leaves. We moved it.
- **R4-390: a flight plan step of type `science` only reads the science status; it does not run the experiment.** It was found in run 2: the step ended "done" with the instrument still "ready", so Science Jr. A was taken by a tool call on the way down. The step that runs an experiment is `science_run`. The tool text lists `science_run`, and `science` is the bridge's read command, which a plan step passes through. The issue is low and open for the next release, r5. Our rule: take the science with tool calls, or use `science_run` in a plan.
- **A heavier craft shifts the landing.** The extra instruments leave 575 m/s instead of 698, and the apoapsis decides where the sounding flight lands (303 km landed on mountains). We read `ksp_land` with `predict=true` after each aiming burn.
- **`ksp_land` fires only the decoupler stage.** The chutes open by their own action, so the parachute stage is still waiting on the ground and needs an extra `stage` press.
- **The live flight repeated the simulator result:** apoapsis 265.26 against 265.23 km, 574 against 575 m/s left, touchdown 3.6 against 3.8 m/s, peak g 13.0 against 13.28, max q 47.2 against 48 kPa. The aim differed: the live flight needed one 175 m/s burn where the simulator used three (85, 40 and 50), and landed one degree east of the simulator result.

## Anomalies in the live flight, and lessons learned

Nothing went wrong in the live flight.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-11-science-lob-2-pad.png" alt="Science Sounding 2 on the launch pad in daylight">
  <figcaption>Science Sounding 2 on the pad, just before lift-off.</figcaption>
</figure>
