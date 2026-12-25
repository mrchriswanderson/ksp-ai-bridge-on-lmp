---
layout: page
title: "Mission 62: Dust Drone 3 misses the last survey point"
permalink: /careers/01/dust-drone-3-eighth-flight/
---

# Mission 62: Dust Drone 3 misses the last survey point

- **Flown:** no, a miss: an eighth 20-part uncrewed jet drone of the same design took off from the runway, flew to the survey's one open point, came down by parachute upright and whole, but too far from the point for the reading to count; nothing was paid
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the eighth aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D488 05:57
- **Before this:** [Mission 61: Sat Probe 7 v3 in a specific orbit of Minmus](/ksp-ai-bridge-on-lmp/careers/01/minmus-specific-orbit-satellite-v3/)
- **News story:** [A drone that missed its point](/ksp-ai-bridge-on-lmp/news/a-drone-that-missed-its-point/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The server has no line for the landing or for the moves afterward, so their times were not read; the four warps of the flight add up to 1,846.8 s. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

A survey of Kerbin's grassland near Kerman's Dust names its measuring points one after another. [Mission 58](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-sixth-flight/) took Area FJ-T Gamma and left one point open, Area FJ-T Delta. A surface reading taken near the point pays one measuring point, and it counts only if the drone lands close enough. The program flew an eighth drone of the same design to land beside Delta, take the reading and stand there. It was the survey's only open point.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in the seven earlier flights: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change. The full parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**Why this craft again.** It is the program's only aircraft, it had come down whole six times on land, and a drone with parachutes needs no runway at the end. The earlier drones stand where they landed and were not recovered, so a new one was rolled out.

**The route.** A cruise at 6,000 m and 250 m/s on heading 143, then a descent to 1,100 m at 80 m/s, the gear down and the thrust limit lowered to 28 percent, and the parachutes at the aim.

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
| Runway | Rolled out and engine lit at Y1 D488 05:57; in the air at once, 20 of 20 parts, with the thrust limit at 60 percent |
| Cruise | 6,000 m and 250 m/s under physics warp, in four warps of 1,846.8 s in all |
| Descent | A descent to 1,100 m at 80 m/s, the gear down and the thrust limit lowered to 28 percent |
| Parachutes | The autopilot was switched off, the throttle cut and the brakes set, and the parachutes fired, later than planned |
| Landing | Touchdown upright at 6.9 m/s, with 106.7 units of liquid fuel left, 977 m from the point (the Flight Director's file; see below) |
| Move | A try to drive the drone toward the point on its wheels failed; it rolled over on a slope |

The drone was not recovered. The server lists it as "landed", with all 20 parts, at latitude -51.8957 and longitude 2.4585. The point is at latitude -51.8886 and longitude 2.2872, so by the server's positions the two lie 1,110 m apart, about 1.1 km. Eight Dust Drone 3 craft now exist: seven landed on land and one in the sea.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y1 D488 05:57 |
| `ksp_part_action` set | Engine thrust limit set to 60 percent, before the take-off | Y1 D488 05:57 |
| `ksp_fly` take-off | Take-off to 6,000 m at 250 m/s, heading 143 | Y1 D488 05:57 |
| `ksp_fly` goto, `ksp_warp` | Route toward the aim at 6,000 m and 250 m/s, under physics warp | Y1 D488 05:57 onward |
| `ksp_fly` goto, descent | Descent to 1,100 m at 80 m/s; gear down and thrust limit 28 percent | before the landing |
| `ksp_control` stage | Autopilot off, throttle cut, brakes set, parachutes fired | before the landing |
| `ksp_science` run | Surface reading near Area FJ-T Delta; the objective stayed incomplete | after the landing |
| `ksp_control` throttle, wheel steer | The try to drive toward the point; the drone rolled over | after the reading |

## Mission results

- **No payment of any kind.** The goal was missed: the surface reading did not count, and the survey's last point, Area FJ-T Delta, is still open.
- **The aircraft:** the eighth flight of the design. It stands whole, with all 20 parts, about 1.1 km from the point by the server's positions, and the Flight Director reports it lies upside down.
- **Not recovered:** no recovery pay and no research from a recovery.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the eighth Dust Drone 3 out on the runway | -K$11,620 | Y1 D488 05:57 |
| **Net of Mission 62** | **-K$11,620** | |

Science from the flight: none. Reputation: no change.

## What went wrong

From the Flight Director's file; the server records only where the drone ended.

- **The parachutes were released too late.** The drone came down 977 m from the point at the first touchdown, too far for the reading to count. This distance comes from the Flight Director's file only; the server's record has the final position, 1,110 m away.
- **The drive toward the point failed.** The Flight Director tried to move the drone on its wheels toward the point. On a 13 degree slope it rolled over, and the Flight Director reports that it lies upside down, whole. The server's stored attitude and height, 0.9 m instead of the 2.4 m of other drones, fit a craft lying on its back, but the server does not say so in words.
- **The point is still open.** Delta needs another drone.

## What we learned in the simulator

- **The plan from Mission 58 was used.** The fuel figures of the earlier live flights set the route, and the descent was flown at 80 m/s with the parachutes at the aim, as in the earlier flights.
- **Driving was known to be risky.** The simulator tests of Dust Drone 3 had shown that the Wheesley engine is strong for taxiing and that a turn at speed rolls the drone over.

## Anomalies in the live flight, and lessons learned

- **The release at the aim.** Lesson from the Flight Director's file: at 80 m/s the drone covers 80 m every second, so the parachutes must be released at the aim, not after it.
- **The wheel try made the miss larger.** It left the drone about 1.1 km from the point, against 977 m before, and on its back, by the server's positions and the Flight Director's report.
- **No landing picture.** The picture of the runway was taken; no picture of the drone after its landing exists.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-62-dust-drone-3-runway.png" alt="Dust Drone 3 standing on its wheels on the runway in daylight">
  <figcaption>The eighth Dust Drone 3 on the runway in daylight, Y1 D488 05:57.</figcaption>
</figure>

No picture of the drone after its landing exists.

## What comes next

- The drone stays where it lies; the survey's one open point, Area FJ-T Delta, needs another drone.
- Mission 63, a crewed flight of B4J-D v2 to the Minmus Highlands directed by Senior Flight Director Jack G, is under way; not finished.
