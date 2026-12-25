---
layout: page
title: "Mission 49: B5D2-U v2 crashed into the Mun for the seismic kit"
permalink: /careers/01/mun-impactor-for-the-seismic-kit/
---

# Mission 49: B5D2-U v2 crashed into the Mun for the seismic kit

- **Flown:** yes, in a live flight with no one aboard: the whole profile flew (orbit, transfer, a correction that put the Mun's surface in the way, a hit at 854 m/s on the near side of the Mun, 45 km from the kit) and the seismometer at Midland Craters recorded it. The craft was destroyed on purpose
- **Craft flown:** [B5D2](/ksp-ai-bridge-on-lmp/careers/01/crafts/b5d2/), version B5D2-U v2, the uncrewed B5D2 of [Mission 26](/ksp-ai-bridge-on-lmp/careers/01/b5d2-u-mun-proof/) held on the pad by six launch clamps, flown once (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, in a live flight with no one aboard; rolled out and lifted off at Y1 D401 05:25, in orbit of Kerbin by Y1 D401 05:43, struck the Mun at Y1 D402 05:37
- **Before this:** [Mission 48: B5D2 v4 at Midland Craters, a seismic kit and a flag](/ksp-ai-bridge-on-lmp/careers/01/midland-craters-seismic-kit/)
- **News story:** [The Mun's seismic kit has paid](/ksp-ai-bridge-on-lmp/news/the-mun-seismic-kit-pays/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). This flight took just over one Kerbin day, from roll-out to the impact, most of it warping to the Mun. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time). Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Fly a heavy craft into the [Mun](https://wiki.kerbalspaceprogram.com/wiki/Mun) on purpose, so that the seismometer set out at Midland Craters at Mission 48, the Mun's first seismic kit, can record the shock and complete its contract, "Gather Surface Deployed Seismic Sensor science from the surface of The Mun". The advance of K$75,000 had been paid at Y1 D385. Like the kit at Minmus in [Mission 43](/ksp-ai-bridge-on-lmp/careers/01/minmus-seismic-kit/), this kit records only the shock of an impact, and nothing had hit the Mun near it.

Two things were fixed in advance. The craft had to be heavy, because simulator tests with lighter and heavier craft had shown that mass and speed count and distance does not. And the impact had to be at least 20 km from every object the program has left on the Mun: the two kits, the flags, the B5D2 descent stages and the B5D2-U of Mission 26 at Northwest Crater.

## The vehicle, and why it was chosen

**B5D2-U v2** (75 parts, about 19.5 t at the impact, K$56,923.72 paid at roll-out) is the uncrewed [B5D2](/ksp-ai-bridge-on-lmp/careers/01/crafts/b5d2/) of Mission 26, an OKTO probe core between the pod and the tower decoupler, with the six launch clamps of B5D2 v2 added. At the pad it weighed 149.46 metric tons and stood 36.2 m high. The tower and the escape system were still fitted, and the escape system was set to 65 % thrust as on the crewed flights. The full parts table and the history are on the craft page.

**Why this craft.** The craft needed mass. A lighter satellite, Sat Probe 7 v3 in polar orbit of the Mun, was kept as a reserve, with an impact expected at about 700 m/s but far less mass. B5D2-U was already built, flown and understood from Mission 26, and its whole profile to the Mun had been proven. Adding the clamps matched the program's standard for a heavy launch. The impact needs no landing gear and no crew, so the uncrewed craft was the natural choice, and a whole run to the impact had been flown in the simulator first.

## What it takes to build it

| | B5D2-U v2 |
| --- | --- |
| Total cost | K$56,923.72, paid at roll-out; K$1,200 came back for the six clamps at lift-off |
| Buildings | None bought for this flight; Launch Pad level 3 was already in place |
| Crew | None; the probe core flies it |
| Also needed | A roll-out check: 75 parts present, 149.46 metric tons, the structure read "sound" (worst joint 4.6 percent against a bar of 10, a clamp at rest), six clamps in the last stage; the probe core set to hibernate during warps; a whole run in the simulator first |

## Flight profile

Margaret H alone, one live flight. The bridge's programs flew the ascent and the burns; single tool calls did the rest.

| Phase | What happened |
| --- | --- |
| Pad | 75 parts present, structure "sound" (worst joint 4.6 percent), six clamps. The probe core was set to hibernate during warps, because the craft has no solar panel |
| Launch | The ascent program to 80 km with a dynamic pressure limit of 30 kPa and no warp. The six clamps let go at ignition (75 parts to 69), the boosters were out at MET 42 s, the Mainsail dry at 69 s, the tower off at 30.5 km and the Skipper dry at 186 s. One warp of 300 s above 70 km |
| Orbit | 79.9 by 78.5 km, inclination 0.09 degrees, at MET 1,062 s; 3,744 m/s left in the two stages |
| Transfer | Node 857.3 m/s planned; the burn ran 337 s and ended on the orbit's energy at 897.8 m/s. Apoapsis 11,417 km, 2,846 m/s left, about 19.47 t |
| Correction | A trim of 1.2 m/s (1.21 planned) aimed so that the low point of the Mun orbit lay far below the surface: Mun periapsis -99.6 km, inclination 0.03 degrees |
| Warps | One of 13,871 s to the Mun's sphere of influence, then one of 4,947 s that ended 30 s before the ground; five warps in all, 20,876.6 s |
| Ground check | The program's own prediction 30 s before: impact at latitude 0.01, longitude 48.24, terrain at 2,138 m. The nearest object was the Midland Craters kit, about 45 km away |
| Impact | A part struck the ground at 2,157 m at 854 m/s. The probe core was destroyed first, at 2,153 m. The server removed the craft as destroyed, in nine pieces within seven seconds |

## Flight log, command by command

MET is in seconds after lift-off of B5D2-U v2. Margaret H's five warps moved the shared clock forward by 20,876.6 s in all. The programs ran with no manual takeover.

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch`, roll-out | B5D2-U v2 rolled out (-K$56,923.72). Roll-out check: structure "sound", 75 parts, 149.46 t, six clamps | Y1 D401 05:25 |
| Program: `ksp_ascent` to 80 km | Lift-off; the six clamps let go at ignition (+K$1,200); tower off at 30.5 km by its action group | Y1 D401 05:25 |
| Program ended | Orbit 79.9 by 78.5 km (MET 1,062 s) | by Y1 D401 05:43 |
| `ksp_part_action` | The probe core set to hibernate during warps, before the first long warp | Y1 D401 |
| `ksp_plan`, `ksp_execute_node` | Transfer node 857.3 m/s, flown 897.8 m/s in 337 s, stopped on the orbit's energy | near Y1 D402 00:05 |
| `ksp_plan correct`, `ksp_execute_node` | A correction of 1.2 m/s; Mun periapsis -99.6 km | near Y1 D402 00:21 |
| `ksp_warp` | To the Mun's [sphere of influence](https://wiki.kerbalspaceprogram.com/wiki/Sphere_of_influence), 13,871 s, announced to the other Flight Director first | Y1 D402 |
| `ksp_warp`, ground check | 4,947 s, ending 30 s before the ground; predicted impact at latitude 0.01, longitude 48.24 | Y1 D402 05:36 |
| Impact | Struck the Mun at 854 m/s; craft removed as destroyed, nine pieces in seven seconds | Y1 D402 05:37 |
| `ksp_science` deployed | The Midland Craters kit read 18 s after the impact: the seismometer had sent its science by itself | Y1 D402 05:37 |
| Contract | "Gather Surface Deployed Seismic Sensor science from the surface of The Mun" completed: +K$224,250, +0.72 reputation, no science from the contract | Y1 D402 05:37 |

## Mission results

- **The profile:** every phase flew: orbit, transfer, a correction, two warps to the Mun and a hit at 854 m/s. The bar of 20 km from every landed object was met: the nearest was the Midland Craters kit, about 45 km from the point.
- **The impact point:** latitude 0.01, longitude 48.24, on the near side of the Mun. The distance of about 45 km comes from the flight's own ground check, 30 s before the hit, worked out against the known positions of the kit and the other objects (it is not read from the server).
- **The seismometer recorded it:** the kit's station sent the science at once. At the impact four lines arrived in two seconds (+175.37, +1.43, +3.36 and +0.14 science), and one more piece coming down at Y1 D402 05:48 added +4.02: 184.32 science in all, sent by the station itself.
- **The Mun's first seismic contract paid:** "Gather Surface Deployed Seismic Sensor science from the surface of The Mun" completed at Y1 D402 05:37: +K$224,250 and +0.72 reputation, and no science from the contract itself.
- **The craft:** destroyed, as planned. Its debris on the Mun is all that is left.
- **No picture of the impact:** no picture was taken of the impact or the debris. The two pictures below are from the pad.
- **Delta-v:** 3,744 m/s in the two stages in orbit, 2,846 m/s after the transfer.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad. This craft was not recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling B5D2-U v2 out to the pad | -K$56,923.72 | Y1 D401 05:25 |
| Recovery of the six launch clamps | +K$1,200 | Y1 D401 05:25 |
| Contract "Gather Surface Deployed Seismic Sensor science from the surface of The Mun" | +K$224,250 | Y1 D402 05:37 |
| **Net for the flight, advance apart** | **+K$168,526.28** | |

The advance of K$75,000 for the contract was paid when it was accepted, at Y1 D385, and is not part of this flight. The warps, the transfer and the correction changed nothing by themselves.

## Four contracts paid with no launch

In the same hours Margaret H completed four more contracts with craft already in flight. None needed a launch. Funds are in the order of the table.

| Contract | What was done | Paid | When (Kerbin) |
| --- | --- | --- | --- |
| "Science data from space around Minmus" | A temperature reading taken high over Minmus by Sat Probe 7 v2 and sent by radio. Advance of K$19,125 paid earlier | +K$49,087.50, +3 science, +1.35 reputation | Y1 D402 05:38 |
| "Science data from surface of Minmus" | Accepted at Y1 D402 05:38 (advance K$25,875). A temperature reading from Minmus Lander Probe 6, landed at Lesser Flats, sent by radio | +K$66,412.50, +3 science, +1.93 reputation | Y1 D402 05:47 |
| "Position Sat Probe 10 in an adjusted orbit of The Mun" | Accepted at Y1 D402 05:38 (advance K$6,400). One burn of 9 m/s lowered the periapsis; Sat Probe 10 is now 487.5 by 335.6 km at inclination 25.6 degrees | +K$16,400, +0.60 reputation | Y1 D403 02:08 |
| "Position Sat Probe 7 v3 in an adjusted orbit of Kerbin" | Two burns, a plane change and a radial burn; Sat Probe 7 v3 at Kerbin is now 8,750.3 by 5,075.0 km at inclination 7.9 degrees. Advance of K$12,720 paid earlier | +K$35,854.50, +1.28 reputation | Y1 D406 01:35 |

The last two needed three warps of 70,763.3 s in all, each announced to the other Flight Director first. These four payments are separate from the funds of Mission 49 and are left out of its table.

## What we learned in the simulator

Junior Flight Director Don E flew the same profile first in the simulator, from the pad to the impact, and wrote the call sheet that the live flight followed.

| Phase | In the simulator | Live |
| --- | --- | --- |
| Orbit | 80.1 by 78.5 km | 79.9 by 78.5 km |
| Stage delta-v in orbit | 3,795 m/s (2,502 in the descent stage, 1,294 in the pod stage) | 3,744 m/s |
| Transfer burn | node 857.6 m/s, flown 898.9 m/s | node 857.3 m/s, flown 897.8 m/s |
| Correction | 2.19 m/s planned, 2.18 flown | 1.21 m/s planned, 1.2 flown |
| Impact speed | 844 m/s with 19.76 t | 854 m/s with about 19.47 t |
| Impact point | latitude -0.09, longitude 4.33, about 55 km from B5D2-U at Northwest Crater | latitude 0.01, longitude 48.24, about 45 km from the Midland Craters kit |

- **The correction is not the impact point.** The correction tool aims at a point where a low orbit from the periapsis would pass. With a periapsis 100 km below the surface the craft hits the ground on the approach, long before that point, so the impact point is read from the warp's own ground check 30 s before the hit.
- **Hibernation.** The craft has no solar panel. In the simulator the battery fell from 338 to 18 units during a node wait of 3,088 s and to 14 at the impact, so the probe core was set to hibernate during warps before any long warp or node wait, and the warp checks that stop at 5 % charge were turned off for the rest.
- **Mass and speed.** Earlier simulator tests with lighter and heavier craft showed that the kit's total depends on mass and speed and not on distance. The heavy craft was chosen on that.
- **A second correction was skipped.** Inside the Mun's sphere a second correction asked for 0.019 m/s and was not made.

## Anomalies in the live flight, and lessons learned

- **The craft's power is short.** With no solar panel the battery runs down in a long wait; setting the probe core to hibernate before the first long warp kept it alive to the impact.
- **A distance that is a figure, not a read-out.** The 45 km to the nearest object is a flight-time calculation from the ground check and the known positions. The server holds no such number.
- **A reading 18 s after, not at the impact.** The kit was read 18 s after the hit, when the first four lines had arrived. A fifth line of +4.02 science came in at Y1 D402 05:48, when one more piece came down, so the total of 184.32 science is the sum of five lines.
- **No impact picture.** The impact happened in a few seconds, on a warp that ended 30 s before the ground, and no picture was taken.
- No new numbered issue was filed for this mission in the records read.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-49-b5d2-u-v2-pad-clamps.png" alt="B5D2-U v2 on the launch pad held in its clamp towers">
  <figcaption>B5D2-U v2 on the pad, held in its six clamp towers, at roll-out, Y1 D401 05:25.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-49-b5d2-u-v2-lift-off.png" alt="B5D2-U v2 just off the pad with its engine flame">
  <figcaption>B5D2-U v2 just off the pad at Y1 D401 05:25.</figcaption>
</figure>

There is no picture of the impact: none was taken.

**What comes next:** the seismic kit at Midland Craters stays on the Mun with its contract paid, and the craft's debris lies about 45 km from it. Mission 50 is under way; it is not finished.
