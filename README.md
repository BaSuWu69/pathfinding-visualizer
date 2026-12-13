# Pathfinding Visualizer

An interactive visualizer for graph search algorithms on a grid. Draw walls, add weighted cells, generate mazes, drag the start and target around, and watch each algorithm explore.

**Live demo:** https://basuwu69.github.io/pathfinding-visualizer/

![Preview](preview.png)

## Features
- **5 algorithms:** A*, Dijkstra, Breadth-First Search, Depth-First Search, Greedy Best-First
- **Weighted cells** (cost 5) to show the difference between weighted and unweighted search
- **Maze generators:** Recursive Backtracker (randomised DFS), Recursive Division, random walls, random weights
- **Drag the start or target** after a run and the path recomputes instantly
- **Compare All** runs every algorithm on the same board: nodes visited, path length, path cost and time
- Works with mouse and touch, adjustable animation speed

## How it works
| Algorithm | Data structure | Weighted? | Shortest path? |
|---|---|---|---|
| BFS | FIFO queue | No | Yes (fewest steps) |
| DFS | Stack | No | No |
| Dijkstra | Min-heap priority queue | Yes | Yes |
| A* | Min-heap, `f = g + h` (Manhattan) | Yes | Yes |
| Greedy Best-First | Min-heap, `f = h` | Yes | No |

- The grid is treated as a graph with 4-directional edges. Moving into a cell costs that cell's weight.
- The priority queue is a binary min-heap written from scratch (`push`/`pop` in O(log n)), with insertion order as a tie-breaker so results are deterministic.
- The search runs first as a pure function that returns the visit order and the path. The animation then replays that order, so the reported compute time is the real algorithm time, not the animation time.

## Run locally
It's a single file with no build step. Open `index.html` in a browser.

## Tech
HTML, CSS, vanilla JavaScript (no libraries).
