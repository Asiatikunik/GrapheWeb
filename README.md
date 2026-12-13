# GrapheWeb — Dijkstra's Algorithm in Java

**University project** · Graph Algorithms course, ISTY (Université Paris-Saclay) · ~2021  
**Author:** Duy Dang  
**Documentation enriched retrospectively, December 2026. The historical code is preserved exactly as submitted.**

---

## Overview

Shortest-path computation on a directed graph, implemented in Java using Dijkstra's algorithm with an adjacency list representation. The program is interactive: it reads a graph from a text file, then provides a menu for graph statistics and shortest-path queries.

---

## Algorithm

Dijkstra's algorithm finds the shortest path from a source node to a target node in a graph with non-negative edge weights.

```mermaid
flowchart TD
    A[Read graph\nfrom file] --> B[Build adjacency list\nHashMap&lt;Integer, ArrayList&lt;Integer&gt;&gt;]
    B --> C[Initialize distances\nall = -1 except source = 0]
    C --> D{Target node\nvisited?}
    D -- No --> E[Find unvisited node\nwith minimum distance\nO V² scan]
    E --> F[Mark as visited]
    F --> G[Relax all neighbors\ndistance_pere_fils = 1]
    G --> D
    D -- Yes --> H[Reconstruct path\nvia precedent array]
    H --> I[Pop Stack\nprint path]
```

Path reconstruction uses a `Stack<Integer>`: the algorithm traces back from target to source through the `precedent` array and prints the path in forward order.

---

## Project structure

```
GrapheWeb/
├── src/
│   ├── main.java           # Entry point and interactive menu (8 options)
│   ├── Graphe.java         # Graph statistics: degree, edge count, etc.
│   ├── Dijkstra.java       # Shortest-path algorithm and path reconstruction
│   ├── Fichier.java        # File parser → builds adjacency list
│   └── CreateGraph.java    # Random graph generator → writes cg_graphe.txt
├── bin/                    # Compiled .class files (committed in original project)
├── cg_graphe.txt           # Sample graph (edge list)
├── .project / .classpath   # Eclipse project configuration
└── .settings/              # Eclipse IDE settings
```

---

## Build and run

The project was developed in Eclipse. To run from the command line:

```sh
# Compile
javac -d bin src/*.java

# Run
java -cp bin main
```

The program opens an interactive menu:

```
1) Generate graph (creates cg_graphe.txt)
2) Show edges
3) Number of nodes
4) Number of edges
5) Maximum degree
6) Average degree
7) Shortest path
8) Quit
```

For option 7, enter source and target node numbers when prompted.

---

## Input file format

`cg_graphe.txt` is a plain-text edge list (one directed edge per line):

```
1 2
1 3
2 3
```

The node count is inferred from the adjacency list size. Weights are present in the original `Fichier.java` parsing but ignored by the algorithm (see limitations).

---

## Known limitations

**Unit weights:** `Dijkstra.java` hardcodes `distance_pere_fils = 1` (line 49) for every edge, regardless of weights in the input file. This reduces the algorithm to unweighted BFS. A comment in the source acknowledges this:
```java
// dans notre cas, toutes les poids sont à 1.
// Mais dans le cas où nous avons des poids
```

**O(V²) minimum scan:** `get_indice_min()` scans the full node array to find the unvisited node with the smallest distance. A priority queue (e.g., Java's `PriorityQueue`) would reduce this to O((V + E) log V).

**Missing break statement:** In `main.java`, `case 7` (shortest path) falls through to `case 8` (quit), so a shortest-path query exits the program immediately after printing the result.

**Infinite loop:** If the target node is unreachable from the source, the `while(algo[arriver].flag != true)` loop in `application_algo()` never terminates.

**Filename mismatch:** `main.java` initializes `Graphe` with `"graphe.txt"`, but the actual file in the repo is `cg_graphe.txt`. The menu's option 7 also uses `cg_graphe.txt`. This inconsistency means the initial graph object in `main` may fail to load.

**Character encoding:** Java source files use a legacy encoding (Windows-1252 from the Eclipse version at the time). French characters in comments and `System.out.println` calls appear as replacement characters (e.g., `G???n???rer`) when the files are read as UTF-8.

---

## Context

Written as coursework for the IATIC5 program (computer science and telecommunications) at ISTY, Université Paris-Saclay, around 2021. The Eclipse project structure, source files, and compiled `.class` files are preserved exactly as submitted. No code has been modified retroactively.
