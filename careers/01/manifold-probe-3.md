---
layout: page
title: "Manifold Probe 3: a part test that left Kerbin's sphere"
permalink: /careers/01/manifold-probe-3/
---

# Manifold Probe 3: a part test that left Kerbin's sphere

- **Flown:** yes, success: a 33-part uncrewed probe reached orbit, made a 46 s transfer burn to the Mun, completed the contract "Test Hydraulic Detachment Manifold on an escape trajectory out of the Mun" and went on to orbit the Sun; not recovered
- **Craft flown:** [Manifold Probe 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/manifold-probe-3/), version v1 (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out at Y1 D189 01:00, the Sun awards came at Y1 D198 01:12
- **News story:** [Manifold Probe 3 Leaves Kerbin's Sphere](/ksp-ai-bridge-on-lmp/news/first-craft-leaves-kerbins-sphere/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Test the Hydraulic Detachment Manifold, a small radial decoupler, on an escape trajectory out of the Mun, to complete the contract "Test Hydraulic Detachment Manifold on an escape trajectory out of the Mun". The craft had to reach the Mun's sphere of influence on a path that leaves it again, and fire the manifolds there. The probe was also the first craft of the program to leave Kerbin's sphere of influence.

## The vehicle, and why it was chosen

**Manifold Probe 3** (33 parts, 20.13 metric tons, K$18,105 paid at roll-out) is an uncrewed probe designed by Flight Director Margaret H. It has a Thumper solid booster for the first seconds, a Swivel engine for the climb, a Terrier engine for the orbit and the transfer, a probe core, one battery, one pair of solar panels, an antenna, a ring of winglets on the stack, and, in a last stage of their own, two Hydraulic Detachment Manifolds as a symmetric pair on a fuel tank under the battery. The parts table and the history of the design are on the craft page.

**Why this craft.** A manifold weighs 0.4 metric tons, and a pair on the side of a craft changes how it climbs. Two earlier designs were tried in the simulator first and set aside.

| Try in the simulator | Design | Result |
| --- | --- | --- |
| 1 | 42 parts, one manifold on the side of a science craft | The climb tipped, the inclination crept from 0.1 to 5.0 degrees, burnout of the climb at MET 432 s, and 1,089 m/s of delta-v in orbit where about 1,600 was expected |
| 2 | 43 parts, a symmetric pair on the same science craft | Inclination 0.09 degrees, but the climb took MET 537 s and left only 680 m/s of delta-v: the extra 0.8 metric tons was too much for the small upper stage |
| 3 | 33 parts, 20.13 metric tons: the science stack and legs left off, one battery, a symmetric pair of manifolds | Climb clean, orbit 100.9 x 98.5 km at an inclination of 0.1 degrees at MET 390 s, 1,201 m/s of delta-v; the flight model read it as "barely stable" by 0.13 m |

The third design was built for the flight. The lesson of the first two: a part test that adds 0.8 metric tons must be designed around the thrust of the stage that carries it, and a symmetric pair keeps the climb straight where one manifold does not.

## What it takes to build it

| | Manifold Probe 3 |
| --- | --- |
| Total cost | K$18,105, paid at roll-out |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | A transfer to the Mun with a closest approach of about 100 km, set up with the transfer planner |

## Flight profile

| Phase | What happened |
| --- | --- |
| Roll-out | Rolled out at Y1 D189 01:00 for -K$18,105; funds after K$2,097,472 |
| Ascent | The ascent burn ended at Y1 D189 01:07 in orbit |
| Transfer | The transfer burn to the Mun at Y1 D189 01:19 lasted 46 s |
| Contract | At Y1 D189 05:08 the probe was in the Mun's sphere of influence on an escaping path; the contract was completed and paid +K$74,250, +5 science and +6.77 reputation; funds after K$2,024,464 |
| Long warp | A long warp followed. The Sun awarded "Flyby (Sun)" and "Orbit (Sun)" at Y1 D198 01:12 |
| Fate | Not recovered: the craft left Kerbin's sphere of influence, and its orbit is being read |

## Mission results

- **The contract:** "Test Hydraulic Detachment Manifold on an escape trajectory out of the Mun" was completed at Y1 D189 05:08 and paid +K$74,250, +5 science and +6.77 reputation.
- **Two first-time awards from the Sun**, both at Y1 D198 01:12: "Flyby (Sun)", +K$38,000, +2 science and +3.29 reputation, and "Orbit (Sun)", +K$36,480, +2 science and +3.27 reputation.
- **A first:** the first craft of the program to leave Kerbin's sphere of influence.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The craft was not recovered, so nothing came back from a recovery.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling Manifold Probe 3 out to the pad | -K$18,105 | Y1 D189 01:00 |
| Contract reward (Test Hydraulic Detachment Manifold on an escape trajectory out of the Mun) | +K$74,250 | Y1 D189 05:08 |
| Award "Flyby (Sun)" | +K$38,000 | Y1 D198 01:12 |
| Award "Orbit (Sun)" | +K$36,480 | Y1 D198 01:12 |
| **Net for the flight** | **+K$130,625** | |

Science for the flight was +9 and reputation +13.33. Funds were K$2,098,944 after the Sun awards.

## What we learned in the simulator

- **A single radial part tips a climb.** One manifold on the side moved the inclination from 0.1 to 5.0 degrees in the simulator; a symmetric pair did not.
- **Mass has to be paid for in thrust.** The pair cost 400 to 900 m/s of orbit delta-v on a craft whose upper stage had only 60 kN.
- **The simulator does not track the contract.** The staging of the manifolds in the simulator read "2 parts came off (Hydraulic Detachment Manifold x2)"; the contract itself was read as completed only on the server.

## Anomalies in the live flight, and lessons learned

- No part was lost and no failure was recorded in the live flight.
- The probe's orbit around the Sun is still being read, so no figures for it are given here.
- A long warp after the contract paid the two Sun awards: an award can arrive long after the part test it followed.

## Pictures

No picture was taken for publication.

**What comes next:** the probe's present orbit is read and the next part tests are planned.
