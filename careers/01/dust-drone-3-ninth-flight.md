---
layout: page
title: "Mission 65: Dust Drone 3 reaches the last survey point"
permalink: /careers/01/dust-drone-3-ninth-flight/
---

# Mission 65: Dust Drone 3 reaches the last survey point

- **Flown:** yes, success: a ninth 20-part uncrewed jet drone of the same design took off from the runway, flew to the survey's last open point, came down by parachute upright and whole, took a surface reading that counted and completed the survey
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the ninth aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D508 03:21, paid at Y1 D508 04:29
- **Before this:** [Mission 64: Sat Probe 8 B3 in a survey orbit of the Mun](/ksp-ai-bridge-on-lmp/careers/01/mun-survey-satellite-b3/)
- **News story:** [The last survey point is reached](/ksp-ai-bridge-on-lmp/news/the-last-survey-point-is-reached/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The server has no line for the landing, so its time was not read; the four warps of the flight add up to 1,832.3 s. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

A survey of Kerbin's grassland near Kerman's Dust names its measuring points one after another. [Mission 58](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-sixth-flight/) took Area FJ-T Gamma and left one point open, Area FJ-T Delta, and [Mission 62](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-eighth-flight/) flew for it and missed. A surface reading taken near the point pays one measuring point, and it counts only if the drone lands close enough. The program flew a ninth drone of the same design to land beside Delta, take the reading and stand there. It was the survey's only open point.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in the eight earlier flights: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change. The full parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**Why this craft again.** It is the program's only aircraft, and it had come down whole seven times on land. The earlier drones stand where they landed and were not recovered, so a new one was rolled out. What changed was not the drone but how the descent and the parachute release were flown (see "What changed from Mission 62").

**The route.** A take-off on heading 143 and a cruise at 6,000 m and 250 m/s toward the aim, then a descent to 1,100 m at 80 m/s with the gear down and the thrust limit lowered to 28 percent, and the parachutes at the aim.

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
| Runway | Rolled out and engine lit at Y1 D508 03:21; in the air at once on heading 143, 20 of 20 parts, with the thrust limit at 60 percent |
| Cruise | 6,000 m and 250 m/s under physics warp, in four warps of 1,832.3 s in all |
| Descent and release | One prepared sequence ran the whole end of the flight: thrust limit to 28 percent, a descent to 1,100 m at 80 m/s, the gear down, the autopilot switched off, the throttle cut, the brakes set and the parachutes fired |
| Landing | Touchdown upright under the open canopies, with 20 of 20 parts (the Flight Director's file gives about 4.2 m/s and 106.8 units of liquid fuel left; see below) |
| Reading | A surface reading was taken; the point's objective was met and paid at Y1 D508 04:29 |

The drone was not recovered. The server lists it as landed, with all 20 parts, at latitude -51.90383 and longitude 2.32564. Delta is at latitude -51.88859 and longitude 2.28717, so the drone stands about 295 m from the point, by the server's positions. The server's stored height, 2.39 m, is that of a drone standing on its wheels. Nine Dust Drone 3 craft now exist: eight landed (one of them on its back, Mission 62's) and one in the sea.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y1 D508 03:21 |
| `ksp_part_action` set | Engine thrust limit set to 60 percent, before the take-off | Y1 D508 03:21 |
| `ksp_fly` take-off | Take-off to 6,000 m at 250 m/s, heading 143 | Y1 D508 03:21 |
| `ksp_fly` goto, `ksp_warp` | Route toward the aim at 6,000 m and 250 m/s, under physics warp, in four warps | Y1 D508 03:21 onward |
| Prepared sequence | Wait for the start of the descent, thrust limit 28 percent, goto to 1,100 m at 80 m/s, gear down, goto to the aim, autopilot off, throttle cut, brakes set, parachutes fired | before the landing |
| `ksp_science` run | Surface reading near Area FJ-T Delta; the objective was met and paid | Y1 D508 04:29 |

## Mission results

- **The payment, at Y1 D508 04:29, all in one second:** the measuring point, +K$4,400, +2 science and +0.22 reputation, for the surface reading; and the completion of the whole four-point temperature survey, +K$11,241.30 and +0.33 reputation, with no science of its own. The survey's advance of K$6,060 was paid earlier, at Y1 D314.
- **The survey:** complete. Delta was its last open point.
- **The aircraft:** the ninth flight of the design. All 20 parts survived the landing.
- **Not recovered:** the drone stands whole on grassland. No recovery pay and no research from a recovery.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the ninth Dust Drone 3 out on the runway | -K$11,620 | Y1 D508 03:21 |
| Contract payment, surface reading | +K$4,400 | Y1 D508 04:29 |
| Survey completion | +K$11,241.30 | Y1 D508 04:29 |
| **Net of Mission 65, not counting the survey's earlier advance** | **+K$4,021.30** | |

Science from the flight: +2. Reputation: +0.55 (+0.22 and +0.33).

## What changed from Mission 62

[Mission 62](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-eighth-flight/) flew the same drone to the same point on the same route, and ended 1,110 m from Delta by the server's positions. This time the descent and the parachute release ran in one prepared sequence, which timed them: the release came at the aim, with no pause between the last move of the descent and the parachutes. The drone ended about 295 m from the point, close enough for the reading to count. It was not driven afterward.

## What we learned in the simulator

- **The sequence was rehearsed first.** A simulator rehearsal ran the same prepared sequence from the descent: the drone landed upright, with 20 of 20 parts, and its parachutes were active at 80 m/s.
- **The aim sits west of the flat spot.** In the rehearsals the parachutes carried the drone east after the release, so the aim was set west of the flat spot beside the point, and the drone came down near it.

## Anomalies in the live flight, and lessons learned

- **The touchdown figures come from the Flight Director's file; the server has none.** The parachutes were active at 80 m/s, half open and then fully open as the speed fell to about 75 m/s. The touchdown speed was about 4.2 m/s, though the file also notes readings of 6.6 and 7.1 m/s under the open canopies just before, so it is approximate. 106.8 units of liquid fuel were left.
- **The flight guard stepped in once (from the Flight Director's file, which does not say clearly whether this was on the live flight or in a rehearsal).** Over high ground, during the descent from 5,600 m, the drone came within 354 m of the ground and the guard held 300 m of clearance by climbing. Lesson from the Flight Director's file: keep the 6,000 m cruise until nearer the point before the descent starts.
- **No landing picture.** The picture of the runway at night was taken; no picture of the drone after its landing exists.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-65-dust-drone-3-runway-night.png" alt="Dust Drone 3 on the runway at night, dark but readable">
  <figcaption>The ninth Dust Drone 3 on the runway at night, Y1 D508 03:21.</figcaption>
</figure>

No picture of the drone after its landing exists.

## What comes next

- The drone stays where it landed.
- The survey is complete; no open point remains.
- [Mission 66](/ksp-ai-bridge-on-lmp/careers/01/td-06-runway-test/) follows at once: a four-part test craft fires a TD-06 decoupler on the runway.
