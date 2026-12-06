# deckfighter-prototype

> [!IMPORTANT]
> **Development Update — December 2026**
>
> This repository contains the original public Godot prototype of DeckFighter and is retained for historical and portfolio purposes. Active development has since transitioned to a private Unreal Engine 5 project at Decedream Studio LLC.
>
> The current iteration significantly expands the original gameplay and combat systems, character animation, enemy AI, visual effects, audio integration, localization, and automated testing infrastructure.
>
> The current project is being developed as a commercial game, and its source code and production assets are not publicly available. The documentation below describes the legacy Godot prototype, not the current architecture or scope of DeckFighter.

A tactical fighting-game / deckbuilder hybrid prototype built in Godot.

**Core idea:** combine fighting-game frame logic with tactical decision making, spacing, stance pressure, interrupts, trades, combo routing, and readable cinematic combat timing.

---

## Overview

`deckfighter-prototype` explores a combat system where players think like fighting-game players while interacting through a tactical/action hybrid structure.

The project currently focuses on:

- Frame advantage and disadvantage
- Startup / active / recovery timing
- Tactical queueing
- Spacing and whiff punishment
- Stance damage and stance break states
- Combo follow-up routing
- Enemy AI decision profiles
- Procedural stick-rig combat visualization
- Future bullet-time reaction windows

The long-term direction is:

```text
real-time tactical fighting combat with bullet-time reaction windows
```

rather than strict turn-based combat.

---

## Current Prototype Features

### Combat Systems

- Frame advantage / disadvantage system
- Persistent initiative carryover
- Startup / active / recovery timing
- Effective startup calculation
- Interrupt system
- Trade system
- Spacing and whiff punish logic
- Hit levels:
  - `HIGH`
  - `MID`
  - `LOW`
  - `OVERHEAD`
- Queue-based tactical action system
- Follow-up combo routing
- Repeat move decay
- Punish window logic

### Stance System

- Stance damage
- Stance break states
- Protected recovery after break
- Break stun states
- Recovery timers

### Enemy AI

- Enemy tiers:
  - `NORMAL`
  - `ELITE`
  - `BOSS`
- Punish evaluation
- Spacing-aware decision making
- Pressure / mash / block states
- AI scoring system
- AI debug output

### Animation / Visualization

- Procedural stick-rig placeholder fighters
- Startup / active / recovery visualization
- Hitbox visibility during active frames
- Compact intent markers
- Action phase visualization

### Debug / UI

- Combat log
- Frame/timing debug panels
- Enemy AI debug panels
- Toggleable debug views
- Expanded combat HUD

---

## Combat Direction

The project is moving toward:

- Readable reaction-based combat
- Cinematic slow-motion pressure windows
- Fighting-game style momentum
- Tactical decision making under pressure
- Visual telegraph readability

A key design goal is to avoid exposing raw frame numbers during normal play. Instead, the game should communicate danger and timing through animation, impact bars, telegraphs, hitstop, and visual pressure.

---

## Controls

Current prototype controls may change during development.

| Category | Input | Action |
| :--- | :--- | :--- |
| Movement | `A` / `D` | Move or queue step actions during tactical combat |
| Movement | `W` | Jump / neutral jump / jump-in movement |
| Movement | `W` + `A` / `D` | Back jump / forward jump |
| Defense | `L` | Block |
| Defense | `S` + `L` | Low block |
| Defense | `W` during reaction | Jump evade LOW attacks if airborne before impact |
| Combat | Mouse | Select cards / queue actions |
| Combat | `1`-`4` | Queue, play, or challenge with hand cards |
| Combat | `E` | Execute queued tactical actions / end turn |
| Combat | `Backspace` | Remove last queued action |
| Combat | `C` | Clear action queue |
| Debug | `F1`-`F4` | Toggle debug panels |
| Debug | `F5` | Export combat log JSONL |

F5 exports structured combat traces to `user://combat_logs/`. On Windows, Godot usually maps this to `%APPDATA%\Godot\app_userdata\deckfighter-prototype\combat_logs`.

---

## Planned Features

### Combat Expansion

- Bullet-time focus windows
- Real-time slow-motion combat flow
- Better hitstop and impact feedback
- Advanced spacing interactions
- Air combat expansion
- Grapples / throws
- Armor / parry systems
- Counter-hit system
- Guard crush / pressure states

### Animation

- Full animation timeline system
- Bone/socket-driven combat rig
- Root motion support
- Better attack telegraphs
- Procedural animation blending
- Character skin layering

### Enemy Expansion

- Boss phases
- Unique boss mechanics
- Scripted enemy sequences
- Advanced pressure AI
- Archetype-based enemy behavior

### Modding Support

Planned long-term support for:

- Custom characters
- Custom cards
- Custom enemy AI profiles
- Custom movesets
- External combat data
- Animation overrides

### Game Modes

- Training mode
- Replay viewer
- Combat sandbox
- Roguelike progression structure
- Boss encounters
- Challenge fights

### UX / Accessibility

- Better onboarding/tutorial system
- Combat glossary
- Optional frame data display
- Timeline visualization
- Hitbox viewer
- Controller support

---

## Project Structure

```text
scenes/
scripts/
  animation/
  combat/
  enemy/
  ui/
docs/
```

Combat systems are being refactored toward modular architecture for:

- Maintainability
- Extensibility
- Mod support
- Future character expansion

---

## Architecture

See:

```text
docs/combat_architecture.md
```

for the current combat system direction and planned modular structure.

---

## Engine

- Godot 4.x

---

## Legacy Prototype Status

At the time of the transition to Unreal Engine 5, this Godot version was an experimental prototype / vertical slice.

Art, polish, progression systems, final balance, onboarding, and final presentation were still placeholder / WIP. Active development now takes place in the private Unreal Engine 5 project.

---

## License

TBD
