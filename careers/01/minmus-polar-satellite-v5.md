---
layout: page
title: "Mission 56: Sat Probe 7 v5, a polar satellite at Minmus, on the second try"
permalink: /careers/01/minmus-polar-satellite-v5/
---

# Mission 56: Sat Probe 7 v5, a polar satellite at Minmus, on the second try

- **Flown:** yes, success on the second probe: two 45-part uncrewed satellites stood in turn on the pad between four launch clamps, which let go at ignition. The first probe flew to Minmus as planned but did not stop there and now sits in a high orbit of Kerbin. The second probe flew the mission again, was captured at Minmus, turned its orbital plane and settled into a polar orbit of 351.5 by 307.4 km that met every limit of the contract; it was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v5](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), flown here twice, with no change to the craft (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in two live flights with no one aboard; the first probe rolled out at Y1 D445 01:49, the second at Y1 D460 04:11, and the contract paid at Y1 D468 05:24
- **Before this:** [Mission 55: B4J-D v2 lands at the Lowlands of Minmus and plants a flag](/ksp-ai-bridge-on-lmp/careers/01/minmus-lowlands-flag/)
- **News story:** [a probe that missed Minmus](/ksp-ai-bridge-on-lmp/news/a-probe-that-missed-minmus/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The two flights took about 23.6 Kerbin days from the first roll-out to the last burn of the contract, almost all of it in warp. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in a polar orbit of Minmus". The satellite must carry a magnetometer. The contract fixes the two heights of the orbit (about 352.6 by 306.9 km), an inclination of 90 degrees, where the orbit crosses the equator and where its lowest point lies, with a tolerance on each: 7 percent on the heights, 6.3 degrees on the inclination and 25.2 degrees on the other two. The advance of K$42,000 was paid when the contract was accepted, at Y1 D419 02:17, before the first roll-out. The world is [Minmus](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds), the small moon of Kerbin.

## The vehicle, and why it was chosen

**Sat Probe 7 v5** (45 parts) is the Sat Probe 7 v3 plus one magnetometer, mounted on the same tank as the seismic accelerometer, with four launch clamps. It is the craft of [Mission 51](/ksp-ai-bridge-on-lmp/careers/01/minmus-magnetometer-satellite/), unchanged. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. A Terrier upper stage finishes the orbit and flies on to Minmus, a Swivel stage does the climb, and a Thumper booster lifts it off the pad. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The contract asks for a magnetometer aboard, and the Sat Probe 7 v5 was the only version of the program's satellite that carried one. It had flown to Minmus once and had fuel to spare. The second probe flew the same design again after the first was lost to its orbit.

| Version | Result |
| --- | --- |
| Sat Probe 7 v5, first probe | Flown to Minmus, but left in a high orbit of Kerbin |
| Sat Probe 7 v5, second probe | Flown here to a polar orbit of Minmus of 351.5 by 307.4 km |

## What it takes to build it

| | Sat Probe 7 v5 |
| --- | --- |
| Total cost | K$30,885 per probe, paid at roll-out; four clamps recovered at lift-off for K$800 each time |
| Buildings | None bought for these flights |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check right after the launch call: 45 of 45 parts and four clamps |

## Flight profile

Margaret H directed alone, two live flights.

| Phase | First probe | Second probe |
| --- | --- | --- |
| Roll-out | Y1 D445 01:49, at night | Y1 D460 04:11 |
| Ascent | One press of the stage key: the four clamps let go at Y1 D445 01:50 and the craft lifted off | One press of the stage key: the four clamps let go at Y1 D460 04:11 |
| Orbit | Orbit of Kerbin by about Y1 D445 02:00 | Orbit of Kerbin, time not recorded here |
| Transfer | A burn near Y1 D445 02:15 | A burn near Y1 D460 04:28 |
| Correction | 21 m/s near Y1 D445 02:57 | 59 m/s near Y1 D460 05:11 |
| Coast | Two warps: 311,259.4 s to Y1 D459 05:27 and 16,960.6 s to Y1 D460 04:10 | Warps to the sphere of influence of Minmus, entered at Y1 D467 03:32 |
| Capture | Never made: see "What went wrong" | Y1 D468 00:04 |
| Plane change | None | Y1 D468 04:30 |
| Last burn | None | A small burn at Y1 D468 05:22; the contract was complete at Y1 D468 05:24 |

The first probe made five warps in all, 331,657.4 s. The second probe made seven, 175,954.6 s.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | First Sat Probe 7 v5 rolled out (-K$30,885) | Y1 D445 01:49 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off. In the climb a part-test contract completed (see below) | Y1 D445 01:50 |
| `ksp_ascent` | Climb to orbit of Kerbin | about Y1 D445 02:00 |
| `ksp_plan` transfer | Transfer burn toward Minmus | near Y1 D445 02:15 |
| `ksp_plan` correct | Correction of 21 m/s | near Y1 D445 02:57 |
| `ksp_warp` | Warp of 311,259.4 s, then a second of 16,960.6 s; the probe passed Minmus without stopping | Y1 D459 05:27 and Y1 D460 04:10 |
| `ksp_launch` | Second Sat Probe 7 v5 rolled out (-K$30,885) | Y1 D460 04:11 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D460 04:11 |
| `ksp_plan` transfer | Transfer burn toward Minmus | near Y1 D460 04:28 |
| `ksp_plan` correct | Correction of 59 m/s | near Y1 D460 05:11 |
| `ksp_warp` | Seven warps in all, 175,954.6 s, to the sphere of influence of Minmus | Y1 D467 03:32 |
| `ksp_plan` circularize | Capture burn at the lowest point | Y1 D468 00:04 |
| `ksp_node` | Plane-change burn | Y1 D468 04:30 |
| `ksp_node` | Last small burn, which finished the orbit | Y1 D468 05:22 |

## Mission results

- **The contract:** "Position satellite in a polar orbit of Minmus" completed at Y1 D468 05:24 and paid +K$107,625, +9 science and +2.59 reputation.
- **The orbit of the second probe:** 351.5 by 307.4 km at an inclination of 90.5 degrees. Against the contract's 352.6 by 306.9 km and 90 degrees, the heights are 0.3 and 0.2 percent off and the inclination 0.5 degrees off, all inside their tolerances; the contract paid, so the other two limits were met as well.
- **The orbit of the first probe:** 51,767.2 by 684.1 km around Kerbin at an inclination of 33.9 degrees. It stays in the vessel list for later use.
- **The clamps:** all eight let go at lift-off.
- **Not recovered:** both satellites stay in space. Three Sat Probe 7 v5 exist now: the one of [Mission 51](/ksp-ai-bridge-on-lmp/careers/01/minmus-magnetometer-satellite/) at Minmus (207.0 by 43.8 km, inclination 30.6), the second probe of this mission at Minmus (351.5 by 307.4 km, inclination 90.5) and the first probe in its orbit of Kerbin.

### Program funds, from the server's record

Every change of funds the server recorded for the two probes, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, before the first roll-out. The part-test contract is in its own table below.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$42,000 | Y1 D419 02:17 |
| Rolling the first Sat Probe 7 v5 out to the pad | -K$30,885 | Y1 D445 01:49 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D445 01:50 |
| **Net of the first probe** | **-K$30,085** | |
| Rolling the second Sat Probe 7 v5 out to the pad | -K$30,885 | Y1 D460 04:11 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D460 04:11 |
| Contract reward | +K$107,625 | Y1 D468 05:24 |
| **Net of the second probe** | **+K$77,540** | |
| **Net of the whole mission without the advance** | **+K$47,455** | |
| **Net of the whole mission with the advance** | **+K$89,455** | |

The first probe cost K$30,085 net and earned nothing from the contract. The mission as a whole still earned K$47,455 because the second probe's reward paid for both.

### A part test paid in the climb

In the climb of the first probe, at Y1 D445 01:50, a part-test contract completed: a radial parachute was tested in flight over Kerbin. The contract was accepted by Jack G at Y1 D436 00:35 with an advance of K$6,750. It paid +K$16,875, +2 science and +1.05 reputation. It is separate from this mission and is left out of the funds table above.

### Contracts paid with no launch

Just before the first probe rolled out, a contract was paid without a flight. "Position Sat Probe 12 in an adjusted orbit of The Mun" asked for a new orbit of Sat Probe 12, the retrograde satellite already at the Mun. Two burns of 85 m/s in all and two warps of 3,133.2 s in all moved the orbit from 194.6 by 188.9 km at an inclination of 180.0 degrees to 191.8 by 143.7 km at 169.8 degrees. The contract was completed at Y1 D445 01:48. The advance of K$19,200 had been paid when it was accepted, earlier. It paid +K$56,580 and +1.36 reputation, with no science. No funds were spent, and it is left out of the funds table above.

## What we learned in the simulator

The orbit was planned first in the simulator with the burn previews of the Sat Probe 7 v5: a transfer at the first window, an early correction, a circular capture, one plane change and a small raise, 1,148.8 m/s in all after the climb, with 342 m/s left. The rehearsal also planned the two burns of the adjusted orbit of Sat Probe 12, 85.4 m/s in all.

- **The transfer window sets the plane at Minmus.** In the simulator the first window needed a correction of 10.4 m/s to make the arrival polar. The live second probe needed 59 m/s, as at Mission 51: plan the correction again with the live date.
- **Capture into a circle, then shape it.** A circular capture lets the later burns set where the lowest point lies.
- **The long coast is one warp of about 286,000 s in the plan.** The simulator ran it without trouble; the live flight showed that a long warp needs more care (see below).

## What went wrong

The first Sat Probe 7 v5 launched and flew to Minmus as planned, but it did not stop there. When a long time warp was resumed, the software ran it on past the arrival, so the capture burn was never made. The probe now sits in a high, stretched orbit around Kerbin and stays in the vessel list for later use.

A repeated warp command took the next change of sphere, the way out, instead of stopping at the arrival.

The first probe's net cost was K$30,085, and the mission was flown again with a second probe 15 Kerbin days later. Lesson: after every warp toward a world, read where the probe is before the next warp command. No other anomaly was recorded in the second flight.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-56-sat-probe-7-v5-pad-clamps-night.png" alt="The first Sat Probe 7 v5 on the pad at night, held by four launch clamps">
  <figcaption>The first Sat Probe 7 v5 on the pad at night, held by four launch clamps. The picture is dark but readable.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-56-sat-probe-7-v5-lift-off-night.png" alt="The first Sat Probe 7 v5 just off the pad at night with its engine flame">
  <figcaption>The first Sat Probe 7 v5 just off the pad at night at Y1 D445 01:50. The picture is dark but readable.</figcaption>
</figure>

There is no picture of the second probe and none of either probe at Minmus.

## What comes next

- The second probe stays in orbit of Minmus. The first probe stays in its high orbit of Kerbin, available for a later contract.
- A new contract was accepted and is open: plant a flag on the Mun (accepted at Y1 D445 00:52, advance K$57,500).
- [Mission 57](/ksp-ai-bridge-on-lmp/careers/01/mun-retrograde-satellite-v3/), directed by Margaret H with a Sat Probe 7 v3 for a retrograde orbit of the Mun, followed at once.
