# Prim's Minimum Spanning Tree (MST) Algorithm

## 1. What is a Minimum Spanning Tree (MST)?

A **Minimum Spanning Tree (MST)** is a spanning tree of a weighted, connected, and undirected graph that connects all vertices with the minimum possible total edge weight.

A Minimum Spanning Tree must satisfy three conditions:

1. **Connected:** All vertices must be connected.
2. **Acyclic:** There must be no cycle.
3. **Minimum Weight:** The sum of all selected edge weights must be minimum.

### Important Formula

If a connected graph contains `V` vertices, its MST must contain exactly:

\[
\boxed{V-1 \text{ Edges}}
\]

**Example:**

- Total Vertices = 9
- Total Edges = 14
- Required MST Edges = 9 - 1 = 8

---

## 2. What is Prim's Algorithm?

Prim's Algorithm is a **Greedy Algorithm** used to find the Minimum Spanning Tree of a weighted, connected, and undirected graph.

The main idea is:

**Start from any vertex and repeatedly select the minimum-weight edge that connects the current MST to a vertex outside the MST.**

In other words:

1. Start from any vertex.
2. Select the minimum-weight edge connecting the current MST to an unvisited vertex.
3. Add that vertex and edge to the MST.
4. Repeat until all vertices are included.

Unlike Kruskal's Algorithm, Prim's Algorithm grows the MST from a single starting vertex.

### Important Difference

- **Kruskal's Algorithm:** Selects the smallest edge from the entire graph.
- **Prim's Algorithm:** Selects the smallest edge connecting the current MST to an unvisited vertex.

Prim's Algorithm commonly uses a **Priority Queue (Min Heap)** to efficiently select the minimum-weight edge.

---

## 3. Understanding the Given Graph

Let's consider the same weighted, undirected graph used in Kruskal's Algorithm.

### Graph Information

| Component | Value |
|---|---:|
| Vertices (V) | 9 |
| Edges (E) | 14 |
| Required MST Edges | 8 |
| Algorithm | Prim's Algorithm |

### All Edges and Their Weights

| Edge | Weight |
|---|---:|
| (0, 1) | 4 |
| (0, 7) | 8 |
| (1, 2) | 8 |
| (1, 7) | 11 |
| (2, 3) | 7 |
| (2, 8) | 2 |
| (2, 5) | 4 |
| (3, 4) | 9 |
| (3, 5) | 14 |
| (4, 5) | 10 |
| (5, 6) | 2 |
| (6, 7) | 1 |
| (6, 8) | 6 |
| (7, 8) | 7 |

---

## 4. Step 1: Initialize Prim's Algorithm

Prim's Algorithm can start from any vertex.

For this example, we will start from:

```text
Starting Vertex = 0
```

Initially:

```text
MST = Empty

Visited = {}

Total Weight = 0
```

We will maintain:

- `visited[]` → Tracks which vertices are already included in the MST.
- `priority_queue` → Stores available edges based on minimum weight.
- `mstWeight` → Stores the total MST weight.

---

## 5. Step 2: Select Minimum-Weight Edges

Let's understand how Prim's Algorithm builds the MST step by step.

### Step 1: Start from Vertex 0

Vertex 0 has two adjacent edges:

| Edge | Weight |
|---|---:|
| (0, 1) | 4 |
| (0, 7) | 8 |

The minimum-weight edge is `(0, 1)`.

**Decision: ACCEPT**

```text
Selected Edge: (0, 1)
Weight: 4

MST Vertices = {0, 1}
Total Weight = 4
```

### Step 2: Select Minimum Edge

Now, the current MST contains:

```text
{0, 1}
```

Available edges connecting this MST to unvisited vertices:

| Edge | Weight |
|---|---:|
| (0, 7) | 8 |
| (1, 2) | 8 |
| (1, 7) | 11 |

There are two edges with equal minimum weight 8.

We select `(0, 7)`.

**Decision: ACCEPT**

```text
Selected Edge: (0, 7)
Weight: 8

MST Vertices = {0, 1, 7}
Total Weight = 12
```

### Step 3: Select Minimum Edge

Current MST:

```text
{0, 1, 7}
```

Available edges:

| Edge | Weight |
|---|---:|
| (7, 6) | 1 |
| (7, 8) | 7 |
| (1, 2) | 8 |
| (1, 7) | 11 |

The minimum-weight edge is `(7, 6)`.

**Decision: ACCEPT**

```text
Selected Edge: (7, 6)
Weight: 1

MST Vertices = {0, 1, 6, 7}
Total Weight = 13
```

### Step 4: Select Minimum Edge

Current MST:

```text
{0, 1, 6, 7}
```

Available edges:

| Edge | Weight |
|---|---:|
| (6, 5) | 2 |
| (6, 8) | 6 |
| (7, 8) | 7 |
| (1, 2) | 8 |

The minimum-weight edge is `(6, 5)`.

**Decision: ACCEPT**

```text
Selected Edge: (6, 5)
Weight: 2

MST Vertices = {0, 1, 5, 6, 7}
Total Weight = 15
```

### Step 5: Select Minimum Edge

Current MST:

```text
{0, 1, 5, 6, 7}
```

Available edges:

| Edge | Weight |
|---|---:|
| (5, 2) | 4 |
| (6, 8) | 6 |
| (7, 8) | 7 |
| (1, 2) | 8 |
| (5, 4) | 10 |
| (1, 7) | 11 |
| (5, 3) | 14 |

The minimum-weight edge is `(5, 2)`.

**Decision: ACCEPT**

```text
Selected Edge: (5, 2)
Weight: 4

MST Vertices = {0, 1, 2, 5, 6, 7}
Total Weight = 19
```

### Step 6: Select Minimum Edge

Current MST:

```text
{0, 1, 2, 5, 6, 7}
```

Available edges:

| Edge | Weight |
|---|---:|
| (2, 8) | 2 |
| (2, 3) | 7 |
| (7, 8) | 7 |
| (6, 8) | 6 |
| (1, 2) | 8 |
| (5, 4) | 10 |
| (5, 3) | 14 |

The minimum-weight edge is `(2, 8)`.

**Decision: ACCEPT**

```text
Selected Edge: (2, 8)
Weight: 2

MST Vertices = {0, 1, 2, 5, 6, 7, 8}
Total Weight = 21
```

### Step 7: Select Minimum Edge

Current MST:

```text
{0, 1, 2, 5, 6, 7, 8}
```

The remaining unvisited vertices are:

```text
{3, 4}
```

Available edges connecting the MST to unvisited vertices:

| Edge | Weight |
|---|---:|
| (2, 3) | 7 |
| (3, 4) | 9 |
| (5, 4) | 10 |
| (3, 5) | 14 |

The minimum-weight edge is `(2, 3)`.

**Decision: ACCEPT**

```text
Selected Edge: (2, 3)
Weight: 7

MST Vertices = {0, 1, 2, 3, 5, 6, 7, 8}
Total Weight = 28
```

### Step 8: Select Minimum Edge

Only vertex 4 remains unvisited.

Available edges:

| Edge | Weight |
|---|---:|
| (3, 4) | 9 |
| (5, 4) | 10 |

The minimum-weight edge is `(3, 4)`.

**Decision: ACCEPT**

```text
Selected Edge: (3, 4)
Weight: 9

MST Vertices = {0, 1, 2, 3, 4, 5, 6, 7, 8}
Total Weight = 37
```

Now all 9 vertices are included.

The selected edge count is:

```text
8 = V - 1
```

Therefore, Prim's Algorithm stops here.

---

## 6. Final Minimum Spanning Tree

### Selected Edges

| Selected Edge | Weight |
|---|---:|
| (0, 1) | 4 |
| (0, 7) | 8 |
| (7, 6) | 1 |
| (6, 5) | 2 |
| (5, 2) | 4 |
| (2, 8) | 2 |
| (2, 3) | 7 |
| (3, 4) | 9 |
| **Total** | **37** |

### Calculate Minimum Total Weight

\[
MST = 4+8+1+2+4+2+7+9
\]

\[
\boxed{MST = 37}
\]

**Final Result:**

- Total Vertices = 9
- Selected Edges = 8
- Minimum Total Weight = 37
- All Vertices Connected = Yes
- Cycle Formation = None

Note: Different starting vertices or tie-breaking decisions can produce a different valid MST. The minimum total weight remains 37 for this graph.

---

## 7. Understanding Priority Queue (Min Heap)

Now, an important question:

**How does Prim's Algorithm efficiently find the minimum-weight edge?**

We use a data structure called **Priority Queue (Min Heap)**.

A Min Heap always gives us the element with the smallest priority first.

In Prim's Algorithm, we store:

```text
{weight, vertex}
```

Example:

```text
Priority Queue:

{1, 6}
{2, 5}
{4, 1}
{8, 7}
```

The smallest-weight entry will be processed first.

### Important Operations

| Operation | Purpose |
|---|---|
| push() | Insert a new candidate |
| top() | Access the minimum element |
| pop() | Remove the minimum element |
| empty() | Check whether the queue is empty |

### Why Do We Use a Min Heap?

Without a Priority Queue, we may need to search through all available edges to find the minimum-weight edge repeatedly.

A Min Heap helps us retrieve the minimum candidate efficiently.

---

## 8. C++ Implementation of Prim's Algorithm

We will implement Prim's Algorithm using:

1. Adjacency List
2. Priority Queue (Min Heap)
3. Visited Array
4. Greedy Selection

### Complete Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int primsMST(int V, vector<vector<pair<int, int>>>& adj) {

    // Min Heap: {weight, vertex}
    priority_queue<
        pair<int, int>,
        vector<pair<int, int>>,
        greater<pair<int, int>>
    > pq;

    vector<bool> visited(V, false);

    int mstWeight = 0;
    int edgeCount = 0;

    // Start from vertex 0
    pq.push({0, 0});

    while (!pq.empty()) {

        auto [weight, u] = pq.top();
        pq.pop();

        // Already included in MST
        if (visited[u])
            continue;

        // Include vertex in MST
        visited[u] = true;

        mstWeight += weight;

        if (u != 0) {
            edgeCount++;
            cout << "Selected Vertex: " << u
                 << " Weight: " << weight << endl;
        }

        // Explore adjacent vertices
        for (auto [v, w] : adj[u]) {

            if (!visited[v]) {
                pq.push({w, v});
            }
        }
    }

    if (edgeCount != V - 1) {
        cout << "MST does not exist. Graph is disconnected."
             << endl;
        return -1;
    }

    return mstWeight;
}

int main() {

    int V = 9;

    vector<vector<pair<int, int>>> adj(V);

    auto addEdge = [&](int u, int v, int w) {
        adj[u].push_back({v, w});
        adj[v].push_back({u, w});
    };

    // Add weighted undirected edges
    addEdge(0, 1, 4);
    addEdge(0, 7, 8);
    addEdge(1, 2, 8);
    addEdge(1, 7, 11);
    addEdge(2, 3, 7);
    addEdge(2, 8, 2);
    addEdge(2, 5, 4);
    addEdge(3, 4, 9);
    addEdge(3, 5, 14);
    addEdge(4, 5, 10);
    addEdge(5, 6, 2);
    addEdge(6, 7, 1);
    addEdge(6, 8, 6);
    addEdge(7, 8, 7);

    int result = primsMST(V, adj);

    if (result != -1) {
        cout << "MST Weight: " << result << endl;
    }

    return 0;
}
```

### Output

```text
Selected Vertex: 1 Weight: 4
Selected Vertex: 7 Weight: 8
Selected Vertex: 6 Weight: 1
Selected Vertex: 5 Weight: 2
Selected Vertex: 2 Weight: 4
Selected Vertex: 8 Weight: 2
Selected Vertex: 3 Weight: 7
Selected Vertex: 4 Weight: 9

MST Weight: 37
```

**Important:** This implementation calculates the total MST weight and prints the selected vertices with their connecting edge weights. The starting vertex 0 has no incoming MST edge, so it is not printed as a selected edge.

---

## 9. Understanding Time and Space Complexity

Let:

- `V` = Number of Vertices
- `E` = Number of Edges

### Time Complexity

| Operation | Time Complexity |
|---|---|
| Building Adjacency List | O(V + E) |
| Priority Queue Push | O(log E) |
| Priority Queue Pop | O(log E) |
| Processing Edges | O(E log E) |

### Overall Time Complexity

Using an adjacency list and binary Min Heap:

\[
\boxed{O((V+E)\log E)}
\]

For a connected undirected graph, this is commonly expressed as:

\[
\boxed{O(E\log V)}
\]

### Space Complexity

\[
\boxed{O(V+E)}
\]

- Adjacency List = O(V + E)
- Visited Array = O(V)
- Priority Queue = O(E) in the worst case

---

## 10. Prim's Algorithm vs Kruskal's Algorithm

Both algorithms solve the Minimum Spanning Tree problem, but their approaches are different.

| Comparison | Prim's Algorithm | Kruskal's Algorithm |
|---|---|---|
| Approach | Greedy | Greedy |
| Starting Point | Any vertex | No starting vertex |
| Selection | Minimum edge connecting MST to an unvisited vertex | Globally smallest available edge |
| Data Structure | Priority Queue | DSU / Union-Find |
| Graph Representation | Usually Adjacency List | Usually Edge List |
| Cycle Handling | Visited Array | DSU |
| Time Complexity | O(E log V) | O(E log E) |
| Growth | Vertex by vertex | Edge by edge |
| Disconnected Graph | Produces a forest if run for every component | Produces a Minimum Spanning Forest |

### When Should We Use Prim's Algorithm?

Prim's Algorithm is useful when:

- We want to grow an MST from a starting vertex.
- The graph is represented using an adjacency list.
- We want to use a Min Heap for efficient edge selection.

### When Should We Use Kruskal's Algorithm?

Kruskal's Algorithm is useful when:

- We have an edge list.
- We want to process edges in sorted order.
- We want to use DSU for cycle detection.

---

## 11. Common Interview Questions

### Q1. Why is Prim's Algorithm called a Greedy Algorithm?

Because it always selects the minimum-weight edge connecting the current MST to an unvisited vertex.

### Q2. Why do we use a Priority Queue?

To efficiently retrieve the minimum-weight candidate edge.

### Q3. Why do we use a Visited Array?

To ensure that a vertex is not added to the MST more than once and to prevent cycles.

### Q4. What is the role of the starting vertex?

The starting vertex initializes the MST. Prim's Algorithm can start from any vertex in a connected graph.

### Q5. How many edges does an MST contain?

Exactly `V - 1` edges.

### Q6. Can Prim's Algorithm produce multiple MSTs?

Yes. If multiple edges have equal weights, different selections can produce different MSTs with the same minimum total weight.

### Q7. What happens if the graph is disconnected?

A single MST covering all vertices does not exist. Running Prim's Algorithm from each unvisited component can produce a Minimum Spanning Forest.

### Q8. Does Prim's Algorithm use DSU?

No. The standard implementation uses a Visited Array and Priority Queue instead of DSU.

### Q9. What is the difference between a Min Heap and a Max Heap?

- Min Heap: The smallest element has the highest priority.
- Max Heap: The largest element has the highest priority.

Prim's Algorithm uses a Min Heap.

### Q10. What is the difference between Prim's and Dijkstra's Algorithm?

Both can use a Priority Queue, but their purposes are different.

- Prim's Algorithm finds a Minimum Spanning Tree.
- Dijkstra's Algorithm finds shortest paths from a source vertex.

Prim's Algorithm selects the minimum edge connecting the MST to a new vertex, whereas Dijkstra's Algorithm selects the minimum accumulated distance from the source.

---

## 12. Quick Revision

Remember these steps to understand Prim's Algorithm:

```text
1. Select a starting vertex.

2. Mark it as visited.

3. Push its adjacent edges into a Min Heap.

4. Pick the minimum-weight edge.

5. Check whether the destination vertex
   is already visited.

6. If not visited:
      Include the edge.
      Mark the vertex as visited.
      Push its adjacent edges into the Min Heap.

7. Repeat until all vertices are included.

8. Stop when V - 1 edges are selected.
```

### One-Line Summary

**Prim's Algorithm = Starting Vertex + Greedy Selection + Priority Queue + Visited Array.**

### Important Concepts to Remember

| Concept | Purpose |
|---|---|
| MST | Connect all vertices with minimum total weight |
| Greedy Algorithm | Select the minimum available connecting edge |
| Starting Vertex | Initialize the MST |
| Priority Queue | Retrieve the minimum-weight candidate |
| Min Heap | Maintain minimum priority |
| Visited Array | Track included vertices |
| V - 1 | Required number of MST edges |

---

## 13. Practice Problems

After understanding Prim's Algorithm, practice these problems:

1. [Min Cost to Connect All Points - LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/)
2. [Minimum Spanning Tree - GeeksforGeeks](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)
3. [Connecting Cities With Minimum Cost - LeetCode 1135](https://leetcode.com/problems/connecting-cities-with-minimum-cost/)

**Learning Goal:** Understand how Greedy Algorithms, Priority Queues, and Visited Arrays work together to solve Minimum Spanning Tree problems.