# AI Search and Optimization

Results below come from the supplied notebook outputs. They have not been independently reproduced.

The notebook contrasts two objectives. A path planner minimizes the cost of a sequence of moves. An N-Queens solver minimizes conflicts in a complete board configuration.

## Grid search

The first section compares BFS, DFS and iterative deepening. The second introduces weighted costs and Manhattan distance.

| Map | Method | Path cost | Expanded nodes |
|---|---|---:|---:|
| Campus | UCS | 8 | 8 |
| Campus | Greedy | 28 | 4 |
| Campus | A* | 8 | 8 |
| Maze | UCS | 12 | 26 |
| Maze | Greedy | 14 | 15 |
| Maze | A* | 12 | 23 |

On Campus, Greedy expanded half as many nodes as A* but returned a path costing 28 instead of 8. On Maze, A* matched UCS in cost while expanding three fewer nodes.

## N-Queens

| Method | Solved out of 20 | Mean conflicts |
|---|---:|---:|
| Hill climbing | 0 | 1.45 |
| Fast cooling | 6 | 0.75 |
| Slow cooling | 17 | 0.15 |
| Random restart ×10 | 12 | 0.40 |
| Local beam search | 17 | 0.15 |
| Genetic algorithm | 1 | 1.20 |

Slow annealing and beam search tied at 85% success in these runs. Evaluation counts were unavailable for beam search and the genetic algorithm, so this table cannot establish which solver used the least computation.

## Run locally

[Open the notebook](search_and_optimization.ipynb) · Python 3.11 suggested

From the repository root, create a virtual environment and activate it. In Windows Command Prompt:

```bat
python -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -r requirements.txt
python -m jupyter lab search_and_optimization.ipynb
```

On macOS or Linux, use `python3 -m venv .venv` and `source .venv/bin/activate`, then run the last two commands. Select the environment's Python kernel. Restart the kernel and run the cells in order.

## Academic context

Artificial Intelligence (CE417), Sharif University of Technology. This notebook includes course-provided instructions and scaffolding. The dependency list reflects imports, not a tested environment lockfile.
