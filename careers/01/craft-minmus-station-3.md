---
layout: page
title: "Minmus Station 3"
permalink: /careers/01/crafts/minmus-station-3/
---

**Minmus Station 3** is a 50-part uncrewed orbital station stack of about 118.6 metric tons, built for a station contract at Minmus that asks for nine seats, two pilots and 1,000 units of xenon. It is the redesign of the lost [Minmus Station 2](/ksp-ai-bridge-on-lmp/careers/01/crafts/minmus-station-2/): the same station of 15 parts, now under a fairing, on the lower stages of Crew Ferry 1 v3 with tail fins. Directed in a live flight by Senior Flight Director Jack G, it was rolled out at Y5 D130 01:26 for K$74,222.89, held by six launch clamps, lifted off at Y5 D130 01:26, was announced in orbit at Y5 D130 01:30 and reached orbit of Minmus at Y5 D135 02:31. It circles Minmus at 99.9 by 99.9 km, inclination 87.1. Nobody is aboard.

| Minmus Station 3 | |
| --- | --- |
| Function | Uncrewed orbital station with nine seats, an antenna, a docking port and solar power, carried whole to Minmus |
| Version | v1, with six launch clamps |
| Country of origin | Kerbin (Kerbal Space Center) |
| Mass | 118.6 metric tons at lift-off (the Flight Director's figure from the simulator) |
| Parts | 50 on the pad (the Flight Director's read of the live craft); 15 for the station |
| Cost | K$74,222.89, paid at roll-out; K$1,200 came back for the clamps at lift-off |
| Delta-v | 1,551 m/s left in low orbit of Kerbin after the live climb (the Flight Director's figure) |
| Crew | None; room for nine (the cupola one seat, the cabins four each) |
| Launch site | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) |
| Launch history | 1 live flight (rolled out Y5 D130 01:26), in orbit of Minmus, then a docking with a crewed ferry (Mission 119); rehearsals in the simulator |
| Outcome | In orbit of Minmus, 99.9 by 99.9 km at inclination 87.1, by the server's vessel list |
| Flown in | [Mission 118b: Minmus Station 3 reaches orbit of Minmus](/ksp-ai-bridge-on-lmp/careers/01/minmus-station-3-in-orbit/); docked with a crewed ferry in [Mission 119](/ksp-ai-bridge-on-lmp/careers/01/minmus-station-3-crew-docking/) |
| Craft file | Not yet on the site |

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-118b-minmus-station-3-at-minmus.png" alt="Minmus Station 3 in orbit with Minmus above it">
  <figcaption>Minmus Station 3 in orbit with Minmus above it, about Y5 D135 02:31.</figcaption>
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

A contract to build a new orbital station around Minmus asks, by the Flight Director's file, for a station launched whole with an antenna, a docking port and power, room for at least nine kerbals, two pilots on it, 1,000 units of xenon and ten steady seconds in orbit of Minmus. [Minmus Station 2](/ksp-ai-bridge-on-lmp/careers/01/crafts/minmus-station-2/) was the first try; it was destroyed in the climb in [Mission 118](/ksp-ai-bridge-on-lmp/careers/01/minmus-station-2-lost/), when the debris of its side boosters destroyed the main tank and the stage above flew unstable. An earlier station, [Minmus Station 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/minmus-station-1/), already orbits Minmus from [Mission 97](/ksp-ai-bridge-on-lmp/careers/01/minmus-station-1-flight/); it is a different craft, in a different orbit.

## Design

By the Flight Director's file, the design is, from the top:

- **The station:** the 15 parts of Minmus Station 2, unchanged: a probe core, a Clamp-O-Tron Jr. docking port, a cupola, two Hitchhiker cabins, a large reaction wheel, four radial xenon tanks (1,620 units), two Z-400 batteries, two Gigantor XL solar arrays and an RA-15 relay antenna. Nine seats.
- **The separation and the fairing:** a TD-25 decoupler under the reaction wheel, then a 2.5 m fairing base whose shell, 6.9 m high, covers 16 parts of the station and is thrown off with the decoupler of the Jumbo tank.
- **The launcher:** read from the craft file of [Crew Ferry 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/crew-ferry-1/) v3, with the same parts at the same heights as the flown ferry: a Skipper stage, a Rockomax Jumbo-64 tank with a Mainsail engine, six Thumper boosters on radial decouplers and six launch clamps. No swept wings and no booster nose cones.
- **The fins:** four basic fins at the bottom of the Skipper tank, as flown on the ferry, and six tail fins, which are control surfaces, at the bottom of the Jumbo tank. The ferry had three basic fins there.

The station has no engine of its own; the Skipper stage that brought it to Minmus is still attached. The Terrier service stage and the pod of the ferry are not on this craft: the station sits where they were.

### Why it was redesigned

The lost Minmus Station 2 read -1.46 m on the build tool's stability margin at Mach 0.5 to 0.9, "unstable". The Flight Director tried changes to the redesign and read the margin each time:

| Try | Verdict | Push behind the centre of mass |
| --- | --- | --- |
| Fins as flown on the ferry only | unstable | -0.14 m |
| Six basic fins at the bottom of the Jumbo tank | barely stable | +0.21 m |
| Plus six more basic fins higher up | barely stable | +0.44 m |
| Plus booster nose cones | barely stable, worse | +0.26 m |
| Six tail fins at the bottom of the Jumbo tank | stable | +0.82 m |

The tail fins were the only change that reached "stable". Nose cones made the margin worse, because they add lift forward. The program also adopted a rule after the loss: any part lost in a rehearsal climb, other than a staged part, is a failure, and the design is changed until three climbs in a row are clean.

## Testing and outcomes

### Simulator

| Try | What | Result |
| --- | --- | --- |
| Three climbs | The design, to 100 km | Each reached about 104.0 by 101.2 km with about 1,550 m/s left; no part destroyed, a clean booster separation |
| A fourth climb | Read for the live marks | The same orbit, 1,552 m/s left |
| The chain | The plain path to Minmus | A 102.7 by 102.6 km orbit of Minmus, inclination 93.81, 1,090 m/s from low orbit against a bar of 1,250 m/s, capture 171.7 m/s |

All figures in the table are the Flight Director's, from the simulator.

### Live flight

Jack G rolled the station out to the pad at Y5 D130 01:26 for K$74,222.89, and the launch was announced at the same minute. The six launch clamps paid back K$1,200 at lift-off. By the Flight Director's file the climb matched the four rehearsals mark for mark and no part was lost: 50 parts on the pad, 44 after the clamps and 32 after the booster separation. The server announced the craft in orbit at Y5 D130 01:30. A transfer burn of 907.1 m/s, 0.4 m/s more than planned, needed a correction of 151.1 m/s, and the capture burn was 284.8 m/s, leaving 208 m/s. The server announced the craft at Minmus at Y5 D135 02:31.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the station out to the pad | -K$74,222.89 | Y5 D130 01:26 |
| Six launch clamps paid back at lift-off | +K$1,200.00 | Y5 D130 01:26 |
| **Net** | **-K$73,022.89** | |

Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)). The mission page has the whole record: [Mission 118b](/ksp-ai-bridge-on-lmp/careers/01/minmus-station-3-in-orbit/).

## Fate

In orbit of Minmus, 99.9 by 99.9 km at inclination 87.1 by the server's vessel list, uncrewed and not recovered. The Flight Director reads the orbit as 99.89 by 99.87 km, period 9,558.8 s, with the Skipper stage still attached. It waited for a ferry with two pilots, which the station contract needed. [Crew Ferry 1 v4](/ksp-ai-bridge-on-lmp/careers/01/crafts/crew-ferry-1/#crew-ferry-1-v4) docked with it at Y5 D152 00:18 with Triger Kerman and Matgel Kerman aboard, both pilots, and the contract was complete at Y5 D152 00:20 (+K$356,487.99, +1.78 reputation) at [Mission 119](/ksp-ai-bridge-on-lmp/careers/01/minmus-station-3-crew-docking/); nobody went outside. The ferry undocked at Y5 D152 01:40. By the server's vessel list the station is in orbit of Minmus at 100.0 by 99.9 km, inclination 87.1, uncrewed again.

The station was enlarged on Y6 D154 by the docked module of [Mission 130b](/ksp-ai-bridge-on-lmp/careers/01/minmus-expansion-1-v3/): it now has 39 parts by the server's file, and 14 seats and a cupola by the Flight Director's word. The craft file on this page is the station as launched.

## Versions

| Version | Date | Change | Flights |
| --- | --- | --- | --- |
| v1 | Y5 D130 | Redesign of Minmus Station 2: the same station under a fairing on the lower stages of Crew Ferry 1 v3, with six tail fins and six launch clamps. Craft file: [Minmus-Station-3-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Minmus-Station-3-v1.craft) | 1 live, in orbit of Minmus; rehearsals in the simulator |

## See also

- [Mission 118b: Minmus Station 3 reaches orbit of Minmus](/ksp-ai-bridge-on-lmp/careers/01/minmus-station-3-in-orbit/), the mission article
- [Mission 118: Minmus Station 2 is lost in the climb](/ksp-ai-bridge-on-lmp/careers/01/minmus-station-2-lost/), the earlier flight
- [The craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/)
- [Space station](https://en.wikipedia.org/wiki/Space_station) on Wikipedia

## References

1. [Mission 118b: Minmus Station 3 reaches orbit of Minmus](/ksp-ai-bridge-on-lmp/careers/01/minmus-station-3-in-orbit/), the mission article.
2. [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/), with the Kerbal Space Program wiki page for every part.
