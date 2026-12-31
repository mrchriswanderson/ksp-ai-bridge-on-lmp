---
layout: page
title: "Keeping time on two clocks"
permalink: /careers/01/two-clocks/
---

Every date in Career 1 is a Kerbin date, written the way the program's clocks write it. This page is the key: how to read a Kerbin date, what MET is, and how to convert a Kerbin date into Earth time and date. It is the only page of the site that shows Earth time. The day-by-day record is on the [timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/).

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

## Reading a Kerbin date

A Kerbin date is written **Y1 D02 00:29**: year 1, day 2, 00:29 on the Kerbin clock. A Kerbin day is 6 hours long and a Kerbin year has 426 days. The mission clock also counts the same moment in seconds since the start, called UT; we give that number when the exact moment matters. We use the standard Kerbin calendar, as [the Kerbal Space Program wiki defines it](https://wiki.kerbalspaceprogram.com/wiki/Time), and give it no name of our own.

**MET.** During a mission, the time elapsed since launch is called [Mission Elapsed Time](https://en.wikipedia.org/wiki/Mission_Elapsed_Time), or MET for short. The flight logs count MET in seconds.

## How the Kerbin clock moves

The career runs on one multiplayer server, and the server keeps one Kerbin clock for everybody. It runs at one Kerbin second per Earth second, all day and night, whether anyone is playing or not.

**Time warp only goes forward.** When a player warps, that player's clock moves ahead first. The server then moves its own simulation to that newest time and tells every other player who is behind to move forward to it; each does so at the next safe moment, never in the middle of a burn, an ascent or a landing. So after a warp everyone ends up on the same, newest Kerbin time, and it never goes back.

## Converting a Kerbin date to Earth time and date

The server started on 23 December 2026 at 02:53:35 UTC (22 December 18:53:35 in Los Angeles) at **Y1 D01 00:00**, UT 0. Earth time is UTC; Los Angeles time (PST) is UTC minus 8 hours. Two rules give every conversion:

1. **Between warps one Kerbin second passes for each Earth second.** So from any row of the table below, add the Kerbin seconds to the Earth time.
2. **A warp adds its seconds at once.** In the table, the Kerbin date of a warp row is the date after the warp; the Kerbin date just before it is that value minus the seconds added.

As a formula: **Kerbin time since the start = Earth time since the server started + all the time warped.**

**To convert a Kerbin date:** the table runs from the newest time at the top down to the server's start at the bottom. Find the first row, reading down, that is at or before the date (the same Kerbin day usually has one), take the difference in minutes and seconds between the date and that row, and add it to the Earth time of that row. Example: the first crewed orbit was recovered at **Y1 D02 00:29**. The row "23 Dec 09:00:00 UTC = Y1 D02 00:11" is the nearest one before it; 00:29 is 18 minutes after 00:11, so the recovery was at 09:18 UTC, 01:18 in Los Angeles, on 23 December.

**To convert an Earth time:** do the same the other way: take the nearest row at or before the Earth time and add the Earth minutes and seconds to its Kerbin date, provided no warp falls between them (if one does, add its seconds too).

The table lists, newest first, one row per Earth hour and every warp of an hour of Kerbin time or longer, up to 31 December at 14:11:46 UTC (06:11:46 on 31 December in Los Angeles). Shorter warps are not listed, so a date near a short warp can be off by the seconds that warp added. The table is updated as the career goes on.

| Kerbin date | Earth UTC and Los Angeles | UT (s) | What |
| --- | --- | --- | --- |
| Y8 D265 00:31 | 31 Dec 14:11:46 UTC<br>31 Dec 06:11:46 PST | 70,115,504 | the time this table was refreshed |
| Y8 D265 00:19 | 31 Dec 14:00:00 UTC<br>31 Dec 06:00:00 PST | 70,114,798 | hour mark |
| Y8 D264 05:31 | 31 Dec 13:11:29 UTC<br>31 Dec 05:11:29 PST | 70,111,887 | warp +10,143 s (0.5 Kerbin days) |
| Y8 D264 02:30 | 31 Dec 13:00:00 UTC<br>31 Dec 05:00:00 PST | 70,101,054 | hour mark |
| Y8 D264 01:30 | 31 Dec 12:00:00 UTC<br>31 Dec 04:00:00 PST | 70,097,454 | hour mark |
| Y8 D264 01:03 | 31 Dec 11:32:22 UTC<br>31 Dec 03:32:22 PST | 70,095,796 | warp +278,008 s (12.9 Kerbin days) |
| Y8 D251 01:25 | 31 Dec 11:07:34 UTC<br>31 Dec 03:07:34 PST | 69,816,300 | warp +205,803 s (9.5 Kerbin days) |
| Y8 D241 04:07 | 31 Dec 11:00:00 UTC<br>31 Dec 03:00:00 PST | 69,610,042 | hour mark |
| Y8 D241 04:06 | 31 Dec 10:59:18 UTC<br>31 Dec 02:59:18 PST | 69,610,000 | warp +379,753 s (17.6 Kerbin days) |
| Y8 D224 00:33 | 31 Dec 10:55:09 UTC<br>31 Dec 02:55:09 PST | 69,229,999 | warp +361,762 s (16.7 Kerbin days) |
| Y8 D207 02:03 | 31 Dec 10:54:29 UTC<br>31 Dec 02:54:29 PST | 68,868,196 | warp +18,099 s (0.8 Kerbin days) |
| Y8 D206 02:59 | 31 Dec 10:52:51 UTC<br>31 Dec 02:52:51 PST | 68,849,999 | warp +379,864 s (17.6 Kerbin days) |
| Y8 D188 05:26 | 31 Dec 10:50:37 UTC<br>31 Dec 02:50:37 PST | 68,470,000 | warp +379,894 s (17.6 Kerbin days) |
| Y8 D171 01:53 | 31 Dec 10:48:50 UTC<br>31 Dec 02:48:50 PST | 68,089,999 | warp +379,865 s (17.6 Kerbin days) |
| Y8 D153 04:19 | 31 Dec 10:46:35 UTC<br>31 Dec 02:46:35 PST | 67,709,999 | warp +379,865 s (17.6 Kerbin days) |
| Y8 D136 00:46 | 31 Dec 10:44:19 UTC<br>31 Dec 02:44:19 PST | 67,329,999 | warp +379,864 s (17.6 Kerbin days) |
| Y8 D118 03:13 | 31 Dec 10:42:05 UTC<br>31 Dec 02:42:05 PST | 66,950,000 | warp +379,894 s (17.6 Kerbin days) |
| Y8 D100 05:40 | 31 Dec 10:40:19 UTC<br>31 Dec 02:40:19 PST | 66,570,000 | warp +379,865 s (17.6 Kerbin days) |
| Y8 D83 02:06 | 31 Dec 10:38:02 UTC<br>31 Dec 02:38:02 PST | 66,189,999 | warp +379,863 s (17.6 Kerbin days) |
| Y8 D65 04:33 | 31 Dec 10:35:47 UTC<br>31 Dec 02:35:47 PST | 65,810,000 | warp +379,867 s (17.6 Kerbin days) |
| Y8 D48 00:59 | 31 Dec 10:33:34 UTC<br>31 Dec 02:33:34 PST | 65,429,999 | warp +377,861 s (17.5 Kerbin days) |
| Y8 D30 03:43 | 31 Dec 10:14:34 UTC<br>31 Dec 02:14:34 PST | 65,050,999 | warp +364,865 s (16.9 Kerbin days) |
| Y8 D13 04:19 | 31 Dec 10:12:19 UTC<br>31 Dec 02:12:19 PST | 64,685,999 | warp +364,859 s (16.9 Kerbin days) |
| Y7 D422 04:46 | 31 Dec 10:00:00 UTC<br>31 Dec 02:00:00 PST | 64,320,402 | hour mark |
| Y7 D422 04:37 | 31 Dec 09:50:28 UTC<br>31 Dec 01:50:28 PST | 64,319,830 | warp +18,791 s (0.9 Kerbin days) |
| Y7 D421 04:33 | 31 Dec 09:00:00 UTC<br>31 Dec 01:00:00 PST | 64,298,010 | hour mark |
| Y7 D421 04:33 | 31 Dec 08:59:50 UTC<br>31 Dec 00:59:50 PST | 64,298,000 | warp +50,152 s (2.3 Kerbin days) |
| Y7 D419 01:23 | 31 Dec 08:00:00 UTC<br>31 Dec 00:00:00 PST | 64,243,387 | hour mark |
| Y7 D419 01:16 | 31 Dec 07:53:42 UTC<br>30 Dec 23:53:42 PST | 64,243,009 | warp +15,207 s (0.7 Kerbin days) |
| Y7 D418 01:44 | 31 Dec 07:00:00 UTC<br>30 Dec 23:00:00 PST | 64,223,044 | hour mark |
| Y7 D418 01:01 | 31 Dec 06:43:22 UTC<br>30 Dec 22:43:22 PST | 64,220,500 | warp +96,816 s (4.5 Kerbin days) |
| Y7 D413 03:24 | 31 Dec 06:00:00 UTC<br>30 Dec 22:00:00 PST | 64,121,081 | hour mark |
| Y7 D413 02:30 | 31 Dec 05:12:53 UTC<br>30 Dec 21:12:53 PST | 64,117,803 | warp +14,914 s (0.7 Kerbin days) |
| Y7 D412 03:41 | 31 Dec 05:00:00 UTC<br>30 Dec 21:00:00 PST | 64,100,466 | hour mark |
| Y7 D412 03:33 | 31 Dec 04:52:14 UTC<br>30 Dec 20:52:14 PST | 64,100,000 | warp +129,988 s (6.0 Kerbin days) |
| Y7 D406 03:25 | 31 Dec 04:50:22 UTC<br>30 Dec 20:50:22 PST | 63,969,900 | warp +379,863 s (17.6 Kerbin days) |
| Y7 D388 05:51 | 31 Dec 04:48:05 UTC<br>30 Dec 20:48:05 PST | 63,589,900 | warp +379,860 s (17.6 Kerbin days) |
| Y7 D371 02:18 | 31 Dec 04:45:45 UTC<br>30 Dec 20:45:45 PST | 63,209,900 | warp +379,826 s (17.6 Kerbin days) |
| Y7 D353 04:45 | 31 Dec 04:42:51 UTC<br>30 Dec 20:42:51 PST | 62,829,900 | warp +379,863 s (17.6 Kerbin days) |
| Y7 D336 01:11 | 31 Dec 04:40:34 UTC<br>30 Dec 20:40:34 PST | 62,449,900 | warp +379,862 s (17.6 Kerbin days) |
| Y7 D318 03:38 | 31 Dec 04:38:16 UTC<br>30 Dec 20:38:16 PST | 62,069,900 | warp +379,862 s (17.6 Kerbin days) |
| Y7 D301 00:05 | 31 Dec 04:35:58 UTC<br>30 Dec 20:35:58 PST | 61,689,900 | warp +379,930 s (17.6 Kerbin days) |
| Y7 D283 01:56 | 31 Dec 04:00:00 UTC<br>30 Dec 20:00:00 PST | 61,307,812 | hour mark |
| Y7 D283 00:56 | 31 Dec 03:00:00 UTC<br>30 Dec 19:00:00 PST | 61,304,212 | hour mark |
| Y7 D283 00:30 | 31 Dec 02:37:37 UTC<br>30 Dec 18:37:37 PST | 61,302,634 | warp +195,806 s (9.1 Kerbin days) |
| Y7 D274 00:05 | 31 Dec 02:35:41 UTC<br>30 Dec 18:35:41 PST | 61,106,712 | warp +9,136 s (0.4 Kerbin days) |
| Y7 D273 01:26 | 31 Dec 02:17:38 UTC<br>30 Dec 18:17:38 PST | 61,090,000 | warp +21,474 s (1.0 Kerbin days) |
| Y7 D272 01:26 | 31 Dec 02:15:05 UTC<br>30 Dec 18:15:05 PST | 61,068,373 | warp +9,266 s (0.4 Kerbin days) |
| Y7 D271 04:50 | 31 Dec 02:13:30 UTC<br>30 Dec 18:13:30 PST | 61,059,013 | warp +205,634 s (9.5 Kerbin days) |
| Y7 D262 01:12 | 31 Dec 02:04:32 UTC<br>30 Dec 18:04:32 PST | 60,851,528 | warp +9,827 s (0.5 Kerbin days) |
| Y7 D261 04:23 | 31 Dec 02:00:00 UTC<br>30 Dec 18:00:00 PST | 60,841,428 | hour mark |
| Y7 D261 04:00 | 31 Dec 01:38:11 UTC<br>30 Dec 17:38:11 PST | 60,840,000 | warp +11,545 s (0.5 Kerbin days) |
| Y7 D261 00:09 | 31 Dec 01:00:00 UTC<br>30 Dec 17:00:00 PST | 60,826,164 | hour mark |
| Y7 D260 05:37 | 31 Dec 00:31:47 UTC<br>30 Dec 16:31:47 PST | 60,824,231 | warp +204,532 s (9.5 Kerbin days) |
| Y7 D251 02:46 | 31 Dec 00:29:49 UTC<br>30 Dec 16:29:49 PST | 60,619,582 | warp +9,037 s (0.4 Kerbin days) |
| Y7 D250 05:13 | 31 Dec 00:06:02 UTC<br>30 Dec 16:06:02 PST | 60,606,791 | warp +8,612 s (0.4 Kerbin days) |
| Y7 D250 02:47 | 31 Dec 00:03:42 UTC<br>30 Dec 16:03:42 PST | 60,598,040 | warp +115,782 s (5.4 Kerbin days) |
| Y7 D245 00:35 | 31 Dec 00:02:03 UTC<br>30 Dec 16:02:03 PST | 60,482,158 | warp +20,736 s (1.0 Kerbin days) |
| Y7 D244 00:48 | 31 Dec 00:00:00 UTC<br>30 Dec 16:00:00 PST | 60,461,300 | hour mark |
| Y7 D243 05:38 | 30 Dec 23:00:00 UTC<br>30 Dec 15:00:00 PST | 60,457,110 | hour mark |
| Y7 D243 05:30 | 30 Dec 22:51:46 UTC<br>30 Dec 14:51:46 PST | 60,456,616 | warp +5,387 s (0.2 Kerbin days) |
| Y7 D243 03:58 | 30 Dec 22:49:25 UTC<br>30 Dec 14:49:25 PST | 60,451,086 | warp +26,599 s (1.2 Kerbin days) |
| Y7 D242 01:17 | 30 Dec 22:00:00 UTC<br>30 Dec 14:00:00 PST | 60,419,870 | hour mark |
| Y7 D242 00:17 | 30 Dec 21:00:00 UTC<br>30 Dec 13:00:00 PST | 60,416,270 | hour mark |
| Y7 D241 05:17 | 30 Dec 20:00:00 UTC<br>30 Dec 12:00:00 PST | 60,412,670 | hour mark |
| Y7 D241 04:17 | 30 Dec 19:00:00 UTC<br>30 Dec 11:00:00 PST | 60,409,070 | hour mark |
| Y7 D241 03:01 | 30 Dec 18:23:44 UTC<br>30 Dec 10:23:44 PST | 60,404,515 | warp +38,708 s (1.8 Kerbin days) |
| Y7 D239 04:15 | 30 Dec 18:22:20 UTC<br>30 Dec 10:22:20 PST | 60,365,724 | warp +3,770 s (0.2 Kerbin days) |
| Y7 D239 03:01 | 30 Dec 18:19:45 UTC<br>30 Dec 10:19:45 PST | 60,361,299 | warp +155,354 s (7.2 Kerbin days) |
| Y7 D232 01:50 | 30 Dec 18:18:06 UTC<br>30 Dec 10:18:06 PST | 60,205,846 | warp +72,309 s (3.3 Kerbin days) |
| Y7 D228 05:43 | 30 Dec 18:15:41 UTC<br>30 Dec 10:15:41 PST | 60,133,393 | warp +45,075 s (2.1 Kerbin days) |
| Y7 D226 05:09 | 30 Dec 18:13:22 UTC<br>30 Dec 10:13:22 PST | 60,088,179 | warp +37,739 s (1.7 Kerbin days) |
| Y7 D225 00:37 | 30 Dec 18:10:41 UTC<br>30 Dec 10:10:41 PST | 60,050,278 | warp +78,301 s (3.6 Kerbin days) |
| Y7 D221 02:51 | 30 Dec 18:09:27 UTC<br>30 Dec 10:09:27 PST | 59,971,903 | warp +306,758 s (14.2 Kerbin days) |
| Y7 D207 01:36 | 30 Dec 18:07:20 UTC<br>30 Dec 10:07:20 PST | 59,665,019 | warp +45,166 s (2.1 Kerbin days) |
| Y7 D205 01:01 | 30 Dec 18:04:51 UTC<br>30 Dec 10:04:51 PST | 59,619,704 | warp +49,773 s (2.3 Kerbin days) |
| Y7 D202 05:07 | 30 Dec 18:00:00 UTC<br>30 Dec 10:00:00 PST | 59,569,639 | hour mark |
| Y7 D202 05:06 | 30 Dec 17:59:40 UTC<br>30 Dec 09:59:40 PST | 59,569,619 | warp +124,598 s (5.8 Kerbin days) |
| Y7 D197 00:25 | 30 Dec 17:54:29 UTC<br>30 Dec 09:54:29 PST | 59,444,710 | warp +27,314 s (1.3 Kerbin days) |
| Y7 D195 04:46 | 30 Dec 17:50:51 UTC<br>30 Dec 09:50:51 PST | 59,417,178 | warp +9,684 s (0.4 Kerbin days) |
| Y7 D195 01:30 | 30 Dec 17:16:17 UTC<br>30 Dec 09:16:17 PST | 59,405,420 | warp +5,489 s (0.3 Kerbin days) |
| Y7 D194 05:54 | 30 Dec 17:11:30 UTC<br>30 Dec 09:11:30 PST | 59,399,645 | warp +9,210 s (0.4 Kerbin days) |
| Y7 D194 03:13 | 30 Dec 17:04:14 UTC<br>30 Dec 09:04:14 PST | 59,389,999 | warp +374,033 s (17.3 Kerbin days) |
| Y7 D177 01:16 | 30 Dec 17:01:28 UTC<br>30 Dec 09:01:28 PST | 59,015,800 | warp +370,273 s (17.1 Kerbin days) |
| Y7 D160 00:23 | 30 Dec 17:00:00 UTC<br>30 Dec 09:00:00 PST | 58,645,438 | hour mark |
| Y7 D160 00:23 | 30 Dec 16:59:21 UTC<br>30 Dec 08:59:21 PST | 58,645,399 | warp +370,273 s (17.1 Kerbin days) |
| Y7 D142 05:30 | 30 Dec 16:57:14 UTC<br>30 Dec 08:57:14 PST | 58,275,000 | warp +370,273 s (17.1 Kerbin days) |
| Y7 D125 04:36 | 30 Dec 16:55:07 UTC<br>30 Dec 08:55:07 PST | 57,904,600 | warp +370,229 s (17.1 Kerbin days) |
| Y7 D108 03:43 | 30 Dec 16:52:16 UTC<br>30 Dec 08:52:16 PST | 57,534,199 | warp +370,272 s (17.1 Kerbin days) |
| Y7 D91 02:50 | 30 Dec 16:50:08 UTC<br>30 Dec 08:50:08 PST | 57,163,800 | warp +370,273 s (17.1 Kerbin days) |
| Y7 D74 01:56 | 30 Dec 16:48:01 UTC<br>30 Dec 08:48:01 PST | 56,793,400 | warp +370,271 s (17.1 Kerbin days) |
| Y7 D57 01:03 | 30 Dec 16:45:52 UTC<br>30 Dec 08:45:52 PST | 56,423,000 | warp +370,493 s (17.2 Kerbin days) |
| Y7 D39 05:34 | 30 Dec 16:14:51 UTC<br>30 Dec 08:14:51 PST | 56,050,459 | warp +13,314 s (0.6 Kerbin days) |
| Y7 D39 01:52 | 30 Dec 16:14:32 UTC<br>30 Dec 08:14:32 PST | 56,037,126 | warp +4,870 s (0.2 Kerbin days) |
| Y7 D38 05:49 | 30 Dec 16:00:00 UTC<br>30 Dec 08:00:00 PST | 56,029,755 | hour mark |
| Y7 D38 05:05 | 30 Dec 15:53:16 UTC<br>30 Dec 07:53:16 PST | 56,027,147 | warp +5,471 s (0.3 Kerbin days) |
| Y7 D38 03:33 | 30 Dec 15:52:26 UTC<br>30 Dec 07:52:26 PST | 56,021,626 | warp +21,018 s (1.0 Kerbin days) |
| Y7 D37 03:40 | 30 Dec 15:49:39 UTC<br>30 Dec 07:49:39 PST | 56,000,441 | warp +5,440 s (0.3 Kerbin days) |
| Y7 D37 00:54 | 30 Dec 15:00:00 UTC<br>30 Dec 07:00:00 PST | 55,990,483 | hour mark |
| Y7 D36 05:01 | 30 Dec 14:02:09 UTC<br>30 Dec 06:02:09 PST | 55,983,666 | warp +88,201 s (4.1 Kerbin days) |
| Y7 D32 04:28 | 30 Dec 14:00:00 UTC<br>30 Dec 06:00:00 PST | 55,895,336 | hour mark |
| Y7 D32 03:25 | 30 Dec 13:42:07 UTC<br>30 Dec 05:42:07 PST | 55,891,538 | warp +109,379 s (5.1 Kerbin days) |
| Y7 D27 02:26 | 30 Dec 13:06:07 UTC<br>30 Dec 05:06:07 PST | 55,779,999 | warp +359,367 s (16.6 Kerbin days) |
| Y7 D10 04:34 | 30 Dec 13:03:54 UTC<br>30 Dec 05:03:54 PST | 55,420,499 | warp +359,364 s (16.6 Kerbin days) |
| Y6 D420 00:43 | 30 Dec 13:01:39 UTC<br>30 Dec 05:01:39 PST | 55,060,999 | warp +359,365 s (16.6 Kerbin days) |
| Y6 D403 02:52 | 30 Dec 13:00:00 UTC<br>30 Dec 05:00:00 PST | 54,701,536 | hour mark |
| Y6 D403 02:51 | 30 Dec 12:59:24 UTC<br>30 Dec 04:59:24 PST | 54,701,500 | warp +359,333 s (16.6 Kerbin days) |
| Y6 D386 05:00 | 30 Dec 12:56:37 UTC<br>30 Dec 04:56:37 PST | 54,342,000 | warp +359,366 s (16.6 Kerbin days) |
| Y6 D370 01:08 | 30 Dec 12:54:22 UTC<br>30 Dec 04:54:22 PST | 53,982,500 | warp +359,365 s (16.6 Kerbin days) |
| Y6 D353 03:16 | 30 Dec 12:52:07 UTC<br>30 Dec 04:52:07 PST | 53,622,999 | warp +359,366 s (16.6 Kerbin days) |
| Y6 D336 05:25 | 30 Dec 12:49:54 UTC<br>30 Dec 04:49:54 PST | 53,263,500 | warp +359,332 s (16.6 Kerbin days) |
| Y6 D320 01:33 | 30 Dec 12:47:06 UTC<br>30 Dec 04:47:06 PST | 52,904,000 | warp +359,364 s (16.6 Kerbin days) |
| Y6 D303 03:41 | 30 Dec 12:44:50 UTC<br>30 Dec 04:44:50 PST | 52,544,500 | warp +359,359 s (16.6 Kerbin days) |
| Y6 D286 05:50 | 30 Dec 12:42:30 UTC<br>30 Dec 04:42:30 PST | 52,185,000 | warp +359,362 s (16.6 Kerbin days) |
| Y6 D270 01:58 | 30 Dec 12:40:12 UTC<br>30 Dec 04:40:12 PST | 51,825,500 | warp +359,426 s (16.6 Kerbin days) |
| Y6 D253 03:27 | 30 Dec 12:00:00 UTC<br>30 Dec 04:00:00 PST | 51,463,662 | hour mark |
| Y6 D253 02:00 | 30 Dec 11:26:09 UTC<br>30 Dec 03:26:09 PST | 51,458,407 | warp +11,687 s (0.5 Kerbin days) |
| Y6 D252 04:43 | 30 Dec 11:23:58 UTC<br>30 Dec 03:23:58 PST | 51,446,589 | warp +9,425 s (0.4 Kerbin days) |
| Y6 D252 02:04 | 30 Dec 11:22:39 UTC<br>30 Dec 03:22:39 PST | 51,437,085 | warp +196,172 s (9.1 Kerbin days) |
| Y6 D243 01:31 | 30 Dec 11:18:59 UTC<br>30 Dec 03:18:59 PST | 51,240,693 | warp +20,388 s (0.9 Kerbin days) |
| Y6 D242 01:32 | 30 Dec 11:00:00 UTC<br>30 Dec 03:00:00 PST | 51,219,166 | hour mark |
| Y6 D242 00:32 | 30 Dec 10:00:00 UTC<br>30 Dec 02:00:00 PST | 51,215,566 | hour mark |
| Y6 D241 05:32 | 30 Dec 09:00:00 UTC<br>30 Dec 01:00:00 PST | 51,211,966 | hour mark |
| Y6 D241 04:32 | 30 Dec 08:00:00 UTC<br>30 Dec 00:00:00 PST | 51,208,366 | hour mark |
| Y6 D241 02:46 | 30 Dec 07:00:00 UTC<br>29 Dec 23:00:00 PST | 51,201,997 | hour mark |
| Y6 D241 02:29 | 30 Dec 06:47:49 UTC<br>29 Dec 22:47:49 PST | 51,200,999 | warp +32,380 s (1.5 Kerbin days) |
| Y6 D239 05:04 | 30 Dec 06:43:13 UTC<br>29 Dec 22:43:13 PST | 51,167,042 | warp +5,592 s (0.3 Kerbin days) |
| Y6 D239 03:30 | 30 Dec 06:42:31 UTC<br>29 Dec 22:42:31 PST | 51,161,408 | warp +23,825 s (1.1 Kerbin days) |
| Y6 D238 00:48 | 30 Dec 06:00:00 UTC<br>29 Dec 22:00:00 PST | 51,130,136 | hour mark |
| Y6 D237 05:48 | 30 Dec 05:00:00 UTC<br>29 Dec 21:00:00 PST | 51,126,536 | hour mark |
| Y6 D237 05:26 | 30 Dec 04:38:25 UTC<br>29 Dec 20:38:25 PST | 51,125,202 | warp +12,252 s (0.6 Kerbin days) |
| Y6 D237 02:00 | 30 Dec 04:36:28 UTC<br>29 Dec 20:36:28 PST | 51,112,833 | warp +4,569 s (0.2 Kerbin days) |
| Y6 D236 05:18 | 30 Dec 04:13:52 UTC<br>29 Dec 20:13:52 PST | 51,103,131 | warp +5,465 s (0.3 Kerbin days) |
| Y6 D236 03:46 | 30 Dec 04:13:02 UTC<br>29 Dec 20:13:02 PST | 51,097,616 | warp +21,046 s (1.0 Kerbin days) |
| Y6 D235 03:52 | 30 Dec 04:09:41 UTC<br>29 Dec 20:09:41 PST | 51,076,368 | warp +5,509 s (0.3 Kerbin days) |
| Y6 D235 01:43 | 30 Dec 04:00:00 UTC<br>29 Dec 20:00:00 PST | 51,068,580 | hour mark |
| Y6 D235 00:43 | 30 Dec 03:00:00 UTC<br>29 Dec 19:00:00 PST | 51,064,980 | hour mark |
| Y6 D235 00:16 | 30 Dec 02:33:22 UTC<br>29 Dec 18:33:22 PST | 51,063,382 | warp +5,228 s (0.2 Kerbin days) |
| Y6 D234 04:10 | 30 Dec 02:16:25 UTC<br>29 Dec 18:16:25 PST | 51,055,800 | warp +7,261 s (0.3 Kerbin days) |
| Y6 D234 01:52 | 30 Dec 02:00:00 UTC<br>29 Dec 18:00:00 PST | 51,047,554 | hour mark |
| Y6 D234 01:30 | 30 Dec 01:37:26 UTC<br>29 Dec 17:37:26 PST | 51,046,200 | warp +8,897 s (0.4 Kerbin days) |
| Y6 D233 04:24 | 30 Dec 01:00:00 UTC<br>29 Dec 17:00:00 PST | 51,035,056 | hour mark |
| Y6 D233 03:24 | 30 Dec 00:00:00 UTC<br>29 Dec 16:00:00 PST | 51,031,456 | hour mark |
| Y6 D233 02:24 | 29 Dec 23:00:00 UTC<br>29 Dec 15:00:00 PST | 51,027,856 | hour mark |
| Y6 D233 01:36 | 29 Dec 22:20:17 UTC<br>29 Dec 14:20:17 PST | 51,025,000 | warp +32,645 s (1.5 Kerbin days) |
| Y6 D231 03:48 | 29 Dec 22:15:35 UTC<br>29 Dec 14:15:35 PST | 50,989,700 | warp +5,508 s (0.3 Kerbin days) |
| Y6 D231 02:14 | 29 Dec 22:13:45 UTC<br>29 Dec 14:13:45 PST | 50,984,081 | warp +26,519 s (1.2 Kerbin days) |
| Y6 D230 00:00 | 29 Dec 22:00:00 UTC<br>29 Dec 14:00:00 PST | 50,954,443 | hour mark |
| Y6 D229 05:13 | 29 Dec 21:20:54 UTC<br>29 Dec 13:20:54 PST | 50,951,597 | warp +40,655 s (1.9 Kerbin days) |
| Y6 D227 05:54 | 29 Dec 21:19:28 UTC<br>29 Dec 13:19:28 PST | 50,910,856 | warp +6,131 s (0.3 Kerbin days) |
| Y6 D227 04:08 | 29 Dec 21:16:40 UTC<br>29 Dec 13:16:40 PST | 50,904,537 | warp +4,121 s (0.2 Kerbin days) |
| Y6 D227 02:58 | 29 Dec 21:14:28 UTC<br>29 Dec 13:14:28 PST | 50,900,284 | warp +9,542 s (0.4 Kerbin days) |
| Y6 D227 00:18 | 29 Dec 21:13:35 UTC<br>29 Dec 13:13:35 PST | 50,890,690 | warp +186,234 s (8.6 Kerbin days) |
| Y6 D218 02:22 | 29 Dec 21:10:11 UTC<br>29 Dec 13:10:11 PST | 50,703,744 | warp +23,117 s (1.1 Kerbin days) |
| Y6 D217 01:46 | 29 Dec 21:00:00 UTC<br>29 Dec 13:00:00 PST | 50,680,016 | hour mark |
| Y6 D217 00:46 | 29 Dec 20:00:00 UTC<br>29 Dec 12:00:00 PST | 50,676,416 | hour mark |
| Y6 D216 05:46 | 29 Dec 19:00:00 UTC<br>29 Dec 11:00:00 PST | 50,672,816 | hour mark |
| Y6 D216 04:46 | 29 Dec 18:00:00 UTC<br>29 Dec 10:00:00 PST | 50,669,216 | hour mark |
| Y6 D216 03:46 | 29 Dec 17:00:00 UTC<br>29 Dec 09:00:00 PST | 50,665,616 | hour mark |
| Y6 D216 02:28 | 29 Dec 16:06:39 UTC<br>29 Dec 08:06:39 PST | 50,660,893 | warp +5,177 s (0.2 Kerbin days) |
| Y6 D216 01:00 | 29 Dec 16:04:49 UTC<br>29 Dec 08:04:49 PST | 50,655,607 | warp +7,987 s (0.4 Kerbin days) |
| Y6 D215 04:42 | 29 Dec 16:00:00 UTC<br>29 Dec 08:00:00 PST | 50,647,331 | hour mark |
| Y6 D215 04:25 | 29 Dec 15:43:39 UTC<br>29 Dec 07:43:39 PST | 50,646,350 | warp +116,695 s (5.4 Kerbin days) |
| Y6 D210 01:53 | 29 Dec 15:38:55 UTC<br>29 Dec 07:38:55 PST | 50,529,186 | warp +96,448 s (4.5 Kerbin days) |
| Y6 D205 04:56 | 29 Dec 15:29:34 UTC<br>29 Dec 07:29:34 PST | 50,432,177 | warp +3,679 s (0.2 Kerbin days) |
| Y6 D205 03:53 | 29 Dec 15:27:54 UTC<br>29 Dec 07:27:54 PST | 50,428,398 | warp +19,596 s (0.9 Kerbin days) |
| Y6 D204 04:23 | 29 Dec 15:24:40 UTC<br>29 Dec 07:24:40 PST | 50,408,608 | warp +4,177 s (0.2 Kerbin days) |
| Y6 D204 03:11 | 29 Dec 15:22:30 UTC<br>29 Dec 07:22:30 PST | 50,404,300 | warp +35,123 s (1.6 Kerbin days) |
| Y6 D202 05:24 | 29 Dec 15:20:45 UTC<br>29 Dec 07:20:45 PST | 50,369,073 | warp +27,663 s (1.3 Kerbin days) |
| Y6 D201 03:40 | 29 Dec 15:17:16 UTC<br>29 Dec 07:17:16 PST | 50,341,202 | warp +56,210 s (2.6 Kerbin days) |
| Y6 D199 00:02 | 29 Dec 15:16:08 UTC<br>29 Dec 07:16:08 PST | 50,284,923 | warp +4,826 s (0.2 Kerbin days) |
| Y6 D198 04:40 | 29 Dec 15:14:31 UTC<br>29 Dec 07:14:31 PST | 50,280,000 | warp +86,897 s (4.0 Kerbin days) |
| Y6 D194 04:30 | 29 Dec 15:13:05 UTC<br>29 Dec 07:13:05 PST | 50,193,017 | warp +379,956 s (17.6 Kerbin days) |
| Y6 D177 00:44 | 29 Dec 15:00:00 UTC<br>29 Dec 07:00:00 PST | 49,812,276 | hour mark |
| Y6 D177 00:40 | 29 Dec 14:59:05 UTC<br>29 Dec 06:59:05 PST | 49,812,000 | warp +15,933 s (0.7 Kerbin days) |
| Y6 D176 01:28 | 29 Dec 14:38:49 UTC<br>29 Dec 06:38:49 PST | 49,793,300 | warp +25,326 s (1.2 Kerbin days) |
| Y6 D174 05:55 | 29 Dec 14:35:54 UTC<br>29 Dec 06:35:54 PST | 49,766,134 | warp +5,576 s (0.3 Kerbin days) |
| Y6 D174 04:22 | 29 Dec 14:35:43 UTC<br>29 Dec 06:35:43 PST | 49,760,547 | warp +20,746 s (1.0 Kerbin days) |
| Y6 D173 04:34 | 29 Dec 14:34:26 UTC<br>29 Dec 06:34:26 PST | 49,739,652 | warp +5,631 s (0.3 Kerbin days) |
| Y6 D173 01:45 | 29 Dec 14:06:31 UTC<br>29 Dec 06:06:31 PST | 49,729,526 | warp +5,204 s (0.2 Kerbin days) |
| Y6 D172 05:25 | 29 Dec 14:00:00 UTC<br>29 Dec 06:00:00 PST | 49,721,104 | hour mark |
| Y6 D172 05:20 | 29 Dec 13:55:29 UTC<br>29 Dec 05:55:29 PST | 49,720,833 | warp +5,009 s (0.2 Kerbin days) |
| Y6 D172 03:54 | 29 Dec 13:52:27 UTC<br>29 Dec 05:52:27 PST | 49,715,643 | warp +5,568 s (0.3 Kerbin days) |
| Y6 D172 02:20 | 29 Dec 13:51:42 UTC<br>29 Dec 05:51:42 PST | 49,710,030 | warp +11,843 s (0.5 Kerbin days) |
| Y6 D171 05:01 | 29 Dec 13:50:08 UTC<br>29 Dec 05:50:08 PST | 49,698,093 | warp +6,778 s (0.3 Kerbin days) |
| Y6 D171 03:04 | 29 Dec 13:46:06 UTC<br>29 Dec 05:46:06 PST | 49,691,073 | warp +7,731 s (0.4 Kerbin days) |
| Y6 D171 00:25 | 29 Dec 13:40:28 UTC<br>29 Dec 05:40:28 PST | 49,681,516 | warp +194,184 s (9.0 Kerbin days) |
| Y6 D162 00:19 | 29 Dec 13:30:43 UTC<br>29 Dec 05:30:43 PST | 49,486,747 | warp +150,791 s (7.0 Kerbin days) |
| Y6 D154 05:55 | 29 Dec 13:00:00 UTC<br>29 Dec 05:00:00 PST | 49,334,113 | hour mark |
| Y6 D154 05:29 | 29 Dec 12:36:35 UTC<br>29 Dec 04:36:35 PST | 49,332,599 | warp +49,735 s (2.3 Kerbin days) |
| Y6 D152 02:54 | 29 Dec 12:32:12 UTC<br>29 Dec 04:32:12 PST | 49,280,055 | warp +4,232 s (0.2 Kerbin days) |
| Y6 D152 01:41 | 29 Dec 12:30:00 UTC<br>29 Dec 04:30:00 PST | 49,275,692 | warp +8,726 s (0.4 Kerbin days) |
| Y6 D151 05:15 | 29 Dec 12:29:07 UTC<br>29 Dec 04:29:07 PST | 49,266,912 | warp +238,787 s (11.1 Kerbin days) |
| Y6 D140 04:53 | 29 Dec 12:27:22 UTC<br>29 Dec 04:27:22 PST | 49,028,020 | warp +40,857 s (1.9 Kerbin days) |
| Y6 D138 04:31 | 29 Dec 12:06:58 UTC<br>29 Dec 04:06:58 PST | 48,983,499 | warp +379,364 s (17.6 Kerbin days) |
| Y6 D121 01:06 | 29 Dec 12:04:41 UTC<br>29 Dec 04:04:41 PST | 48,603,999 | warp +378,365 s (17.5 Kerbin days) |
| Y6 D103 03:58 | 29 Dec 12:02:26 UTC<br>29 Dec 04:02:26 PST | 48,225,500 | warp +378,365 s (17.5 Kerbin days) |
| Y6 D86 00:50 | 29 Dec 12:00:11 UTC<br>29 Dec 04:00:11 PST | 47,847,000 | warp +378,360 s (17.5 Kerbin days) |
| Y6 D68 03:43 | 29 Dec 12:00:00 UTC<br>29 Dec 04:00:00 PST | 47,468,629 | hour mark |
| Y6 D68 03:41 | 29 Dec 11:57:51 UTC<br>29 Dec 03:57:51 PST | 47,468,500 | warp +378,382 s (17.5 Kerbin days) |
| Y6 D51 00:33 | 29 Dec 11:55:43 UTC<br>29 Dec 03:55:43 PST | 47,089,990 | warp +378,537 s (17.5 Kerbin days) |
| Y6 D33 03:14 | 29 Dec 11:46:08 UTC<br>29 Dec 03:46:08 PST | 46,710,878 | warp +5,995 s (0.3 Kerbin days) |
| Y6 D33 01:30 | 29 Dec 11:42:22 UTC<br>29 Dec 03:42:22 PST | 46,704,657 | warp +5,725 s (0.3 Kerbin days) |
| Y6 D32 05:53 | 29 Dec 11:40:13 UTC<br>29 Dec 03:40:13 PST | 46,698,803 | warp +27,220 s (1.3 Kerbin days) |
| Y6 D31 03:22 | 29 Dec 11:33:23 UTC<br>29 Dec 03:33:23 PST | 46,668,175 | warp +6,464 s (0.3 Kerbin days) |
| Y6 D31 01:28 | 29 Dec 11:26:31 UTC<br>29 Dec 03:26:31 PST | 46,661,300 | warp +6,469 s (0.3 Kerbin days) |
| Y6 D30 05:13 | 29 Dec 11:00:00 UTC<br>29 Dec 03:00:00 PST | 46,653,239 | hour mark |
| Y6 D30 04:24 | 29 Dec 10:12:48 UTC<br>29 Dec 02:12:48 PST | 46,650,269 | warp +39,017 s (1.8 Kerbin days) |
| Y6 D28 05:02 | 29 Dec 10:09:14 UTC<br>29 Dec 02:09:14 PST | 46,609,362 | warp +4,608 s (0.2 Kerbin days) |
| Y6 D28 03:43 | 29 Dec 10:07:00 UTC<br>29 Dec 02:07:00 PST | 46,604,620 | warp +9,006 s (0.4 Kerbin days) |
| Y6 D28 01:12 | 29 Dec 10:06:07 UTC<br>29 Dec 02:06:07 PST | 46,595,561 | warp +84,064 s (3.9 Kerbin days) |
| Y6 D24 01:50 | 29 Dec 10:04:38 UTC<br>29 Dec 02:04:38 PST | 46,511,408 | warp +59,857 s (2.8 Kerbin days) |
| Y6 D21 02:49 | 29 Dec 10:00:00 UTC<br>29 Dec 02:00:00 PST | 46,450,198 | hour mark |
| Y6 D21 02:45 | 29 Dec 09:55:42 UTC<br>29 Dec 01:55:42 PST | 46,449,940 | warp +4,336 s (0.2 Kerbin days) |
| Y6 D21 00:38 | 29 Dec 09:00:43 UTC<br>29 Dec 01:00:43 PST | 46,442,304 | warp +38,186 s (1.8 Kerbin days) |
| Y6 D19 02:01 | 29 Dec 09:00:00 UTC<br>29 Dec 01:00:00 PST | 46,404,075 | hour mark |
| Y6 D19 01:41 | 29 Dec 08:52:04 UTC<br>29 Dec 00:52:04 PST | 46,402,898 | warp +183,960 s (8.5 Kerbin days) |
| Y6 D10 04:16 | 29 Dec 08:33:53 UTC<br>29 Dec 00:33:53 PST | 46,217,808 | warp +39,818 s (1.8 Kerbin days) |
| Y6 D08 05:12 | 29 Dec 08:33:43 UTC<br>29 Dec 00:33:43 PST | 46,177,979 | warp +4,703 s (0.2 Kerbin days) |
| Y6 D08 01:53 | 29 Dec 08:15:46 UTC<br>29 Dec 00:15:46 PST | 46,166,000 | warp +117,490 s (5.4 Kerbin days) |
| Y6 D02 04:16 | 29 Dec 08:05:26 UTC<br>29 Dec 00:05:26 PST | 46,045,000 | warp +195,888 s (9.1 Kerbin days) |
| Y5 D419 03:48 | 29 Dec 08:02:05 UTC<br>29 Dec 00:02:05 PST | 45,848,912 | warp +5,481 s (0.3 Kerbin days) |
| Y5 D419 02:16 | 29 Dec 08:01:18 UTC<br>29 Dec 00:01:18 PST | 45,843,383 | warp +11,812 s (0.5 Kerbin days) |
| Y5 D418 04:58 | 29 Dec 08:00:00 UTC<br>29 Dec 00:00:00 PST | 45,831,493 | hour mark |
| Y5 D418 04:57 | 29 Dec 07:59:38 UTC<br>28 Dec 23:59:38 PST | 45,831,471 | warp +14,868 s (0.7 Kerbin days) |
| Y5 D417 05:50 | 29 Dec 07:29:21 UTC<br>28 Dec 23:29:21 PST | 45,813,055 | warp +20,089 s (0.9 Kerbin days) |
| Y5 D416 05:35 | 29 Dec 07:11:49 UTC<br>28 Dec 23:11:49 PST | 45,790,500 | warp +9,639 s (0.4 Kerbin days) |
| Y5 D416 02:52 | 29 Dec 07:09:42 UTC<br>28 Dec 23:09:42 PST | 45,780,733 | warp +5,519 s (0.3 Kerbin days) |
| Y5 D416 01:19 | 29 Dec 07:08:51 UTC<br>28 Dec 23:08:51 PST | 45,775,163 | warp +26,492 s (1.2 Kerbin days) |
| Y5 D414 05:06 | 29 Dec 07:00:00 UTC<br>28 Dec 23:00:00 PST | 45,745,608 | hour mark |
| Y5 D414 05:01 | 29 Dec 06:54:52 UTC<br>28 Dec 22:54:52 PST | 45,745,300 | warp +270,038 s (12.5 Kerbin days) |
| Y5 D402 01:06 | 29 Dec 06:00:00 UTC<br>28 Dec 22:00:00 PST | 45,471,970 | hour mark |
| Y5 D402 00:33 | 29 Dec 05:27:10 UTC<br>28 Dec 21:27:10 PST | 45,470,000 | warp +14,011 s (0.6 Kerbin days) |
| Y5 D401 02:36 | 29 Dec 05:24:14 UTC<br>28 Dec 21:24:14 PST | 45,455,784 | warp +24,233 s (1.1 Kerbin days) |
| Y5 D400 01:50 | 29 Dec 05:22:55 UTC<br>28 Dec 21:22:55 PST | 45,431,447 | warp +6,017 s (0.3 Kerbin days) |
| Y5 D400 00:09 | 29 Dec 05:21:57 UTC<br>28 Dec 21:21:57 PST | 45,425,347 | warp +20,615 s (1.0 Kerbin days) |
| Y5 D399 00:18 | 29 Dec 05:16:29 UTC<br>28 Dec 21:16:29 PST | 45,404,290 | warp +3,680 s (0.2 Kerbin days) |
| Y5 D398 05:13 | 29 Dec 05:14:39 UTC<br>28 Dec 21:14:39 PST | 45,400,408 | warp +20,036 s (0.9 Kerbin days) |
| Y5 D397 05:39 | 29 Dec 05:14:15 UTC<br>28 Dec 21:14:15 PST | 45,380,349 | warp +39,598 s (1.8 Kerbin days) |
| Y5 D396 00:35 | 29 Dec 05:10:04 UTC<br>28 Dec 21:10:04 PST | 45,340,500 | warp +16,014 s (0.7 Kerbin days) |
| Y5 D395 01:46 | 29 Dec 05:06:53 UTC<br>28 Dec 21:06:53 PST | 45,323,192 | warp +7,331 s (0.3 Kerbin days) |
| Y5 D394 05:41 | 29 Dec 05:04:39 UTC<br>28 Dec 21:04:39 PST | 45,315,702 | warp +35,498 s (1.6 Kerbin days) |
| Y5 D393 01:46 | 29 Dec 05:01:15 UTC<br>28 Dec 21:01:15 PST | 45,280,000 | warp +219,876 s (10.2 Kerbin days) |
| Y5 D383 00:40 | 29 Dec 05:00:00 UTC<br>28 Dec 21:00:00 PST | 45,060,048 | hour mark |
| Y5 D383 00:39 | 29 Dec 04:59:11 UTC<br>28 Dec 20:59:11 PST | 45,059,999 | warp +219,873 s (10.2 Kerbin days) |
| Y5 D372 05:33 | 29 Dec 04:57:05 UTC<br>28 Dec 20:57:05 PST | 44,840,000 | warp +377,879 s (17.5 Kerbin days) |
| Y5 D355 02:19 | 29 Dec 04:49:43 UTC<br>28 Dec 20:49:43 PST | 44,461,184 | warp +73,439 s (3.4 Kerbin days) |
| Y5 D351 05:53 | 29 Dec 04:47:44 UTC<br>28 Dec 20:47:44 PST | 44,387,626 | warp +86,940 s (4.0 Kerbin days) |
| Y5 D347 05:33 | 29 Dec 04:36:18 UTC<br>28 Dec 20:36:18 PST | 44,300,000 | warp +372,356 s (17.2 Kerbin days) |
| Y5 D330 04:05 | 29 Dec 04:33:54 UTC<br>28 Dec 20:33:54 PST | 43,927,500 | warp +372,358 s (17.2 Kerbin days) |
| Y5 D313 02:36 | 29 Dec 04:31:32 UTC<br>28 Dec 20:31:32 PST | 43,555,000 | warp +372,310 s (17.2 Kerbin days) |
| Y5 D296 01:06 | 29 Dec 04:27:15 UTC<br>28 Dec 20:27:15 PST | 43,182,379 | warp +48,297 s (2.2 Kerbin days) |
| Y5 D293 05:41 | 29 Dec 04:27:04 UTC<br>28 Dec 20:27:04 PST | 43,134,072 | warp +388,600 s (18.0 Kerbin days) |
| Y5 D275 05:36 | 29 Dec 04:21:59 UTC<br>28 Dec 20:21:59 PST | 42,745,010 | warp +50,097 s (2.3 Kerbin days) |
| Y5 D273 03:41 | 29 Dec 04:21:38 UTC<br>28 Dec 20:21:38 PST | 42,694,893 | warp +399,804 s (18.5 Kerbin days) |
| Y5 D254 05:28 | 29 Dec 04:00:00 UTC<br>28 Dec 20:00:00 PST | 42,290,905 | hour mark |
| Y5 D254 05:24 | 29 Dec 03:57:20 UTC<br>28 Dec 19:57:20 PST | 42,290,692 | warp +578,996 s (26.8 Kerbin days) |
| Y5 D228 00:19 | 29 Dec 03:42:07 UTC<br>28 Dec 19:42:07 PST | 41,710,743 | warp +41,095 s (1.9 Kerbin days) |
| Y5 D226 00:53 | 29 Dec 03:41:54 UTC<br>28 Dec 19:41:54 PST | 41,669,636 | warp +4,666 s (0.2 Kerbin days) |
| Y5 D225 04:52 | 29 Dec 03:00:00 UTC<br>28 Dec 19:00:00 PST | 41,662,351 | hour mark |
| Y5 D225 03:52 | 29 Dec 02:00:00 UTC<br>28 Dec 18:00:00 PST | 41,658,751 | hour mark |
| Y5 D225 02:00 | 29 Dec 01:09:47 UTC<br>28 Dec 17:09:47 PST | 41,652,001 | warp +33,970 s (1.6 Kerbin days) |
| Y5 D223 04:30 | 29 Dec 01:06:50 UTC<br>28 Dec 17:06:50 PST | 41,617,853 | warp +5,471 s (0.3 Kerbin days) |
| Y5 D223 02:58 | 29 Dec 01:06:02 UTC<br>28 Dec 17:06:02 PST | 41,612,334 | warp +11,720 s (0.5 Kerbin days) |
| Y5 D222 05:42 | 29 Dec 01:04:30 UTC<br>28 Dec 17:04:30 PST | 41,600,522 | warp +14,870 s (0.7 Kerbin days) |
| Y5 D222 01:29 | 29 Dec 01:00:00 UTC<br>28 Dec 17:00:00 PST | 41,585,382 | hour mark |
| Y5 D222 00:39 | 29 Dec 00:34:54 UTC<br>28 Dec 16:34:54 PST | 41,582,340 | warp +48,404 s (2.2 Kerbin days) |
| Y5 D219 04:37 | 29 Dec 00:00:00 UTC<br>28 Dec 16:00:00 PST | 41,531,842 | hour mark |
| Y5 D219 03:37 | 28 Dec 23:00:00 UTC<br>28 Dec 15:00:00 PST | 41,528,242 | hour mark |
| Y5 D219 02:37 | 28 Dec 22:00:00 UTC<br>28 Dec 14:00:00 PST | 41,524,642 | hour mark |
| Y5 D219 01:37 | 28 Dec 21:00:00 UTC<br>28 Dec 13:00:00 PST | 41,521,042 | hour mark |
| Y5 D219 00:37 | 28 Dec 20:00:00 UTC<br>28 Dec 12:00:00 PST | 41,517,442 | hour mark |
| Y5 D218 05:37 | 28 Dec 19:00:00 UTC<br>28 Dec 11:00:00 PST | 41,513,842 | hour mark |
| Y5 D218 04:37 | 28 Dec 18:00:00 UTC<br>28 Dec 10:00:00 PST | 41,510,242 | hour mark |
| Y5 D218 03:37 | 28 Dec 17:00:00 UTC<br>28 Dec 09:00:00 PST | 41,506,642 | hour mark |
| Y5 D218 02:37 | 28 Dec 16:00:00 UTC<br>28 Dec 08:00:00 PST | 41,503,042 | hour mark |
| Y5 D218 01:37 | 28 Dec 15:00:00 UTC<br>28 Dec 07:00:00 PST | 41,499,442 | hour mark |
| Y5 D218 00:37 | 28 Dec 14:00:00 UTC<br>28 Dec 06:00:00 PST | 41,495,842 | hour mark |
| Y5 D217 05:37 | 28 Dec 13:00:00 UTC<br>28 Dec 05:00:00 PST | 41,492,242 | hour mark |
| Y5 D217 04:37 | 28 Dec 12:00:00 UTC<br>28 Dec 04:00:00 PST | 41,488,642 | hour mark |
| Y5 D217 03:37 | 28 Dec 11:00:00 UTC<br>28 Dec 03:00:00 PST | 41,485,042 | hour mark |
| Y5 D217 02:37 | 28 Dec 10:00:00 UTC<br>28 Dec 02:00:00 PST | 41,481,442 | hour mark |
| Y5 D217 01:37 | 28 Dec 09:00:00 UTC<br>28 Dec 01:00:00 PST | 41,477,842 | hour mark |
| Y5 D217 00:37 | 28 Dec 08:00:00 UTC<br>28 Dec 00:00:00 PST | 41,474,242 | hour mark |
| Y5 D216 05:37 | 28 Dec 07:00:00 UTC<br>27 Dec 23:00:00 PST | 41,470,642 | hour mark |
| Y5 D216 04:37 | 28 Dec 06:00:00 UTC<br>27 Dec 22:00:00 PST | 41,467,042 | hour mark |
| Y5 D216 03:37 | 28 Dec 05:00:00 UTC<br>27 Dec 21:00:00 PST | 41,463,442 | hour mark |
| Y5 D216 02:37 | 28 Dec 04:00:00 UTC<br>27 Dec 20:00:00 PST | 41,459,842 | hour mark |
| Y5 D216 01:37 | 28 Dec 03:00:00 UTC<br>27 Dec 19:00:00 PST | 41,456,242 | hour mark |
| Y5 D216 00:37 | 28 Dec 02:00:00 UTC<br>27 Dec 18:00:00 PST | 41,452,642 | hour mark |
| Y5 D215 05:37 | 28 Dec 01:00:00 UTC<br>27 Dec 17:00:00 PST | 41,449,042 | hour mark |
| Y5 D215 04:37 | 28 Dec 00:00:00 UTC<br>27 Dec 16:00:00 PST | 41,445,442 | hour mark |
| Y5 D215 03:37 | 27 Dec 23:00:00 UTC<br>27 Dec 15:00:00 PST | 41,441,842 | hour mark |
| Y5 D215 02:37 | 27 Dec 22:00:00 UTC<br>27 Dec 14:00:00 PST | 41,438,242 | hour mark |
| Y5 D215 01:37 | 27 Dec 21:00:00 UTC<br>27 Dec 13:00:00 PST | 41,434,642 | hour mark |
| Y5 D215 00:37 | 27 Dec 20:00:00 UTC<br>27 Dec 12:00:00 PST | 41,431,042 | hour mark |
| Y5 D214 05:37 | 27 Dec 19:00:00 UTC<br>27 Dec 11:00:00 PST | 41,427,442 | hour mark |
| Y5 D214 04:37 | 27 Dec 18:00:00 UTC<br>27 Dec 10:00:00 PST | 41,423,842 | hour mark |
| Y5 D214 03:37 | 27 Dec 17:00:00 UTC<br>27 Dec 09:00:00 PST | 41,420,242 | hour mark |
| Y5 D214 02:37 | 27 Dec 16:00:00 UTC<br>27 Dec 08:00:00 PST | 41,416,642 | hour mark |
| Y5 D214 01:37 | 27 Dec 15:00:00 UTC<br>27 Dec 07:00:00 PST | 41,413,042 | hour mark |
| Y5 D214 00:37 | 27 Dec 14:00:00 UTC<br>27 Dec 06:00:00 PST | 41,409,442 | hour mark |
| Y5 D213 05:37 | 27 Dec 13:00:00 UTC<br>27 Dec 05:00:00 PST | 41,405,842 | hour mark |
| Y5 D213 04:37 | 27 Dec 12:00:00 UTC<br>27 Dec 04:00:00 PST | 41,402,242 | hour mark |
| Y5 D213 03:37 | 27 Dec 11:00:00 UTC<br>27 Dec 03:00:00 PST | 41,398,642 | hour mark |
| Y5 D213 02:37 | 27 Dec 10:00:00 UTC<br>27 Dec 02:00:00 PST | 41,395,042 | hour mark |
| Y5 D213 01:37 | 27 Dec 09:00:00 UTC<br>27 Dec 01:00:00 PST | 41,391,442 | hour mark |
| Y5 D213 00:37 | 27 Dec 08:00:00 UTC<br>27 Dec 00:00:00 PST | 41,387,842 | hour mark |
| Y5 D212 05:13 | 27 Dec 07:00:00 UTC<br>26 Dec 23:00:00 PST | 41,382,829 | hour mark |
| Y5 D212 05:06 | 27 Dec 06:59:00 UTC<br>26 Dec 22:59:00 PST | 41,382,376 | warp +93,187 s (4.3 Kerbin days) |
| Y5 D208 02:49 | 27 Dec 06:49:53 UTC<br>26 Dec 22:49:53 PST | 41,287,769 | warp +36,614 s (1.7 Kerbin days) |
| Y5 D206 04:20 | 27 Dec 06:30:37 UTC<br>26 Dec 22:30:37 PST | 41,250,000 | warp +219,959 s (10.2 Kerbin days) |
| Y5 D196 03:13 | 27 Dec 06:29:57 UTC<br>26 Dec 22:29:57 PST | 41,030,000 | warp +217,641 s (10.1 Kerbin days) |
| Y5 D186 02:16 | 27 Dec 06:00:00 UTC<br>26 Dec 22:00:00 PST | 40,810,563 | hour mark |
| Y5 D186 01:16 | 27 Dec 05:00:00 UTC<br>26 Dec 21:00:00 PST | 40,806,963 | hour mark |
| Y5 D186 00:59 | 27 Dec 04:43:47 UTC<br>26 Dec 20:43:47 PST | 40,805,990 | warp +65,268 s (3.0 Kerbin days) |
| Y5 D182 05:51 | 27 Dec 04:21:04 UTC<br>26 Dec 20:21:04 PST | 40,737,100 | warp +5,281 s (0.2 Kerbin days) |
| Y5 D182 04:23 | 27 Dec 04:20:55 UTC<br>26 Dec 20:20:55 PST | 40,731,810 | warp +27,105 s (1.3 Kerbin days) |
| Y5 D181 02:01 | 27 Dec 04:00:00 UTC<br>26 Dec 20:00:00 PST | 40,701,701 | hour mark |
| Y5 D181 01:56 | 27 Dec 03:55:11 UTC<br>26 Dec 19:55:11 PST | 40,701,412 | warp +72,324 s (3.3 Kerbin days) |
| Y5 D177 05:51 | 27 Dec 03:54:58 UTC<br>26 Dec 19:54:58 PST | 40,629,075 | warp +433,258 s (20.1 Kerbin days) |
| Y5 D157 05:29 | 27 Dec 03:54:05 UTC<br>26 Dec 19:54:05 PST | 40,195,765 | warp +7,206 s (0.3 Kerbin days) |
| Y5 D157 03:27 | 27 Dec 03:51:54 UTC<br>26 Dec 19:51:54 PST | 40,188,427 | warp +114,259 s (5.3 Kerbin days) |
| Y5 D152 01:40 | 27 Dec 03:49:24 UTC<br>26 Dec 19:49:24 PST | 40,074,018 | warp +4,694 s (0.2 Kerbin days) |
| Y5 D152 00:13 | 27 Dec 03:43:29 UTC<br>26 Dec 19:43:29 PST | 40,068,800 | warp +45,348 s (2.1 Kerbin days) |
| Y5 D149 05:36 | 27 Dec 03:41:58 UTC<br>26 Dec 19:41:58 PST | 40,023,361 | warp +4,779 s (0.2 Kerbin days) |
| Y5 D149 04:12 | 27 Dec 03:39:01 UTC<br>26 Dec 19:39:01 PST | 40,018,379 | warp +4,399 s (0.2 Kerbin days) |
| Y5 D149 02:57 | 27 Dec 03:36:44 UTC<br>26 Dec 19:36:44 PST | 40,013,843 | warp +8,705 s (0.4 Kerbin days) |
| Y5 D149 00:31 | 27 Dec 03:35:51 UTC<br>26 Dec 19:35:51 PST | 40,005,085 | warp +242,671 s (11.2 Kerbin days) |
| Y5 D137 05:04 | 27 Dec 03:33:54 UTC<br>26 Dec 19:33:54 PST | 39,762,297 | warp +41,309 s (1.9 Kerbin days) |
| Y5 D135 04:38 | 27 Dec 03:00:00 UTC<br>26 Dec 19:00:00 PST | 39,717,509 | hour mark |
| Y5 D135 04:12 | 27 Dec 02:33:47 UTC<br>26 Dec 18:33:47 PST | 39,715,936 | warp +6,003 s (0.3 Kerbin days) |
| Y5 D135 02:31 | 27 Dec 02:32:59 UTC<br>26 Dec 18:32:59 PST | 39,709,885 | warp +67,563 s (3.1 Kerbin days) |
| Y5 D132 01:43 | 27 Dec 02:31:21 UTC<br>26 Dec 18:31:21 PST | 39,642,225 | warp +42,858 s (2.0 Kerbin days) |
| Y5 D130 01:07 | 27 Dec 02:00:00 UTC<br>26 Dec 18:00:00 PST | 39,596,835 | hour mark |
| Y5 D130 00:07 | 27 Dec 01:00:00 UTC<br>26 Dec 17:00:00 PST | 39,593,235 | hour mark |
| Y5 D129 05:07 | 27 Dec 00:00:00 UTC<br>26 Dec 16:00:00 PST | 39,589,635 | hour mark |
| Y5 D129 03:13 | 26 Dec 23:00:16 UTC<br>26 Dec 15:00:16 PST | 39,582,802 | warp +44,966 s (2.1 Kerbin days) |
| Y5 D127 02:43 | 26 Dec 23:00:00 UTC<br>26 Dec 15:00:00 PST | 39,537,820 | hour mark |
| Y5 D127 02:36 | 26 Dec 22:56:53 UTC<br>26 Dec 14:56:53 PST | 39,537,399 | warp +5,274 s (0.2 Kerbin days) |
| Y5 D127 01:06 | 26 Dec 22:56:42 UTC<br>26 Dec 14:56:42 PST | 39,531,981 | warp +26,087 s (1.2 Kerbin days) |
| Y5 D125 04:37 | 26 Dec 22:15:38 UTC<br>26 Dec 14:15:38 PST | 39,501,452 | warp +3,896 s (0.2 Kerbin days) |
| Y5 D125 03:17 | 26 Dec 22:09:24 UTC<br>26 Dec 14:09:24 PST | 39,496,650 | warp +22,936 s (1.1 Kerbin days) |
| Y5 D124 02:14 | 26 Dec 22:02:30 UTC<br>26 Dec 14:02:30 PST | 39,471,247 | warp +5,543 s (0.3 Kerbin days) |
| Y5 D124 00:40 | 26 Dec 22:01:45 UTC<br>26 Dec 14:01:45 PST | 39,465,658 | warp +27,550 s (1.3 Kerbin days) |
| Y5 D122 05:00 | 26 Dec 22:00:00 UTC<br>26 Dec 14:00:00 PST | 39,438,003 | hour mark |
| Y5 D122 04:35 | 26 Dec 21:42:59 UTC<br>26 Dec 13:42:59 PST | 39,436,552 | warp +5,586 s (0.3 Kerbin days) |
| Y5 D122 03:02 | 26 Dec 21:42:13 UTC<br>26 Dec 13:42:13 PST | 39,430,921 | warp +27,227 s (1.3 Kerbin days) |
| Y5 D121 00:23 | 26 Dec 21:00:00 UTC<br>26 Dec 13:00:00 PST | 39,399,800 | hour mark |
| Y5 D121 00:19 | 26 Dec 20:56:39 UTC<br>26 Dec 12:56:39 PST | 39,399,599 | warp +157,686 s (7.3 Kerbin days) |
| Y5 D113 04:29 | 26 Dec 20:54:07 UTC<br>26 Dec 12:54:07 PST | 39,241,762 | warp +139,725 s (6.5 Kerbin days) |
| Y5 D107 01:33 | 26 Dec 20:49:55 UTC<br>26 Dec 12:49:55 PST | 39,101,581 | warp +42,755 s (2.0 Kerbin days) |
| Y5 D105 01:36 | 26 Dec 20:46:03 UTC<br>26 Dec 12:46:03 PST | 39,058,594 | warp +47,897 s (2.2 Kerbin days) |
| Y5 D103 00:18 | 26 Dec 20:45:56 UTC<br>26 Dec 12:45:56 PST | 39,010,690 | warp +99,676 s (4.6 Kerbin days) |
| Y5 D98 02:31 | 26 Dec 20:40:31 UTC<br>26 Dec 12:40:31 PST | 38,910,689 | warp +64,883 s (3.0 Kerbin days) |
| Y5 D95 02:29 | 26 Dec 20:40:18 UTC<br>26 Dec 12:40:18 PST | 38,845,793 | warp +35,099 s (1.6 Kerbin days) |
| Y5 D93 04:44 | 26 Dec 20:40:12 UTC<br>26 Dec 12:40:12 PST | 38,810,689 | warp +99,988 s (4.6 Kerbin days) |
| Y5 D89 00:58 | 26 Dec 20:39:59 UTC<br>26 Dec 12:39:59 PST | 38,710,688 | warp +99,987 s (4.6 Kerbin days) |
| Y5 D84 03:11 | 26 Dec 20:39:47 UTC<br>26 Dec 12:39:47 PST | 38,610,688 | warp +99,986 s (4.6 Kerbin days) |
| Y5 D79 05:24 | 26 Dec 20:39:33 UTC<br>26 Dec 12:39:33 PST | 38,510,689 | warp +99,816 s (4.6 Kerbin days) |
| Y5 D75 01:38 | 26 Dec 20:36:27 UTC<br>26 Dec 12:36:27 PST | 38,410,687 | warp +54,684 s (2.5 Kerbin days) |
| Y5 D72 04:26 | 26 Dec 20:36:16 UTC<br>26 Dec 12:36:16 PST | 38,355,991 | warp +45,298 s (2.1 Kerbin days) |
| Y5 D70 03:51 | 26 Dec 20:36:09 UTC<br>26 Dec 12:36:09 PST | 38,310,687 | warp +99,987 s (4.6 Kerbin days) |
| Y5 D66 00:04 | 26 Dec 20:35:56 UTC<br>26 Dec 12:35:56 PST | 38,210,687 | warp +99,987 s (4.6 Kerbin days) |
| Y5 D61 02:18 | 26 Dec 20:35:44 UTC<br>26 Dec 12:35:44 PST | 38,110,687 | warp +99,982 s (4.6 Kerbin days) |
| Y5 D56 04:31 | 26 Dec 20:35:25 UTC<br>26 Dec 12:35:25 PST | 38,010,686 | warp +99,981 s (4.6 Kerbin days) |
| Y5 D52 00:43 | 26 Dec 20:33:32 UTC<br>26 Dec 12:33:32 PST | 37,910,591 | warp +30,526 s (1.4 Kerbin days) |
| Y5 D50 04:13 | 26 Dec 20:32:26 UTC<br>26 Dec 12:32:26 PST | 37,880,000 | warp +369,780 s (17.1 Kerbin days) |
| Y5 D33 03:29 | 26 Dec 20:31:43 UTC<br>26 Dec 12:31:43 PST | 37,510,177 | warp +576,999 s (26.7 Kerbin days) |
| Y5 D06 05:10 | 26 Dec 20:28:45 UTC<br>26 Dec 12:28:45 PST | 36,933,000 | warp +354,785 s (16.4 Kerbin days) |
| Y4 D416 02:36 | 26 Dec 20:28:03 UTC<br>26 Dec 12:28:03 PST | 36,578,173 | warp +632,994 s (29.3 Kerbin days) |
| Y4 D387 00:43 | 26 Dec 20:25:04 UTC<br>26 Dec 12:25:04 PST | 35,945,000 | warp +109,100 s (5.1 Kerbin days) |
| Y4 D382 00:24 | 26 Dec 20:24:47 UTC<br>26 Dec 12:24:47 PST | 35,835,883 | warp +383,664 s (17.8 Kerbin days) |
| Y4 D364 01:49 | 26 Dec 20:24:03 UTC<br>26 Dec 12:24:03 PST | 35,452,175 | warp +494,997 s (22.9 Kerbin days) |
| Y4 D341 02:16 | 26 Dec 20:21:05 UTC<br>26 Dec 12:21:05 PST | 34,957,000 | warp +93,513 s (4.3 Kerbin days) |
| Y4 D337 00:17 | 26 Dec 20:20:47 UTC<br>26 Dec 12:20:47 PST | 34,863,469 | warp +166,285 s (7.7 Kerbin days) |
| Y4 D329 02:06 | 26 Dec 20:20:25 UTC<br>26 Dec 12:20:25 PST | 34,697,161 | warp +364,665 s (16.9 Kerbin days) |
| Y4 D312 02:47 | 26 Dec 20:19:43 UTC<br>26 Dec 12:19:43 PST | 34,332,453 | warp +374,996 s (17.4 Kerbin days) |
| Y4 D295 00:37 | 26 Dec 20:19:18 UTC<br>26 Dec 12:19:18 PST | 33,957,433 | warp +168,191 s (7.8 Kerbin days) |
| Y4 D287 01:23 | 26 Dec 20:00:00 UTC<br>26 Dec 12:00:00 PST | 33,787,407 | hour mark |
| Y4 D287 00:47 | 26 Dec 19:46:48 UTC<br>26 Dec 11:46:48 PST | 33,785,225 | warp +5,001 s (0.2 Kerbin days) |
| Y4 D286 05:23 | 26 Dec 19:46:04 UTC<br>26 Dec 11:46:04 PST | 33,780,181 | warp +10,466 s (0.5 Kerbin days) |
| Y4 D286 00:23 | 26 Dec 19:00:00 UTC<br>26 Dec 11:00:00 PST | 33,762,208 | hour mark |
| Y4 D286 00:08 | 26 Dec 18:47:46 UTC<br>26 Dec 10:47:46 PST | 33,761,294 | warp +155,603 s (7.2 Kerbin days) |
| Y4 D278 04:54 | 26 Dec 18:47:27 UTC<br>26 Dec 10:47:27 PST | 33,605,672 | warp +9,119 s (0.4 Kerbin days) |
| Y4 D278 00:55 | 26 Dec 18:30:43 UTC<br>26 Dec 10:30:43 PST | 33,591,302 | warp +11,487 s (0.5 Kerbin days) |
| Y4 D277 03:40 | 26 Dec 18:27:59 UTC<br>26 Dec 10:27:59 PST | 33,579,650 | warp +8,508 s (0.4 Kerbin days) |
| Y4 D277 01:18 | 26 Dec 18:27:05 UTC<br>26 Dec 10:27:05 PST | 33,571,088 | warp +251,798 s (11.7 Kerbin days) |
| Y4 D265 03:19 | 26 Dec 18:25:14 UTC<br>26 Dec 10:25:14 PST | 33,319,180 | warp +41,467 s (1.9 Kerbin days) |
| Y4 D263 03:01 | 26 Dec 18:00:00 UTC<br>26 Dec 10:00:00 PST | 33,274,899 | hour mark |
| Y4 D263 02:46 | 26 Dec 17:47:58 UTC<br>26 Dec 09:47:58 PST | 33,273,995 | warp +15,242 s (0.7 Kerbin days) |
| Y4 D262 04:32 | 26 Dec 17:47:40 UTC<br>26 Dec 09:47:40 PST | 33,258,735 | warp +4,744 s (0.2 Kerbin days) |
| Y4 D262 02:30 | 26 Dec 17:29:53 UTC<br>26 Dec 09:29:53 PST | 33,251,458 | warp +5,441 s (0.3 Kerbin days) |
| Y4 D262 00:59 | 26 Dec 17:29:10 UTC<br>26 Dec 09:29:10 PST | 33,245,973 | warp +21,186 s (1.0 Kerbin days) |
| Y4 D261 01:04 | 26 Dec 17:27:16 UTC<br>26 Dec 09:27:16 PST | 33,224,674 | warp +5,467 s (0.3 Kerbin days) |
| Y4 D260 04:39 | 26 Dec 17:00:00 UTC<br>26 Dec 09:00:00 PST | 33,215,947 | hour mark |
| Y4 D260 04:38 | 26 Dec 16:59:13 UTC<br>26 Dec 08:59:13 PST | 33,215,900 | warp +52,618 s (2.4 Kerbin days) |
| Y4 D258 01:48 | 26 Dec 16:46:27 UTC<br>26 Dec 08:46:27 PST | 33,162,516 | warp +6,212 s (0.3 Kerbin days) |
| Y4 D257 05:58 | 26 Dec 16:43:44 UTC<br>26 Dec 08:43:44 PST | 33,155,938 | warp +6,310 s (0.3 Kerbin days) |
| Y4 D257 04:11 | 26 Dec 16:41:55 UTC<br>26 Dec 08:41:55 PST | 33,149,518 | warp +5,118 s (0.2 Kerbin days) |
| Y4 D257 02:45 | 26 Dec 16:41:05 UTC<br>26 Dec 08:41:05 PST | 33,144,350 | warp +10,154 s (0.5 Kerbin days) |
| Y4 D256 04:23 | 26 Dec 16:26:13 UTC<br>26 Dec 08:26:13 PST | 33,128,586 | warp +17,652 s (0.8 Kerbin days) |
| Y4 D255 05:26 | 26 Dec 16:23:47 UTC<br>26 Dec 08:23:47 PST | 33,110,787 | warp +9,546 s (0.4 Kerbin days) |
| Y4 D255 02:46 | 26 Dec 16:23:00 UTC<br>26 Dec 08:23:00 PST | 33,101,195 | warp +177,211 s (8.2 Kerbin days) |
| Y4 D247 01:20 | 26 Dec 16:18:40 UTC<br>26 Dec 08:18:40 PST | 32,923,224 | warp +26,916 s (1.2 Kerbin days) |
| Y4 D245 05:50 | 26 Dec 16:17:43 UTC<br>26 Dec 08:17:43 PST | 32,896,252 | warp +449,753 s (20.8 Kerbin days) |
| Y4 D225 00:38 | 26 Dec 16:07:09 UTC<br>26 Dec 08:07:09 PST | 32,445,506 | warp +69,590 s (3.2 Kerbin days) |
| Y4 D221 05:13 | 26 Dec 16:04:12 UTC<br>26 Dec 08:04:12 PST | 32,375,586 | warp +152,951 s (7.1 Kerbin days) |
| Y4 D214 04:39 | 26 Dec 16:00:00 UTC<br>26 Dec 08:00:00 PST | 32,222,383 | hour mark |
| Y4 D214 03:36 | 26 Dec 15:20:24 UTC<br>26 Dec 07:20:24 PST | 32,218,607 | warp +4,987 s (0.2 Kerbin days) |
| Y4 D214 02:12 | 26 Dec 15:19:43 UTC<br>26 Dec 07:19:43 PST | 32,213,579 | warp +10,469 s (0.5 Kerbin days) |
| Y4 D213 03:48 | 26 Dec 15:05:05 UTC<br>26 Dec 07:05:05 PST | 32,197,710 | warp +12,382 s (0.6 Kerbin days) |
| Y4 D213 00:18 | 26 Dec 15:01:07 UTC<br>26 Dec 07:01:07 PST | 32,185,090 | warp +250,715 s (11.6 Kerbin days) |
| Y4 D201 02:38 | 26 Dec 15:00:00 UTC<br>26 Dec 07:00:00 PST | 31,934,308 | hour mark |
| Y4 D201 02:38 | 26 Dec 14:59:48 UTC<br>26 Dec 06:59:48 PST | 31,934,296 | warp +448,659 s (20.8 Kerbin days) |
| Y4 D180 03:58 | 26 Dec 14:57:37 UTC<br>26 Dec 06:57:37 PST | 31,485,498 | warp +399,590 s (18.5 Kerbin days) |
| Y4 D162 00:57 | 26 Dec 14:56:54 UTC<br>26 Dec 06:56:54 PST | 31,085,865 | warp +34,100 s (1.6 Kerbin days) |
| Y4 D160 03:21 | 26 Dec 14:49:09 UTC<br>26 Dec 06:49:09 PST | 31,051,300 | warp +18,336 s (0.8 Kerbin days) |
| Y4 D159 04:06 | 26 Dec 14:45:35 UTC<br>26 Dec 06:45:35 PST | 31,032,400 | warp +53,990 s (2.5 Kerbin days) |
| Y4 D157 00:59 | 26 Dec 14:42:48 UTC<br>26 Dec 06:42:48 PST | 30,977,958 | warp +31,302 s (1.4 Kerbin days) |
| Y4 D155 04:15 | 26 Dec 14:40:47 UTC<br>26 Dec 06:40:47 PST | 30,946,535 | warp +11,832 s (0.5 Kerbin days) |
| Y4 D155 00:09 | 26 Dec 14:34:58 UTC<br>26 Dec 06:34:58 PST | 30,931,799 | warp +44,391 s (2.1 Kerbin days) |
| Y4 D152 05:49 | 26 Dec 14:34:25 UTC<br>26 Dec 06:34:25 PST | 30,887,375 | warp +9,692 s (0.4 Kerbin days) |
| Y4 D152 02:41 | 26 Dec 14:33:19 UTC<br>26 Dec 06:33:19 PST | 30,876,073 | warp +389,496 s (18.0 Kerbin days) |
| Y4 D134 02:27 | 26 Dec 14:31:51 UTC<br>26 Dec 06:31:51 PST | 30,486,436 | warp +500,996 s (23.2 Kerbin days) |
| Y4 D111 01:13 | 26 Dec 14:27:51 UTC<br>26 Dec 06:27:51 PST | 29,985,200 | warp +8,355 s (0.4 Kerbin days) |
| Y4 D110 03:18 | 26 Dec 14:15:56 UTC<br>26 Dec 06:15:56 PST | 29,971,099 | warp +20,841 s (1.0 Kerbin days) |
| Y4 D109 02:11 | 26 Dec 14:02:43 UTC<br>26 Dec 06:02:43 PST | 29,945,502 | warp +96,178 s (4.5 Kerbin days) |
| Y4 D104 05:26 | 26 Dec 14:00:00 UTC<br>26 Dec 06:00:00 PST | 29,849,161 | hour mark |
| Y4 D104 03:43 | 26 Dec 13:50:03 UTC<br>26 Dec 05:50:03 PST | 29,842,998 | warp +58,009 s (2.7 Kerbin days) |
| Y4 D101 03:55 | 26 Dec 13:38:07 UTC<br>26 Dec 05:38:07 PST | 29,778,957 | warp +43,284 s (2.0 Kerbin days) |
| Y4 D99 03:42 | 26 Dec 13:29:21 UTC<br>26 Dec 05:29:21 PST | 29,734,956 | warp +47,080 s (2.2 Kerbin days) |
| Y4 D97 02:36 | 26 Dec 13:27:52 UTC<br>26 Dec 05:27:52 PST | 29,687,787 | warp +236,448 s (10.9 Kerbin days) |
| Y4 D86 02:19 | 26 Dec 13:17:19 UTC<br>26 Dec 05:17:19 PST | 29,449,199 | warp +187,435 s (8.7 Kerbin days) |
| Y4 D77 04:14 | 26 Dec 13:16:21 UTC<br>26 Dec 05:16:21 PST | 29,261,671 | warp +444,657 s (20.6 Kerbin days) |
| Y4 D57 00:27 | 26 Dec 13:00:00 UTC<br>26 Dec 05:00:00 PST | 28,816,034 | hour mark |
| Y4 D57 00:27 | 26 Dec 12:59:49 UTC<br>26 Dec 04:59:49 PST | 28,816,023 | warp +3,979 s (0.2 Kerbin days) |
| Y4 D56 05:20 | 26 Dec 12:59:08 UTC<br>26 Dec 04:59:08 PST | 28,812,003 | warp +10,678 s (0.5 Kerbin days) |
| Y4 D56 01:05 | 26 Dec 12:10:47 UTC<br>26 Dec 04:10:47 PST | 28,796,755 | warp +273,061 s (12.6 Kerbin days) |
| Y4 D43 03:14 | 26 Dec 12:10:10 UTC<br>26 Dec 04:10:10 PST | 28,523,657 | warp +8,826 s (0.4 Kerbin days) |
| Y4 D43 00:45 | 26 Dec 12:08:18 UTC<br>26 Dec 04:08:18 PST | 28,514,719 | warp +166,822 s (7.7 Kerbin days) |
| Y4 D35 02:15 | 26 Dec 12:00:00 UTC<br>26 Dec 04:00:00 PST | 28,347,300 | hour mark |
| Y4 D35 02:05 | 26 Dec 11:59:25 UTC<br>26 Dec 03:59:25 PST | 28,346,746 | warp +51,738 s (2.4 Kerbin days) |
| Y4 D32 04:45 | 26 Dec 11:55:13 UTC<br>26 Dec 03:55:13 PST | 28,291,541 | warp +4,275 s (0.2 Kerbin days) |
| Y4 D32 03:32 | 26 Dec 11:53:04 UTC<br>26 Dec 03:53:04 PST | 28,287,137 | warp +9,516 s (0.4 Kerbin days) |
| Y4 D32 00:52 | 26 Dec 11:52:15 UTC<br>26 Dec 03:52:15 PST | 28,277,573 | warp +151,614 s (7.0 Kerbin days) |
| Y4 D25 00:44 | 26 Dec 11:50:38 UTC<br>26 Dec 03:50:38 PST | 28,125,862 | warp +36,858 s (1.7 Kerbin days) |
| Y4 D23 01:55 | 26 Dec 11:36:48 UTC<br>26 Dec 03:36:48 PST | 28,086,946 | warp +9,552 s (0.4 Kerbin days) |
| Y4 D22 05:15 | 26 Dec 11:35:58 UTC<br>26 Dec 03:35:58 PST | 28,077,344 | warp +186,092 s (8.6 Kerbin days) |
| Y4 D14 01:31 | 26 Dec 11:33:35 UTC<br>26 Dec 03:33:35 PST | 27,891,109 | warp +171,304 s (7.9 Kerbin days) |
| Y4 D06 00:43 | 26 Dec 11:04:52 UTC<br>26 Dec 03:04:52 PST | 27,715,433 | warp +21,477 s (1.0 Kerbin days) |
| Y4 D05 00:43 | 26 Dec 11:02:52 UTC<br>26 Dec 03:02:52 PST | 27,693,836 | warp +9,500 s (0.4 Kerbin days) |
| Y4 D04 04:04 | 26 Dec 11:02:03 UTC<br>26 Dec 03:02:03 PST | 27,684,287 | warp +190,591 s (8.8 Kerbin days) |
| Y3 D421 05:06 | 26 Dec 11:00:00 UTC<br>26 Dec 03:00:00 PST | 27,493,573 | hour mark |
| Y3 D421 05:05 | 26 Dec 10:59:31 UTC<br>26 Dec 02:59:31 PST | 27,493,544 | warp +112,524 s (5.2 Kerbin days) |
| Y3 D416 03:30 | 26 Dec 10:40:05 UTC<br>26 Dec 02:40:05 PST | 27,379,854 | warp +5,803 s (0.3 Kerbin days) |
| Y3 D416 01:26 | 26 Dec 10:30:21 UTC<br>26 Dec 02:30:21 PST | 27,372,380 | warp +8,808 s (0.4 Kerbin days) |
| Y3 D415 04:55 | 26 Dec 10:27:41 UTC<br>26 Dec 02:27:41 PST | 27,363,349 | warp +40,243 s (1.9 Kerbin days) |
| Y3 D413 05:43 | 26 Dec 10:26:42 UTC<br>26 Dec 02:26:42 PST | 27,322,990 | warp +20,044 s (0.9 Kerbin days) |
| Y3 D413 00:06 | 26 Dec 10:24:59 UTC<br>26 Dec 02:24:59 PST | 27,302,780 | warp +93,227 s (4.3 Kerbin days) |
| Y3 D408 03:39 | 26 Dec 10:21:00 UTC<br>26 Dec 02:21:00 PST | 27,207,579 | warp +6,972 s (0.3 Kerbin days) |
| Y3 D408 01:40 | 26 Dec 10:18:32 UTC<br>26 Dec 02:18:32 PST | 27,200,458 | warp +9,517 s (0.4 Kerbin days) |
| Y3 D407 05:01 | 26 Dec 10:17:45 UTC<br>26 Dec 02:17:45 PST | 27,190,895 | warp +159,841 s (7.4 Kerbin days) |
| Y3 D400 02:35 | 26 Dec 10:16:06 UTC<br>26 Dec 02:16:06 PST | 27,030,954 | warp +19,144 s (0.9 Kerbin days) |
| Y3 D399 03:13 | 26 Dec 10:12:58 UTC<br>26 Dec 02:12:58 PST | 27,011,623 | warp +413,518 s (19.1 Kerbin days) |
| Y3 D380 02:02 | 26 Dec 10:00:00 UTC<br>26 Dec 02:00:00 PST | 26,596,925 | hour mark |
| Y3 D380 01:59 | 26 Dec 09:57:53 UTC<br>26 Dec 01:57:53 PST | 26,596,798 | warp +81,174 s (3.8 Kerbin days) |
| Y3 D376 02:48 | 26 Dec 09:49:33 UTC<br>26 Dec 01:49:33 PST | 26,513,293 | warp +72,106 s (3.3 Kerbin days) |
| Y3 D373 00:24 | 26 Dec 09:28:01 UTC<br>26 Dec 01:28:01 PST | 26,439,894 | warp +97,208 s (4.5 Kerbin days) |
| Y3 D368 03:23 | 26 Dec 09:26:55 UTC<br>26 Dec 01:26:55 PST | 26,342,586 | warp +107,486 s (5.0 Kerbin days) |
| Y3 D363 03:31 | 26 Dec 09:26:19 UTC<br>26 Dec 01:26:19 PST | 26,235,064 | warp +333,255 s (15.4 Kerbin days) |
| Y3 D347 05:36 | 26 Dec 09:09:12 UTC<br>26 Dec 01:09:12 PST | 25,896,999 | warp +134,823 s (6.2 Kerbin days) |
| Y3 D341 04:07 | 26 Dec 09:07:10 UTC<br>26 Dec 01:07:10 PST | 25,762,055 | warp +5,065 s (0.2 Kerbin days) |
| Y3 D341 02:42 | 26 Dec 09:06:25 UTC<br>26 Dec 01:06:25 PST | 25,756,945 | warp +10,727 s (0.5 Kerbin days) |
| Y3 D340 04:34 | 26 Dec 09:00:00 UTC<br>26 Dec 01:00:00 PST | 25,742,091 | hour mark |
| Y3 D340 02:34 | 26 Dec 08:00:00 UTC<br>26 Dec 00:00:00 PST | 25,734,887 | hour mark |
| Y3 D340 01:52 | 26 Dec 07:54:28 UTC<br>25 Dec 23:54:28 PST | 25,732,378 | warp +6,114 s (0.3 Kerbin days) |
| Y3 D340 00:08 | 26 Dec 07:52:01 UTC<br>25 Dec 23:52:01 PST | 25,726,117 | warp +9,047 s (0.4 Kerbin days) |
| Y3 D339 03:36 | 26 Dec 07:51:08 UTC<br>25 Dec 23:51:08 PST | 25,717,017 | warp +126,685 s (5.9 Kerbin days) |
| Y3 D333 04:23 | 26 Dec 07:49:26 UTC<br>25 Dec 23:49:26 PST | 25,590,230 | warp +18,637 s (0.9 Kerbin days) |
| Y3 D332 05:00 | 26 Dec 07:38:53 UTC<br>25 Dec 23:38:53 PST | 25,570,811 | warp +4,571 s (0.2 Kerbin days) |
| Y3 D332 03:41 | 26 Dec 07:36:06 UTC<br>25 Dec 23:36:06 PST | 25,566,073 | warp +9,007 s (0.4 Kerbin days) |
| Y3 D332 01:10 | 26 Dec 07:35:14 UTC<br>25 Dec 23:35:14 PST | 25,557,014 | warp +205,922 s (9.5 Kerbin days) |
| Y3 D322 02:37 | 26 Dec 07:15:07 UTC<br>25 Dec 23:15:07 PST | 25,346,224 | warp +299,383 s (13.9 Kerbin days) |
| Y3 D308 02:43 | 26 Dec 07:00:00 UTC<br>25 Dec 23:00:00 PST | 25,044,181 | hour mark |
| Y3 D308 02:38 | 26 Dec 06:55:08 UTC<br>25 Dec 22:55:08 PST | 25,043,889 | warp +4,883 s (0.2 Kerbin days) |
| Y3 D308 01:02 | 26 Dec 06:52:09 UTC<br>25 Dec 22:52:09 PST | 25,038,137 | warp +123,550 s (5.7 Kerbin days) |
| Y3 D302 02:41 | 26 Dec 06:50:32 UTC<br>25 Dec 22:50:32 PST | 24,914,490 | warp +20,984 s (1.0 Kerbin days) |
| Y3 D301 02:29 | 26 Dec 06:29:12 UTC<br>25 Dec 22:29:12 PST | 24,892,164 | warp +6,147 s (0.3 Kerbin days) |
| Y3 D301 00:46 | 26 Dec 06:28:54 UTC<br>25 Dec 22:28:54 PST | 24,886,000 | warp +6,641 s (0.3 Kerbin days) |
| Y3 D300 04:55 | 26 Dec 06:28:35 UTC<br>25 Dec 22:28:35 PST | 24,879,339 | warp +4,765 s (0.2 Kerbin days) |
| Y3 D300 02:08 | 26 Dec 06:09:24 UTC<br>25 Dec 22:09:24 PST | 24,869,300 | warp +13,544 s (0.6 Kerbin days) |
| Y3 D299 04:19 | 26 Dec 06:06:07 UTC<br>25 Dec 22:06:07 PST | 24,855,558 | warp +5,433 s (0.3 Kerbin days) |
| Y3 D299 02:47 | 26 Dec 06:05:21 UTC<br>25 Dec 22:05:21 PST | 24,850,079 | warp +21,332 s (1.0 Kerbin days) |
| Y3 D298 02:50 | 26 Dec 06:03:28 UTC<br>25 Dec 22:03:28 PST | 24,828,633 | warp +5,402 s (0.3 Kerbin days) |
| Y3 D298 01:17 | 26 Dec 06:00:00 UTC<br>25 Dec 22:00:00 PST | 24,823,024 | hour mark |
| Y3 D297 05:57 | 26 Dec 05:00:00 UTC<br>25 Dec 21:00:00 PST | 24,818,220 | hour mark |
| Y3 D297 04:09 | 26 Dec 04:07:43 UTC<br>25 Dec 20:07:43 PST | 24,811,773 | warp +98,197 s (4.5 Kerbin days) |
| Y3 D293 00:49 | 26 Dec 04:04:31 UTC<br>25 Dec 20:04:31 PST | 24,713,383 | warp +207,606 s (9.6 Kerbin days) |
| Y3 D283 02:36 | 26 Dec 04:00:00 UTC<br>25 Dec 20:00:00 PST | 24,503,819 | hour mark |
| Y3 D283 01:25 | 26 Dec 03:47:22 UTC<br>25 Dec 19:47:22 PST | 24,499,555 | warp +71,668 s (3.3 Kerbin days) |
| Y3 D279 05:29 | 26 Dec 03:45:34 UTC<br>25 Dec 19:45:34 PST | 24,427,780 | warp +137,192 s (6.4 Kerbin days) |
| Y3 D273 03:13 | 26 Dec 03:37:06 UTC<br>25 Dec 19:37:06 PST | 24,289,996 | warp +164,737 s (7.6 Kerbin days) |
| Y3 D265 05:25 | 26 Dec 03:35:53 UTC<br>25 Dec 19:35:53 PST | 24,125,142 | warp +380,063 s (17.6 Kerbin days) |
| Y3 D248 01:49 | 26 Dec 03:34:19 UTC<br>25 Dec 19:34:19 PST | 23,744,950 | warp +567,031 s (26.3 Kerbin days) |
| Y3 D222 00:17 | 26 Dec 03:33:18 UTC<br>25 Dec 19:33:18 PST | 23,177,823 | warp +422,950 s (19.6 Kerbin days) |
| Y3 D202 02:46 | 26 Dec 03:32:17 UTC<br>25 Dec 19:32:17 PST | 22,754,777 | warp +490,958 s (22.7 Kerbin days) |
| Y3 D179 04:22 | 26 Dec 03:31:18 UTC<br>25 Dec 19:31:18 PST | 22,263,726 | warp +596,968 s (27.6 Kerbin days) |
| Y3 D152 00:31 | 26 Dec 03:30:16 UTC<br>25 Dec 19:30:16 PST | 21,666,670 | warp +470,962 s (21.8 Kerbin days) |
| Y3 D130 01:40 | 26 Dec 03:29:15 UTC<br>25 Dec 19:29:15 PST | 21,195,612 | warp +452,970 s (21.0 Kerbin days) |
| Y3 D109 01:49 | 26 Dec 03:28:19 UTC<br>25 Dec 19:28:19 PST | 20,742,552 | warp +567,020 s (26.3 Kerbin days) |
| Y3 D83 00:17 | 26 Dec 03:27:24 UTC<br>25 Dec 19:27:24 PST | 20,175,434 | warp +643,003 s (29.8 Kerbin days) |
| Y3 D53 01:38 | 26 Dec 03:26:26 UTC<br>25 Dec 19:26:26 PST | 19,532,338 | warp +522,996 s (24.2 Kerbin days) |
| Y3 D29 00:20 | 26 Dec 03:25:31 UTC<br>25 Dec 19:25:31 PST | 19,009,252 | warp +528,977 s (24.5 Kerbin days) |
| Y3 D04 03:22 | 26 Dec 03:24:37 UTC<br>25 Dec 19:24:37 PST | 18,480,177 | warp +572,998 s (26.5 Kerbin days) |
| Y2 D403 05:54 | 26 Dec 03:19:28 UTC<br>25 Dec 19:19:28 PST | 17,906,075 | warp +586,988 s (27.2 Kerbin days) |
| Y2 D376 03:58 | 26 Dec 03:05:39 UTC<br>25 Dec 19:05:39 PST | 17,315,890 | warp +480,991 s (22.3 Kerbin days) |
| Y2 D354 02:15 | 26 Dec 03:00:00 UTC<br>25 Dec 19:00:00 PST | 16,834,559 | hour mark |
| Y2 D354 02:09 | 26 Dec 02:53:36 UTC<br>25 Dec 18:53:36 PST | 16,834,175 | warp +8,632 s (0.4 Kerbin days) |
| Y2 D353 05:43 | 26 Dec 02:51:15 UTC<br>25 Dec 18:51:15 PST | 16,825,402 | warp +29,106 s (1.3 Kerbin days) |
| Y2 D352 03:35 | 26 Dec 02:48:23 UTC<br>25 Dec 18:48:23 PST | 16,796,124 | warp +9,275 s (0.4 Kerbin days) |
| Y2 D352 00:59 | 26 Dec 02:47:30 UTC<br>25 Dec 18:47:30 PST | 16,786,796 | warp +132,783 s (6.1 Kerbin days) |
| Y2 D346 00:05 | 26 Dec 02:45:51 UTC<br>25 Dec 18:45:51 PST | 16,653,914 | warp +18,170 s (0.8 Kerbin days) |
| Y2 D345 00:02 | 26 Dec 02:00:00 UTC<br>25 Dec 18:00:00 PST | 16,632,162 | hour mark |
| Y2 D344 05:42 | 26 Dec 01:40:02 UTC<br>25 Dec 17:40:02 PST | 16,630,964 | warp +5,812 s (0.3 Kerbin days) |
| Y2 D344 03:02 | 26 Dec 01:00:00 UTC<br>25 Dec 17:00:00 PST | 16,621,327 | hour mark |
| Y2 D344 01:38 | 26 Dec 00:15:09 UTC<br>25 Dec 16:15:09 PST | 16,616,330 | warp +6,312 s (0.3 Kerbin days) |
| Y2 D343 05:38 | 26 Dec 00:00:00 UTC<br>25 Dec 16:00:00 PST | 16,609,109 | hour mark |
| Y2 D343 05:23 | 25 Dec 23:44:50 UTC<br>25 Dec 15:44:50 PST | 16,608,199 | warp +7,998 s (0.4 Kerbin days) |
| Y2 D343 03:07 | 25 Dec 23:42:41 UTC<br>25 Dec 15:42:41 PST | 16,600,071 | warp +4,701 s (0.2 Kerbin days) |
| Y2 D343 01:40 | 25 Dec 23:33:26 UTC<br>25 Dec 15:33:26 PST | 16,594,815 | warp +20,825 s (1.0 Kerbin days) |
| Y2 D342 01:01 | 25 Dec 23:00:00 UTC<br>25 Dec 15:00:00 PST | 16,570,876 | hour mark |
| Y2 D341 05:12 | 25 Dec 22:19:31 UTC<br>25 Dec 14:19:31 PST | 16,564,339 | warp +46,386 s (2.1 Kerbin days) |
| Y2 D339 03:25 | 25 Dec 22:16:34 UTC<br>25 Dec 14:16:34 PST | 16,514,700 | warp +14,674 s (0.7 Kerbin days) |
| Y2 D338 05:19 | 25 Dec 22:16:08 UTC<br>25 Dec 14:16:08 PST | 16,499,999 | warp +110,680 s (5.1 Kerbin days) |
| Y2 D333 04:35 | 25 Dec 22:15:51 UTC<br>25 Dec 14:15:51 PST | 16,389,302 | warp +441,857 s (20.5 Kerbin days) |
| Y2 D313 01:49 | 25 Dec 22:15:01 UTC<br>25 Dec 14:15:01 PST | 15,947,395 | warp +559,018 s (25.9 Kerbin days) |
| Y2 D287 02:32 | 25 Dec 22:14:50 UTC<br>25 Dec 14:14:50 PST | 15,388,366 | warp +425,006 s (19.7 Kerbin days) |
| Y2 D267 04:29 | 25 Dec 22:14:40 UTC<br>25 Dec 14:14:40 PST | 14,963,350 | warp +526,993 s (24.4 Kerbin days) |
| Y2 D243 02:05 | 25 Dec 22:14:29 UTC<br>25 Dec 14:14:29 PST | 14,436,347 | warp +561,020 s (26.0 Kerbin days) |
| Y2 D217 02:15 | 25 Dec 22:14:18 UTC<br>25 Dec 14:14:18 PST | 13,875,316 | warp +425,006 s (19.7 Kerbin days) |
| Y2 D197 04:11 | 25 Dec 22:14:08 UTC<br>25 Dec 14:14:08 PST | 13,450,300 | warp +447,015 s (20.7 Kerbin days) |
| Y2 D177 00:01 | 25 Dec 22:13:58 UTC<br>25 Dec 14:13:58 PST | 13,003,275 | warp +427,009 s (19.8 Kerbin days) |
| Y2 D157 01:24 | 25 Dec 22:13:48 UTC<br>25 Dec 14:13:48 PST | 12,576,256 | warp +604,974 s (28.0 Kerbin days) |
| Y2 D129 01:04 | 25 Dec 22:11:30 UTC<br>25 Dec 14:11:30 PST | 11,970,249 | warp +77,010 s (3.6 Kerbin days) |
| Y2 D125 03:37 | 25 Dec 22:08:02 UTC<br>25 Dec 14:08:02 PST | 11,893,031 | warp +72,627 s (3.4 Kerbin days) |
| Y2 D122 01:20 | 25 Dec 22:02:41 UTC<br>25 Dec 14:02:41 PST | 11,820,001 | warp +337,197 s (15.6 Kerbin days) |
| Y2 D106 03:07 | 25 Dec 22:00:00 UTC<br>25 Dec 14:00:00 PST | 11,480,853 | hour mark |
| Y2 D106 02:58 | 25 Dec 21:51:44 UTC<br>25 Dec 13:51:44 PST | 11,480,322 | warp +440,259 s (20.4 Kerbin days) |
| Y2 D85 05:19 | 25 Dec 21:00:00 UTC<br>25 Dec 13:00:00 PST | 11,035,196 | hour mark |
| Y2 D85 04:45 | 25 Dec 20:36:37 UTC<br>25 Dec 12:36:37 PST | 11,033,151 | warp +15,118 s (0.7 Kerbin days) |
| Y2 D85 00:33 | 25 Dec 20:36:12 UTC<br>25 Dec 12:36:12 PST | 11,018,009 | warp +4,489 s (0.2 Kerbin days) |
| Y2 D84 03:51 | 25 Dec 20:20:02 UTC<br>25 Dec 12:20:02 PST | 11,008,299 | warp +5,280 s (0.2 Kerbin days) |
| Y2 D84 02:20 | 25 Dec 20:17:33 UTC<br>25 Dec 12:17:33 PST | 11,002,829 | warp +5,423 s (0.3 Kerbin days) |
| Y2 D84 00:49 | 25 Dec 20:17:23 UTC<br>25 Dec 12:17:23 PST | 10,997,395 | warp +21,487 s (1.0 Kerbin days) |
| Y2 D83 00:50 | 25 Dec 20:16:04 UTC<br>25 Dec 12:16:04 PST | 10,975,829 | warp +5,526 s (0.3 Kerbin days) |
| Y2 D82 04:49 | 25 Dec 20:00:00 UTC<br>25 Dec 12:00:00 PST | 10,968,560 | hour mark |
| Y2 D82 02:20 | 25 Dec 19:00:00 UTC<br>25 Dec 11:00:00 PST | 10,959,655 | hour mark |
| Y2 D82 01:53 | 25 Dec 18:57:14 UTC<br>25 Dec 10:57:14 PST | 10,957,988 | warp +5,734 s (0.3 Kerbin days) |
| Y2 D82 00:17 | 25 Dec 18:57:02 UTC<br>25 Dec 10:57:02 PST | 10,952,241 | warp +18,191 s (0.8 Kerbin days) |
| Y2 D81 00:56 | 25 Dec 18:52:45 UTC<br>25 Dec 10:52:45 PST | 10,932,999 | warp +53,290 s (2.5 Kerbin days) |
| Y2 D78 03:42 | 25 Dec 18:29:25 UTC<br>25 Dec 10:29:25 PST | 10,878,128 | warp +151,035 s (7.0 Kerbin days) |
| Y2 D71 03:44 | 25 Dec 18:29:02 UTC<br>25 Dec 10:29:02 PST | 10,727,071 | warp +9,111 s (0.4 Kerbin days) |
| Y2 D70 05:14 | 25 Dec 18:11:47 UTC<br>25 Dec 10:11:47 PST | 10,710,850 | warp +9,301 s (0.4 Kerbin days) |
| Y2 D70 02:38 | 25 Dec 18:11:33 UTC<br>25 Dec 10:11:33 PST | 10,701,535 | warp +118,662 s (5.5 Kerbin days) |
| Y2 D64 05:39 | 25 Dec 18:09:36 UTC<br>25 Dec 10:09:36 PST | 10,582,755 | warp +36,443 s (1.7 Kerbin days) |
| Y2 D63 01:11 | 25 Dec 18:00:00 UTC<br>25 Dec 10:00:00 PST | 10,545,101 | hour mark |
| Y2 D62 05:56 | 25 Dec 17:15:06 UTC<br>25 Dec 09:15:06 PST | 10,540,560 | warp +10,843 s (0.5 Kerbin days) |
| Y2 D62 02:53 | 25 Dec 17:12:52 UTC<br>25 Dec 09:12:52 PST | 10,529,584 | warp +4,281 s (0.2 Kerbin days) |
| Y2 D62 01:39 | 25 Dec 17:11:21 UTC<br>25 Dec 09:11:21 PST | 10,525,185 | warp +8,982 s (0.4 Kerbin days) |
| Y2 D61 05:09 | 25 Dec 17:11:07 UTC<br>25 Dec 09:11:07 PST | 10,516,189 | warp +143,758 s (6.7 Kerbin days) |
| Y2 D55 00:10 | 25 Dec 17:00:00 UTC<br>25 Dec 09:00:00 PST | 10,368,623 | hour mark |
| Y2 D54 05:58 | 25 Dec 16:50:39 UTC<br>25 Dec 08:50:39 PST | 10,367,884 | warp +41,040 s (1.9 Kerbin days) |
| Y2 D53 00:33 | 25 Dec 16:50:29 UTC<br>25 Dec 08:50:29 PST | 10,326,834 | warp +4,678 s (0.2 Kerbin days) |
| Y2 D52 03:16 | 25 Dec 16:33:05 UTC<br>25 Dec 08:33:05 PST | 10,314,975 | warp +14,875 s (0.7 Kerbin days) |
| Y2 D51 05:05 | 25 Dec 16:30:09 UTC<br>25 Dec 08:30:09 PST | 10,299,900 | warp +5,464 s (0.3 Kerbin days) |
| Y2 D51 03:33 | 25 Dec 16:29:59 UTC<br>25 Dec 08:29:59 PST | 10,294,426 | warp +21,212 s (1.0 Kerbin days) |
| Y2 D50 03:38 | 25 Dec 16:28:27 UTC<br>25 Dec 08:28:27 PST | 10,273,123 | warp +5,455 s (0.3 Kerbin days) |
| Y2 D50 01:07 | 25 Dec 16:00:00 UTC<br>25 Dec 08:00:00 PST | 10,264,078 | hour mark |
| Y2 D49 05:19 | 25 Dec 15:04:40 UTC<br>25 Dec 07:04:40 PST | 10,257,570 | warp +5,192 s (0.2 Kerbin days) |
| Y2 D49 03:50 | 25 Dec 15:02:28 UTC<br>25 Dec 07:02:28 PST | 10,252,246 | warp +5,775 s (0.3 Kerbin days) |
| Y2 D49 02:13 | 25 Dec 15:01:47 UTC<br>25 Dec 07:01:47 PST | 10,246,430 | warp +14,890 s (0.7 Kerbin days) |
| Y2 D48 03:24 | 25 Dec 15:00:00 UTC<br>25 Dec 07:00:00 PST | 10,229,046 | hour mark |
| Y2 D48 03:21 | 25 Dec 14:57:35 UTC<br>25 Dec 06:57:35 PST | 10,228,901 | warp +18,329 s (0.8 Kerbin days) |
| Y2 D47 04:15 | 25 Dec 14:56:31 UTC<br>25 Dec 06:56:31 PST | 10,210,509 | warp +103,041 s (4.8 Kerbin days) |
| Y2 D42 04:30 | 25 Dec 14:44:41 UTC<br>25 Dec 06:44:41 PST | 10,103,444 | warp +15,802 s (0.7 Kerbin days) |
| Y2 D42 00:04 | 25 Dec 14:41:51 UTC<br>25 Dec 06:41:51 PST | 10,087,472 | warp +9,105 s (0.4 Kerbin days) |
| Y2 D41 03:32 | 25 Dec 14:41:04 UTC<br>25 Dec 06:41:04 PST | 10,078,320 | warp +145,143 s (6.7 Kerbin days) |
| Y2 D34 04:10 | 25 Dec 14:26:55 UTC<br>25 Dec 06:26:55 PST | 9,929,422 | warp +16,961 s (0.8 Kerbin days) |
| Y2 D33 05:27 | 25 Dec 14:26:35 UTC<br>25 Dec 06:26:35 PST | 9,912,442 | warp +311,259 s (14.4 Kerbin days) |
| Y2 D19 00:43 | 25 Dec 14:00:00 UTC<br>25 Dec 06:00:00 PST | 9,593,017 | hour mark |
| Y2 D19 00:37 | 25 Dec 13:57:25 UTC<br>25 Dec 05:57:25 PST | 9,592,666 | warp +194,481 s (9.0 Kerbin days) |
| Y2 D10 00:35 | 25 Dec 13:56:47 UTC<br>25 Dec 05:56:47 PST | 9,398,147 | warp +9,098 s (0.4 Kerbin days) |
| Y2 D09 02:37 | 25 Dec 13:39:34 UTC<br>25 Dec 05:39:34 PST | 9,383,833 | warp +14,485 s (0.7 Kerbin days) |
| Y2 D08 04:33 | 25 Dec 13:37:06 UTC<br>25 Dec 05:37:06 PST | 9,369,200 | warp +8,508 s (0.4 Kerbin days) |
| Y2 D08 02:10 | 25 Dec 13:36:19 UTC<br>25 Dec 05:36:19 PST | 9,360,646 | warp +250,110 s (11.6 Kerbin days) |
| Y1 D422 04:40 | 25 Dec 13:34:25 UTC<br>25 Dec 05:34:25 PST | 9,110,421 | warp +41,670 s (1.9 Kerbin days) |
| Y1 D420 03:28 | 25 Dec 13:00:00 UTC<br>25 Dec 05:00:00 PST | 9,062,883 | hour mark |
| Y1 D420 02:05 | 25 Dec 12:10:42 UTC<br>25 Dec 04:10:42 PST | 9,057,946 | warp +16,934 s (0.8 Kerbin days) |
| Y1 D419 03:00 | 25 Dec 12:00:00 UTC<br>25 Dec 04:00:00 PST | 9,039,613 | hour mark |
| Y1 D419 02:13 | 25 Dec 11:54:58 UTC<br>25 Dec 03:54:58 PST | 9,036,797 | warp +3,610 s (0.2 Kerbin days) |
| Y1 D419 00:40 | 25 Dec 11:50:30 UTC<br>25 Dec 03:50:30 PST | 9,031,203 | warp +9,042 s (0.4 Kerbin days) |
| Y1 D418 04:08 | 25 Dec 11:49:41 UTC<br>25 Dec 03:49:41 PST | 9,022,113 | warp +142,625 s (6.6 Kerbin days) |
| Y1 D411 05:16 | 25 Dec 11:24:31 UTC<br>25 Dec 03:24:31 PST | 8,875,019 | warp +40,684 s (1.9 Kerbin days) |
| Y1 D409 05:58 | 25 Dec 11:24:22 UTC<br>25 Dec 03:24:22 PST | 8,834,326 | warp +4,687 s (0.2 Kerbin days) |
| Y1 D409 03:25 | 25 Dec 11:10:01 UTC<br>25 Dec 03:10:01 PST | 8,825,126 | warp +36,981 s (1.7 Kerbin days) |
| Y1 D407 05:06 | 25 Dec 11:06:56 UTC<br>25 Dec 03:06:56 PST | 8,787,960 | warp +5,421 s (0.3 Kerbin days) |
| Y1 D407 03:34 | 25 Dec 11:06:08 UTC<br>25 Dec 03:06:08 PST | 8,782,491 | warp +21,358 s (1.0 Kerbin days) |
| Y1 D406 03:37 | 25 Dec 11:04:25 UTC<br>25 Dec 03:04:25 PST | 8,761,031 | warp +5,476 s (0.3 Kerbin days) |
| Y1 D406 02:01 | 25 Dec 11:00:00 UTC<br>25 Dec 03:00:00 PST | 8,755,290 | hour mark |
| Y1 D406 01:33 | 25 Dec 10:40:16 UTC<br>25 Dec 02:40:16 PST | 8,753,638 | warp +15,101 s (0.7 Kerbin days) |
| Y1 D405 03:19 | 25 Dec 10:37:56 UTC<br>25 Dec 02:37:56 PST | 8,738,398 | warp +47,338 s (2.2 Kerbin days) |
| Y1 D403 02:07 | 25 Dec 10:34:27 UTC<br>25 Dec 02:34:27 PST | 8,690,851 | warp +8,325 s (0.4 Kerbin days) |
| Y1 D402 05:36 | 25 Dec 10:22:21 UTC<br>25 Dec 02:22:21 PST | 8,681,800 | warp +4,940 s (0.2 Kerbin days) |
| Y1 D402 04:14 | 25 Dec 10:22:10 UTC<br>25 Dec 02:22:10 PST | 8,676,849 | warp +13,856 s (0.6 Kerbin days) |
| Y1 D401 05:26 | 25 Dec 10:00:00 UTC<br>25 Dec 02:00:00 PST | 8,659,582 | hour mark |
| Y1 D401 05:03 | 25 Dec 09:40:53 UTC<br>25 Dec 01:40:53 PST | 8,658,204 | warp +40,246 s (1.9 Kerbin days) |
| Y1 D399 05:52 | 25 Dec 09:40:43 UTC<br>25 Dec 01:40:43 PST | 8,617,948 | warp +4,646 s (0.2 Kerbin days) |
| Y1 D399 02:55 | 25 Dec 09:22:59 UTC<br>25 Dec 01:22:59 PST | 8,607,358 | warp +79,997 s (3.7 Kerbin days) |
| Y1 D395 04:39 | 25 Dec 09:19:44 UTC<br>25 Dec 01:19:44 PST | 8,527,166 | warp +5,425 s (0.3 Kerbin days) |
| Y1 D395 03:08 | 25 Dec 09:18:57 UTC<br>25 Dec 01:18:57 PST | 8,521,694 | warp +21,345 s (1.0 Kerbin days) |
| Y1 D394 03:10 | 25 Dec 09:17:14 UTC<br>25 Dec 01:17:14 PST | 8,500,247 | warp +5,488 s (0.3 Kerbin days) |
| Y1 D394 01:10 | 25 Dec 09:00:00 UTC<br>25 Dec 01:00:00 PST | 8,493,003 | hour mark |
| Y1 D394 00:53 | 25 Dec 08:43:06 UTC<br>25 Dec 00:43:06 PST | 8,491,989 | warp +54,125 s (2.5 Kerbin days) |
| Y1 D391 03:48 | 25 Dec 08:40:41 UTC<br>25 Dec 00:40:41 PST | 8,437,719 | warp +44,452 s (2.1 Kerbin days) |
| Y1 D389 03:18 | 25 Dec 08:31:46 UTC<br>25 Dec 00:31:46 PST | 8,392,732 | warp +18,269 s (0.8 Kerbin days) |
| Y1 D388 04:11 | 25 Dec 08:29:19 UTC<br>25 Dec 00:29:19 PST | 8,374,316 | warp +5,504 s (0.3 Kerbin days) |
| Y1 D388 02:39 | 25 Dec 08:28:38 UTC<br>25 Dec 00:28:38 PST | 8,368,772 | warp +11,939 s (0.6 Kerbin days) |
| Y1 D387 05:18 | 25 Dec 08:27:01 UTC<br>25 Dec 00:27:01 PST | 8,356,735 | warp +19,870 s (0.9 Kerbin days) |
| Y1 D386 05:44 | 25 Dec 08:24:07 UTC<br>25 Dec 00:24:07 PST | 8,336,692 | warp +20,109 s (0.9 Kerbin days) |
| Y1 D385 05:45 | 25 Dec 08:00:00 UTC<br>25 Dec 00:00:00 PST | 8,315,136 | hour mark |
| Y1 D385 04:20 | 25 Dec 07:14:30 UTC<br>24 Dec 23:14:30 PST | 8,310,010 | warp +3,708 s (0.2 Kerbin days) |
| Y1 D385 03:17 | 25 Dec 07:13:25 UTC<br>24 Dec 23:13:25 PST | 8,306,237 | warp +8,025 s (0.4 Kerbin days) |
| Y1 D384 05:46 | 25 Dec 07:06:58 UTC<br>24 Dec 23:06:58 PST | 8,293,572 | warp +30,516 s (1.4 Kerbin days) |
| Y1 D383 03:10 | 25 Dec 07:00:00 UTC<br>24 Dec 23:00:00 PST | 8,262,638 | hour mark |
| Y1 D383 03:03 | 25 Dec 06:55:44 UTC<br>24 Dec 22:55:44 PST | 8,262,207 | warp +210,991 s (9.8 Kerbin days) |
| Y1 D373 04:26 | 25 Dec 06:55:17 UTC<br>24 Dec 22:55:17 PST | 8,051,188 | warp +8,282 s (0.4 Kerbin days) |
| Y1 D373 01:03 | 25 Dec 06:35:50 UTC<br>24 Dec 22:35:50 PST | 8,039,000 | warp +20,867 s (1.0 Kerbin days) |
| Y1 D372 01:13 | 25 Dec 06:33:45 UTC<br>24 Dec 22:33:45 PST | 8,018,009 | warp +9,302 s (0.4 Kerbin days) |
| Y1 D371 04:37 | 25 Dec 06:32:57 UTC<br>24 Dec 22:32:57 PST | 8,008,658 | warp +130,160 s (6.0 Kerbin days) |
| Y1 D365 04:26 | 25 Dec 06:31:19 UTC<br>24 Dec 22:31:19 PST | 7,878,400 | warp +21,661 s (1.0 Kerbin days) |
| Y1 D364 04:21 | 25 Dec 06:26:44 UTC<br>24 Dec 22:26:44 PST | 7,856,463 | warp +11,538 s (0.5 Kerbin days) |
| Y1 D364 00:42 | 25 Dec 06:00:00 UTC<br>24 Dec 22:00:00 PST | 7,843,321 | hour mark |
| Y1 D363 05:24 | 25 Dec 05:08:30 UTC<br>24 Dec 21:08:30 PST | 7,838,683 | warp +14,983 s (0.7 Kerbin days) |
| Y1 D363 01:14 | 25 Dec 05:08:05 UTC<br>24 Dec 21:08:05 PST | 7,823,675 | warp +9,990 s (0.5 Kerbin days) |
| Y1 D362 04:25 | 25 Dec 05:05:52 UTC<br>24 Dec 21:05:52 PST | 7,813,552 | warp +9,448 s (0.4 Kerbin days) |
| Y1 D362 01:47 | 25 Dec 05:05:07 UTC<br>24 Dec 21:05:07 PST | 7,804,059 | warp +193,422 s (9.0 Kerbin days) |
| Y1 D353 01:50 | 25 Dec 05:00:00 UTC<br>24 Dec 21:00:00 PST | 7,609,826 | hour mark |
| Y1 D353 01:48 | 25 Dec 04:57:41 UTC<br>24 Dec 20:57:41 PST | 7,609,687 | warp +377,958 s (17.5 Kerbin days) |
| Y1 D335 04:25 | 25 Dec 04:37:39 UTC<br>24 Dec 20:37:39 PST | 7,230,340 | warp +24,841 s (1.2 Kerbin days) |
| Y1 D334 03:28 | 25 Dec 04:34:28 UTC<br>24 Dec 20:34:28 PST | 7,205,307 | warp +8,592 s (0.4 Kerbin days) |
| Y1 D334 01:04 | 25 Dec 04:33:38 UTC<br>24 Dec 20:33:38 PST | 7,196,665 | warp +240,290 s (11.1 Kerbin days) |
| Y1 D323 00:17 | 25 Dec 04:31:49 UTC<br>24 Dec 20:31:49 PST | 6,956,266 | warp +41,004 s (1.9 Kerbin days) |
| Y1 D320 05:49 | 25 Dec 04:00:00 UTC<br>24 Dec 20:00:00 PST | 6,911,381 | hour mark |
| Y1 D320 05:46 | 25 Dec 03:59:39 UTC<br>24 Dec 19:59:39 PST | 6,911,214 | warp +39,403 s (1.8 Kerbin days) |
| Y1 D319 00:50 | 25 Dec 03:59:30 UTC<br>24 Dec 19:59:30 PST | 6,871,801 | warp +4,744 s (0.2 Kerbin days) |
| Y1 D318 04:40 | 25 Dec 03:40:07 UTC<br>24 Dec 19:40:07 PST | 6,864,037 | warp +5,437 s (0.3 Kerbin days) |
| Y1 D318 03:09 | 25 Dec 03:39:18 UTC<br>24 Dec 19:39:18 PST | 6,858,550 | warp +26,121 s (1.2 Kerbin days) |
| Y1 D317 00:58 | 25 Dec 03:15:10 UTC<br>24 Dec 19:15:10 PST | 6,829,097 | warp +15,588 s (0.7 Kerbin days) |
| Y1 D316 02:36 | 25 Dec 03:13:02 UTC<br>24 Dec 19:13:02 PST | 6,813,381 | warp +31,604 s (1.5 Kerbin days) |
| Y1 D314 05:39 | 25 Dec 03:08:46 UTC<br>24 Dec 19:08:46 PST | 6,781,172 | warp +15,020 s (0.7 Kerbin days) |
| Y1 D314 01:24 | 25 Dec 03:04:30 UTC<br>24 Dec 19:04:30 PST | 6,765,895 | warp +4,385 s (0.2 Kerbin days) |
| Y1 D314 00:09 | 25 Dec 03:02:22 UTC<br>24 Dec 19:02:22 PST | 6,761,382 | warp +14,414 s (0.7 Kerbin days) |
| Y1 D313 02:07 | 25 Dec 03:00:00 UTC<br>24 Dec 19:00:00 PST | 6,746,826 | hour mark |
| Y1 D313 02:06 | 25 Dec 02:59:00 UTC<br>24 Dec 18:59:00 PST | 6,746,766 | warp +7,658 s (0.4 Kerbin days) |
| Y1 D312 05:57 | 25 Dec 02:58:11 UTC<br>24 Dec 18:58:11 PST | 6,739,059 | warp +89,701 s (4.2 Kerbin days) |
| Y1 D308 05:01 | 25 Dec 02:56:36 UTC<br>24 Dec 18:56:36 PST | 6,649,262 | warp +25,501 s (1.2 Kerbin days) |
| Y1 D307 03:20 | 25 Dec 02:40:04 UTC<br>24 Dec 18:40:04 PST | 6,621,617 | warp +4,947 s (0.2 Kerbin days) |
| Y1 D307 01:55 | 25 Dec 02:37:54 UTC<br>24 Dec 18:37:54 PST | 6,616,540 | warp +5,645 s (0.3 Kerbin days) |
| Y1 D307 00:20 | 25 Dec 02:37:14 UTC<br>24 Dec 18:37:14 PST | 6,610,854 | warp +27,415 s (1.3 Kerbin days) |
| Y1 D305 04:36 | 25 Dec 02:33:30 UTC<br>24 Dec 18:33:30 PST | 6,583,009 | warp +38,030 s (1.8 Kerbin days) |
| Y1 D303 05:14 | 25 Dec 02:03:46 UTC<br>24 Dec 18:03:46 PST | 6,542,077 | warp +14,673 s (0.7 Kerbin days) |
| Y1 D303 00:41 | 25 Dec 02:00:00 UTC<br>24 Dec 18:00:00 PST | 6,525,697 | hour mark |
| Y1 D303 00:32 | 25 Dec 01:50:23 UTC<br>24 Dec 17:50:23 PST | 6,525,120 | warp +37,269 s (1.7 Kerbin days) |
| Y1 D301 02:07 | 25 Dec 01:46:52 UTC<br>24 Dec 17:46:52 PST | 6,487,640 | warp +20,952 s (1.0 Kerbin days) |
| Y1 D300 01:41 | 25 Dec 01:30:53 UTC<br>24 Dec 17:30:53 PST | 6,464,502 | warp +5,716 s (0.3 Kerbin days) |
| Y1 D300 00:05 | 25 Dec 01:30:11 UTC<br>24 Dec 17:30:11 PST | 6,458,743 | warp +27,031 s (1.3 Kerbin days) |
| Y1 D298 04:27 | 25 Dec 01:26:14 UTC<br>24 Dec 17:26:14 PST | 6,431,265 | warp +27,681 s (1.3 Kerbin days) |
| Y1 D297 02:22 | 25 Dec 01:05:15 UTC<br>24 Dec 17:05:15 PST | 6,402,146 | warp +171,448 s (7.9 Kerbin days) |
| Y1 D289 02:44 | 25 Dec 01:04:53 UTC<br>24 Dec 17:04:53 PST | 6,230,676 | warp +9,138 s (0.4 Kerbin days) |
| Y1 D289 00:05 | 25 Dec 01:00:00 UTC<br>24 Dec 17:00:00 PST | 6,221,121 | hour mark |
| Y1 D288 05:26 | 25 Dec 00:45:43 UTC<br>24 Dec 16:45:43 PST | 6,218,811 | warp +3,935 s (0.2 Kerbin days) |
| Y1 D288 04:20 | 25 Dec 00:44:58 UTC<br>24 Dec 16:44:58 PST | 6,214,831 | warp +16,982 s (0.8 Kerbin days) |
| Y1 D287 05:35 | 25 Dec 00:42:33 UTC<br>24 Dec 16:42:33 PST | 6,197,704 | warp +9,142 s (0.4 Kerbin days) |
| Y1 D287 03:01 | 25 Dec 00:41:41 UTC<br>24 Dec 16:41:41 PST | 6,188,511 | warp +132,031 s (6.1 Kerbin days) |
| Y1 D281 02:19 | 25 Dec 00:40:04 UTC<br>24 Dec 16:40:04 PST | 6,056,384 | warp +19,454 s (0.9 Kerbin days) |
| Y1 D280 02:21 | 25 Dec 00:19:59 UTC<br>24 Dec 16:19:59 PST | 6,034,913 | warp +17,488 s (0.8 Kerbin days) |
| Y1 D279 02:40 | 25 Dec 00:14:09 UTC<br>24 Dec 16:14:09 PST | 6,014,454 | warp +5,765 s (0.3 Kerbin days) |
| Y1 D279 01:04 | 25 Dec 00:13:24 UTC<br>24 Dec 16:13:24 PST | 6,008,644 | warp +26,377 s (1.2 Kerbin days) |
| Y1 D277 04:31 | 25 Dec 00:00:00 UTC<br>24 Dec 16:00:00 PST | 5,977,908 | hour mark |
| Y1 D277 04:00 | 24 Dec 23:31:48 UTC<br>24 Dec 15:31:48 PST | 5,976,034 | warp +12,737 s (0.6 Kerbin days) |
| Y1 D277 00:27 | 24 Dec 23:30:58 UTC<br>24 Dec 15:30:58 PST | 5,963,248 | warp +4,599 s (0.2 Kerbin days) |
| Y1 D276 03:40 | 24 Dec 23:05:46 UTC<br>24 Dec 15:05:46 PST | 5,953,217 | warp +5,408 s (0.3 Kerbin days) |
| Y1 D276 02:09 | 24 Dec 23:04:58 UTC<br>24 Dec 15:04:58 PST | 5,947,761 | warp +26,391 s (1.2 Kerbin days) |
| Y1 D275 00:36 | 24 Dec 23:00:00 UTC<br>24 Dec 15:00:00 PST | 5,920,568 | hour mark |
| Y1 D274 04:43 | 24 Dec 22:00:00 UTC<br>24 Dec 14:00:00 PST | 5,913,816 | hour mark |
| Y1 D274 03:32 | 24 Dec 21:30:39 UTC<br>24 Dec 13:30:39 PST | 5,909,560 | warp +226,753 s (10.5 Kerbin days) |
| Y1 D264 00:32 | 24 Dec 21:29:43 UTC<br>24 Dec 13:29:43 PST | 5,682,750 | warp +9,093 s (0.4 Kerbin days) |
| Y1 D263 02:19 | 24 Dec 21:03:38 UTC<br>24 Dec 13:03:38 PST | 5,667,589 | warp +3,995 s (0.2 Kerbin days) |
| Y1 D263 00:50 | 24 Dec 21:00:34 UTC<br>24 Dec 13:00:34 PST | 5,662,223 | warp +6,780 s (0.3 Kerbin days) |
| Y1 D262 04:56 | 24 Dec 21:00:00 UTC<br>24 Dec 13:00:00 PST | 5,655,409 | hour mark |
| Y1 D262 04:56 | 24 Dec 20:59:49 UTC<br>24 Dec 12:59:49 PST | 5,655,398 | warp +68,519 s (3.2 Kerbin days) |
| Y1 D259 03:53 | 24 Dec 20:58:18 UTC<br>24 Dec 12:58:18 PST | 5,586,789 | warp +34,045 s (1.6 Kerbin days) |
| Y1 D257 05:14 | 24 Dec 20:00:00 UTC<br>24 Dec 12:00:00 PST | 5,548,482 | hour mark |
| Y1 D257 04:58 | 24 Dec 19:46:18 UTC<br>24 Dec 11:46:18 PST | 5,547,486 | warp +40,330 s (1.9 Kerbin days) |
| Y1 D255 05:35 | 24 Dec 19:44:05 UTC<br>24 Dec 11:44:05 PST | 5,506,536 | warp +4,680 s (0.2 Kerbin days) |
| Y1 D255 02:53 | 24 Dec 19:26:24 UTC<br>24 Dec 11:26:24 PST | 5,496,792 | warp +51,986 s (2.4 Kerbin days) |
| Y1 D253 00:26 | 24 Dec 19:26:05 UTC<br>24 Dec 11:26:05 PST | 5,444,787 | warp +3,996 s (0.2 Kerbin days) |
| Y1 D252 05:16 | 24 Dec 19:23:08 UTC<br>24 Dec 11:23:08 PST | 5,440,614 | warp +5,414 s (0.3 Kerbin days) |
| Y1 D252 03:45 | 24 Dec 19:22:19 UTC<br>24 Dec 11:22:19 PST | 5,435,151 | warp +26,336 s (1.2 Kerbin days) |
| Y1 D251 01:40 | 24 Dec 19:00:00 UTC<br>24 Dec 11:00:00 PST | 5,406,041 | hour mark |
| Y1 D251 00:35 | 24 Dec 18:00:00 UTC<br>24 Dec 10:00:00 PST | 5,402,117 | hour mark |
| Y1 D251 00:24 | 24 Dec 17:51:54 UTC<br>24 Dec 09:51:54 PST | 5,401,449 | warp +40,203 s (1.9 Kerbin days) |
| Y1 D249 01:13 | 24 Dec 17:51:45 UTC<br>24 Dec 09:51:45 PST | 5,361,237 | warp +4,720 s (0.2 Kerbin days) |
| Y1 D248 05:01 | 24 Dec 17:42:01 UTC<br>24 Dec 09:42:01 PST | 5,353,302 | warp +14,185 s (0.7 Kerbin days) |
| Y1 D248 00:59 | 24 Dec 17:36:42 UTC<br>24 Dec 09:36:42 PST | 5,338,798 | warp +9,041 s (0.4 Kerbin days) |
| Y1 D247 04:28 | 24 Dec 17:35:57 UTC<br>24 Dec 09:35:57 PST | 5,329,712 | warp +88,455 s (4.1 Kerbin days) |
| Y1 D243 03:04 | 24 Dec 17:22:39 UTC<br>24 Dec 09:22:39 PST | 5,238,298 | warp +22,776 s (1.1 Kerbin days) |
| Y1 D242 02:39 | 24 Dec 17:17:06 UTC<br>24 Dec 09:17:06 PST | 5,215,188 | warp +32,008 s (1.5 Kerbin days) |
| Y1 D240 05:42 | 24 Dec 17:13:13 UTC<br>24 Dec 09:13:13 PST | 5,182,948 | warp +5,435 s (0.3 Kerbin days) |
| Y1 D240 04:11 | 24 Dec 17:12:24 UTC<br>24 Dec 09:12:24 PST | 5,177,465 | warp +25,852 s (1.2 Kerbin days) |
| Y1 D239 02:39 | 24 Dec 17:00:00 UTC<br>24 Dec 09:00:00 PST | 5,150,367 | hour mark |
| Y1 D239 01:50 | 24 Dec 16:32:17 UTC<br>24 Dec 08:32:17 PST | 5,147,440 | warp +16,517 s (0.8 Kerbin days) |
| Y1 D238 03:11 | 24 Dec 16:28:24 UTC<br>24 Dec 08:28:24 PST | 5,130,690 | warp +9,391 s (0.4 Kerbin days) |
| Y1 D238 00:30 | 24 Dec 16:28:00 UTC<br>24 Dec 08:28:00 PST | 5,121,004 | warp +152,886 s (7.1 Kerbin days) |
| Y1 D230 05:56 | 24 Dec 16:22:45 UTC<br>24 Dec 08:22:45 PST | 4,967,803 | warp +36,429 s (1.7 Kerbin days) |
| Y1 D229 01:08 | 24 Dec 16:06:36 UTC<br>24 Dec 08:06:36 PST | 4,928,929 | warp +246,578 s (11.4 Kerbin days) |
| Y1 D217 04:13 | 24 Dec 16:00:00 UTC<br>24 Dec 08:00:00 PST | 4,680,801 | hour mark |
| Y1 D217 04:11 | 24 Dec 15:57:58 UTC<br>24 Dec 07:57:58 PST | 4,680,679 | warp +12,442 s (0.6 Kerbin days) |
| Y1 D216 05:40 | 24 Dec 15:44:59 UTC<br>24 Dec 07:44:59 PST | 4,664,400 | warp +8,407 s (0.4 Kerbin days) |
| Y1 D216 03:08 | 24 Dec 15:42:02 UTC<br>24 Dec 07:42:02 PST | 4,655,330 | warp +4,513 s (0.2 Kerbin days) |
| Y1 D216 01:51 | 24 Dec 15:39:39 UTC<br>24 Dec 07:39:39 PST | 4,650,674 | warp +8,498 s (0.4 Kerbin days) |
| Y1 D215 04:11 | 24 Dec 15:13:33 UTC<br>24 Dec 07:13:33 PST | 4,637,484 | warp +5,465 s (0.3 Kerbin days) |
| Y1 D215 02:39 | 24 Dec 15:12:39 UTC<br>24 Dec 07:12:39 PST | 4,631,966 | warp +26,792 s (1.2 Kerbin days) |
| Y1 D214 00:55 | 24 Dec 15:00:00 UTC<br>24 Dec 07:00:00 PST | 4,604,159 | hour mark |
| Y1 D214 00:47 | 24 Dec 14:51:21 UTC<br>24 Dec 06:51:21 PST | 4,603,640 | warp +5,017 s (0.2 Kerbin days) |
| Y1 D213 04:51 | 24 Dec 14:39:32 UTC<br>24 Dec 06:39:32 PST | 4,596,700 | warp +18,282 s (0.8 Kerbin days) |
| Y1 D212 05:42 | 24 Dec 14:35:24 UTC<br>24 Dec 06:35:24 PST | 4,578,170 | warp +13,080 s (0.6 Kerbin days) |
| Y1 D212 02:01 | 24 Dec 14:32:15 UTC<br>24 Dec 06:32:15 PST | 4,564,900 | warp +9,297 s (0.4 Kerbin days) |
| Y1 D211 05:25 | 24 Dec 14:31:09 UTC<br>24 Dec 06:31:09 PST | 4,555,500 | warp +183,725 s (8.5 Kerbin days) |
| Y1 D203 02:20 | 24 Dec 14:29:03 UTC<br>24 Dec 06:29:03 PST | 4,371,649 | warp +37,637 s (1.7 Kerbin days) |
| Y1 D201 02:53 | 24 Dec 14:00:00 UTC<br>24 Dec 06:00:00 PST | 4,330,395 | hour mark |
| Y1 D201 01:53 | 24 Dec 13:00:00 UTC<br>24 Dec 05:00:00 PST | 4,326,795 | hour mark |
| Y1 D201 00:53 | 24 Dec 12:00:00 UTC<br>24 Dec 04:00:00 PST | 4,323,195 | hour mark |
| Y1 D201 00:01 | 24 Dec 11:08:03 UTC<br>24 Dec 03:08:03 PST | 4,320,070 | warp +60,493 s (2.8 Kerbin days) |
| Y1 D198 01:12 | 24 Dec 11:07:52 UTC<br>24 Dec 03:07:52 PST | 4,259,565 | warp +180,106 s (8.3 Kerbin days) |
| Y1 D189 05:08 | 24 Dec 11:05:20 UTC<br>24 Dec 03:05:20 PST | 4,079,307 | warp +4,261 s (0.2 Kerbin days) |
| Y1 D189 03:52 | 24 Dec 11:00:00 UTC<br>24 Dec 03:00:00 PST | 4,074,727 | hour mark |
| Y1 D189 03:50 | 24 Dec 10:58:21 UTC<br>24 Dec 02:58:21 PST | 4,074,628 | warp +6,627 s (0.3 Kerbin days) |
| Y1 D189 01:01 | 24 Dec 10:00:00 UTC<br>24 Dec 02:00:00 PST | 4,064,500 | hour mark |
| Y1 D188 05:56 | 24 Dec 09:46:40 UTC<br>24 Dec 01:46:40 PST | 4,060,597 | warp +132,092 s (6.1 Kerbin days) |
| Y1 D182 05:04 | 24 Dec 09:44:15 UTC<br>24 Dec 01:44:15 PST | 3,927,879 | warp +7,882 s (0.4 Kerbin days) |
| Y1 D181 05:31 | 24 Dec 09:12:51 UTC<br>24 Dec 01:12:51 PST | 3,907,890 | warp +10,987 s (0.5 Kerbin days) |
| Y1 D181 02:27 | 24 Dec 09:12:23 UTC<br>24 Dec 01:12:23 PST | 3,896,874 | warp +3,995 s (0.2 Kerbin days) |
| Y1 D181 01:14 | 24 Dec 09:06:02 UTC<br>24 Dec 01:06:02 PST | 3,892,499 | warp +8,217 s (0.4 Kerbin days) |
| Y1 D180 04:57 | 24 Dec 09:05:45 UTC<br>24 Dec 01:05:45 PST | 3,884,265 | warp +261,659 s (12.1 Kerbin days) |
| Y1 D168 04:11 | 24 Dec 09:00:00 UTC<br>24 Dec 01:00:00 PST | 3,622,260 | hour mark |
| Y1 D168 04:10 | 24 Dec 08:59:00 UTC<br>24 Dec 00:59:00 PST | 3,622,200 | warp +8,622 s (0.4 Kerbin days) |
| Y1 D168 00:56 | 24 Dec 08:49:42 UTC<br>24 Dec 00:49:42 PST | 3,610,591 | warp +30,644 s (1.4 Kerbin days) |
| Y1 D166 02:48 | 24 Dec 08:00:00 UTC<br>24 Dec 00:00:00 PST | 3,574,129 | hour mark |
| Y1 D166 01:54 | 24 Dec 07:55:22 UTC<br>23 Dec 23:55:22 PST | 3,570,893 | warp +155,515 s (7.2 Kerbin days) |
| Y1 D159 00:31 | 24 Dec 07:52:08 UTC<br>23 Dec 23:52:08 PST | 3,414,702 | warp +7,982 s (0.4 Kerbin days) |
| Y1 D158 04:15 | 24 Dec 07:48:47 UTC<br>23 Dec 23:48:47 PST | 3,406,517 | warp +4,903 s (0.2 Kerbin days) |
| Y1 D158 01:30 | 24 Dec 07:30:23 UTC<br>23 Dec 23:30:23 PST | 3,396,638 | warp +8,417 s (0.4 Kerbin days) |
| Y1 D157 05:08 | 24 Dec 07:28:57 UTC<br>23 Dec 23:28:57 PST | 3,388,136 | warp +235,843 s (10.9 Kerbin days) |
| Y1 D146 05:29 | 24 Dec 07:20:34 UTC<br>23 Dec 23:20:34 PST | 3,151,790 | warp +19,670 s (0.9 Kerbin days) |
| Y1 D145 05:59 | 24 Dec 07:17:45 UTC<br>23 Dec 23:17:45 PST | 3,131,951 | warp +41,487 s (1.9 Kerbin days) |
| Y1 D144 00:21 | 24 Dec 07:11:50 UTC<br>23 Dec 23:11:50 PST | 3,090,108 | warp +5,003 s (0.2 Kerbin days) |
| Y1 D143 04:46 | 24 Dec 07:00:00 UTC<br>23 Dec 23:00:00 PST | 3,084,395 | hour mark |
| Y1 D143 03:15 | 24 Dec 06:22:03 UTC<br>23 Dec 22:22:03 PST | 3,078,949 | warp +3,655 s (0.2 Kerbin days) |
| Y1 D143 02:07 | 24 Dec 06:14:31 UTC<br>23 Dec 22:14:31 PST | 3,074,843 | warp +9,298 s (0.4 Kerbin days) |
| Y1 D142 05:31 | 24 Dec 06:13:17 UTC<br>23 Dec 22:13:17 PST | 3,065,470 | warp +20,968 s (1.0 Kerbin days) |
| Y1 D141 05:00 | 24 Dec 06:00:00 UTC<br>23 Dec 22:00:00 PST | 3,042,030 | hour mark |
| Y1 D141 04:59 | 24 Dec 05:58:59 UTC<br>23 Dec 21:58:59 PST | 3,041,969 | warp +5,383 s (0.2 Kerbin days) |
| Y1 D141 03:28 | 24 Dec 05:57:48 UTC<br>23 Dec 21:57:48 PST | 3,036,516 | warp +6,332 s (0.3 Kerbin days) |
| Y1 D141 01:36 | 24 Dec 05:51:32 UTC<br>23 Dec 21:51:32 PST | 3,029,808 | warp +22,672 s (1.0 Kerbin days) |
| Y1 D140 01:11 | 24 Dec 05:44:26 UTC<br>23 Dec 21:44:26 PST | 3,006,708 | warp +28,501 s (1.3 Kerbin days) |
| Y1 D138 04:10 | 24 Dec 05:27:54 UTC<br>23 Dec 21:27:54 PST | 2,974,200 | warp +9,156 s (0.4 Kerbin days) |
| Y1 D138 01:26 | 24 Dec 05:24:23 UTC<br>23 Dec 21:24:23 PST | 2,964,360 | warp +4,791 s (0.2 Kerbin days) |
| Y1 D138 00:02 | 24 Dec 05:21:11 UTC<br>23 Dec 21:21:11 PST | 2,959,377 | warp +7,956 s (0.4 Kerbin days) |
| Y1 D137 02:33 | 24 Dec 05:04:00 UTC<br>23 Dec 21:04:00 PST | 2,946,830 | warp +5,455 s (0.3 Kerbin days) |
| Y1 D137 01:02 | 24 Dec 05:03:41 UTC<br>23 Dec 21:03:41 PST | 2,941,355 | warp +26,784 s (1.2 Kerbin days) |
| Y1 D135 05:32 | 24 Dec 05:00:00 UTC<br>23 Dec 21:00:00 PST | 2,914,350 | hour mark |
| Y1 D135 04:16 | 24 Dec 04:00:00 UTC<br>23 Dec 20:00:00 PST | 2,909,792 | hour mark |
| Y1 D135 03:17 | 24 Dec 03:00:47 UTC<br>23 Dec 19:00:47 PST | 2,906,239 | warp +5,631 s (0.3 Kerbin days) |
| Y1 D135 01:42 | 24 Dec 03:00:00 UTC<br>23 Dec 19:00:00 PST | 2,900,561 | hour mark |
| Y1 D134 05:58 | 24 Dec 02:14:36 UTC<br>23 Dec 18:14:36 PST | 2,894,331 | warp +7,890 s (0.4 Kerbin days) |
| Y1 D134 03:40 | 24 Dec 02:08:11 UTC<br>23 Dec 18:08:11 PST | 2,886,056 | warp +8,598 s (0.4 Kerbin days) |
| Y1 D134 01:17 | 24 Dec 02:07:41 UTC<br>23 Dec 18:07:41 PST | 2,877,421 | warp +230,314 s (10.7 Kerbin days) |
| Y1 D123 03:13 | 24 Dec 02:02:14 UTC<br>23 Dec 18:02:14 PST | 2,646,781 | warp +39,830 s (1.8 Kerbin days) |
| Y1 D121 04:06 | 24 Dec 02:00:00 UTC<br>23 Dec 18:00:00 PST | 2,606,816 | hour mark |
| Y1 D121 04:03 | 24 Dec 01:56:35 UTC<br>23 Dec 17:56:35 PST | 2,606,611 | warp +5,053 s (0.2 Kerbin days) |
| Y1 D121 02:19 | 24 Dec 01:37:35 UTC<br>23 Dec 17:37:35 PST | 2,600,372 | warp +11,348 s (0.5 Kerbin days) |
| Y1 D120 04:59 | 24 Dec 01:27:04 UTC<br>23 Dec 17:27:04 PST | 2,588,394 | warp +4,499 s (0.2 Kerbin days) |
| Y1 D120 03:39 | 24 Dec 01:21:38 UTC<br>23 Dec 17:21:38 PST | 2,583,568 | warp +9,593 s (0.4 Kerbin days) |
| Y1 D120 00:14 | 24 Dec 01:03:54 UTC<br>23 Dec 17:03:54 PST | 2,571,246 | warp +5,294 s (0.2 Kerbin days) |
| Y1 D119 04:45 | 24 Dec 01:03:42 UTC<br>23 Dec 17:03:42 PST | 2,565,939 | warp +26,745 s (1.2 Kerbin days) |
| Y1 D118 03:16 | 24 Dec 01:00:00 UTC<br>23 Dec 17:00:00 PST | 2,538,972 | hour mark |
| Y1 D118 02:51 | 24 Dec 00:38:47 UTC<br>23 Dec 16:38:47 PST | 2,537,493 | warp +5,996 s (0.3 Kerbin days) |
| Y1 D118 01:05 | 24 Dec 00:32:10 UTC<br>23 Dec 16:32:10 PST | 2,531,100 | warp +8,731 s (0.4 Kerbin days) |
| Y1 D117 04:39 | 24 Dec 00:31:51 UTC<br>23 Dec 16:31:51 PST | 2,522,350 | warp +10,999 s (0.5 Kerbin days) |
| Y1 D117 01:35 | 24 Dec 00:31:37 UTC<br>23 Dec 16:31:37 PST | 2,511,337 | warp +6,346 s (0.3 Kerbin days) |
| Y1 D116 04:25 | 24 Dec 00:13:12 UTC<br>23 Dec 16:13:12 PST | 2,499,909 | warp +42,403 s (2.0 Kerbin days) |
| Y1 D114 04:25 | 24 Dec 00:00:00 UTC<br>23 Dec 16:00:00 PST | 2,456,714 | hour mark |
| Y1 D114 04:17 | 23 Dec 23:52:43 UTC<br>23 Dec 15:52:43 PST | 2,456,228 | warp +39,264 s (1.8 Kerbin days) |
| Y1 D112 05:12 | 23 Dec 23:42:20 UTC<br>23 Dec 15:42:20 PST | 2,416,340 | warp +4,613 s (0.2 Kerbin days) |
| Y1 D112 03:03 | 23 Dec 23:22:10 UTC<br>23 Dec 15:22:10 PST | 2,408,634 | warp +5,470 s (0.3 Kerbin days) |
| Y1 D112 01:31 | 23 Dec 23:21:14 UTC<br>23 Dec 15:21:14 PST | 2,403,107 | warp +25,417 s (1.2 Kerbin days) |
| Y1 D111 00:06 | 23 Dec 23:00:00 UTC<br>23 Dec 15:00:00 PST | 2,376,416 | hour mark |
| Y1 D110 05:21 | 23 Dec 22:36:45 UTC<br>23 Dec 14:36:45 PST | 2,373,690 | warp +5,524 s (0.3 Kerbin days) |
| Y1 D110 03:49 | 23 Dec 22:36:30 UTC<br>23 Dec 14:36:30 PST | 2,368,150 | warp +20,587 s (1.0 Kerbin days) |
| Y1 D109 03:30 | 23 Dec 22:30:30 UTC<br>23 Dec 14:30:30 PST | 2,345,420 | warp +5,062 s (0.2 Kerbin days) |
| Y1 D109 01:48 | 23 Dec 22:17:26 UTC<br>23 Dec 14:17:26 PST | 2,339,300 | warp +24,178 s (1.1 Kerbin days) |
| Y1 D108 00:55 | 23 Dec 22:07:43 UTC<br>23 Dec 14:07:43 PST | 2,314,539 | warp +7,671 s (0.4 Kerbin days) |
| Y1 D107 04:24 | 23 Dec 22:00:00 UTC<br>23 Dec 14:00:00 PST | 2,305,441 | hour mark |
| Y1 D107 04:19 | 23 Dec 21:55:09 UTC<br>23 Dec 13:55:09 PST | 2,305,150 | warp +6,362 s (0.3 Kerbin days) |
| Y1 D107 02:23 | 23 Dec 21:45:20 UTC<br>23 Dec 13:45:20 PST | 2,298,199 | warp +5,733 s (0.3 Kerbin days) |
| Y1 D107 00:02 | 23 Dec 21:00:00 UTC<br>23 Dec 13:00:00 PST | 2,289,746 | hour mark |
| Y1 D107 00:00 | 23 Dec 20:57:54 UTC<br>23 Dec 12:57:54 PST | 2,289,620 | warp +5,505 s (0.3 Kerbin days) |
| Y1 D106 04:28 | 23 Dec 20:57:30 UTC<br>23 Dec 12:57:30 PST | 2,284,091 | warp +25,235 s (1.2 Kerbin days) |
| Y1 D105 02:08 | 23 Dec 20:36:17 UTC<br>23 Dec 12:36:17 PST | 2,254,128 | warp +209,471 s (9.7 Kerbin days) |
| Y1 D95 03:54 | 23 Dec 20:33:32 UTC<br>23 Dec 12:33:32 PST | 2,044,492 | warp +14,220 s (0.7 Kerbin days) |
| Y1 D94 05:55 | 23 Dec 20:31:03 UTC<br>23 Dec 12:31:03 PST | 2,030,123 | warp +103,737 s (4.8 Kerbin days) |
| Y1 D90 00:27 | 23 Dec 20:18:12 UTC<br>23 Dec 12:18:12 PST | 1,924,050 | warp +11,826 s (0.5 Kerbin days) |
| Y1 D89 02:52 | 23 Dec 20:00:00 UTC<br>23 Dec 12:00:00 PST | 1,911,132 | hour mark |
| Y1 D89 02:14 | 23 Dec 19:30:36 UTC<br>23 Dec 11:30:36 PST | 1,908,889 | warp +14,886 s (0.7 Kerbin days) |
| Y1 D88 03:00 | 23 Dec 19:00:00 UTC<br>23 Dec 11:00:00 PST | 1,890,058 | hour mark |
| Y1 D88 01:33 | 23 Dec 18:06:15 UTC<br>23 Dec 10:06:15 PST | 1,884,823 | warp +9,465 s (0.4 Kerbin days) |
| Y1 D87 04:55 | 23 Dec 18:05:27 UTC<br>23 Dec 10:05:27 PST | 1,875,310 | warp +187,427 s (8.7 Kerbin days) |
| Y1 D79 00:38 | 23 Dec 18:00:42 UTC<br>23 Dec 10:00:42 PST | 1,687,137 | warp +336,289 s (15.6 Kerbin days) |
| Y1 D63 03:13 | 23 Dec 18:00:00 UTC<br>23 Dec 10:00:00 PST | 1,350,806 | hour mark |
| Y1 D63 02:12 | 23 Dec 17:35:48 UTC<br>23 Dec 09:35:48 PST | 1,347,134 | warp +8,852 s (0.4 Kerbin days) |
| Y1 D62 05:33 | 23 Dec 17:33:25 UTC<br>23 Dec 09:33:25 PST | 1,337,630 | warp +191,957 s (8.9 Kerbin days) |
| Y1 D54 00:02 | 23 Dec 17:29:31 UTC<br>23 Dec 09:29:31 PST | 1,144,928 | warp +259,824 s (12.0 Kerbin days) |
| Y1 D41 05:22 | 23 Dec 17:00:00 UTC<br>23 Dec 09:00:00 PST | 883,333 | hour mark |
| Y1 D41 05:13 | 23 Dec 16:53:30 UTC<br>23 Dec 08:53:30 PST | 882,820 | warp +12,288 s (0.6 Kerbin days) |
| Y1 D41 01:38 | 23 Dec 16:51:07 UTC<br>23 Dec 08:51:07 PST | 869,904 | warp +4,870 s (0.2 Kerbin days) |
| Y1 D40 05:00 | 23 Dec 16:39:06 UTC<br>23 Dec 08:39:06 PST | 860,418 | warp +5,437 s (0.3 Kerbin days) |
| Y1 D40 03:28 | 23 Dec 16:38:18 UTC<br>23 Dec 08:38:18 PST | 854,932 | warp +26,849 s (1.2 Kerbin days) |
| Y1 D39 01:26 | 23 Dec 16:15:02 UTC<br>23 Dec 08:15:02 PST | 826,000 | warp +7,641 s (0.4 Kerbin days) |
| Y1 D38 02:47 | 23 Dec 16:01:40 UTC<br>23 Dec 08:01:40 PST | 809,254 | warp +8,858 s (0.4 Kerbin days) |
| Y1 D38 00:18 | 23 Dec 16:00:00 UTC<br>23 Dec 08:00:00 PST | 800,297 | hour mark |
| Y1 D38 00:09 | 23 Dec 15:59:13 UTC<br>23 Dec 07:59:13 PST | 799,745 | warp +192,318 s (8.9 Kerbin days) |
| Y1 D29 00:41 | 23 Dec 15:56:57 UTC<br>23 Dec 07:56:57 PST | 607,292 | warp +318,661 s (14.8 Kerbin days) |
| Y1 D14 01:10 | 23 Dec 15:00:00 UTC<br>23 Dec 07:00:00 PST | 285,054 | hour mark |
| Y1 D14 00:01 | 23 Dec 14:00:00 UTC<br>23 Dec 06:00:00 PST | 280,899 | hour mark |
| Y1 D13 05:00 | 23 Dec 13:00:00 UTC<br>23 Dec 05:00:00 PST | 277,237 | hour mark |
| Y1 D13 04:08 | 23 Dec 12:15:38 UTC<br>23 Dec 04:15:38 PST | 274,137 | warp +8,190 s (0.4 Kerbin days) |
| Y1 D13 01:39 | 23 Dec 12:10:52 UTC<br>23 Dec 04:10:52 PST | 265,156 | warp +143,341 s (6.6 Kerbin days) |
| Y1 D06 03:25 | 23 Dec 12:00:00 UTC<br>23 Dec 04:00:00 PST | 120,300 | hour mark |
| Y1 D06 02:25 | 23 Dec 11:00:00 UTC<br>23 Dec 03:00:00 PST | 116,700 | hour mark |
| Y1 D06 02:18 | 23 Dec 10:53:03 UTC<br>23 Dec 02:53:03 PST | 116,283 | warp +5,533 s (0.3 Kerbin days) |
| Y1 D06 00:45 | 23 Dec 10:52:16 UTC<br>23 Dec 02:52:16 PST | 110,703 | warp +10,352 s (0.5 Kerbin days) |
| Y1 D05 03:51 | 23 Dec 10:50:57 UTC<br>23 Dec 02:50:57 PST | 100,272 | warp +5,727 s (0.3 Kerbin days) |
| Y1 D05 01:17 | 23 Dec 10:05:14 UTC<br>23 Dec 02:05:14 PST | 91,046 | warp +14,660 s (0.7 Kerbin days) |
| Y1 D04 03:12 | 23 Dec 10:04:52 UTC<br>23 Dec 02:04:52 PST | 76,365 | warp +16,981 s (0.8 Kerbin days) |
| Y1 D03 03:26 | 23 Dec 10:00:13 UTC<br>23 Dec 02:00:13 PST | 55,561 | warp +27,620 s (1.3 Kerbin days) |
| Y1 D02 01:45 | 23 Dec 10:00:00 UTC<br>23 Dec 02:00:00 PST | 27,928 | hour mark |
| Y1 D02 00:11 | 23 Dec 09:00:00 UTC<br>23 Dec 01:00:00 PST | 22,261 | hour mark |
| Y1 D01 05:06 | 23 Dec 08:00:00 UTC<br>23 Dec 00:00:00 PST | 18,385 | hour mark |
| Y1 D01 04:06 | 23 Dec 07:00:00 UTC<br>22 Dec 23:00:00 PST | 14,785 | hour mark |
| Y1 D01 03:06 | 23 Dec 06:00:00 UTC<br>22 Dec 22:00:00 PST | 11,185 | hour mark |
| Y1 D01 02:06 | 23 Dec 05:00:00 UTC<br>22 Dec 21:00:00 PST | 7,585 | hour mark |
| Y1 D01 01:06 | 23 Dec 04:00:00 UTC<br>22 Dec 20:00:00 PST | 3,985 | hour mark |
| Y1 D01 00:06 | 23 Dec 03:00:00 UTC<br>22 Dec 19:00:00 PST | 385 | hour mark |
| Y1 D01 00:00 | 23 Dec 02:53:35 UTC<br>22 Dec 18:53:35 PST | 0 | Server start |
