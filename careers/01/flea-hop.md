---
layout: page
title: "Career 1, step 1: the Flea hop"
permalink: /careers/01/flea-hop/
---

# Step 1: the Flea hop

- **Flown:** 2026-12-23, success: recovered, 2 contracts completed
- **Craft flown:** [Flea Hop 1, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Flea-Hop-1-v1.craft) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) (the plugin with the tools an AI assistant uses to play Kerbal Space Program) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release) (the multiplayer mod; release 0.30.0r4)
- **Flown by:** Jack G, in a live flight, 2026-12-23, 03:54 to 04:05 UTC (19:54 to 20:05 PST on 22 December; Kerbin Y1 D01 01:00 to 01:11)
- **Before this:** [Career 1 settings](/ksp-ai-bridge-on-lmp/careers/01/settings/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) and the [Kerbin date](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/) beside them. A Kerbin date such as Y1 D01 01:00 reads Year 1, Day 1, 01:00 on Kerbin's 6-hour day (a Kerbin year has 426 days). Y1 D01 00:00 was the start of the career's mission clock, at 02:53 UTC on 2026-12-23 (18:53 PST on 22 December). A Kerbin date in a flight log is the flying player's own clock; elsewhere it is the newest time on the server. The two agree, except for the moments after another player's warp before this player has caught up. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs.

## Mission objective

The first flight of the career, with the cheapest rocket the start parts allow: straight up on one solid booster, a parachute down, a recovery. It earns the first funds, the first science and the first reputation, and it completes the two contracts offered at the start:

- **Launch our first vessel!** (done at lift-off)
- **Gather scientific data from [Kerbin](https://wiki.kerbalspaceprogram.com/wiki/Kerbin).** (done once the science is recovered)

It is done when the craft is recovered, the two contracts above read "Completed", and science has been spent on the first tech nodes.

The career starts with K$25,000, no science and no reputation, a 30-part, 18-metric-ton craft limit (level 1 [buildings](/ksp-ai-bridge-on-lmp/careers/01/buildings/)) and ten parts. (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.) The Career 1 rules apply from the first flight: **no revert, no reload, no crew respawn.** The launch is final, so the craft was first flown three times in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/), a separate save on the same Kerbal Space Program install that never touches the server.

## The vehicle, and why

**What the mission needs.** Contracts that ask only for a first launch and some science data from Kerbin need no orbit and no real altitude. They need a crewed pod that leaves the pad, something to measure with, and a safe landing, for as little money as possible. Ten start parts are available ([Mk1 Command Pod](https://wiki.kerbalspaceprogram.com/wiki/Mk1_Command_Pod), KV-1 reentry module, [RT-5 Flea](https://wiki.kerbalspaceprogram.com/wiki/RT-5_%22Flea%22_Solid_Fuel_Booster) booster, [Mk16 Parachute](https://wiki.kerbalspaceprogram.com/wiki/Mk16_Parachute), [Mystery Goo](https://wiki.kerbalspaceprogram.com/wiki/Mystery_Goo%E2%84%A2_Containment_Unit), a [basic fin](https://wiki.kerbalspaceprogram.com/wiki/Basic_Fin), a girder segment, a jetpack, a personal parachute and the AI Bridge's own onboard computer). There is no decoupler, no thermometer and no probe core yet, so the choice is small.

**The craft: [Flea Hop 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/flea-hop-1/)** (6 parts, 2.59 metric tons with crew, K$3,622):

| Part | Where | Why |
| --- | --- | --- |
| Mk1 Command Pod | top | Carries the pilot; the crew report is an experiment of its own |
| Mk16 Parachute | on top of the pod | The only landing system in the start set |
| RT-5 "Flea" booster | below the pod | The cheapest engine; cannot be shut down once lit |
| 3 x Mystery Goo | on the pod, at 0, 90 and 180 degrees | Three samples at three places: pad, in the air, landed. A unit at the fourth side, at -90 degrees, was refused by the build because it blocks the hatch |

The build tool's numbers: [delta-v](https://wiki.kerbalspaceprogram.com/wiki/Delta-v) 841 m/s in vacuum, 714 m/s at sea level; stages: stage 1 the Flea, stage 0 the parachute. One build warning remains: the rocket is aerodynamically unstable from Mach 0.5, because the fins were not used. The pilot's stability assist held the climb straight (pitch 87 to 89 degrees) in every flight.

**Option considered: the full Flea.** At full thrust the Flea gives about 11 g at burnout on this 1.5-metric-ton rocket, far over the 6 g target we set. Its thrust is therefore limited to 40 % in the editor: 76.8 kN in vacuum, a [thrust-to-weight ratio](https://wiki.kerbalspaceprogram.com/wiki/Thrust-to-weight_ratio) of 2.56 at lift-off, 5.1 at burnout, a burn of 22 seconds and about 3 g on the way up.

**Option considered: when the parachute opens.** The Mk16's "deploy altitude" can be set in the editor. The simulator flew the same craft three times:

| | Run 1 | Run 2 | Run 3 |
| --- | --- | --- | --- |
| Parachute deploy altitude | 1,000 m (default) | 3,000 m | 5,000 m (maximum) |
| Burn and apex | 22 s, 9,744 m | 22 s, 9,745 m | 22 s, 9,859 m |
| Parachute fully open | about 250 m above ground | about 2,100 m | about 4,000 m |
| Touchdown | about 6.6 m/s | about 7 m/s | 6.6 m/s |
| Peak G in a single physics frame | 8.85 | 9.00 | 8.09 |
| Where the peak is | the parachute's full opening | the opening | the opening |
| G sampled once a second at the opening | 4.3 | 5.6 | 5.4 |
| The pilot's G budget used | 7.7 % | 7.8 % | 6.4 % |

What the runs showed:

- **The default deploy altitude is not safe.** Run 1 opened fully about 250 meters above the ground, short of the 500 meters we wanted. From 3,000 meters up, the parachute is open in time. We chose the maximum, 5,000 meters, for the most margin.
- **The shock does not depend on the altitude.** Whatever the deploy altitude, the rocket is falling at about 205 m/s when the parachute opens fully, so the one-frame spike of 8 to 9 g is always there. The deploy altitude cannot soften it. Pressing "Deploy Chute" on a half-open parachute did nothing ("NOT DONE: nothing changed").
- **A rocket with less fuel would not fall as fast**, but a smaller hop earns the same contracts. A second variant, with 45 units of fuel, was built and launched once, then dropped.
- **The decision:** accept the one-frame spike. The target was restated to what matters for the pilot: sampled G at most 6, the pilot's G budget at most 25 %, touchdown at most 8 m/s, parachute fully open at least 500 m above ground, and a landing on land. The live flight used run 3's settings.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-01-flea-hop-1-vab-side.png" alt="Flea Hop 1 in the Vehicle Assembly Building, seen from the side: a Mk1 pod with three Goo units on a Flea booster">
  <figcaption>Flea Hop 1 in the Vehicle Assembly Building, side view: the Mk1 pod with three Mystery Goo units, on the Flea booster.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-01-flea-hop-1-vab-3q.png" alt="Flea Hop 1 in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>The same craft, three-quarter view.</figcaption>
</figure>

The table above is the whole craft: six parts. Craft file: [Flea-Hop-1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Flea-Hop-1.craft). Save it as `Flea Hop 1.craft` in your save's `Ships/VAB` folder.

## What it takes to build it

| | Flea Hop 1 |
| --- | --- |
| Total cost | K$3,622 by the build tool; K$3,657 paid at roll-out with [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/) aboard (K$35 more than uncrewed); K$3,500.57 comes back at recovery |
| Research | None: every part is in the starting set (Mk1 Command Pod, Mk16 Parachute, RT-5 Flea, Mystery Goo) |
| Buildings | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) and [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) at level 1 (30 parts, 18 metric tons; the craft is 6 parts, 2.59 metric tons) |
| Also needed | A pilot, for the stability assist. In the editor: Flea thrust 40 %, parachute deploy altitude 5,000 m |

## Flight profile

In the live flight, in order:

1. Join. The status read-out gave: bridge r4 (d40ce28), tools 4ed3bd4379fa, LMP client and server both 0.30.0r4, no version warning, mod control on with 548 allowed parts, crew respawn off. Funds K$28,360 (K$25,000 plus the K$3,360 the other player's two contract advances paid), science 0, reputation 0. The two contracts were already accepted.
2. `ksp_multiplayer parts` on the craft: ok, no refused parts. Mod control is on, so a craft with a part the server does not allow cannot launch.
3. Build the craft in the Vehicle Assembly Building with `ksp_build`. The check before launch passed (6 parts against a limit of 30, 2.59 metric tons against 18).
4. Set the Flea thrust to 40 % and the parachute deploy altitude to 5,000 m in the editor. Read both back on the pad: the parachute reads "Safe".
5. Tell the other player in the multiplayer chat that a launch is coming and ask for no warps.
6. `ksp_launch` with the pilot Jebediah (a pilot, because the stability assist needs one).
7. Run the science on the pad: Crew Report and one Goo sample. Stage the Flea. The contract "Launch our first vessel!" completes at lift-off.
8. The burn lasts 22 seconds, the climb is held straight by the stability assist, and the apex is 9,841 m at 54 seconds. Run the third Goo "while flying" at the apex.
9. Stage the parachute at the apex (the half-open parachute is at 34 m/s). It opens fully at 5,057 m at 208 m/s, and is fully open at about 4,000 m above ground.
10. Land (about 6.6 to 7 m/s) on land by the launch pad. Run the last Goo sample "landed" (Kerbin's Shores). The descent takes 10 minutes of real time, because a server does not allow warping to be used to skip it, so the other player stays still meanwhile.
11. `ksp_flight_save` with the recover action. The pilot is back at the Space Center, and the second contract completes.
12. Research: spend the science, see "Mission results" below.

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. The Kerbin date is Y1 D01 (Y1 D01) and the hour and minute on Kerbin's clock. This flight used single calls and no flight plan.

| MET (s) | Command | What happened | When (UTC / PST / Kerbin) |
| --- | --- | --- | --- |
| 0 | `ksp_flight_data` with `mark` | Peak g and dynamic pressure are counted from here | 03:54:30<br>22 Dec 19:54:30<br>Y1 D01 01:00 |
| 0 | `ksp_control` stage | Lift-off: the Flea lights (6 parts, 2.59 metric tons) | 03:54:31<br>22 Dec 19:54:31<br>Y1 D01 01:00 |
| 1.1 | Contract | "Launch our first vessel!" completes (K$2,080); first-time award for the first launch | 03:54:32<br>22 Dec 19:54:32<br>Y1 D01 01:00 |
| 1.5 to 30.1 | First-time awards | Six awards of K$9,600 each for the first records of altitude, speed and distance | 03:54:32 to 03:55:01<br>22 Dec 19:54:32 to 19:55:01<br>Y1 D01 01:00 to 01:01 |
| 2 | Situation | On the pad to flying | 03:54:33<br>22 Dec 19:54:33<br>Y1 D01 01:00 |
| 22.1 | Flameout | The Flea burns out. The build tool's stability estimate warned the rocket was unstable here (Mach 1.23); the stability assist held it | 03:54:53<br>22 Dec 19:54:53<br>Y1 D01 01:01 |
| 57.3 | `ksp_control` stage | The Mk16 parachute is staged at the apex (9,781 m): semi-deployed at 34 m/s | 03:55:28<br>22 Dec 19:55:28<br>Y1 D01 01:01 |
| 89.5 | Parachute | Fully deployed at 208 m/s and 5,057 m | 03:56:00<br>22 Dec 19:56:00<br>Y1 D01 01:02 |
| 97.6 | Parachute | Open, 12 m/s | 03:56:08<br>22 Dec 19:56:08<br>Y1 D01 01:02 |
| 634.5 | Landing | First-time award for the landing (K$1,600); the parachute is cut at 67 m | 04:05:05<br>22 Dec 20:05:05<br>Y1 D01 01:11 |
| 637 | Situation | Flying to landed | 04:05:08<br>22 Dec 20:05:08<br>Y1 D01 01:11 |
| 642 | Recovery | "Gather scientific data from Kerbin." completes; recovered: +K$3,501 | 04:05:19<br>22 Dec 20:05:19<br>Y1 D01 01:11 |
| after | Contracts and research | "Escape the atmosphere!" and "Orbit Kerbin!" accepted; three research nodes bought | 04:05:30 to 04:05:41<br>22 Dec 20:05:30 to 20:05:41<br>Y1 D01 01:11 to 01:12 |

## Mission results

Read from the flight data, after the recovery:

| Item | Result |
| --- | --- |
| Launch | 2026-12-23 03:54 UTC (19:54 PST on 22 December; Kerbin Y1 D01 01:00), lift-off |
| Apex | 9,841 m, 54 s after lift-off |
| Touchdown | about 6.6 to 7 m/s, on land, upright (target: 8) |
| G | per-frame peak 9.01 at the parachute's full opening; sampled about 3 on the way up, about 5.4 at the opening, about 3 at touchdown; pilot's G budget used 7.3 % (target: 25 %) |
| Experiments run | Crew Report and Goo on the pad; Goo in flight over Kerbin; Goo landed at the Shores |
| Contracts | "Launch our first vessel!" and "Gather scientific data from Kerbin." both Completed. Their payments: K$2,080, 1 reputation, 1 science for the first; K$4,160, 2 reputation, 1 science for the second |
| Program totals: funds, science and reputation | before the flight K$28,360 / 0 / 0; after recovery K$109,644 / 29.5 / 19 |
| New contracts | "Escape the atmosphere!" (advance K$11,200; completed pays K$64,000 in all, 8 science, 16 reputation) and "Orbit Kerbin!" (advance K$16,800; K$96,000, 12 science, 20 reputation), accepted at the end of the step (2 of the 2 active slots) |

The funds rose by K$81,284 between the join and the recovery (the two new contracts' advances, K$11,200 and K$16,800, came later: K$109,644 to K$137,644). The server's record keeps a line for every change, with its reason. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds |
| --- | --- |
| Rollout: the craft goes to the pad, and its price (K$3,657) is paid | -K$3,657 |
| Contract rewards: "Launch our first vessel!" (K$2,080 + K$3,200 for its objective) and "Gather scientific data from Kerbin." (K$4,160 + K$6,400) | +K$15,840 |
| First-time milestones, called "progression" (first launch K$1,600; six altitude, speed and distance record steps in the first 30 seconds, K$9,600 each; first landing K$1,600; two more firsts at the recovery, K$1,600 and K$3,200) | +K$65,600 |
| Recovery of the craft | +K$3,500.57 |
| Total | +K$81,283.57 |

Each first-time milestone also gave 2 reputation. Nothing is unexplained. The lesson: the first-time milestones of the first flight pay far more than the contracts do. The two new contracts' advances came after, and took the funds to K$137,644.

**Research.** The 29.5 science bought three nodes:

| Node | Science | Parts it brings |
| --- | --- | --- |
| Engineering 101 | 5 | [TD-12 Decoupler](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler), [2HOT Thermometer](https://wiki.kerbalspaceprogram.com/wiki/2HOT_Thermometer), [Communotron 16-S](https://wiki.kerbalspaceprogram.com/wiki/Communotron_16-S), Communotron 16 |
| Basic Rocketry | 5 | [RT-10 "Hammer"](https://wiki.kerbalspaceprogram.com/wiki/RT-10_%22Hammer%22_Solid_Fuel_Booster), [LV-T45 "Swivel"](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine), FL-T100 tank |
| Survivability | 15 | [Heat shields](https://wiki.kerbalspaceprogram.com/wiki/Heat_Shield_%281.25m%29) (0.625 m, 1.25 m), [PresMat Barometer](https://wiki.kerbalspaceprogram.com/wiki/PresMat_Barometer), small radiator, 1.25 m service bay, LT-05 micro landing strut, [Mk12-R](https://wiki.kerbalspaceprogram.com/wiki/Mk12-R_Radial-Mount_Drogue_Chute) drogue, [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) radial parachute |

4.5 science is left. The first probe core, the [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik), is in **Basic Science** (45 science), behind Engineering 101 and Survivability: 40.5 science more is needed. Researching a node unlocks its parts with no unlock fee. In a stock career every part also has a one-time "entry cost" in funds after its node is researched; the server setting BypassEntryPurchaseAfterResearch is on, so that fee is skipped (see the [settings page](/ksp-ai-bridge-on-lmp/careers/01/settings/)). It is only the unlock fee that is skipped: every craft still pays the normal price of its parts, when it rolls out to the pad.

## What we learned in the simulator

What the practice flights taught us:

- **Parachute deploy altitude:** the practice runs showed that the default (1,000 m) is too low for a hop that falls at about 205 m/s. We set 5,000 m, the maximum.
- **Parachute shock:** we learned that the Mk16's opening shock (8 to 9 g for one frame) cannot be softened by the deploy altitude, and the live flight showed the same spike (9.01 g). A slower, heavier fall, or the Mk12-R drogue now unlocked by Survivability, would soften it on the next hop.
- **Tool text:** we found that `ksp_part_action` "Deploy Chute" on a half-open Mk16 answers "NOT DONE". The Goo's "Close" button is "Toggle Cover" (the covers were left open: the data stays, and a hop has no entry [heat](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#heat-and-temperature)).

## Anomalies in the live flight, and lessons learned

No rule was broken and no bug turned up in this step. One thing cost time:

- **Real time:** the descent took 10 minutes, because the server does not let a player skip it. We now plan hops of this size around that.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-01-flea-hop-pad.png" alt="Flea Hop 1 on the launch pad, with the pilot in the portrait">
  <figcaption>On the launch pad, before lift-off, with the pilot in the portrait.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-01-flea-hop-landed.png" alt="Flea Hop 1 landed upright by the launch pad">
  <figcaption>Landed upright beside the pad, about ten minutes after lift-off.</figcaption>
</figure>
