---
layout: page
title: "Mission 69: Dust Drone 3 takes a second point of the new survey"
permalink: /careers/01/dust-drone-3-eleventh-flight/
---

# Mission 69: Dust Drone 3 takes a second point of the new survey

- **Flown:** yes, success: an eleventh 20-part uncrewed jet drone of the same design took off from the runway in daylight, flew to the second point of the new temperature survey, came down by parachute upright and whole, and took a surface reading that counted
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the eleventh aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D511 05:51, paid at Y1 D512 00:37
- **Before this:** [Mission 68: Dust Drone 3 takes a point of a new survey](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-tenth-flight/)
- **News story:** [A second point of the new survey](/ksp-ai-bridge-on-lmp/news/a-second-point-of-the-new-survey/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The server has no line for the landing, so its time was not read; the three warps of the flight add up to 1,111.5 s. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

The new survey "Conduct temperature surveys of Kerbin near Dust Drone 3" (advance K$6,181.20, paid at Y1 D475 05:22) names three measuring points: Area CCH2 Alpha, Area CCH2 Beta and Area CCH2 Gamma. [Mission 68](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-tenth-flight/) took Alpha. Mission 69 took the second point, Area CCH2 Beta, at latitude -41.48400 and longitude -37.53652. A surface reading taken near the point pays one measuring point, and it counts only if the drone lands close enough.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in the ten earlier flights: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change. The full parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**Why this craft again.** The drone of Mission 68 stands landed with no parachutes left, so the second point needed a new drone. The method of Mission 68 had worked, and it was flown again unchanged.

**The route.** The same as Mission 68: a take-off at 60 percent thrust limit, a cruise at 6,000 m and 250 m/s toward an aim set beside the point, then one prepared sequence for the descent at 80 m/s with the gear down, the thrust limit lowered to 28 percent and the parachutes at the aim.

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
| Runway | Rolled out and engine lit at Y1 D511 05:51; in the air at once, 20 of 20 parts, with the thrust limit at 60 percent |
| Cruise | 6,000 m and 250 m/s under physics warp, in three warps of 1,111.5 s in all |
| Descent and release | One prepared sequence ran the whole end of the flight: thrust limit to 28 percent, a descent at 80 m/s, the gear down, the autopilot switched off, the throttle cut, the brakes set and the parachutes fired |
| Landing | Touchdown upright under the open canopies, with 20 of 20 parts (the Flight Director's file gives about 3.2 m/s and 172.4 units of liquid fuel left; see below) |
| Reading | A surface reading was taken; the point's objective was met and paid at Y1 D512 00:37 |

The drone was not recovered. The server lists it as landed, upright, at latitude -41.49892 and longitude -37.53593. Beta is at latitude -41.48400 and longitude -37.53652, so the drone stands about 156 m from the point, by the server's positions. Eleven Dust Drone 3 craft now exist: ten landed (one of them on its back, Mission 62's) and one in the sea.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y1 D511 05:51 |
| `ksp_part_action` set | Engine thrust limit set to 60 percent, before the take-off | Y1 D511 05:51 |
| `ksp_fly` take-off | Take-off to 6,000 m at 250 m/s | Y1 D511 05:51 |
| `ksp_fly` goto, `ksp_warp` | Route toward the aim at 6,000 m and 250 m/s, under physics warp, in three warps | Y1 D511 05:51 onward |
| `ksp_flight_plan` | One prepared sequence: wait for the start of the descent, thrust limit 28 percent, goto to the aim at 80 m/s, gear down, autopilot off, throttle cut, brakes set, parachutes fired | before the landing |
| `ksp_science` reset, run | Surface reading near Area CCH2 Beta; the objective was met and paid | Y1 D512 00:37 |

## Mission results

- **The payment, at Y1 D512 00:37:** one measuring point, +K$4,400, +2 science and +0.21 reputation, for the surface reading at Area CCH2 Beta.
- **The survey:** one point still open, Area CCH2 Gamma, at latitude -41.67575 and longitude -37.30523.
- **The aircraft:** the eleventh flight of the design. All 20 parts survived the landing.
- **Not recovered:** the drone stands whole on grassland. No recovery pay and no research from a recovery.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the eleventh Dust Drone 3 out on the runway | -K$11,620 | Y1 D511 05:51 |
| Contract payment, surface reading | +K$4,400 | Y1 D512 00:37 |
| **Net of Mission 69, not counting the survey's earlier advance** | **-K$7,220** | |

Science from the flight: +2. Reputation: +0.21.

## What changed from Mission 68

Nothing in the craft or the method. The aim was set beside the point at a flat patch found beforehand by reading the height and slope of the ground at many places around it. The terrain there is broad and gentle, and the patch lies south of the point. The drone was not driven afterward.

## What we learned in the simulator

- **The method carried over.** The descent and release sequence of Mission 68 was reused with a new aim.
- **The ground near the point is broad and flat.** The terrain reads showed slopes of 2 to 5 degrees around the chosen patch, so the landing was forgiving.

## Anomalies in the live flight, and lessons learned

- **The touchdown figures come from the Flight Director's file; the server has none.** The touchdown speed was about 3.2 m/s, with 7.5 m/s noted under the open canopies just before, and 172.4 units of liquid fuel were left.
- **No landing picture.** The picture of the runway in daylight was taken; no picture of the drone after its landing exists.
- **Nothing else went wrong in the live flight.**

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-69-dust-drone-3-runway.png" alt="Dust Drone 3 standing on its wheels on the runway in daylight">
  <figcaption>The eleventh Dust Drone 3 on the runway in daylight, Y1 D511 05:51.</figcaption>
</figure>

No picture of the drone after its landing exists.

## What comes next

- The drone stays where it landed.
- One point of the survey is left, Area CCH2 Gamma. Another drone is needed for it.
- Mission 70, an uncrewed probe for Eve, is under way; not finished.
