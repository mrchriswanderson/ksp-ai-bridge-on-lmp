---
layout: page
title: "Mission 40: a second Sat Probe 7 v3, a synchronous orbit of Minmus"
permalink: /careers/01/minmus-synchronous-satellite/
---

# Mission 40: a second Sat Probe 7 v3, a synchronous orbit of Minmus

- **Flown:** yes, success: a second 44-part uncrewed satellite, a Sat Probe 7 v3 with a seismic accelerometer, stood on the pad between four launch clamps, reached Kerbin orbit, flew to Minmus, was captured, changed its orbital plane and settled into an orbit of 397.7 by 318.0 km that met every limit of the contract; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v3](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), the same design as at mission 37 (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D307 03:23, in orbit of Minmus and the contract paid at Y1 D314 01:26
- **Before this:** [Mission 39: a third Sat Probe 7 v2, a polar orbit of the Mun](/ksp-ai-bridge-on-lmp/careers/01/mun-satellite-polar-orbit/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 6.7 Kerbin days from lift-off to the last burn. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in synchronous orbit of Minmus". The contract fixes the two heights of the orbit, its tilt, where it crosses the equator and where its lowest point lies, with a tolerance on each. The advance of K$60,638 was paid when the contract was accepted, at Y1 D300 01:44, before the roll-out.

The mission was a second flight of the satellite of [mission 37](/ksp-ai-bridge-on-lmp/careers/01/sat-probe-7-v3/), now sent to Minmus. Sat Probe 7 v3 carries a seismic accelerometer, and it rides along: its scan works on a surface, not in orbit.

## The vehicle, and why it was chosen

**Sat Probe 7 v3** (44 parts) is the Sat Probe 7 v2 plus one Double-C seismic accelerometer on the upper-stage tank. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. Below it a Terrier upper stage finishes the orbit and flies on to Minmus, a Swivel stage does the climb, a Thumper booster lifts it off the pad, and four launch clamps hold it until ignition. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The design had flown once, to an orbit of Kerbin, and the budget was ample for Minmus: the five burns of this mission came to about 1,192 m/s against 1,400 m/s asked for, with 442 m/s left.

| Version | Result |
| --- | --- |
| Sat Probe 7 v3, four clamps and one accelerometer | Flown at mission 37 to an equatorial orbit of Kerbin, and here to a synchronous orbit of Minmus |

## What it takes to build it

| | Sat Probe 7 v3 |
| --- | --- |
| Total cost | K$28,685, paid at roll-out; four clamps recovered at ignition for K$800 |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check right after the launch call: 44 of 44 parts, four clamps counted, structure "sound", the most loaded joint at 1.7 percent of its breaking load, a mass of 20.09 metric tons |

## Flight profile

Margaret H directed alone, one live flight, launched at night on Kerbin.

| Phase | What happened |
| --- | --- |
| Pad | 44 of 44 parts and four clamps; structure "sound"; the other Flight Director's clock in step |
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off at Y1 D307 03:23 |
| Orbit | Orbit reached at Y1 D307 03:32: 80.2 by 78.5 km at an inclination of 0.09 degrees, with 1,634 m/s left against a need of 1,600 |
| Transfer | At the first window the program chose the faster path: a 46 s burn of 925 m/s at Y1 D307 03:54 |
| Mid-course | A 9 s burn of 4.56 m/s at Y1 D308 05:02 set the arrival at a low point of 318 km. The arrival plane was not the one the contract named, and turning it before arrival would have cost 78 m/s, so the cheap plane was taken and the turn left for Minmus |
| Capture | A 15 s burn of 227.7 m/s at the lowest point at Y1 D313 02:07 made a circular orbit of 317.7 km |
| Plane change | At Minmus the speed in orbit is only 71 m/s, so turning the orbit by about 90 degrees cost 30.2 m/s: a 10 s burn at Y1 D314 00:10 |
| Last burn | An 8 s burn of 3.2 m/s at Y1 D314 01:26 raised the high point to 397.7 km. The contract was complete at once |

**The plane change in orbit.** The orbit at Minmus is so slow that turning its plane is cheap. The first plan asked for a mid-course correction of 78 m/s to reach the contract's plane before arrival. Instead the program took the cheap arrival plane and made the turn in the circular orbit, at the point where the two planes cross, for 30.2 m/s. Any plane at arrival costs at most about 40 m/s to turn in that circle.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Sat Probe 7 v3 rolled out (-K$28,685). Roll-out check: 44 of 44 parts, four clamps | Y1 D307 03:23 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D307 03:23 |
| `ksp_ascent` | Climb to orbit, 80.2 by 78.5 km | Y1 D307 03:32 |
| `ksp_plan` transfer | Transfer burn of 925 m/s, 46 s | Y1 D307 03:54 |
| `ksp_plan` correct | Mid-course burn of 4.56 m/s, 9 s | Y1 D308 05:02 |
| `ksp_warp` | Six warps in all, 142,812 s, announced to the other Flight Director before each | Y1 D307 to Y1 D314 |
| `ksp_plan` circularize | Capture burn of 227.7 m/s, 15 s | Y1 D313 02:07 |
| `ksp_node` | Plane-change burn of 30.2 m/s, 10 s | Y1 D314 00:10 |
| `ksp_plan` set apoapsis | Last burn of 3.2 m/s, 8 s | Y1 D314 01:26 |

## Mission results

- **The contract:** "Position satellite in synchronous orbit of Minmus" completed at Y1 D314 01:26 and paid +K$155,384, +15 science and +6.22 reputation.
- **The orbit:** 397.7 by 318.0 km at an inclination of 18.6 degrees, inside every limit of the contract.
- **The accelerometer:** it only rode along; a scan needs a surface, so no reading was taken.
- **Not recovered:** the satellite stays in orbit of Minmus, with 442 m/s left. Right after the contract, Margaret H began moving it to a new orbit for another contract.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, before the roll-out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$60,638 | Y1 D300 01:44 |
| Rolling Sat Probe 7 v3 out to the pad | -K$28,685 | Y1 D307 03:23 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D307 03:23 |
| Contract reward | +K$155,384 | Y1 D314 01:26 |
| **Net without the advance** | **+K$127,499** | |
| **Net with the advance** | **+K$188,137** | |

## What we learned in the simulator

- **The date sets the plane.** The rehearsal in the simulator gave a different arrival plane from the live flight, because the two clocks differ. The plan has to be run again with the live date.
- **Turn the plane at Minmus.** The orbit at Minmus is slow, so a plane change in the circle costs far less than a correction on the way.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **A plan that was refused.** The mid-course plan for the contract's exact plane was refused, and the plane that fits it cost 78 m/s. Lesson: read the planes on offer at arrival and compare the cost of turning later.
- **Contract parts count the craft in flight.** A later Minmus contract that asks for a thermometer and an accelerometer showed those objectives as met from this craft once the contract was accepted. Lesson: such a contract counts the parts of flown craft.
- **Six warps, one flight.** Each warp was announced to the other Flight Director first.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-40-sat-probe-7-v3-pad-clamps-night.png" alt="Sat Probe 7 v3 on the pad at night, held by four launch clamps">
  <figcaption>Sat Probe 7 v3 on the pad at night, held by its four launch clamps.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-40-sat-probe-7-v3-liftoff-night.png" alt="Sat Probe 7 v3 lifting off at night with the pad lamp lit">
  <figcaption>Sat Probe 7 v3 lifting off at night, the pad lamp lit.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-40-sat-probe-7-v3-in-minmus-orbit.png" alt="A dim satellite against the stars">
  <figcaption>The satellite in its orbit of Minmus, dim against the stars. Minmus is not in the picture.</figcaption>
</figure>

**What comes next:** the satellite stays in orbit of Minmus for now; Margaret H began moving it to a new orbit for another contract.
