---
layout: page
title: "Keeping time on two clocks"
permalink: /careers/01/two-clocks/
---

Every event in this career happens on two clocks at once. This page says how we read them, why the difference matters on a shared live flight, and which cycles in the Kerbol system shape the plan for this career and the next. The day-by-day record is on the [timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/).

## The two clocks

**Earth time** is the calendar on the wall: UTC, with Los Angeles time (PST, UTC minus 8 hours) beside it.

**Kerbin time** is the Kerbin calendar. A Kerbin day is 6 hours long and a Kerbin year has 426 days, so a date reads like "Year 1, Day 13, 05:03". The mission clock counts it in seconds since the start (UT), and we give that number too when the exact moment matters. We use the standard Kerbin calendar, as the Kerbal Space Program wiki defines it, and give it no name of our own.

## How the server's clock moves

The career runs on one multiplayer server, and the server keeps one Kerbin clock for everybody. It runs at one Kerbin second per real second, all day and night, whether anyone is playing or not. So a probe parked at the Mun keeps going round, and a craft on its way to Minmus keeps coasting, even while the players are away.

**Time warp only goes forward.** When a player warps (to wait for a burn point, a transfer window or an arrival), that player's clock moves ahead first. The server then moves its own simulation to that newest time and tells every other player who is behind to move forward to it; each does so at the next safe moment, never in the middle of a burn, an ascent or a landing. So after a warp everyone ends up on the same, newest Kerbin time, and it never goes back. That gives the one rule the timeline is built on:

**Kerbin time since the start = Earth time since the server started + all the time warped**

The difference is how far Kerbin is ahead of the wall clock, and it only grows. On day 1 the server ran about 10 hours of Earth time and the players warped about 67 hours on top, so Kerbin lived about 77 hours: almost eight Kerbin hours for each Earth hour. The Mun flyby alone took about 18 hours of Kerbin time in 24 minutes of ours.

## Why we track it

1. **Events move with the warp.** Every craft in flight is carried along. A warp by one player brings every other craft's next event (a burn point, a sphere-of-influence change, an arrival, an entry) closer in Earth time. With two players on one clock, each warp is announced with its end time first, nobody warps while the other is in an ascent, a burn, a landing or an entry, and all arrivals at one body are kept on one timeline.
2. **A timed event is a real-world deadline.** Because the clock keeps running, an arrival or an encounter happens at a fixed Earth time unless someone warps to it earlier. When a craft must be flown at that moment, we post "no warps past this time" as soon as the moment is known.
3. **Contracts run on Kerbin days.** Offers expire and deadlines fall due in Kerbin time, so a long warp can cost an offer: doable offers are accepted before any long warp.
4. **Daylight and radio contact follow each body's day.** Minmus turns once in about 11 h 13 min. A probe on its surface sees Kerbin (and can send its data home) for only part of that day, and its solar panels work only in daylight. Our first Minmus lander had to wait on the ground (two short warps) until Kerbin rose above its horizon before the readings could be sent; in the simulator the wait was about 4 hours of Kerbin time.
5. **The geometry at the moment decides the cost.** The plane of an arrival orbit depends on when the transfer starts. On the same day, a run in the simulator arrived in a polar orbit over Minmus and the live flight in an orbit only 7 degrees from the equator, so the planned landing site was out of reach and a site under the new track was chosen.
6. **It is the plan for the next career.** Transfer windows to the planets come round on fixed cycles (below). Waiting for a window means warping the shared clock, perhaps by a Kerbin year or more, so the time of each trip is planned with both players' timelines in view.

## The cycles that shape the plan

Approximate values from stock Kerbal Space Program. "Window from Kerbin every" is how often the planet lines up with Kerbin for a transfer (the synodic period); one Kerbin day is 6 hours.

| Body | Goes round (orbital period) | Window from Kerbin every | Notes |
| --- | --- | --- | --- |
| Kerbin | 1 year = 426 Kerbin days (about 9.2 million s) | none | Day 6 h; a low orbit takes about 30 min |
| The Mun | 6.4 Kerbin days (38.6 h) | about every 30 min from a low Kerbin orbit | Always shows Kerbin the same face |
| Minmus | 49.9 Kerbin days (299 h) | waits for its tilted orbit (about 6 degrees): the cheapest departure can be days away | Its own day is about 11 h 13 min |
| Moho | 102.6 days | about 135 days | Innermost planet |
| Eve | 261.9 days | about 680 days (1.6 Kerbin years) | |
| Duna | 801.6 days | about 910 days (2.1 Kerbin years) | |
| Dres | 2,217 days | about 527 days | |
| Jool | 4,845 days | about 467 days | |
| Eeloo | 7,268 days | about 453 days | |

So a mission to Duna that just misses its window waits about two Kerbin years for the next one, which on the shared clock means a long warp for everyone.

## How we read the clocks

- **The server's start** is the zero of the timeline (Career 1: 23 December 2026, 02:53:35 UTC).
- **Kerbin time now** is read from the server (its clock and the time warped so far), never estimated.
- **Each day of the run** gets one row: the Earth date, the Kerbin date at the end of the day, Kerbin time since the start, how much of it was lived in real time and how much was warped.
- **Each event** gets its Earth time (UTC and PST) and its Kerbin date; when a warp compressed it, the row says how much Kerbin time passed in how much of ours.
- **Each update** carries both clocks read at the same moment, for example: Earth 23 Dec 2026, 13:02 UTC (05:02 PST) / Kerbin Year 1, Day 13, 05:03.
