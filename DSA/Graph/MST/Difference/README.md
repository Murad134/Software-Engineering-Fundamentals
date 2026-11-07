# Key Differences Between Prim's and Kruskal's Algorithm

Both **Prim's Algorithm** and **Kruskal's Algorithm** are Greedy Algorithms used to find the Minimum Spanning Tree (MST) of a weighted, connected, undirected graph.

Although both algorithms have the same goal, their approaches, data structures, and edge-selection strategies are different.

## Comparison Table

| **Feature** | **Prim's Algorithm** | **Kruskal's Algorithm** |
|---|---|---|
| **Core Approach** | **Vertex-based:** Grows a single tree outward from a starting vertex. | **Edge-based:** Selects edges globally in increasing order of weight. |
| **Starting Point** | Requires an arbitrary starting vertex. | No starting vertex; initially, every vertex is a separate component. |
| **Data Structure** | Uses a **Priority Queue (Min-Heap)**. | Uses **Union-Find (Disjoint Set Union)**. |
| **Cycle Handling** | Avoids cycles by adding only unvisited vertices. | Explicitly detects cycles using Union-Find before adding an edge. |
| **Graph Connectivity** | Maintains a single connected component while growing the MST. | Can maintain multiple disconnected components (forest) before merging them. |
| **Disconnected Graphs** | Finds the MST of the component containing the starting vertex. To cover all components, run it separately for each component. | Can find a **Minimum Spanning Forest** across all components. |
| **Edge Selection** | Selects the minimum-weight edge connecting the current MST to an unvisited vertex. | Selects the globally smallest available edge that does not create a cycle. |
| **Edge Sorting** | Does not require sorting all edges. | Requires sorting all edges by weight. |
| **Graph Representation** | Commonly uses an Adjacency List or Adjacency Matrix. | Commonly uses an Edge List. |
| **Time Complexity** | `O(E log V)` with a binary heap and adjacency list; `O(V²)` with an adjacency matrix. | `O(E log E)` or `O(E log V)` for a simple graph. |
| **Space Complexity** | `O(V + E)` with an adjacency list and priority queue. | `O(V + E)` with an edge list and DSU. |
| **Best Suited For** | Often preferred for **dense graphs**. | Often preferred for **sparse graphs**. |

## Understanding the Main Differences

### 1. Core Approach

- **Prim's Algorithm:** Starts from a vertex and gradually expands one connected MST.
- **Kruskal's Algorithm:** Selects the globally smallest edges and merges separate components.

### 2. Data Structures

- **Prim's Algorithm:** Uses a Priority Queue (Min-Heap) to efficiently find the minimum connecting edge.
- **Kruskal's Algorithm:** Uses DSU (Union-Find) to check whether two vertices belong to the same component.

### 3. Cycle Detection

- **Prim's Algorithm:** Uses a Visited Array to avoid adding an already visited vertex.
- **Kruskal's Algorithm:** Uses `find()` to check whether two vertices belong to the same component.

### 4. Disconnected Graphs

- **Prim's Algorithm:** A single run only covers the component containing the starting vertex. Running it from every unvisited vertex produces a Minimum Spanning Forest.
- **Kruskal's Algorithm:** Naturally produces a Minimum Spanning Forest by processing edges from all components.

### 5. Time Complexity

- **Prim's Algorithm:** `O(E log V)` using an Adjacency List and Binary Min-Heap.
- **Kruskal's Algorithm:** `O(E log E)` because sorting all edges dominates the execution time.

## Quick Revision

| **Prim's Algorithm** | **Kruskal's Algorithm** |
|---|---|
| Vertex-based | Edge-based |
| Starts from a vertex | No starting vertex |
| Priority Queue (Min-Heap) | Union-Find (DSU) |
| Visited Array | Find + Union |
| Grows one tree | Merges components |
| No global edge sorting | Sorts all edges |
| Often preferred for dense graphs | Often preferred for sparse graphs |

## One-Line Summary

- **Prim's Algorithm:** Start from a vertex and grow the MST by selecting the minimum connecting edge.
- **Kruskal's Algorithm:** Sort all edges and select minimum-weight edges without creating cycles.

**Important:** Both algorithms produce a Minimum Spanning Tree with exactly `V - 1` edges and the minimum possible total weight.

> **Interview Tip:** Remember the key difference: Prim's focuses on growing a tree, whereas Kruskal's focuses on selecting and merging edges.