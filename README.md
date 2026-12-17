# N-Queens Optimization

A comparative exploration of local search and
stochastic optimization techniques for solving
the N-Queens problem.

The objective is to place N queens on an N × N
chessboard so that no two queens attack each other.

## Algorithms

- Hill Climbing
- Random-Restart Hill Climbing
- Simulated Annealing
- Local Beam Search
- Genetic Algorithm

## Methodology

Candidate solutions are evaluated according to
the number of attacking queen pairs.

The project explores how different optimization
strategies navigate the search space and escape
local optima.

## Experimental Configuration

| Parameter | Value |
|---|---|
| Random seed | 417 |
| Hill-climbing maximum steps | 100 |
| Random restarts | 10 |
| Initial temperature | 5 |
| Cooling rates | 0.95 and 0.995 |
| Maximum SA proposals | 2000 |
| Beam width | 4 |
| Population size | 30 |
| Maximum generations | 100 |

## Evaluation Metrics

- Success rate
- Mean number of conflicts
- Convergence behavior

## Research Questions

- How does the cooling schedule affect convergence?
- How effectively do random restarts avoid local optima?
- How do population-based methods compare with
  single-state search strategies?

## Academic Context

Artificial Intelligence — CE417
Sharif University of Technology
