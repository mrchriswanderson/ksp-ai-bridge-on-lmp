---
layout: page
title: "Mission 51: Sat Probe 7 v5, a magnetometer satellite at Minmus"
permalink: /careers/01/minmus-magnetometer-satellite/
---

# Mission 51: Sat Probe 7 v5, a magnetometer satellite at Minmus

- **Flown:** yes, success: a 45-part uncrewed satellite stood on the pad between four launch clamps, which let go at ignition, reached Kerbin orbit, flew to Minmus, was captured, turned its orbital plane and settled into an orbit of 207.0 by 43.8 km that met every limit of the contract; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v5](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), a new version flown for the first time (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out at Y1 D411 05:32, in orbit of Kerbin by about Y1 D411 05:43, the contract paid at Y1 D419 02:14
- **Before this:** [Mission 50](/ksp-ai-bridge-on-lmp/careers/01/canyons-far-side-landing/)
- **News story:** [a magnetometer satellite at Minmus](/ksp-ai-bridge-on-lmp/news/a-magnetometer-satellite-at-minmus/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 7.5 Kerbin days from the roll-out to the last burn of the contract, almost all of it in warp. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in a specific orbit of Minmus". The satellite must carry a Mystery Goo unit and a magnetometer. The contract fixes the two heights of the orbit (about 208.0 by 44.4 km), its tilt (30.5 degrees), where the orbit crosses the equator (323.3 degrees) and where its lowest point lies (215.6 degrees), with a tolerance on each: 5 percent on the heights and 18 degrees on the two angles. The orbit has to hold for a short time before the contract counts. The advance of K$54,064.90 was paid when the contract was accepted, at Y1 D394 00:54, before the roll-out.

## The vehicle, and why it was chosen

**Sat Probe 7 v5** (45 parts) is the Sat Probe 7 v3 plus one magnetometer, mounted on the same tank as the seismic accelerometer, with four launch clamps. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. A Terrier upper stage finishes the orbit and flies on to Minmus, a Swivel stage does the climb, and a Thumper booster lifts it off the pad. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The contract asks for a magnetometer aboard, and the Sat Probe 7 v3 had no such part. Adding one part to the design that had already flown to Minmus at [Mission 40](/ksp-ai-bridge-on-lmp/careers/01/minmus-synchronous-satellite/) kept everything else proven. The burns of this mission came to about 1,257 m/s against the 1,300 m/s the plan allowed, with 233 m/s left.

| Version | Result |
| --- | --- |
| Sat Probe 7 v3, four clamps and one accelerometer | Flown at missions 37, 40 and 47; no magnetometer |
| Sat Probe 7 v5, four clamps, one accelerometer and one magnetometer | Flown here to an orbit of Minmus of 207.0 by 43.8 km |

## What it takes to build it

| | Sat Probe 7 v5 |
| --- | --- |
| Total cost | K$30,885, paid at roll-out; four clamps recovered at lift-off for K$800 |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check right after the launch call: 45 of 45 parts, four clamps, structure "sound", the most loaded joint at 1.7 percent of its breaking load |

## Flight profile

Margaret H directed alone, one live flight.

| Phase | What happened |
| --- | --- |
| Pad | 45 of 45 parts and four clamps; structure "sound"; the probe core set to hibernate during warp |
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off; 45 parts became 41 |
| Orbit | Orbit of Kerbin by about Y1 D411 05:43: 99.8 by 98.5 km at an inclination of 0.7 degrees, with 1,489 m/s left against a need of 1,400 |
| Transfer | A burn of 908.9 m/s at the first window. The window gave an arrival over the poles of Minmus, not the plane the contract asks for |
| Correction | A burn of 64.3 m/s near Y1 D412 00:29 turned the arrival plane to the contract's tilt of 30.5 degrees with a lowest point of 43.8 km. A cheaper correction of 38.1 m/s would have arrived at 78.8 degrees |
| Capture | Minmus's sphere of influence was entered at Y1 D418 04:08. A burn of 169.2 m/s at the lowest point, at Y1 D419 00:40, made a circular orbit of 43.8 km |
| Plane change | A burn of 88.3 m/s at Y1 D419 01:10, made where the old and new planes cross, set the tilt at 30.6 degrees and the crossing of the equator at 335.3 degrees |
| Raise | A prograde burn of 26.1 m/s at Y1 D419 02:13, at the place where the contract wants its lowest point, raised the high point and finished the orbit. The contract was complete a minute later |

**The crossing of the equator.** The contract's crossing is 323.3 degrees and allows 18. Turning the plane to reach 323.3 would have cost 11 m/s more than turning it to 335, so the plane was turned to 335.3, 12 degrees off, inside the limit with a margin of 6.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Sat Probe 7 v5 rolled out (-K$30,885). Roll-out check: 45 of 45 parts, four clamps | Y1 D411 05:32 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D411 05:33 |
| `ksp_ascent` | Climb to orbit, 99.8 by 98.5 km | Y1 D411 05:43 |
| `ksp_plan` transfer | Transfer burn of 908.9 m/s | Y1 D411 |
| `ksp_plan` correct | Correction of 64.3 m/s: lowest point, tilt, with a tolerance on the tilt | Y1 D412 00:29 |
| `ksp_warp` | Seven warps in all, 159,756.5 s, announced to the other Flight Director before each | Y1 D411 to Y1 D419 |
| `ksp_plan` circularize | Capture burn of 169.2 m/s at 43.8 km | Y1 D419 00:40 |
| `ksp_node` | Plane-change burn of 88.3 m/s | Y1 D419 01:10 |
| `ksp_node` | Raise burn of 26.1 m/s | Y1 D419 02:13 |

## Mission results

- **The contract:** "Position satellite in a specific orbit of Minmus" completed at Y1 D419 02:14 and paid +K$152,393.50, +14 science and +3.85 reputation.
- **The orbit:** 207.0 by 43.8 km at an inclination of 30.6 degrees, a crossing of the equator at 335.3 degrees and a lowest point at 215.9 degrees. Against the contract's 208.0 by 44.4 km, 30.5, 323.3 and 215.6, every value is inside its tolerance: the heights are 0.5 and 1.4 percent low.
- **The magnetometer and the goo:** both were aboard and read ready; the magnetometer's boom was extended and the Communotron antenna extended, with 23 parts left after the spent stages were gone.
- **The clamps:** all four let go at lift-off.
- **Not recovered:** the satellite stays in orbit of Minmus, with 233 m/s left.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, before the roll-out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$54,064.90 | Y1 D394 00:54 |
| Rolling Sat Probe 7 v5 out to the pad | -K$30,885 | Y1 D411 05:32 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D411 05:33 |
| Contract reward | +K$152,393.50 | Y1 D419 02:14 |
| **Net without the advance** | **+K$122,308.50** | |
| **Net with the advance** | **+K$176,373.40** | |

### A contract paid with no launch

In the same hours a second contract was paid without a flight. A temperature reading taken in high space over the Mun, sent by radio, completed "Science data from space around The Mun". The contract was accepted at Y1 D411 05:32 with an advance of K$15,762.06 and completed at Y1 D419 02:16. It paid +K$40,455.95, +3 science and +1.25 reputation; the reading itself added no science. It is separate from this mission and is left out of the funds table above.

## What we learned in the simulator

The flight was rehearsed first in the simulator with the Sat Probe 7 v5. The rehearsal reached the contract orbit in seven burns after the climb, 1,189 m/s in all, with 295 m/s left, and it fixed the order of the work.

- **The transfer window sets the plane at Minmus.** The first window arrived over the poles, and the planner could not reach the contract's crossing of the equator on the way in. The tilt is corrected early, before the path passes near the Mun's sphere.
- **Turn the plane where the two planes cross.** Reading the crossing point of the old and new planes gave the burn place and the size of the plane change at once, and the tilt came out within 0.1 degrees of the contract's tilt in the simulator.
- **Find the last burn's time with one test.** A single test node showed where the lowest point would fall, and shifting the node by the angle still to go set it.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **The live window differed from the rehearsal.** The live transfer arrived over the poles, where the rehearsal had arrived at a different plane, so the live correction was 64.3 m/s against 29.1 in the simulator. Lesson: plan the correction again with the live date.
- **Seven warps, one flight.** Each warp was announced to the other Flight Director first.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-51-sat-probe-7-v5-pad-clamps.png" alt="Sat Probe 7 v5 on the pad in daylight, held by four launch clamps">
  <figcaption>Sat Probe 7 v5 on the pad in daylight, held by four launch clamps.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-51-sat-probe-7-v5-lift-off.png" alt="Sat Probe 7 v5 just off the pad with its engine flame">
  <figcaption>Sat Probe 7 v5 just off the pad at Y1 D411 05:33.</figcaption>
</figure>

No picture of the satellite at Minmus was taken.

## What comes next

- The satellite stays in orbit of Minmus.
- Two new contracts were accepted and are open: a satellite at the Mun with a Mystery Goo unit and a thermometer (accepted at Y1 D411 05:32, advance K$44,100) and a satellite in a polar orbit of Minmus with a magnetometer (accepted at Y1 D419 02:17, advance K$42,000).
- Mission 52, directed by Margaret H with a Sat Probe 7 v3 for a polar satellite of Kerbin, is under way; not finished.
