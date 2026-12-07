# Cold Vanguard: Azura architecture

[Back to the README](README.en.md) · [Versão em português](ARCHITECTURE.md)

This document describes how the game is organized, without showing code (the source code is private).

<img src="docs/assets/architecture.en.svg" alt="Diagram: input, simulation, state and renderer in sequence, with menu and meta, data, tests and platform as support." width="100%">

## Core idea

The game is split into two halves that barely know each other:

1. **The simulation** decides what happens: movement, shots, damage, waves, events, rewards. It does not know a screen exists.
2. **The renderer** only draws what the simulation produced. It decides nothing.

The bridge between them is a world state object, made of plain data.

## The game loop

On every tick, with a fixed time step:

1. Keyboard, mouse or touch become **a single input structure** (where the hero walks, where it aims, whether it fires, what it builds).
2. The simulation receives the current state and that input, and **returns the next state**, along with the tick's events (a kill, an explosion, a wave cleared).
3. The renderer reads the state and the events and draws the frame. Events feed the effects and the sounds.

Because the step is fixed and randomness comes from a seed, **the same seed and the same inputs always give the same result**. The Daily Challenge relies on this: everyone plays the same run on the same day.

## Layers

| Layer | Responsibility |
|---|---|
| Input | Translates keyboard, mouse and touch (on-screen sticks) into the same input structure. |
| Simulation | Game rules: hero, enemies, towers, projectiles, waves, weather events, target selection. A pure function over the state. |
| Data | Tables of enemies, weapons, structures, upgrades and equipment. The logic reads tables, not loose numbers. |
| State | The game world as plain data. It is the contract between simulation and renderer. |
| Renderer | Canvas 2D drawing: terrain, sprites, impact effects and the holographic HUD. |
| Menu and meta | Permanent upgrades, credits, equipment, bestiary and records. Saved in the browser, with injectable storage so it can be tested without a browser. |
| Platform | Installable PWA, PT/EN translation and dedicated touch controls. |

## Decisions and why

**A pure simulation, decoupled from the screen.**
Three gains: testing without a browser (fast and reliable), being able to swap the drawing technology without touching the rules, and being able to replay a run from the seed and the inputs.

**Content as data.**
Adding an enemy or tuning a weapon's damage means editing a table. The logic does not change, so the risk of breaking something else is lower.

**Controlled randomness.**
Weather events use their own source of randomness. Turning events on or off therefore does not change the order in which enemies spawn, which keeps runs comparable.

**Target selection as a module.**
Weapons and towers pick targets with configurable priorities (nearest, shooters, toughest, closest to the cell, fastest). Towers lead moving targets instead of aiming at where they are.

**No mandatory connection.**
The game runs locally, with progress saved in the browser. Any online service would be an optional layer on top, without touching the simulation.

**Terrain generated once.**
The lunar terrain and the perimeter fog are drawn once onto offscreen surfaces with a fixed seed, then only copied each frame. That saves CPU work, especially on phones.

## Quality

- **TDD:** every new rule is born with a test, in Vitest. The suite covers the simulation, weather events and progression.
- **Balancing bot:** a bot plays simulated runs with different progression profiles and measures how many waves each profile survives. It is the yardstick for calibrating difficulty and economy.

## Project layout (simplified)

```text
src/
  sim/        simulation: world, data, events, target selection
  render/     drawing: terrain, sprites, effects, HUD
  meta/       progression and save
  input/      keyboard, mouse and touch
  main        game loop, menus, end screen
tests/        Vitest suite and the balancing bot
```

The names are illustrative: they show the split of responsibilities, not the exact folder structure.
