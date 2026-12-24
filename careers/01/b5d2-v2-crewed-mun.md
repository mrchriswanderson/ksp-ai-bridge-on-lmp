---
layout: page
title: "Mission 28: B5D2 v2, the first crew of three on the Mun"
permalink: /careers/01/b5d2-v2-crewed-mun/
---

# Mission 28: B5D2 v2, the first crew of three on the Mun

- **Flown:** yes, in a live flight: the whole profile flew (orbit, transfer, capture at the Mun, a wait for the Sun, a landing at East Crater 0 m from the aim, two kerbals out on the surface, a flag, a surface sample, lift-off, return and an aimed one-pass splashdown at sea) with every bar met, and the crew of three and the craft were recovered
- **Craft flown:** [B5D2](/ksp-ai-bridge-on-lmp/careers/01/crafts/b5d2/), version v2, held on the pad by six launch clamps (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Senior Flight Director Jack G, in a live flight, with [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/) in command, [Nelfield Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/nelfield-kerman/) and [Tangel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/tangel-kerman/) aboard; rolled out and lifted off at Y1 D251 01:41, touched down on the Mun at Y1 D255 03:33, splashed down at Y1 D257 05:10 and recovered at Y1 D257 05:10
- **Before this:** [Mission 27: TD-25 Hop 1, the first launch held by clamps](/ksp-ai-bridge-on-lmp/careers/01/td-25-hop-1/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took about 6.6 Kerbin days, from lift-off to splashdown, much of it warping and waiting for the Sun. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time). Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Fly the three-seat Mun lander with a crew for the first time, land it in daylight on a flat, untouched region of the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun), put two kerbals on the surface, plant a flag, take a surface sample and bring all three home. The uncrewed version had flown the same profile at [Mission 26](/ksp-ai-bridge-on-lmp/careers/01/b5d2-u-mun-proof/), and the crewed flight came only after that proof.

The program rule gave the seats: the first crewed flight of a new craft goes to the most experienced pilot, so Jebediah Kerman, a level 2 pilot, took command. The seats beside the pilot go to the least-experienced astronauts, so Nelfield Kerman, a scientist, and Tangel Kerman, an engineer, both level 0 on a first flight, filled them. Jebediah Kerman stayed aboard on the Mun; Nelfield Kerman took the surface sample and the EVA report, and Tangel Kerman planted the flag "Jack-G East Crater site" at latitude 0.00, longitude 80.00. One contract was open for the surface: "Plant flag on The Mun"; a second, "Science data from surface of The Mun", paid at the recovery.

The standing rules for a site were: a region not visited before, a ground slope of at most 5 degrees for this craft, the Sun up at the arrival, a touchdown of at most 1 m/s as set for this craft, and the craft standing for 60 seconds. East Crater, at latitude 0, longitude 80, was the one flat untouched equatorial region found in the simulator (slope 0.8 degrees). The other two candidates, the Highlands at latitude 10 and the Northeast Basin at latitude 30, would have cost more plane change.

## The vehicle, and why it was chosen

**B5D2 v2** (74 parts, 149.64 metric tons, K$56,579 paid at roll-out) is the three-seat lander [B5D2](/ksp-ai-bridge-on-lmp/careers/01/crafts/b5d2/) with six launch clamps added to the 68-part design: a Mk1-3 command pod with a launch escape system, a Terrier pod stage, a descent stage with six landing struts, a Skipper upper stage and a Mainsail first stage with six boosters. The crewed pod is 0.28 metric tons heavier than the probe-core B5D2-U, so the stage figures in orbit are a little lower. The stage table from the build tool gave 1,184 m/s (Mainsail and boosters), 445 (Mainsail alone), 1,582 (Skipper), 2,654 (descent stage) and 1,096 (pod stage). The full parts table is on the craft page.

**Why this craft.** B5D2-U had met every bar with margin. Launch clamps had been the standard since [Mission 27](/ksp-ai-bridge-on-lmp/careers/01/td-25-hop-1/), so the crewed flight flew v2, the version with clamps, which had climbed to orbit and passed a pad abort in the simulator. The clamps are the one change from the version proven at Mission 26.

## What it takes to build it

| | B5D2 v2, first flight |
| --- | --- |
| Total cost | K$56,579, paid at roll-out; K$1,200 came back when the six clamps were recovered |
| Buildings | None bought for this flight; Launch Pad level 3 was already in place |
| Crew | Jebediah Kerman, pilot, level 2, in command; Nelfield Kerman, scientist, level 0; Tangel Kerman, engineer, level 0 |
| Also needed | A roll-out check: the structure read "sound" (worst part 5.1 percent, a clamp at rest) and all 74 of 74 parts present, right after the launch call; a whole run in the simulator first |

## Flight profile

Jack G alone, one live flight. The bridge's programs flew the ascent, the burns and the landing; single tool calls did the rest. The two kerbals on the surface did the walks.

| Phase | What happened |
| --- | --- |
| Pad | 74 of 74 parts present, structure "sound" (worst 5.1 percent, a launch clamp at rest), clocks in sync, no jump in the 15 s before ignition. Escape system at 80 % thrust on the pad, 65 % after lift-off |
| Launch | `ksp_launch` with the ascent program to 80 km and a nose-off guard of 15 degrees (4.4 degrees at the 30 km reading, no abort). The six clamps let go at ignition: 74 parts to 68 and nothing else lost. Worst joint 1.3 percent in flight at 2.43 g, peak dynamic pressure 34.18 kPa, hottest part 68 % of its limit. The tower left at 30.5 km |
| Orbit | 79.7 by 78.5 km, inclination 0.09 degrees. Descent stage 2,411 m/s, pod stage 1,257 m/s |
| Transfer | Node 856.6 m/s, 897.4 flown, a trim of 0.18 m/s; Mun periapsis 30.2 km |
| Capture | 275.6 m/s (93 s) into a Mun orbit of 30.3 by 30.2 km, inclination 2.25 degrees. Gate: descent stage 1,238 m/s, pod stage 1,257 m/s |
| The Sun | East Crater was dark on arrival (the Sun 66.9 degrees below the horizon). A warp of 4,000 s and a second reading gave 80.9 degrees below, falling at 0.00254 degrees per second; one warp of 52,000 s brought the Sun to 28.5 degrees above the horizon at the arrival, rising |
| Landing | Gear down, `ksp_land` at latitude 0, longitude 80 with a flatness limit of 500 m, at most 5 degrees and 1 m/s: de-orbit burn 48.2 m/s; landed at latitude -0.0001, longitude 80.0000, 3,049 m above sea level, 0 m from the aim, 1 m/s down and 0 sideways, tilt 3.4 degrees, slope 0.8 degrees, first contact a landing strut. The descent used 808 m/s; 1,639 m/s left (descent stage 382, pod stage 1,257) |
| On the surface | Crew report taken in the pod. Nelfield Kerman out of the hatch: let go, waited until grounded, jetpack to a landing strut, surface sample, walk of 25 m east, back aboard by jetpack. Tangel Kerman out the same way: flag planted, walk of 25 m south, back aboard by jetpack. Jebediah Kerman stayed aboard. No dialog on boarding |
| Lift-off | Descent stage released (parts 41 to 15, read first), then `ksp_ascent` to 20 km: 20.3 by 19.3 km, inclination 0.39 degrees. The pod stage used 615 m/s and had 642 m/s left |
| Return | `ksp_plan` return node 322.8 m/s, flown 322.9; 319 m/s left. At the edge of Kerbin's sphere of influence the predicted landing fell on desert, so a correction of 13.7 m/s moved it to water near longitude -104.5; Kerbin periapsis 33.6 km |
| Entry and splashdown | The prediction was read again 180 s before the air. Entry at 2,980 m/s in one pass, hottest part 71.6 % of its limit, parachutes out at 16,902 m and 492 m/s (2.3 g), fully out at 100 m/s and 996 m, 3.3 m/s on the open canopies. Splashed down at latitude -0.634, longitude -105.035 at 3.1 m/s, peak 8.22 g per frame |

## Flight log, command by command

Jack G's warps in this flight (33 on the server's record, 17 of them shorter than 60 s) moved the shared clock forward by 138,841 s in all, about 6.4 Kerbin days. Every warp was announced in the chat first. The program ran its programs and no manual takeover.

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_crew` | Crew read: Jebediah Kerman, Nelfield Kerman and Tangel Kerman all available | Y1 D251 01:40 |
| `ksp_launch`, roll-out | B5D2 v2 rolled out (-K$56,579). Roll-out check: structure "sound", 74 of 74 parts, clocks in sync. Escape system at 80 % | Y1 D251 01:41 |
| Program: `ksp_ascent` to 80 km | Lift-off; the six clamps let go at ignition (74 to 68 parts, +K$1,200 when recovered); tower off at 30.5 km | Y1 D251 01:41 |
| Program ended | Orbit 79.7 by 78.5 km; descent stage 2,411 m/s, pod stage 1,257 m/s | Y1 D251 01:59 |
| Program: execute maneuver node | Transfer burn, node 856.6 m/s, flown 897.4 m/s | Y1 D251 02:11 to Y1 D251 02:16 |
| Trim | 0.18 m/s; Mun periapsis 30.2 km | Y1 D251 02:26 |
| Warp | To the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence) | Y1 D251 to Y1 D252 |
| Program: execute maneuver node | Capture burn, 275.6 m/s (93 s), into 30.3 by 30.2 km | Y1 D252 05:18 to Y1 D252 05:19 |
| `ksp_land` predict, warps | Two Sun readings and a warp of 4,000 s, then one warp of 52,000 s: the Sun 28.5 degrees up at the arrival | Y1 D252 to Y1 D255 |
| Program: `ksp_land` | Landing program from latitude 0, longitude 80: de-orbit 48.2 m/s, braking, descent | Y1 D255 02:53 |
| Program ended | Landed at latitude -0.0001, longitude 80.0000, 0 m from the aim, 1 m/s, slope 0.8 degrees | Y1 D255 03:33 |
| `ksp_science run`, `collect` | Crew report taken and collected in the pod | Y1 D255 03:33 |
| `ksp_eva` | Nelfield Kerman out of the hatch, jetpack to a landing strut, surface sample and EVA report taken, a walk of 25 m east, back aboard | Y1 D255 03:33 to Y1 D255 03:37 |
| `ksp_eva` flag | Tangel Kerman out the same way, flag planted, named "Jack-G East Crater site", at latitude 0.00, longitude 80.00; a walk of 25 m south, back aboard | Y1 D255 03:35 |
| Contract | "Plant flag on The Mun" completed: +K$137,500, +12.84 reputation, no science | Y1 D255 03:35 |
| `ksp_control stage` | Descent stage and legs released; parts 41 to 15 | Y1 D255 03:37 |
| Program: `ksp_ascent` to 20 km | Lift-off from the Mun; orbit 20.3 by 19.3 km reached | Y1 D255 03:37 to Y1 D255 03:42 |
| Program: execute maneuver node | Return burn, 322.8 m/s (33 s), flown 322.9 | Y1 D255 04:16 to Y1 D255 04:17 |
| Warp | Into Kerbin's sphere of influence | Y1 D255 |
| Program: `ksp_plan` correct | Aim moved from desert to water near longitude -104.5: 13.7 m/s | Y1 D255 05:45 |
| Program: `ksp_land`, no de-orbit | Landing program started; the stages below the parachutes dropped before the air | Y1 D257 |
| Entry | In Kerbin's air at 2,980 m/s, one pass, 71.6 % of the heat limit | Y1 D257 05:00 |
| Parachutes | Out at 16,902 m and 492 m/s (2.3 g); open at 3.3 m/s | Y1 D257 05:00 to Y1 D257 05:08 |
| Program ended | Splashed down at latitude -0.634, longitude -105.035, 3.1 m/s | Y1 D257 05:10 |
| Recovery | B5D2 v2 and the crew of three recovered: +K$5,776; contract "Science data from surface of The Mun" completed | Y1 D257 05:10 |
| Research | Aviation bought for 45 science | Y1 D257 05:11 |

## Mission results

- **The profile:** every phase flew: orbit, transfer, capture, a wait for the Sun, a landing 0 m from the aim at 1 m/s on a 0.8 degree slope, two kerbals out on the surface, a flag, lift-off to a 20 km orbit, return, an aimed one-pass entry, splashdown at sea and recovery. All bars were met.
- **The first crew of three on the Mun:** the first time three kerbals flew to the Mun together, and the first flight to the Mun for two of them.
- **The crew afterward:** Nelfield Kerman and Tangel Kerman read level 1 after the flight (the Flight Directors' reading); Jebediah Kerman stays level 2. All three are available. See [Jebediah Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/jebediah-kerman/), [Nelfield Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/nelfield-kerman/) and [Tangel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/tangel-kerman/).
- **No first-time award:** the landing, the walk and the flag on the Mun were all done at [Mission 14](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-mun-landing/), and a new region earns none.
- **Contracts:** "Plant flag on The Mun" completed at Y1 D255 03:35 (+K$137,500, +12.84 reputation, no science); "Science data from surface of The Mun" completed at the recovery at Y1 D257 05:10 (+K$50,600, +3 science, +4.27 reputation).
- **Science:** 31.99 before the recovery and 198.99 after. The recovery paid four results worth +164: the crew report 20, the EVA report 24 (taken while the kerbal was still floating just above the crater, see the anomalies), the surface sample 120 and the recovery of a craft returned from the Mun's surface 0, and the contract added +3.
- **Research bought:** at Y1 D257 05:11 Jack G bought Aviation for 45 science; science went from 198.99 to 153.99.
- **Reputation:** 541.12 before, 558.23 after.
- **Delta-v left:** 1,639 m/s after the landing; 642 m/s in the pod stage in the 20 km orbit; 319 m/s after the return burn.
- **Crew G budget:** 2,064 for each of the three on the entry (bar 51,000), peak 8.22 g per frame.
- **Heat at entry:** 71.6 % of the limit of the hottest part, in one pass.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B5D2 v2 out to the pad | -K$56,579 | Y1 D251 01:41 |
| Recovery of the six launch clamps | +K$1,200 | Y1 D251 01:41 |
| Contract "Plant flag on The Mun" | +K$137,500 | Y1 D255 03:35 |
| Recovery of B5D2 v2 | +K$5,776 | Y1 D257 05:10 |
| Contract "Science data from surface of The Mun" | +K$50,600 | Y1 D257 05:10 |
| **Net for the flight** | **+K$138,497** | |

Funds were K$3,468,250 before the roll-out and K$3,606,747 after the recovery. The warps, the capture and the landing changed nothing. There was no first-time award.

## What we learned in the simulator

The same profile was flown first in the simulator, with a stand-in crew of the same roles (a level 1 pilot, a level 0 scientist and a level 0 engineer, since the simulator had no level 2 pilot) and the simulator's experience settings switched on.

| Phase | In the simulator | Live |
| --- | --- | --- |
| Orbit | 79.6 by 78.5 km | 79.7 by 78.5 km |
| Descent stage in orbit | 2,403 m/s | 2,411 m/s |
| Pod stage in orbit | 1,257 m/s | 1,257 m/s |
| Transfer burn | 897.2 m/s | 897.4 m/s |
| Capture | 275.2 m/s | 275.6 m/s |
| Landing | 1 m/s, slope 0.8 degrees, de-orbit 48.2 m/s | 1 m/s, slope 0.8 degrees, de-orbit 48.2 m/s |
| Descent | 805 m/s, 1,634 m/s left | 808 m/s, 1,639 m/s left |
| Return burn | 321 m/s | 322.9 m/s |
| Heat at entry | 64.5 % | 71.6 % |
| Crew G budget | 2,576 | 2,064 |

- **The clamps.** In the simulator the structure read "strained, with room to spare" on the pad, with the clamps at 6.3 % of their breaking load at rest. They let go at ignition: 74 parts to 68, and nothing else lost.
- **The Sun at the arrival.** East Crater was dark at the capture in the simulator too; a warp of 60,600 s brought the Sun to 33.8 degrees. The two-reading method from Mission 26 was used again live.
- **Two kerbals on the surface.** In the simulator both kerbals ran their own surface science, and the pod could not store the second copies: the boarding asked whether to dump them, and the answer "Board Anyway" was needed. The rule for the live flight: only Nelfield Kerman runs the surface sample and the EVA report; Tangel Kerman plants the flag and walks without running science. Boarding then raised no dialog live.
- **The splashdown.** The simulator splashdown came 6.8 degrees of longitude west of the aim, on land, as after earlier missions. Live, the splashdown fell only 0.48 degrees west of the prediction, on water.
- **The pod stage.** With the crew aboard the pod stage reads 1,257 m/s, against 1,294 m/s uncrewed. The lift-off used 615 m/s and the return 322, so 319 m/s was left for the descent, against a bar of 1,100 m/s in orbit.
- **A flag turns the jetpack off.** After planting a flag the jetpack is off, so it has to be switched on again before boarding.
- **The return windows.** The first two return windows in the simulator landed on land; wider corrections moved the landing only by shifting the entry corridor.

## Anomalies in the live flight, and lessons learned

- **The EVA report was filed from space.** The EVA report was run while Nelfield Kerman was still floating after the jetpack flight to the landing strut, and it was filed as "EVA Report from space just above East Crater" (worth 24); the later surface report was then refused as already held. The rule: run the EVA report only when the kerbal reads "grounded" and the craft's situation is landed.
- **A dark site on arrival.** The Sun at East Crater was below the horizon at the capture, as at Mission 26. Two Sun readings and one warp of 52,000 s gave a Sun of 28.5 degrees at the arrival.
- **A return window over desert.** At the edge of Kerbin's sphere of influence the predicted landing fell on desert, 30 km short of water. A correction of 13.7 m/s moved it to water; the prediction read again 180 s before the air was accepted, and the craft came down 0.48 degrees west of it. The 7 degree offset seen in the simulator belongs to a far-out aim made from the Mun side; aimed at the edge of Kerbin's sphere of influence and read again late, it did not appear.
- **Warps stayed safe.** Each warp stopped at the flight's own burn alarm 60 s before the burn. The other Flight Director had no craft in flight, so no other craft was timed against the shared clock.
- No new numbered issue was filed for this mission in the records read.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-28-b5d2-v2-pad-clamps.png" alt="B5D2 v2 on the launch pad at night, held in its clamp towers">
  <figcaption>B5D2 v2 on the pad at night, held in its six clamp towers, before lift-off at Y1 D251 01:41.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-28-b5d2-v2-liftoff.png" alt="B5D2 v2 lifting off at night on its boosters">
  <figcaption>Lift-off at night on six boosters; the clamps have let go.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-28-b5d2-v2-landed-on-the-mun.png" alt="The lander B5D2 v2 on the floor of East Crater with the crater wall behind">
  <figcaption>B5D2 v2 on the floor of East Crater, the crater wall behind, at Y1 D255 03:33.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-28-b5d2-v2-nelfield-kerman-on-the-mun.png" alt="A wide shot of the lander on the Mun with a small figure beside it">
  <figcaption>A wide shot of the lander at East Crater with a small figure beside it.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-28-b5d2-v2-under-parachutes.png" alt="The pod under six parachutes above the sea">
  <figcaption>The pod under six parachutes above the sea, Y1 D257 05:08.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-28-b5d2-v2-splashdown.png" alt="The pod in the sea with its parachutes still up">
  <figcaption>The pod in the sea after splashdown at Y1 D257 05:10, the parachutes still up.</figcaption>
</figure>

**What comes next:** Nelfield Kerman and Tangel Kerman now read level 1; the next repeat flight goes to the least-experienced astronauts again.
