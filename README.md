# BommbaMia!

![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)

A Bomberman-style game made by a team of five, on an engine we wrote ourselves. I was the AI lead and the Scrum Master. I wrote the bots' Utility AI and the A* pathfinding, and part of the ECS. The rest of the team made the graphics engine.

You can play it on [itch.io](https://almondstudio.itch.io/bommba-mia).

<p align="center">
  <img src="Docs/media/bommbamia-paint.gif" width="720" alt="Paint mode: bombs leave trails of red, blue, green and yellow paint across the board.">
</p>

## What you're seeing

In all three clips the red character is a human player and the other three are bots.

| Classic mode | Another round | Paint mode |
|---|---|---|
| <img src="Docs/media/bommbamia-classic.gif" width="100%" alt="Four characters in a maze of barrels place bombs and run from the explosions."> | <img src="Docs/media/bommbamia-paralyze.gif" width="100%" alt="Bombs go off around the board while the characters chase each other."> | <img src="Docs/media/bommbamia-paint.gif" width="100%" alt="Bombs paint the floor in each character's colour."> |
| Bots break barrels, pick up power-ups, attack and run from bombs. | A different arena, same rules: every bot is deciding on its own. | Bombs paint the floor, and the bots go after territory. |

## How the bots think

Every bot has a [Utility AI](src/utils/utility.cpp) with five actions: flee, clear a path, attack, pick up a power-up and wait. Each action turns the state of the game into a score: how dangerous the bot's tile is, how much free space it has, how far the enemies and bombs are, whether it can reach a power-up. The highest score wins.

Bots are stubborn on purpose. If a new action beats the current one by less than the bot's `tozudez` (stubbornness), it keeps doing what it was doing, so it doesn't flip between two options every frame. Stubbornness and the exponents in the "clear a path" formula are loaded from a JSON file for each bot, which gives each bot its own personality without touching the code.

Once a bot has picked an action, [`IASystem::valorarCasillas`](src/Sys/IAsystem.cpp) scores every walkable tile for that goal, weighted by distance. Clearing a path looks at how many blocks a bomb would break in a cross, fleeing looks at how safe a tile is and whether it is in the direction of escape, and paint mode looks at how much floor a bomb would colour. The bot then walks to the best tile using [A*](src/utils/astar.cpp) on a graph of the grid.

When a bot dies, it switches to a ghost tree: it picks the nearest living enemy, moves on top of it and flashes to stun it. Paint mode builds its own tree of actions.

The AI doesn't get to hog the frame. Each bot's update is a task in a [scheduler](src/utils/Scheduler/Scheduler.cpp) with its own phase, so the bots take turns and only one thinks on any given frame. The update is also [split into steps](src/Sys/IAsystem.cpp) (gather data, decide, act) and stops when it runs out of time, carrying on from the same step next time.

## Where to start reading

1. [`utility.cpp`](src/utils/utility.cpp): the score of each action and how the winner is picked.
2. [`IAsystem.cpp`](src/Sys/IAsystem.cpp): the data each bot gathers, the tile scoring and the time-sliced update.
3. [`astar.cpp`](src/utils/astar.cpp) and [`graph.cpp`](src/utils/graph.cpp): the pathfinding.

## Status

We made it in 2024-2025. The repo has the source code but not the build files or the assets, so it doesn't compile as it is. Code comments are in Spanish.

Javier Escutia · [Portfolio](https://eskiury.github.io) · [LinkedIn](https://www.linkedin.com/in/javierescutia/)
