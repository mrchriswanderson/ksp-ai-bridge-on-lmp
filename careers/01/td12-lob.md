---
layout: page
title: "Career 1, step 4b: the TD-12 test lob"
permalink: /careers/01/td12-lob/
---

# Step 4b: the TD-12 test lob (TD12 Lob)

- **Flown:** 2026-12-23, success: contract completed, recovered
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Player A, on the Career 1 server, 2026-12-23, 10:20 to 10:36 UTC
- **Before this:** [Step 5: the first orbit](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/) (the same lob profile)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

## Goal

Complete the contract **Test TD-12 Decoupler on a sub-orbital trajectory over Kerbin**: stage a TD-12 decoupler between 140 and 150 km, on a sub-orbital path. It had been held since 04:10 UTC because no craft type could do it. The reward: 49,500 funds, 10.9 reputation and 6 science.

## The craft, and why

**TD12 Lob** is Science Orbiter 1 of step 5 rebuilt as a lob (30 parts, 16.105 tonnes, 14,455 funds; delta-v 3,904 m/s; "barely stable"): probe core, reaction wheel, Science Jr., a **symmetric pair** of Mk2-R parachutes, a Z-100 battery, thermometer and Mystery Goo, the heat shield, then **the TD-12 that is under test** (it is the pod's decoupler), 5 FL-T200 tanks, 6 winglets and 2 fins, the Swivel, a second TD-12, the Thumper limited to 85 % with 4 winglets. It reuses a profile already proven on the server.

**Option dropped: the Thumper contract.** A second contract, to stage the Thumper at 80 to 90 km, was tried with a stack that carried the empty Thumper under the Swivel. It tumbled (the nose 93 degrees off the airflow at 80 seconds) and hit the ground at 137 seconds. A 1.5-tonne dead booster under the Swivel makes the stack unstable. That contract needs a craft of its own.

**A clip, avoided.** A Mystery Goo at height 0.1 clipped into the battery (73 % inside); it sits lower, with no clipping warning.

Craft file: [TD12-Lob.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/TD12-Lob.craft) (save it as `TD12 Lob.craft` in your save's `Ships/VAB` folder).

## What it takes to build it

| | TD12 Lob |
| --- | --- |
| Total cost | 14,455 funds by the build tool, paid at roll-out; 5,382 comes back at recovery |
| Research | 153 science: Engineering 101 (5), Basic Rocketry (5), Survivability (15), Basic Science (45), General Rocketry (20; BACC Thumper and FL-T200 tanks), Flight Control (45; reaction wheel), Stability (18; winglets) |
| Buildings | Vehicle Assembly Building at level 1 at its limit (30 parts); Launch Pad level 1 (16.1 tonnes of 18). Mission Control level 2 and Tracking Station level 2 for the aiming burn (a manoeuvre node) |
| Also needed | No crew. The TD-12 contract accepted before launch |

## How it is flown

1. The whole ascent is one flight plan: the Thumper out at 49.5 seconds; the Swivel at 70 % throttle until the apoapsis passes 265,000 m (cut-off at 136.8 seconds, apoapsis 265.3 km, 696 m/s left).
2. Warp to 30 seconds before the apoapsis (242.6 seconds of game time, announced in the chat). A prograde node of 85 m/s, 22 seconds ahead, aims the fall at the grasslands. **The prediction tool did not include the unburned node** (it showed a landing on mountains), so the prediction is read again after the burn: -0.187 / -77.754, inside the planned envelope.
3. The test plan: wait until the altitude is below 146,000 m and the vertical speed below -1 m/s, stage the decoupler, then `ksp_land` with `deorbit=false`. The TD-12 fired at 632.7 seconds, at 146 km, falling and sub-orbital. The contract completed there.
4. Entry at 1,536 m/s; the parachutes semi-open at 12.3 km and 404 m/s (7.9 g), fully open 999 m above ground at 82 m/s.
5. Landing at 3.2 m/s on the grasslands at 0.181 / -77.747. Recovered at 10:36:08.

The same flight plan was first flown in the offline practice game (a separate save): TD-12 staged at 146 km, landing at 3.3 m/s.

## The check

- **Contract:** completed (49,500 funds, 10.9 reputation, 6 science).
- **Staged inside 140 to 150 km:** yes, at 146 km.
- **Heat:** peak 77.8 %, the Mystery Goo at 23.7 km (limit we set 85 %). No part lost.
- **Peak g:** 12.23 at entry (a probe's profile), maximum q 37.5 kPa.
- **Funds, science, reputation:** 445,115 / 126.6 / 129 before; 499,998 / 132.8 / 139.9 after. No science experiment was run on the lob.

The server was busy only with this flight: a flying player holds the other player's warp, and one flight at a time was run.

### The server's funds record

Every change of funds the server recorded for this step's flights, in order. The two players share one budget, so the total in the game's read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| UTC | What | Funds |
| --- | --- | --- |
| 10:21:26 | Rolling the craft out to the pad | -14,455 |
| 10:28:21 | Contract reward (the TD-12 test) | +49,500 |
| 10:36:05 | Recovering the craft | +5,382 |
| | **Net for the step** | **+40,427** |

## What went wrong, and what we changed

- **R4-389: the prediction tool (`ksp_land` with `predict=true`) ignores a planned but unburned node**, though its text says that maneuver nodes are included. Reproduced offline in 3 of 3 tries. Workaround: read the prediction from the planner that made the node, and use the prediction tool after the burn.
- **R4-388** (part ids are new at every launch): the decoupler is staged by a flight plan's `stage` step, not by a part id read on the pad.
- **Goo heat:** the Goo on the Science Jr. reached 77.8 %. Move it behind the instrument, or accept it.
- **Held contracts** (no craft that has flown can do them): a rendezvous of two vessels, five crew-report surveys off the flown tracks, atmospheric surveys at far waypoints, and the Mun surface science.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-04b-td12-lob-pad.png" alt="TD12 Lob on the launch pad at night">
  <figcaption>TD12 Lob on the pad, at night.</figcaption>
</figure>
