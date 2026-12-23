---
layout: page
title: "Career 1, step 4: the uncrewed test hops"
permalink: /careers/01/test-hops/
---

# Step 4: the uncrewed test hops (Test Hop 1, three flights, and Science Hop 1)

- **Flown:** 2026-12-23, partly: flight 1 missed its tests; flights 2 and 3 and the science hop completed three contracts; the Flea haul was not flown
- **Craft flown:** [Test Hop 1, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Test-Hop-1-v1.craft); [Science Hop 1, v1](/ksp-ai-bridge-on-lmp/careers/01/craft/Science-Hop-1-v1.craft) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Jack G, in a live flight, 2026-12-23, 04:57 to 06:37 UTC (20:57 to 22:37 PST on 22 December)
- **Before this:** [Step 2: the Hammer hop to space](/ksp-ai-bridge-on-lmp/careers/01/hammer-hop/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them.

## Mission objective

Earn funds and science with no crew at risk. With the first probe core researched (the [Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik), from Basic Science), the career can fly uncrewed. This step uses a single throw-away rocket stack, built from the parts the career has, to complete **part-test contracts**: contracts that pay when a named part is used in a named situation.

| Contract | What it asks | Pays on completion |
| --- | --- | --- |
| Test [RT-10 "Hammer"](https://wiki.kerbalspaceprogram.com/wiki/RT-10_%22Hammer%22_Solid_Fuel_Booster) Solid Fuel Booster in flight over [Kerbin](https://wiki.kerbalspaceprogram.com/wiki/Kerbin) | Stage the Hammer at 30,000 to 36,000 m, at 100 to 270 m/s | 22,500 funds, 6 reputation, 3 science |
| Test [Mk2-R](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) Radial-Mount Parachute in flight over Kerbin | Stage the radial parachute at 8 to 11 km, at 180 to 270 m/s | 28,125 funds, 8 reputation, 4 science |
| Test [Mk12-R](https://wiki.kerbalspaceprogram.com/wiki/Mk12-R_Radial-Mount_Drogue_Chute) Radial-Mount Drogue Chute in flight over Kerbin | Stage the drogue at 2,000 to 10,000 m, at 240 to 410 m/s | 22,500 funds, 6 reputation, 3 science |

The step also carries science for the recovery, and ends with a second craft, Science Hop 1, that carries a science instrument.

It is done when the probe is recovered and the three part-test contracts in the table (the Hammer, the Mk2-R radial parachute and the Mk12-R drogue) read "Completed".

**Held back: the Flea haul.** A fourth contract, "Haul [RT-5 Flea](https://wiki.kerbalspaceprogram.com/wiki/RT-5_%22Flea%22_Solid_Fuel_Booster) Solid Fuel Booster into flight above Kerbin" (carry it to 56,000 to 61,000 m at 120 to 260 m/s), was accepted too, but never flown. See "Anomalies in the live flights, and lessons learned".

## The vehicle, and why

**What the mission needs.** The Hammer must be staged at about 32 km while still rising at a speed in the window, and the radial parachute at about 9 km on the way down. One Hammer cannot reach 30 km: the drag low in the air near Mach 1 takes the energy. So the craft is a stack of three Hammers, each dropped when it is spent, and the one under test is staged near the top of the climb. On top sits a light probe group that comes down alone under parachutes and is recovered.

**Test Hop 1** (30 of the 30 parts the [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building) allows at level 1, 7.78 metric tons, 5,024 funds), from the top:

| Part | Role |
| --- | --- |
| Stayputnik probe core | Control. No reaction wheel and no top attachment point |
| RT-5 "Flea" booster, carried empty | Carried for the haul contract |
| [Z-100 battery](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) | Electric charge for the long descent (the core alone holds 10 units, and drains about 0.03 a second) |
| Mk12-R drogue chute and two Mk2-R radial parachutes | The descent: the drogue first, the two radials 1.5 to 2.5 seconds later |
| [TD-12](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) decoupler | Drops the spent test Hammer |
| RT-10 "Hammer" booster, 64 units of fuel, 4 fins | The part under test, staged at about 32 km |
| TD-12 decoupler | Drops the main Hammer |
| RT-10 "Hammer" booster, full (375 units), 8 fins | The main burn |
| TD-12 decoupler | Drops the kick Hammer |
| RT-10 "Hammer" booster, 150 units, 4 fins | The kick at lift-off |

Stages, top of the list last: the kick Hammer; the decoupler and the main Hammer; the decoupler and the test Hammer; the decoupler; the drogue; the radial parachutes. For the flights that carried science, a [Mystery Goo](https://wiki.kerbalspaceprogram.com/wiki/Mystery_Goo%E2%84%A2_Containment_Unit) and a thermometer were added to the probe group. No stability assist: the stack held its heading without it, even though the build tool warns that it is aerodynamically unstable.

**The craft was flown thirteen times in the simulator first** (a separate save on the same game install, with every part unlocked and no server). The runs that decided the design:

| Run | What was flown | What it showed |
| --- | --- | --- |
| 1 | Hammer of 150 units, then a Hammer of 80 | Apex 9.4 km. Far too low |
| 2 | Full Hammer, then a Hammer of 80 | Apex about 30 km. Still too low for the window |
| 3 | A third Hammer added to kick at lift-off (100 units) | Apex 32.05 km, but the stage came a few seconds late and the craft was already falling |
| 4 | Stage at 32,002 m and 211 m/s: in the window | The test Hammer's burn then added 590 m/s and the apex was 71.7 km. The radial parachutes never opened above their safe speed and the probe crashed at 267 m/s. The core's charge also ran out in the long fall |
| 5 | Added a decoupler, the drogue, a battery, hibernate while warping; two fins on the main Hammer | The stack tumbled: apex 2.6 km. Fix: 8 fins on the main Hammer, 4 on the test Hammer |
| 6 | Stable, but the fins drag | Apex 28 km. Fix: the kick Hammer from 100 to 150 units |
| 7 | The final design | Staged at 31,901 m and 263.7 m/s, only 6 m/s under the limit of 270. The next burn went unstable in the thin air |
| 8 | Descent from the apex with the spent Hammer dropped | The two parachute stage calls were refused: the game does not allow a second [staging](https://wiki.kerbalspaceprogram.com/wiki/Staging) within 0.56 s. Staged by hand: drogue at 8,926 m and 245 m/s (1.3 g), radials at 8,350 m and 215 m/s (3.1 g). Landed at about 3 m/s |
| 9 to 12 | Different fins and fuel, and a lighter single-Hammer hop for the Flea haul | A single Hammer reaches 8.8 km. The Flea stack never got above 42 km (the haul needs 56 to 61 km) |
| 13 | A clean run, with the science added | Hammer staged at 32,303 m and 170 m/s, radial at 8,560 m and 229 m/s, touchdown about 3 m/s. Every target met. This is the flight the live flights repeat |

What the runs taught:

- **Stage the test Hammer at about 32,250 m.** Below 31.8 km the stack is faster than the 270 m/s limit, and at 32.3 km it is near 150 to 230 m/s: inside the window with room. A plan that waits for "altitude above 32,250 m" does it.
- **A parachute staged too fast breaks nothing, but it is not a test.** The contract windows are in speed, so the parachutes are staged by altitude *and* speed.
- **The Flea haul cannot be flown with this stack.** Every burn of the top Hammer with the Flea, the probe, the radial parachutes and the battery above it went unstable at 32 to 39 km. Stopping that needs steering: a reaction wheel, or an engine that can swivel.
- **Two parachute calls need a second between them.** The game refuses a second staging within 0.56 seconds.

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-04-test-hop-1-vab-side.png" alt="Test Hop 1 in the Vehicle Assembly Building, seen from the side: three Hammer boosters under a small probe group">
  <figcaption>Test Hop 1 in the Vehicle Assembly Building, side view. The craft is tall and thin.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-04-test-hop-1-vab-3q.png" alt="Test Hop 1 in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>Test Hop 1, three-quarter view.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-04-science-hop-1-vab-side.png" alt="Science Hop 1 in the Vehicle Assembly Building, seen from the side, with the Science Jr. under the probe core">
  <figcaption>Science Hop 1 in the Vehicle Assembly Building, side view.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-04-science-hop-1-vab-3q.png" alt="Science Hop 1 in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>Science Hop 1, three-quarter view.</figcaption>
</figure>

Craft files: [Test-Hop-1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Test-Hop-1.craft) (save it as `Test Hop 1.craft` in your save's `Ships/VAB` folder); [Science-Hop-1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Science-Hop-1.craft) (save it as `Science Hop 1.craft` in your save's `Ships/VAB` folder).

## What it takes to build them

| | Test Hop 1 | Science Hop 1 |
| --- | --- | --- |
| Total cost | 5,024 funds by the build tool, and 5,024 paid at each roll-out | 5,913 funds by the build tool and at roll-out; 3,867 comes back at recovery |
| Research | 70 science: Engineering 101 (5; TD-12 decoupler), Basic Rocketry (5; Hammer), Survivability (15; Mk12-R drogue, Mk2-R parachute), Basic Science (45; Stayputnik probe core, Z-100 battery) | The same 70, and from them the [SC-9001 Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.) (Basic Science) and the [PresMat Barometer](https://wiki.kerbalspaceprogram.com/wiki/PresMat_Barometer) (Survivability) |
| Buildings | Vehicle Assembly Building level 1 at its limit (30 parts); [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) level 1 (7.78 metric tons of 18). [Mission Control](https://wiki.kerbalspaceprogram.com/wiki/Mission_Control) level 2, to hold the part-test contracts | Vehicle Assembly Building at 30 parts; Launch Pad (7.49 metric tons) |
| Also needed | No crew. The contracts accepted before launch (Hammer test, Mk2-R test, drogue test); the probe core set to hibernate while warping | No crew. The temperature-survey contract was accepted, but is not needed to build |

## Flight profile

In the live flights, in order:

1. Join and read the status. `ksp_multiplayer parts` on the craft: ok, no refused part. Tell the other player in the chat that a launch is coming and ask for no warps.
2. `ksp_launch` uncrewed. The launch is a flight plan of single steps. **Each wait carries a condition that a server message cannot satisfy** (see "Anomalies in the live flights, and lessons learned"), and each stage call is sent only after the wait's reply says its condition is met, one call per step.
3. The kick Hammer burns for 9.4 seconds. Stage the decoupler and the main Hammer at 11.5 seconds. The main Hammer burns out at 35 seconds.
4. Wait until the altitude is above 32,250 m (reached in about 2 seconds at 147.9 m/s, apex 32,263 m). Stage the decoupler and the test Hammer, at 104.4 seconds into the flight. The Hammer contract completes.
5. At the top: run the science (Goo and thermometer, or the Science Jr. instrument), without sending it: the probe has no antenna, the data comes home with the probe.
6. Drop the spent test Hammer (stage the decoupler). Wait until the altitude is below 9,600 m. Stage the drogue (at 8,591 m and 242 m/s, 1.4 g), then the radial parachutes 1.9 seconds later (at 8,124 m and 220 m/s, 2.9 g). The radial-parachute contract completes.
7. The drogue is fully open at 5,315 m and 80 m/s. The radials open at 2,814 m and 33 m/s, about 2,500 m above the ground, and are fully open 8 seconds later. The probe lands at 3 m/s or less.
8. `ksp_flight_save` with the recover action.

### The four flights

| Flight | Launch (UTC) | Launch, Los Angeles (PST) | What happened | Recovered | Recovered, Los Angeles (PST) |
| --- | --- | --- | --- | --- | --- |
| Test Hop 1, flight 1 | 04:57 | 22 Dec 20:57 | A wait ended 1.2 seconds after lift-off on a server message, and the next call staged the main Hammer too early. The apex was 18.9 km, no contract window was reached. The probe was brought down on its parachutes anyway (drogue at 4,250 m and 287 m/s, 8.5 g) and landed at 3.2 m/s | 05:13 | 22 Dec 21:13 |
| Test Hop 1, flight 2 | 05:14 | 22 Dec 21:14 | Hammer test completed at 05:16:17 UTC, 21:16:17 PST on 22 December (staged at 32,250 m, 147.9 m/s). Radial-parachute test completed at 05:17:40 UTC, 21:17:40 PST. Landed at 0.3 m/s | 05:32 | 22 Dec 21:32 |
| Test Hop 1, flight 3 | 05:41 | 22 Dec 21:41 | The drogue contract, accepted before this flight. Drogue staged at 9,427 m and 253 m/s, radials at 8,766 m and 219 m/s. Apex 32,018 m. Landed at 0.4 m/s. Completed | 05:59 | 22 Dec 21:59 |
| Science Hop 1 | 06:13 | 22 Dec 22:13 | The same stack with a Science Jr. instrument and a barometer on the probe and no Flea. See below | 06:36 | 22 Dec 22:36 |

**Science Hop 1** (30 parts, 7.49 metric tons, 5,913 funds) is Test Hop 1 without the Flea, the Goo and the thermometer, with an SC-9001 Science Jr. under the probe core and a PresMat Barometer on the side. The main Hammer has 9 fins: with the fins lower on the stack, the decoupler destroyed three of eight in the practice run. It flew once in a live flight: apex 32,319 m; at the apex the Science Jr. and the barometer ran in the upper atmosphere ("Materials Study" 22.5 science if recovered, 7.9 if sent; "Atmospheric Pressure Scan" 10.8 if recovered, 5.4 if sent), and the Science Jr.'s door was closed before the fall. The drogue staged at 10,482 m and 205 m/s, the radials 2.4 seconds later at 10,000 m and 180 m/s, and the probe landed at 0.6 m/s.

## Flight log, command by command

Flight time is in seconds after lift-off; UTC is the clock time. These flights used single calls and no flight plan: each row is a call and the game's own record of what it did. The Hammer boosters are stages 5, 4 and 3, the Flea is stage 2, the drogue stage 1 and the two radial parachutes stage 0.

### Test Hop 1, flight 1 (04:57 UTC, 20:57 PST on 22 December)

| Flight time (s) | UTC | Los Angeles (PST) | Command | What happened |
| --- | --- | --- | --- | --- |
| 0 | 04:57:37 | 22 Dec 20:57:37 | `ksp_control` stage (5) | Lift-off: the first Hammer lights (30 parts, 7.78 metric tons) |
| 1.4 | 04:57:39 | 22 Dec 20:57:39 | `ksp_control` stage (4) | **Staged 1.4 s after lift-off**, while the first Hammer still burned: the game warned it "would throw away a Hammer which has propellant". Six parts off; the second Hammer lights |
| 25 | 04:58:03 | 22 Dec 20:58:03 | Flameout | The second Hammer burns out |
| 113.5 | 04:59:31 | 22 Dec 20:59:31 | `ksp_control` stage (3) | After a 16.7 s pause to think: the third Hammer lights |
| 125 | 04:59:43 | 22 Dec 20:59:43 | `ksp_control` stage (2) | Flea shroud jettisoned: 8 parts, 0.83 metric tons left |
| 127 | 04:59:44 | 22 Dec 20:59:44 | `ksp_control` stage (1) | The drogue is staged at 287 m/s and 4,250 m (8.5 g) |
| 128.6 | 04:59:46 | 22 Dec 20:59:46 | `ksp_control` stage (0) | The two radial parachutes semi-deploy at 225 m/s and 3,868 m (5.7 g): outside the contract's altitude window |
| 167 | 05:00:24 | 22 Dec 21:00:24 | Parachute | Open at 3.2 m/s |
| 958 | 05:13:36 | 22 Dec 21:13:36 | Parachutes | Cut at 64 m |
| 962 | 05:13:46 | 22 Dec 21:13:46 | Recovery | Recovered: +3,074 funds. No contract completed |

### Test Hop 1, flight 2 (05:14 UTC, 21:14 PST on 22 December)

| Flight time (s) | UTC | Los Angeles (PST) | Command | What happened |
| --- | --- | --- | --- | --- |
| 0 | 05:14:33 | 22 Dec 21:14:33 | `ksp_control` stage (5) | Lift-off |
| 9.4 | 05:14:42 | 22 Dec 21:14:42 | Flameout | The first Hammer burns out |
| 11.5 | 05:14:44 | 22 Dec 21:14:44 | `ksp_control` stage (4) | Six parts off, the second Hammer lights |
| 35 | 05:15:08 | 22 Dec 21:15:08 | Flameout | The second Hammer burns out |
| 80 | 05:15:53 | 22 Dec 21:15:53 | Contract | The altitude window of the Hammer test (30,000 to 36,000 m) is met |
| 104.4 | 05:16:17 | 22 Dec 21:16:17 | `ksp_control` stage (3) | The test Hammer is staged at 32,250 m and 147.9 m/s: "Test RT-10 Hammer in flight over Kerbin" completes (22,500 funds) |
| 115.5 | 05:16:28 | 22 Dec 21:16:28 | `ksp_control` stage (2) | Flea shroud jettisoned |
| 185.4 | 05:17:38 | 22 Dec 21:17:38 | `ksp_control` stage (1) | The drogue at 242 m/s and 8,591 m (1.4 g) |
| 187.4 | 05:17:40 | 22 Dec 21:17:40 | `ksp_control` stage (0) | The two radial parachutes at 220 m/s and 8,124 m (2.9 g): "Test Mk2-R Radial-Mount Parachute" completes (28,125 funds) |
| 214 | 05:18:07 | 22 Dec 21:18:07 | Parachute | The drogue fully deployed at 80 m/s and 5,315 m |
| 282 | 05:19:15 | 22 Dec 21:19:15 | Parachute | The Mk2-R pair deployed at 33 m/s and 2,814 m |
| 1,070 | 05:32:23 | 22 Dec 21:32:23 | Parachutes | Cut at 318 m |
| 1,077 | 05:32:38 | 22 Dec 21:32:38 | Recovery | Recovered: +3,055 funds |

### Test Hop 1, flight 3 (05:41 UTC, 21:41 PST on 22 December)

| Flight time (s) | UTC | Los Angeles (PST) | Command | What happened |
| --- | --- | --- | --- | --- |
| 0 | 05:41:45 | 22 Dec 21:41:45 | `ksp_control` stage (5) | Lift-off |
| 11.8 | 05:41:57 | 22 Dec 21:41:57 | `ksp_control` stage (4) | Six parts off, the second Hammer lights |
| 130.7 | 05:43:56 | 22 Dec 21:43:56 | `ksp_control` stage (3) | The third Hammer is lit near the top of the climb |
| 136 | 05:44:01 | 22 Dec 21:44:01 | `ksp_science` | The science experiments run |
| 145.9 | 05:44:11 | 22 Dec 21:44:11 | `ksp_control` stage (2) | Flea shroud jettisoned |
| 172.6 | 05:44:38 | 22 Dec 21:44:38 | `ksp_control` stage (1) | The drogue at 253 m/s and 9,427 m (1.3 g): "Test Mk12-R Radial-Mount Drogue Chute" completes (22,500 funds) |
| 175.4 | 05:44:40 | 22 Dec 21:44:40 | `ksp_control` stage (0) | The two radial parachutes at 219 m/s and 8,766 m (2.7 g) |
| 1,068 | 05:59:33 | 22 Dec 21:59:33 | Parachutes | Cut at 292 m |
| 1,072 | 05:59:44 | 22 Dec 21:59:44 | Recovery | Recovered: +3,062 funds |

### Science Hop 1 (06:13 UTC, 22:13 PST on 22 December)

| Flight time (s) | UTC | Los Angeles (PST) | Command | What happened |
| --- | --- | --- | --- | --- |
| 0 | 06:13:36 | 22 Dec 22:13:36 | `ksp_control` stage (5) | Lift-off (30 parts, 7.49 metric tons) |
| 12.7 | 06:13:49 | 22 Dec 22:13:49 | `ksp_control` stage (4) | Six parts off, the second Hammer lights |
| 102 | 06:15:18 | 22 Dec 22:15:18 | `ksp_control` stage (3) | The third Hammer lights (24 to 13 parts) |
| 114 | 06:15:30 | 22 Dec 22:15:30 | `ksp_control` stage (2) | Six parts off (13 to 7 parts, 0.54 metric tons) |
| 191.7 | 06:16:48 | 22 Dec 22:16:48 | `ksp_control` stage (1) | The drogue at 205 m/s and 10,482 m (1.3 g) |
| 194.2 | 06:16:50 | 22 Dec 22:16:50 | `ksp_control` stage (0) | The two radial parachutes at 180 m/s and 10,000 m (2.5 g) |
| 248 | 06:17:44 | 22 Dec 22:17:44 | Parachute | The drogue fully deployed at 65 m/s and 5,703 m |
| 332 | 06:19:08 | 22 Dec 22:19:08 | Parachute | The Mk2-R pair deployed at 27 m/s and 3,205 m |
| 1,378 | 06:36:34 | 22 Dec 22:36:34 | Parachutes | Cut at 707 m |
| 1,381 | 06:36:45 | 22 Dec 22:36:45 | Recovery | Recovered: +3,867 funds and the science aboard |

## Mission results

Read from the game after each recovery:

| After | Funds | Science | Reputation |
| --- | --- | --- | --- |
| The join, 04:56 (20:56 PST on 22 December) | 85,234 | 7.5 | 53 |
| Flight 1, recovered 05:13 (21:13 PST) | 83,283 | 8.3 | 53 |
| Flight 2, recovered 05:32 (21:32 PST) | 141,539 | 32.7 | 69 |
| Science Hop 1, recovered 06:36 (22:36 PST) | 313,771 | 67.1 | 104 |

The jumps include what the other player earned in the same hours, and the two contract advances accepted in between. Contracts completed: the Hammer test (22,500 funds, 6 reputation, 3 science) and the Mk2-R test (28,125, 8, 4) on flight 2, the drogue test (22,500, 6, 3) on flight 3. Science Hop 1 added 33.3 science (22.5 + 10.8) for the recovered readings, from the first time any craft took readings in the upper atmosphere over Grasslands.

A third contract, "Conduct temperature surveys of Kerbin near Kerman's Dust" (three landed thermometer readings about 850 km from the pad; 29,706 funds in advance, 111,210 in all, 9 science), was accepted before Science Hop 1 and held for a probe that can land.

**Research afterwards.** With 67.1 science, Jack G researched **Flight Control** (45 science): the [Small Inline Reaction Wheel](https://wiki.kerbalspaceprogram.com/wiki/Small_Inline_Reaction_Wheel), the KV-2 "Pea" reentry module and two [winglets](https://wiki.kerbalspaceprogram.com/wiki/AV-T1_Winglet). The reaction wheel is the part the uncrewed stacks have been missing. 22.1 science is left; **Stability** (18) is next.

### Program funds, from the server's record

Every change of funds the server recorded for this step's flights, in order. The two players share one budget, so the total in the game's read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| UTC | Los Angeles (PST) | What | Funds |
| --- | --- | --- | --- |
| 04:57:30 | 22 Dec 20:57:30 | Rolling the craft out to the pad | -5,024 |
| 05:13:46 | 22 Dec 21:13:46 | Recovering the craft | +3,074 |
| 05:14:25 | 22 Dec 21:14:25 | Rolling the craft out to the pad | -5,024 |
| 05:16:08 | 22 Dec 21:16:08 | First-time award (during flight 2) | +9,600 |
| 05:16:17 | 22 Dec 21:16:17 | Contract reward | +22,500 |
| 05:17:40 | 22 Dec 21:17:40 | Contract reward | +28,125 |
| 05:32:38 | 22 Dec 21:32:38 | Recovering the craft | +3,055 |
| 05:34:00 | 22 Dec 21:34:00 | Contract advance (the drogue test, accepted before flight 3) | +9,000 |
| 05:41:32 | 22 Dec 21:41:32 | Rolling the craft out to the pad | -5,024 |
| 05:44:38 | 22 Dec 21:44:38 | Contract reward | +22,500 |
| 05:59:44 | 22 Dec 21:59:44 | Recovering the craft | +3,062 |
| 06:12:45 | 22 Dec 22:12:45 | Contract advance (the temperature survey, accepted and held) | +29,706 |
| 06:13:27 | 22 Dec 22:13:27 | Rolling the craft out to the pad | -5,913 |
| 06:36:45 | 22 Dec 22:36:45 | Recovering the craft | +3,867 |
| | | **Net for the step** | **+113,502** |

## What we learned in the simulator

- **The Flea haul cannot be flown with this stack.** The practice runs showed that the stack tumbles whenever the top Hammer burns with the Flea group on it, so the haul was not flown in a live flight either. It is held until a launcher can steer (a reaction wheel, researched at the end of this step).
- **A thin margin in the first design.** The run-7 staging was 6 m/s under the limit, so we staged the live flights at a height that leaves room.
- **Staging is locked for 0.56 seconds** after each staging: a second call is refused with "Staging is locked right now". This is the game's own rule, not a fault, and we now keep calls at least one second apart.

## Anomalies in the live flights, and lessons learned

- **A tool wait ended early on a server message ([R4-386](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/3)).** The server's own notice "Player-A's flight holds the warp" (the login name then was Player-A) ended a `ksp_wait` 1.2 seconds after lift-off, and the next call staged the main Hammer while the kick Hammer still burned. The wait's reply gave no sign that its condition was not met, and the calls had been sent in one block, so they ran in order regardless. Flight 1 missed its two part tests; the probe was recovered, and the flight cost about 5,000 funds. **What we changed:** every wait now also carries a chat condition that no server message can satisfy, a stage call is sent only after the wait says its condition is met, and one call per step. The fix, in release r5, is that a server notice never ends a wait, and that an early end says so.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-04-test-hop-drogue.png" alt="The probe group under its drogue and radial parachutes at 3.7 km, at night">
  <figcaption>Flight 2: the probe under its parachutes at 3.7 km. It was night at the space center.</figcaption>
</figure>
