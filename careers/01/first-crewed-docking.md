---
layout: page
title: "Mission 38: Crew Ferry 1 v2, the first crewed docking"
permalink: /careers/01/first-crewed-docking/
---

# Mission 38: Crew Ferry 1 v2, the first crewed docking

- **Flown:** yes, in a live flight: roll-out and lift-off at Y1 D303 00:36, orbit at Y1 D303 00:41, docked with the station core at Y1 D303 05:27, undocked at Y1 D303 05:28, splashdown at sea at night at Y1 D303 05:47, recovered at Y1 D303 05:48. The whole profile flew, and the crew of three and the craft were recovered
- **Craft flown:** [Crew Ferry 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/crew-ferry-1/), version v2, held on the pad by six launch clamps, and the station core [Dock Target 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/dock-target-1/) (all craft: [the craft list](/ksp-ai-bridge-on-lmp/careers/01/crafts/))
- **Release:** the r4 release of the two software forks, the [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release) and the [LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release)
- **Directed by:** Senior Flight Director Jack G, in a live flight, with [Matgel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/matgel-kerman/), pilot, in command, [Nelfield Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/nelfield-kerman/), scientist, and [Gwenwise Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/gwenwise-kerman/), engineer, aboard. The station core had been put in orbit by Flight Director Margaret H at [Mission 24](/ksp-ai-bridge-on-lmp/careers/01/first-docking/)
- **Before this:** [Mission 37: Sat Probe 7 v3, an equatorial orbit of Kerbin](/ksp-ai-bridge-on-lmp/careers/01/sat-probe-7-v3/)
- **Guide:** [all missions](/ksp-ai-bridge-on-lmp/careers/01/)
- **News story:** [Three kerbals dock with the station](/ksp-ai-bridge-on-lmp/news/first-crewed-docking/)

Dates are Kerbin dates, written Y1 D02 00:29 (year 1, day 2, 00:29): a Kerbin day has 6 hours and a year 426 days. How they map to Earth time and date is on [Keeping time on two clocks](/ksp-ai-bridge-on-lmp/careers/01/two-clocks/). The flight took about 5 h 11 min of Kerbin time from lift-off to splashdown, most of it in warps. MET is mission elapsed time: [the time elapsed since launch](https://en.wikipedia.org/wiki/Mission_Elapsed_Time). Funds are written in K$ (see [Terms and parts](/ksp-ai-bridge-on-lmp/careers/01/game-terms/)).

## Mission objective

Carry a crew of three to the station core Dock Target 1 in its orbit of [Kerbin](/ksp-ai-bridge-on-lmp/careers/01/game-terms/#worlds), [rendezvous](https://en.wikipedia.org/wiki/Space_rendezvous) with it and [dock](https://en.wikipedia.org/wiki/Docking_and_berthing_of_spacecraft), put one kerbal out on the ladder while the two craft were joined, undock, leave the station whole in orbit, and bring the crew home to a splashdown at sea.

This was the first docking with a crew aboard. The uncrewed docking of [Mission 24](/ksp-ai-bridge-on-lmp/careers/01/first-docking/) had been flown by Margaret H, and this mission was the first docking between the craft of the two Flight Directors: the station core was Margaret H's, the ferry was Jack G's. The crew was Matgel Kerman, pilot, in command, Nelfield Kerman, scientist, and Gwenwise Kerman, engineer.

## The vehicle, and why it was chosen

**Crew Ferry 1 v2** (52 parts, 118.655 metric tons, K$48,576 paid at roll-out) is the three-seat crew ferry [Crew Ferry 1](/ksp-ai-bridge-on-lmp/careers/01/crafts/crew-ferry-1/) with six launch clamps added to the 46-part design. From the top: a Mk1-3 command pod with a docking port on its nose, a launch escape system, six parachutes, four RCS blocks and a heat shield, then a service stage with a tank, two batteries and a Terrier engine, a Skipper upper stage with four fins, and a Jumbo-64 tank with a Mainsail and six Thumper boosters. The build tool's stage table gave 1,620, 749, 2,414 and 891 m/s in a vacuum, from the first stage up. The part list and the clamp layout are on the craft page.

**Why this craft.** A station needs a way to carry kerbals to it and bring them back. The ferry has a docking port and RCS for the last metres, enough engine for the phasing and the return burn, and a pod that comes home on parachutes. Launch clamps had been the standard since [Mission 27](/ksp-ai-bridge-on-lmp/careers/01/td-25-hop-1/), so the ferry was built with clamps from its first live version. The version with clamps was built, climbed to orbit and passed a pad abort in the simulator before the live flight.

**The port.** In the simulator the ferry's docking port read "PreAttached" because of the decoupler that had stood on its face during the climb. The port had to be switched to "Ready" with its own "Undock Node" action before the docking call. The same was done live.

## What it takes to build it

| | Crew Ferry 1 v2, first live flight |
| --- | --- |
| Total cost | K$48,576, paid at roll-out; K$1,200 came back when the six clamps were recovered |
| Buildings | None bought for this flight |
| Crew | Matgel Kerman, pilot, in command; Nelfield Kerman, scientist; Gwenwise Kerman, engineer |
| Target | Dock Target 1, the station core of Mission 24, in orbit at about 101 by 99 km |
| Also needed | A roll-out check: the structure read "sound" (clamp joint 4.4 percent of its load) and all 52 of 52 parts were present; the launch escape system set to 65 percent thrust; a whole rehearsal in the simulator first |

## Flight profile

Jack G alone, one live flight. The bridge's programs flew the ascent and the burns; single tool calls did the rest.

| Phase | What happened |
| --- | --- |
| Pad | 52 of 52 parts present, structure "sound", clocks in sync. Escape system at 65 percent thrust |
| Launch | `ksp_launch`, then `ksp_ascent`. Pitch 90 degrees and heading 0.4 unchanged at lift-off, no tilt. The six clamps let go at ignition (52 parts to 46, read 2.8 s after lift-off). The tower left at 31 km |
| Orbit | 104.0 by 100.6 km, inclination 0.12 degrees, MET 295 s, 2,541 m/s left. The Skipper stage was dropped, leaving the Terrier stage with 1,048 m/s |
| Rendezvous | `ksp_plan rendezvous` gave a first burn of 1.32 m/s and a phasing burn of 21.2 m/s (periapsis 77.3 km, above the air). A warp of 14,689 s to 640 s before the meeting. A velocity match of 19.2 m/s. In all 41.7 m/s of engine. The ferry stopped 42.6 m from the target's port at 0.1 m/s. An approach plan is refused inside 220 m, so none was flown |
| Port | `ksp_control rcs=true`, then `ksp_dock ports`: the ferry's port "PreAttached", the target's "Ready". The "Undock Node" action on the ferry's port turned it to "Ready" |
| Docking | `ksp_dock dock`: docked, 37 parts joined, 5.1 units of monopropellant used (30 to 24.9), about 115 s from the call. Both ports read "Docked". The joined craft read as a station with three crew aboard |
| Spacewalk | Nelfield Kerman out on the ladder, without letting go, and back aboard in a few seconds |
| Undocking | `ksp_dock undock` on the ferry's port. Control stayed with the station half, so the pod was selected again by name (18 parts, 3 crew, 1,016 m/s); a 4 s RCS push backed it away. The station of 19 parts stayed whole, 11 m away |
| De-orbit | `ksp_land` with no spot: 58.5 m/s given for 58.6 planned, periapsis 29.5 km. The service stage was dropped by hand 420 s before the air |
| Entry and splashdown | In the air at 2,092 m/s, parachutes out at 16,229 m and 480 m/s, open at 3.3 m/s. Splashed down in water at latitude 0.085, longitude 157.999 at 3.2 m/s, peak 8.4 g, at night |

## Flight log, command by command

The ferry's warps in this flight (7 on the server's record) moved the shared clock forward by 17,273 s in all, about 0.8 Kerbin days.

| Command | What happened | When (Kerbin) |
| --- | --- | --- |
| `ksp_launch`, roll-out | Crew Ferry 1 v2 rolled out (-K$48,576). Roll-out check: structure "sound", 52 of 52 parts, clocks in sync. Escape system at 65 percent | Y1 D303 00:36 |
| Program: `ksp_ascent` | Lift-off; the six clamps let go at ignition (+K$1,200 when recovered); tower off at 31 km | Y1 D303 00:36 |
| Program ended | Orbit 104.0 by 100.6 km; Skipper stage dropped | Y1 D303 00:41 |
| `ksp_plan rendezvous`, execute node | Two rendezvous burns, 1.32 m/s and 21.2 m/s | Y1 D303 00:49 and Y1 D303 01:09 |
| `ksp_warp` | A warp of 14,689 s to 640 s before the meeting | Y1 D303 01:09 to Y1 D303 05:25 |
| `ksp_plan match_velocity`, execute node | Velocity match of 19.2 m/s, the last burn; 42.6 m from the target's port at 0.1 m/s | Y1 D303 05:25 |
| `ksp_control rcs=true`, `ksp_dock ports` | The ferry's port read "PreAttached"; the "Undock Node" action turned it to "Ready" | Y1 D303 05:25 to Y1 D303 05:27 |
| `ksp_dock dock` | Docked, 37 parts joined, 5.1 units of monopropellant used. An award of K$4,800 at the docking | Y1 D303 05:27 |
| `ksp_eva` | Nelfield Kerman on the ladder and back aboard. The server paid K$12,000, +1 science and +0.88 reputation, the first spacewalk in Kerbin orbit that it paid | Y1 D303 05:27 |
| `ksp_dock undock` | The two craft separated; Dock Target 1 stayed whole in its orbit of 101.0 by 98.5 km | Y1 D303 05:28 |
| `ksp_land`, service stage dropped | De-orbit burn 58.5 m/s; the service stage dropped by hand before the air | Y1 D303 05:29 |
| Entry | In Kerbin's air at 2,092 m/s | Y1 D303 05:30 |
| Parachutes | Out at 16,229 m and 480 m/s; open at 3.3 m/s | Y1 D303 05:30 to Y1 D303 05:47 |
| Program ended | Splashed down at night at 3.2 m/s | Y1 D303 05:47 |
| Recovery | Crew Ferry 1 v2 and the crew of three recovered: +K$2,770, +0.28 science | Y1 D303 05:48 |

## Mission results

- **The profile:** every phase flew: orbit, rendezvous, docking with 37 parts joined, a spacewalk on the ladder, a clean undocking, a de-orbit burn, an entry, a splashdown at sea at night and recovery.
- **The first crewed docking:** the first time a crew docked in orbit, and the first docking between two Flight Directors' craft. The uncrewed docking of [Mission 24](/ksp-ai-bridge-on-lmp/careers/01/first-docking/) was the first docking.
- **The station:** Dock Target 1 stayed whole in orbit at 101.0 by 98.5 km.
- **Monopropellant:** 5.1 units used for the docking, from 30 to 24.9.
- **Engine delta-v:** 41.7 m/s for the rendezvous and 58.5 m/s for the de-orbit.
- **Crew G budget:** 2,307 for each of the three on the entry, 3.8 percent of the crew limit (bar 51,000), peak 8.4 g per frame.
- **The crew afterward:** [Matgel Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/matgel-kerman/), [Nelfield Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/nelfield-kerman/) and [Gwenwise Kerman](/ksp-ai-bridge-on-lmp/careers/01/kerbals/gwenwise-kerman/) are available at the Space Center. Their levels were not read again after the recovery.
- **Research:** none bought.
- **Science:** +1.28 (+1 with the spacewalk, +0.28 at the recovery).
- **Reputation:** +1.32 (+0.44 at the docking, +0.88 with the spacewalk).
- **Heat at entry:** not read.

### Program funds, from the server's record

Every change of funds the server recorded for this flight, in order. A minus is funds spent and a plus is funds earned. A craft's price is paid when it rolls out to the pad, and part of it comes back when the craft is recovered.

| What | Funds | When (Kerbin) |
| --- | --- | --- |
| Rolling Crew Ferry 1 v2 out to the pad | -K$48,576 | Y1 D303 00:36 |
| Recovery of the six launch clamps | +K$1,200 | Y1 D303 00:36 |
| An award at the docking | +K$4,800 | Y1 D303 05:27 |
| The spacewalk | +K$12,000 | Y1 D303 05:27 |
| Recovery of Crew Ferry 1 v2 | +K$2,770 | Y1 D303 05:48 |
| **Net for the flight** | **-K$27,806** | |

The warps, the burns and the docking changed nothing else.

## What we learned in the simulator

The whole profile was flown twice in the simulator against a copy of Dock Target 1 in a 100 km orbit, with a stand-in crew of three. The ferry cannot fly with no one aboard, since it has no probe core, so both rehearsals were crewed.

| Phase | Rehearsal 1 | Rehearsal 2 | Live |
| --- | --- | --- | --- |
| Orbit | 103.9 by 100.6 km | 103.9 by 100.6 km | 104.0 by 100.6 km |
| Engine, rendezvous and approach | 29.0 m/s | 61.1 m/s | 41.7 m/s |
| Time to dock after the call | 151 s | 152 s | about 115 s |
| Monopropellant for the docking | 16.1 units | 15.7 units | 5.1 units |
| De-orbit | 59.7 m/s | 59.8 m/s | 58.5 m/s |
| Service stage | kept | dropped | dropped |
| Entry peak | 10 g | 8.81 g | 8.4 g |
| Crew G budget | 5,775 | 2,977 | 2,307 |
| Touchdown | 4.2 m/s | 3.3 m/s | 3.2 m/s |

- **The clamps.** The lift-off was clean in the simulator: turn rate 0.0 degrees per second for the first 4 s, pitch 90 and heading 0.4 unchanged, and the clamps gone at ignition. A pad abort with the six clamps on gave a crew G budget of 1,980 (3.3 percent of the limit), peak 8.95 g, parachutes open at 3.3 m/s.
- **The two rendezvous geometries.** The target stood far ahead in phase, so the engine figures differ between rehearsals; the live geometry sat between them.
- **The approach.** In the simulator the approach plan stopped 200 m from the port and the docking program flew the rest, closing fast far out and slowly at the end: 16 units of monopropellant. Live, the velocity match ended 42.6 m from the port, inside the 220 m limit of the approach plan, and the docking program closed at 0.5 m/s under 50 m: 5.1 units.
- **The service stage.** The landing program does not drop the service stage by itself. Left on, it raised the entry to 10 g and the crew G budget to 5,775, still 9.6 percent of the limit; dropped by hand, the budget fell to about 2,300 to 3,000. The live flight dropped it 420 s before the air.
- **The spacewalk.** In the simulator a crew member went out on the ladder and came back aboard in 3 s.

## Anomalies in the live flight, and lessons learned

- **Nothing broke.** The structure read "sound" at roll-out, the clamps let go cleanly, the docking joined 37 parts and the station was whole after the undocking.
- **The approach plan is refused inside 220 m.** After a velocity match that ends within 100 m, dock from there.
- **Control stays with the station half.** After an undocking the program flies the half that kept the station's identity. Select the ferry by name before any burn; the station's identity changes at every docking and undocking, so list it again by name.
- **The ferry's heat peak was not watched** in this flight.
- **The crew levels read unchanged** right after the recovery; the earlier recovery showed the new levels at once, so they are read again later.

## Pictures

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-38-crew-ferry-1-v2-pad-clamps.png" alt="The crew ferry on the pad in daylight, held in six clamp towers">
  <figcaption>Crew Ferry 1 v2 on the pad in daylight, held in its six clamp towers, before lift-off at Y1 D303 00:36.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-38-crew-ferry-1-v2-approach.png" alt="A small craft against the stars with Kerbin's blue edge at the left">
  <figcaption>The ferry close to Dock Target 1 before docking.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-38-crew-ferry-1-v2-docked.png" alt="The two craft joined, small and dark, over Kerbin's night side with coastlines below">
  <figcaption>The two craft docked at Y1 D303 05:27, small and dark over the night side of Kerbin.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-38-crew-ferry-1-v2-docked-spacewalk.png" alt="Almost the same view of the joined craft over Kerbin's night side">
  <figcaption>The joined craft during the spacewalk, in almost the same view; the spacewalker is too small to make out.</figcaption>
</figure>

<figure>
  <img src="/ksp-ai-bridge-on-lmp/assets/images/career-38-crew-ferry-1-v2-splashdown-night.png" alt="A tiny pale dot on a dark sea under the Milky Way">
  <figcaption>The splashdown at night at Y1 D303 05:47: the pod is a tiny pale dot on the dark sea under the Milky Way.</figcaption>
</figure>

**What comes next:** Dock Target 1 stays in orbit as the program's station, and the program plans its next flight.
