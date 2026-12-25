---
layout: page
title: "Mission 59: Dust Drone 3 over the ocean, the last survey point"
permalink: /careers/01/dust-drone-3-seventh-flight/
---

# Mission 59: Dust Drone 3 over the ocean, the last survey point

- **Flown:** yes, success: a seventh 20-part uncrewed jet drone of the same design flew about 515 km out over the ocean, took the last temperature reading of a five-point survey, completed the survey and was set down in the sea under its parachutes
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the seventh aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D476 00:30, paid in flight at Y1 D476 01:06
- **Before this:** [Mission 58: Dust Drone 3 again, one more survey point](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-sixth-flight/)
- **News story:** [A drone over the ocean](/ksp-ai-bridge-on-lmp/news/a-drone-over-the-ocean/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The reading came 36 min of Kerbin time (2,175 s on the flight clock) after the roll-out. The time of the sea landing comes from the Flight Director's file only and was not read from the server. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

A temperature survey names its measuring points by zone. [Mission 54](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-fifth-flight/) took four of its five points and left the last, Zone W3-10, because it lies out over open ocean with no flat ground in reach. The point needs a temperature reading in flight below 16,900 m, taken near the zone, over 1,046 m of sea. This flight was made for that one point and for the survey it would complete.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in the six earlier flights: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change. The full parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**Why this craft again.** The point lies about 515 km from the Space Center on heading 188, over water the whole way, which is well inside the range of 300 units of liquid fuel at the thrust limit of 60 percent (about 0.23 liters per kilometer). A new drone's thermometer is empty, so the reading is taken at the point by running it.

**Where it would come down.** Two plans were weighed: one drone for this point and then on to the grassland point of Mission 58, a flight of about 1,060 km that left only about 40 units of fuel for the landing, or this point alone with the drone left to splash. The second was flown: with no land in reach, the drone was set down in the sea on purpose, with its parachutes and brakes.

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
| Runway | Rolled out and engine lit at Y1 D476 00:30; in the air at once on heading 188, 20 of 20 parts, with the thrust limit at 60 percent |
| Cruise | 6,000 m and 250 m/s over the sea, in three warps of 1,211.5 s in all |
| Zone W3-10 | The reading counted 297 m from the zone, 2,175 s after the roll-out: paid at Y1 D476 01:06. In the same second the whole survey completed |
| Parachutes | The parachutes opened at 87 m/s over the sea, with the brakes set |
| Splashdown | The drone touched the water at 6.5 m/s under the parachutes, at latitude -53.4846, longitude -83.7657, with 172.8 units of liquid fuel left |

The server lists the drone as "splashed", at the same position, about 47 km from the survey's last point (by the server's positions). The Flight Director's file does not record whether it stayed whole or what became of it afterward. It was not recovered. Seven Dust Drone 3 craft now exist: six stand landed on land and one came down in the sea.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y1 D476 00:30 |
| `ksp_part_action` set | Engine thrust limit set to 60 percent, before the take-off | Y1 D476 00:30 |
| `ksp_fly` take-off | Take-off to 6,000 m at 250 m/s, heading 188 | Y1 D476 00:30 |
| `ksp_fly` goto, `ksp_warp` | Route to Zone W3-10 at 6,000 m and 250 m/s, under physics warp | Y1 D476 00:30 to 01:06 |
| `ksp_science` run | Temperature reading near Zone W3-10; paid +K$5,500, and the survey completed | Y1 D476 01:06 |
| `ksp_control` stage | Autopilot off, throttle cut, brakes set, parachutes fired at 87 m/s | after the reading |

## Mission results

- **The payments:** the last measuring point of the survey, +K$5,500, +2 science and +0.25 reputation, at Y1 D476 01:06, taken in flight. In the same second the whole five-point survey completed: +K$18,846.98 and +1.07 reputation, with no science of its own. The survey's advance, K$9,698.28, had been paid earlier, at Y1 D321 00:01.
- **The survey:** all five measuring points are done.
- **The aircraft:** the seventh flight of the design. It came down in the sea.
- **Not recovered.**

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the seventh Dust Drone 3 out on the runway | -K$11,620 | Y1 D476 00:30 |
| Contract payment, last measuring point | +K$5,500 | Y1 D476 01:06 |
| Survey completion | +K$18,846.98 | Y1 D476 01:06 |
| **Net of Mission 59, not counting the earlier advance** | **+K$12,726.98** | |

Science from the flight: +2. Reputation: +1.32.

## What we learned in the simulator

- **Plan the fuel by the kilometer.** The routes were planned from the fuel the earlier flights used, 0.23 to 0.27 liters per kilometer, and from the thrust limit of 60 percent. For this point the plan gave about 182 units left at the zone; the drone ended with 172.8 units left after the sea landing.
- **Take the reading at the point.** A new drone starts with an empty thermometer, so the reading is taken by running it at the zone.

## Anomalies in the live flight, and lessons learned

- **No land in reach.** A landing was not possible, so the drone was set down in the sea under its parachutes on purpose. The server lists it as "splashed". Lesson: a flight to open ocean should be planned as a one-way flight, and the cost of the drone counted in.
- **The state of the drone is unknown.** The file written during the flight does not say whether the drone stayed whole in the water.
- **No pictures of the landing.** The picture of the runway was taken; none of the flight over the sea or of the splashdown.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-59-dust-drone-3-runway.png" alt="Dust Drone 3 standing on its wheels on the runway in daylight">
  <figcaption>The seventh Dust Drone 3 on the runway in daylight, Y1 D476 00:30.</figcaption>
</figure>

No picture of the landing or of the sea was taken.

## What comes next

- The drone is not recovered.
- The temperature survey is complete.
- Mission 60, directed by Senior Flight Director Jack G with three crew, for a flag at the Mun's Northwest Crater, is under way; not finished.
