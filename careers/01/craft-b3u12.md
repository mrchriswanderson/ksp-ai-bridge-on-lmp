---
layout: page
title: "B3U12"
permalink: /careers/01/crafts/b3u12/
---

**B3U12** was the uncrewed twin of the crewed Mun lander B3C6: a 60-part, multi-stage lander with a probe core in place of the crew, built to prove with no one aboard, after a redesign, the whole profile that a crewed lander will fly. Directed by Senior Flight Director Jack G in a live flight, rolled out on Y1 D109 01:54 and recovered on Y1 D114 04:27, it climbed to orbit, transferred to the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun), captured, landed 1 m from the chosen spot on a 7.6 degree slope, stood on its legs with the descent stage still attached, lifted off to a low orbit, came home and splashed down at sea under parachutes. Every bar was met. (K$ is the Kerbal dollar.)

| B3U12 | |
| --- | --- |
| Function | Uncrewed proof of the redesigned crewed Mun lander: landing on legs, lift-off and return |
| Version | v1 |
| Country of origin | Kerbin (Kerbal Space Center) |
| Mass | 91.97 metric tons at lift-off |
| Height | not recorded |
| Parts | 60 |
| Cost | K$37,816, paid at roll-out |
| Delta-v | 4,038 m/s left in the first orbit (79.8 by 78.5 km); total in a vacuum not recorded |
| Stages | not recorded as a count: climb stages (two Skipper tanks and four boosters), transfer stage, descent stage, pod stage |
| Crew | None |
| Launch site | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad), level 2 |
| Built in | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building), level 2 |
| Launch history | 1 live flight (Y1 D109); the simulator runs were flown with the twin B3U13 and the earlier build B3U11 |
| Outcome | Whole profile flown with every bar met; landed 1 m from the aim at 1.5 m/s on a 7.6 degree slope; recovered |
| Flown in | [Mission 13: the second uncrewed Mun lander proof](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof-b3u12/) |

## Contents

1. [Background](#background)
2. [Design](#design)
3. [Testing and outcomes](#testing-and-outcomes)
4. [Fate](#fate)
5. [Versions](#versions)
6. [See also](#see-also)
7. [References](#references)

## Background

The first uncrewed proof, [B3U4](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3u4/), flew the profile but dropped its descent stage at about 3 km, because the fuel was split badly between the stages: the climb and the transfer had drained the tank under the descent engine. So B3U4 did not prove a landing on legs, and the crewed lander was redesigned before any crew flew. B3U12 is the craft that followed the redesign. It is the crewed lander B3C6 (59 parts, 91.87 metric tons) with an OKTO probe core added, so that it can fly with no one aboard; the crewed lander flies only after this proof.

The redesign was worked out in the simulator, one step at a time, and the failures stay on the record:

- The first fix (B3U5) was a bigger descent tank and two boosters. It landed on its legs and lifted off, then fell over on a 6.5 degree slope in the simulator.
- B3U6 fell over as well. B3U7 put the five legs on girder outriggers, so that the feet stand 4.8 m from the axis (against 2.2 m), and it stood on a 6.4 degree slope, but it tumbled in the climb at 83 s with the nose 42 degrees off the airflow.
- B3U8 added four fins on the second-stage tank and no longer tumbled, but the drag of the outriggers left too little energy and it crashed at 277 s. B3U9 added a third large tank and was too heavy for a single engine. B3U10 added four Thumper boosters and reached orbit.
- B3U11 filled the descent tank to 100 % so that the climb leaves the tank nearly full, and put a battery on the pod. In two runs from the pad it landed on slopes of 6.3 and 7.6 degrees, stood, lifted off, returned and splashed down.
- B3U12 is the build held on the server. The design called for a Brand Adapter 02 between the tank and the descent engine; it needs the Advanced Construction technology (90 science, with 85.3 held), so it is not researched, and the engine sits straight under the tank instead. The batteries were moved from the pod to the pod-stage tank, so that the long coast does not run the pod dry (in the simulator the pod's own 60 units of electric charge ran out at 6.5 km in a long entry) and the batteries leave before the entry heats the pod.

Jack G chose the landing spot at latitude 0.98, longitude -30.36, about 8.1 km off the orbit's ground track, where the terrain tool and the landing read a slope of 7.5 and 7.6 degrees. A slope between 5 and 8 degrees was wanted, steep enough to test the new legs. No contract was accepted and no world first was awarded: B3U4 had already earned the Mun firsts.

The craft needed the [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) at level 2 (limits 140 metric tons and 36 m) and the [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) at level 2 (255 parts), both bought for [B3U4](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3u4/); nothing new was bought for this flight.

## Design

The design is a tall stack with a launch escape system on top. The lift-off [thrust-to-weight ratio](https://wiki.kerbalspaceprogram.com/wiki/Thrust-to-weight_ratio) is 1.74. From the top:

- **Launch escape system:** a Launch Escape System on a decoupler. It is there for the crewed twin; on B3U12 it served as a test of its limiter (set to 65 % at 200 m) and of its jettison at 30 km.
- **Control and return:** the OKTO probe core, the command pod, a 1.25 m heat shield and two [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) parachutes. This is the part that comes home. The probe core was set to hibernate before every warp and the stability assist was left off in the coasts.
- **Pod stage:** an FL-T400 tank filled to 65 %, an [LV-909 "Terrier"](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine) engine and two Z-100 batteries, on a TD-12 decoupler: the return engine. The batteries sit on this tank below the pod and are dropped with the stage before the entry.
- **Descent stage:** an X200-16 tank at full fill with a Terrier straight under it, ten girders carrying five LT-1 landing legs, the SC-9001 Science Jr., a Mystery Goo and a 2HOT thermometer: the landing, and the instruments that were to stay on the Mun.
- **Transfer stage:** an FL-T400 tank and a Terrier: climb and transfer.
- **Climb:** two X200-32 tanks with two RE-I5 "Skipper" engines, fins, and four BACC "Thumper" boosters on radial decouplers.

By the build tool the stack tips over only on a slope steeper than 46.7 degrees full and 37.4 degrees empty (bar: 20), and the legs reach below the engine bell, so the first ground contact is a leg and not the engine. The cost is K$37,816 and the mass 91.97 metric tons; the mass and the cost of each part are not recorded.

## Testing and outcomes

### Simulator

B3U12 itself was not flown in the simulator. B3U11, the build before it, flew two full runs from the pad: landings 1 m from the aim at 0.9 and 1.1 m/s on slopes of 6.3 and 7.6 degrees, both stood 60 s with 33 to 34 parts, both lifted off, and both splashed down 0.4 and 5 km from the aim at 4.1 and 4.0 m/s, with a peak of 7.3 and 7.4 g. The twin B3U13, with the same stack as B3U12, then checked the layout without the adapter: orbit 79.9 by 78.5 km, a landing 1 m from the aim at 1.5 m/s on a 7.6 degree slope with a leg as first contact, a stand of 60 s (pitch 81.9 degrees, 34 parts, return engine and pod stage intact) and a lift-off to 15.5 by 14.1 km. The live flight matched it.

Entry tests that were started on a copy of the craft kept the escape system and its decoupler on the pod (1.1 metric tons more), so they skipped back out of the atmosphere and gave 15 g peaks. A real return drops the escape system at 30 km and enters in one pass: 7.3 to 7.5 g for the uncrewed craft.

### Live flight

Jack G launched B3U12 alone, rolled out on Y1 D109 01:54, with the ascent program to 80 km. A flight plan handled the launch escape system: the limiter was set to 65 % at 200 m (flight time 5.2 s) and the escape system was jettisoned at 30 km (flight time 134 s). The nose stayed within 9.6 degrees of the airflow, with no tumble. The hottest part during the climb reached 64.0 % of its limit (from the percentage; the part's temperature was not recorded), under the 85 % bar. The four Thumpers burned out at 42 s and were dropped. The orbit was 79.8 by 78.5 km at an inclination of 0.09 degrees, with 4,038 m/s left (bar 3,177).

The craft stayed in this orbit while another Flight Director's satellite flew its own burns; the shared clock was moved forward six times in all, by 34,288 s together. The transfer node was 857.5 m/s (870.3 flown). The craft entered the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence) on Y1 D112 01:31 at a periapsis of 42.9 km (planned 20.1 km; bar: at least 10), and the capture burn of 270.1 m/s gave an orbit of 42.9 by 42.8 km at an inclination of 2.19 degrees. The gate had 2,897 m/s left against a bar of 2,062, and passed. The cause of the higher arrival was not recorded.

The landing program aimed at latitude 0.98, longitude -30.36: a de-orbit burn of 49.1 m/s (26 m/s of it a plane change), then a braking burn from 38.3 km away at 565 m/s. The craft stopped 9 m from the aim at 3,886 m up, then descended with the thrust limited to 86 % for the last part. It landed on Y1 D112 03:42, 1 m from the aim at 1.5 m/s down and 0 m/s sideways, on a 7.6 degree slope, with an LT-1 landing leg as the first contact, at 4,057 m above sea level. The descent used about 760 m/s, leaving 2,088 m/s. The craft then stood 60 s at rest with the stability assist off: pitch 81.7 degrees, speed 0, all 33 parts present.

One stage command released the descent stage as designed (33 parts down to 11; 22 parts, with the legs and the instruments, stayed on the Mun). The ascent program reached an orbit of 15.6 by 14.0 km at an inclination of 1.15 degrees, with 975 m/s left. The return node was 322.6 m/s (322.6 flown); the first window already landed in water. An aim burn of 2.57 m/s (2.56 flown) set the aim to 3.2 N, 21.0 W, predicted 2.90 N, 21.51 W, in water, with 650 m/s left (22 % of the 2,888 m/s need; bar: at least 10 %).

The landing program dropped the stack below the parachutes (both batteries and the pod stage) before the entry. Entry was at 2,980 m/s in one pass. The parachutes came out at 17.57 km and 343 m/s (2.3 g) and were fully open at 99 m/s and 994 m, with 4.2 m/s on the open canopies. B3U12 splashed down at 2.83 N, 22.16 W at 4.0 m/s, peak 7.5 g, on Y1 D114 04:25, and was recovered on Y1 D114 04:27 for K$1,684 and 5 science. The hottest reading at entry was the heat shield skin at 62.6 % of its 3,300 K limit: 2,066 K = 1,793 °C = 3,259 °F, a direct reading (the limit is 3,300 K = 3,027 °C = 5,480 °F). No part that stayed with the craft passed 80 %. The pod held 33.7 of 60 units of electric charge at splashdown, so control lasted to the end. The flight ran 13 warps, one flight plan and no manual takeover. The mission page holds the flight log, command by command.

The splashdown came down about 7 km west of the corrected prediction (2.83 N, 22.16 W against 2.90 N, 21.51 W), the same parachute drift as in earlier flights. Five booster pieces were destroyed shortly after the Thumpers were dropped; the flight data gave no cause, and the climb was not affected.

No experiment was run, and the instruments stayed on the Mun with the descent stage, so only the 5 science of the recovery came home. Science rose from 85.3 to 114.3 over the flight (+5 at recovery and +24 from the other Flight Director's contracts).

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B3U12 out to the pad | -K$37,816 | Y1 D109 01:54 |
| Recovery of B3U12 | +K$1,684 | Y1 D114 04:27 |
| **Net of this flight (roll-out and recovery)** | **-K$36,132** | |

Other changes of funds arrived during the flight from the other Flight Director's contracts; they are not earnings of this flight and are listed on the mission page.

## Fate

Recovered after a full Mun landing and return. B3U12 proved the redesigned stack: the descent stage stayed attached all the way down, the first contact was a leg and not the engine bell, and the craft stood for 60 s with all 33 parts. The crewed twin [B3C6](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3c6/) flew the same profile next, after its abort tests. The craft file is kept as the record of the design.

## Versions

| Version | Date | Change | Flights |
| --- | --- | --- | --- |
| v1 | Y1 D109 | The design as flown: 60 parts, OKTO probe core, three Terrier stages, five landing legs on girders, two Skipper engines and four Thumper boosters for the climb. The same design as B3C6 except for the probe core and the crew | 1 live |

Later versions will be listed here, each with its own craft file.

## See also

- [Mission 13: the second uncrewed Mun lander proof](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof-b3u12/), the mission article, with the flight log and the funds record
- [Mission 14: the first crewed Mun landing](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/), flown with the crewed twin
- [B3C6](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3c6/), the crewed twin
- [B3U4](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3u4/), the first uncrewed proof, flown in [Mission 12](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof/)
- [The craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/)
- [Apollo Lunar Module](https://en.wikipedia.org/wiki/Apollo_Lunar_Module) on Wikipedia, for the kind of craft

## References

1. [Mission 13: the second uncrewed Mun lander proof](/ksp-ai-bridge-on-lmp/careers/01/mun-lander-proof-b3u12/), the mission article.
2. [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/), with the Kerbal Space Program wiki page for every part.
3. Craft file: [B3U12-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/B3U12-v1.craft). Save it as `B3U12.craft` in your save's `Ships/VAB` folder.
