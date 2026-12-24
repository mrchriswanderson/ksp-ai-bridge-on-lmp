---
layout: page
title: "B4J-UD"
permalink: /careers/01/crafts/b4j-ud/
---

**B4J-UD** was the uncrewed proof version of the three-seat Minmus lander B4J-D: a 69-part, multi-stage lander with an OKTO probe core above the Mk1-3 command pod in place of the crew, flown once by Senior Flight Director Jack G. Rolled out on Y1 D143 04:50 and lifted off at Y1 D143 04:51, it climbed to orbit, transferred to [Minmus](https://wiki.kerbalspaceprogram.com/wiki/Minmus), captured, landed 1 m from the chosen spot in a lit Green Sandstone region, lifted off to a low orbit, came home and splashed down at sea under six parachutes. It was recovered on Y1 D166 02:56. (K$ is the Kerbal dollar.)

| B4J-UD | |
| --- | --- |
| Function | Uncrewed proof of the three-seat Minmus lander: the whole profile from launch to recovery |
| Version | v1 |
| Country of origin | Kerbin (Kerbal Space Center) |
| Mass | 129.02 metric tons at roll-out |
| Height | not recorded |
| Parts | 69 |
| Cost | K$52,155, paid at roll-out |
| Delta-v | Stage table from the build tool, in a vacuum: 1,432 m/s (Mainsail and boosters), 602 (Mainsail alone), 1,563 (Skipper), 1,775 (descent Terrier; 1,960 once read in orbit) and 602 (return stage); the total is not recorded |
| Stages | 6 in the build tool's stage table |
| Crew | None; the OKTO probe core flies the craft |
| Launch site | Launch pad, Kerbal Space Center |
| Built in | Vehicle Assembly Building (VAB) |
| Launch history | 1 live flight (Y1 D143); the same profile was flown first in the simulator by the four-parachute twin B4J-U |
| Outcome | Whole profile flown: landing 1 m from the aim at 1.5 m/s, lift-off, return and splashdown at 3.5 m/s; every bar met; craft recovered |
| Flown in | [Mission 16: the uncrewed proof of the three-seat lander](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-proof-b4j-ud/) |

## Contents

1. [Background](#background)
2. [Design](#design)
3. [Testing and outcomes](#testing-and-outcomes)
4. [Fate](#fate)
5. [Versions](#versions)
6. [See also](#see-also)
7. [References](#references)

## Background

B4J-UD is the uncrewed twin of B4J-D, the three-seat lander for the crewed Minmus landing "Bring Green Sandstone back". That landing needs a scientist on EVA and a crew of three, so the lander had to be larger than the one-seat Mun lander [B3C6](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3c6/). The crewed flight comes only after this proof: the whole profile is flown first with no one aboard.

The first three-seat design, B4H, was turned down in the simulator. Its descent stage had only 917 m/s in orbit, because the same tank also did the orbit insertion, against about 1,340 m/s needed after orbit. A run in the simulator with the descent stage refueled in Minmus orbit (marked as a test shortcut) then set the real need: at least 1,650 m/s in the descent stage after orbit and at least 550 m/s in the return stage. The redesign B4J keeps the lander unchanged from B4H and moves it onto a bigger launcher (Jumbo-64 tank, Mainsail engine, Thumper boosters).

The chutes were the open question. With four Mk2-R parachutes the crewed craft was predicted to touch down at about 4.8 m/s, against 4.0 m/s flown by the uncrewed four-parachute twin B4J-U in the simulator. The larger Mk25 and Mk16 parachutes do not mount on the side of a part, so a second ring of two Mk2-R was added, six in all. A crewed entry trial in the simulator with six canopies gave a touchdown of 3.6 m/s. The six-parachute pair B4J-D and B4J-UD was frozen then, and B4J and B4J-U (four parachutes) were set aside.

The landing site followed the standing rules for a site: a ground slope of at most 7 degrees, the Sun at least 20 degrees above the horizon at the arrival, a touchdown of at most 2 m/s and the craft standing for 60 seconds. Great Flats had the Sun only 14.2 degrees up and Greater Flats was in darkness, so the Lowlands of Minmus (latitude -16, longitude -166) were approved, with the Sun 73.6 degrees up.

## Design

B4J-UD is B4J-D (68 parts, 128.92 metric tons, K$51,705) with the OKTO probe core added above the pod. The craft file on the server was compared with the tested file part by part before the roll-out and matched line for line, once the numbers that the editor gives each part were set aside. From the top:

| Parts | Role |
| --- | --- |
| OKTO probe core (uncrewed version only) | Control, in place of the crew |
| Mk1-3 command pod, 1.875 m heat shield, six Mk2-R radial parachutes in two rings | The part that comes home |
| Launch escape system on a TD-12 decoupler, mounted upside down so that it leaves with the tower | Kept for the crewed twin; on this flight a test of its limiter (set to 65 % at 200 m) and its jettison at 30 km |
| Return stage: X200-8 tank filled to 32 % with an LV-909 "Terrier" | Lift-off from Minmus, the return burn and the trims |
| Descent stage: X200-16 tank with a Terrier, six girder arms carrying six LT-2 landing struts | The landing; stays on Minmus |
| Upper stage: X200-32 tank with an RE-I5 "Skipper" and four fins | The last part of the climb; dropped in orbit |
| Rockomax Jumbo-64 tank with an RE-M3 "Mainsail" and six BACC "Thumper" boosters | The first stage of the climb |

By the build tool the stack tips over only on a slope steeper than 48.9 degrees full and 41.6 degrees empty (bar: 25), and the Mainsail's bell is the lowest part, so the climb stands on the Mainsail on the pad. The mass of each part is not recorded.

## Testing and outcomes

### Simulator

The same profile was flown in the simulator by B4J-U, the four-parachute uncrewed twin. The bars the B4J design met there were: the descent stage 1,963 m/s in orbit (bar 1,650), the return stage 629 m/s (bar 550), the nose off the airflow at most 13.8 degrees in the climb (bar 15), the hottest part 40.4 % of its limit (bar 85 %) and a pad abort with a crew G budget of 2,777 (bar 51,000). Before the roll-out, a climb of the frozen B4J-UD design was flown again in the simulator, because two parachutes had been added after the last full climb: nose off 13.8 degrees, heat 43.4 %, descent stage 1,960 m/s in orbit.

The crewed twin B4J-D was flown in the simulator for its abort set and a parachute trial. Three pad aborts with the escape system at 80 % thrust gave crew G budgets of 2,309, 2,302 and 2,224. Climb aborts at 1 km, 3 km and 5 km gave 1,127, 2,030 and 2,385, an abort at 30 km gave 2,424, and an abort with no escape system at 35 km gave 3,280. The worst was 5.5 % of the 51,000 bar. The crewed entry trial with six canopies touched down at 3.6 m/s.

### Live flight

Jack G launched B4J-UD alone, with no one aboard, rolled out on Y1 D143 04:50 (K$52,155). The roll-out check found the structure "sound" (worst part 2.5 percent), 69 of 69 parts present and the clocks in step. The ascent program flew to 80 km: the nose stayed within 13.7 degrees of the airflow (bar 15), the hottest part on the climb reached 43.2 % of its limit (from the percentage; the temperature was not recorded) and the escape system was jettisoned at 30 km. The orbit was 81.3 by 78.3 km at an inclination of 0.1 degrees, with 1,960 m/s in the descent stage and 749 m/s in the return stage. The empty upper stage was dropped there.

The first transfer window passed 2,432 km from the center of the Mun, only 2 km outside its sphere of influence, and was not allowed; the next window passed 3,781 km clear. The transfer node was 921.5 m/s and about 948 m/s was given. A correction of 16.5 m/s set the Minmus periapsis. The craft entered the [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence) of Minmus at Y1 D157 05:08, and a capture burn of 179.8 m/s gave an orbit of 27.8 by 27.7 km. The gate before the landing passed: descent stage 816 m/s against a bar of 341, return stage 749 against 466.

The landing program aimed at latitude -16, longitude -166. B4J-UD landed at Y1 D158 02:45, 1 m from the aim at 1.5 m/s down and 0 m/s sideways, with an LT-2 landing strut as the first contact, on a 2.3 degree slope at 2,841 m above sea level. The descent used about 259 m/s (estimate 247), leaving 507 m/s in the descent stage. The craft stood more than 55 s with 42 parts and no part lost. No radio signal reached the site, and the programs flew on partial control. The descent stage was then released (parts 42 to 16), and the ascent program reached an orbit of 15.2 by 14.3 km at an inclination of 16 degrees.

The return node was 197.9 m/s, flown as 197.9, with 329 m/s left. Two small trims followed (0.41 m/s far out and 6.5 m/s close in) and predicted a splashdown on water. Entry was at 3,209 m/s in one pass. The six parachutes came out at 17,570 m and 493 m/s (2.6 g) and were fully deployed at 99 m/s and 994 m, with 3.6 m/s on the open canopies. B4J-UD splashed down at latitude 19.852, longitude 10.448 at 3.5 m/s (bar 5), peak 8 g per frame, on Y1 D166 02:55. That is about 3.5 degrees of latitude south of the prediction, with little error in longitude. The hottest part at entry was about 70 % of its limit, from the percentage only. The flight took 17 warps, two flight plans, no hold and no manual takeover. The mission page holds the flight log, command by command.

Four first-time awards for Minmus were paid on the way (the first escape from Minmus, and the first return to Kerbin from a fly-by, from an orbit and from the surface of Minmus), K$112,520 in all, and the craft was recovered for K$4,090 and 37.5 science. The landing itself earned no award.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B4J-UD out to the pad | -K$52,155 | Y1 D143 04:50 |
| First-time award: first escape from Minmus | +K$20,880 | Y1 D159 00:31 |
| First-time award: first return from Minmus (fly-by, orbit or surface) | +K$34,800 | Y1 D166 02:55 |
| First-time award: first return from Minmus (fly-by, orbit or surface) | +K$29,000 | Y1 D166 02:55 |
| First-time award: first return from Minmus (fly-by, orbit or surface) | +K$27,840 | Y1 D166 02:55 |
| Recovery of B4J-UD | +K$4,090 | Y1 D166 02:56 |
| **Net for the flight (roll-out, awards and recovery)** | **+K$64,455** | |

Contract payments made to the other Flight Director while the flight ran are not part of this table.

## Fate

Recovered after splashdown on Y1 D166 02:56, 24 s of Kerbin time after the touchdown, for K$4,090 and 37.5 science. The craft file is kept as the record of the design. The crewed twin B4J-D flies the same profile with a crew of three next, after its aborts and a whole crewed run in the simulator.

## Versions

| Version | Date | Change | Flights |
| --- | --- | --- | --- |
| v1 | Y1 D143 | The design as flown: 69 parts, OKTO probe core, Mk1-3 command pod, six Mk2-R parachutes, Terrier return and descent stages, Skipper upper stage and Mainsail with six Thumper boosters for the climb. The same design as B4J-D except for the probe core | 1 live |

B4J-D is the crewed twin (68 parts). Later versions will be listed here, each with its own craft file.

## See also

- [Mission 16: the uncrewed proof of the three-seat lander](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-proof-b4j-ud/), the mission article, with the flight log and the funds record
- [B3C6](/ksp-ai-bridge-on-lmp/careers/01/crafts/b3c6/), the crewed Mun lander
- [The craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/)
- [Apollo Lunar Module](https://en.wikipedia.org/wiki/Apollo_Lunar_Module) on Wikipedia, for the kind of craft

## References

1. [Mission 16: the uncrewed proof of the three-seat lander](/ksp-ai-bridge-on-lmp/careers/01/minmus-lander-proof-b4j-ud/), the mission article.
2. Craft file: [B4J-UD-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/B4J-UD-v1.craft). Save it as `B4J-UD.craft` in your save's `Ships/VAB` folder.
