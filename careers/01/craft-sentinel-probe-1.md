---
layout: page
title: "Sentinel Probe 1"
permalink: /careers/01/crafts/sentinel-probe-1/
---

**Sentinel Probe 1** is a 44-part uncrewed probe stack of about 249 metric tons at roll-out, built to carry a SENTINEL infrared telescope into a circular orbit of the Sun: a Mammoth first stage and a Rhino second stage under a closed fairing, with a small probe on top that has the telescope on its core. Directed in a live flight by Flight Director Margaret H, it was held by four launch clamps, lifted off at Y4 D287 01:36, was put into a near-circular orbit of the Sun, announced at Y5 D52 00:44, and completed two telescope contracts, one at Y4 D337 00:17 and one at Y5 D105 01:36, for +K$157,860.11 net. The probe stays in orbit of the Sun. The design flew a second time in [Mission 128](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1b/), directed by Margaret H with no one aboard: it lifted off at Y6 D19 01:42 and left Kerbin's sphere at Y6 D21 00:38 for an orbit of the Sun of 5.66 by 13.40 million km, for the contract to map asteroids, which was completed (by its file at Y8 D206 03:01) and paid at Y8 D207 02:03. The server names that vessel "Sentinel Probe 1B".

| Sentinel Probe 1 | |
| --- | --- |
| Function | Uncrewed probe stack for the SENTINEL telescope contracts: an escape from Kerbin, a cruise and a circular orbit of the Sun, with the telescope switched on |
| Version | v1, with four launch clamps |
| Country of origin | Kerbin (Kerbal Space Center) |
| Mass | About 249 metric tons at roll-out (248.6 metric tons from the build tool in the simulator) |
| Parts | 44; 40 after the four launch clamps let go |
| Cost | K$113,877.38, paid at roll-out |
| Delta-v | 10,147 m/s in a vacuum on the pad by the build tool: 3,267 m/s for the Mammoth stage, 3,536 m/s for the Rhino stage and 3,345 m/s for the probe; from a low orbit of Kerbin 6,792 m/s (the build tool's reading in the simulator) and 6,789 m/s (the Flight Director's file) |
| Crew | None |
| Launch site | [Launch Pad](https://wiki.kerbalspaceprogram.com/wiki/Launch_Pad) |
| Launch history | 2 live flights (rolled out Y4 D287 01:35 and Y6 D19 01:41), rehearsals in the simulator |
| Outcome | Success: a circular orbit of the Sun of 11,347,612.5 by 11,347,529.2 km at inclination 0.0 by the server, 5,451 m/s left by the Flight Director's file, two contracts paid; net +K$157,860.11. The second flight, [Mission 128](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1b/), is complete: in its working orbit of the Sun at 5.6568 by 5.6575 million km; the asteroid-mapping contract was completed (by its file at Y8 D206 03:01) and its reward of +K$2,344,107.05, +60 science and +4.67 reputation was paid at Y8 D207 02:03 |
| Flown in | [Mission 111: Sentinel Probe 1 reaches a solar orbit and completes two telescope contracts](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1-solar-orbit/) and [Mission 128: Sentinel Probe 1 flies again and leaves Kerbin for the asteroid-mapping contract](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1b/) |

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-111-sentinel-probe-1-in-sun-orbit.png" alt="The probe lit by the Sun, with its solar panels and the telescope">
  <figcaption>Sentinel Probe 1 in orbit of the Sun, lit, with its panels and the telescope, about Y5 D52 00:44 onward. There is no picture of it on the pad.</figcaption>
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

Two contracts asked for a SENTINEL infrared telescope in orbit of the Sun: one to detect comets and one to map ten asteroids that threaten Kerbin, the second with an orbit of the Sun of about 11.3 million km above the surface at inclination 0, within 7 percent. The telescope is a part that maps the asteroids and comets that pass near Kerbin's orbit, and it starts only from an orbit of the Sun. Junior Flight Director Don E worked out the craft in the simulator: the telescope, a probe small enough to carry it, and the launcher the program already used for its Eve probes, with fuel for an escape from Kerbin and a circular orbit at the low point of the orbit of the Sun, about 1,350 m/s.

## Design

The stack, from the top:

- **The probe,** 9 parts on and around the core: an OKTO probe core with the SENTINEL Infrared Telescope on its top, an inline reaction wheel, a Z-1k battery bank, an FL-T400 tank, a Terrier engine, two OX-4L solar panels and a Communotron 88-88 dish. The telescope has a mounting node only at its bottom, so it cannot be the root of a craft and nothing can stack under it: the core is the root and the telescope sits on the core's top.
- **A TD-25 decoupler** below the probe, then a large reaction wheel module.
- **Fairing:** a closed shell over the probe and the telescope, with an adapter from 2.5 m to 3.75 m under it. A bare telescope on top made the stack unstable in the climb, and the closed fairing fixes that.
- **Second stage:** a Kerbodyne S3-3600 tank, two Z-400 batteries on its side and a Rhino engine, which finishes the orbit.
- **First stage:** a TD-37 decoupler, nine more S3-3600 tanks and a Mammoth engine.
- **Fins and clamps:** twelve Basic Fins and four TT18-A launch clamps, staged with the Mammoth so that they let go at ignition.

The stages, in order: the Mammoth and the clamps; the TD-37 and the Rhino; the fairing; the TD-25 and the Terrier.

| Part | Count | Role |
| --- | --- | --- |
| OKTO probe core | 1 | Flies the probe |
| SENTINEL Infrared Telescope | 1 | Maps asteroids and comets from an orbit of the Sun |
| Inline reaction wheel | 1 | Turns the probe |
| Z-1k battery bank | 1 | Stores charge |
| FL-T400 fuel tank | 1 | The probe's fuel |
| LV-909 Terrier | 1 | The probe's engine |
| OX-4L solar panel | 2 | Power; extended after the parking orbit |
| Communotron 88-88 antenna | 1 | Radio to Kerbin; extended after the parking orbit |
| TD-25 decoupler | 1 | Lets the probe go |
| Advanced Reaction Wheel Module, Large | 1 | Turns the stack in the coast |
| AE-FF2 fairing | 1 | Covers the probe and the telescope in the climb |
| ADTP-2-3 adapter | 1 | Joins the 3.75 m tanks to the 2.5 m fairing |
| Kerbodyne S3-3600 tank | 10 | Fuel, one for the second stage and nine for the first |
| Z-400 battery | 2 | Charge for the launcher |
| Kerbodyne KR-2L+ Rhino | 1 | The second stage: the orbit and the escape |
| TD-37 decoupler | 1 | Stage separation |
| S3 KS-25x4 Mammoth | 1 | The climb |
| Basic Fin | 12 | Keeps the stack stable in the climb |
| TT18-A launch clamp | 4 | Holds the stack on the pad |

Notes from the design:

- **The telescope is 0.1 metric tons and K$4,500,** by the build tool in the simulator.
- **The build tool warned "barely stable"** with a stability margin of 0.46 m at Mach 0.5. It flew with the climb settings of the Eve probes plus a changed turn shape.
- **The panels and the dish do not open by themselves** and are extended after the parking orbit, and the probe core is put to hibernate before each long warp.
- **The telescope's start is refused in an orbit of Kerbin** with the words "needs to be activated on a solar orbit" and is accepted in an orbit of the Sun.

## Testing and outcomes

### Simulator

| Try | What | Result |
| --- | --- | --- |
| The stack to an orbit of the Sun, Don E | The climb to 84 by 81 km, an escape burn timed by moving the node, a warp of 4.85 million seconds and a circular orbit at 11.527 million km | 6,792 m/s in a low orbit of Kerbin; an escape of 968.2 m/s and a circular orbit of 377.4 m/s, 1,345.6 m/s in all, with 5,446 m/s left; the telescope read "Mapping Kerbin" |
| A stand-in probe, Margaret H | A probe of 5.8 metric tons and 3,939 m/s from the same low orbit, to the contract's orbit | 1,328.7 m/s in all (953.2 and 375.5); 11,407,025 by 11,406,853 km, inside every bar |
| Tracking on against off, Don E | Two runs of 20 days from one start, counting new objects in the list of untracked objects | 4 new with tracking on and 3 with it off; no clear difference |

### Live flight

Margaret H rolled the stack out at Y4 D287 01:35 for K$113,877.38 and launched at Y4 D287 01:36, the four clamps letting go (+K$800 from the server). After a climb to 83.6 by 80.9 km at inclination 0.07 with 6,789 m/s left, an escape burn of 950.1 m/s timed by moving the node over one orbit of Kerbin, and a warp of 168,209 s to the sphere of the Sun, the telescope's tracking was started. A cruise of about 3.97 million seconds in four parts brought the probe to the low point of its orbit, where a burn of 388.4 m/s made the orbit circular, 11,347,612.5 by 11,347,529.2 km at inclination 0.0 by the server, with 5,451 m/s left by the Flight Director's file. The comet contract completed during the cruise at Y4 D337 00:17, and the mapping contract after warps of 100,000 s at Y5 D105 01:36. The flight made 28 warps, 5,268,423.5 s in all.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling the stack out to the pad | -K$113,877.38 | Y4 D287 01:35 |
| Four launch clamps recovered | +K$800 | Y4 D287 01:36 |
| Comet-detection contract | +K$70,125.00 | Y4 D337 00:17 |
| Telescope mapping contract | +K$200,812.49 | Y5 D105 01:36 |
| **Net of the flight** | **+K$157,860.11** | |

Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)). The mission page has the whole record: [Mission 111](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1-solar-orbit/).

**Second flight, Mission 128.** Directed by Flight Director Margaret H, with no one aboard. After a warp of 183,959.9 s at the Space Center to time the launch, the craft rolled out at Y6 D19 01:41 for the same K$113,877.38, with 44 parts, four launch clamps and 248.6 t (Margaret H's figures), and lifted off at Y6 D19 01:42; the four clamps were recovered for K$800.00. By the server's file it reached an orbit of Kerbin of 85.3 by 80.6 km. The burn to leave Kerbin was 1,635 m/s at Y6 D19 02:01 (Margaret H's figure); by Margaret H's account the planned burn was raised a little so that the low point of the orbit of the Sun comes out at 5.66 million km, inside the band the new asteroid-mapping contract asks for. The probe left Kerbin's sphere at Y6 D21 00:38 and is in orbit of the Sun at 5.66 by 13.40 million km at an inclination of 2.0, named "Sentinel Probe 1B" by the server. Margaret H came back at Y6 D33 03:22 and moved the clock forward in six warps, 2,271,372.1 s in all, to the low point of the orbit, at Y6 D138, with the probe watched all the way; at Y6 D138 04:33 the probe is about 2,000 s before its burn, with its nose cover dropped, two solar panels open and the electricity at 1,354 of 1,810 after the long coast on batteries (Margaret H's account). One more warp of 1,856.8 s brought the probe to the burn, and two burns of 2,050 and 502 m/s (Margaret H's figures) at about Y6 D138 05:05 made the orbit a near-circle: by the server's file "Sentinel Probe 1B" is in an orbit of the Sun of 5.6568 by 5.6575 million km at an inclination of 2.0, and by Margaret H's account the telescope is switched on. The probe is in its working orbit and the mapping has begun; the mapping of the 15 asteroids ran by itself over the Kerbin days that followed. Margaret H left at Y6 D138 05:07. The asteroid-mapping contract was completed (by its file at Y8 D206 03:01; no flight belongs to the completion, the telescope did its work while the clock ran) and its reward, +K$2,344,107.05, +60 science and +4.67 reputation, was paid at Y8 D207 02:03: K$3,703,007.05 in all with the advance. The mission's net is -K$113,077.38 for the flights and +K$2,231,029.67 with the reward (+K$3,589,929.67 with the advance). No picture of the departure exists. See [Mission 128](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1b/).

## Fate

The probe is in a near-circular orbit of the Sun, 11,347,612.5 by 11,347,529.2 km at inclination 0.0 by the server, and stays there with its telescope on, by the Flight Director's statement. It is not recovered. The second probe, "Sentinel Probe 1B" of [Mission 128](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1b/), is in orbit of the Sun at 5.66 by 13.40 million km and is not recovered.

## Versions

| Version | Date | Change | Flights |
| --- | --- | --- | --- |
| v1 | Y4 D287 | First version: 44 parts, four launch clamps, a telescope probe on a Mammoth and Rhino launcher. Craft file: [Sentinel-Probe-1-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Sentinel-Probe-1-v1.craft) | 2 live ([Mission 111](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1-solar-orbit/) and [Mission 128](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1b/), the second complete, its contract paid), rehearsals in the simulator |

Later versions will be listed here, each with its own craft file.

## See also

- [Mission 111: Sentinel Probe 1 reaches a solar orbit and completes two telescope contracts](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1-solar-orbit/), the mission article
- [Eve Stack 2 and Eve Stack 3](/ksp-ai-bridge-on-lmp/careers/01/crafts/eve-stacks-2-and-3/), probes on the same launcher family
- [The craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/)
- [Space telescope](https://en.wikipedia.org/wiki/Space_telescope) and [Heliocentric orbit](https://en.wikipedia.org/wiki/Heliocentric_orbit) on Wikipedia

## References

1. [Mission 111: Sentinel Probe 1 reaches a solar orbit and completes two telescope contracts](/ksp-ai-bridge-on-lmp/careers/01/sentinel-probe-1-solar-orbit/), the mission article.
2. [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/), with the Kerbal Space Program wiki page for every part.
3. Craft file: [Sentinel-Probe-1-v1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Sentinel-Probe-1-v1.craft). Save it as `Sentinel Probe 1.craft` in your save's `Ships/VAB` folder.
