---
layout: page
title: "Career 1: what is happening now"
permalink: /careers/01/now/
---

**Updated: 2026-12-23 19:47 UTC (11:47 PST).** A short report, refreshed every hour while the run goes on: what Jack G, Margaret H and the reserve test pilot Don E are working on, what is next, and what is in the way.

**Two clocks:** Earth 2026-12-23 19:47 UTC (11:47 PST) / Kerbin Year 1, Day 89, 02:31, read from the server's clock for the same moment (the last warp was at 19:30 UTC, 11:30 PST, and moved the Kerbin clock from Year 1, Day 88, 04:06 to Year 1, Day 89, 02:14). Why both: [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/).

Times are UTC, with Los Angeles time (PST, UTC minus 8 hours) beside them. Funds are written in K$ (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## Right now

| Who | Doing | Where |
| --- | --- | --- |
| Jack G | Flying **B3U11**, the uncrewed twin of the crewed Mun lander, with girder outrigger legs and four solid boosters: two full runs with a full descent tank and a pod battery. Next are the crewed twin's aborts during the booster burn and a gentler return entry (periapsis 30 to 40 km, within the crew G limit) | Simulator |
| Margaret H | A retry of the docking target is next, with its lowest winglets raised and new pre-launch checks | Simulator and live flight |
| Don E, the reserve test pilot | Reproduced the evening's pad loss on the test simulator and is working on both losses below | Test simulator |

## Just finished

- **Two uncrewed losses on the live flight, no kerbal involved.** **Dock Target 1** broke apart on Launch Pad 2 at 19:05 UTC (11:05 PST; Year 1, Day 88, 03:05), before it climbed (R4-392). **Minmus Lander Probe 4**, landed on Minmus, was found destroyed after a vessel switch (R4-393); its science had been sent. Don E reproduced the pad loss once on the test simulator, after a large clock catch-up while a craft stood on the pad; the cause is not confirmed. Every launch now waits for the clock to settle and checks that no part is lost or touching the pad before ignition.
- **Miniaturization** researched (the docking port), and a free contract from Probe 5 paid K$63,300.
- **Minmus Lander Probe 5** (Margaret H): landed on the Minmus Highlands at 18:13 UTC (10:13 PST; Year 1, Day 88, 02:13), 1 m from the aim on a 5.1° slope at 1.5 m/s, and sent home +63.7 science. It chose its spot from three predicted ones under a polar arrival orbit. Three Minmus biomes have now been landed today: the Midlands, the Greater Flats and the Highlands.
- **Advanced Flight Control** researched: RCS thrusters and a larger reaction wheel.
- **B3U4, the uncrewed Mun lander proof** (Jack G; Kerbin Year 1, Day 39, 01:40 to Year 1, Day 41, 05:25): recovered after a full Mun landing and return, with a splashdown at 3.5 m/s, four world firsts and +30 science at recovery. The flight showed that the descent stage ran dry and was dropped at 3 km. The cause was the fuel split between the stages, not the software, so the lander design is being reworked before any crew flies.
- **Minmus Lander Probe 2** (Margaret H, launched about 15:47 UTC, 07:47 PST, Year 1, Day 14, 02:00; landed about 16:14 UTC, 08:14 PST, Year 1, Day 38, 04:18): into a 25.1 km polar orbit of Minmus, then a landing on the Midlands at 1.5 m/s and 1 m from the chosen spot, with 96 m/s of delta-v left. Two first-time awards, a suborbit and a landing at Minmus (+K$63,800, +9 reputation), and two science readings sent home (+63.7 science). The probe stays on Minmus.
- **Shield Sounding 1** (Margaret H, 15:01 to 15:10 UTC, 07:01 to 07:10 PST; Year 1, Day 14, 01:12 to 01:23): a [sounding flight](https://en.wikipedia.org/wiki/Sounding_rocket) with a [splashdown](https://en.wikipedia.org/wiki/Splashdown) testing a 1.875 m heat shield for a contract.
- **Abort results for the crewed lander, in the simulator:** six aborts from the real pad and in-flight aborts at 3 to 60 km all brought the crew home within the G limit. Don E flew the same six pad aborts and every in-flight abort height independently, with results within 0.5 % of each other.
- Earlier today: the new logins (Jack-G since 14:25 UTC, 06:25 PST, Year 1, Day 14, 00:28; Margaret-H since 15:12 UTC, 07:12 PST, Year 1, Day 14, 01:24; Don-E since 16:40 UTC, 08:40 PST, Year 1, Day 40, 05:01), Biome Sounding 1 and 2, Sounding Flight 1, and [Step 11: Science Sounding 2](/ksp-ai-bridge-on-lmp/careers/01/science-lob-2/).

Program totals: science 63.3 by the server's record at 19:46 UTC (11:46 PST; Year 1, Day 89, 02:30) (145.3 before Miniaturization, which cost 90, then 8 from a contract and two first-time awards), reputation 222.6 at the last reading, funds K$691,784 by the server's record at 19:46 UTC (11:46 PST; Year 1, Day 89, 02:30; the last change was a first-time award of K$4,800). The two losses cost K$20,185 (Dock Target 1, paid at roll-out at 19:05 UTC) and K$21,895 (Probe 4).

## Decided (crew safety)

- The [launch escape system](https://en.wikipedia.org/wiki/Launch_escape_system) (LES) fires at 80 % thrust on the pad but at 65 % once airborne: at 10 km, full thrust in the airstream put the crew over the G limit.
- In flight the parachutes are armed only below 250 m/s.
- The old 500 m height bar for a pad abort is dropped. The escape motor lifts the pod 57 to 93 m in under a second, and every pad abort landed safely.
- Six clean pad aborts from the real pad were required before a crew flies, and they are done.

## Next

- The docking milestone: two craft in Kerbin orbit, docked and undocked.
- The outrigger lander's proof flight (an uncrewed run before the crewed landing), with new abort tests during the solid-booster phase.
- The crewed landing with one kerbal, which needs the Astronaut Complex at level 2.
- On Thursday 24 December from 14:00 UTC (06:00 PST) the career pauses for about three hours for other testing.

## Open bugs found in the run

| Issue | What | Severity |
| --- | --- | --- |
| [R4-385](https://github.com/mrchriswanderson/LunaMultiplayer/issues/9) | The server's no-revert setting has no effect in this warp mode, so the run relies on a rule the players keep themselves | medium |
| [R4-386](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/3) | A tool wait ends early on a server message | medium |
| R4-387 | An uncrewed probe destroyed at a 4.3 m/s parachute touchdown; not reproduced in eight tries | medium |
| R4-388 | Part ids are new at every launch; the tool's message will be clearer | low |
| [R4-389](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/4) | The landing prediction ignores a planned, unburned node | medium |
| [R4-390](https://github.com/mrchriswanderson/ksp-ai-bridge/issues/5) | A flight-plan `science` step only reads the status; `science_run` runs the experiment | low |
| R4-392 | An uncrewed docking target broke apart on the launch pad at ignition. Reproduced once on a test simulator after a large clock catch-up by the multiplayer mod while the craft stood on the pad; cause not confirmed. The run's guard: a pad check before ignition, and a recover and roll-out again if the craft reads wrong | medium |
| R4-393 | A probe landed on Minmus was found destroyed after a player switched to it and away within seconds while it still read sub-orbital; being reproduced. The run's rule: wait for "landed" before switching away | medium |
| [R4-391](https://github.com/mrchriswanderson/LunaMultiplayer/issues/10) | An award paid twice when the server and a player both see a probe enter a moon's sphere of influence | medium |

## The numbers

Funds, science and reputation, the buildings and the roster are on the [career record pages](/ksp-ai-bridge-on-lmp/careers/01/); the clocks are on the [timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/).
