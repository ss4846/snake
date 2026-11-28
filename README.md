# Snake with a Pathfinding AI (C++ / raylib)

A classic Snake game written in C++ with [raylib](https://www.raylib.com/), plus an AI player I built to learn game development and search algorithms. Play it yourself, or press `A` and watch the AI.

![Snake](./docs/snake.gif)

## Features

- 20×20 grid with a score counter, game-over screen and win screen
- Keyboard play with adjustable speed
- AI player using BFS pathfinding, flood-fill free-space counting and a tail-reachability safety check
- Headless benchmark mode that plays many games with no window and reports statistics
- Game logic (`Step`, `ChooseDirection`) is kept separate from input and drawing, which is what makes headless testing possible

## Controls

| Key | Action |
|---|---|
| Arrow keys | Steer the snake |
| `A` | Toggle AI mode |
| `R` | Restart after a game over or a win |
| Numpad `+` / `-` | Make the snake faster / slower |

## Build and run

Requirements: CMake, a C++ compiler and git. raylib is downloaded automatically by CMake the first time you configure the project, so you don't need to install it separately. On Linux or WSL you may also need raylib's system libraries (X11, OpenGL, ALSA); see the raylib documentation for the package list.

Developed and tested on Ubuntu under WSL.

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
cmake -S . -B build
cmake --build build
./build/<executable-name>
```

## Headless benchmark

```bash
./build/<executable-name> --headless
```

Plays 1000 games with no window and a fixed random seed (42), then appends the median, mean, best, worst, standard deviation, standard error and the number of "stuck" games (more than 2000 steps without eating) to `scores1.txt`.

## How the AI works

Each move, the AI does three things in order:

1. **Find a path to the food.** A breadth-first search from the head treats the snake's body as walls and returns the first step of a shortest path.
2. **Check that the step is safe.** The move is simulated on a copy of the snake. It is accepted only if the head can still reach its own tail afterwards, which means the snake can always keep moving and never trap itself.
3. **Fall back if it isn't safe.** Among the safe moves it picks the one with the most reachable free space (flood fill). If it has gone 200 steps without eating, it picks a random safe move instead to try to break out of a loop.

## Benchmark results

Mean score over 1000 games each, fixed seed. SE is the standard error of the mean. The maximum possible score is 397.

| AI version | Mean score | SE | Notes |
|---|---|---|---|
| BFS + flood-fill fallback, no vetting | 74.9 | 0.68 | |
| BFS move accepted only if the flood fill from it reaches ≥ 0.5 × snake length | 87.7 | 0.72 | |
| ... ≥ 1.0 × snake length | 99.6 | 0.70 | |
| ... ≥ 1.5 × snake length | **104.8** | 0.70 | best of the length-threshold rules |
| ... ≥ 2.0 × snake length | 101.5 | 0.66 | too strict, rejects good moves |
| Tail-reachability rule | 121.4 | 2.85 | 991 of 1000 games stuck in a loop; one game cleared the whole board (397). The mean is not comparable with the rows above. |

## What I learned

- Shortest path to the food is not the same as a safe path. Checking free space after each move made the AI about 40% better than greedy BFS.
- Safe is not the same as making progress. The tail-reachability rule makes the snake almost immortal, but because the AI is deterministic and the food doesn't move, it can end up circling forever with the food walled off by its own body.
- Ten runs told me very little. A thousand games and a standard error told me which differences were real.
- Separating game logic from drawing made it possible to run thousands of games in seconds.


## Project structure

```
.
├── CMakeLists.txt
└── src/
    └── main.cpp
```

## Acknowledgements

Built with [raylib](https://www.raylib.com/).
