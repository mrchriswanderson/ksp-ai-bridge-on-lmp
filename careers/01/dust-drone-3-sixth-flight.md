---
layout: page
title: "Mission 58: Dust Drone 3 again, one more survey point"
permalink: /careers/01/dust-drone-3-sixth-flight/
---

# Mission 58: Dust Drone 3 again, one more survey point

- **Flown:** yes, success: a sixth 20-part uncrewed jet drone of the same design took off from the runway, flew to a survey point on the grassland, came down by parachute upright and whole, took a surface reading and was paid for one measuring point
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the sixth aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D475 05:22, paid at Y1 D476 00:28 after the landing
- **Before this:** [Mission 57: Sat Probe 7 v3 in a retrograde orbit of the Mun](/ksp-ai-bridge-on-lmp/careers/01/mun-retrograde-satellite-v3/)
- **News story:** [Dust Drone 3 flies a sixth time](/ksp-ai-bridge-on-lmp/news/dust-drone-3-flies-a-sixth-time/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The whole flight took about 1 h 06 min of Kerbin time (3,941 s on the flight clock) from the roll-out to the payment; the server has no line for the landing, so its time was not read. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

A survey of Kerbin's grassland near Kerman's Dust names its measuring points one after another. The next open point was Area FJ-T Gamma. A surface reading taken near the point pays one measuring point. The program flew a sixth drone of the same design to land beside it, take the reading and stand there.

The point itself lies on ground that slopes 14.1 degrees, too steep for a landing. The aim was a flat grass patch next to it, 155.7 m above sea level with a slope of 2.5 degrees.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in the five earlier flights: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change. The full parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**Why this craft again.** It is the program's only aircraft and it had landed whole five times. The earlier drones stand where they landed and were not recovered, so a new one was rolled out. A drone with parachutes needs no runway at the end, so the flight can finish on any flat low ground.

**The route.** The plan used the fuel figures of the earlier live flights, about 0.23 liters of liquid fuel per kilometer with the thrust limit at 60 percent, and the terrain readings around the point. A cruise at 6,000 m and 250 m/s on heading 136, then a descent to 1,000 m at 80 m/s, parachutes at the aim.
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
| Runway | Rolled out and engine lit at Y1 D475 05:22; in the air at once on heading 136, 20 of 20 parts, with the thrust limit at 60 percent |
| Cruise | 6,000 m and 250 m/s under physics warp, in five warps of 1,976.5 s in all |
| Descent | Began 68 km from the aim: a descent to 1,000 m at 80 m/s. At 21 km out the gear went down and the thrust limit was lowered to 28 percent |
| Parachutes | At the aim the autopilot was switched off, the throttle cut and the brakes set, and the three parachutes fired; they opened at about 80 m/s |
| Landing | Touchdown upright at latitude -51.56, longitude 2.03, about 140 m east of the survey point (by the server's positions), with all 20 parts, at 6.9 m/s under the open canopies. 108.5 units of liquid fuel were left, of 300 at the take-off |

The drone was not recovered. It stands at the landing point. Six Dust Drone 3 craft now stand landed on Kerbin.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y1 D475 05:22 |
| `ksp_part_action` set | Engine thrust limit set to 60 percent, before the take-off | Y1 D475 05:22 |
| `ksp_fly` take-off | Take-off to 6,000 m at 250 m/s, heading 136 | Y1 D475 05:22 |
| `ksp_fly` goto, `ksp_warp` | Route to the aim at 6,000 m and 250 m/s, under physics warp | Y1 D475 05:22 onward |
| `ksp_fly` goto, descent | From 68 km out, to 1,000 m at 80 m/s; gear down and thrust limit 28 percent at 21 km | before the landing |
| `ksp_control` stage | Autopilot off, throttle cut, brakes set, parachutes fired at the aim | before the landing |
| `ksp_science` run | Surface reading near Area FJ-T Gamma; the objective was met and paid +K$4,400 | Y1 D476 00:28 |

## Mission results

- **The payment:** one measuring point of the survey, +K$4,400, +2 science and +0.25 reputation, at Y1 D476 00:28. It is the surface reading, and it counted.
- **The survey:** after the reading, the survey named its last point, Area FJ-T Delta, about 41 km from where the drone stands.
- **The aircraft:** the sixth flight of the design. All 20 parts survived the landing.
- **Not recovered:** the drone stands whole on grassland. No recovery pay and no research from a recovery.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the sixth Dust Drone 3 out on the runway | -K$11,620 | Y1 D475 05:22 |
| Contract payment, surface reading | +K$4,400 | Y1 D476 00:28 |
| **Net of Mission 58** | **-K$7,220** | |

Science from the flight: +2. Reputation: +0.25.

## What we learned in the simulator

- **Plan from the earlier flights.** The fuel figures of the earlier live flights set the route: 300 units at the take-off, about 112 left at 64.5 km out and about 100 at the landing, and the flight landed with 108.5 units left.
- **The aim is the flat patch, not the point.** The point lies on a 14.1 degree slope; the neighbors slope 6 to 23 degrees except one grass patch at 2.5.
- **Parachutes at 80 m/s.** The lesson of Mission 54, where they opened at 100 m/s, was applied: the descent was flown at 80 m/s.

## Anomalies in the live flight, and lessons learned

- **The landing came down about 140 m from the point (by the server's positions).** The reading counted. Lesson: check the distance from the aim to the point twice before the descent.
- **The parachutes opened at the aim.** Their drift carried the drone past it. Lesson: the aim point is where the parachutes open, not where the drone lands.
- **No landing picture.** The picture of the runway was taken; none was taken of the landing.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-58-dust-drone-3-runway.png" alt="Dust Drone 3 standing on its wheels on the runway in daylight">
  <figcaption>The sixth Dust Drone 3 on the runway in daylight, Y1 D475 05:22.</figcaption>
</figure>

No picture of the landing was taken.

## What comes next

- The drone stays where it landed.
- The survey's last point, Area FJ-T Delta, is open.
- Three more contracts were accepted at Y1 D475 05:22, with no advance paid that hour: a satellite at the Mun with a survey scanner, a magnetometer and a Science Jr.; a satellite at Minmus with an accelerometer and a Science Jr.; and a new Kerbin temperature survey near Dust Drone 3.
- Mission 59 follows on the same day: a seventh Dust Drone 3 flies out over the ocean for the temperature survey's last point. See [Mission 59](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-seventh-flight/).
