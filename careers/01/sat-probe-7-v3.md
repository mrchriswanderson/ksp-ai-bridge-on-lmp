---
layout: page
title: "Mission 37: Sat Probe 7 v3, an equatorial orbit of Kerbin"
permalink: /careers/01/sat-probe-7-v3/
---

# Mission 37: Sat Probe 7 v3, an equatorial orbit of Kerbin

- **Flown:** yes, success: a 44-part uncrewed satellite stood on the pad between four launch clamps, reached Kerbin orbit, climbed to an egg-shaped equatorial orbit of 8,650.8 by 5,131.4 km that met every limit of the contract, and was then moved clear of a future meeting with the Mun; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v3](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), the Sat Probe 7 v2 with one seismic accelerometer added (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out at Y1 D300 01:44, in the air at Y1 D300 01:45, the contract paid at Y1 D301 02:08
- **Before this:** [Mission 36: a second Sat Probe 7 v2, a circular orbit of the Mun](/ksp-ai-bridge-on-lmp/careers/01/mun-satellite-second-orbit/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 1.1 Kerbin days from lift-off to the last burn of the contract. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in an equatorial orbit of Kerbin". The contract fixes the two heights of the orbit, an inclination of zero, and where the lowest point lies over the equator, with a tolerance on each. The contract also asked for a seismic accelerometer aboard, so the craft carried one.

## The vehicle, and why it was chosen

**Sat Probe 7 v3** (44 parts) is the Sat Probe 7 v2 plus one Double-C seismic accelerometer on the upper-stage tank. Everything else is as at [mission 36](/ksp-ai-bridge-on-lmp/careers/01/mun-satellite-second-orbit/): an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer, a Communotron 16 antenna, a Terrier upper stage, a Swivel stage, a Thumper booster and four launch clamps. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The contract needed the accelerometer aboard, and the v2 launcher already had more than enough speed for an orbit of this height. The accelerometer only rides along: its scan works on a surface, not in orbit.

| Version | Result |
| --- | --- |
| Sat Probe 7 v2, four clamps | Flown at missions 34 and 36, to orbits of the Mun |
| Sat Probe 7 v3, four clamps and one accelerometer | Flown here, to an equatorial orbit of Kerbin |

## What it takes to build it

| | Sat Probe 7 v3 |
| --- | --- |
| Total cost | K$28,685, paid at roll-out, K$6,000 more than the v2 for the accelerometer; four clamps recovered at ignition for K$800 |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check right after the launch call: 44 of 44 parts, four clamps counted, structure "sound", the most loaded joint at 1.7 percent of its breaking load, a mass of 20.09 metric tons |

## Flight profile

Margaret H directed alone, one live flight.

| Phase | What happened |
| --- | --- |
| Pad | 44 of 44 parts and four clamps; structure "sound" |
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off at Y1 D300 01:45. The Thumper burned out after 42 s and the Swivel after 101 s |
| Orbit | Orbit reached at Y1 D300 01:54: 79.9 by 78.5 km at an inclination of 0.10 degrees, with 1,640 m/s left against a need of 1,600 |
| First burn | The contract names where the lowest point must lie over the equator. The program worked out which point of the orbit lay in that direction and burned there: 842 m/s prograde for 43 s at Y1 D300 02:16, raising the high point to 9,569 km from the center of Kerbin |
| Warp | A long warp to the high point |
| Second burn | A 17 s burn of 291.9 m/s at the high point at Y1 D301 02:08 raised the low point to 5,131 km. The lowest point lay at the longitude the contract named, exactly |
| Clearing burn | After a long warp, a retrograde burn of 15.5 m/s for 9 s at Y1 D303 00:33 lowered the high point to 8,650.8 km |

**The clearing burn.** The orbit that the contract asked for crosses the sphere of the Mun's pull. The program's checking tool showed a meeting with the Mun about 64,700 s later, with the path meeting the surface. The contract was already paid, but a long warp past that time would have lost the satellite. A small burn at the lowest point took the high point down by about 100 km, and a check over all craft then showed nothing happening by itself for a long time.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Sat Probe 7 v3 rolled out (-K$28,685). Roll-out check: 44 of 44 parts, four clamps | Y1 D300 01:44 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D300 01:45 |
| `ksp_ascent` | Climb to orbit, 79.9 by 78.5 km | Y1 D300 01:54 |
| `ksp_node` | First burn, 842 m/s, 43 s | Y1 D300 02:16 |
| `ksp_plan` set periapsis | Second burn, 291.9 m/s, 17 s, at the high point | Y1 D301 02:08 |
| `ksp_plan` set apoapsis | Clearing burn, 15.5 m/s, 9 s | Y1 D303 00:33 |

## Mission results

- **The contract:** "Position satellite in an equatorial orbit of Kerbin" completed at Y1 D301 02:08 and paid +K$113,006, +6 science and +9.49 reputation.
- **The orbit at completion:** 9,569 by 5,131 km at an inclination of 0.1 degrees, inside every limit of the contract. After the clearing burn the orbit is 8,650.8 by 5,131.4 km at the same inclination.
- **The accelerometer:** it was carried because the contract asked for it. A scan needs a surface, so no reading was taken.
- **Not recovered:** the satellite stays in orbit of Kerbin, with 490 m/s left.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. Advances of other contracts paid while the craft stood on the pad are not part of this mission and are left out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling Sat Probe 7 v3 out to the pad | -K$28,685 | Y1 D300 01:44 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D300 01:45 |
| Contract reward | +K$113,006 | Y1 D301 02:08 |
| **Net without the advances** | **+K$85,121** | |

The contract's own advance of K$44,100 was paid at Y1 D280 02:25, before the roll-out; with it the contract brought the program +K$129,221.

### The same moment at Minmus

At Y1 D303 00:33 Sat Probe 15, already in orbit of Minmus, was switched to and completed "Science data from space around Minmus". The probe's instruments were read and sent by the Communotron 16, and the contract paid +K$46,750, +3 science and +2.23 reputation.

## What we learned in the simulator

- **The lowest point sets the longitude.** The contract names where the lowest point lies. Counting from the orbit's own tilt and rotation how far ahead that point lay gave the exact burn time, and the orbit met the longitude exactly.
- **Check the orbit against the Mun.** An orbit of this size reaches the Mun's neighborhood. A check over all craft before a long warp is cheap, and the clearing burn cost 15.5 m/s.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **A future meeting with the Mun.** The orbit that met the contract crossed the Mun's sphere of pull, and a long warp would have carried the satellite into it. Lesson: after a contract orbit, check for encounters before any long warp, and move the satellite clear if one is found.
- **Contract parts count the craft in flight.** A later Minmus contract already showed "Have a mystery goo unit" and "Have an accelerometer" as met from this craft before it reached orbit. Lesson: such a contract counts the parts of flown craft, so a craft launched after the contract is accepted is needed for it.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-37-sat-probe-7-v3-in-kerbin-orbit.png" alt="The satellite against the Sun, a dark round body at the far left">
  <figcaption>The satellite in its orbit, against the Sun.</figcaption>
</figure>

**What comes next:** the satellite stays in orbit of Kerbin.
