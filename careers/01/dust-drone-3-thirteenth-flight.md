---
layout: page
title: "Mission 72: Dust Drone 3 completes the new survey"
permalink: /careers/01/dust-drone-3-thirteenth-flight/
---

# Mission 72: Dust Drone 3 completes the new survey

- **Flown:** yes, success: a thirteenth 20-part uncrewed jet drone of the same design took off from the runway at dusk, flew to the fourth and last point of the new temperature survey, came down by parachute upright and whole, and took a surface reading that counted; the survey was completed in the same second
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the thirteenth aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y2 D342 01:02, paid at Y2 D342 01:49
- **Before this:** [Mission 71: Dust Drone 3 takes the third point of the new survey](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-twelfth-flight/)
- **News story:** [The new survey is complete](/ksp-ai-bridge-on-lmp/news/the-new-survey-is-complete/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days, so Y2 D01 follows Y1 D426. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The server has no line for the landing, so its time was not read; the three warps of the flight add up to 1,109.2 s. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

The survey "Conduct temperature surveys of Kerbin near Dust Drone 3" names measuring points near the area of the earlier drones: [Mission 68](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-tenth-flight/) took Area CCH2 Alpha, [Mission 69](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-eleventh-flight/) took Area CCH2 Beta and [Mission 71](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-twelfth-flight/) took Area CCH2 Gamma. Mission 72 took the fourth point, Area CCH2 Delta, at latitude -41.94367 and longitude -37.06617. A surface reading taken near the point pays one measuring point, and it counts only if the drone lands close enough. With the fourth point the whole survey is done.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in the twelve earlier flights: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change. The full parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**Why this craft again.** The drone of Mission 71 stands landed with no parachutes left, so the fourth point needed a new drone. The method of Missions 68, 69 and 71 had worked three times, and it was flown a sixth time with the same plan.

**The route.** The same as Mission 71: a take-off at 60 percent thrust limit, a cruise at 6,000 m and 250 m/s toward an aim set beside the point, then one prepared sequence for the descent at 80 m/s with the gear down, the thrust limit lowered to 28 percent and the parachutes at the aim.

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
| Runway | Rolled out and engine lit at Y2 D342 01:02, at dusk; in the air at once, 20 of 20 parts, with the thrust limit at 60 percent |
| Cruise | 6,000 m and 250 m/s under physics warp, in three warps of 1,109.2 s in all |
| Descent and release | One prepared sequence ran the whole end of the flight: thrust limit to 28 percent, a descent at 80 m/s, the gear down, the autopilot switched off, the throttle cut, the brakes set and the parachutes fired |
| Landing | Touchdown upright under the open canopies, with 20 of 20 parts (the Flight Director's file gives 7.3 m/s under the open canopies, 1.1 m/s on the last reading and 170.2 units of liquid fuel left; see below) |
| Reading | A surface reading was taken; the point's objective was met and paid at Y2 D342 01:49, and the survey completed in the same second |

The drone was not recovered. The server lists it as landed, upright, at latitude -41.95849 and longitude -37.08581. Delta is at latitude -41.94367 and longitude -37.06617, so the drone stands about 218 m from the point, by the server's positions. Thirteen Dust Drone 3 craft now exist: twelve landed on land (one of them on its back, Mission 62's) and one in the sea.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y2 D342 01:02 |
| `ksp_part_action` set | Engine thrust limit set to 60 percent, before the take-off | Y2 D342 01:02 |
| `ksp_fly` take-off | Take-off to 6,000 m at 250 m/s | Y2 D342 01:02 |
| `ksp_fly` goto, `ksp_warp` | Route toward the aim at 6,000 m and 250 m/s, under physics warp, in three warps | Y2 D342 01:02 onward |
| `ksp_flight_plan` | One prepared sequence: wait for the start of the descent, thrust limit 28 percent, goto to the aim at 80 m/s, gear down, autopilot off, throttle cut, brakes set, parachutes fired | before the landing |
| `ksp_science` run | Surface reading near Area CCH2 Delta; the objective was met and paid, and the survey completed | Y2 D342 01:49 |

## Mission results

- **The payment, at Y2 D342 01:49:** one measuring point, +K$4,400, +2 science and +0.20 reputation, for the surface reading at Area CCH2 Delta, the survey's fourth point.
- **The survey's completion, in the same second:** +K$11,466.13 and +0.29 reputation, with no science.
- **The aircraft:** the thirteenth flight of the design. All 20 parts survived the landing.
- **Not recovered:** the drone stands whole on grassland. No recovery pay and no research from a recovery.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the thirteenth Dust Drone 3 out on the runway | -K$11,620 | Y2 D342 01:02 |
| Contract payment, surface reading | +K$4,400 | Y2 D342 01:49 |
| Survey completion | +K$11,466.13 | Y2 D342 01:49 |
| **Net of Mission 72, not counting the survey's advance** | **+K$4,246.13** | |

Science from the flight: +2. Reputation: +0.49 (+0.20 for the point and +0.29 for the completion).

### The whole survey

The survey was accepted earlier. Over four drones it paid and cost this:

| What | Funds |
| --- | --- |
| Advance, paid when the survey was accepted | +K$6,181.20 |
| Four measuring points, K$4,400 each | +K$17,600 |
| Completion | +K$11,466.13 |
| **In all** | **+K$35,247.33** |
| Four drones at K$11,620 (Missions 68, 69, 71 and 72) | -K$46,480 |
| **Net of the whole survey** | **-K$11,232.67** |

The four points also paid 8 science and 0.80 reputation, and the completion 0.29 reputation more.

## What changed from Mission 71

Nothing in the craft or the method. The aim was set beside the point at a flat patch found beforehand by reading the height and slope of the ground around it: the Flight Director's file gives a slope of 2.1 degrees at the chosen patch, which lay at a height of 612 m. The drone was not driven afterward.

## What we learned in the simulator

- **The method carried over again.** The descent and release sequence of the earlier flights was reused with a new aim, the sixth flight to use it.
- **Read the ground first.** A flat patch beside the point was chosen as the aim, as in the earlier flights of the survey.

## Anomalies in the live flight, and lessons learned

- **The touchdown figures come from the Flight Director's file; the server has none.** The speed under the open canopies was 7.3 m/s, then 1.1 m/s on the last reading before the drone came to rest, with 170.2 units of liquid fuel left.
- **No landing picture.** The picture of the runway at dusk was taken; no picture of the drone after its landing exists.
- **The survey did not grow a point this time.** No fifth point was named, and the survey completed with the fourth.
- **Nothing else went wrong in the live flight.**

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-72-dust-drone-3-runway-dusk.png" alt="Dust Drone 3 standing on its wheels on the runway at dusk">
  <figcaption>The thirteenth Dust Drone 3 on the runway at dusk, Y2 D342 01:02.</figcaption>
</figure>

No picture of the drone after its landing exists.

## What comes next

- The drone stays where it landed.
- The new survey is finished. Dust Drone 3 has no open contract.
- [Mission 73](/ksp-ai-bridge-on-lmp/careers/01/two-contracts-without-a-launch/) followed at once, with no launch.
