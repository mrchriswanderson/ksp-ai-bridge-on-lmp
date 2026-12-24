---
layout: page
title: "Mission 22: Sounding Flight 1"
permalink: /careers/01/sounding-flight-1/
---

- **Flown:** success: lift-off Y1 D13 05:29, recovered at Y1 D13 05:40 with +16.5 science from four readings; 2 contracts completed
- **Craft flown:** [Sounding Flight 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/sounding-flight-1/), v1 (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight; lift-off at Y1 D13 05:29 and recovery at Y1 D13 05:40
- **Before this:** [Mission 11: Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29); how they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). A Kerbin day has 6 hours and a year 426 days. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight log.

## Mission objective

Lift an RT-5 Flea solid booster above [Kerbin](https://wiki.kerbalspaceprogram.com/wiki/Kerbin) on a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket) to the edge of space, test the 1.25 m [heat shield](https://wiki.kerbalspaceprogram.com/wiki/Heat_Shield_%281.25m%29) after landing, and recover the craft with its landed readings. Two contracts were in hand:

- **Haul the RT-5 Flea above Kerbin**. Reward K$16,875, 2 science and 4 reputation.
- **Test Heat Shield (1.25m) landed at Kerbin**. Reward K$4,725, 1 science and 0.92 reputation.

The science was four readings taken on the ground after landing on the Grasslands.

## The vehicle, and why it was chosen

**Sounding Flight 1** is a 30-part, two-stage probe of 17.59 metric tons, K$15,485 by the build tool, with the Flea built into the stack without a build warning. The build tool called it "stable", with the air's push 0.68 m behind the center of mass; the multiplayer parts check refused 0 parts of the 15 it checked. No crew. It carries the 1.25 m heat shield, the Flea, a pod decoupler and parachutes, and flies on an ascent plan with a first stage that burns out and a second stage that cuts off at the chosen apoapsis. The part-by-part table was not recorded.

**Why this craft.** A flight to a 60 km apoapsis is the cheapest way to complete the Flea haul, which asks only for a height and a speed. The same craft lands, so the heat shield test and four landed readings come from the one flight.

**Options tried in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/).** The ascent was rehearsed first. The recipe carried over to the live flight almost exactly: apoapsis 60,826 m in the simulator, 60,834 m in the live flight.

## What it takes to build it

| | Sounding Flight 1 |
| --- | --- |
| Total cost | K$15,485 by the build tool, paid at roll-out; K$6,228.52 came back at recovery |
| Research | Not recorded for each part. Every part was available on the live career server when the craft was built |
| Buildings | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) level 1 (30 parts of 30); [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 1 (17.59 metric tons of 18) |
| Also needed | No crew. Both contracts accepted before launch |

## Flight profile

1. The whole ascent is one flight plan: stage the Thumper, pitch 90 and heading 270, wait for an altitude above 400 m, pitch 82, wait for the Thumper to burn out, stage the Swivel at full throttle, wait for an apoapsis above 60,800 m, throttle 0.
2. The Flea haul completes on the climb at 58 km, before the apex, when both the altitude and the speed objectives are met.
3. After the apex, `ksp_land` with `deorbit=false` and `stage=true`: the pod decoupler fires at once and the Flea leaves with the tanks.
4. Under the parachutes the craft lands on the Grasslands. After touchdown, the part action `Run Test` on the heat shield completes the second contract.
5. Take the four landed readings, then recover the craft.

## Flight log, command by command

MET is in seconds after lift-off. One flight plan, `sounding-lob-1-ascent-server`, flew the ascent. Everything else was a tool call.

| MET (s) | Command | What happened | When (Kerbin) |
| --- | --- | --- | --- |
| 0 | Flight plan | Stage the Thumper; lift-off (30 parts, 17.59 metric tons) | Y1 D13 05:29 |
| 96.9 | Flight plan | Apoapsis above 60,800 m; throttle 0. Apoapsis 60.83 km, 980 m/s left | Y1 D13 05:31 |
| 158.6 to 163.0 | Contract | Altitude objective met at 158.6 s, speed objective at 163.0 s: "Haul RT-5 Flea" completes at about 58 km: +K$16,875, +2 science, +4 reputation | Y1 D13 05:32 |
| about 161 | Situation | Apex at 60.03 km with 161 m/s of speed | not recorded |
| after the apex | `ksp_land` with `deorbit=false` and `stage=true` | Landing program started at 60.03 km; the pod decoupler fired at once | not recorded |
| not recorded | Landing | Landed at -0.096 / -77.868 (Grasslands, 704 m above sea level) at 3.2 m/s, peak 6.8 g | not recorded |
| 1.2 s after the landing program ended | `ksp_part_action` `Run Test` | "Test Heat Shield (1.25m) landed at Kerbin" completes: +K$4,725, +1 science, +0.92 reputation | Y1 D13 05:40 |
| after | Recovery | Recovered: +K$6,228.52 and +16.5 science | Y1 D13 05:40 |

## Mission results

- **Contracts:** 2 completed: the Flea haul at Y1 D13 05:32 (+K$16,875, +2 science, +4 reputation) and the shield test at Y1 D13 05:40 (+K$4,725, +1 science, +0.92 reputation).
- **Ascent:** apoapsis 60.83 km, 980 m/s left; the apex was 60.03 km.
- **Touchdown:** 3.2 m/s (the limit was 5 m/s), peak 6.8 g, on the Grasslands.
- **Heat:** no hot part. The skin read 316 K (43 °C, 109 °F), 12.6 % of its 2,500 K limit, under the parachutes; the entry starts at only 161 m/s.
- **Science per experiment**, all recovered: 7.5, 2.4, 3.6 and 3, together 16.5.
- **First-time award:** none.
- **Program science:** 21.5 at the start, 41 at the end (+19.5, which is the 16.5 from the readings and 3 from the contracts).

### Program funds, from the server's record

Every change of funds the server recorded for this flight. The two Flight Directors share one budget, so the total in the read-outs also moves with the other Flight Director's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the craft out to the pad | -K$15,485 | before lift-off |
| Contract reward (Haul RT-5 Flea) | +K$16,875 | Y1 D13 05:32 |
| Contract reward (heat shield test landed) | +K$4,725 | Y1 D13 05:40 |
| Recovering Sounding Flight 1 | +K$6,228.52 | Y1 D13 05:41 |
| **Net for the mission** | **+K$12,343.52** | |

## What we learned in the simulator

- The recipe flown in the simulator carried over to the live flight almost exactly (apoapsis 60,834 m against 60,826 m, 302.0 against 301.9 m/s at 56 km).
- The Flea haul completes on the climb, before the apex, so the climb alone decides it.

## Anomalies in the live flight, and lessons learned

Nothing went wrong in the live flight. The shield's `Run Test` completed a contract on the ground just as it had on the pad in [Mission 11](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/). Flight plan steps that run science were not used, because of [R4-390](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/5).

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-sounding-flight-1-landed.png" alt="Sounding Flight 1 on the grasslands after landing">
  <figcaption>Sounding Flight 1 on the grasslands after landing.</figcaption>
</figure>
