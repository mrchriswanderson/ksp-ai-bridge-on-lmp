---
layout: page
title: "Mission 77: Dust Drone 3 flies a long survey and comes down at sea on purpose"
permalink: /careers/01/dust-drone-3-long-survey-flight/
---

# Mission 77: Dust Drone 3 flies a long survey and comes down at sea on purpose

- **Flown:** partly: a fourteenth 20-part uncrewed jet drone of the same design took off from the runway at night, flew across the south of Kerbin and was paid for two points of a six-point temperature survey from readings taken in flight; the third point was too far for the fuel left, so the drone came down on its parachutes at sea on purpose, whole, and was not recovered
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the fourteenth aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y2 D344 01:45, paid at Y2 D344 02:40 and Y2 D344 02:58, afloat at sea at about Y2 D344 03:12
- **Before this:** [Mission 76: Sat Probe 3 moves into an adjusted orbit](/ksp-ai-bridge-on-lmp/careers/01/sat-probe-3-adjusted-orbit/)
- **News story:** [A long flight ends at sea on purpose](/ksp-ai-bridge-on-lmp/news/a-long-flight-ends-at-sea-on-purpose/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days, so Y2 D01 follows Y1 D426. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The server has no line for the splashdown, so its time is the Flight Director's, about Y2 D344 03:12; the five warps of the flight add up to 2,307.0 s. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

A survey of Kerbin's temperature by flight readings has six measuring points. Each point opens after the one before it is read, and a reading taken in flight, low over the point, pays one point; no landing is needed. Mission 77 was to take as many points as one drone could reach. The first point, Area B-86NZ, is at latitude -67.97 and longitude -25.02; the second, Area F3-0DG, at latitude -63.42 and longitude 41.76. The third, Area L-3VJ, at latitude -46.26 and longitude 59.19, opened after the second.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in the thirteen earlier flights: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change. The full parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**Why this craft.** It is the program's only aircraft, and a flight reading needs only a craft that can fly low over a point at speed. The first point lies about 795 km from the runway in a straight line, a distance the drone had flown before, at Missions 30 and 31. It took off with 300 units of liquid fuel (the Flight Director's file).

**The route.** A take-off at 60 percent thrust limit, a heading of 163 at 6,000 m and 250 m/s toward the first point, then a reading in flight over each point and a turn to the next, in physics warp between them.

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
| Runway | Rolled out and engine lit at Y2 D344 01:45, at night; in the air at once, 20 of 20 parts, with the thrust limit at 60 percent |
| First leg | About 795 km in a straight line to Area B-86NZ at 6,000 m and 250 m/s, in physics warp; a reading in flight was paid at Y2 D344 02:40 |
| Second leg | 277 km to Area F3-0DG; a reading was paid at Y2 D344 02:58 |
| Third point | Area L-3VJ opened. The server puts it 207 km from the second point. The fuel left, 46.6 units, did not cover it with a margin of 20 percent |
| Ending | The drone came down on its parachutes at sea, on purpose and as ordered: 6.4 m/s, all 20 parts |

The drone was not recovered. The server lists it as "splashed", afloat at latitude -59.1495 and longitude 56.7257 at about Y2 D344 03:12 (the Flight Director's time). Area L-3VJ is 136 km from that spot, by the server's positions. Fourteen Dust Drone 3 craft now exist: twelve landed on land (one of them on its back, Mission 62's) and two in the sea.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y2 D344 01:45 |
| `ksp_part_action` set | Engine thrust limit set to 60 percent, before the take-off | Y2 D344 01:45 |
| `ksp_fly` take-off | Take-off to 6,000 m at 250 m/s, heading 163 | Y2 D344 01:45 |
| `ksp_fly` goto, `ksp_warp` | Route toward Area B-86NZ at 6,000 m and 250 m/s, in physics warp | Y2 D344 01:45 onward |
| `ksp_science` run | Reading in flight over Area B-86NZ; the point was paid | Y2 D344 02:40 |
| `ksp_fly` goto, `ksp_science` run | Leg to Area F3-0DG and a reading in flight; the point was paid | Y2 D344 02:58 |
| `ksp_fly`, `ksp_control` stage | Turn to the sea, parachutes fired | about Y2 D344 03:12 |

## Mission results

- **Two payments, at Y2 D344 02:40 and Y2 D344 02:58:** each +K$6,600, +3 science and +0.39 reputation, for the readings at Area B-86NZ and Area F3-0DG, the survey's first and second points.
- **The survey is not complete:** two of its six points are done. The third, Area L-3VJ, is open.
- **The aircraft:** the fourteenth flight of the design. All 20 parts survived the splashdown, at 6.4 m/s under the parachutes.
- **Not recovered:** the drone is afloat. No recovery pay and no research from a recovery.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the fourteenth Dust Drone 3 out on the runway | -K$11,620 | Y2 D344 01:45 |
| Contract payment, first point, Area B-86NZ | +K$6,600 | Y2 D344 02:40 |
| Contract payment, second point, Area F3-0DG | +K$6,600 | Y2 D344 02:58 |
| **Net of Mission 77** | **+K$1,580** | |

Science from the flight: +6. Reputation: +0.78.

## What went as planned

The ending was a decision, not a failure of the craft. At the second point the fuel left was 46.6 units. The third point was 207 km farther by the server's positions, and at the rate the engine had been burning, that fuel did not cover the flight with a margin of 20 percent. The Flight Director ordered the drone down on its parachutes at sea, and it came down as ordered: 6.4 m/s, all 20 parts, afloat. The drone came down 136 km short of the third point.

What did not go as hoped is the survey: two points of six paid, and the third needs another drone.

## What the flight found about readings in flight

A reading taken in flight counts only if the drone is close enough to the point. By the Flight Director's reading in this flight, a reading taken about 5 km from a point counted and one at 6.6 km did not. This is what one flight found, from the Flight Director's file; it is not a rule of the contract.

## What we learned in the simulator

- **A flight reading needs no landing.** The simulator showed that the reading can be taken at 6,000 m while the drone keeps flying, so the drone needed no parachutes for the points themselves.
- **Fuel decides the points.** The earlier surveys had points a few kilometers apart; this one has points hundreds of kilometers apart, so the fuel sets how far one flight can reach.

## Anomalies in the live flight, and lessons learned

- **The distances come from the server's positions.** The Flight Director's file gives other figures for the same legs; the ones printed here are the server's.
- **The splashdown has no line in the server's record.** Its time is the Flight Director's, and its position is where the server lists the drone afloat.
- **No picture of the drone at sea exists.** The picture of the runway at night was taken.
- **Nothing else went wrong in the live flight.** Lesson: fuel sets how far one flight can reach, and the next drone carries more.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-77-dust-drone-3-runway-night.png" alt="Dust Drone 3 standing on its wheels on the runway at night under the stars, dark">
  <figcaption>The fourteenth Dust Drone 3 on the runway at night, Y2 D344 01:45.</figcaption>
</figure>

No picture of the drone at sea exists.

## What comes next

- The drone stays afloat where it came down.
- The survey has four points left. A new drone with more fuel flies the third point next.
