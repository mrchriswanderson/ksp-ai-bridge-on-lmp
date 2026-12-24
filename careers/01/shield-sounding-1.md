---
layout: page
title: "Mission 23: Shield Sounding 1"
permalink: /careers/01/shield-sounding-1/
---

- **Flown:** success: lift-off Y1 D14 01:12, splashed down and recovered at Y1 D14 01:23; 1 contract completed, 1 first-time award
- **Craft flown:** [Shield Sounding 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/shield-sounding-1/), v1 (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight; lift-off at Y1 D14 01:12 and recovery at Y1 D14 01:23
- **Before this:** [Mission 22: Sounding Flight 1](/ksp-ai-bridge-on-lmp/careers/01/sounding-flight-1/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29); how they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). A Kerbin day has 6 hours and a year 426 days. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight log.

## Mission objective

Test a 1.875 m heat shield splashed down at [Kerbin](https://wiki.kerbalspaceprogram.com/wiki/Kerbin), on a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket) to the edge of space. The contract is "Test Heat Shield (1.875m) splashed down at Kerbin". A splashdown in Kerbin's sea was also a candidate for a first-time award.

## The vehicle, and why it was chosen

**Shield Sounding 1** is a 27-part, two-stage probe of 17.165 metric tons, K$15,205 by the build tool. No crew. From the top: a [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core and a small reaction wheel, a science unit, the 1.875 m heat shield, a decoupler, five fuel tanks and a [Swivel](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine), a second decoupler and a [Thumper](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster), with 2 parachutes, a battery and a thermometer. AV-R8 winglets steady it: 4 on the Thumper and 6 on the lowest tank.

**Why this craft.** It is the earlier sounding flight with the 1.25 m shield changed for the 1.875 m one. The big shield needs the larger AV-R8 winglets: with the smaller AV-T1 winglets the build tool called the craft unstable, and three more parts did not fit. The Mystery Goo and the barometer were left out, because the Goo clipped the big shield and the water subjects were already taken. For the full stack the build tool still read "unstable" by 0.15 m, but only for the Thumper stage, which ends at about Mach 1, below the line where the instability starts; the second stage read stable.

**Options tried in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/).** One rehearsal flew east with a cut-off at an apoapsis of 60,800 m. It splashed down at 3.4 m/s with a peak of 6.0 g and was recovered from the water. The nose stayed at most 8 degrees off the airflow, with no tumble. The simulator has no contract for this test, so its shield menu had no `Run Test`.

## What it takes to build it

| | Shield Sounding 1 |
| --- | --- |
| Total cost | K$15,205 by the build tool, paid at roll-out |
| Research | Not recorded for each part. Every part was available on the live career server when the craft was built |
| Buildings | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) level 1 (27 parts of 30); [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 1 (17.165 metric tons of 18) |
| Also needed | No crew. The contract accepted before launch |

## Flight profile

1. The whole ascent is one flight plan, flown east: stage the Thumper, pitch 90 and heading 90, wait for an altitude above 400 m, pitch 82, wait for the Thumper to burn out, stage the Swivel at full throttle, wait for an apoapsis above 60,800 m, throttle 0. 1,013 m/s were left.
2. Warp to the apoapsis. The first call stopped early, with the warp still running, and a second call finished it.
3. Read the landing with `ksp_land` and `predict=true`: the prediction was -72.292, in the sea, so no aim burn was needed.
4. Parachutes out at 17.6 km and 439 m/s (3.9 g); fully open 997 m above the water at 83 m/s.
5. After the splashdown, the part action `Run Test` on the shield completes the contract at once. Recover the craft from the water.

## Flight log, command by command

MET is in seconds after lift-off. One flight plan flew the ascent. Everything else was a tool call.

| MET (s) | Command | What happened | When (Kerbin) |
| --- | --- | --- | --- |
| 0 | Flight plan | Stage the Thumper; lift-off (27 parts, 17.165 metric tons) | Y1 D14 01:12 |
| not recorded | Flight plan | Apoapsis above 60,800 m; throttle 0. 1,013 m/s left | not recorded |
| not recorded | Warp | Warp to the apoapsis; the first call stopped early, the second finished it | not recorded |
| not recorded | Parachutes | Out at 17.6 km and 439 m/s (3.9 g); fully open 997 m above the water at 83 m/s | not recorded |
| not recorded | Splashdown | Splashed down at -0.097 / -72.278 at 4.0 m/s (limit 5 m/s), peak 6.4 g. First-time award "Kerbin" paid: +K$4,800, +1 reputation | Y1 D14 01:23 |
| right after | `ksp_part_action` `Run Test` | "Test Heat Shield (1.875m) splashed down at Kerbin" completes: +K$14,175, +2 science, +3.77 reputation | Y1 D14 01:23 |
| after | Recovery | Recovered from the water: +K$4,823.14, no science | Y1 D14 01:23 |

## Mission results

- **Contract:** 1 completed: the 1.875 m shield test, +K$14,175, +2 science, +3.77 reputation.
- **First-time award:** marked "Kerbin" at Y1 D14 01:23: +K$4,800, +1 reputation. The line carried no name, and it came at the splashdown.
- **Ascent:** cut-off apoapsis 60.8 km, 1,013 m/s left.
- **Splashdown:** 4.0 m/s, peak 6.4 g, in the sea at dusk.
- **Heat:** no hot part. The skin read at most 311 K (38 °C, 100 °F).
- **Science:** 87.1 at the start, 89.1 at the end (+2, from the contract).
- **Next:** science stood 1 short of the 90 needed for Electrics.

### Program funds, from the server's record

Every change of funds the server recorded for this flight. The two Flight Directors share one budget, so the total in the read-outs also moves with the other Flight Director's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the craft out to the pad | -K$15,205 | before lift-off |
| First-time award ("Kerbin") | +K$4,800 | Y1 D14 01:23 |
| Contract reward (1.875 m shield test) | +K$14,175 | Y1 D14 01:23 |
| Recovering Shield Sounding 1 | +K$4,823.14 | Y1 D14 01:23 |
| **Net for the mission** | **+K$8,593.14** | |

## What we learned in the simulator

- The 1.875 m shield needs AV-R8 winglets: with AV-T1 winglets the build tool called the craft unstable. The climb held in the simulator and in the live flight.
- The simulator has no `Run Test` for this contract, so only the live flight could prove it.

## Anomalies in the live flight, and lessons learned

Nothing went wrong, apart from one small stumble: the first call to warp to the apoapsis stopped early and a second call finished it. `Run Test` works on a shield that has splashed down just as it does on one that has landed or stands on the pad. The "world first" line for a splashdown at Kerbin appeared again at this splashdown; the funds show no doubled award.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-shield-sounding-1-splashdown.png" alt="Shield Sounding 1 floating in the sea at dusk after splashdown">
  <figcaption>Shield Sounding 1 in the sea after splashdown at dusk.</figcaption>
</figure>
