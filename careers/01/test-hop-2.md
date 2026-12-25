---
layout: page
title: "Mission 33: Test Hop 2, three part tests on one small rocket"
permalink: /careers/01/test-hop-2/
---

# Mission 33: Test Hop 2, three part tests on one small rocket

- **Flown:** yes, success: an 18-part uncrewed rocket stood on the pad between two launch clamps, which let go at ignition, fired the Flea booster on the way up, splashed down under parachutes about 22 km east of the pad, completed three part-test contracts and was recovered
- **Craft flown:** [Test Hop 2](/ksp-ai-bridge-on-lmp/careers/01/crafts/test-hop-2/), version v1, held by launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and lifted off at Y1 D277 04:15, recovered at Y1 D277 04:27
- **Before this:** [Mission 32: the Mun highlands science kit](/ksp-ai-bridge-on-lmp/careers/01/mun-highlands-science-kit/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took about twelve Kerbin minutes from lift-off to recovery. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight log. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Three part-test contracts were open at once, and one small rocket was built to fill all three in one flight:

- "Test RT-5 Flea" over Kerbin: fire the RT-5 Flea solid booster between 36 and 44 km, while flying at 30 to 210 m/s.
- "Test AE-FF2 fairing" splashed down at Kerbin: stage the 2.5 m airstream protective shell after the craft is in the sea.
- "Test TS-06 Stack Separator" splashed down at Kerbin: stage the stack separator after the craft is in the sea.

The Flea has to be fired in a narrow window on the way up, because the speed falls inside the 30 to 210 m/s band only within about 2.5 km of the top of the climb. The other two tests have to wait for the sea, which is why the craft carries parachutes and was aimed east, over open water.

## The vehicle, and why it was chosen

**Test Hop 2** (18 parts, 9.8 metric tons, K$8,279 paid at roll-out) is an uncrewed rocket designed by Flight Director Margaret H. From the top: an Octo probe core and a battery, closed in by a 2.5 m airstream protective shell; an FL-T400 tank, empty, carrying two radial parachutes; the TS-06 stack separator; the RT-5 Flea booster, full; a decoupler; an FL-T800 tank, full; a second FL-T400 tank, partly filled; and a Swivel engine at the bottom with four AV-R8 winglets on the lower tank. Two launch clamps stand on the FL-T800 and are staged with the engine. The full parts table and the history of the design are on the craft page.

**Why this craft.** The Flea needs to be fired at 36 to 44 km, so the lifter has to carry the stack that high and steer it east; the shell and the separator need to be on the water. Early tries in the simulator showed what did not work.

| Try in the simulator | Change | Result |
| --- | --- | --- |
| Early | A Thumper booster as the lifter | It has no gimbal, cannot be steered and flies straight up: it landed on land, 4 km west of the pad |
| Early | The lifter dropped before the Flea fired | The 2.5 m shell stack tumbled |
| Early | Four basic fins on the Swivel stage | The craft tumbled at Mach 0.9 when the pitch was changed in flight |
| Early | A Swivel lifter with four AV-R8 winglets, the FL-T800 full | The craft was stable; the top was only 36 km |
| Fifth, and a repeat | An extra FL-T400 tank added, partly filled | The top rose to 40.7 km and the Flea fired inside both windows; the repeat gave the same top |

The craft that passed the simulator is the one that flew.

## What it takes to build it

| | Test Hop 2 |
| --- | --- |
| Total cost | K$8,279, paid at roll-out |
| Buildings | None bought for this flight |
| Crew | None; the probe core flies it |
| Also needed | The FL-T800 tank researched at the Fuel Systems node, and every other part already researched; a roll-out check right after the launch call |

## Flight profile

Margaret H directed alone, one live flight, with single calls and no server warp.

| Phase | What happened |
| --- | --- |
| Pad | 18 of 18 parts present; structure "sound", the most loaded joint at 0.7 percent of its breaking load |
| Ignition | Both clamps let go at ignition (18 parts to 16); lift-off at 0.1 s, with no jump of the clock |
| Climb | At 350 m the pitch was set to 85 degrees and the heading to 90 (east), and then left alone. The Swivel burned out at MET 66.5 s |
| First test | On the way up, at 39.2 km and 153.8 m/s, the Flea was staged; the "Test RT-5 Flea" contract was complete at about Y1 D277 04:17 |
| Apex | The Flea burn took the stack to an apoapsis of 76.9 km; the heat of its exhaust destroyed the FL-T800 tank below it, as in the simulator, which was harmless; the decoupler was staged |
| Fall | The parachutes were staged at 6,268 m and 132 m/s; they were open at 73 m/s at 998 m and brought the craft down to 3.8 m/s |
| Splashdown | At sea about 22 km east of the pad at Y1 D277 04:26, at 3.7 m/s |
| Second and third tests | On the water the shell was staged, then the separator; both contracts were complete |

## Flight log, command by command

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch` | Test Hop 2 rolled out (-K$8,279). Roll-out check: structure "sound", 18 of 18 parts | Y1 D277 04:15 |
| `ksp_control` stage | Engine lit, both clamps let go (+K$400), lift-off at MET 0.1 s | Y1 D277 04:15 |
| `ksp_attitude` | Pitch 85, heading 90, set at 350 m and held | Y1 D277 04:15 |
| `ksp_wait` altitude above 39,200 m, then `ksp_control` stage | Flea staged at 39.2 km on the way up; "Test RT-5 Flea" completed | Y1 D277 04:17 |
| `ksp_control` stage | Decoupler staged after the burn; parachutes staged at 6,268 m | Y1 D277 04:17 to Y1 D277 04:26 |
| `ksp_wait` situation | Splashdown at 3.7 m/s, about 22 km east of the pad | Y1 D277 04:26 |
| `ksp_control` stage, twice | Shell jettisoned, then the separator fired; the other two contracts completed | Y1 D277 04:26 |
| Recovery | Test Hop 2 recovered: +K$2,176 | Y1 D277 04:27 |

## Mission results

- **The three contracts:** "Test RT-5 Flea" over Kerbin paid +K$22,500, +3 science and +3.35 reputation. "Test AE-FF2 fairing" splashed down at Kerbin paid +K$14,175, +2 science and +1.92 reputation. "Test TS-06 Stack Separator" splashed down at Kerbin paid +K$14,175, +2 science and +1.90 reputation. Together: +K$50,850, +7 science and +7.17 reputation.
- **The clamps:** both let go at ignition and nothing else came off the craft.
- **The splashdown:** 3.7 m/s at sea, about 22 km east of the pad; the craft floated until recovery.
- **No first-time award** was paid for this flight.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered. The advances of the three contracts were paid when they were accepted, before the roll-out, so they are not counted in this flight's net.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling Test Hop 2 out to the pad | -K$8,279 | Y1 D277 04:15 |
| Both launch clamps recovered, K$200 each | +K$400 | Y1 D277 04:15 |
| Contract reward ("Test RT-5 Flea" over Kerbin) | +K$22,500 | Y1 D277 04:17 |
| Contract reward ("Test AE-FF2 fairing" splashed down at Kerbin) | +K$14,175 | Y1 D277 04:26 |
| Contract reward ("Test TS-06 Stack Separator" splashed down at Kerbin) | +K$14,175 | Y1 D277 04:26 |
| Recovery of Test Hop 2 | +K$2,176 | Y1 D277 04:27 |
| **Net for the flight** | **+K$45,147** | |

Funds were K$3,799,620 after the recovery. Science rose by 7 and reputation by 7.17.

## What we learned in the simulator

The craft was rehearsed first in the simulator, five tries and a repeat of the last (the table above), and the repeat matched it. The live flight matched both.

| Phase | In the simulator | Live |
| --- | --- | --- |
| Swivel burnout | MET 66.5 s | MET 66.5 s |
| Flea fired at | 39.2 km, 152 to 167 m/s | 39.2 km, 153.8 m/s |
| Parachutes staged | 6.0 km, 129 m/s | 6.3 km, 132 m/s |
| Height after the Flea burn | 65 km | apoapsis 76.9 km |
| Splashdown speed | 3.8 m/s | 3.7 m/s |
| Splashdown, from the pad | about 25 km east | about 22 km east |

- **Fire the Flea on the way up.** The speed is only in the band within about 2.5 km of the top. The rule that worked was to stage it at 39.2 to 40.2 km, at 100 to 170 m/s, rather than at the top, where the margin is thinner.
- **A lifter that cannot steer cannot reach the sea.** A tilt of 5 degrees east after 350 m was what put the splashdown on open water.
- **Keep the lifter on until the Flea has burned.** A craft with a 2.5 m shell tumbles if the lifter is dropped first.

## Anomalies in the live flight, and lessons learned

- **The FL-T800 tank below the Flea was destroyed** by the exhaust of the Flea, 1.9 s after staging. It was the same in the simulator and harmless: it was no longer needed.
- **No problem with the clamps, the pitch hold or the parachutes.** The craft needed no correction after the pitch was set.
- No new numbered issue was filed for this mission in the records read.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-33-test-hop-2-pad-clamps.png" alt="The small white rocket Test Hop 2 on the pad between two clamp towers at dusk">
  <figcaption>Test Hop 2 on the pad between its two clamp towers at dusk, Y1 D277 04:15.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-33-test-hop-2-liftoff.png" alt="Test Hop 2 lifting off at dusk with a blue flame below">
  <figcaption>Lift-off at dusk: the clamps have let go.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-33-test-hop-2-splashdown.png" alt="Test Hop 2 on its side at the moment it meets the sea, with spray around it">
  <figcaption>The moment of splashdown, about 22 km east of the pad, Y1 D277 04:26.</figcaption>
</figure>
