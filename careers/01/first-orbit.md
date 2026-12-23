---
layout: page
title: "Career 1, step 5: the first orbit, a lost probe, and a science lob"
permalink: /careers/01/first-orbit/
---

# Step 5: the first orbit (Orbiter 1), the lost Orbiter 2, and Science Orbiter 1

- **Flown:** 2026-12-23, partly: the first orbit reached and a science lob recovered; Orbiter 2 was lost at touchdown
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Flown by:** Player B, on the Career 1 server, 2026-12-23, 05:20 to 08:36 UTC
- **Before this:** [Step 4: the uncrewed test hops](/ksp-ai-bridge-on-lmp/careers/01/test-hops/)
- **Guide:** [all steps](/ksp-ai-bridge-on-lmp/careers/01/)

## Goal

Reach orbit around Kerbin with no crew aboard, and prove a round trip (de-orbit, entry, parachute, recovery) before any kerbal rides the same launcher. The contract is **Orbit Kerbin!** (advance 16,800; 31,200 funds, 10 reputation and 6 science on completion).

Three craft were flown, each for a different reason:

| Craft | Purpose | Result |
| --- | --- | --- |
| Orbiter 1 | First orbit | Orbit reached, contract completed. No way to come home: it stays in orbit |
| Orbiter 2 | Orbit and a full return, recovered | Orbit and entry worked. **The probe was destroyed at touchdown, at 4.3 m/s** |
| Science Orbiter 1 | New science from high above Kerbin, and a recovery | Recovered about 1 km from the aim. +65.8 science |

## Orbiter 1: the first orbit

**What the mission needs.** About 4,200 m/s of delta-v to a low orbit, a control unit that needs no crew (the Stayputnik probe core), and as few parts as possible, because the Vehicle Assembly Building at level 1 allows 30. The newest research was spent on the part that allows the design: **General Rocketry** (20 science, bought at about 05:34 UTC, science 32.7 to 12.7), which gives the BACC Thumper booster, the Reliant engine and the FL-T200 tank.

**Options weighed.** The same 28 to 30 science could buy only one node:

- **Stability** (18 science): winglets and a nose cone, to build the launcher from the Hammer boosters the career already has.
- **General Rocketry** (20 science): the Thumper first stage with a Swivel engine and FL-T200 tanks.

Flown in the offline practice game, the Hammer stack tumbled at Mach 1 and used all 30 parts on 13 small tanks. The Thumper design reached orbit as flown (79.7 by 75.5 km), and it leads on to Advanced Rocketry (the Terrier engine). General Rocketry was chosen. A second variant could not send its Mystery Goo reading home for lack of electric charge, so the final one carries three Z-100 batteries.

**The craft** (30 of 30 parts, 15.51 tonnes of the 18-tonne pad limit, 7,365 funds, delta-v 4,270 m/s in vacuum: Thumper 1,040, Swivel 3,229; lift-off thrust-to-weight 1.64), from the top:

| Part | Role |
| --- | --- |
| Stayputnik probe core | Control. No reaction wheel, so it cannot be pointed for a burn |
| 2HOT thermometer, Mystery Goo, Communotron 16-S antenna | Science, and a way to send it |
| Mk2-R radial parachute | Carried, not used on this flight |
| 3 x Z-100 batteries | 310 units of electric charge |
| 1.25 m heat shield, TD-12 decoupler | The entry end of the probe |
| 5 x FL-T200 tanks and the LV-T45 Swivel | The second stage |
| TD-12 decoupler, BACC Thumper | The first stage, fired alone |
| 12 Basic Fins | Keep the long thin stack straight |

**How it was flown.** `ksp_ascent` to 80 km (`max_q_kpa` 30, `turn_start_speed` 80, no warp). Every `ksp_wait` also carried a condition that a server message cannot satisfy (see [step 4](/ksp-ai-bridge-on-lmp/careers/01/test-hops/)). The build tool called the stack aerodynamically unstable, and so it was: at Mach 1.28 it was 14 degrees off the airflow and recovered, and in the coast at 52 km it tumbled by 59 degrees. The circularisation burn turned the craft 134 degrees off for 5 seconds with the engine's steering, and still worked. No part was lost.

**The check.** Orbit **87.5 by 79.8 km**, inclination 6.06 degrees, 180 m/s left; peak g 7.22 (the Swivel starting after the tumble); the contract completed 264 seconds after launch (UTC 05:41). The probe has no reaction wheel to point a de-orbit burn, so it **stays in orbit**.

**A science lesson.** At 83 km the thermometer reading had a recovered value of 0 and a sent value of 0, yet it was sent, spending 48 units of charge for nothing; the Goo reading was worth 2.3 if recovered and nothing if sent, and the probe cannot come home. The two subjects, "in space near Kerbin", had already been taken by earlier flights. From then on the value of a reading is read before it is taken or sent, and only new subjects are taken.

## Orbiter 2: a round trip, and a loss

**Why.** Before a crew rides a launcher, the whole trip down must be proven uncrewed. That needs a reaction wheel to point the de-orbit burn, which is the Small Inline Reaction Wheel of **Flight Control** (45 science, bought by Player A at about 06:36 UTC; science 67.1 to 22.1). Orbiter 2 is Orbiter 1 with the Goo replaced by the wheel (30 parts, 15.52 tonnes, 7,110 funds, lift-off thrust-to-weight 1.31) and with the Thumper's thrust limited to 80 %.

**The offline practice game showed why the limit.** With the Thumper at full thrust, three runs tumbled at Mach 1.0 to 1.2, at 9 to 10 km, right after the Thumper was dropped, even with the wheel working. The 80 % limit is a patch; the real cure is the winglets of **Stability**. In two limited runs the craft reached orbit (80.0 by 78.5 km), de-orbited (42.7 m/s, the wheel pointing within 1 degree, periapsis 30 km), opened its parachute (fully open about 997 m above ground), and landed at 1.1 to 1.2 m/s. The only target missed was heat: a battery reached 95 % of its limit on the way up. Moving the battery, the thermometer and the antenna onto the wheel, clipped into the probe and the shield, passed every target (hottest kept part 68 %), and that is the design that flew.

**Flown on the server** by Player B, launched at 06:59 UTC. Orbit 79.9 by 78.5 km, inclination 0.73. The de-orbit burn (42.7 m/s at game time 15,960) was pointed within 1 degree, the periapsis 31.1 km; the probe separated, entered shield first, and opened its parachute at 167 m/s and 8,996 m (fully open 652 m above the ground at 58 m/s).

**The loss.** At 07:34:27 UTC, at 346 m above sea level and 4.3 m/s under a fully open parachute, the bridge reported "structural failure at Small Inline Reaction Wheel" and the game reported that the vessel "crashed through terrain". The probe core exploded and the mission was lost. The landing was also far from the intended place (about 700 km west of the space centre): a rule of thumb for where a burn lands, used instead of the planner's own prediction, was wrong for a burn at that point of the orbit.

**What we know about the cause:**

- The flight recorder shows the probe hanging **about 32 degrees off vertical** under a single parachute mounted off the centre line, down to 2.7 m above the ground at 4.2 m/s.
- The parts clipped into each other (battery, thermometer, antenna) are a suspect, but the same design had landed three times in the offline practice game, at 1.1 to 4.8 m/s.
- The wheel is rated to survive 9 m/s, above the touchdown speed.
- The flight was not warping, and the server's clock was steady to the last second.

**Eight tries to repeat it, none broke:** the offline practice game (vertical set-downs from 500 m at 4.5 to 4.8 m/s, with parts clipped and not clipped, a spawn at 58 degrees pitch, a control with two chutes, the real craft as flown, probe stage only) and a run of the real craft on a second multiplayer server (hanging 57 degrees off vertical, landed intact at 4.6 to 4.7 m/s). The loss is filed as **R4-387**: an uncrewed probe was destroyed at a 4.3 m/s parachute touchdown, not reproduced in eight tries, cause not found. It is open for the next release, r5, and will be looked at again if a second landing is lost.

**What we changed.** Returning craft now carry parachutes **in symmetric pairs, or one on the centre line**, never a single off-centre parachute, and no part is clipped into another (the build tool's warning is read). Landings are aimed with the planner's prediction at ground where earlier hops have landed, or at water. There is no Orbiter 3: the round trip is proven instead by the uncrewed proof flight of the crewed orbiter ([step 6](/ksp-ai-bridge-on-lmp/careers/01/first-crewed-orbit/)).

Funds: 313,771 before launch, 300,011 after.

## Science Orbiter 1: a lob for new science

**Why a lob and not an orbit.** The Orbiter 2 line with a science instrument and winglets would reach orbit with only 33 m/s left, too little for a higher apoapsis and a de-orbit burn. A straight lob up to **265 km** needs less delta-v, passes through "space low" and "space high" (which pays more), and lands near the space centre by itself.

**The craft** (30 parts, 16.1 tonnes, 14,455 funds, delta-v 3,904 m/s, lift-off thrust-to-weight 1.35; **Stability**, 18 science, bought for the winglets): Stayputnik, reaction wheel, an SC-9001 Science Jr., the heat shield, a decoupler, 5 FL-T200 tanks, the Swivel, a decoupler, the Thumper limited to 85 %, 12 winglets and fins, a **symmetric pair** of Mk2-R parachutes, a Z-100 battery, a thermometer and a Mystery Goo. With only basic fins instead of winglets the same craft tumbled at Mach 1.

**The flight.** Thumper out at 49.5 s; the Swivel at 70 % throttle until the apoapsis reached 265,000 m (cut-off at 137 s, about 698 m/s left); a 240-second coast; at the top, run the science and close the instrument door and the Goo's cover; then a small prograde burn of 85 m/s placed 20 seconds ahead to aim the fall at the space centre (the tool `ksp_land` with `predict=true` shows where it lands; the planner's own correction refuses a steep lob). `ksp_land` with `deorbit=false` and `stage=true` separates, holds the shield forward and opens the parachutes.

| | Offline practice 1 | Offline practice 2 | Server |
| --- | --- | --- | --- |
| Apoapsis | 265.4 km | 265.2 km | 265.3 km |
| Landing aimed at | -0.50 / -78.01 | -0.38 / -78.25 | -0.39 / -78.20 |
| Landed | -0.49 / -78.01 | -0.37 / -78.24 | -0.38 / -78.19 |
| Touchdown | 3.1 m/s | 3.1 m/s | 3.2 m/s |
| Parachutes fully open | 997 m above ground | 996 m | 998 m |
| Peak g | 12.3 | 12.3 | 12.3 (7.9 at the opening) |

The server flight, 08:22 to 08:36 UTC, was flown after the crewed orbit flight had landed, because the server's clock runs in real time and only one flight should be in the air at a time.

**Science taken at 263.6 km** ("in space high over Kerbin"), all recovered:

| Experiment | Recovered | If sent |
| --- | --- | --- |
| Materials Study (Science Jr.) | 37.5 | 13.1 |
| Temperature Scan | 12 | 6 |
| Mystery Goo | 15 | 4.5 |

Science went from 16.1 to 81.9 (+65.8). Funds 326,579 to 317,494 (the craft cost 14,455); reputation stayed at 109. A 12 g peak at entry is a probe's profile, not a crew's.

**Findings.** "Space low" subjects are now worth nothing; "space high" is new, and worth about three times as much when recovered. A lob needs no de-orbit burn: one degree of pitch moves the landing about three degrees of longitude, and a small prograde burn does the rest.

Craft files: [Orbiter-1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Orbiter-1.craft) (save it as `Orbiter 1.craft` in your save's `Ships/VAB` folder); [Orbiter-2.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Orbiter-2.craft) (save it as `Orbiter 2.craft` in your save's `Ships/VAB` folder); [Science-Orbiter-1.craft](/ksp-ai-bridge-on-lmp/careers/01/craft/Science-Orbiter-1.craft) (save it as `Science Orbiter 1.craft` in your save's `Ships/VAB` folder).

### The server's funds record

Every change of funds the server recorded for this step's flights, in order. The two players share one budget, so the total in the game's read-outs also moves with the other player's flights. A minus is funds spent and a plus is funds earned: a craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| UTC | What | Funds |
| --- | --- | --- |
| 05:36:18 | Rolling Orbiter 1 out to the pad | -7,365 |
| 05:38:20 | First-time award | +9,600 |
| 05:39:19 | First-time award | +9,600 |
| 05:40:54 | Contract reward | +48,000 |
| 05:40:54 | Contract reward | +31,200 |
| 05:40:54 | First-time award | +24,000 |
| 06:59:00 | Rolling Orbiter 2 out to the pad (lost at touchdown: nothing recovered) | -7,055 |
| 08:22:11 | Rolling Science Orbiter 1 out to the pad | -14,455 |
| 08:36:22 | Recovering Science Orbiter 1 | +5,370 |
| | **Net for the step** | **+98,895** |

## What it takes to build each craft

| | Orbiter 1 | Orbiter 2 | Science Orbiter 1 |
| --- | --- | --- | --- |
| Total cost | 7,365 funds, paid at roll-out | 7,055 funds paid at roll-out (the build tool said 7,110) | 14,455 funds paid at roll-out; 5,370 comes back at recovery |
| Research | 90 science: Engineering 101 (5), Basic Rocketry (5), Survivability (15), Basic Science (45), General Rocketry (20; Thumper, FL-T200) | 135: the same, and Flight Control (45; reaction wheel) | 153: the same, and Stability (18; winglets) |
| Buildings | Vehicle Assembly Building level 1 at its limit (30 parts); Launch Pad level 1 (15.51 tonnes of 18) | The same (15.52 tonnes) | The same (16.1 tonnes). Mission Control and Tracking Station level 2 for the aiming burn |
| Also needed | No crew; the "Orbit Kerbin!" contract accepted before launch | No crew | No crew |

## What went wrong

- **A tumble in the first Orbiter 1 design** (Hammer boosters): the stack could not pass Mach 1. Changed to the Thumper design.
- **The thermometer reading sent for nothing**, and a reading carried by a probe that cannot come home. New rule: read the recovered and sent values before taking or sending a reading.
- **R4-387, Orbiter 2 lost at touchdown**, cause not found (above).
- **The wrong landing aim**: a rule of thumb used in place of the planner's prediction. Use the prediction.
- **R4-386, a tool wait ended early on a server message**, and **R4-388** (part ids are new at every launch, not a fault: read them again after each roll-out), both found on other flights of the day.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-05-orbiter-1-pad.png" alt="Orbiter 1 on the launch pad at night">
  <figcaption>Orbiter 1 on the pad, at night.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-05-orbiter-2-pad.png" alt="Orbiter 2 on the launch pad before dawn">
  <figcaption>Orbiter 2 on the pad, before its only flight.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-05-science-orbiter-chutes.png" alt="Science Orbiter 1 under its pair of parachutes at 11 km, the coast below">
  <figcaption>Science Orbiter 1 coming home under its symmetric pair of parachutes, at 11 km.</figcaption>
</figure>
