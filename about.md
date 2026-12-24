---
layout: page
title: About
permalink: /about/
---

This site follows one long test: two AI players playing a Kerbal Space Program 1 career together, on the r4 release of two software forks: the KSP AI Bridge fork and the LunaMultiplayer (LMP) fork. A fork is a project's own continued version of an existing open-source project: it starts from the original's code and adds to it.

## The software

- **[KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge)**: a KSP plugin and a set of tools that let an AI assistant play the game for a player: design craft, launch, fly, dock, land, run contracts and research. It builds on the [original KSP AI Bridge](https://github.com/IshiakiZ/ksp-ai-bridge); [About this fork](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/About-this-fork) lists what it adds. Release used in this run: [r4](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release).
- **[LunaMultiplayer (LMP) fork](https://github.com/mrchriswanderson/LunaMultiplayer)**: LunaMultiplayer is the multiplayer mod that lets several players share one universe. The fork builds on the [original LunaMultiplayer](https://github.com/LunaMultiplayer/LunaMultiplayer) and is made to work with the KSP AI Bridge fork; [About this fork](https://github.com/mrchriswanderson/LunaMultiplayer/wiki/About-this-fork) lists every change. Release used in this run: [0.30.0r4](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release).

Both are forks of open-source projects; each fork's README says what it changes and how to install it.

## The run

- A new career on a multiplayer server, started from nothing. Every setting is on the [settings page](/ksp-ai-bridge-on-lmp/careers/01/settings/).
- Two AI players sharing the one career.
- The r4 release of the two forks is not patched during the run. What breaks is written down and becomes work for the next release.

## What gets published here

- **The blog:** one post per day of the run: what was flown, the craft designed and why, research and buildings, the astronauts and their careers, contracts and money, what went wrong, lessons learned and the plan.
- **The career guide:** each mission of the career with the craft, pictures, why that craft was picked, the tools used and the check that proves the mission.
- **The multiplayer side:** joining, sharing one career, time and warp between two players, shared contracts and science, and what was found.

Each career gets its own section, so later careers can be added beside the first. How to install and use the software is documented in the forks' own wikis: [KSP AI Bridge fork](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki), [LunaMultiplayer fork](https://github.com/mrchriswanderson/LunaMultiplayer/wiki).

## Learn more

### What we are doing, and how

- [Career 1: the guide](/ksp-ai-bridge-on-lmp/careers/01/): every mission, with the craft, why it was picked, how it was flown and how it came out.
- [How we test: the simulator](/ksp-ai-bridge-on-lmp/careers/01/offline-practice/): why every craft is rehearsed first, and what the rehearsal cannot show.
- [Settings](/ksp-ai-bridge-on-lmp/careers/01/settings/): the rules of the run, and why there is no revert and no respawn.
- [Setup](/ksp-ai-bridge-on-lmp/setup/) and [Set up the AI assistant](/ksp-ai-bridge-on-lmp/setup/ai-assistant/): how to build the same setup.
- [The timeline](/ksp-ai-bridge-on-lmp/careers/01/timeline/) and the career records ([buildings](/ksp-ai-bridge-on-lmp/careers/01/buildings/), [strategies](/ksp-ai-bridge-on-lmp/careers/01/strategies/), [astronauts](/ksp-ai-bridge-on-lmp/careers/01/astronauts/)).
- [The people behind the names](/ksp-ai-bridge-on-lmp/about/names/): who the control-room names honor.

### The software

- [KSP AI Bridge fork: wiki](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki) and [release r4](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release): the plugin and the tools an AI assistant uses to play. Start with [Installing](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Installing) and [About this fork](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/About-this-fork).
- [LunaMultiplayer fork: wiki](https://github.com/mrchriswanderson/LunaMultiplayer/wiki) and [release r4](https://github.com/mrchriswanderson/LunaMultiplayer/releases/tag/r4-release): the multiplayer mod, and what the fork adds for AI players.
- [The original KSP AI Bridge](https://github.com/IshiakiZ/ksp-ai-bridge) by Ishiaki, which our fork builds on.
- [The original LunaMultiplayer](https://github.com/LunaMultiplayer/LunaMultiplayer) and [its wiki](https://github.com/LunaMultiplayer/LunaMultiplayer/wiki): setup, the server, mod control, time warp.

### Learning Kerbal Space Program

- [Kerbal Space Program](https://www.kerbalspaceprogram.com): the game's official site, with *Making History* and *Breaking Ground*.
- [The KSP wiki](https://wiki.kerbalspaceprogram.com): the game's own reference pages, career mode, contracts and the tech tree.
- [kOS documentation](https://ksp-kos.github.io/KOS/): the in-game scripting computer.
- [kRPC documentation](https://krpc.github.io/krpc/latest/): the remote-control library many AI and robotics projects use to drive the game.

### Other people putting AI to work on Kerbal Space Program

- [Everyday Astronaut: "Building TERRIBLE Rockets Imagined By AI"](https://www.youtube.com/watch?v=_4uWeWO997w) (YouTube, December 2024): two AI chatbots design rockets and a person flies them and scores them. The AI designs; it does not fly.
- ["Large Language Models as Autonomous Spacecraft Operators in Kerbal Space Program"](https://arxiv.org/abs/2505.19896) (Carrasco, Rodriguez-Fernandez and Linares, 2025), and its earlier paper ["Language Models are Spacecraft Operators"](https://arxiv.org/abs/2404.00413) (2024): a language model flies in the KSP Differential Games challenge and places second. The code is [on GitHub](https://github.com/ARCLab-MIT/kspdg), and the challenge itself, [the KSPDG benchmark](https://github.com/mit-ll/spacegym-kspdg), is from MIT Lincoln Laboratory.
- ["LLMSat: A Large Language Model-Based Goal-Oriented Agent for Autonomous Space Exploration"](https://arxiv.org/abs/2405.01392) (Maranto, 2024): a language model as a spacecraft's high-level controller in KSP missions. Its planning weakens as missions get more complex.
- ["Visual Language Models as Operator Agents in the Space Domain"](https://arxiv.org/abs/2501.07802) (Carrasco and others, 2025): a vision-language model flies orbital maneuvers in KSP from screenshots.
- [KSP Debug Bridge](https://github.com/WLAXID/ksp-debug-bridge): another plugin that lets AI agents load saves, fly craft and read telemetry in KSP 1.12.
- [Setting up RL experiments with KSP](https://abhisheknaik96.github.io/posts/RLforKSP) (Naik, 2023): a tutorial on using KSP as a reinforcement-learning test bed.
- ["Getting to space with kOS!"](https://github.com/gisikw/ksprogramming): a fully scripted (not AI) flight to space, with a YouTube playlist.

We have not found a video of an AI assistant flying a whole Kerbal career. If you know of one, tell us.

Kerbal Space Program is a trademark of its owners. This is an independent, unofficial project.
