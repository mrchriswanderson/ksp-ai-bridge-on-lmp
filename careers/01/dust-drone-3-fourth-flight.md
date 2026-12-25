---
layout: page
title: "Mission 53: Dust Drone 3 again, one more survey point"
permalink: /careers/01/dust-drone-3-fourth-flight/
---

# Mission 53: Dust Drone 3 again, one more survey point

- **Flown:** yes, success: a fourth 20-part uncrewed jet drone of the same design took off from the runway at night, flew about 850 km, came down by parachute 0.40 km from the survey point, upright and whole, and took a surface temperature reading; one measuring point of a survey was paid, and the survey named a further point
- **Craft flown:** [Dust Drone 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/), version v1, the fourth aircraft built to this design, with no launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D420 02:08, landed and paid at Y1 D420 03:14
- **Before this:** [Mission 52: Sat Probe 7 v3 in a polar orbit of Kerbin](/ksp-ai-bridge-on-lmp/careers/01/kerbin-polar-satellite/)
- **News story:** [Dust Drone 3 flies a fourth time](/ksp-ai-bridge-on-lmp/news/dust-drone-3-flies-a-fourth-time/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took about 1 h 6 min of Kerbin time (3,960 s) from the roll-out to the landing. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

A temperature survey near Kerman's Dust, the kind that [Mission 30](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3/), [Mission 31](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-second-flight/) and [Mission 45](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-third-flight/) flew, had named its next point: a surface reading at Area FJ-T Beta. The program flew a fourth drone of the same design to land beside it and take the reading.

Each payment is for one measuring point. After the reading the survey named a further point, so the survey did not finish.

## The vehicle, and why it was chosen

The craft is the same **Dust Drone 3** as in the three earlier flights: 20 parts, 5.95 metric tons, K$11,620 paid at roll-out, uncrewed, with one Wheesley jet engine, two swept wing pairs and three Mk2-R radial parachutes on the rear tank. The design needed no change: it had flown three times and landed whole each time. The full parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/dust-drone-3/).

**Why a drone with parachutes.** Beta stands on a steep hillside, about 19 degrees, and the flattest ground near it lies about 330 m to the south. A parachute descent is vertical and needs no run, so a drone could come down close to the point; a landing on wheels had been tried in the simulator and was not safe (see below).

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
| Runway | Rolled out and engine lit at Y1 D420 02:08, at night at the Space Center; in the air at once, 20 of 20 parts, with the thrust limit at 60 percent |
| Climb and cruise | 6,000 m at 250 m/s toward Beta, about 850 km. Three warps in the flight at 3x physics warp, 1,978.8 s in all. With the limit at 60 percent the engine ran at 86 percent throttle, and 121.5 units of liquid fuel were left 64.5 km from the point |
| Descent | From 64.5 km out the descent to 1,000 m at 80 m/s began. The terrain guard held the drone 300 m above 3.4 km highlands on the way down. At 12.5 km out the gear went down and the thrust limit was lowered to 25 percent; the speed fell to 58 m/s over a rise and came back to 80 |
| Parachutes | The drone passed 299 m from the aim point at 1,000 m, about 890 m above the ground, at 80 m/s. The autopilot was switched off, the throttle cut and the brakes set, and the three parachutes fired at 80 m/s; they were open at 6.5 m/s |
| Landing | Touchdown upright, 0.40 km from Beta, at latitude -51.44 and longitude 1.62, with all 20 parts. The descent rate was 6.8 m/s at 103 m above the ground and 0.6 m/s at the last reading on the ground. Brakes on, gear down |
| Reading | A surface temperature reading at the landing point, and the payment at Y1 D420 03:14 |

The drone was not recovered. It stands at the landing point with the brakes on, the gear down and about 107 units of liquid fuel left; its parachutes are spent. Five Dust Drone 3 craft now exist: four stand landed on Kerbin and one is flying.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Dust Drone 3 rolled out on the runway (-K$11,620) | Y1 D420 02:08 |
| `ksp_part_action` set | Engine thrust limit set to 60 percent, before the take-off | Y1 D420 02:08 |
| `ksp_fly` take-off | Take-off to 6,000 m at 250 m/s | Y1 D420 02:08 |
| `ksp_fly` goto | Route to the aim point near Beta, three warps at 3x physics warp | Y1 D420 02:08 to 03:14 |
| `ksp_fly` goto, descent | Descent to 1,000 m at 80 m/s from 64.5 km out; gear down and thrust limit 25 percent at 12.5 km | Y1 D420, shortly before 03:14 |
| `ksp_control` stage | Autopilot off, throttle cut, brakes set, parachutes fired at 80 m/s | Y1 D420 03:14 |
| Landing and reading | Touchdown at Beta; surface reading; payment | Y1 D420 03:14 |

## Mission results

- **The payment:** one measuring point of a temperature survey, +K$4,400, +2 science and +0.28 reputation at Y1 D420 03:14. There was no payment in flight.
- **The survey:** it named a further point, 2.8 km from the landing point (Area FJ-T Gamma), so it has not finished.
- **The aircraft:** the fourth flight of the design. All 20 parts survived.
- **Not recovered:** the drone is parked whole near Beta. No recovery pay and no research from a recovery.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the fourth Dust Drone 3 out on the runway | -K$11,620 | Y1 D420 02:08 |
| Contract payment, surface reading | +K$4,400 | Y1 D420 03:14 |
| **Net of Mission 53** | **-K$7,220** | |

Science from the flight: +2. Reputation: +0.28.

The flight did not pay for itself in funds: the point is one of a chain, and each further point pays again.

## What we learned in the simulator

- **A hop by wheels is not safe.** A drone spawned on a 5 degree slope with its brakes off rolled down and flipped on its back. A take-off from grass worked, but the low approach to Beta flew both wings into rising ground 2.6 km short of the point. The survey point needed a new drone from the runway with parachutes.
- **Set the thrust limit before the cruise.** With no limit set, the speed hold ran the engine at full throttle and the fuel ran short; with the limit at 60 percent before the take-off the cruise used about 0.23 liters of liquid fuel per km.
- **Do not start the descent over the highlands.** A long route through a second survey zone, flown in the simulator, began its descent 79 km out over high ground and the drone struck the terrain 52 km short of its point. The live flight stayed at 6,000 m until about 64.5 km out, over lower ground, and held a 300 m clearance over the highlands on the way down.
- **Plan the chute point a little early.** The drone drifted about 600 m forward under its parachutes, so the touchdown came 0.40 km from Beta.

## Anomalies in the live flight, and lessons learned

- **The speed fell over a rise.** With the thrust limit at 25 percent the drone slowed to 58 m/s over the rise 12.5 km out and came back to 80 m/s.
- **The parachutes carried the drone past the point.** It came down 0.40 km from Beta, 340 m south and 212 m east of it. Lesson: release the parachutes about 200 m before the aim point to center the landing on Beta.
- **The survey did not finish.** The reading opened a further point 2.8 km away. The drone has no parachutes left, and the landing program is made for a runway, so another craft is needed for the next point.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-53-dust-drone-3-runway-night.png" alt="Dust Drone 3 standing on its wheels on the runway at night">
  <figcaption>The fourth Dust Drone 3 on its wheels on the runway at night, Y1 D420 02:08.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-53-dust-drone-3-climbing-out-night.png" alt="Dust Drone 3 banking away over the shore at night">
  <figcaption>Climbing out at night, banking away over the shore.</figcaption>
</figure>

No picture of the landing was taken.

## What comes next

- The drone stays where it landed.
- The survey's next point is 2.8 km away; it needs another craft.
- Mission 54 flew next: [a fifth Dust Drone 3 took three more survey points](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-fifth-flight/).
