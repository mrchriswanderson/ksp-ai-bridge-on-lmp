---
layout: page
title: "Mun Orbiter A"
permalink: /careers/01/crafts/mun-orbiter-a/
---

**Mun Orbiter A** was the first craft of Career 1 to orbit the [Mun](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds): a 28-part, three-stage uncrewed probe built to reach a low Mun orbit and send its science home, with no return. Flown by Margaret H in a live flight on 23 December 2026, it entered a polar orbit of 40.4 by 40.3 km, completed the contract "Science data from space around the Mun" and earned the first-time award for the orbit of the Mun. It was built from parts already in hand, so it needed no new research and no new building. (K$ is the Kerbal dollar.)

| Mun Orbiter A | |
| --- | --- |
| Function | Uncrewed Mun orbiter; one way, no return |
| Version | v1 |
| Country of origin | Kerbin (Kerbal Space Center) |
| Mass | 17.23 metric tons at lift-off |
| Height | not recorded |
| Parts | 28 |
| Cost | K$14,360, paid at roll-out |
| Delta-v | 5,962 m/s in vacuum |
| Stages | 3: the Thumper booster, the Swivel stage, the Terrier stage |
| Crew | None |
| Launch site | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad), level 1 |
| Built in | [Vehicle Assembly Building](https://wiki.kerbalspaceprogram.com/wiki/Vehicle_Assembly_Building), level 1 |
| Launch history | 1 live flight (2026-12-23), 1 simulator flight |
| Outcome | In orbit of the Mun at 40.4 by 40.3 km, with 812 m/s left; contract completed |
| Flown in | [Step 10: the first Mun orbiter](/ksp-ai-bridge-on-lmp/careers/01/mun-orbiter/) |

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-10-mun-orbiter-a-vab-side.png" alt="Mun Orbiter A in the Vehicle Assembly Building, seen from the side">
  <figcaption>Mun Orbiter A in the Vehicle Assembly Building, side view.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-10-mun-orbiter-a-vab-3q.png" alt="Mun Orbiter A in the Vehicle Assembly Building, seen from the side and slightly above">
  <figcaption>Mun Orbiter A in the Vehicle Assembly Building, three-quarter view.</figcaption>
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

After the free-return flyby of the Mun by [Mun Probe 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/mun-probe-1/), the contract "Science data from space around the Mun" was offered. It asks for a low orbit of the Mun, with both ends of the orbit under 60 km, and for the science to be sent home. The craft stays at the Mun and is not meant to come back.

Mun Probe 1's ascent left 1,139 m/s in orbit. Mun Orbiter A leaves about 1,950 m/s in orbit, and the trip needs about 1,180 m/s (transfer 857 m/s, a correction of about 25 m/s and the capture of about 300 m/s), so about 770 m/s is spare.

A probe that comes home was considered and rejected. It would need about 630 m/s more than the Mun Probe 1 stack has, plus a shield, a decoupler and parachutes (0.5 metric tons, 5 parts). That means a level 2 Launch Pad and probably a level 2 Vehicle Assembly Building, or the Fuel Systems research. It would return an estimated 100 to 130 science against about 40 to 45 for the orbiter, which is not worth a building or a research node. All the parts of the orbiter were already in hand.

## Design

The design is a three-stage stack with a probe core and instruments at the top. Delta-v by stage, in vacuum, is 909 m/s for the Thumper, 1,741 m/s for the Swivel and 3,311 m/s for the Terrier, and the lift-off thrust-to-weight ratio is 1.26. From the top, the parts are:

- **Payload and control:** one [Probodobodyne Stayputnik](https://wiki.kerbalspaceprogram.com/wiki/Probodobodyne_Stayputnik) probe core and one [Small Inline Reaction Wheel](https://wiki.kerbalspaceprogram.com/wiki/Small_Inline_Reaction_Wheel) for control and pointing.
- **Science and radio:** one [SC-9001 Science Jr.](https://wiki.kerbalspaceprogram.com/wiki/SC-9001_Science_Jr.) for the Materials Study, one [2HOT Thermometer](https://wiki.kerbalspaceprogram.com/wiki/2HOT_Thermometer) for the Temperature Scan, one [Mystery Goo Containment Unit](https://wiki.kerbalspaceprogram.com/wiki/Mystery_Goo%E2%84%A2_Containment_Unit) for a goo reading, and one [Communotron 16](https://wiki.kerbalspaceprogram.com/wiki/Communotron_16) antenna to send it all home.
- **Power:** four [Z-100 Rechargeable Battery Packs](https://wiki.kerbalspaceprogram.com/wiki/Z-100_Rechargeable_Battery_Pack) on the Terrier tank, holding 410 units of electric charge, because the radio uses the most.
- **Third stage (transfer and capture):** one [FL-T400 Fuel Tank](https://wiki.kerbalspaceprogram.com/wiki/FL-T400_Fuel_Tank) and one [LV-909 "Terrier" Liquid Fuel Engine](https://wiki.kerbalspaceprogram.com/wiki/LV-909_%22Terrier%22_Liquid_Fuel_Engine).
- **Second stage:** one [TD-12 Decoupler](https://wiki.kerbalspaceprogram.com/wiki/TD-12_Decoupler), two more FL-T400 tanks and one [LV-T45 "Swivel" Liquid Fuel Engine](https://wiki.kerbalspaceprogram.com/wiki/LV-T45_%22Swivel%22_Liquid_Fuel_Engine).
- **First stage:** one more TD-12 Decoupler and one [BACC "Thumper" Solid Fuel Booster](https://wiki.kerbalspaceprogram.com/wiki/BACC_%22Thumper%22_Solid_Fuel_Booster), limited to 85 %.
- **Stability:** ten [AV-T1 Winglets](https://wiki.kerbalspaceprogram.com/wiki/AV-T1_Winglet), as on Mun Probe 1.

The part counts add up to 28. Because the Science Jr., the thermometer and the Goo each read one subject for the whole low orbit ("in space near the Mun"), the craft takes one set of readings, not one per region. A region-by-region survey needs a different instrument, which has not been researched.

## Testing and outcomes

### Simulator

The same craft was flown once in the simulator, in a separate save with every part unlocked. The run reached an orbit of 81.3 by 78.6 km, made a transfer burn of 861 m/s and a capture burn of 271 m/s into a Mun orbit of 46.7 by 46.6 km. The three experiments were sent one at a time: the Materials Study cost 157.4 units of charge, the Goo 61.2 and the Temperature Scan 48.9, leaving 118 of 410. The margin on charge was thin (410 against 330 needed). The simulator shows no science values, so those had to be read in the live flight. The date and pilot of the simulator run are not recorded.

### Live flight

Margaret H launched Mun Orbiter A alone on 23 December 2026. The craft was rolled out to the pad at 10:44:03 UTC (02:44:03 PST; Kerbin Year 1, Day 5, 02:05) and lifted off at 10:44:09 UTC (02:44:09 PST; Y1 D5 02:05). The ascent program reached an orbit of 81.3 by 78.6 km at an inclination of 3.51 degrees, with 1,957 m/s left. The hottest part during the ascent was the Science Jr., at about 130 °C (266 °F, 403 K), 33.6 % of the part's limit (limit 927 °C / 1,700 °F), from the percentage. (Temperatures marked "from the percentage" are the logged percentage times the part's limit; the flight record keeps only the percentage.)

The transfer burn was 857.7 m/s with a plane correction of 14.1 m/s, aimed at a Mun periapsis of 40 km. After the burn, a re-aimed correction of 14.5 m/s gave a Mun periapsis of 40.2 km. The probe entered the Mun's sphere of influence at 10:52:16 UTC (02:52:16 PST; Y1 D6 00:45). The capture burn of 269.5 m/s retrograde put the craft into orbit at 10:54:19 UTC (02:54:19 PST; Y1 D6 02:19), earning the first-time award for the orbit of the Mun. The final orbit was 40.4 by 40.3 km, polar (inclination 84.93 degrees), with a period of 2,900 s and 812 m/s left.

The first science was sent at 10:54:47 UTC (02:54:47 PST; Y1 D6 02:19), which completed the contract. Before sending, the values read in the Midlands were: Materials Study 75 if recovered or 26.2 if sent; Temperature Scan 24 and 12; Goo 30 and 9. The sends went in the order Materials Study, Goo, Temperature Scan, using 267.5 units of the 390.6 available and leaving 123. Science rose by 52.2 in all (47.2 sent and 3 for the contract; 2.0 is not explained). The step page holds the flight log, command by command.

The flight showed that sending pays little: a sent reading is worth 35 % (Materials Study), 50 % (Temperature Scan) or 30 % (Goo) of its recovered value. After the sends, the Science Jr. and the Goo were "inoperable (needs a scientist to restore)", and only the thermometer stayed ready, so a probe that does not return can send one set of readings and no more.

| What | Funds | When (UTC / PST / Kerbin) |
| --- | --- | --- |
| Rolling the craft out to the pad | -K$14,360 | UTC 10:44:03<br>PST 23 Dec 02:44:03<br>Y1 D5 02:05 |
| First-time award (orbit of the Mun) | +K$24,960 | UTC 10:54:19<br>PST 23 Dec 02:54:19<br>Y1 D6 02:19 |
| Contract reward ("Science data from space around the Mun"; its advance of K$19,125 was paid earlier) | +K$51,425 | UTC 10:54:47<br>PST 23 Dec 02:54:47<br>Y1 D6 02:19 |
| **Net for the flight** | **+K$62,025** | |

## Fate

Mun Orbiter A is still in orbit around the Mun at 40.4 by 40.3 km. It was not designed to return.

## Versions

| Version | Date | Change | Flights |
| --- | --- | --- | --- |
| v1 | 2026-12-23 | The design as flown: three stages, 28 parts, four batteries, one Science Jr., one thermometer, one Goo | 1 live, 1 simulator |

Later versions will be listed here, each with its own craft file.

## See also

- [Step 10: the first Mun orbiter](/ksp-ai-bridge-on-lmp/careers/01/mun-orbiter/), the mission article, with the flight log and the funds record
- [The craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/)
- [Mun Probe 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/mun-probe-1/), the craft before this one, flown in [Step 9](/ksp-ai-bridge-on-lmp/careers/01/mun-probe/)
- [Minmus Orbiter M3](/ksp-ai-bridge-on-lmp/careers/01/crafts/minmus-orbiter-m3/), the craft after this one, flown in [Step 10b](/ksp-ai-bridge-on-lmp/careers/01/minmus-orbiter/)

## References

1. [Step 10: the first Mun orbiter](/ksp-ai-bridge-on-lmp/careers/01/mun-orbiter/), the mission article.
2. [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/), with the Kerbal Space Program wiki page for every part.
3. Craft file: [Mun-Orbiter-A-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Mun-Orbiter-A-v1.craft). Save it as `Mun Orbiter A.craft` in your save's `Ships/VAB` folder.
