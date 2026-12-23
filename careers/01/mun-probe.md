---
layout: page
title: "Career 1, step 9: the first Mun flyby"
permalink: /careers/01/mun-probe/
---

# Step 9: the first Mun flyby and return (Mun Probe 1)

- **Flown:** 2026-12-23, success: the Mun flyby recovered, landed 28 km off the aim
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Player B, on the Career 1 server, 2026-12-23, 09:50 to 10:15 UTC
- **Before this:** [Step 6: the first crewed orbit](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-orbit/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

Steps 7 and 8 (satellite and rescue contracts) have not been flown yet: no such contract was on offer, so the career moved to the Mun first.

## Goal

An uncrewed flyby of the Mun on a **free return**: the probe leaves Kerbin, passes the Mun, and the Mun's gravity throws it back so that it falls into Kerbin's atmosphere without another big burn. It takes two science readings "in space high over the Mun", and is recovered on Kerbin, so the readings pay in full.

No contract asked for this. A matching one ("Science data from space around the Mun", 70,550 funds in all) appeared only after the flight. The reward came from science and from three **first-time awards**: first flyby of the Mun, first escape from Kerbin, and first return from a flyby.

## The craft, and why

**Mun Probe 1** (30 parts, 17.72 tonnes of the 18-tonne pad limit, 14,560 funds, about 5,150 m/s of delta-v in vacuum), from the top:

| Part | Role |
| --- | --- |
| Stayputnik probe core | Control. Only 10 units of charge of its own |
| Small Inline Reaction Wheel | Points every burn and the entry |
| SC-9001 Science Jr. | The Materials Study |
| 2HOT thermometer | The Temperature Scan |
| 1.25 m heat shield and a TD-12 decoupler | The entry end of the probe |
| A symmetric pair of Mk2-R parachutes | On the Science Jr. |
| FL-T400 tank and LV-909 "Terrier" | The third stage, from **Advanced Rocketry** (45 science, bought by Player B at 08:37 UTC). The vacuum stage is what makes a Mun trip cheap |
| 4 x Z-100 batteries | On the Terrier tank: 410 units of charge in all, dropped with the tank before entry. Electrics (90 science) is not yet researched, so there are no solar panels |
| 2 x FL-T400 and the LV-T45 Swivel | The second stage |
| BACC Thumper, thrust limited to 85 % | The first stage |
| 12 AV-T1 winglets | On the Thumper, the lowest tank and the Terrier tank, for stability at Mach 0.5 to 1.3 |

Stages: the Thumper; decoupler and Swivel; decoupler and Terrier; decoupler (the pod separates); the parachutes. Delta-v: Thumper 876, Swivel 1,621, Terrier 2,600 in the first practice run. No Pad 2 was needed (17.72 tonnes is under 18) and no VAB 2 (30 parts is exactly the limit).

**Built from the lessons of the day:** parachutes in a symmetric pair, never one off-centre; shield first at entry; the reaction wheel to point every burn; a limit on the Thumper's thrust, after a full-power Thumper tumbled at Mach 1 in earlier designs.

**Three offline practice runs came first** (an offline practice game with every part unlocked; it does not track science, so the values were read on the server):

| Run | Craft | What it showed |
| --- | --- | --- |
| 1 | 29 parts, 17.76 t, 15,190 funds; Goo and thermometer on the Science Jr., 2 solar panels | A plain transfer burn (857.5 m/s) gave a Mun pass that **does not return** (Kerbin periapsis 11,400 km after the Mun). A hand-placed prograde correction of 21 m/s, 10 minutes after the burn, gave a Kerbin periapsis of 23.5 km after the Mun. The Goo reached 95 % of its heat limit, and charge ran flat (the panels gave 0.047 a second at 11 % exposure while the craft tumbled) |
| 2 | 30 parts, 17.76 t; a battery added, the Goo moved up | The same free-return recipe, but the trim was set after the first periapsis, so the warp ran into the air with no trim flown. The entry periapsis was 47.7 km, the planner said "would skip back out", and it was flown anyway: the Goo and a battery on the side of the Science Jr. burned off at 47.9 km and the craft skipped out. **Parts beside a 1.25 m shield do not stay in its wake at 3 km/s. Entry periapsis must be 30 to 44 km to land** |
| 3 | 30 parts, 17.72 t, 14,550 funds; no Goo; batteries on the Terrier tank | Passed. Orbit 79.6 by 78.5 km, transfer 856.8 m/s, free-return node 22.4 m/s (Mun pass 2,192 km, exit periapsis 69 km), entry trim 97.6 m/s, entry 2,985 m/s, heat max 63.1 %, 2.4 g, touchdown 3.2 m/s, 11 km west of the prediction. About 17.8 hours of game time |

**The recipe for the free return** (the numbers shift with the launch time; the rule is what counts):

1. Target the Mun, `ksp_plan` with `transfer` (about 857 m/s), and burn it.
2. Add a prograde node about 600 seconds after the burn (`ksp_node add in_seconds=600 prograde=P`) and read the result for each P: in run 3, 12 m/s gave a Mun pass of 733 km and an exit periapsis of 1,572 km; 15 gave 1,174 and 586; 18 gave 1,600 and 213; 20.5 gave 1,937 and 90; 22.4 gave 2,181 km and 68 km; 23.2 missed the Mun's sphere of influence. **Raise P until the Kerbin periapsis after the Mun is under 70 km**, then trim in 0.5 m/s steps.
3. After the Mun, at the apoapsis, a correction burn aimed at the landing area: `ksp_plan correct` with `body=Kerbin`, a latitude and longitude, `aim_within_km` 400 and a periapsis corridor of 32 to 44 km (a corridor of 32 to 40 km with a tight aim was refused or missed by 59 km).
4. Warp to the periapsis, separate the pod, `ksp_land` with `deorbit=false` and `stage=true`.

Craft file: [Mun-Probe-1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Mun-Probe-1.craft) (save it as `Mun Probe 1.craft` in your save's `Ships/VAB` folder).

## What it takes to build it

| | Mun Probe 1 |
| --- | --- |
| Total cost | 14,560 funds, paid at roll-out; 4,452 comes back at recovery |
| Research | 198 science: Engineering 101 (5), Basic Rocketry (5), Survivability (15), Basic Science (45), General Rocketry (20), Flight Control (45), Stability (18), and Advanced Rocketry (45; the LV-909 "Terrier" engine and the FL-T400 tank) |
| Buildings | Vehicle Assembly Building level 1 at its limit (30 parts); Launch Pad level 1 (17.72 tonnes of 18). Mission Control and Tracking Station level 2 for the transfer and the correction burns (manoeuvre nodes) |
| Also needed | No crew. No contract needed: the readings were taken for their science |

## How it is flown

On the Career 1 server, Player B alone (Player A was working offline). **Every warp was announced in the multiplayer chat with its end time**, and made only while the other player was not in an ascent, burn, entry or landing. Every wait carried the extra condition described in [step 4](/ksp-ai-bridge-on-lmp/careers/01/test-hops/).

| Phase | What happened (game time UT in seconds) |
| --- | --- |
| Ascent | Launch at UT 25,337. Orbit 79.7 by 78.5 km, inclination 0.24, 1,139 m/s left, heat max 33.3 % |
| Transfer | 856.9 m/s at UT 27,322.9, executed with warp, 282 m/s left |
| Free return | A node at +580 s, prograde 22 m/s; Mun pass 2,148 to 2,151 km, exit periapsis 66 km, 260 m/s left |
| Warp 1 | To the Mun's sphere of influence, UT 27,934 to 55,562 (2,228.6 km from the Mun) |
| Science | In space high over the Mun (the Lowlands): Materials Study and Temperature Scan, both taken, the instrument door closed |
| Warp 2 | To the exit, UT 55,562 to 59,018. The end had been announced as about UT 57,980: the exit took longer than in practice. The rule since: announce the tool's own end time |
| Entry trim | A 24 m/s radial correction at UT 59,347.8: periapsis 41.9 km, predicted landing -0.086 / -77.73, 236 m/s left |
| Warps 3 and 4 | 17,000 seconds, then to 180 seconds before the air, UT 91,047. The prediction did not change |
| Entry | Separate the pod, 2,982 m/s, heat max 59.6 %, 2.63 g sampled, parachutes out at 17,583 m and 357 m/s (2.4 g), fully open 998 m above ground at 84 m/s |
| Landing | 3.3 m/s, -0.094 / -80.341, 1,566 m, on land in the highlands west of the Grasslands, upright. **28 km west of the prediction**, because the probe's own 10 units of charge ran out at 10.2 km and it could not hold the aimed attitude to the ground |
| Recovery | UT 91,898 (about 66,500 s, 18.5 hours, of game time after launch) |

The probe landed outside the grassland window we had planned for, but upright and with no part lost.

## The check

The readings, all recovered:

| Experiment | Recovered | If sent home |
| --- | --- | --- |
| Materials Study (Science Jr.) | 50 | 17.5 |
| Temperature Scan | 16 | 8 |

**Science rose by 79.0** (47.6 to 126.6) at the recovery: the two readings, 66 together, and the first-time awards. The first-time awards were three: the Mun flyby, an escape from Kerbin, and the return from a flyby. Nothing was sent home; everything came back with the probe. The server's record of every change of funds is below. Funds before the launch included what Player A had earned in the same hours.

**What was not met.** The entry periapsis, 41.9 km, was outside the 32 to 40 km corridor planned: a tight corridor and a tight aim could not both be had, so the corridor was widened to 44 km. The landing was outside the planned window (see the table). The two were accepted because every target that protects the craft held: heat, charge at the parachutes, symmetric parachutes, touchdown speed.

### The server's funds record

Every change of funds the server recorded for this step's flights, in order. The two players share one budget, so the total in the game's read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| UTC | What | Funds |
| --- | --- | --- |
| 09:50:18 | Contract advance (a contract accepted before the launch) | +18,000 |
| 09:51:13 | Rolling the craft out to the pad | -14,560 |
| 09:57:51 | First-time award | +9,600 |
| 10:00:13 | First-time award | +26,000 |
| 10:00:13 | First-time award | +26,400 |
| 10:00:30 | First-time award | +18,720 |
| 10:14:08 | First-time award | +26,000 |
| 10:14:27 | First-time award | +12,480 |
| 10:14:27 | Recovering the craft | +4,452 |
| | **Net for the step** | **+127,092** |

## What went wrong, and what we changed

- **Charge ran out at 10.2 km.** The pod has 10 units of its own and no battery once the Terrier tank has gone, so the probe lost control under the parachutes and drifted 28 km west. A battery on the pod, or solar panels (Electrics), fixes it.
- **A conflict of targets.** The periapsis corridor and the landing aim could not both be kept. The lesson is to decide in advance which one wins, and to stop and report when a target cannot be met.
- **The Goo** reached 95 % of its heat limit in the first practice run and was destroyed in the second, so it was left off the server craft. No Goo reading was taken.
- **A wrong warp end time** was announced. Use the tool's own end time.
- **A contract appeared after the flight** ("Science data from space around the Mun"), when the readings in hand might have completed it. Offers are read before a long warp.
- **A contract accepted but not flown on this probe:** the TD-12 decoupler test, flown and completed afterwards on a separate lob by Player A.
- No new numbered issue came from this step. R4-386 (a tool wait ended early on a server message) applied to every wait, and R4-387 and R4-388 shaped the craft (see [step 5](/ksp-ai-bridge-on-lmp/careers/01/first-orbit/) and [step 6](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-orbit/)).

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-09-mun-probe-pad.png" alt="Mun Probe 1 on the launch pad at dawn, winglets on three levels">
  <figcaption>Mun Probe 1 on the pad.</figcaption>
</figure>
