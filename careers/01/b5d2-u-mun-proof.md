---
layout: page
title: "Mission 26: B5D2-U, the uncrewed proof of the three-seat Mun lander"
permalink: /careers/01/b5d2-u-mun-proof/
---

# Mission 26: B5D2-U, the uncrewed proof of the three-seat Mun lander

- **Flown:** yes, success: the whole profile flew (orbit, transfer, capture at the Mun, a landing 1 m from the aim at Northwest Crater, a stand on the Mun, lift-off, return and an aimed one-pass splashdown at sea) with every bar met, and the craft was recovered
- **Craft flown:** [B5D2](/ksp-ai-bridge-on-lmp/careers/01/crafts/b5d2/), in its probe-core version B5D2-U (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Senior Flight Director Jack G, in a live flight with no one aboard; rolled out and lifted off at Y1 D239 02:06, touched down on the Mun at Y1 D243 03:51, splashed down at Y1 D251 00:36 and recovered at Y1 D251 00:36
- **Before this:** [Mission 25: Matgel Kerman's first flight, the Mun stone](/ksp-ai-bridge-on-lmp/careers/01/mun-stone-flight/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took just under 12 Kerbin days, from lift-off to splashdown, most of it warping and waiting. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), in seconds in the flight logs. Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Prove, with no one aboard, the whole profile that the crewed three-seat Mun lander B5D2 will fly: climb to orbit, transfer to the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun), capture, land in daylight on a gentle slope, stand, lift off, come home and land at sea under parachutes. The crewed flight comes only after this proof.

The standing rules for a site were: a ground slope of at most 5 degrees for this flight, the Sun up at the arrival, a touchdown of at most 1 m/s as set for this craft, and the craft standing for 60 seconds. The site rehearsed in the simulator was Northwest Crater (latitude 0, longitude 20), and the search for a flat spot there moved the aim 410 m to latitude -0.1004, longitude 20.0616, a 5 degree slope. No contract was attached to this flight and nothing was researched.

## The vehicle, and why it was chosen

**B5D2-U** (69 parts, 149.14 metric tons, K$55,724 paid at roll-out) is the three-seat lander [B5D2](/ksp-ai-bridge-on-lmp/careers/01/crafts/b5d2/) with an OKTO probe core between the pod and the tower decoupler, so that it can fly with no one aboard. The craft file on the server was identical to the frozen design before the roll-out. The full parts table and the history of the design are on the craft page.

**Why this craft.** B5D2 is the heaviest lander of the program and needs Launch Pad level 3. Its descent stage left orbit with 2,506 m/s (bar 2,250) and its pod stage with 1,294 m/s (bar 1,100). Before the three-seat version flies with a crew, the probe-core version flies the same profile to find out whether the numbers hold.

## What it takes to build it

| | B5D2-U |
| --- | --- |
| Total cost | K$55,724, paid at roll-out |
| Buildings | None bought for this flight; Launch Pad level 3 was already in place |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check: the structure read "sound" (worst part 0.1 percent) and all 69 of 69 parts present, with the Mainsail's bell the lowest part, right after the launch call; a whole run in the simulator first |

## Flight profile

Jack G alone, one live flight. The bridge's programs flew the ascent, the burns and the landing; single tool calls did the rest. The flight took no manual takeover.

| Phase | What happened |
| --- | --- |
| Pad | 69 of 69 parts present, structure "sound" (worst 0.1 percent), clocks in step |
| Launch | `ksp_ascent` to 80 km with a nose-off guard of 15 degrees (never above 5.9 degrees). Six boosters out at MET 42 s, the Mainsail dry at 70 s, the tower off at 31 km (MET 113 s), the Skipper dry at 186 s. Worst joint 2.6 percent at 2.42 g, peak dynamic pressure 34.2 kPa |
| Orbit | 79.7 by 78.5 km, inclination 0.1 degrees. Descent stage 2,506 m/s, pod stage 1,294 m/s. Hottest part on the climb 69 % of its limit |
| Transfer | Node 856.6 m/s, 898.5 flown in 343 s; a trim of 0.2 m/s; Mun periapsis 30.2 km |
| Capture | 275.1 m/s into a Mun orbit of 30.3 by 30.2 km, inclination 1.78 degrees; 2,626 m/s left |
| The Sun | The site was dark on arrival; two Sun readings, a forced sync and a wait in Mun orbit brought the Sun to 30 degrees above the horizon at the arrival |
| Landing | `ksp_land` with the legs down: landed at latitude -0.1004, longitude 20.0616, 1 m from the aim, 1 m/s down and 0 sideways, first contact a landing strut, slope 5 degrees. The descent used 827 m/s; 1,750 m/s left (descent stage 457, pod stage 1,294); 42 parts |
| Stand | About 12 hours of shared-clock time on the Mun, while the other Flight Director flew a satellite to Minmus; the batteries went from 195 to 188 units, with the craft's attitude control off |
| Lift-off | Descent stage released (parts 42 to 16, 14.09 to 7.55 metric tons), then `ksp_ascent` to 20 km: 20.4 by 19.2 km, inclination 0.1 degrees. The pod stage used 638 m/s (1,294 to 656) |
| Return | `ksp_plan` return node aimed at a water window near longitude 153: 320.1 m/s flown, 335 m/s left; Kerbin periapsis 32.1 km, no trim needed |
| Entry and splashdown | `ksp_land` without a de-orbit burn: stages below the parachutes dropped before the air (16 to 10 parts), entry at 2,980 m/s in one pass, hottest part 70.5 % of its limit, parachutes out at 17,586 m and 461 m/s (2.4 g), fully out at 95 m/s and 997 m, 3.2 m/s on the open canopies. Splashed down at latitude 0.485, longitude 153.364 at about 3.0 m/s, peak 7.9 g per frame |

## Flight log, command by command

MET is in seconds after lift-off of B5D2-U. Jack G's warps in this flight (27 on the server's record, 13 of them short ones during the climb) moved the shared clock forward by 105,727 s in all, about 4.9 Kerbin days. The program ran its programs and no manual takeover.

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch`, roll-out | B5D2-U rolled out (-K$55,724). Roll-out check: structure "sound", 69 of 69 parts, clocks in step | Y1 D239 02:06 |
| Program: `ksp_ascent` to 80 km | Lift-off; tower off at 31 km (MET 113 s) | Y1 D239 02:06 |
| Program ended | Orbit 79.7 by 78.5 km (MET 920 s); descent stage 2,506 m/s, pod stage 1,294 m/s | Y1 D239 02:22 |
| Program: execute maneuver node | Transfer burn, node 856.6 m/s, flown 898.5 m/s in 343 s | Y1 D239 02:39 to Y1 D239 02:45 |
| Trim | 0.2 m/s; Mun periapsis 30.2 km | Y1 D239 |
| Warp | To the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence) | Y1 D239 to Y1 D240 |
| Program: execute maneuver node | Capture burn, 275.1 m/s (93 s), into 30.3 by 30.2 km | Y1 D240 05:43 to Y1 D240 05:45 |
| `ksp_land` predict | Two Sun readings, a forced sync, then a warp of 22,800 s: the Sun 30 degrees up at the arrival | Y1 D240 to Y1 D243 |
| Program: `ksp_land` | Landing program from latitude 0, longitude 20: de-orbit, braking, descent | Y1 D243 03:05 |
| Program ended | Landed at latitude -0.1004, longitude 20.0616, 1 m from the aim, 1 m/s, slope 5 degrees | Y1 D243 03:51 |
| Stand | The craft stood on the Mun until Y1 D248 | Y1 D243 to Y1 D248 |
| `ksp_control stage` | Descent stage released; parts 42 to 16 | Y1 D248 05:07 |
| Program: `ksp_ascent` to 20 km | Lift-off from the Mun; orbit 20.4 by 19.2 km | Y1 D248 05:07 to Y1 D248 05:11 |
| Program: execute maneuver node | Return burn, 320.1 m/s | Y1 D248 05:54 to Y1 D248 05:55 |
| Warp | To 180 s before the air | Y1 D248 to Y1 D251 |
| Program: `ksp_land`, no de-orbit | Landing program started; stages below the parachutes dropped (16 to 10 parts) | Y1 D251 00:27 |
| Entry | In Kerbin's air at 2,980 m/s, one pass, 70.5 % of the heat limit | Y1 D251 00:27 |
| Parachutes | Out at 17,586 m and 461 m/s (2.4 g); open at 3.2 m/s | Y1 D251 00:30 to Y1 D251 00:36 |
| Program ended | Splashed down at latitude 0.485, longitude 153.364, about 3.0 m/s | Y1 D251 00:36 |
| Recovery | B5D2-U recovered: +K$2,443 | Y1 D251 00:36 |

## Mission results

- **The profile:** every phase flew: orbit, transfer, capture, a landing 1 m from the aim at 1 m/s on a 5 degree slope, a stand of several Kerbin days, lift-off to a 20 km orbit, return, an aimed one-pass entry, splashdown at sea and recovery. All bars were met: the touchdown at most 1 m/s (1), the slope at most 5 degrees (5), the descent stage at least 2,250 m/s in orbit (2,506), the pod stage at least 1,100 m/s (1,294) and heat at most 85 % (70.5 %).
- **No awards, no contract, no research:** first-time awards are paid once for each world, not for each region, and the Mun's were earned on earlier missions, so none was paid; no contract was attached. Science stayed at 27 and reputation at 535.4.
- **Delta-v left:** 2,626 m/s after the capture, 1,750 m/s after the landing (457 in the descent stage, 1,294 in the pod stage), 656 m/s in the pod stage after the lift-off, 335 m/s after the return burn.
- **Heat at entry:** 70.5 % of the limit of the hottest part, in one pass.
- **G at entry:** parachutes out at 2.4 g, peak 7.9 g per frame.
- **The craft is ready for a crew:** every number the crewed flight needs was met with margin.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B5D2-U out to the pad | -K$55,724 | Y1 D239 02:06 |
| Recovery of B5D2-U | +K$2,443 | Y1 D251 00:36 |
| **Net for the flight** | **-K$53,280** | |

Funds were K$3,261,599 after the recovery. The warps, the capture and the landing changed nothing by themselves. There was no first-time award.

## What we learned in the simulator

The same profile was flown first in the simulator, from the launch to the splashdown, and every bar was met there too.

| Phase | In the simulator | Live |
| --- | --- | --- |
| Orbit | 79.8 by 78.5 km | 79.7 by 78.5 km |
| Descent stage in orbit | 2,509 m/s | 2,506 m/s |
| Transfer burn | 899.1 m/s | 898.5 m/s |
| Capture | 274.8 m/s | 275.1 m/s |
| Landing | 1 m from the aim at 1 m/s, slope 5 degrees | 1 m from the aim at 1 m/s, slope 5 degrees |
| Return burn | 334.7 m/s | 320.1 m/s |
| Heat at entry | 70.6 % | 70.5 % |
| Touchdown | 3.2 m/s, peak 7.85 g | about 3.0 m/s, peak 7.9 g |

- **The Sun at the Mun.** From a Mun orbit the Sun moves about 0.0026 degrees per second at a given longitude, and the landing tool's predict mode gives only its height, not its direction. In the simulator the first warp went the wrong way and 79,000 s were needed. The method that works: read the Sun twice a few minutes apart, then warp, then read again.
- **The first return window landed on land.** In the simulator the first window ended on land and the next on water; live, the window aimed at water near longitude 153 was taken at once and no trim was needed.
- **The splashdown fell 0.33 degrees west of the prediction live** and 0.24 degrees west in the simulator, much closer than the 6.6 degrees seen after an earlier mission.

## Anomalies in the live flight, and lessons learned

- **A lesson on warp coordination.** At Y1 D240 Jack G's long warp to the Mun moved the shared clock past the planned burn of the other Flight Director's satellite, and that burn had to be planned again. After that every warp was agreed in the chat first. The forced sync, which moves a Flight Director's flight to the shared clock, later brought Jack G's flight forward by 32,000 s without a warp of Jack G's own. The lesson: on a shared clock a warp is a decision for both Flight Directors, so ask first and say when the craft is parked.
- **A dark site on arrival.** The Sun at Northwest Crater was below the horizon at the capture and a wait was needed. Two Sun readings, the forced sync and a warp of 22,800 s put the Sun 30 degrees up at the arrival.
- **A long stand costs little.** The craft stood on the Mun while the other Flight Director flew a satellite to Minmus; the batteries lost 7 units over about 12 hours of shared-clock time and the craft was fine at lift-off.
- **The aero verdict was cautious.** The editor's check for the airflow called the craft "unstable" between Mach 0.9 and 1.3; in flight the nose never went more than 5.9 degrees off the airflow.
- No new numbered issue was filed for this mission in the records read.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-26-b5d2-u-pad.png" alt="B5D2-U on the launch pad at night">
  <figcaption>B5D2-U on the pad at night, before lift-off at Y1 D239 02:06.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-26-b5d2-u-liftoff.png" alt="B5D2-U lifting off on six boosters at night">
  <figcaption>Lift-off on six boosters, at night.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-26-b5d2-u-landed-on-the-mun.png" alt="The lander B5D2-U standing on a grey slope of the Mun with its legs out">
  <figcaption>B5D2-U standing at Northwest Crater, legs out, at Y1 D243 03:51.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-26-b5d2-u-splashdown.png" alt="The pod under six orange-and-white parachutes above the sea">
  <figcaption>The pod under six parachutes at the sea, Y1 D251 00:36.</figcaption>
</figure>

**What comes next:** the crewed B5D2 flies the same profile with a crew of three.
