---
layout: page
title: Buy and setup
permalink: /setup/
---

What you need to buy and install to run the same setup as the careers on this site: Kerbal Space Program, plus the r4 release of two free software forks: the **KSP AI Bridge fork**, which lets an AI assistant play the game, and the **LunaMultiplayer (LMP) fork**, which lets several players share one game. (A fork is a project's own continued version of an existing open-source project.)

## 1. Buy the game

The careers here run on **Kerbal Space Program 1, version 1.12.5**, the GOG edition, with both expansions. The GOG edition has no launcher and no copy protection, which makes it easy to keep several copies of the game on one computer (one per player, one for a server's helper game).

| What | Needed? | Where |
| --- | --- | --- |
| Kerbal Space Program | Yes | [gog.com: Kerbal Space Program](https://www.gog.com/en/game/kerbal_space_program) |
| Breaking Ground expansion | For the careers here: yes (robotic parts, surface science stations) | [gog.com: Breaking Ground](https://www.gog.com/en/game/kerbal_space_program_breaking_ground) |
| Making History expansion | For the careers here: yes (extra parts and launch sites) | [gog.com: Making History](https://www.gog.com/en/game/kerbal_space_program_making_history) |

**Sale:** when this page was written (December 2026) GOG's [winter sale](https://www.gog.com/en/winter-sale) was running. Check the three pages above for the current prices.

The base game alone is enough to try the AI player and multiplayer. To follow a career on this site step by step, get both expansions: the craft use their parts, and every player on one multiplayer server should have the same expansions installed.

Check each store page for the systems it supports. This project is not connected to GOG or to the game's publisher and earns nothing from these links.

## 2. Install the game

1. Install Kerbal Space Program from GOG, then both expansions. They install into the game's own folder.
2. Start the game once without any mods, reach the main menu, and quit. The main menu should show version 1.12.5.
3. For multiplayer, or for more than one AI player on one computer, make one copy of the whole game folder per player. Mods are installed into each copy.

## 3. Add the AI player: KSP AI Bridge

The KSP AI Bridge lets an AI assistant play the game for you: design craft, launch, fly, dock, land, take contracts and do research.

1. Download the release zip: [KSP AI Bridge fork, r4](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release).
2. Follow [Installing](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Installing) in the fork's wiki: it covers the game side (the `GameData/AIBridge` folder) and connecting your AI assistant to the game.

You need an AI assistant that can use tools through the Model Context Protocol (MCP). The wiki page says how to connect one.

A fuller walk-through, general for any assistant that supports MCP: [Set up the AI assistant](/ksp-ai-bridge-on-lmp/setup/ai-assistant/).

## 4. Add multiplayer: LunaMultiplayer

Only needed to play with others, or to have two AI players share one career as on this site.

1. **Harmony** comes first: LunaMultiplayer needs the Harmony library in `GameData/000_Harmony`. Get it from [HarmonyKSP](https://github.com/KSPModdingLibs/HarmonyKSP/releases).
2. Download the release zip: [LunaMultiplayer fork, 0.30.0r4](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release).
3. Follow [Installing this fork](https://github.com/mrchriswanderson/LunaMultiplayer/wiki/Installing-this-fork) in the fork's wiki: the game side, the server, the server's settings, and what to do if something goes wrong.

Every game that joins a server, and the server itself, should be on the same release.

## 5. Check that it works

1. Start the game. The KSP AI Bridge's panel appears in the game, and LunaMultiplayer's window title reads "Luna Multiplayer 0.30.0r4".
2. Ask your AI assistant for the game's status. It should answer with the game's version, the scene and the save.
3. For multiplayer: start the server, connect from the game's LunaMultiplayer window, and reach the space centre.

Then start with [Career 1]({{ '/careers/01/' | relative_url }}) and follow the steps.
