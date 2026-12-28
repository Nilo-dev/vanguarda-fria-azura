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

**From the opening to the landing**

![Opening, mission map and the capsule arriving on the moon](docs/media/menu-lancamento.gif)

**Preparation, building and combat**

![Building a mortar and flamethrowers, then fighting the hordes](docs/media/partida.gif)

**Minibosses**

![Cutscene introducing a cocoon-laying miniboss, and the fight against it](docs/media/miniboss.gif)

**Characters and ultimates**

![Jax's Air Strike, Dorn's Salvo-4 and Brigid's drones](docs/media/ultimates.gif)

## Screenshots

*(The in-game text is in Portuguese; the game also has an English version.)*

| | |
|---|---|
| ![Character, mode and map selection](docs/screenshots/04-personagens.jpg) | ![Map with the 10 Campaign missions](docs/screenshots/02-destino.jpg) |
| ![Combat with towers from several categories and the HUD](docs/screenshots/03-partida.jpg) | ![A miniboss being introduced](docs/screenshots/05-miniboss.jpg) |

## How it plays

- **Characters:** four, each with four weapons, an ultimate and their own profile. Jax is the all-round soldier, Vesper the precision shooter, Brigid the engineer who strengthens towers and Dorn the heavy weapons specialist.
- **Defenses:** 27 structures in five categories: kinetic, piercing, explosive, plasma and support. They range from turrets, Gauss and mortar to flamethrower, tesla, cryo tower, repair drones and walls.
- **Enemies:** swarms, spitters, flyers, shield-bearers, hunters that flank and rams that break walls, plus hordes and bosses. Five minibosses have their own mechanics, such as one that is invulnerable while its cocoons exist. Drones warn you which side each group comes from before the wave.
- **Weather events:** six, all of which change the battlefield: meteors, lightning, tornadoes, sandstorms, polar wind and acid rain.
- **Campaign:** 10 missions on maps with terrain and set routes, with miniboss cutscenes, lore logs to find and a final boss. It can be played from start to finish, but the mode is still labeled "in testing" because its balance keeps changing.
- **Other modes:** Survival (endless, with permanent upgrades), Roguelike (from scratch every run) and Daily Challenge (the same for everyone each day).
- **Progression:** runs earn credits for characters, equipment and upgrades. The bestiary has each enemy's stats and tips, and hints at the next threat. You can also save a run and continue later.
- **Feedback:** bugs, ideas and messages can be sent from inside the game, with a code to follow up on the reply.

**PC controls**

| Action | Key |
|---|---|
| Move | WASD |
| Aim and shoot | Mouse |
| Switch weapon | 1, 2, 3 and Q |
| Ultimate | E |
| Toggle fight and build | B |
| Pick a structure | 1 to 5 for the category, then the item number |
| Sell | X or right click |
| Auto-fire | F |
| Start the wave | Space |
| Pause | P or Esc |

Action keys can be remapped in the options. On mobile, the controls are on-screen sticks.

## Tech

`TypeScript` · `Vite` · `Canvas 2D` · `Vitest` · `PWA` · `Cloudflare Workers` · `D1` · `PT/EN`

No game engine and no rendering libraries: the game is drawn straight to Canvas 2D, with a custom holographic HUD.

Feedback goes through an API on Cloudflare Workers with a D1 database. It is a separate layer: the game runs in the browser and does not depend on it.

## Decisions worth highlighting

- **Simulation decoupled from the screen.** The game rules are a pure function, with a fixed time step and a seed: given a state and an input, it returns the next state. That makes everything testable without a browser, lets the renderer be swapped later and makes it possible to replay a run. Details in [ARCHITECTURE.en.md](ARCHITECTURE.en.md).
- **Content as data.** Enemies, weapons and structures live in tables, so balancing or adding something does not touch the logic.
- **Every rule is born with a test (TDD).** The Vitest suite covers the simulation, weather events and progression.
- **A bot plays to calibrate difficulty.** With different progression profiles, it measures how many waves each profile survives, so balancing is not guesswork.
- **Mobile performance.** The terrain is generated once, offscreen, and only copied each frame. The game also has its own HUD and touch controls.

## How I work

I code with AI every day (Claude Code). I define what the game is, its rules and its architecture, review every change, test by playing and approve what goes live, with automated tests along the way. AI speeds up the writing; the decisions and the responsibility are mine.

Larger changes go through a GitHub Actions pipeline with three separate agents:

1. **Tests first.** One agent reads the issue and writes only the tests, which must fail for the right reason. I review those tests before moving on.
2. **Implementation.** Another agent writes the code until the tests pass. If it changes any test, the run fails.
3. **Review.** A third agent reviews the PR without the implementer's context. It only comments and has no permission to write code.

At the end I play, judge what no test can measure and decide on the merge. Deployment is automatic on every merge.

## Next steps

No dates, only direction:

- Campaign balance, to take the mode out of testing.
- An endgame for those who finish the Campaign.
- New destinations in the Azura system, such as Ignis, Caligo, Cryos and Nox Aeterna.
- More optimization for phones and large hordes.

## Status and code

The game is in **open beta**, version 0.93. Feedback is very welcome, from bugs to balance.

The code is private and all rights to the game, its art and this material are reserved. The screenshots and GIFs in this repository come from the game itself.

---

Made by [Danilo Machado de Souza](https://github.com/Nilo-dev) · [LinkedIn](https://www.linkedin.com/in/danilo-machado-de-souza) · Part of [Morph Systems](https://morphsys.com.br/)
