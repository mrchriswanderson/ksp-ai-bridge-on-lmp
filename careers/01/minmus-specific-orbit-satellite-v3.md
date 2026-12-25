---
layout: page
title: "Mission 61: Sat Probe 7 v3 in a specific orbit of Minmus"
permalink: /careers/01/minmus-specific-orbit-satellite-v3/
---

# Mission 61: Sat Probe 7 v3 in a specific orbit of Minmus

- **Flown:** yes, success: a 44-part uncrewed satellite stood on the pad between four launch clamps, which let go at ignition, reached Kerbin orbit, flew to Minmus, was captured, had its plane turned and settled into an orbit of 825.5 by 555.9 km at an inclination of 33.0 degrees that met every limit of the contract; the satellite was not recovered and stays in orbit
- **Craft flown:** [Sat Probe 7 v3](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), flown here for the sixth time, after Missions 37, 40, 47, 52 and 57, with no change to the craft (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and lifted off at Y1 D481 00:11, in orbit of Kerbin and on the transfer burn by Y1 D481 00:29, the contract paid at Y1 D488 05:57
- **Before this:** [Mission 60: B5D2 v2 lands at Northwest Crater and plants a flag](/ksp-ai-bridge-on-lmp/careers/01/northwest-crater-flag/)
- **News story:** [A satellite for Minmus, again](/ksp-ai-bridge-on-lmp/news/a-satellite-for-minmus-again/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 7 Kerbin days from the roll-out to the last burn of the contract, almost all of it in warp. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Place a satellite in the orbit named by the contract "Position satellite in a specific orbit of Minmus". The satellite must carry a seismic accelerometer and a Science Jr. The contract fixes the two heights of the orbit (about 825.6 by 557.0 km), its tilt (32.95 degrees), where the orbit crosses the equator (264.9 degrees) and where its lowest point lies (108.0 degrees), with a tolerance on each: 5 percent on the heights, 4.5 degrees on the tilt and 18 degrees on the two angles. The advance of K$48,783.19 was paid when the contract was accepted, at Y1 D475 05:22, before the roll-out.

## The vehicle, and why it was chosen

**Sat Probe 7 v3** (44 parts) is the Sat Probe 7 v2 plus one seismic accelerometer on the upper-stage tank, with four launch clamps. The satellite on top is the standard probe of the program: an OKTO probe core, a Science Jr., a Mystery Goo canister, a thermometer and a Communotron 16 antenna. A Terrier upper stage finishes the orbit and flies on to Minmus, a Swivel stage does the climb, and a Thumper booster lifts it off the pad. The parts list and the history of the design are on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/).

**Why this craft.** The contract needs an accelerometer and a Science Jr., which this version already carries, and the v3 had flown to the Mun, to Minmus and to polar orbits with fuel to spare. The climb left 1,583 m/s in the tanks, against a bar of 1,400 m/s, and the whole plan after the climb asked for about 1,160 m/s.

| Version | Result |
| --- | --- |
| Sat Probe 7 v3, four clamps and one accelerometer | Flown at Missions 37, 40, 47, 52 and 57, and here to an orbit of Minmus of 825.5 by 555.9 km at inclination 33.0 |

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
| Ascent | One press of the stage key: the four clamps let go and the craft lifted off at Y1 D481 00:11 |
| Orbit | Orbit of Kerbin of about 99.9 by 98.5 km, then the transfer burn of 909.3 m/s at the first window, by Y1 D481 00:29 |
| Correction | A small burn of 16.9 m/s near Y1 D481 01:12 turned the arrival toward the contract's plane |
| Capture | The sphere of influence of Minmus was entered at Y1 D487 05:09; the capture burn, 192.8 m/s at the lowest point, made the orbit circular at Y1 D488 01:39 |
| Plane change | A burn of 38 m/s at Y1 D488 02:53 set the tilt |
| Last burn | A raise of 4.6 m/s at Y1 D488 05:56 shaped the orbit. The contract was complete at Y1 D488 05:57 |

**The first window.** The first transfer window was flown, with no wait in orbit of Kerbin. In the simulator it needed a correction of 16.9 m/s, against 60.8 plus 20.5 m/s for a plan from another window, and the plane change came later, at Minmus.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Sat Probe 7 v3 rolled out (-K$28,685). Roll-out check: 44 of 44 parts, four clamps | Y1 D481 00:11 |
| `ksp_control` stage, one press | Four clamps let go (+K$800), lift-off | Y1 D481 00:11 |
| `ksp_ascent` | Climb to orbit of Kerbin, to 100 km | by Y1 D481 00:29 |
| `ksp_plan` transfer | Transfer burn toward Minmus, 909.3 m/s | by Y1 D481 00:29 |
| `ksp_plan` correct | Small correction, 16.9 m/s, toward the contract's tilt | near Y1 D481 01:12 |
| `ksp_warp` | Thirty warps in all, 171,006.5 s, 25 of them small steps in the climb | Y1 D481 to Y1 D488 |
| `ksp_plan` circularize | Capture burn at the lowest point, 192.8 m/s | Y1 D488 01:39 |
| `ksp_plan` | Plane change, 38 m/s, at the crossing of the two planes | Y1 D488 02:53 |
| `ksp_node` | Last small burn, 4.6 m/s, which finished the orbit | Y1 D488 05:56 |

## Mission results

- **The contract:** "Position satellite in a specific orbit of Minmus" completed at Y1 D488 05:57 and paid +K$137,505.85, +14 science and +3.32 reputation.
- **The orbit:** 825.5 by 555.9 km at an inclination of 33.0 degrees. Against the contract's 825.6 by 557.0 km and 32.95 degrees, the heights are 0.01 and 0.19 percent off and the tilt is 0.05 degrees off; the contract paid, so the two angles were inside their limits as well.
- **Fuel:** about 421 m/s were left after the last burn, against a bar of 150 m/s.
- **The clamps:** all four let go at lift-off.
- **Not recovered:** the satellite stays in orbit of Minmus.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The advance was paid when the contract was accepted, before the roll-out.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance for the contract, paid at acceptance | +K$48,783.19 | Y1 D475 05:22 |
| Rolling Sat Probe 7 v3 out to the pad | -K$28,685 | Y1 D481 00:11 |
| Four launch clamps recovered, K$200 each | +K$800 | Y1 D481 00:11 |
| Contract reward | +K$137,505.85 | Y1 D488 05:57 |
| **Net without the advance** | **+K$109,620.85** | |
| **Net with the advance** | **+K$158,404.04** | |

## What we learned in the simulator

The orbit was planned in the simulator with burn previews before the live flight.

- **Scan the windows first.** Planning the transfer at a few windows and reading the arrival plane showed that the first window was the cheaper: a correction of 16.9 m/s instead of 60.8 plus 20.5 m/s. The simulator left 393 m/s; the live flight left about 421.
- **The tool offers the planes it can reach.** The correction offered two crossings of the plane, 22.5 degrees for 5.5 m/s and 182.4 degrees for 17 m/s; the contract's 264.9 degrees was refused as a target, so the nearer plane was taken and the plane change was made later, at Minmus, where it cost 38 m/s.
- **A circular capture lets the last burn set the lowest point.** The place of the raise burn decides where the orbit's lowest point lies; the burn was previewed before it was flown.

## Anomalies in the live flight, and lessons learned

- No anomaly was recorded in the flight itself.
- **Thirty warps, one flight.** 25 of them were small steps during the climb.
- **No radio link at Minmus.** The Communotron 16 antenna was not extended, because this contract needs no link, and the satellite has no signal in orbit of Minmus. Lesson: a contract that needs the probe to report would need the antenna out.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-61-sat-probe-7-v3-pad-clamps.png" alt="Sat Probe 7 v3 on the pad in daylight, held by four launch clamps">
  <figcaption>Sat Probe 7 v3 on the pad in daylight, held by four launch clamps.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-61-sat-probe-7-v3-in-minmus-orbit.png" alt="The satellite small and dark against the stars">
  <figcaption>The satellite in its orbit of Minmus, small and dark against the stars. Minmus is not in the frame.</figcaption>
</figure>

There is no picture of the lift-off.

## What comes next

- The satellite stays in orbit of Minmus.
- Mission 62 follows at once: an eighth Dust Drone 3 flies for the survey's one open point. See [Mission 62](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-eighth-flight/).
