---
title: Getting Started
order: 110
description: Install the plugin, give players a way in, set the lobby spawn and run the first event.
icon: rocket
---

The plugin makes its event world by itself. From you it needs a license key, a lobby spawn and a way for players
to get in.

## The first hour

1. **Install.** Put the jar in `plugins/`, start once, paste the license key into `config.yml`, start again.
   See [Installation](installation.md).
2. **Set the lobby spawn.** Stand where players should land after the event and run `/dragon setlobbyspawn`.
3. **Give players a way in.** A WorldGuard region at spawn, end portals, or `/dragon join`. A fresh install
   without WorldGuard has no way in until you choose one. See
   [How players get in](setup.md#3-how-players-get-in).
4. **Check the timezone.** The schedule uses `GMT+3` until you change `auto-start.timezone`.
5. **Run a test.** `/dragon start`, join, look around, `/dragon stop`.
6. **Try the attacks.** `/dragon start event-normal`, join, and watch the dragon. Stop it when you have seen
   enough.

## The pages

| Page | Covers |
|---|---|
| [Installation](installation.md) | Requirements, optional plugins, the first start, the files |
| [Setting up the event](setup.md) | Lobby spawn, where players arrive, the entrance, a test run, the schedule |
| [A custom event world](custom-world.md) | Fighting in your own End map, step by step |
| [Concepts](concepts.md) | Events, lives, how an event ends, damage and statistics |
| [Upgrading to 3.0.0](upgrading.md) | What the first start of 3.0.0 changes, and what you must check |
