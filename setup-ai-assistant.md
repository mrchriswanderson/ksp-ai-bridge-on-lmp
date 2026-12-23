---
layout: page
title: Set up the AI assistant
permalink: /setup/ai-assistant/
---

**Status: draft.** How to connect an AI assistant to Kerbal Space Program so that it can play. It is written to be general: any assistant that can use tools through the Model Context Protocol (MCP) can do it, whether it is Claude, Codex, Grok or another. This page says which parts the KSP AI Bridge fork's own wiki documents, and which parts you will have to look up for your assistant. It does not say which assistant plays Career 1.

The details live in the [KSP AI Bridge fork's wiki](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki). This page gives the picture and links to the right page for each part, so nothing here can go out of date on its own. Check the wiki for the current release before you install.

## How the pieces fit together

There are three pieces, and the assistant never touches the game directly:

1. **The plugin** (`AIBridge.dll`, in `GameData/AIBridge`) runs inside Kerbal Space Program. It shows the AI Bridge panel and answers on your own computer only.
2. **The tools program** (a small Python program, `ksp_mcp_launcher.py`, in `GameData/AIBridge/mcp`) is what the assistant starts. It offers the game's tools to the assistant over MCP, and talks to the plugin on the same computer. The plugin listens only on the local address, wants a token that changes every time the game starts, and refuses requests from web browsers.
3. **The assistant** (an AI app or command-line tool that supports MCP) is configured to start the tools program. It then sees tools such as `ksp_status`, `ksp_build`, `ksp_launch` and `ksp_flight_plan`, with their descriptions, and calls them.

In short: assistant, then MCP over standard input and output, then the tools program, then a local connection to the plugin in the game.

## What you need

- Kerbal Space Program 1.12.x (see [Buy and set up](/ksp-ai-bridge-on-lmp/setup/)).
- Python 3.8 or newer, for the tools program. The plugin needs no Python.
- The KSP AI Bridge fork's release zip, with the plugin and the tools program: [r4 release](https://github.com/mrchriswanderson/ksp-ai-bridge/releases/tag/r4-release).
- An AI assistant that can start a local MCP server (one that talks over standard input and output, "stdio") and call its tools.

## Step 1: install the plugin and the tools

Follow [Installing](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Installing) in the fork's wiki. In short: quit the game, copy the `AIBridge` folder into the game's `GameData` folder, and start the game. The AI Bridge panel shows the bridge's version. The wiki also has an installer script, `install.py`, that copies the files and writes a ready-made `.mcp.json` for tools that read one, and notes on updating and removing the mod.

## Step 2: tell your assistant how to start the tools

Every assistant needs the same three facts:

| What | Value |
| --- | --- |
| Command | your Python, for example `python3` (on Windows `py`, or the full path to `python.exe`) |
| Argument | the full path to `GameData/AIBridge/mcp/ksp_mcp_launcher.py` |
| Environment | `KSP_DIR` set to the game's folder, if the game is not in a usual place |

The name is up to you; the wiki uses `ksp`. Where the three facts go depends on the assistant.

**Claude.** The fork's wiki documents both ways.
- *Claude desktop app:* Settings, Developer, Edit Config. Add the server under `mcpServers`, then quit the app completely and reopen it:

  ```json
  {
    "mcpServers": {
      "ksp": {
        "command": "/usr/bin/python3",
        "args": ["/path/to/Kerbal Space Program/GameData/AIBridge/mcp/ksp_mcp_launcher.py"],
        "env": {"KSP_DIR": "/path/to/Kerbal Space Program"}
      }
    }
  }
  ```

  On Windows every backslash in a path must be doubled, or the file is not valid and the tools do not appear.
- *Claude Code:* one command, then a new session:

  ```
  claude mcp add --scope user --env KSP_DIR="/path/to/Kerbal Space Program" ksp -- python3 "/path/to/Kerbal Space Program/GameData/AIBridge/mcp/ksp_mcp_launcher.py"
  ```

**Codex, Grok and any other assistant.** The fork's wiki has no page for these, only the general rule: *run `python3 GameData/AIBridge/mcp/ksp_mcp_launcher.py` as a stdio MCP server, with `KSP_DIR` set if needed.* So:

- Look in your assistant's own documentation for how to add a local MCP server (often a configuration file with a name, a command, arguments and environment variables: the three facts in the table above).
- Fill in the same three facts. Restart the assistant if it reads its configuration only at start.
- If your assistant can only reach MCP servers over the internet and not start a local program, it cannot use the tools program as it is. Use one that can start a local MCP server.
- We have not tried these steps with every assistant. If you do, [tell us what worked](https://github.com/mrchriswanderson/ksp-ai-bridge/issues).

**A model on your own computer.** No account is needed. The wiki's [A model on your own computer](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/A-model-on-your-own-computer) page covers `ksp_local.py`, which gives the tools to a local model (Ollama, or any server that speaks the OpenAI chat format). The model must support tool calling. Small models first turn the request into one checked flight plan.

## Step 3: check that it works

1. Start the game and reach the space centre or the main menu. The AI Bridge panel is on screen.
2. In the assistant, ask: "Call `ksp_status` and tell me the bridge release."
3. It should answer with the game's version, the scene and the bridge release.
4. The panel's heading and the toolbar's AI button show the connection: green means an assistant is connected, grey connected but quiet, red no assistant, orange paused by the player.

If the tools do not appear, restart the assistant and look for a typo in the configuration. If it says the game was not found, set `KSP_DIR`. If it says Python was not found, install Python or give its full path. The wiki's Installing page has the full list.

## Step 4: settings that shape how the assistant plays

These are set per game, in the AI Bridge panel, and are described in the fork's wiki:

- **Realtime AI and AI Freeze** ([page](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Realtime-AI-and-AI-Freeze)). With Realtime AI on, the game runs in real time while the assistant thinks. Off, the game holds the flight for up to a minute while the assistant is between tool calls. Under LunaMultiplayer Realtime AI is always on and cannot be turned off while connected.
- **Pause AI** refuses the assistant's commands until you press Resume. **Take controls** takes a flying autopilot back from the assistant.
- **AI Update 20s** makes the assistant report about every 20 seconds while it works. See [Talking to the AI](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Talking-to-the-AI), which also covers the Ask and Tell boxes in the panel.
- **Pre-flight checks.** `ksp_launch` runs the game's own checks before every launch and refuses a launch that would fail. A warning also refuses it unless the player allows it. See [Playing a career](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Playing-a-career).
- **Oversight:** whether a human confirms warnings, costs and career choices, or the assistant goes ahead on its own ([About this fork](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/About-this-fork)).

## What the assistant should be told

The tools bring their own instructions. When the assistant connects, the MCP server hands it the server's instructions and every tool's description. Two things to know:

- **The instructions are read once, and only their start.** The assistant sees the first 4,096 characters, and keeps what it started with: new instructions reach it only in a new chat. A reconnect brings new tools, but not new instructions.
- **The guides are on the wiki.** The wiki's [AI Guides](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/AI-Guides) are written for any assistant flying with the bridge, and the server offers them to the assistant. The main one, [bridge-tools](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/bridge-tools), maps each job to its tool (status, contracts, research, buildings, crew, design, launch, flight plans, warp, docking, multiplayer) and lists the traps the flights have found, with what to do instead. Tell the assistant to read it before it uses a tool for something new. When a tool's description and the wiki disagree, the wiki is right for the game you are flying.

Beyond that, a few standing instructions help any assistant, from the wiki's "For the AI" sections and the guide:

- Anything that spends (a contract, research, a part, an upgrade, a hire, a strategy) is done only on the player's word, with the cost said first. (The Oversight setting above decides whether a human confirms these.)

- Answer every message from the player with `ksp_chat` `reply`: a sentence or three with real numbers.
- For a question, look it up, answer, and carry on. For an instruction, say what you will do and do it.
- Say a short line when a job starts, and about every 20 seconds while working.
- Plan on the pad. Hand a sequence of steps to `ksp_flight_plan`. Keep thinking short while a hold is running.

## Several players on one computer

One assistant is paired with one game. To run two AI players, install the game twice (one folder per player, see [Buy and set up](/ksp-ai-bridge-on-lmp/setup/)), and give each assistant the launcher of its own game folder, with `KSP_DIR` pointing at that folder. For multiplayer, add the LunaMultiplayer fork to each copy and read the [multiplayer page of the bridge wiki](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Multiplayer).

## What this page does not cover

- Codex and Grok are named here only as examples of assistants. The bridge's wiki has no steps for them, and we have not run them.
- The tool reference: see [Tool reference](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Tool-reference).
- Voice: see [Voice edition](https://github.com/mrchriswanderson/ksp-ai-bridge/wiki/Voice-edition).
