---
layout: page
title: "Mission 47: Sat Probe 7 v3, a polar orbit of the Mun"
permalink: /careers/01/mun-polar-satellite-v3/
---

# Mission 47: Sat Probe 7 v3, a polar orbit of the Mun

- **Flown:** yes, success: a 44-part uncrewed satellite stood on the pad between four launch clamps, which let go at ignition, reached Kerbin orbit, flew to the Mun, was captured, and settled into a polar orbit of 1,523.3 by 927.5 km that met every limit of the contract; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v3](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), flown here for the third time (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out at Y1 D385 05:59, in orbit of Kerbin by about Y1 D386 00:08, the contract paid at Y1 D389 03:20
- **Before this:** [Mission 46: a TD-18 decoupler test on the runway](/ksp-ai-bridge-on-lmp/careers/01/td-18-runway-test/)
- **News story:** [a polar orbit of the Mun, again](/ksp-ai-bridge-on-lmp/news/polar-orbit-of-the-mun-again/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 3.9 Kerbin days from the roll-out to the last burn of the contract, almost all of it in warp. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in a polar orbit of The Mun". The contract fixes the height of the orbit (about 1,524 by 928 km), an inclination of 90 degrees, where the orbit crosses the equator and where its lowest point lies, with a tolerance on each (3 percent on the heights, 2.7 degrees on the inclination, 10.8 degrees on the other two). The advance of K$62,384 was paid when the contract was accepted, at Y1 D385 00:44, before the roll-out.

## The vehicle, and why it was chosen

**Sat Probe 7 v3** (44 parts) is the Sat Probe 7 v2 plus one seismic accelerometer on the upper-stage tank, with four launch clamps. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. A Terrier upper stage finishes the orbit and flies on to the Mun, a Swivel stage does the climb, and a Thumper booster lifts it off the pad. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The design had flown to an orbit of Kerbin and of Minmus and had budget to spare. The burns of this mission came to about 1,214 m/s against the 1,250 m/s the plan allowed, with 429 m/s left against a floor of 250. The orbit of this contract is high, and the v3 had the fuel for it.

| Version | Result |
| --- | --- |
| Sat Probe 7 v3, four clamps and one accelerometer | Flown at missions 37 and 40, and here to a polar orbit of the Mun of 1,523.3 by 927.5 km |

## What it takes to build it

| | Sat Probe 7 v3 |
| --- | --- |
| Total cost | K$28,685, paid at roll-out; four clamps recovered at lift-off for K$800 |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check right after the launch call: 44 of 44 parts, four clamps, structure "sound", the most loaded joint at 1.7 percent of its breaking load |

## Flight profile

Margaret H directed alone, one live flight.

| Phase | What happened |
| --- | --- |
| Pad | 44 of 44 parts and four clamps; structure "sound" |
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off. Two dropped pieces fell back and were destroyed at Y1 D386 00:01 and Y1 D386 00:02 |
| Orbit | Orbit of Kerbin reached by about Y1 D386 00:08: 79.9 by 78.5 km at an inclination of 0.1 degrees, with 1,642 m/s left against a need of 1,500 |
| Transfer | A burn of 857.3 m/s at Y1 D386 05:46, in the launch window where the natural crossing of the equator came 239.9 degrees round |
| Polar correction | A burn of 110.2 m/s at Y1 D387 05:20 turned the arrival plane over the poles: the planned arrival crossed the equator at 75.2 degrees where the contract asks for 72.3 |
| Capture | A burn of 222.2 m/s at the lowest point at Y1 D388 04:13 made a circular orbit around the Mun. A direct capture into the final shape would have cost less but left the lowest point 45 degrees from where the contract wants it |
| Shaping | A prograde burn of 24 m/s at Y1 D389 03:20, at the point of the orbit where the contract wants its lowest point, raised the high point and finished the orbit. The contract was complete at once |

**The shaping burn.** The place of the lowest point is given as an angle round the orbit from where it crosses the equator, so the burn time was set after reading where the satellite then was: the angle is the lowest point's angle plus the satellite's own angle from it. That put the burn at 142.1 degrees, the contract's value, and the finished orbit read 142.2.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Sat Probe 7 v3 rolled out (-K$28,685). Roll-out check: 44 of 44 parts, four clamps | Y1 D385 05:59 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D385 05:59 |
| `ksp_ascent` | Climb to orbit, 79.9 by 78.5 km | Y1 D386 00:08 |
| `ksp_node` | Transfer burn of 857.3 m/s | Y1 D386 05:46 |
| `ksp_plan` correct | Polar correction of 110.2 m/s: height of the low point, inclination, where the orbit crosses the equator, with a tolerance on the crossing | Y1 D387 05:20 |
| `ksp_warp` | Five warps in all, 75,690 s, announced to the other Flight Director before each | Y1 D385 to Y1 D389 |
| `ksp_plan` circularize | Capture burn of 222.2 m/s at the lowest point | Y1 D388 04:13 |
| `ksp_node` | Shaping burn of 24 m/s | Y1 D389 03:20 |

## Mission results

- **The contract:** "Position satellite in a polar orbit of The Mun" completed at Y1 D389 03:20 and paid +K$183,839, +21 science and +4.80 reputation.
- **The orbit:** 1,523.3 by 927.5 km at an inclination of 90.1 degrees, a lowest point 142.2 degrees round and a crossing of the equator at 75.2 degrees. Against the contract's 1,523.8 by 928.1 km, 90, 142.1 and 72.3 every value is inside its tolerance.
- **The clamps:** all four let go at lift-off.
- **Not recovered:** the satellite stays in orbit of the Mun, with 429 m/s left.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, before the roll-out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$62,384 | Y1 D385 00:44 |
| Rolling Sat Probe 7 v3 out to the pad | -K$28,685 | Y1 D385 05:59 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D385 05:59 |
| Contract reward | +K$183,839 | Y1 D389 03:20 |
| **Net without the advance** | **+K$155,954** | |
| **Net with the advance** | **+K$218,338** | |

### Sat Probe 7 v2 at Minmus, an adjusted orbit

At Y1 D394 00:54, when the Mun flight was long done, the satellite of [mission 42](/ksp-ai-bridge-on-lmp/careers/01/minmus-polar-satellite/), Sat Probe 7 v2 at Minmus, was moved into an adjusted orbit for a new contract, "Position Sat Probe 7 v2 in an adjusted orbit of Minmus". The advance of K$19,355 had been paid at Y1 D389 03:20. A first burn was made at Y1 D391 03:49 and a second of 3 m/s at Y1 D394 00:54, and the contract was completed then. It paid +K$57,036 and +2.34 reputation, with no science. The orbit changed from 482.1 by 440.7 km at an inclination of 90.5 degrees to 481.6 by 379.4 km at 101.5 degrees. The job took two warps, 98,576 s in all, and no funds were spent. It is separate from this mission and is left out of the funds table above.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-47-sat-probe-7-v2-adjusted-minmus-orbit.png" alt="The satellite against the Milky Way, Minmus not in the frame">
  <figcaption>Sat Probe 7 v2 in its adjusted orbit, against the Milky Way. Minmus is not in the frame.</figcaption>
</figure>

## What we learned in the simulator

The flight was rehearsed first in the simulator with the Sat Probe 7 v2 launcher. The rehearsal reached the contract orbit in four burns, 1,209.7 m/s in all, and fixed the size of the polar correction and the way the last burn is timed.

- **Time the last burn by the angle round the orbit.** Reading the satellite's position first and adding the angle gave the burn time at once, and the lowest point came out within 0.1 degrees of the contract's.
- **Let the correction take a tolerance.** The cheapest polar arrival crossed the equator 3 degrees from the contract's value, well inside the 10.8 degrees allowed, so no fuel was spent on the exact crossing. A correction planned close to Kerbin cost far more than the same correction planned far out.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **Two dropped pieces.** Both pieces dropped on the climb fell back and were destroyed, one second apart. This is the usual end of a spent stage.
- **Five warps, one flight.** Each warp was announced to the other Flight Director first.
- **A contract that does not say which craft.** The adjusted-orbit contract for Sat Probe 7 v2 asks to be in command of "Sat Probe 7 v2" at Minmus, and more than one craft has that name. Lesson: the contract's wording does not say which one, so the orbit it asks for is the guide.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-47-sat-probe-7-v3-pad-clamps.png" alt="Sat Probe 7 v3 on the pad, held by four launch clamps">
  <figcaption>Sat Probe 7 v3 on the pad in four clamps.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-47-sat-probe-7-v3-lift-off.png" alt="Sat Probe 7 v3 just off the pad with its engine flame">
  <figcaption>Sat Probe 7 v3 just off the pad at Y1 D385 05:59.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-47-sat-probe-7-v3-in-polar-mun-orbit.png" alt="The satellite against the stars, the Mun not in the frame">
  <figcaption>The satellite in its polar orbit of the Mun, against the stars. The Mun is not in the frame.</figcaption>
</figure>

**What comes next:** the satellite stays in orbit of the Mun.
