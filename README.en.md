<div align="center">

<img src="docs/assets/hero.en.svg" alt="Cold Vanguard: Azura, a space tower defense game with third-person action, in open beta." width="100%">

**[▸ Play now (open beta)](https://vanguardafriaazura.morphsys.com.br/)** · [Architecture](ARCHITECTURE.en.md) · [Versão em português](README.md)

</div>

> This repository is the game's **showcase**: overview, captures and technical decisions. **The source code is private.**

## What it is

Vanguards explore the stars of the Azura system to colonize and establish new bases. On the hostile moon of Limes you start aboard the ship, in orbit: launch the capsule, collect scrap, raise defenses and protect the cold-fusion cell, the glow that draws the waves of native creatures.

It is a tower defense game with third-person action, in the browser (PC and mobile, installable as an app). You control a hero who shoots and builds at the same time, so towers alone are not enough, and neither is the hero.

**Who it is for.** This is not a casual game. It has a learning curve and is aimed at people who enjoy games, especially tower defense and action. For something lighter, I also made [Seis Fases](https://seisfases.com.br/), which anyone can play (in Portuguese and English).

## In action

**From the menu to the landing**

![From the menu to the capsule launch and the arrival on the moon](docs/media/menu-lancamento.gif)

**Preparation, building and combat**

![Preparation, build mode and the first wave](docs/media/partida.gif)

**End of a wave and choosing an upgrade**

![Wave complete screen and choosing an upgrade for the rest of the run](docs/media/melhoria.gif)

## Screenshots

*(The in-game text is in Portuguese; the game also has an English version.)*

| | |
|---|---|
| ![Menu with the permanent upgrades shop](docs/screenshots/01-menu-melhorias.jpg) | ![Destination selection in the Azura system](docs/screenshots/02-destino.jpg) |
| ![A run in progress, with HUD, structures and weapons](docs/screenshots/03-partida.jpg) | ![Wave complete: choosing an upgrade](docs/screenshots/04-onda-concluida.jpg) |

## How it plays

- **Hero:** moves, aims and shoots. Five weapons: SMG, scatter gun, rifle, sniper and grenade launcher.
- **Defenses:** eleven structures, from turrets, cannon, tesla and Gauss to mortar, mine, cryo tower, healing post, scrap extractor and walls.
- **Enemies:** swarms, spitters, brutes, hunters that flank, rams that break walls, bosses and hordes. Drones warn you which side each group comes from before the wave.
- **Weather events:** meteors, lightning and tornadoes change the battlefield.
- **Progression:** each run earns credits for permanent upgrades and new equipment. There is also a bestiary with each enemy's stats and tips.
- **Modes:** Survival (endless, with upgrades), Roguelike, Daily Challenge (the same for everyone each day) and Campaign (in testing, with lane-and-terrain maps).
- **Controls:** WASD moves, the mouse aims and shoots, right click sells, SPACE starts the wave and P or ESC pauses. On mobile, on-screen sticks.

## Tech

`TypeScript` · `Vite` · `Canvas 2D` · `Vitest` · `PWA` · `PT/EN`

No game engine and no rendering libraries: the game is drawn straight to Canvas 2D, with a custom holographic HUD.

## Decisions worth highlighting

- **Simulation decoupled from the screen.** The game rules are a pure function, with a fixed time step and a seed: given a state and an input, it returns the next state. That makes everything testable without a browser, lets the renderer be swapped later and makes it possible to replay a run. Details in [ARCHITECTURE.en.md](ARCHITECTURE.en.md).
- **Content as data.** Enemies, weapons and structures live in tables, so balancing or adding something does not touch the logic.
- **Every rule is born with a test (TDD).** The Vitest suite covers the simulation, weather events and progression.
- **A bot plays to calibrate difficulty.** With different progression profiles, it measures how many waves each profile survives, so balancing is not guesswork.
- **Mobile performance.** The terrain is generated once, offscreen, and only copied each frame. The game also has its own HUD and touch controls.

## How I work

I code with AI every day (Claude Code). I define what the game is, its rules and its architecture, review every change, test by playing and approve what goes live, with automated tests along the way. AI speeds up the writing; the decisions and the responsibility are mine.

## Next steps

No dates, only direction:

- A campaign with lane-and-terrain maps, and milestones to advance between planets.
- New destinations in the Azura system, such as Ignis and Caligo.
- More optimization for phones and large hordes.

## Status and code

The game is in **open beta**, version 0.31. Feedback is very welcome, from bugs to balance.

The code is private and all rights to the game, its art and this material are reserved. The screenshots and GIFs in this repository come from the game itself.

---

Made by [Danilo Machado de Souza](https://github.com/Nilo-dev) · [LinkedIn](https://www.linkedin.com/in/danilo-machado-de-souza) · Part of [Morph Systems](https://morphsys.com.br/)
