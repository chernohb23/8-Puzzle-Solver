# 8-Puzzle Solver

A small Java console program for exploring classic search algorithms on the 8-puzzle. It was created for an Artificial Intelligence (CS 4242) course project.

The board is a 3×3 grid containing tiles `1`–`8` and a blank represented internally by `0`. On startup, the program shuffles the tiles to make an initial state. You can then choose a search method from the menu:

- **Breadth-first search (BFS)** explores states in increasing move depth.
- **Iterative-deepening depth-first search (IDFS)** repeats depth-limited search with increasing limits; you provide the maximum depth.
- **A*** prioritizes states using `f(n) = g(n) + h(n)`, where `g(n)` is the number of moves so far and `h(n)` is the sum of Manhattan distances of the numbered tiles from their goal positions.
- **Randomize puzzle** generates another shuffled board.
- **Exit** ends the program.

The goal board is:

```text
1 2 3
8 _ 4
7 6 5
```

Each search prints the states it visits and reports when it reaches the goal. The program does not currently reconstruct or print a solution path.

## Requirements

- Java Development Kit (JDK)

## Run

From the project root, compile the source files and launch the `Bah` class:

```sh
javac -d out src/Node.java src/Bah.java
java -cp out Bah
```

The program reads menu selections from standard input. For IDFS, enter a maximum depth when prompted.

## Notes

The starting board is produced by shuffling all nine tiles uniformly, so some generated boards are unsolvable from the configured goal. Those searches will exhaust their reachable states without finding the goal. BFS and A* can also use substantial time and memory on difficult boards, while IDFS can revisit many states as its depth limit grows.
