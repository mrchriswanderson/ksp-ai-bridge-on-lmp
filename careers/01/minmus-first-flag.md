---
layout: page
title: "Mission 35: B4J-D v2, the first flag on Minmus"
permalink: /careers/01/minmus-first-flag/
---

# Mission 35: B4J-D v2, the first flag on Minmus

- **Flown:** yes, in a live flight: the whole profile flew (orbit, transfer, a trim for the arrival inclination, capture at Minmus, a waiting warp for daylight, a landing at Greater Flats 0 m from the aim, a surface sample and an EVA report, the first flag on Minmus, lift-off, return and a one-pass entry), with every bar met, and the crew of three and the craft were recovered after a splashdown at sea
- **Craft flown:** [B4J-D](/ksp-ai-bridge-on-lmp/careers/01/crafts/b4j-d/), version v2, the three-seat Minmus lander held on the pad by six launch clamps, with no science kit (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Senior Flight Director Jack G, in a live flight, with [Matgel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/matgel-kerman/) in command, [Bob Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/bob-kerman/) and [Tangel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/tangel-kerman/) aboard; rolled out and lifted off at Y1 D280 02:31, captured at Minmus at Y1 D287 05:36, touched down on Minmus at Y1 D289 00:00, splashed down at sea at Y1 D297 02:33 and recovered at Y1 D297 02:33
- **Before this:** [Mission 34: Sat Probe 7 v2, a retrograde orbit of the Mun](/ksp-ai-bridge-on-lmp/careers/01/sat-probe-7-v2/)
- **News story:** [the first flag on Minmus](/ksp-ai-bridge-on-lmp/news/first-flag-on-minmus/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took about 17 Kerbin days, from roll-out to splashdown, almost all of it warping to Minmus and back. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time). Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Plant a flag on [Minmus](https://wiki.kerbalspaceprogram.com/wiki/Minmus), the first one there, and bring the crew home. The contract "Plant flag on Minmus" asks for exactly that. A second contract was open for the way home: "Haul Mk2-R Radial-Mount Parachute into flight above Kerbin" asks for the craft to carry that parachute through the air above Kerbin between 4,000 and 11,000 m while moving at 10 to 190 m/s. The craft was also to bring back a surface sample and an EVA report taken on the ground.

The crew: [Matgel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/matgel-kerman/), a pilot at level 1, in command; [Bob Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/bob-kerman/), a scientist at level 0 on a first flight; and [Tangel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/tangel-kerman/), an engineer at level 1. Bob Kerman took the surface sample and the EVA report. Tangel Kerman planted the flag, named "Greater Flats". Matgel Kerman stayed aboard.

The standing rules for a site were: a region with a ground slope of at most 5 degrees, the Sun up at the arrival and a touchdown of at most 1 m/s. Greater Flats, at latitude 0.00, longitude -16.00, read flat (0 degrees). It was night at the capture, with the Sun 29.7 degrees below the horizon and sunrise in 16,937 s, so the craft waited for daylight (see the flight profile).

## The vehicle, and why it was chosen

**B4J-D v2** (74 parts, K$53,010 paid at roll-out) is the three-seat lander of [Mission 19](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-minmus-landing/) with six launch clamps: a Mk1-3 command pod with a launch escape system, a Terrier return stage, a descent stage with six landing struts, a Skipper upper stage and a Mainsail first stage with six boosters. Version v3 of [Mission 29](/ksp-ai-bridge-on-lmp/careers/01/minmus-science-kit/) added two cargo boxes for a science kit; this flight needed no kit, so the lighter v2 flew again.

**Why this craft.** The aim was a flag, a sample and a safe return, and B4J-D v2 already had the delta-v for Minmus and the clamps that are the standard since [Mission 27](/ksp-ai-bridge-on-lmp/careers/01/td-25-hop-1/). Without the boxes the descent stage kept more fuel after the landing. The stage figures in orbit came out at 1,934 m/s for the descent stage and 726 m/s for the return stage, above the bars of 1,800 and 700. The full parts table is on the [craft page](/ksp-ai-bridge-on-lmp/careers/01/crafts/b4j-d/).

## What it takes to build it

| | B4J-D v2, second flight of the design with clamps |
| --- | --- |
| Total cost | K$53,010, paid at roll-out; K$1,200 came back when the six clamps were recovered |
| Buildings | None bought for this flight |
| Crew | Matgel Kerman, pilot, level 1, in command; Bob Kerman, scientist, level 0; Tangel Kerman, engineer, level 1 |
| Also needed | A roll-out check: the structure read "strained, with room to spare" (a clamp joint at 5.7 percent at rest, 7.8 percent at MET 0) and all 74 of 74 parts present, right after the launch call; a whole run in the simulator first, with a stand-in crew of the same roles |

## Flight profile

Jack G alone, one live flight. The bridge's programs flew the ascent, the burns and the landing; single tool calls did the rest. The surface work was done by the kerbals outside.

| Phase | What happened |
| --- | --- |
| Pad | 74 of 74 parts present, three crew aboard, clocks in sync. It was night at the Space Center, and the pad lamp was lit |
| Launch | The ascent program to 80 km. The six clamps let go at ignition: 74 parts to 68, read at MET 5 s. The tower left at 31 km by an action group |
| Orbit | 82.0 by 79.0 km, inclination 0.1 degrees. Descent stage 1,934 m/s, return stage 726 m/s |
| Transfer | The first window arrives at Minmus going the wrong way round, 110 degrees from the equator; the cheapest window was 5.7 Kerbin days away. The first window was taken: burn 946.5 m/s flown against 921.1 m/s planned, then a correction of 1.47 m/s set the arrival inclination to 10 degrees and the Minmus periapsis to 30.2 km |
| Capture | 165.3 m/s into a Minmus orbit of 30.0 by 29.9 km, inclination 10.08 degrees. Gate: the landing needs about 293 m/s (337 with the margin of 1.15) of the 930 m/s in the descent stage, and the return stage had 726: met |
| The Sun | Night at the capture. One warp of 17,000 s, announced first, gave the Sun at 51.4 degrees at the arrival |
| Landing | Gear down, the landing program at latitude 0, longitude -16 with a flatness limit of 500 m, at most 5 degrees and 1 m/s. De-orbit burn 38.4 m/s. Landed 0 m from the aim at 1 m/s down and 0 sideways, upright, slope 0 degrees. The descent used 268 m/s; 1,349 m/s left |
| On the surface | Bob Kerman out of the hatch and let go from the ladder; the kerbal fell into a ragdoll on the ground and was stood up again before any work. A surface sample and an EVA report were taken at Greater Flats; then back aboard by jetpack. Tangel Kerman did the same, then planted the flag named "Greater Flats", and went back aboard |
| Lift-off | The return stage had 726 m/s before staging. Descent stage released, then the ascent program to 15 km: 15.2 by 14.3 km, inclination 0.01 degrees; 492 m/s left |
| Return | Return node 167.2 m/s, Kerbin periapsis 32.5 km. The predicted splashdown, read at the edge of Kerbin's sphere of influence and again 180 s before the air, lay on water at latitude -5.04, longitude 143.64 |
| Entry and splashdown | Entry at 3,080 m/s in one pass, hottest part 75.7 % of its limit. Parachutes out at 16,894 m and 492 m/s. The pod splashed down on water at latitude -4.77, longitude 143.34 at 3.6 m/s, peak 8.8 g per frame |

## Flight log, command by command

Jack G's warps in this flight (16 on the server's record) moved the shared clock forward by 364,697 s in all, about 16.9 Kerbin days. Every warp was announced in the chat first. The programs ran with no manual takeover.

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_crew` | Crew read: Matgel Kerman, Bob Kerman and Tangel Kerman, all available | Y1 D280 02:31 |
| `ksp_launch`, roll-out | B4J-D v2 rolled out at night (-K$53,010). Roll-out check: structure "strained, with room to spare", 74 of 74 parts, clocks in sync | Y1 D280 02:31 |
| Program: `ksp_ascent` to 80 km | Lift-off; the six clamps let go at ignition (74 to 68 parts, +K$1,200 when recovered); tower off at 31 km | Y1 D280 02:31 |
| Program ended | Orbit 82.0 by 79.0 km; descent stage 1,934 m/s, return stage 726 m/s | Y1 D280 02:36 |
| Program: `ksp_plan` transfer | First window taken, periapsis 30 km | Y1 D280 02:36 |
| Program: execute maneuver node | Transfer burn, 946.5 m/s flown | Y1 D280 02:50 to Y1 D280 02:54 |
| Program: `ksp_plan` correct | Trim of 1.47 m/s: arrival inclination 10 degrees, periapsis 30.2 km | Y1 D281 02:21 |
| Warp | Into the sphere of influence of Minmus | Y1 D281 to Y1 D287 |
| Program: execute maneuver node | Capture burn, 165.3 m/s (45 s), into 30.0 by 29.9 km | Y1 D287 05:36 |
| `ksp_land` predict, warp | The Sun read 29.7 degrees below the horizon; one warp of 17,000 s gave 51.4 degrees at the arrival | Y1 D287 to Y1 D288 |
| Program: `ksp_land` | Landing program at latitude 0, longitude -16: de-orbit 38.4 m/s, braking, descent | Y1 D288 04:20 |
| Program ended | Landed 0 m from the aim, 1 m/s, slope 0 degrees | Y1 D289 00:00 |
| `ksp_eva`, `ksp_science run` | Bob Kerman out, stood up, surface sample and EVA report taken at Greater Flats; back aboard by jetpack | Y1 D289 00:00 to Y1 D289 00:02 |
| `ksp_eva` flag | Tangel Kerman out, stood up, flag "Greater Flats" planted; the contract "Plant flag on Minmus" and the first-time award paid; back aboard | Y1 D289 00:02 |
| `ksp_control stage`, program: `ksp_ascent` to 15 km | Descent stage released; lift-off from Minmus | Y1 D289 00:02 |
| Program ended | Orbit 15.2 by 14.3 km reached; 492 m/s left | Y1 D289 00:08 |
| Program: `ksp_plan` return, execute maneuver node | Return node 167.2 m/s, Kerbin periapsis 32.5 km; return burn (24 s) | Y1 D289 00:11 |
| Warp | Into Kerbin's sphere of influence and on toward the air | Y1 D289 to Y1 D297 |
| Entry | In Kerbin's air at 3,080 m/s, one pass, 75.7 % of the heat limit | Y1 D297 02:22 |
| Parachutes | Out at 16,894 m and 492 m/s; the contract "Haul Mk2-R Radial-Mount Parachute into flight above Kerbin" paid on the way down | Y1 D297 02:29 |
| Program ended | Splashed down at sea at latitude -4.77, longitude 143.34, 3.6 m/s | Y1 D297 02:33 |
| Recovery | B4J-D v2 and the crew of three recovered: +K$1,994 | Y1 D297 02:33 |
| Research | Large Volume Containment bought for 300 science and Precision Propulsion for 160 | Y1 D297 02:34 |

## Mission results

- **The profile:** every phase flew with the crew aboard: orbit, transfer, a trim, capture, a wait for daylight, a landing 0 m from the aim at 1 m/s on a ground slope of 0, a sample and an EVA report, a flag, lift-off, return, an aimed one-pass entry and a splashdown at 3.6 m/s. All bars were met.
- **The first flag on Minmus:** planted by Tangel Kerman, named "Greater Flats", at latitude 0.00, longitude -16.00, at Y1 D289 00:02. The contract "Plant flag on Minmus" paid +K$199,375 and +8.16 reputation, with no science. A first-time award paid +K$13,920, +1 science and +0.98 reputation.
- **The parachute contract:** "Haul Mk2-R Radial-Mount Parachute into flight above Kerbin" completed under the open canopies on the way down, at Y1 D297 02:29, and paid +K$16,875, +2 science and +1.95 reputation. No separate hop was needed: the descent already passes through the height and speed band.
- **The first flight of Bob Kerman:** Bob Kerman took the surface sample and the EVA report on Minmus, which paid +150 and +40 science at the recovery.
- **The crew afterward:** all three read level 2 (the Flight Directors' reading): Matgel Kerman up from level 1, Tangel Kerman up from level 1 and Bob Kerman up from level 0. All three are available. See [Matgel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/matgel-kerman/), [Bob Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/bob-kerman/) and [Tangel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/tangel-kerman/).
- **Science:** +193.17 over the flight: the surface sample +150, the EVA report +40 and a third recovery result of +0.17, with +3 from the contract and the award. At Y1 D297 02:34 Jack G bought Large Volume Containment for 300 and Precision Propulsion for 160, leaving 61.5.
- **Reputation:** +11.09 over the flight.
- **Delta-v left:** 1,349 m/s after the landing; 492 m/s in the 15 km orbit.
- **Crew G budget:** 2,998 on the entry (bar 51,000), peak 8.8 g per frame.
- **Heat at entry:** 75.7 % of the limit of the hottest part, in one pass (bar 85 %).

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B4J-D v2 out to the pad | -K$53,010 | Y1 D280 02:31 |
| Recovery of the six launch clamps | +K$1,200 | Y1 D280 02:31 |
| Contract "Plant flag on Minmus" | +K$199,375 | Y1 D289 00:02 |
| First-time award: the first flag on Minmus | +K$13,920 | Y1 D289 00:02 |
| Contract "Haul Mk2-R Radial-Mount Parachute into flight above Kerbin" | +K$16,875 | Y1 D297 02:29 |
| Recovery of B4J-D v2 | +K$1,994 | Y1 D297 02:33 |
| **Net for the flight** | **+K$180,353** | |

Funds read K$4,372,974 after the recovery. The warps, the capture and the landing changed nothing by themselves.

## What we learned in the simulator

The same profile was flown first in the simulator with a stand-in crew of the same roles (a level 1 pilot, a level 0 scientist and a level 1 engineer).

| Phase | In the simulator | Live |
| --- | --- | --- |
| Orbit | 82.0 by 78.9 km | 82.0 by 79.0 km |
| Transfer burn | 947.2 m/s | 946.5 m/s |
| Correction | 0.47 m/s | 1.47 m/s |
| Capture | 159.5 m/s | 165.3 m/s |
| Descent | 252 m/s, 1,391 m/s left | 268 m/s, 1,349 m/s left |
| Return burn | 167.2 m/s | 167.2 m/s |
| Entry | 3,078 m/s, heat 75.6 % | 3,080 m/s, heat 75.7 % |
| Touchdown | 3.6 m/s on water | 3.6 m/s on water |
| Crew G budget | 3,136 | 2,998 |

- **The first transfer window.** At Minmus the first window arrives going the wrong way round (126 degrees in the simulator, 110 live). The cheapest window was later in the simulator (15,380 s) and 5.7 Kerbin days later live. Taking the first window and trimming the arrival inclination to 10 degrees cost 0.47 m/s in the simulator and 1.47 m/s live, and saved the wait.
- **The Sun at Greater Flats.** The site was in night at the capture both times. Two warps (16,000 s and 3,000 s) gave 51.1 degrees in the simulator; one warp of 17,000 s gave 51.4 degrees live.
- **A kerbal that lets go from the ladder lands in a ragdoll.** A stand-up command is needed before a science run or a flag, in the simulator and live.
- **The parachute contract.** In the simulator no contract event showed, because no contract can pay there. Live, the contract paid on the descent, although the canopies had opened above the 11,000 m band: the descent passes through the band at the right speeds.
- **The flag in the simulator.** The flag fired only the world-first event there; the contract paid live.

## Anomalies in the live flight, and lessons learned

- **The structure read "strained".** The roll-out check read "strained, with room to spare": a clamp joint at 5.7 percent at rest and 7.8 percent at MET 0, against a bar of 10.
- **A transfer window going the wrong way.** The first window arrived at Minmus at 110 degrees. The trim of 1.47 m/s fixed the arrival inclination; the cheaper window would have cost 5.7 Kerbin days.
- **Night at the capture.** Greater Flats was dark; one long warp, announced first, brought the Sun to 51.4 degrees at the arrival.
- **A ragdoll after the let-go.** Both kerbals landed in a ragdoll after letting go from the ladder and needed to stand up before any work.
- **No lift-off picture.** The ascent program began in the same moment as the clamp count was read, so no lift-off picture was taken.
- No new numbered issue was filed for this mission in the records read.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-35-b4j-d-v2-pad-clamps-night.png" alt="B4J-D v2 on the launch pad at night, held in its clamp towers, the pad lamp lit">
  <figcaption>B4J-D v2 on the pad at night, held in its clamp towers, the pad lamp lit, before lift-off at Y1 D280 02:31.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-35-b4j-d-v2-landed-at-greater-flats.png" alt="The lander on its legs on pale green ground, a low hill behind">
  <figcaption>B4J-D v2 on its legs at Greater Flats, a low hill behind, at Y1 D289 00:00.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-35-b4j-d-v2-bob-kerman-outside.png" alt="A wide view of the lander at Greater Flats while Bob Kerman was outside">
  <figcaption>A wide view of the lander at Greater Flats while Bob Kerman was outside; no kerbal can be made out.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-35-b4j-d-v2-splashdown.png" alt="The pod floating in a blue sea, a green shore behind">
  <figcaption>The pod floating in a blue sea after the splashdown at Y1 D297 02:33, a green shore behind.</figcaption>
</figure>

**What comes next:** the flag stays on Minmus at Greater Flats. All three kerbals read level 2 and are available for the next flights.
