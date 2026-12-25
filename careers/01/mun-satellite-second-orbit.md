---
layout: page
title: "Mission 36: a second Sat Probe 7 v2, a circular orbit of the Mun"
permalink: /careers/01/mun-satellite-second-orbit/
---

# Mission 36: a second Sat Probe 7 v2, a circular orbit of the Mun

- **Flown:** yes, success: a second 43-part uncrewed satellite named Sat Probe 7 v2 stood on the pad between four launch clamps, which let go at ignition, reached Kerbin orbit, flew to the Mun, was captured and settled into a near-circular retrograde orbit of 203.6 by 203.5 km that met every limit of the contract; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v2](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), the same design as at mission 34 (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D297 02:36, in orbit of the Mun and the contract paid at Y1 D300 01:43
- **Before this:** [Mission 35: the first flag at Minmus](/ksp-ai-bridge-on-lmp/careers/01/minmus-first-flag/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 2.9 Kerbin days from lift-off to the last burn. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in a specific orbit of The Mun". The contract fixes the height of the orbit, its tilt and where it crosses the equator, with a tolerance on each. This one asked for a near-circular retrograde orbit of about 204 km at an inclination of 177.8 degrees, around the Mun against its turning. The advance of K$33,600 was paid when the contract was accepted, at Y1 D280 02:25, before the roll-out.

The mission was a second flight of the clamped satellite of [mission 34](/ksp-ai-bridge-on-lmp/careers/01/sat-probe-7-v2/), now sent to a low, circular orbit instead of a high, egg-shaped one. Two craft named Sat Probe 7 v2 are now at the Mun.

## The vehicle, and why it was chosen

**Sat Probe 7 v2** (43 parts) is the Sat Probe 7 launcher with four launch clamps added and nothing else changed. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. Below it a Terrier upper stage finishes the orbit and flies on to the Mun, a Swivel stage does the climb, and a Thumper booster lifts it off the pad. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The same craft had just flown the Mun transfer at mission 34 and had budget to spare: the three burns of this mission came to about 1,101 m/s against 1,250 m/s allowed. No new design was needed.

| Version | Result |
| --- | --- |
| Sat Probe 7 v1, no clamps | Flown before, to a Mun orbit of 1,117.4 by 1,110.8 km at inclination 47.9 |
| Sat Probe 7 v2, four clamps | Flown at mission 34 to a retrograde Mun orbit of 522.1 by 379.9 km, and again here to 203.6 by 203.5 km |

## What it takes to build it

| | Sat Probe 7 v2 |
| --- | --- |
| Total cost | K$22,685, paid at roll-out; four clamps recovered at ignition for K$800 |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check right after the launch call: 43 of 43 parts, four clamps counted, structure "sound", the most loaded joint at 1.7 percent of its breaking load, a mass of 20.09 metric tons |

## Flight profile

Margaret H directed alone, one live flight, at night on Kerbin.

| Phase | What happened |
| --- | --- |
| Pad | 43 of 43 parts and four clamps; structure "sound"; the other Flight Director's clock in step |
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off at Y1 D297 02:36. The Thumper burned out after 42 s and the Swivel after 101 s |
| Orbit | Orbit reached at Y1 D297 02:45: 80.1 by 78.5 km at an inclination of 0.09 degrees, with 1,652 m/s left against a need of 1,600 |
| Window | Each later transfer window changes the arrival plane by 4.76 degrees. The program counted windows until the plane that the contract wanted, with a small trim, was in reach: the fourteenth |
| Transfer | After a long warp, a 43 s burn of 857.5 m/s at Y1 D298 04:29 |
| Mid-course | A 10 s burn of 7.55 m/s at Y1 D298 04:35 set the plane of the arrival |
| Coast | A second long warp to the Mun's sphere of influence |
| Capture | A 15 s burn of 236.3 m/s at the lowest point at Y1 D300 01:42: a near-circular orbit of 203.6 by 203.5 km at an inclination of 177.8 degrees. The contract was complete one minute later |

**The mid-course burn.** The first plan for the mid-course burn asked for the exact plane of the contract and chose a burn of 70.8 m/s that would have dropped the arrival's closest point to Kerbin to 37 km, inside the air. It was not flown. The plan was run again with a wider allowed error on the crossing point and the tilt, and with an early burn time: it gave 7.55 m/s, well inside the contract's tolerances.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Sat Probe 7 v2 rolled out (-K$22,685). Roll-out check: 43 of 43 parts, four clamps | Y1 D297 02:36 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D297 02:36 |
| `ksp_ascent` | Climb to orbit, 80.1 by 78.5 km | Y1 D297 02:45 |
| `ksp_plan` transfer | Transfer burn of 857.5 m/s, 43 s | Y1 D298 04:29 |
| `ksp_plan` correct | Mid-course burn of 7.55 m/s, 10 s | Y1 D298 04:35 |
| `ksp_warp` | Four warps in all, 60,638 s, announced to the other Flight Director before each | Y1 D297 to Y1 D300 |
| `ksp_plan` circularize | Capture burn of 236.3 m/s, 15 s | Y1 D300 01:42 |

## Mission results

- **The contract:** "Position satellite in a specific orbit of The Mun" completed at Y1 D300 01:43 and paid +K$90,405, +9 science and +4.46 reputation.
- **The orbit:** 203.6 by 203.5 km at an inclination of 177.8 degrees (retrograde), almost perfectly circular, inside every limit of the contract.
- **The clamps:** all four let go at ignition and nothing else came off the craft.
- **Not recovered:** the satellite stays in orbit of the Mun, with 551 m/s left.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, before the roll-out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$33,600 | Y1 D280 02:25 |
| Rolling Sat Probe 7 v2 out to the pad | -K$22,685 | Y1 D297 02:36 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D297 02:36 |
| Contract reward | +K$90,405 | Y1 D300 01:43 |
| **Net without the advance** | **+K$68,520** | |
| **Net with the advance** | **+K$102,120** | |

## What we learned in the simulator

- **The window sets the plane.** Counting windows until the arrival plane came within reach of the contract's plane saved a large plane change at the Mun.
- **Wide tolerances find the cheap burn.** Asking for the contract's exact plane produced a costly and unsafe mid-course burn; allowing the crossing point 15 degrees and the tilt 3 degrees, and burning early, cut the cost to a tenth.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **A burn that dips into the air.** The first plan for the mid-course burn would have lowered the closest point of the path to Kerbin to 37 km, and later burn times were dearer still, at 108 to 224 m/s. Lesson: read the closest point to Kerbin of a mid-course plan before flying it, and loosen the tolerances to find the cheap one.
- **Four warps, one flight.** Each warp was announced to the other Flight Director first, and the shared alarm stopped it 60 s before the next burn.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-36-sat-probe-7-v2-in-mun-orbit.png" alt="The satellite dark against the Sun, the edge of the Mun at the right">
  <figcaption>The satellite in its orbit, dark against the Sun, with the edge of the Mun at the right.</figcaption>
</figure>

**What comes next:** the satellite stays in orbit of the Mun; the next satellite flight is [mission 37](/ksp-ai-bridge-on-lmp/careers/01/sat-probe-7-v3/).
