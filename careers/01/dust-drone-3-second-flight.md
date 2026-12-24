---
layout: page
title: "Mission 31: the second Dust Drone 3, the survey completed"
permalink: /careers/01/dust-drone-3-second-flight/
---

# Mission 31: the second Dust Drone 3, the survey completed

- **Flown:** yes, success: a second 20-part uncrewed jet drone of the same design took off from the runway in daylight, cruised 843 km, landed under three parachutes at dusk about 160 m from Gamma Site and completed the contract "Conduct temperature surveys of Kerbin near Kerman's Dust"
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the second aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D274 04:58, landed at Y1 D275 00:05
- **Before this:** [Mission 30: Dust Drone 3, the first survey by aircraft](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3/)
- **News story:** [The second drone completes the survey](/ksp-ai-bridge-on-lmp/news/second-drone-completes-the-survey/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took about 1 h 07 min of Kerbin time (4,026 s) from the roll-out to the landing. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Read the third survey point, Gamma Site, of the contract "Conduct temperature surveys of Kerbin near Kerman's Dust". [Mission 30](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3/) landed between Alpha Site and Beta Site and was paid for those two points; Gamma Site lay 1.96 km from the landing and 120 m higher, out of reach for a drone that is unsafe to drive on a slope. The program flew a second drone of the same design and aimed it at Gamma Site itself. The server gave the second drone the same name as the first.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in Mission 30: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change. It had flown the 843 km once and landed whole, and the only fault of the first flight was the aim. The full parts list and the history of the design, including the earlier drones that failed in the simulator, are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**What changed was the plan, not the craft.** The first drone was aimed at the point between Alpha Site and Beta Site and landed 140 m from Alpha Site. The second drone was aimed at Gamma Site, and its approach was set up to put the parachute drop over that point.

## What it takes to build it

| | Dust Drone 3 |
| --- | --- |
| Total cost | K$11,620, paid at roll-out |
| Buildings | The Space Plane Hangar; no building bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | Aerodynamics researched; no launch clamps, because an aircraft rolls out on the runway |

## Flight profile

Margaret H directed alone, one live flight.

| Phase | What happened |
| --- | --- |
| Runway | Rolled out and engines lit at Y1 D274 04:58, in daylight at the Space Center this time; in the air at once |
| Climb | 6,000 m at 250 m/s |
| Cruise | 843 km. One server warp of 2,552.4 s to Y1 D275 00:00, and a 4x physics warp in the cruise |
| Retarget | At 56 km from the sites the target was switched to Gamma Site. Engine thrust was set to 25 percent and the drone glided down to 1,000 m at 80 m/s, climbing to 4,600 m over high ground on the way |
| Approach | Normal time was restored at 14 km, thrust set to 12 percent and the gear lowered. The route ended 199 m from Gamma Site; the autopilot was switched off and the throttle cut |
| Parachutes | Fired at 71 m/s and 824 m above the ground, then a steady descent at about 7 m/s with almost no drift: 0.2 km from the drop point to the landing |
| Landing | Touchdown upright at latitude -51.784 and longitude 0.683, in the grasslands, at Y1 D275 00:05. All 20 parts survived and the parachutes cut themselves. Brakes on at touchdown |
| Readings | One temperature reading at the landing point completed Gamma Site and the contract at once |

The landing was about 160 m from Gamma Site, by the estimate of Flight Director Margaret H. The fuel left was 112 of 300 units. The drone stays where it landed, with the brakes on, the gear down and the engine limited to 12 percent thrust.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y1 D274 04:58 |
| `ksp_control` throttle | Engine lit, take-off roll, in the air | Y1 D274 04:58 |
| Autopilot | Climb to 6,000 m and 250 m/s, then the route to the sites, switched to Gamma Site at 56 km | Y1 D274 04:58 |
| Warp | One server warp of 2,552.4 s, and a 4x physics warp in the cruise | to Y1 D275 00:00 |
| `ksp_control` stage | Parachutes fired at 71 m/s, 824 m above the ground | Y1 D275 00:05 |
| Landing | Touchdown at about 7 m/s; brakes on | Y1 D275 00:05 |
| Contract payments | Third survey point paid; the contract completed | Y1 D275 00:05 |

## Mission results

- **The contract:** the third survey point paid +K$8,800, +3 science and +1.73 reputation at Y1 D275 00:05, and the contract "Conduct temperature surveys of Kerbin near Kerman's Dust" completed at once: +K$55,104, no science and +4.80 reputation.
- **The aircraft:** the second flight of the design, and the first contract completed by aircraft. All 20 parts survived.
- **Not recovered:** the drone is parked whole near Gamma Site. No recovery pay and no research from a recovery.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the second Dust Drone 3 out on the runway | -K$11,620 | Y1 D274 04:58 |
| Contract payment, third survey point | +K$8,800 | Y1 D275 00:05 |
| Contract completion | +K$55,104 | Y1 D275 00:05 |
| **Net of Mission 31** | **+K$52,284** | |

Science from the flight: +3. Reputation: +6.53.

Both flights together, Missions 30 and 31: +K$58,264, +9 science and +10.03 reputation.

## What we learned in the simulator

The same route was flown in the simulator for Mission 30, and the live flight matched it again.

- **Aim at the point, not between points.** A landing 140 m from a survey point counted; a landing 1.96 km away did not. The first drone showed that the waypoint radius lies between 0.48 km and 1.96 km. The second landing, 160 m away, counted.
- **A low thrust limit makes the approach safe.** The engine limited to 25 percent for the descent and 12 percent for the last kilometers gave a slow, steady approach, and the drone hung level under its parachutes.
- **The gear must be down.** The gear was lowered before the parachutes, as the first mission taught.

## Anomalies in the live flight, and lessons learned

- **None in the flight.** All 20 parts survived and the descent matched the earlier flight. The only fault of Mission 30, the aim, was the one thing changed.
- **The landing was at dusk.** The take-off was in daylight this time, but the 2,552.4 s of server warp carried the drone to dusk at Kerman's Dust, so the pictures of the descent and the landing are dim.
- **Two drones, one name.** The server gave the second drone the same name as the first, so the two are told apart by their parking places: the first near Alpha Site, the second near Gamma Site.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-31-dust-drone-3-runway.png" alt="Dust Drone 3 just off a pale strip of ground in daylight, with its shadow under it">
  <figcaption>The second Dust Drone 3 just off the runway in daylight, Y1 D274 04:58, with its shadow under it.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-31-dust-drone-3-under-parachutes-dusk.png" alt="Dust Drone 3 under its parachutes at dusk over dark ground, with a glow on the horizon">
  <figcaption>Under its parachutes at dusk, with a glow on the horizon.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-31-dust-drone-3-landed-dusk.png" alt="Dust Drone 3 on the ground at dusk, dim">
  <figcaption>Landed beside Gamma Site at dusk, Y1 D275 00:05.</figcaption>
</figure>

**What comes next:** the contract is complete. Both drones stay parked near Kerman's Dust.
