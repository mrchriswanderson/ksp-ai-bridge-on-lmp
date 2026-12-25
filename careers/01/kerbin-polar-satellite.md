---
layout: page
title: "Mission 52: Sat Probe 7 v3 in a polar orbit of Kerbin"
permalink: /careers/01/kerbin-polar-satellite/
---

# Mission 52: Sat Probe 7 v3 in a polar orbit of Kerbin

- **Flown:** yes, success: a 44-part uncrewed satellite stood on the pad between four launch clamps, which let go at ignition, lifted off at night, reached Kerbin orbit and, after two burns with a long coast between them, settled into a polar orbit of 8,142.7 by 7,595.0 km that met every limit of the contract; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v3](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), flown here for the fourth time, with no change to the craft (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out at Y1 D419 02:59, in orbit of Kerbin by about Y1 D419 03:09, the contract paid at Y1 D420 02:07
- **Before this:** [Mission 51: Sat Probe 7 v5, a magnetometer satellite at Minmus](/ksp-ai-bridge-on-lmp/careers/01/minmus-magnetometer-satellite/)
- **News story:** [a polar orbit of Kerbin](/ksp-ai-bridge-on-lmp/news/a-polar-orbit-of-kerbin/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 5 h 8 min of Kerbin time (18,480 s) from the roll-out to the last burn of the contract, almost all of it in warp. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the polar orbit named by the contract for a satellite in a polar orbit of Kerbin. The contract fixes the two heights of the orbit (about 8,146 by 7,594 km), an inclination of 90 degrees and where the orbit crosses the equator (189.3 degrees), with a tolerance on each. The orbit has to hold for a short time before the contract counts. The advance of K$32,000 was paid when the contract was accepted, at Y1 D385 05:58, long before the roll-out.

## The vehicle, and why it was chosen

**Sat Probe 7 v3** (44 parts) is the Sat Probe 7 v2 plus one seismic accelerometer on the upper-stage tank, with four launch clamps. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. A Terrier upper stage finishes the orbit, a Swivel stage does the climb, and a Thumper booster lifts it off the pad. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The contract asks for no special part, and the design had flown three times with no change, at [Mission 37](/ksp-ai-bridge-on-lmp/careers/01/sat-probe-7-v3/), [Mission 40](/ksp-ai-bridge-on-lmp/careers/01/minmus-synchronous-satellite/) and [Mission 47](/ksp-ai-bridge-on-lmp/careers/01/mun-polar-satellite-v3/). The orbit stays around Kerbin, so it needs two burns after the climb: 826.4 m/s and 384.0 m/s, 1,210.4 m/s in all, against the 1,262 m/s left in orbit. The satellite finished with 52 m/s to spare.

| Version | Result |
| --- | --- |
| Sat Probe 7 v3, four clamps and one accelerometer | Flown at missions 37, 40 and 47, and here to a polar orbit of Kerbin of 8,142.7 by 7,595.0 km |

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
| Warp to the launch time | A warp of 2,513.8 s at the Space Center, before the roll-out, to the lift-off time chosen by the Flight Director so that the launch sat under the point where the orbit crosses the equator |
| Pad | 44 of 44 parts and four clamps; structure "sound"; the probe core set to hibernate during warp |
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off at night at Y1 D419 02:59. The climb aimed at 80 km at an inclination of 90 degrees |
| Orbit | Orbit of Kerbin by about Y1 D419 03:09: 79.8 by 78.5 km at an inclination of 90.0 degrees, crossing the equator at 188.5 degrees against the contract's 189.3, with 1,262 m/s left |
| First burn | A burn of 826.4 m/s near Y1 D419 03:20 (826.0 planned) raised the high point to about 8,146 km |
| Coast | A warp of 16,934.4 s to the high point |
| Second burn | A burn of 384.0 m/s at the high point, near Y1 D420 02:05, raised the low point to about 7,595 km. The Communotron 16 antenna was extended before the burn; the solar panels were already out |
| Finish | The orbit held for the 10 s the contract asks, and the contract was complete at Y1 D420 02:07 |

**Timing the launch.** Where a polar orbit crosses the equator depends on where Kerbin has turned to at lift-off. A launch window of the right longitude comes round once every turn of Kerbin, 21,549.4 s, and is about 1,500 s wide on either side. The Flight Director picked a window and warped to it, so that no burn had to be spent turning the crossing of the equator. The orbit came out 0.8 degrees from the contract's value.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_warp` | Warp of 2,513.8 s at the Space Center to the lift-off time | Before Y1 D419 02:59 |
| `ksp_launch` | Sat Probe 7 v3 rolled out (-K$28,685). Roll-out check: 44 of 44 parts, four clamps | Y1 D419 02:59 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D419 02:59 |
| `ksp_ascent` | Climb to orbit at 80 km and an inclination of 90 degrees: 79.8 by 78.5 km | Y1 D419 03:09 |
| `ksp_plan` set_apoapsis | First burn of 826.4 m/s, raising the high point to about 8,146 km | Y1 D419 03:20 |
| `ksp_warp` | Coast warp of 16,934.4 s to the high point, announced to the other Flight Director first | Y1 D419 to Y1 D420 |
| `ksp_plan` set_periapsis | Second burn of 384.0 m/s, raising the low point to about 7,595 km | Y1 D420 02:05 |

## Mission results

- **The contract:** the polar satellite of Kerbin completed at Y1 D420 02:07 and paid +K$86,100 and +3.18 reputation, with no science.
- **The orbit:** 8,142.7 by 7,595.0 km at an inclination of 90.0 degrees and a crossing of the equator at 188.5 degrees. Against the contract's 8,146 by 7,594 km, 90 and 189.3, every value is inside its tolerance: the high point is 0.04 percent low and the low point 0.01 percent high.
- **The clamps:** all four let go at lift-off.
- **Not recovered:** the satellite stays in orbit of Kerbin, with 52 m/s left.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, long before the roll-out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$32,000 | Y1 D385 05:58 |
| Rolling Sat Probe 7 v3 out to the pad | -K$28,685 | Y1 D419 02:59 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D419 02:59 |
| Contract reward | +K$86,100 | Y1 D420 02:07 |
| **Net without the advance** | **+K$58,215** | |
| **Net with the advance** | **+K$90,215** | |

Four warps were made in all, 20,204.7 s, the first of them before the roll-out.

## What we learned in the simulator

The flight was rehearsed first in the simulator with the same craft. The rehearsal planned the same two burns after the climb and had 1,285 m/s left in orbit, against 1,262 m/s in the live flight; the 23 m/s difference is the longer coast the live climb flew.

- **Choose the launch time first.** Warping to a launch window of the right longitude set the crossing of the equator without a correcting burn, so the whole flight took two burns.
- **Time the second burn at the high point.** One long warp from the end of the first burn reached the high point, and the second burn finished the orbit.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **Four warps, one flight.** Each warp was announced to the other Flight Director first.
- **A night launch.** The warp to the launch window put the lift-off at night, so the two pictures are dark. Lesson: a window set by the orbit's crossing point can fall at night.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-52-sat-probe-7-v3-pad-clamps-night.png" alt="Sat Probe 7 v3 on the pad at night, held by four launch clamps, dark but readable">
  <figcaption>Sat Probe 7 v3 on the pad at night, held by four launch clamps. The picture is dark but readable.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-52-sat-probe-7-v3-lift-off-night.png" alt="Sat Probe 7 v3 just off the pad at night with its engine flame, dark but readable">
  <figcaption>Sat Probe 7 v3 just off the pad at Y1 D419 02:59, at night. Dark but readable.</figcaption>
</figure>

No picture of the satellite in orbit was taken.

## What comes next

- The satellite stays in orbit of Kerbin.
- Two satellite contracts are open: a satellite at the Mun with a Mystery Goo unit and a thermometer (accepted at Y1 D411 05:32, advance K$44,100) and a satellite in a polar orbit of Minmus with a magnetometer (accepted at Y1 D419 02:17, advance K$42,000).
- [Mission 53](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-fourth-flight/), a fourth flight of Dust Drone 3, followed.
