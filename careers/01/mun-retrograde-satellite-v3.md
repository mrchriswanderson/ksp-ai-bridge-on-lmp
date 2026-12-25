---
layout: page
title: "Mission 57: Sat Probe 7 v3 in a retrograde orbit of the Mun"
permalink: /careers/01/mun-retrograde-satellite-v3/
---

# Mission 57: Sat Probe 7 v3 in a retrograde orbit of the Mun

- **Flown:** yes, success: a 44-part uncrewed satellite stood on the pad between four launch clamps, which let go at ignition, reached Kerbin orbit, waited there for the right transfer window, flew to the Mun, was captured, and settled into a retrograde orbit of 462.3 by 322.4 km that met every limit of the contract; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v3](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), flown here for the fifth time, after Missions 37, 40, 47 and 52, with no change to the craft (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out at Y1 D468 05:25, in orbit of Kerbin by about Y1 D468 05:36, the contract paid at Y1 D475 05:20
- **Before this:** [Mission 56: Sat Probe 7 v5, a polar satellite at Minmus, on the second try](/ksp-ai-bridge-on-lmp/careers/01/minmus-polar-satellite-v5/)
- **News story:** [a backward orbit of the Mun](/ksp-ai-bridge-on-lmp/news/a-backward-orbit-of-the-mun/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 7 Kerbin days from the roll-out to the last burn of the contract, almost all of it in warp. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in a specific orbit of The Mun". The satellite must carry a Mystery Goo unit and a thermometer. The contract fixes the two heights of the orbit (about 462.1 by 321.8 km), its tilt (156.1 degrees), where the orbit crosses the equator (303.3 degrees) and where its lowest point lies (145.5 degrees), with a tolerance on each: 5 percent on the heights, 4.5 degrees on the tilt and 18 degrees on the two angles. A tilt above 90 degrees means a retrograde orbit: the satellite circles the [Mun](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds) against the Mun's own turning. The advance of K$44,100 was paid when the contract was accepted, at Y1 D411 05:32, before the roll-out.

## The vehicle, and why it was chosen

**Sat Probe 7 v3** (44 parts) is the Sat Probe 7 v2 plus one seismic accelerometer on the upper-stage tank, with four launch clamps. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. A Terrier upper stage finishes the orbit and flies on to the Mun, a Swivel stage does the climb, and a Thumper booster lifts it off the pad. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The contract needs a goo unit and a thermometer, which the standard satellite carries, and the v3 had flown to the Mun, to Minmus and to polar orbits of Kerbin and the Mun with fuel to spare. The plan allowed about 1,272 m/s after the climb against about 1,490 m/s in the tanks.

| Version | Result |
| --- | --- |
| Sat Probe 7 v3, four clamps and one accelerometer | Flown at Missions 37, 40, 47 and 52, and here to a retrograde orbit of the Mun of 462.3 by 322.4 km |

## What it takes to build it

| | Sat Probe 7 v3 |
| --- | --- |
| Total cost | K$28,685, paid at roll-out; four clamps recovered at lift-off for K$800 |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check right after the launch call: 44 of 44 parts and four clamps |

## Flight profile

Margaret H directed alone, one live flight.

| Phase | What happened |
| --- | --- |
| Pad | 44 of 44 parts and four clamps, in daylight |
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off at Y1 D468 05:25 |
| Orbit | Orbit of Kerbin by about Y1 D468 05:36 |
| Wait | A warp of 103,041.0 s in orbit of Kerbin, to Y1 D473 04:15, for the right transfer window |
| Transfer | A burn at Y1 D474 03:21 |
| Correction | A small burn at Y1 D474 04:04 |
| Capture | The sphere of influence of the Mun was entered at Y1 D475 02:13; the capture burn was made at Y1 D475 03:50 |
| Last burn | A small burn at Y1 D475 05:19 finished the orbit. The contract was complete at Y1 D475 05:20 |

**Why the flight waited.** The flight waited in orbit of Kerbin for the departure that arrives at the right plane. Waiting for that departure saved most of a costly plane change at the Mun. The first plan made in the simulator, which took the first window, needed a plane change of 148 m/s at the Mun.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Sat Probe 7 v3 rolled out (-K$28,685). Roll-out check: 44 of 44 parts, four clamps | Y1 D468 05:25 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D468 05:25 |
| `ksp_ascent` | Climb to orbit of Kerbin | about Y1 D468 05:36 |
| `ksp_warp` | Warp of 103,041.0 s to the transfer window | Y1 D473 04:15 |
| `ksp_plan` transfer | Transfer burn toward the Mun | Y1 D474 03:21 |
| `ksp_plan` correct | Small correction, with the retrograde tilt asked for | Y1 D474 04:04 |
| `ksp_warp` | Thirty warps in all, 149,928.3 s, 24 of them small steps in the climb | Y1 D468 to Y1 D475 |
| `ksp_plan` circularize | Capture burn at the lowest point | Y1 D475 03:50 |
| `ksp_node` | Last small burn, which finished the orbit | Y1 D475 05:19 |

## Mission results

- **The contract:** "Position satellite in a specific orbit of The Mun" completed at Y1 D475 05:20 and paid +K$124,305.50, +14 science and +3.15 reputation.
- **The orbit:** 462.3 by 322.4 km at an inclination of 156.1 degrees, a backward-running orbit. Against the contract's 462.1 by 321.8 km and 156.1 degrees, the heights are 0.04 and 0.2 percent off and the tilt matches; the contract paid, so the two angles were inside their limits as well.
- **The clamps:** all four let go at lift-off.
- **Not recovered:** the satellite stays in orbit of the Mun.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, before the roll-out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$44,100 | Y1 D411 05:32 |
| Rolling Sat Probe 7 v3 out to the pad | -K$28,685 | Y1 D468 05:25 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D468 05:25 |
| Contract reward | +K$124,305.50 | Y1 D475 05:20 |
| **Net without the advance** | **+K$96,420.50** | |
| **Net with the advance** | **+K$140,520.50** | |

## What we learned in the simulator

The orbit was planned in the simulator with burn previews. The first plan took the first transfer window and needed five burns after the climb, 1,439.8 m/s in all, with a plane change of 148 m/s at the Mun and only about 22 m/s to spare. It was dropped.

- **Scan the windows first.** The arrival plane at the Mun moves about 4.5 degrees from one window to the next, about 33 minutes of Kerbin time apart, so the right window for the contract's crossing of the equator can be found by planning the transfer a few windows ahead and reading where each one arrives.
- **The better plan had four burns.** A window with the arrival plane inside the contract's limit needed a transfer, a correction of about 86 m/s to turn the arrival to the retrograde tilt, a circular capture of about 323 m/s and a raise of about 21 m/s: 1,272.4 m/s in all, with 218 m/s left.
- **A circular capture lets the last burn set the lowest point.** The place of the raise burn decides where the orbit's lowest point lies.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **Thirty warps, one flight.** 24 of them were small steps during the climb.
- **A wait is cheaper than a plane change.** The long wait in Kerbin orbit, 103,041.0 s, cost only time; a plane change at the Mun would have cost fuel.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-57-sat-probe-7-v3-pad-clamps.png" alt="Sat Probe 7 v3 on the pad in daylight, held by four launch clamps">
  <figcaption>Sat Probe 7 v3 on the pad in daylight, held by four launch clamps.</figcaption>
</figure>

There is no picture of the lift-off and none of the satellite at the Mun.

## What comes next

- The satellite stays in orbit of the Mun.
- Three new contracts were accepted at Y1 D475 05:22 and are open: a satellite at the Mun with a survey scanner, a magnetometer and a Science Jr. (advance K$62,683.74); a satellite at Minmus with an accelerometer and a Science Jr. (advance K$48,783.19); and a temperature survey of Kerbin near Dust Drone 3 (advance K$6,181.20). A flag on the Mun (advance K$57,500) was accepted earlier, at Y1 D445 00:52.
- A sixth Dust Drone 3, rolled out at Y1 D475 05:22, is under way; not finished.
