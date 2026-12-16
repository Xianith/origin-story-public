<div align="center">

<img src=".github/assets/icon.png" alt="Origin Story" width="96">

# Origin Story

**Open the book. Fall into the world.** A multiplayer action RPG that runs in your browser. Nothing to install.

[![Status](https://img.shields.io/badge/status-archived-8b949e?style=flat-square)](#current-iteration) [![Stage](https://img.shields.io/badge/stage-pre--alpha-8a5cf6?style=flat-square)](#current-iteration) [![Platform](https://img.shields.io/badge/platform-browser%20%7C%20mobile-2ea44f?style=flat-square)](#what-it-is) [![Login](https://img.shields.io/badge/login-Discord-5865F2?style=flat-square&logo=discord&logoColor=white)](#built-with)
<br>
[![Open issues](https://img.shields.io/github/issues/Xianith/origin-story?style=flat-square&label=open%20issues)](../../issues) [![Closed issues](https://img.shields.io/github/issues-closed/Xianith/origin-story?style=flat-square&label=resolved)](../../issues?q=is%3Aissue+is%3Aclosed)

[os.xianith.com](https://os.xianith.com/) · [Report a bug](../../issues/new) · [Known issues](../../issues)

</div>

> [!NOTE]
> **Origin Story is archived for now**, so os.xianith.com shows a placeholder instead of the game. The source code lives in a private repository; this repository holds the overview and the public issue tracker.

## What it is

<img src=".github/assets/title-screen.jpg" alt="Origin Story title screen" width="100%">

You wake up in the **Eternal Library**, a cathedral of living books where every volume holds a realm. Pick a **Warrior**, **Mage** or **Ranger**, cast yourself into a procedurally generated realm, and fight, harvest and loot your way to its boss before the realm crumbles away beneath you.

- ⚔️ **Fast action combat:** telegraphed enemy attacks, elite affixes, boss fights, and a talent tree for each class
- 🌍 **Procedural realms:** new terrain, dungeons, groves and ruins every run, with tiers that scale up as you go, plus realm quests and objectives
- 🏠 **Your own haven:** build it, store your loot, and craft gear through forging and brewing minigames
- 🐎 **Tame and ride horses**, chop trees, mine rocks, and work your way up the gear tiers
- 👥 **Play together:** real-time multiplayer, parties, guilds, and solo or group queues into the Untethered realms
- 📖 **A guided start:** an intro book, a fall from the sky into the world, and a tutorial with a mentor
- 📱 **Plays on desktop and phones**, with a full-screen landscape mode on phones

## Current iteration

| | |
| --- | --- |
| **Stage** | Pre-alpha, archived on 1 December 2026 |
| **Code** | About 1,100 commits in the private repository |
| **Play** | Not playable while archived |

**How it got here:**

- **February 2026:** started as a browser MMO prototype, with a database-driven combat system, GLTF models and an in-browser model editor.
- **March 2026:** spawn island, death and stat resets, and a long list of fixes from player issues.
- **September 2026:** the intro book, the fall-from-the-sky start and the rebuilt tutorial.
- **October and November 2026:** the biggest push: realms, realm quests and collapse, the haven and its crafting stations, parties and guilds, and a phone pass.
- **December 2026:** archived, with a full snapshot kept so it can come back.

## Built with

- **Languages:** JavaScript, PHP, Python, CSS, Shell, HTML
- **Game client:** [three.js](https://threejs.org/) for 3D rendering, animation and physics in the browser
- **Multiplayer:** Node.js and WebSockets for real-time play and server-side enemy AI
- **Back end:** PHP 8 and MySQL for accounts, inventory, quests and the game database
- **Art:** [Blender](https://www.blender.org/) driven by Python scripts that build the characters, armor, creatures and world props
- **Login and community:** [Discord](https://discord.com/)
- **Hosting:** nginx
- **Built with:** [Claude Code](https://claude.com/claude-code), one developer and an AI pair-programmer

## Found a bug? Have an idea?

[Open an issue here](../../issues/new). While the game is archived, new issues are kept for when it returns.

---

<sub>Some 3D models are from outside artists under Creative Commons licenses; they are credited in the game's credits file.</sub>
