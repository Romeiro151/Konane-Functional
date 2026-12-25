# Konane in Functional Scala

The traditional Hawaiian strategy board game **Konane**, written in **Scala 3** and playable against the computer in a graphical window or in the terminal. The rules follow a functional style: the board never changes in place, repetition is done with recursion, and randomness is passed explicitly between functions.

Final project of the *Multi-Paradigm Programming* course at ISCTE-IUL.

## Contents

- [Features](#features)
- [How to play](#how-to-play)
- [Architecture](#architecture)
- [Functional design](#functional-design)
- [Computer player](#computer-player)
- [Saved data](#saved-data)
- [Running the game](#running-the-game)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)
- [What this project taught](#what-this-project-taught)

## Features

| Feature | Graphical | Terminal |
| :--- | :---: | :---: |
| Choose the size of the board | ✅ | ✅ |
| Several jumps in one turn | ✅ | ✅ |
| Undo and restart | ✅ | ✅ |
| Three difficulty levels | ✅ | |
| Time limit for each turn | ✅ | |
| Continue an unfinished game | ✅ | |

## How to play

The board starts full, with black and white stones alternating, except for two adjacent empty spaces. The first is chosen at random among the corners and the centre. You play with the black stones, and the computer plays with the white ones.

- On each turn, a stone jumps over an opponent's stone next to it and lands on the empty space behind. The opponent's stone is removed.
- Jumps can be horizontal or vertical, never diagonal.
- If the same stone can jump again, you choose whether to continue.
- The first player without a valid move loses.

## Architecture

```mermaid
flowchart TB
    M[Main] --> G[Graphical interface]
    M --> T[Terminal interface]
    G --> K[Game rules]
    T --> K
    G --> R[Random generator]
    T --> R
    G --> F[(Saved game and seed)]
    T --> F2[(Seed)]
```

Both interfaces use the same rules, which are in `Konane.scala` and do not depend on how the game is shown.

## Functional design

| Idea | How it is used |
| :--- | :--- |
| **Immutable board** | The board is an immutable parallel map (`ParMap`) from coordinates to stones. Each move returns a new board and leaves the previous one unchanged |
| **Undo** | Because old boards never change, undo only has to keep them in a list and go back to the last one |
| **Explicit randomness** | `MyRandom` never changes. Each call returns a number and the next generator, so the same seed always gives the same sequence |
| **Tail recursion** | The terminal menu, the terminal game and the search for valid moves are `@tailrec` functions instead of loops |
| **Higher-order functions** | The function that picks a random move is received as a parameter, so it can be replaced |
| **`Option`** | An invalid move returns `None` instead of an error |

The controller of the graphical interface is the exception: it keeps the current state in variables, because JavaFX works with events such as clicks and timers.

## Computer player

| Level | How it chooses a move |
| :--- | :--- |
| Easy | At random, including whether to continue jumping |
| Medium | Looks for a move after which the same stone could jump again |
| Hard | Tries every move and picks the one that leaves the player with the fewest places to go |

## Saved data

| File | Content |
| :--- | :--- |
| `seed.txt` | The current state of the random generator, used by both interfaces |
| `saveGame.txt` | The unfinished game of the graphical interface: board, turn, difficulty, remaining time and jumps in progress. It is deleted when the game ends |

## Running the game

Install [Scala CLI](https://scala-cli.virtuslab.org/) and run the game from the project folder. The dependencies are downloaded automatically. JavaFX needs Java 24 or later, which Scala CLI can also download:

```bash
git clone https://github.com/Romeiro151/Konane-Functional.git
cd Konane-Functional
scala-cli run . --jvm 24
```

Choose `1` for the graphical interface or `2` for the terminal. At least one dimension of the board must be even, and the graphical interface needs a board of 4x4 or larger.

**Terminal commands**

| Command | Action |
| :--- | :--- |
| `d`, `s`, `q` | In the menu: choose the size, start or quit |
| `3 1 5 1` | In the game: move the stone from line 3, column 1 to line 5, column 1 |
| `u`, `r`, `q` | In the game: undo, restart or go back to the menu |

## Project structure

| File | Content |
| :--- | :--- |
| `Main.scala` | Choice between the two interfaces |
| `Konane.scala` | Rules, random computer player and creation of the board |
| `RandomWithState.scala`, `MyRandom.scala` | Random number generator |
| `TUI1.scala` | Terminal interface |
| `GUI.scala` | Start of the graphical interface |
| `InitialMenu.scala`, `InitialMenu.fxml` | Graphical menu |
| `GameController.scala`, `GameBoard.fxml` | Graphical game, Medium and Hard levels, timer and saved games |

## Known limitations

- Medium and Hard only look one move ahead and make a single jump per turn.
- In the terminal, writing letters instead of the numbers of a move stops the program.
- A stone can change direction between jumps, while the traditional rules only allow a straight line.

## What this project taught

- How to write the rules of a game without changing variables.
- How to use the same rules in two different interfaces.
- How immutable data makes features such as undo simple to build.
