---
layout: page
title: "Mission 73: two contracts paid with no launch"
permalink: /careers/01/two-contracts-without-a-launch/
---

# Mission 73: two contracts paid with no launch

- **Flown:** no launch: one visit to two craft already in space or on a world, a thermometer reading by radio from a lander on Minmus and two burns of a satellite at the Mun; both contracts were completed and paid
- **Craft used:** [Minmus Lander Probe 5](/ksp-ai-bridge-on-lmp/careers/01/crafts/minmus-lander-probes-4-5/), landed on Minmus, flown at [Mission 18](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-probes-4-5/), and a [Sat Probe 7 v2](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/) satellite in orbit of the Mun (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in one visit with no roll-out, from Y2 D343 01:44 to Y2 D343 05:24
- **Before this:** [Mission 72: Dust Drone 3 completes the new survey](/ksp-ai-bridge-on-lmp/careers/01/dust-drone-3-thirteenth-flight/)
- **News story:** [Two contracts without a launch](/ksp-ai-bridge-on-lmp/news/two-contracts-without-a-launch/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days, so Y2 D01 follows Y1 D426. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Complete two contracts that needed no new craft. The first, a Minmus science contract, asked for a thermometer reading from the surface of Minmus, and Minmus Lander Probe 5 stands there, landed at latitude -8.00 and longitude 40.00. The second, "Position Sat Probe 7 v2 in an adjusted orbit of The Mun", asked for a change to the orbit of a satellite already at the Mun. The advances were paid when the contracts were accepted, at Y2 D343 01:44, before the visit's readings and burns.

## The vehicle, and why it was chosen

No craft was rolled out and nothing was bought. Two craft already in space or on a world did the work.

**Minmus Lander Probe 5** is the uncrewed lander of Mission 18. It did not move: it was read where it stands, because the contract wanted a reading from the surface of Minmus and it was already there with a thermometer. A new lander would have cost a launch.

**Sat Probe 7 v2** is the satellite design that flew at Missions 34, 36, 39 and 42. One of the Sat Probe 7 v2 satellites at the Mun was used, since it already had a probe core, fuel and a path to the new orbit: the burns, about 61.4 m/s in all by the Flight Director's total, cost nothing but fuel.

## What it takes to build it

| | Mission 73 |
| --- | --- |
| Total cost | None: no roll-out |
| Buildings | None bought for this visit |
| Crew | None |
| Also needed | A thermometer on the lander and a radio link to Kerbin; a probe core with fuel on the satellite |

## Flight profile

Margaret H directed alone, one visit in two parts.

| Phase | What happened |
| --- | --- |
| Part 1: Minmus | At Y2 D343 01:47 a thermometer reading from Minmus Lander Probe 5 was sent by radio; the Minmus science contract completed |
| Part 2: the Mun, first burn | A warp of 4,700.7 s to a burn of about 51 m/s near Y2 D343 03:07 |
| Part 2: the Mun, second burn | A warp of 7,998.5 s to a burn of about 10 m/s near Y2 D343 05:23 |
| Contract | At Y2 D343 05:24 the contract "Position Sat Probe 7 v2 in an adjusted orbit of The Mun" paid |

The two warps of the visit add up to 12,699.2 s. The satellite is now in orbit of the Mun at 434.4 by 395.7 km, at an inclination of 126.9 degrees. The lander stays on Minmus.

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_science` | Thermometer reading from Minmus Lander Probe 5, sent by radio; the Minmus science contract completed | Y2 D343 01:47 |
| `ksp_warp` | A warp of 4,700.7 s to the first burn | to near Y2 D343 03:07 |
| `ksp_plan`, `ksp_execute_node` | First burn of the satellite, about 51 m/s | near Y2 D343 03:07 |
| `ksp_warp` | A warp of 7,998.5 s to the second burn | to near Y2 D343 05:23 |
| `ksp_plan`, `ksp_execute_node` | Second burn, about 10 m/s, which finished the orbit | near Y2 D343 05:23 |

## Mission results

- **The Minmus science contract, at Y2 D343 01:47:** +K$61,493.05, +3 science and +1.46 reputation. The advance of K$23,958.33 had been paid at Y2 D343 01:44. The reading itself added no science, because that result had been sent before.
- **The Mun contract, at Y2 D343 05:24:** "Position Sat Probe 7 v2 in an adjusted orbit of The Mun" paid +K$35,881.56 and +0.64 reputation, with no science. The advance of K$12,729.60 had been paid at Y2 D343 01:44.
- **The satellite's orbit:** 434.4 by 395.7 km at an inclination of 126.9 degrees. The Flight Director's total for the two burns is 61.4 m/s.
- **No craft was recovered or rolled out.** Both stay where they were.

### Program funds, from the server's record

Every change of funds the server recorded for this visit, in order. A minus is funds spent and a plus is funds earned. Nothing was spent.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Advance, Minmus science contract | +K$23,958.33 | Y2 D343 01:44 |
| Advance, Mun adjusted-orbit contract | +K$12,729.60 | Y2 D343 01:44 |
| Reward, Minmus science contract | +K$61,493.05 | Y2 D343 01:47 |
| Reward, Mun adjusted-orbit contract | +K$35,881.56 | Y2 D343 05:24 |
| **Rewards** | **+K$97,374.61** | |
| **Rewards with the two advances** | **+K$134,062.54** | |

Science from the visit: +3. Reputation: +2.10 (+1.46 and +0.64).

## What we learned in the simulator

No rehearsal in the simulator is recorded for this visit. Both jobs were small: a reading from a lander already in place and two burns of a satellite.

## Anomalies, and lessons learned

- **A contract can be paid with no launch.** A craft left in space or on a world earlier can serve a later contract, if it still has a working instrument or fuel. Here it saved two roll-outs.
- **A result sent before pays no science again.** The thermometer reading itself added +0 science; the contract's reward carried the 3 science.
- **No picture.** None was taken for Mission 73, so there is none on this page.
- **Nothing went wrong.**

## Pictures

No picture exists for Mission 73.

## What comes next

- Both craft stay where they are.
- The next missions are in the [guide](/ksp-ai-bridge-on-lmp/careers/01/).
