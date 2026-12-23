---
layout: page
title: "Career 1: settings"
permalink: /careers/01/settings/
---

The settings Career 1 runs with since its server started on 23 December 2026, on the r4 release of the two software forks: the LunaMultiplayer (LMP) fork and the KSP AI Bridge fork.

Three programs have settings, and the "Whose" column says which one each belongs to:

- **KSP**: one of the Kerbal Space Program difficulty options, the ones on the "Difficulty Options" screen. In multiplayer the server holds them and gives them to every client that joins.
- **LMP**: a setting of LunaMultiplayer's server, as in the original project.
- **LMP fork**: a server setting added by the LunaMultiplayer fork this career runs on (release 0.30.0r4).
- **Bridge**: a setting of the KSP AI Bridge, kept in each player's own installation.

The server's settings live in its `Config` folder, one file per group; the names below are the names in those files. Anything not listed is at its default. Funds are written in K$ (K$ is the Kerbal dollar; funds appear with a √ sign on the mission displays.)

## The career

| Setting | Value | Whose | What it means |
| --- | --- | --- | --- |
| GameMode | Career | KSP | funds, science, reputation, contracts, buildings to upgrade |
| GameDifficulty | Normal | KSP | the stock Normal preset, with the changes marked below |
| Cheats | false | LMP | no cheat menu for anyone |
| MaxPlayers | 20 | LMP | |
| AllowSpectators | true | LMP fork | a player can watch another's flight |
| ModControl | on, stock and expansion parts only | LMP | every client must have the same parts; a craft with a part not on the list is refused |
| MaxVesselParts | 200 | LMP | the most parts a craft may have at launch; bigger craft are built by docking |
| SafetyBubbleDistance | 100 | LMP | meters around the launch sites where craft of different players do not touch |
| AutoDekessler | every 0.5 hours | LMP | debris is cleaned up on a timer |
| DekesslerMode | SurfaceOnly | LMP fork | only debris on the surface is cleaned up; debris in orbit stays |
| MaxDebris, DebrisNearKm | 200, 25 | LMP fork | a cap on debris pieces, and no clean-up near a craft in use |
| NumberOfAsteroids, NumberOfComets | 5, 5 | LMP | |
| TerrainQuality | High | LMP | every client must use the same terrain detail |

## Money and research

| Setting | Value | Whose | What it means |
| --- | --- | --- | --- |
| StartingFunds, StartingScience, StartingReputation | 25000, 0, 0 (K$25,000, 0 science, 0 reputation) | KSP | stock Normal |
| Funds, science and reputation gain and loss multipliers | all 1 | KSP | stock Normal: nothing is made easier or harder |
| BypassEntryPurchaseAfterResearch | true | KSP | a researched part needs no second purchase: in stock career a part must also be bought with funds after its tech node is researched; with this on, researching the node is enough. Only that one-time unlock fee is skipped: every craft still pays the normal price of its parts each time it rolls out to the pad |
| PartUpgrades | true | KSP | |
| IndestructibleFacilities | false | KSP | buildings can be damaged |

## Crew

Career 1 is a go-forward career: no reverts, no reloading an earlier save (multiplayer has none), and no respawn. A mistake stays in the career, and the next flight is planned with it.

| Setting | Value | Whose | What it means |
| --- | --- | --- | --- |
| CrewRespawnSeconds | **-1** | LMP fork | **no respawn: a lost kerbal is dead and never comes back.** The server decides this for every client (stock Normal brings a lost kerbal back after two hours) |
| MissingCrewsRespawn | **false** | KSP | the program's own switch for the same rule, set to match |
| AutoHireCrews | false | KSP | astronauts are hired on purpose and paid for |
| KerbalExp, ImmediateLevelUp | true, false | KSP | astronauts gain experience, and level up when they come home |
| GKerbalLimits | **true** | KSP | kerbals pass out under too much G (off in stock Normal) |
| GPartLimits | **true** | KSP | parts break under too much G (off in stock Normal) |
| PressurePartLimits | false | KSP | |

## Flight

| Setting | Value | Whose | What it means |
| --- | --- | --- | --- |
| CanRevert | **false** | KSP | **no reverts: a flight is not taken back to the launch or the hangar.** What happens, happened. (On in stock Normal.) In release 0.30.0r4 a client on a server in Subspace warp mode still offers the revert, whatever this setting says: a bug found while preparing this career, to be fixed in the next release. Until then the players keep this rule themselves, and a revert found in a log is reported as a broken rule |
| CommNetwork | true | KSP | a probe needs a link home |
| RequireSignalForControl | false | KSP | without a link a probe keeps limited control |
| ExtraGroundstations | true | KSP | |
| ReentryHeatScale | 1 | KSP | full re-entry heating |
| ResourceAbundance | 1 | KSP | |
| AllowStockVessels | false | KSP | only craft the players build |

## Time and warp

| Setting | Value | Whose | What it means |
| --- | --- | --- | --- |
| WarpMode | Subspace | LMP | each player can warp ahead; the others catch up by syncing forward. Time never goes back |
| MasterPlayerName | Master | LMP fork | a helper client that stays joined around the clock: it holds the contract list steady and watches crewed craft nobody is flying |
| RefuseJoinWithoutMaster | true | LMP fork | players can join only while that client is there |
| ForceSyncRepeatSeconds | 60 | LMP fork | a player left behind is brought forward at the next safe moment |
| WarpCheckpointMinutes, WarpCheckpointGameDays | 60, 20 | LMP fork | a long warp pauses at checkpoints so the other player can act |
| MinimumWarpProtocol | 41 | LMP fork | a client must know the fork's warp turns to join |

The server's clock runs in real time between warps: one Kerbin second for each real second, whether or not anyone is playing. See the [timeline]({{ '/careers/01/timeline/' | relative_url }}).

## Craft sharing, screenshots, network

| Setting | Value | Whose |
| --- | --- | --- |
| MaxCraftsPerUser, MaxCraftFolders | 10, 50 | LMP |
| MaxScreenshotWidth x Height, MaxScreenshotsPerUser | 1920 x 1080, 30 | LMP |
| VesselUpdatesMsInterval, SecondaryVesselUpdatesMsInterval | 50, 150 | LMP |
| HearbeatMsInterval, ConnectionMsTimeout | 1000, 30000 | LMP |
| BackupIntervalMs | 30000 (the universe is saved every 30 seconds) | LMP |

## In each player's installation: the KSP AI Bridge

| Setting | Value | Whose | What it means |
| --- | --- | --- | --- |
| Realtime AI | real time | Bridge | on a multiplayer server the simulation cannot be held while the AI thinks, so it always runs in real time; the autopilot programs fly the craft between the AI's commands |
| Pre-flight checks | on | Bridge | before a build or a launch the bridge checks the craft against the server's part list and its limit of parts per craft, and stops a craft the server would refuse |
| Player controls | available | Bridge | the panel's "Pause AI" and "Take controls" stay available to a person at the keyboard |

More on the bridge's own settings: [Realtime AI and AI Freeze](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Realtime-AI-and-AI-Freeze). How to set up a server of your own: [Installing this fork](https://github.com/mrchriswanderson/LunaMultiplayer/wiki/Installing-this-fork).
