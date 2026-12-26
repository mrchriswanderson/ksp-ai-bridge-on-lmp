---
layout: page
title: "Mission 71: Dust Drone 3 takes the third point of the new survey"
permalink: /careers/01/dust-drone-3-twelfth-flight/
---

# Mission 71: Dust Drone 3 takes the third point of the new survey

- **Flown:** yes, success: a twelfth 20-part uncrewed jet drone of the same design took off from the runway in daylight, flew to the third point of the new temperature survey, came down by parachute upright and whole, and took a surface reading that counted
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the twelfth aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y2 D342 00:09, paid at Y2 D342 00:56
- **Before this:** [Mission 70: Eve Stack 1, the first probe to Eve](/ksp-ai-bridge-on-lmp/careers/01/first-probe-to-eve/)
- **News story:** [A third point of the new survey](/ksp-ai-bridge-on-lmp/news/a-third-point-of-the-new-survey/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days, so Y2 D01 follows Y1 D426. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The server has no line for the landing, so its time was not read; the three warps of the flight add up to 1,111.4 s. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

The survey "Conduct temperature surveys of Kerbin near Dust Drone 3" names measuring points near the area of the earlier drones: [Mission 68](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-tenth-flight/) took Area CCH2 Alpha and [Mission 69](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-eleventh-flight/) took Area CCH2 Beta. Mission 71 took the third point, Area CCH2 Gamma, at latitude -41.67575 and longitude -37.30523. A surface reading taken near the point pays one measuring point, and it counts only if the drone lands close enough.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in the eleven earlier flights: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change. The full parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**Why this craft again.** The drone of Mission 69 stands landed with no parachutes left, so the third point needed a new drone. The method of Missions 68 and 69 had worked twice, and it was flown a fifth time with the same plan.

**The route.** The same as Mission 69: a take-off at 60 percent thrust limit, a cruise at 6,000 m and 250 m/s toward an aim set beside the point, then one prepared sequence for the descent at 80 m/s with the gear down, the thrust limit lowered to 28 percent and the parachutes at the aim.

## What it takes to build it

| | Dust Drone 3 |
| --- | --- |
| Total cost | K$11,620, paid at roll-out |
| Buildings | The Space Plane Hangar; no building bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | Aerodynamics researched; no launch clamps, because an aircraft rolls out on the runway; the engine's thrust limit set to 60 percent before the take-off |

## Flight profile

Margaret H directed alone, one live flight.

| Phase | What happened |
| --- | --- |
| Runway | Rolled out and engine lit at Y2 D342 00:09; in the air at once, 20 of 20 parts, with the thrust limit at 60 percent |
| Cruise | 6,000 m and 250 m/s under physics warp, in three warps of 1,111.4 s in all |
| Descent and release | One prepared sequence ran the whole end of the flight: thrust limit to 28 percent, a descent at 80 m/s, the gear down, the autopilot switched off, the throttle cut, the brakes set and the parachutes fired |
| Landing | Touchdown upright under the open canopies, with 20 of 20 parts (the Flight Director's file gives 1.3 m/s on the last reading and 171.7 units of liquid fuel left; see below) |
| Reading | A surface reading was taken; the point's objective was met and paid at Y2 D342 00:56 |

The drone was not recovered. The server lists it as landed, upright, at latitude -41.69059 and longitude -37.28462. Gamma is at latitude -41.67575 and longitude -37.30523, so the drone stands 224 m from the point, by the server's positions. Thirteen Dust Drone 3 craft now exist: eleven landed (one of them on its back, Mission 62's), one in the sea and one in the air, Mission 72's, which has since landed.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y2 D342 00:09 |
| `ksp_part_action` set | Engine thrust limit set to 60 percent, before the take-off | Y2 D342 00:09 |
| `ksp_fly` take-off | Take-off to 6,000 m at 250 m/s | Y2 D342 00:09 |
| `ksp_fly` goto, `ksp_warp` | Route toward the aim at 6,000 m and 250 m/s, under physics warp, in three warps | Y2 D342 00:09 onward |
| `ksp_flight_plan` | One prepared sequence: wait for the start of the descent, thrust limit 28 percent, goto to the aim at 80 m/s, gear down, autopilot off, throttle cut, brakes set, parachutes fired | before the landing |
| `ksp_science` run | Surface reading near Area CCH2 Gamma; the objective was met and paid | Y2 D342 00:56 |

## Mission results

- **The payment, at Y2 D342 00:56:** one measuring point, +K$4,400, +2 science and +0.20 reputation, for the surface reading at Area CCH2 Gamma.
- **The survey:** it is not finished. The survey then named a fourth point, Area CCH2 Delta, at latitude -41.94367 and longitude -37.06617, and it is open.
- **The aircraft:** the twelfth flight of the design. All 20 parts survived the landing.
- **Not recovered:** the drone stands whole on grassland. No recovery pay and no research from a recovery.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the twelfth Dust Drone 3 out on the runway | -K$11,620 | Y2 D342 00:09 |
| Contract payment, surface reading | +K$4,400 | Y2 D342 00:56 |
| **Net of Mission 71, not counting the survey's earlier advance** | **-K$7,220** | |

Science from the flight: +2. Reputation: +0.20.

## What changed from Mission 69

Nothing in the craft or the method. The aim was set beside the point at a flat patch found beforehand by reading the height and slope of the ground at many places around it: the Flight Director's file gives 17 terrain readings, a slope of 4.4 degrees at the point itself and 2.3 degrees at the chosen patch, which lay at a height of 708 m. The drone was not driven afterward.

## What we learned in the simulator

- **The method carried over again.** The descent and release sequence of Missions 68 and 69 was reused with a new aim, the fifth flight to use it.
- **Read the ground first.** The point itself was already fairly flat, but a patch beside it was flatter, so the aim was set at the patch.

## Anomalies in the live flight, and lessons learned

- **The touchdown figures come from the Flight Director's file; the server has none.** The touchdown speed was 1.3 m/s on the last reading, with 7.5 m/s noted under the open canopies earlier, and 171.7 units of liquid fuel were left.
- **No landing picture.** The picture of the runway in daylight was taken; no picture of the drone after its landing exists.
- **The survey grew a point.** The survey named a fourth point when the third was paid, so it is not finished.
- **Nothing else went wrong in the live flight.**

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-71-dust-drone-3-runway.png" alt="Dust Drone 3 standing on its wheels on the runway in daylight">
  <figcaption>The twelfth Dust Drone 3 on the runway in daylight, Y2 D342 00:09.</figcaption>
</figure>

No picture of the drone after its landing exists.

## What comes next

- The drone stays where it landed.
- One point of the survey was open, Area CCH2 Delta. Another drone took it: [Mission 72](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-thirteenth-flight/).
