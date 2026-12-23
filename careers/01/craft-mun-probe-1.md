---
layout: page
title: "Mun Probe 1"
permalink: /careers/01/crafts/mun-probe-1/
---

**Mun Probe 1** was the uncrewed probe of Career 1 that flew past the Mun on a free return and came home to deliver two science readings taken in space high over the Mun. A 30-part, three-stage vehicle with a vacuum engine on its third stage, it was flown by Margaret H on 23 December 2026. It left [Kerbin](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds), passed the [Mun](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds), returned to Kerbin's atmosphere, landed upright at 3.3 m/s about 28 km west of the prediction and was recovered.

| Mun Probe 1 | |
| --- | --- |
| Function | Uncrewed Mun flyby on a free return, with science taken over the Mun |
| Version | v1 |
| Country of origin | Kerbin (Kerbal Space Center) |
| Mass | 17.72 metric tons at lift-off (18 metric tons is the pad limit) |
| Height | not recorded |
| Parts | 30 (the limit of the level 1 Vehicle Assembly Building) |
| Cost | K$14,560, paid at roll-out; K$4,452 came back at recovery (K$ is the Kerbal dollar) |
| Delta-v | About 5,150 m/s in vacuum |
| Stages | 5: the Thumper, the decoupler and the Swivel, the decoupler and the Terrier, the pod's decoupler, the parachutes |
| Crew | None |
| Launch site | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad), level 1 |
| Built in | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building), level 1 |
| Launch history | 1 live flight (2026-12-23), 3 simulator runs |
| Outcome | Success: flew past the Mun, returned, landed upright 28 km off the aim, recovered; science rose by 79.0 |
| Flown in | [Step 9: the first Mun flyby](/ksp-ai-bridge-on-lmp/careers/01/mun-probe/) |

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-09-mun-probe-1-vab-side.png" alt="Mun Probe 1 in the Vehicle Assembly Building, seen from the side">
  <figcaption>Side view in the Vehicle Assembly Building.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-09-mun-probe-1-vab-3q.png" alt="Mun Probe 1 in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>Three-quarter view.</figcaption>
</figure>

## Contents

1. [Background](#background)
2. [Design](#design)
3. [Testing and outcomes](#testing-and-outcomes)
4. [Fate](#fate)
5. [Versions](#versions)
6. [See also](#see-also)
7. [References](#references)

## Background

No contract asked for this flight. The goal was an uncrewed flyby of the Mun on a free return: the probe leaves Kerbin, passes the Mun, and the Mun's gravity throws it back so that it falls into Kerbin's atmosphere without another big burn. It takes two science readings "in space high over the Mun" and is recovered on Kerbin, so the readings pay in full. A matching contract ("Science data from space around the Mun") appeared only after the flight. The reward came from science and from three first-time awards: the first flyby of the Mun, the first escape from Kerbin and the first return from a flyby.

The Mun needs a vacuum stage, so the Terrier engine and its tank came from the Advanced Rocketry research node (45 science, bought by Margaret H at 08:37 UTC, 00:37 PST on 23 December; Year 1, Day 1, 05:48 on the Kerbin clock). The vacuum stage is what makes a Mun trip cheap. The craft was also built from the lessons of the day: parachutes in a symmetric pair, never one off-center; shield first at entry; the reaction wheel to point every burn; and a limit on the Thumper's thrust, after a full-power Thumper tumbled at Mach 1 in earlier designs.

## Design

Mun Probe 1 was built from the top in these groups:

- Control: a [Probodobodyne Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core, which has only 10 units of charge of its own, and a [Small Inline Reaction Wheel](https://wiki.kerbalspaceprogram.com/wiki/Small_Inline_Reaction_Wheel) that points every burn and the entry.
- Science: an [SC-9001 Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.) for the Materials Study and a [2HOT Thermometer](https://wiki.kerbalspaceprogram.com/wiki/2HOT_Thermometer) for the Temperature Scan.
- Landing: a [Heat Shield (1.25m)](https://wiki.kerbalspaceprogram.com/wiki/Heat_Shield_%281.25m%29) at the entry end of the probe, and a symmetric pair of [Mk2-R Radial-Mount Parachutes](https://wiki.kerbalspaceprogram.com/wiki/Mk2-R_Radial-Mount_Parachute) on the Science Jr.
- Third stage: one [FL-T400 Fuel Tank](https://wiki.kerbalspaceprogram.com/wiki/FL-T400_Fuel_Tank) and one [LV-909 "Terrier" Liquid Fuel Engine](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine), with four [Z-100 Rechargeable Battery Pack](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) units on the tank: 410 units of charge in all, dropped with the tank before entry. Electrics is not yet researched, so there were no solar panels.
- Second stage: two more FL-T400 tanks and one [LV-T45 "Swivel" Liquid Fuel Engine](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine).
- First stage: one [BACC "Thumper" Solid Fuel Booster](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster), thrust limited to 85 %.
- Stability: ten [AV-T1 Winglets](https://wiki.kerbalspaceprogram.com/wiki/AV-T1_Winglet) on the Thumper, the lowest tank and the Terrier tank, to keep the stack stable at Mach 0.5 to 1.3.
- Separation: three [TD-12 Decoupler](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler) units, which separate the stages and the pod before entry.

The first practice run gave a delta-v of 876 m/s for the Thumper, 1,621 m/s for the Swivel and 2,600 m/s for the Terrier. No second Launch Pad was needed (17.72 metric tons is under 18) and no second Vehicle Assembly Building (30 parts is exactly the limit). The research behind the craft was 198 science in all: Engineering 101, Basic Rocketry, Survivability, Basic Science, General Rocketry, Flight Control, Stability and Advanced Rocketry.

## Testing and outcomes

### Simulator

Three runs were flown in [the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/) first, in a separate save with every part unlocked and no server. It does not track science, so the science values were read in the live flight. Their dates were not recorded.

- **Run 1** (29 parts, 17.76 metric tons, K$15,190; Goo and thermometer on the Science Jr., two solar panels). A plain transfer burn of 857.5 m/s gave a Mun pass that does not return (Kerbin periapsis 11,400 km after the Mun). A hand-placed prograde correction of 21 m/s, 10 minutes after the burn, gave a Kerbin periapsis of 23.5 km. The Goo reached 868 °C (1,594 °F, 1,141 K), 95 % of the part's limit (limit 927 °C / 1,700 °F), and the charge ran flat.
- **Run 2** (30 parts, 17.76 metric tons; a battery added, the Goo moved up). The trim was set after the first periapsis, so the warp ran into the air with no trim flown. The entry periapsis was 47.7 km and the planner said the craft "would skip back out", but it was flown anyway: the Goo and a battery on the side of the Science Jr. burned off at 47.9 km and the craft skipped out. Parts beside a 1.25 m shield do not stay in its wake at 3 km/s, and the entry periapsis must be 30 to 44 km to land.
- **Run 3** (30 parts, 17.72 metric tons, K$14,550; no Goo; batteries on the Terrier tank). It passed: orbit 79.6 by 78.5 km, transfer 856.8 m/s, free-return node 22.4 m/s, entry trim 97.6 m/s, entry at 2,985 m/s, peak heat 63.1 % of the part's limit, 2.4 g, and touchdown at 3.2 m/s, 11 km west of the prediction. The trip took about 17.8 hours of Kerbin time.

### Live flight

Margaret H launched on 23 December 2026 at 09:51:25 UTC (01:51:25 PST on 23 December; Year 1, Day 2, 01:02 on the Kerbin clock), with Jack G working in the simulator. Every warp was announced in the multiplayer chat first and made only while the other player was not in an ascent, burn, entry or landing.

The orbit was 79.7 by 78.5 km, with 1,139 m/s left; the ascent heat peaked at 128 °C (262 °F, 401 K), 33.4 % of the part's limit (limit 927 °C / 1,700 °F), from the percentage, on the Science Jr. A transfer burn of 856.9 m/s and a free-return correction of 22 m/s sent the probe to the Mun at a pass of 2,148 to 2,151 km, with an exit periapsis of 66 km. In space high over the Mun, both readings were taken and the instrument door was closed. The probe entered the Mun's sphere of influence at 10:00:13 UTC (02:00:13 PST on 23 December; Year 1, Day 3, 03:25) and left it at 10:00:30 UTC (02:00:30 PST; Year 1, Day 3, 04:23). A radial entry trim of 24 m/s set the periapsis to 41.9 km, outside the planned corridor of 32 to 40 km: a tight corridor and a tight aim could not both be had, so the corridor had been widened to 44 km.

The pod separated before entry and entered the atmosphere at 2,982 m/s at 10:05:48 UTC (02:05:48 PST on 23 December; Year 1, Day 5, 01:20). The entry heat peaked at 1,697 °C (3,086 °F, 1,970 K), 59.7 % of the part's limit (limit 3,027 °C / 5,480 °F), from the percentage, on the heat shield, with 2.63 g sampled. The parachutes came out at 17,583 m and 357 m/s (2.4 g) and were fully open 998 m above the ground. At 10.2 km the probe's own electric charge ran out (0 of 10 units) and the landing program could no longer steer, so the probe could not hold the aimed attitude to the ground. It landed at 10:14:10 UTC (02:14:10 PST on 23 December; Year 1, Day 5, 01:31) at -0.094 / -80.341, at 3.3 m/s, upright, on land in the highlands west of the Grasslands, 28 km west of the prediction and outside the grassland window planned. It was recovered at 10:14:27 UTC (02:14:27 PST; Year 1, Day 5, 01:31), about 18.5 hours of Kerbin time after launch. The command-by-command record is in the flight log of Step 9.

The readings, all recovered, were the Materials Study (50, or 17.5 if sent home) and the Temperature Scan (16, or 8 if sent home). Science rose by 79.0 (47.6 to 126.6) at the recovery. The recovery paid K$4,452, and the step's funds record shows +K$127,092 net, including the first-time awards.

One weakness showed in the flight: the pod has 10 units of charge of its own and no battery once the Terrier tank has gone. A battery on the pod, or solar panels once Electrics is researched, would fix it. No Goo reading was taken, because the Goo was left off the craft after run 2.

## Fate

Recovered after a free-return flyby of the Mun. The craft file stays on the site as version 1, as flown, with its weakness unfixed.

## Versions

| Version | Date | Change | Flights |
| --- | --- | --- | --- |
| v1 | 2026-12-23 | As flown: 30 parts, Thumper limited to 85 %, ten winglets, four batteries on the Terrier tank, no Goo | 1 live, 3 simulator |

Later versions will be listed here, each with its own craft file.

## See also

- [Step 9: the first Mun flyby](/ksp-ai-bridge-on-lmp/careers/01/mun-probe/), the mission article
- [The craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/)
- [How we test: the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/)
- [Flea Hop 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/flea-hop-1/), the career's first craft

## References

1. [Step 9: the first Mun flyby](/ksp-ai-bridge-on-lmp/careers/01/mun-probe/), the mission article, with the simulator runs, the free-return recipe, the flight log and the funds record.
2. [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/), with the Kerbal Space Program wiki page for every part.
3. Craft file: [Mun-Probe-1-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Mun-Probe-1-v1.craft). Save it as `Mun Probe 1.craft` in your save's `Ships/VAB` folder.
