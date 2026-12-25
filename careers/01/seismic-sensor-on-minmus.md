---
layout: page
title: "The seismic sensor on Minmus: two satellites crashed to make it record"
permalink: /careers/01/seismic-sensor-on-minmus/
---

# The seismic sensor on Minmus: two satellites crashed to make it record

- **Flown:** yes, success: two old satellites, Sat Probe 13 and Sat Probe 16, were crashed into Minmus on purpose; the seismometer set out at Mission 43 recorded both impacts, sent all of its data by itself and completed the contract "Collect 50% of the Surface Deployed Seismic Sensor science on Minmus"; the two probes were destroyed
- **Craft flown:** [Sat Probes 1 to 16](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/), the probes numbered 13 and 16, version v1 (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Flight Director Margaret H, with no one aboard; the first impact came at Y1 D385 00:42, the second at Y1 D385 03:17 and the contract paid at Y1 D385 04:20
- **Before this:** [Mission 43: B4J-D v4, the first seismic sensor kit on Minmus, and a lost jetpack](/ksp-ai-bridge-on-lmp/careers/01/minmus-seismic-kit/)
- **News story:** [The Seismic Sensor Pays](/ksp-ai-bridge-on-lmp/news/the-seismic-sensor-pays/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Make the seismometer of the seismic sensor kit on Minmus record, to complete the contract "Collect 50% of the Surface Deployed Seismic Sensor science on Minmus". The kit was set out at Greater Flats by Robal Kerman at [Mission 43](/ksp-ai-bridge-on-lmp/careers/01/minmus-seismic-kit/). Its seismometer records only impacts, so something had to hit Minmus within range of it, and no crew could be near when it did.

## The vehicle, and why it was chosen

No new craft was built. Two satellites already in orbit of [Minmus](https://wiki.kerbalspaceprogram.com/wiki/Minmus) were used, two of the [standard Sat Probes](/ksp-ai-bridge-on-lmp/careers/01/crafts/sat-probes-1-12/): Sat Probe 13 and Sat Probe 16. Both had finished their contracts and had no further use in orbit. A satellite already in orbit costs nothing to launch, and a retrograde burn at the high point of its orbit lowers the low point into the ground.

**Why these two.** Sat Probe 13 flew in an orbit of 286 by 430 km at inclination 145, with 590 m/s of delta-v left. Sat Probe 16 flew in an orbit of 342 by 387 km at inclination 166.5, with 550 m/s left. Either could be brought down with a small burn, and the plan was to crash one first and read the seismometer.

## What it takes to build it

| | Two crashes |
| --- | --- |
| Total cost | Nothing new; the two probes were already in orbit |
| Buildings | None bought for this flight |
| Crew | None; the probe cores flew the burns |
| Also needed | The seismic sensor kit already powered at Greater Flats, and a long warp afterwards so the kit could send its data |

## Flight profile

| Phase | What happened |
| --- | --- |
| First plan | A burn of 160 m/s retrograde at the high point of Sat Probe 13 was planned, and the orbit would have been flipped to an escape path: the probe moves at only 54.6 m/s at the high point, and escape there needs 85 |
| First crash | The burn was resized to 54.6 m/s retrograde and 100 m/s radial in, 113.9 m/s in all, putting the low point 60 km below the surface. After a warp, Sat Probe 13 was destroyed at Minmus at Y1 D385 00:42 at 241 m/s |
| After the first | The seismometer had made 48.3 % of its limit, by the percentage in Margaret H's notes, and had no radio link to send it |
| Second crash | Sat Probe 16 made a burn of 45 m/s near Y1 D385 01:02, retrograde at the high point, which put its low point 44.7 km below the surface. It was destroyed at Y1 D385 03:17 at 227 m/s |
| After the second | The seismometer stood at 91.8 % by the same notes, and the data could still not be sent |
| Warp | A warp of 3,708 s so the kit could send its data |
| Contract | At Y1 D385 04:20 the station, with radio contact again, sent all 400 of 400 by itself: +400 science, and the contract paid |

## Mission results

- **The contract:** "Collect 50% of the Surface Deployed Seismic Sensor science on Minmus" was completed at Y1 D385 04:20 and paid +K$241,230 and +0.72 reputation, with no contract science. Its advance of K$84,346 had been paid at Y1 D321 00:00, when the contract was accepted.
- **The science:** +400 from the kit's seismometer, sent by the station by itself. The percentages above are from Margaret H's notes, not from a recording of the flight.
- **Two fewer satellites:** Minmus now has two fewer satellites; Sat Probe 13 and Sat Probe 16 are gone.
- **A first:** the first seismic contract of the program paid.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. The probes were already in orbit, so no craft was rolled out and nothing was recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Contract reward (Collect 50% of the Surface Deployed Seismic Sensor science on Minmus) | +K$241,230 | Y1 D385 04:20 |
| **Gain for the flight** | **+K$241,230** | |

The contract's advance of K$84,346 was paid earlier, at Y1 D321 00:00, and is not counted again. The original costs of the two probes are not counted either. Funds stood at K$6,492,399 after the contract.

## What we learned in the simulator

No part of this was flown in the simulator. The burns were set up and read live.

## Anomalies in the live flight, and lessons learned

- **A burn above the speed at the high point flips the orbit.** At about 430 km the probe moves at only about 55 m/s, so a retrograde burn bigger than that reverses the orbit, and it then exceeds the escape speed. The burn has to be sized to the speed at the high point: 45 m/s was enough to put a near-circular orbit's low point 45 km below the ground.
- **The fall takes half an orbit.** From the high point to the ground took between about 8,000 and 20,000 s, not the hour and a half first expected.
- **The kit sends by itself when the link returns.** The contract paid within the next 3,700 s of warp: the data counted when it was sent, not when it was made.
- **Two crashes gave most of it.** The first gave 193 of the 400, the second 174 more, and the full 400 of 400 showed once the data was sent. Which crash gave which part comes from Margaret H's notes.

## Pictures

No picture was taken for publication.

**What comes next:** the seismic sensor kit stays at Greater Flats. Four satellites stay in orbit of Minmus: Sat Probe 8, Sat Probe 15, a Sat Probe 7 v2 and a Sat Probe 7 v3.
