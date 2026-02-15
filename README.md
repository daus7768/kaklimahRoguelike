# Hantu Kak Limah: Kejar-Kejar

A Malay horror-comedy turn-based board game inspired by the iconic Malaysian movie *Hantu Kak Limah*. Play as **Husin**, dodge the ghost of **Kak Limah**, collect kuih (traditional snacks), and rescue your useless friend **Usop Wilcha**!

## Story

Usop Wilcha is stranded in a haunted kampung (village). The ghost of Kak Limah roams the area hunting anyone who dares enter. You play as Husin — find Usop, carry him to the Tempat Selamat (safe house), and escape alive!

## How to Play

### Controls

| Input | Action |
|---|---|
| `W` / `Arrow Up` | Move up |
| `A` / `Arrow Left` | Move left |
| `S` / `Arrow Down` | Move down |
| `D` / `Arrow Right` | Move right |
| D-Pad (on-screen) | Touch/click directional buttons |

### Win Condition

Pick up **Usop Wilcha** and bring him to the **Tempat Selamat** (safe house). That's it — but surviving long enough is the hard part.

### Lose Condition

Husin has **3 HP**. Every time the ghost catches you (occupies the same tile), you lose 1 HP. When HP reaches 0, **GAME OVER**.

## Characters

| Character | Description |
|---|---|
| **Husin** | The player character. A kampung guy trying to save his friend. |
| **Hantu Kak Limah** | The ghost. She chases you using pathfinding (BFS). Gets faster after turn 8. Cannot enter the Tempat Selamat. |
| **Usop Wilcha** | Your friend who needs rescuing. Walk into him to pick him up, then bring him to the safe house. |
| **Bomoh** | A fake shaman. Summoned by picking up the Bendera Tolong (help flag). The ghost will chase the Bomoh instead of you — buying you time. Eventually the ghost kills him. |

## Game Board

The game is played on an **8x8 grid** with different tile types:

| Tile | Code | Effect |
|---|---|---|
| Grass | 0 | Normal walkable tile |
| Kubur (Grave) | 1 | Walkable, decorated with gravestones |
| Moss | 2 | Normal walkable tile (different look) |
| Dark | 3 | Normal walkable tile (darker shade) |
| Pokok (Tree) | 5 | **Blocks movement** for both player and ghost |
| Kubur (Grave) | 6 | Walkable, decorated tile |

Additional **2-3 random trees** are placed each game on grass tiles for extra obstacles. The **Tempat Selamat** position is also randomized each game.

## Items & Power-ups (Kuih)

Power-ups spawn every 3 turns (max 3 on the board at once).

| Item | Effect |
|---|---|
| **Cendol** | Freezes the ghost for **4 turns**. Does not work if ghost is chasing the Bomoh. |
| **Seri Muka** | Grants **+2 bonus moves** this turn. |
| **Karipap** | Restores **+1 HP**. |
| **Selipar Jepun** | Special item (spawns every 10 turns). Gives you a choice: **Campak** (throw at Limah's face — stuns ghost 3 turns) or **Lari** (run — +3 bonus moves). |
| **Bendera Tolong** (Help Flag) | First appears at turn 5. Picking it up summons the **Bomoh**. The ghost will chase the Bomoh instead of you until it kills him. New flag respawns 8 turns after the Bomoh dies. |

## Game Mechanics

### Ghost AI (Kak Limah)

- Uses **BFS pathfinding** to find the shortest path to you
- Within **aggro range** (4 tiles), always takes the optimal path
- Outside aggro range, 70% chance of smart pathing, 30% random
- **After turn 8**, the ghost is guaranteed to take **2 moves per turn** (double speed!)
- Before turn 8, there's a **35% chance** of double move each turn
- **Cannot enter** the Tempat Selamat tile
- **Blocked by trees** (same as the player)
- When **confused** (you're at Tempat Selamat), moves randomly with only 30% smart pathing
- When a **Bomoh** is alive, the ghost ignores you and chases the Bomoh instead

### Tempat Selamat (Safe House)

- The ghost **cannot enter** this tile
- Standing here makes the ghost **confused** (moves erratically)
- Bringing Usop here = **YOU WIN**
- Position is **randomized** each game

### Bomoh System

1. A **Bendera Tolong** (help flag) spawns at turn 5
2. Picking up the flag **summons the Bomoh** at a random location
3. The ghost **stops chasing you** and goes to kill the Bomoh instead
4. Once the Bomoh is killed, the ghost returns to chasing you
5. A new flag can spawn **8 turns** after the Bomoh dies

### HP System

- Start with **3 HP**
- Lose 1 HP when the ghost occupies your tile
- Gain 1 HP by eating **Karipap**
- At 0 HP = **Game Over**

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd kaklimahchess

# Install dependencies
npm install

# Start development server
npm run dev
```

### Build for Production

```bash
npm run build
npm run preview
```

## Tech Stack

- **React 19** — UI framework
- **Vite 6** — Build tool & dev server
- **GSAP** — Animations
- **Vanilla CSS** — Styling with horror theme

## Project Structure

```
src/
├── App.jsx              # Main game controller, audio, popups
├── App.css              # Global styles
├── constants.js         # Game settings, sprites, board layout
├── gameLogic.js         # Core game engine (movement, AI, spawning)
├── components/
│   ├── GameBoard.jsx    # Board rendering (tiles, entities)
│   ├── GameBoard.css
│   ├── MainMenu.jsx     # Title screen with character showcase
│   ├── MainMenu.css
│   ├── GameOverScreen.jsx  # Win/lose screen
│   ├── GameOverScreen.css
│   ├── HUD.jsx          # HP, score, turn display
│   └── Crosshair.jsx
├── Images/              # Character sprites, tiles, UI art
└── soundeffect/         # BGM and SFX audio files
```

## Game Settings (Tunable Constants)

| Constant | Value | Description |
|---|---|---|
| `BOARD_SIZE` | 8 | Grid dimensions (8x8) |
| `INITIAL_HP` | 3 | Starting health points |
| `FREEZE_DURATION` | 4 | Turns ghost is frozen by Cendol |
| `CONFUSE_DURATION` | 2 | Turns ghost stays confused after leaving safe house |
| `SERI_MUKA_BONUS_MOVES` | 2 | Extra moves from Seri Muka |
| `SELIPAR_STUN_DURATION` | 3 | Turns ghost is stunned by thrown Selipar |
| `SELIPAR_BONUS_MOVES` | 3 | Extra moves from "Lari" Selipar choice |
| `SELIPAR_SPAWN_INTERVAL` | 10 | Selipar appears every N turns |
| `MAX_POWERUPS_ON_BOARD` | 3 | Max kuih on board at once |
| `FLAG_SPAWN_TURN` | 5 | First turn Bendera Tolong can appear |
| `FLAG_RESPAWN_INTERVAL` | 8 | Turns after Bomoh death before new flag |
| `GHOST_DOUBLE_MOVE_CHANCE` | 0.35 | Chance of ghost moving twice (before turn 8) |
| `GHOST_SPEED_UP_AFTER_TURN` | 8 | Ghost always double-moves after this turn |
| `GHOST_AGGRO_RANGE` | 4 | Distance at which ghost always uses optimal path |

## Credits

Inspired by the Malaysian horror-comedy film series *Hantu Kak Limah* by Mamat Khalid.
