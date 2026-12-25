---
layout: page
title: "Mission 39: a third Sat Probe 7 v2, a polar orbit of the Mun"
permalink: /careers/01/mun-satellite-polar-orbit/
---

# Mission 39: a third Sat Probe 7 v2, a polar orbit of the Mun

- **Flown:** yes, success: a third 43-part uncrewed satellite named Sat Probe 7 v2 stood on the pad between four launch clamps, which let go at ignition, reached Kerbin orbit, waited in orbit for the right transfer window, flew to the Mun, was captured and settled into a polar orbit of 189.5 by 165.9 km that met every limit of the contract; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v2](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), the same design as at missions 34 and 36 (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D303 05:52, in orbit of the Mun and the contract paid at Y1 D307 03:21
- **Before this:** [Mission 38: Crew Ferry 1 v2, the first crewed docking](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-docking/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 3.9 Kerbin days from lift-off to the last burn. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in a polar orbit of The Mun". The contract fixes the height of the orbit, an inclination of 90 degrees and where the orbit crosses the equator, with a tolerance on each. The advance of K$33,600 was paid when the contract was accepted, before the roll-out.

The mission was a third flight of the clamped satellite of [mission 34](/ksp-ai-bridge-on-lmp/careers/01/sat-probe-7-v2/) and [mission 36](/ksp-ai-bridge-on-lmp/careers/01/mun-satellite-second-orbit/), now sent over the poles of the Mun. Three craft named Sat Probe 7 v2 are now at the Mun.

## The vehicle, and why it was chosen

**Sat Probe 7 v2** (43 parts) is the Sat Probe 7 launcher with four launch clamps added and nothing else changed. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. Below it a Terrier upper stage finishes the orbit and flies on to the Mun, a Swivel stage does the climb, and a Thumper booster lifts it off the pad. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The same craft had flown to the Mun twice and had budget to spare: the four burns of this mission came to about 1,240 m/s against 1,400 m/s asked for, with 419 m/s left. A polar orbit needs a plane change on the way, and the v2 had the fuel for it.

| Version | Result |
| --- | --- |
| Sat Probe 7 v2, four clamps | Flown at mission 34 to a retrograde Mun orbit of 522.1 by 379.9 km, at mission 36 to 203.6 by 203.5 km, and here to a polar orbit of 189.5 by 165.9 km |

## What it takes to build it

| | Sat Probe 7 v2 |
| --- | --- |
| Total cost | K$22,685, paid at roll-out; four clamps recovered at ignition for K$800 |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check right after the launch call: 43 of 43 parts, four clamps counted, structure "sound", the most loaded joint at 1.7 percent of its breaking load, a mass of 20.09 metric tons |

## Flight profile

Margaret H directed alone, one live flight, in daylight on Kerbin.

| Phase | What happened |
| --- | --- |
| Pad | 43 of 43 parts and four clamps; structure "sound"; the other Flight Director's clock in step |
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off at Y1 D303 05:52 |
| Orbit | Orbit reached at Y1 D304 00:01: 79.8 by 78.5 km at an inclination of 0.1 degrees, with 1,659 m/s left against a need of 1,600 |
| Window | Each later transfer window changes the arrival plane by 4.76 degrees. The program waited in Kerbin orbit, with a warp of 38,030 s, for the window whose arrival plane lay in reach of the polar plane |
| Transfer | A 43 s burn of 856.9 m/s at Y1 D305 04:38 |
| Mid-course | A 12 s burn of 133.8 m/s at Y1 D305 04:43 turned the plane of the arrival to an inclination of 90.08 degrees, with the closest point of the path to the Mun at 166 km |
| Coast | A long warp to the Mun's sphere of influence |
| Capture | A 16 s burn of 243.2 m/s at the lowest point at Y1 D307 01:56 made a circular orbit of 165.9 km at an inclination of 89.45 degrees |
| Last burn | A 10 s burn of 6.52 m/s at Y1 D307 03:21 raised the high point to 189.5 km. The contract was complete at once |

**The plane change.** A polar orbit needs a plane very different from the one that a plain transfer arrives in. The program chose the window first, so that the arrival plane was already within reach of the polar plane, and then paid 133.8 m/s of mid-course burn for the rest, a fraction of what a plane change in the Mun's orbit would have cost.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Sat Probe 7 v2 rolled out (-K$22,685). Roll-out check: 43 of 43 parts, four clamps | Y1 D303 05:52 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D303 05:52 |
| `ksp_ascent` | Climb to orbit, 79.8 by 78.5 km | Y1 D304 00:01 |
| `ksp_plan` transfer | Transfer burn of 856.9 m/s, 43 s | Y1 D305 04:38 |
| `ksp_plan` correct | Mid-course burn of 133.8 m/s, 12 s, to the polar plane | Y1 D305 04:43 |
| `ksp_warp` | Five warps in all, 76,243 s, announced to the other Flight Director before each | Y1 D303 to Y1 D307 |
| `ksp_plan` circularize | Capture burn of 243.2 m/s, 16 s | Y1 D307 01:56 |
| `ksp_plan` set apoapsis | Last burn of 6.52 m/s, 10 s | Y1 D307 03:21 |

## Mission results

- **The contract:** "Position satellite in a polar orbit of The Mun" completed at Y1 D307 03:21 and paid +K$86,100 and +3.97 reputation, with no science.
- **The orbit:** 189.5 by 165.9 km at an inclination of 89.45 degrees, inside every limit of the contract.
- **The clamps:** all four let go at ignition and nothing else came off the craft.
- **Not recovered:** the satellite stays in orbit of the Mun, with 419 m/s left.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, before the roll-out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$33,600 | before Y1 D303 05:52 |
| Rolling Sat Probe 7 v2 out to the pad | -K$22,685 | Y1 D303 05:52 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D303 05:52 |
| Contract reward | +K$86,100 | Y1 D307 03:21 |
| **Net without the advance** | **+K$64,215** | |
| **Net with the advance** | **+K$97,815** | |

### The same hour at Minmus

At Y1 D303 05:51 a landed probe on Minmus completed the contract "Science data from surface of Minmus". The reading was sent from the surface, and the contract paid +K$66,412, +3 science and +2.78 reputation. These funds are not part of this mission and are left out of the table above.

## What we learned in the simulator

- **Pick the window for the plane.** Counting windows until the arrival plane came near the polar plane kept the mid-course burn to 133.8 m/s.
- **Wide tolerances find the cheap burn.** Allowing the crossing point 20 degrees and the tilt 3 degrees found a mid-course burn that the exact plane would have made dearer.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **A long wait for a window.** The flight spent about 38,000 s of warp in Kerbin orbit for one transfer window. Lesson: a contract that names a plane is cheaper to fly when the launch or the wait is timed for it, and the wait costs nothing in fuel.
- **Five warps, one flight.** Each warp was announced to the other Flight Director first, and the shared alarm stopped the long warp 60 s before the transfer burn.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-39-sat-probe-7-v2-pad-clamps.png" alt="Sat Probe 7 v2 on the pad in daylight, held by four launch clamps">
  <figcaption>Sat Probe 7 v2 on the pad in daylight, held by its four launch clamps.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-39-sat-probe-7-v2-liftoff.png" alt="Sat Probe 7 v2 lifting off in daylight">
  <figcaption>Sat Probe 7 v2 lifting off in daylight at Y1 D303 05:52.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-39-sat-probe-7-v2-in-polar-mun-orbit.png" alt="The satellite alone against the stars">
  <figcaption>The satellite in its polar orbit of the Mun, alone against the stars. The Mun is not in the picture.</figcaption>
</figure>

**What comes next:** the satellite stays in orbit of the Mun; the next satellite flight is [mission 40](/ksp-ai-bridge-on-lmp/careers/01/minmus-synchronous-satellite/).
