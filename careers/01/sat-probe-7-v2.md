---
layout: page
title: "Mission 34: Sat Probe 7 v2, a retrograde orbit of the Mun"
permalink: /careers/01/sat-probe-7-v2/
---

# Mission 34: Sat Probe 7 v2, a retrograde orbit of the Mun

- **Flown:** yes, success: a 43-part uncrewed satellite stood on the pad between four launch clamps, which let go at ignition, reached Kerbin orbit, flew to the Mun, was captured and settled into a retrograde orbit of 522.1 by 379.9 km that met every limit of the contract; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v2](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), the Sat Probe 7 launcher with four launch clamps added (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and in the air at Y1 D277 04:30, in orbit of the Mun and the contract paid at Y1 D279 03:28
- **Before this:** [Mission 33: Test Hop 2, three part tests on one small rocket](/ksp-ai-bridge-on-lmp/careers/01/test-hop-2/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 1.8 Kerbin days from lift-off to the last burn. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in a specific orbit of The Mun". The contract fixes the height of the orbit, its tilt and where it crosses the equator, with a tolerance on each. The tilt is the hard part: an inclination of 137 degrees is a retrograde orbit, around the Mun against its turning, and the plane of such an orbit depends on the date the craft arrives. The contract was accepted at Y1 D275 00:08, and its advance of K$60,567 was paid then, before the roll-out.

The flight was also the first live launch of a satellite held by launch clamps.

## The vehicle, and why it was chosen

**Sat Probe 7 v2** (43 parts) is the Sat Probe 7 launcher with four launch clamps added and nothing else changed. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. Below it a Terrier upper stage finishes the orbit and flies on to the Mun, a Swivel stage does the climb, and a Thumper booster lifts it off the pad. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The Sat Probe 7 design had already reached the Mun once, and the program had made launch clamps standard. The mission needed about 1,087 m/s of burns from a 100 km orbit, and the launcher carried more than that.

| Version | Result |
| --- | --- |
| Sat Probe 7 v1, no clamps | Flown before, to a Mun orbit of 1,117.4 by 1,110.8 km at inclination 47.9 |
| Sat Probe 7 v2, four clamps | Built and flown in the simulator to orbit by Junior Flight Director Don E, then flown live in this mission |

## What it takes to build it

| | Sat Probe 7 v2 |
| --- | --- |
| Total cost | K$22,685, paid at roll-out; four clamps recovered at ignition for K$800 |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check right after the launch call: 43 of 43 parts, four clamps counted, structure "sound", the most loaded joint at 1.7 percent of its breaking load |

## Flight profile

Margaret H directed alone, one live flight.

| Phase | What happened |
| --- | --- |
| Pad | 43 of 43 parts and four clamps; structure "sound" |
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off at Y1 D277 04:30. The Thumper burned out after 42 s and the Swivel ran to 102 s |
| Orbit | Orbit reached at Y1 D277 04:39: 80.1 by 78.5 km at an inclination of 0.09 degrees, with 1,654 m/s left against a need of 1,600 |
| Window | The program read the transfer window from the arrival plane it would give at the Mun. The first window, 631 s after the orbit, gave a plane that a small mid-course burn could trim, so no costly plane change was needed |
| Transfer | A 43 s burn of 857.4 m/s at Y1 D277 04:50 |
| Mid-course | A 10 s burn of 38.4 m/s at Y1 D277 05:44 set the plane of the arrival |
| Coast | Warped to the Mun's sphere of influence, entered at Y1 D279 01:04 |
| Capture | A 15 s burn of 225.1 m/s at the lowest point at Y1 D279 02:42: a circular orbit of 379.9 by 379.8 km at an inclination of 137.0 degrees |
| Last burn | A small prograde burn of 17.85 m/s at Y1 D279 03:28, timed to the right point of the orbit, raised the high point to 522.1 km. The contract was complete |

**The plane.** A flight of this kind was rehearsed first in the simulator: three burns, 1,087 m/s in all, and no plane change at the Mun. That rehearsal showed the rule used live: the arrival plane moves from one transfer window to the next, so choosing the window lets a small burn do the work of a large plane change. In the live flight the first window gave an arrival that needed no more than the mid-course burn.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Sat Probe 7 v2 rolled out (-K$22,685). Roll-out check: 43 of 43 parts, four clamps | Y1 D277 04:30 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D277 04:30 |
| `ksp_ascent` | Climb to orbit, 80.1 by 78.5 km | Y1 D277 04:39 |
| `ksp_plan` transfer | Transfer burn of 857.4 m/s, 43 s | Y1 D277 04:50 |
| `ksp_plan` correct | Mid-course burn of 38.4 m/s, 10 s | Y1 D277 05:44 |
| `ksp_warp` | Five warps in all, 38,317.6 s, to the Mun's sphere of influence | Y1 D279 01:04 |
| `ksp_plan` circularize | Capture burn of 225.1 m/s, 15 s | Y1 D279 02:42 |
| `ksp_node` | Last burn of 17.85 m/s; contract completed | Y1 D279 03:28 |

## Mission results

- **The contract:** "Position satellite in a specific orbit of The Mun" completed at Y1 D279 03:28 and paid +K$178,485, +21 science and +8.10 reputation.
- **The orbit:** 522.1 by 379.9 km at an inclination of 137.0 degrees (retrograde), with an eccentricity of 0.109, inside every limit of the contract.
- **The clamps:** all four let go at ignition and nothing else came off the craft.
- **Not recovered:** the satellite stays in orbit of the Mun, with 515 m/s left.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, before the roll-out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$60,567 | Y1 D275 00:08 |
| Rolling Sat Probe 7 v2 out to the pad | -K$22,685 | Y1 D277 04:30 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D277 04:30 |
| Contract reward | +K$178,485 | Y1 D279 03:28 |
| **Net without the advance** | **+K$156,600** | |
| **Net with the advance** | **+K$217,167** | |

## What we learned in the simulator

- **The date decides the plane.** The arrival plane of a retrograde orbit moves with every transfer window. Checking it before the burn, in the simulator and then live, saved a plane change at the Mun.
- **The last burn sets the high point.** A circular capture, then one small burn at the right point of the orbit, gave the contract's two heights.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **Five warps, one flight.** The warps were announced to the other Flight Director before each start, and the server stopped each one at its alarm. Lesson: a flight to the Mun is mostly coasting, and the warps carry it.

## Sat Probe 15, a second contract

After the orbit, Flight Director Margaret H switched to Sat Probe 15, the earlier probe at Minmus, for the contract "Position Sat Probe 15 in an adjusted orbit of Minmus". The probe already had the right heights and the right equator crossing, and its inclination was 9.9 degrees off. A 9 s plane-change burn at Y1 D280 02:23 closed the gap, and the contract paid +K$21,314 and +0.80 reputation, with no science. The probe's orbit is now 332.2 by 324.4 km at an inclination of 169.0 degrees (it was 178.9). At Y1 D280 02:25 two advances were paid, +K$33,600 and +K$44,100.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-34-sat-probe-7-v2-pad-clamps.png" alt="Sat Probe 7 v2 on the pad in daylight, held by four launch clamps">
  <figcaption>Sat Probe 7 v2 on the pad in daylight, held by four launch clamps, Y1 D277 04:30.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-34-sat-probe-7-v2-liftoff.png" alt="Sat Probe 7 v2 lifting off in daylight with its four clamps let go">
  <figcaption>Lift-off in daylight: the four clamps have let go.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-34-sat-probe-7-v2-in-mun-orbit.png" alt="The small satellite alone against the stars">
  <figcaption>Sat Probe 7 v2 in its orbit of the Mun, against the stars.</figcaption>
</figure>

**What comes next:** the satellite stays in orbit of the Mun.
