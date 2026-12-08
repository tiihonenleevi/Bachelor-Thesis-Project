# Bachelor's Thesis Project: Procedural Roguelike Prototype

![Godot 4.5](https://img.shields.io/badge/Godot-4.5-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/language-GDScript-355570)
![Status: prototype](https://img.shields.io/badge/status-prototype-orange)

A 2D top-down roguelike made in **Godot 4.5** for my Bachelor's thesis on **randomness in video games**.
The game is a playable prototype for the thesis: every run builds a new dungeon layout and fills
its rooms with a random number and mix of enemies. It has only the features the thesis needed, so
it has no win state.

## What the prototype shows

The thesis looks at where randomness can be used in a game and how it changes the experience. The
prototype uses it in several places:

| System | What is random |
| --- | --- |
| **Dungeon layout** | A new map of connected rooms is generated at the start of each run |
| **Room contents** | How many enemies spawn (between a min and max set per room), which enemy types, and which spawn points they use |
| **Enemy AI** | Enemies wander in random directions until they see the player |
| **Loot** | Defeated enemies can drop a health pickup (20 % chance) |

## Features

- **Procedural dungeon generation.** The `LevelGenerator` builds a grid map from hand-made room
  scenes. It supports rooms larger than one grid cell, joins rooms that end up next to each other,
  and walls off doors that lead nowhere.
- **Combat rooms that lock.** A room's doors stay closed until every enemy in it is dead. Cleared
  rooms stay cleared when you come back.
- **Room transitions.** An autoloaded `SceneManager` loads rooms asynchronously behind a loading
  screen and passes data between rooms, such as which door the player came through and where they
  are on the map.
- **State-machine AI.** A reusable `StateMachine` / `State` pattern runs both the player and the enemies:
  - *Rat*: wander → chase
  - *Dark wizard*: idle / wander → chase → shoot (fires magic projectiles at the player)
- **Player** with free movement in any direction, a separate shooting direction (twin-stick style), hit
  and hurt boxes, a heart-based HP display and a death screen.
- **Event-driven design** with a global `SignalBus`, which keeps the game systems loosely coupled.

## Controls

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Move | `W` `A` `S` `D` | Left stick |
| Shoot | Arrow keys | |
| *Debug:* clear the current room | `0` | |

## Running the project

1. Install [Godot 4.5](https://godotengine.org/download) (standard version, no .NET needed).
2. Clone the repository:
   ```bash
   git clone https://github.com/tiihonenleevi/Bachelor-Thesis-Project.git
   ```
3. In the Godot Project Manager, choose **Import**, select `project.godot` and press **F5** to run.

## Project structure

```
scripts/
├── singletons/      # Autoloads: GameState, SceneManager, SignalBus, LevelGenerator
├── levels/          # Level base class, doors, data passed between rooms
├── player/          # Player controller, its states and the projectile
├── enemies/         # Rat and Dark Wizard with their state scripts
├── collisions/      # Reusable HitBox / HurtBox components
├── items/           # Health pickup
├── ui/              # Hearts and death screen
└── state.gd, state_machine.gd   # Generic finite state machine
scenes/              # Matching .tscn scenes (rooms live in scenes/levels/rooms/)
assets/              # Tileset, projectile and UI sprites
```

## Adding rooms

Room scenes in `scenes/levels/rooms/` are picked up by the generator automatically. A room extends
`Level`, sets its `footprint` (for example `1x1` or `2x1` grid cells) in the Inspector and names its
doors `Door<Direction>_<index>` (for example `DoorUp_0`, `DoorRight_1`). The generator reads the
door positions from those names.

## Tech

Godot 4.5 · GDScript · TileMapLayer · Area2D-based hit detection · finite state machines ·
autoload singletons · asynchronous scene loading
