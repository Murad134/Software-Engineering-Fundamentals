# Minimum Spanning Tree (MST) — Prim's and Kruskal's Algorithms

# Part 1: English

# 1. What is a Minimum Spanning Tree (MST)?

A **Minimum Spanning Tree (MST)** is a subset of edges in a connected, weighted, undirected graph that:

1. Connects all vertices.
2. Contains no cycle.
3. Has exactly `V - 1` edges.
4. Has the minimum possible total edge weight.

Where:
- `V` = Number of vertices.
- `E` = Number of edges.

### Example

Consider this weighted undirected graph:

```mermaid
graph TD
    A((0)) ---|5| B((1))
    A ---|1| C((2))
    B ---|3| C
```

Possible spanning trees:

| Selected Edges | Total Weight |
|---|---:|
| (0-1), (0-2) | 5 + 1 = 6 |
| (0-1), (1-2) | 5 + 3 = 8 |
| (0-2), (1-2) | 1 + 3 = 4 |

The minimum total weight is `4`.

Therefore, the MST contains:

```text
0 -- 2 = 1
2 -- 1 = 3

Total MST Weight = 4
```

### MST Diagram

```mermaid
graph TD
    A((0)) ---|1| C((2))
    C ---|3| B((1))
```

**Important:** An MST is not necessarily the shortest path from one source vertex to all other vertices. It minimizes the total weight of the entire spanning tree.

---

# 2. Properties of MST

Remember these properties:

- An MST contains exactly `V - 1` edges.
- An MST contains no cycles.
- Every vertex must be connected.
- A connected weighted undirected graph has at least one MST.
- An MST may not be unique if multiple edges have the same weights.
- If all edge weights are distinct, the MST is unique.

---

# 3. Prim's Algorithm

## 3.1 What is Prim's Algorithm?

Prim's Algorithm is a Greedy Algorithm used to find the Minimum Spanning Tree of a connected, weighted, undirected graph.

It starts from any vertex and gradually builds the MST by selecting the minimum-weight edge that connects:

- A vertex already included in the MST.
- A vertex not yet included in the MST.

It continues until all vertices are included.

### Real-World Examples

- Designing computer network connections.
- Connecting cities with minimum total cable cost.
- Electrical grid design.
- Building communication networks.

## 3.2 Understand the Input

Consider this graph:

```cpp
vector<vector<vector<int>>> adj = {
    {{1, 5}, {2, 1}},
    {{0, 5}, {2, 3}},
    {{0, 1}, {1, 3}}
};
```

The adjacency list represents:

```text
adj[0] = {{1, 5}, {2, 1}}
adj[1] = {{0, 5}, {2, 3}}
adj[2] = {{0, 1}, {1, 3}}
```

Each entry means:

```cpp
{neighbor, weight}
```

### 3.3 Draw the Graph

```mermaid
graph TD
    N0((0)) ---|5| N1((1))
    N0 ---|1| N2((2))
    N1 ---|3| N2
```

Edges:

| Edge | Weight |
|---|---:|
| 0 - 1 | 5 |
| 0 - 2 | 1 |
| 1 - 2 | 3 |

Our goal is to select edges that connect all vertices with minimum total weight.

## 3.4 Main Concept of Prim's Algorithm

Prim's Algorithm uses three important components.

### A. Priority Queue (Min Heap)

We use a Min Heap to select the smallest available edge weight.

```cpp
priority_queue<
    pair<int, int>,
    vector<pair<int, int>>,
    greater<pair<int, int>>
> pq;
```

We store:

```cpp
{weight, vertex}
```

For example:

```cpp
pq.push({1, 2});
```

Meaning:

- Edge weight = `1`
- Destination vertex = `2`

The smallest weight is always extracted first.

### B. Visited Array

We use a visited array to track which vertices have already been included in the MST.

```cpp
vector<bool> visited(V, false);
```

Initially:

```text
visited = [false, false, false]
```

When a vertex is added to the MST:

```cpp
visited[u] = true;
```

### C. Result Variable

We maintain a variable to calculate the total MST weight.

```cpp
int res = 0;
```

Whenever a new vertex is included in the MST, we add its connecting edge weight:

```cpp
res += wt;
```

The starting vertex has weight `0`, so it does not increase the result.

---

## 3.5 Prim's Algorithm — Step-by-Step Approach

1. Create a Min Heap.
2. Create a `visited[]` array and initialize all vertices as unvisited.
3. Initialize `res = 0`.
4. Start from vertex `0` and insert `{0, 0}` into the Min Heap.
5. While the Priority Queue is not empty:
   - Extract the minimum-weight entry.
   - Get its weight and vertex.
   - If the vertex is already visited, skip it.
   - Otherwise, mark it as visited.
   - Add its weight to `res`.
   - Visit all adjacent vertices.
   - If an adjacent vertex is not visited, push its `{weight, vertex}` into the Min Heap.
6. Return `res`.

### Algorithm Flow

```mermaid
flowchart TD
    A["Start"] --> B["Initialize visited[] = false"]
    B --> C["Set res = 0"]
    C --> D["Push {0, 0} into Min Heap"]
    D --> E{"Is Min Heap empty?"}
    E -->|No| F["Extract minimum {weight, vertex}"]
    F --> G{"Is vertex already visited?"}
    G -->|Yes| E
    G -->|No| H["Mark vertex as visited"]
    H --> I["Add weight to res"]
    I --> J["Visit adjacent vertices"]
    J --> K["Push unvisited neighbors into Min Heap"]
    K --> E
    E -->|Yes| L["Return res"]
```

---

## 3.6 Prim's Algorithm — Complete Dry Run

Starting vertex:

```cpp
src = 0;
```

Initial state:

```text
visited = [false, false, false]
res = 0
pq = {}
```

### Step 1: Start from Vertex 0

Insert:

```cpp
pq.push({0, 0});
```

Min Heap:

```text
{0, 0}
```

Extract:

```text
{0, 0}
```

Vertex `0` is not visited.

So:

```text
visited = [true, false, false]
res = 0
```

Neighbors of vertex `0`:

```text
(1, 5), (2, 1)
```

Both are unvisited, so push:

```text
{5, 1}
{1, 2}
```

Min Heap:

```text
{1, 2}
{5, 1}
```

### Step 2: Process Vertex 2

Extract the smallest weight:

```text
{1, 2}
```

Vertex `2` is not visited.

Mark it visited:

```text
visited = [true, false, true]
```

Add its weight:

```text
res = 0 + 1 = 1
```

Neighbors of vertex `2`:

```text
(0, 1), (1, 3)
```

- Vertex `0` is already visited. Skip it.
- Vertex `1` is unvisited. Push `{3, 1}`.

Min Heap:

```text
{3, 1}
{5, 1}
```

### Step 3: Process Vertex 1

Extract:

```text
{3, 1}
```

Vertex `1` is not visited.

Mark it visited:

```text
visited = [true, true, true]
```

Add its weight:

```text
res = 1 + 3 = 4
```

Neighbors of vertex `1`:

```text
(0, 5), (2, 3)
```

Both vertices are already visited, so no new entries are added.

Min Heap:

```text
{5, 1}
```

### Step 4: Skip the Outdated Entry

Extract:

```text
{5, 1}
```

But vertex `1` is already visited.

So skip it:

```cpp
if (visited[u])
    continue;
```

The Min Heap becomes empty.

Stop the algorithm.

### Final Result

```text
MST Weight = 4
```

Selected MST edges:

```text
0 -- 2 = 1
2 -- 1 = 3
```

### Complete Dry Run Summary

| Step | Extracted (Weight, Vertex) | Action | Visited | Result |
|---|---|---|---|---:|
| Initial | — | Insert (0, 0) | F, F, F | 0 |
| 1 | (0, 0) | Add neighbors 1 and 2 | T, F, F | 0 |
| 2 | (1, 2) | Add edge 0-2; push 1 | T, F, T | 1 |
| 3 | (3, 1) | Add edge 2-1 | T, T, T | 4 |
| 4 | (5, 1) | Already visited; skip | T, T, T | 4 |

---

## 3.7 Prim's Algorithm — C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

int primMST(vector<vector<vector<int>>> &adj) {

    int V = adj.size();

    // Min Heap: {weight, vertex}
    priority_queue<
        pair<int, int>,
        vector<pair<int, int>>,
        greater<pair<int, int>>
    > pq;

    // Track vertices included in MST
    vector<bool> visited(V, false);

    int res = 0;

    // Start from vertex 0
    pq.push({0, 0});

    while (!pq.empty()) {

        auto p = pq.top();
        pq.pop();

        int wt = p.first;
        int u = p.second;

        // Skip already visited vertices
        if (visited[u]) {
            continue;
        }

        // Include vertex in MST
        visited[u] = true;

        // Add selected edge weight
        res += wt;

        // Explore adjacent vertices
        for (auto &edge : adj[u]) {

            int v = edge[0];
            int weight = edge[1];

            if (!visited[v]) {
                pq.push({weight, v});
            }
        }
    }

    return res;
}

int main() {

    int V = 3;

    vector<vector<vector<int>>> adj(V);

    adj[0].push_back({1, 5});
    adj[1].push_back({0, 5});

    adj[0].push_back({2, 1});
    adj[2].push_back({0, 1});

    adj[1].push_back({2, 3});
    adj[2].push_back({1, 3});

    cout << primMST(adj) << endl;

    return 0;
}
```

### Output

```text
4
```

**Important:** This implementation assumes the graph is connected. For a disconnected graph, it only calculates the weight of the component reachable from vertex `0`, not a spanning tree of the entire graph.

## 3.8 How Does Prim's Algorithm Work?

Prim's Algorithm is based on the **Cut Property**.

A cut divides the vertices of a graph into two groups:

- Vertices already included in the MST.
- Vertices not yet included in the MST.

The minimum-weight edge crossing that cut is safe to add to an MST.

By repeatedly selecting such an edge, Prim's Algorithm builds a minimum spanning tree.

### Time and Space Complexity

| Complexity | Value |
|---|---|
| Time Complexity | \(O((V+E)\log V)\) |
| Auxiliary Space | \(O(V+E)\) |

Where:
- `V` = Number of vertices.
- `E` = Number of edges.

---

# 4. Kruskal's Algorithm

## 4.1 What is Kruskal's Algorithm?

Kruskal's Algorithm is another Greedy Algorithm used to find the Minimum Spanning Tree of a connected, weighted, undirected graph.

Unlike Prim's Algorithm, Kruskal's Algorithm does not start from a particular vertex.

Instead, it:

1. Sorts all edges by weight.
2. Selects the smallest-weight edge.
3. Checks whether adding that edge creates a cycle.
4. Adds the edge if it does not create a cycle.
5. Repeats until exactly `V - 1` edges have been selected.

Kruskal's Algorithm uses **Disjoint Set Union (DSU)** to detect cycles efficiently.

---

## 4.2 Understand the Input

Consider this graph:

```cpp
vector<vector<int>> edges = {
    {0, 1, 10},
    {1, 3, 15},
    {2, 3, 4},
    {2, 0, 6},
    {0, 3, 5}
};
```

Each edge contains:

```cpp
{source, destination, weight}
```

For example:

```cpp
{0, 1, 10}
```

Means:

- Source = `0`
- Destination = `1`
- Weight = `10`

### Draw the Graph

```mermaid
graph TD
    N0((0)) ---|10| N1((1))
    N1 ---|15| N3((3))
    N2((2)) ---|4| N3
    N2 ---|6| N0
    N0 ---|5| N3
```

Our task is to find the MST with minimum total weight.

---

## 4.3 Main Concept of Kruskal's Algorithm

Kruskal's Algorithm uses three important concepts.

### A. Edge Sorting

First, sort all edges in ascending order of weight.

Original edges:

| Edge | Weight |
|---|---:|
| 0 - 1 | 10 |
| 1 - 3 | 15 |
| 2 - 3 | 4 |
| 2 - 0 | 6 |
| 0 - 3 | 5 |

After sorting:

| Order | Edge | Weight |
|---|---|---:|
| 1 | 2 - 3 | 4 |
| 2 | 0 - 3 | 5 |
| 3 | 0 - 2 | 6 |
| 4 | 0 - 1 | 10 |
| 5 | 1 - 3 | 15 |

### B. Disjoint Set Union (DSU)

DSU is a data structure that maintains a collection of disjoint (non-overlapping) sets.

It supports two important operations:

**1. Find**

Finds the representative (root) of the set containing a vertex.

```cpp
int find(int x);
```

**2. Union**

Combines two different sets into one set.

```cpp
void unite(int x, int y);
```

Why do we need DSU?

Because Kruskal must check whether an edge creates a cycle before adding it to the MST.

If both endpoints belong to the same set, adding that edge creates a cycle.

If they belong to different sets, the edge can be added safely.

### C. Cycle Detection

Suppose we want to add:

```text
0 -- 2
```

Before adding it, check:

```cpp
if (dsu.find(0) != dsu.find(2))
```

If true:

- No cycle will be created.
- Add the edge.
- Merge the two sets.

Otherwise:

- A cycle would be created.
- Skip the edge.

---

## 4.4 DSU — Understand with an Example

Initially, every vertex belongs to its own set.

```text
{0} {1} {2} {3}
```

Parent array:

```text
parent = [0, 1, 2, 3]
```

Now perform:

```cpp
unite(2, 3);
```

The sets become:

```text
{0} {1} {2, 3}
```

Now perform:

```cpp
unite(0, 3);
```

The sets become:

```text
{0, 2, 3} {1}
```

Now:

```cpp
find(0) == find(2)
find(0) == find(3)
```

All three vertices belong to the same connected component.

If we try to add edge `(0, 2)`, DSU detects that both endpoints are already in the same set.

Therefore, we skip that edge to avoid a cycle.

---

## 4.5 Kruskal's Algorithm — Step-by-Step Approach

1. Create a list of all edges.
2. Sort the edges in ascending order of weight.
3. Initialize DSU with `V` separate sets.
4. Initialize:
   - `cost = 0`
   - `count = 0`
5. Traverse the sorted edges:
   - Extract source, destination, and weight.
   - Check whether both endpoints belong to different sets.
   - If they belong to different sets:
     - Add the edge to the MST.
     - Add its weight to `cost`.
     - Merge both sets using DSU.
     - Increment `count`.
   - Otherwise, skip the edge because it creates a cycle.
6. Stop when `count == V - 1`.
7. Return `cost`.

### Algorithm Flow

```mermaid
flowchart TD
    A["Start"] --> B["Sort all edges by weight"]
    B --> C["Initialize DSU"]
    C --> D["Set cost = 0, count = 0"]
    D --> E{"More edges available?"}
    E -->|Yes| F["Select smallest remaining edge"]
    F --> G{"Are endpoints in different sets?"}
    G -->|Yes| H["Add edge to MST"]
    H --> I["Union both sets"]
    I --> J["Add weight to cost; count++"]
    J --> K{"count == V - 1?"}
    K -->|Yes| M["Return cost"]
    K -->|No| E
    G -->|No| E
    E -->|No| L{"count == V - 1?"}
    L -->|Yes| M
    L -->|No| N["Graph is disconnected: no MST"]
```

---

## 4.6 Kruskal's Algorithm — Complete Dry Run

Input edges:

```text
(0, 1, 10)
(1, 3, 15)
(2, 3, 4)
(2, 0, 6)
(0, 3, 5)
```

### Step 1: Sort Edges

After sorting:

```text
(2, 3, 4)
(0, 3, 5)
(0, 2, 6)
(0, 1, 10)
(1, 3, 15)
```

Initially:

```text
cost = 0
count = 0

Sets = {0} {1} {2} {3}
```

### Step 2: Select Edge (2, 3)

Weight:

```text
4
```

Check:

```cpp
find(2) != find(3)
```

Both vertices belong to different sets.

So, add the edge:

```text
2 -- 3 = 4
```

Merge the sets:

```cpp
unite(2, 3);
```

Now:

```text
Sets = {0} {1} {2, 3}

cost = 4
count = 1
```

### Step 3: Select Edge (0, 3)

Weight:

```text
5
```

Check:

```cpp
find(0) != find(3)
```

They belong to different sets.

Add the edge:

```text
0 -- 3 = 5
```

Merge the sets.

Now:

```text
Sets = {0, 2, 3} {1}

cost = 4 + 5 = 9
count = 2
```

### Step 4: Select Edge (0, 2)

Weight:

```text
6
```

Check:

```cpp
find(0) == find(2)
```

Both vertices already belong to the same set.

If we add this edge, a cycle will be created.

So, skip it.

```text
cost = 9
count = 2
```

### Step 5: Select Edge (0, 1)

Weight:

```text
10
```

Check:

```cpp
find(0) != find(1)
```

They belong to different sets.

Add the edge:

```text
0 -- 1 = 10
```

Merge both sets.

Now:

```text
Sets = {0, 1, 2, 3}

cost = 9 + 10 = 19
count = 3
```

Since:

```text
count = V - 1

3 = 4 - 1
```

We have selected the required number of edges.

Stop the algorithm.

### Final MST

Selected edges:

```text
2 -- 3 = 4
0 -- 3 = 5
0 -- 1 = 10
```

MST Diagram:

```mermaid
graph TD
    N2((2)) ---|4| N3((3))
    N3 ---|5| N0((0))
    N0 ---|10| N1((1))
```

Final cost:

```text
MST Weight = 4 + 5 + 10 = 19
```

### Complete Dry Run Summary

| Step | Edge | Weight | Decision | Cost | Selected Edges |
|---|---|---:|---|---:|---:|
| 1 | 2 - 3 | 4 | Include | 4 | 1 |
| 2 | 0 - 3 | 5 | Include | 9 | 2 |
| 3 | 0 - 2 | 6 | Skip (cycle) | 9 | 2 |
| 4 | 0 - 1 | 10 | Include | 19 | 3 |

Stop because `V - 1 = 3` edges have been selected.

---

## 4.7 Kruskal's Algorithm — C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

class DSU {

    vector<int> parent, rank;

public:

    DSU(int n) {

        parent.resize(n);
        rank.resize(n, 0);

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    // Find with Path Compression
    int find(int x) {

        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }

        return parent[x];
    }

    // Union by Rank
    void unite(int x, int y) {

        int s1 = find(x);
        int s2 = find(y);

        if (s1 == s2) {
            return;
        }

        if (rank[s1] < rank[s2]) {
            parent[s1] = s2;
        }
        else if (rank[s1] > rank[s2]) {
            parent[s2] = s1;
        }
        else {
            parent[s2] = s1;
            rank[s1]++;
        }
    }
};

int kruskalsMST(int V, vector<vector<int>>& edges) {

    // Sort edges by weight
    sort(edges.begin(), edges.end(),
        [](const vector<int>& a, const vector<int>& b) {
            return a[2] < b[2];
        }
    );

    DSU dsu(V);

    int cost = 0;
    int count = 0;

    for (auto &e : edges) {

        int u = e[0];
        int v = e[1];
        int w = e[2];

        // Check whether adding this edge creates a cycle
        if (dsu.find(u) != dsu.find(v)) {

            // Include edge in MST
            dsu.unite(u, v);

            cost += w;
            count++;

            // MST must contain exactly V - 1 edges
            if (count == V - 1) {
                break;
            }
        }
    }

    // A disconnected graph has no spanning tree
    if (count != V - 1) {
        return -1;
    }

    return cost;
}

int main() {

    int V = 4;

    vector<vector<int>> edges = {
        {0, 1, 10},
        {1, 3, 15},
        {2, 3, 4},
        {2, 0, 6},
        {0, 3, 5}
    };

    cout << "Minimum MST Weight: "
         << kruskalsMST(V, edges) << endl;

    return 0;
}
```

### Output

```text
Minimum MST Weight: 19
```

### Understand Important Code Parts

**1. Why sort edges?**

```cpp
sort(edges.begin(), edges.end(),
    [](const vector<int>& a, const vector<int>& b) {
        return a[2] < b[2];
    }
);
```

We always want to consider the smallest-weight edge first.

**2. Why use DSU?**

```cpp
if (dsu.find(u) != dsu.find(v))
```

This checks whether the two endpoints belong to different connected components.

If they belong to the same component, adding the edge would create a cycle.

**3. Why use Union?**

```cpp
dsu.unite(u, v);
```

After selecting an edge, both endpoints must belong to the same set.

**4. Why stop at `V - 1` edges?**

```cpp
if (count == V - 1) {
    break;
}
```

A spanning tree with `V` vertices always has exactly `V - 1` edges.

---

## 4.8 Path Compression and Union by Rank

DSU uses two optimizations.

### Path Compression

During `find()`, make each visited node point directly to the root.

This reduces the height of the DSU tree.

### Union by Rank

When combining two sets, attach the smaller-rank tree below the larger-rank tree.

This helps keep the DSU tree shallow.

With both optimizations, DSU operations have nearly constant amortized time:

\[
O(\alpha(V))
\]

Here, `α(V)` is the inverse Ackermann function.

---

## 4.9 Time and Space Complexity

Let:
- `V` = Number of vertices.
- `E` = Number of edges.

| Complexity | Value | Explanation |
|---|---|---|
| Sorting | \(O(E\log E)\) | Sort all edges by weight. |
| DSU Operations | \(O(E\alpha(V))\) | Find and Union operations. |
| Total Time | \(O(E\log E)\) | Sorting dominates. |
| Auxiliary Space | \(O(V)\) | DSU parent and rank arrays. |

If the input edge list is also counted as stored space, total storage is `O(V + E)`.

---

# 5. Prim's vs Kruskal's Algorithm

| Parameters | Prim's Algorithm | Kruskal's Algorithm |
|---|---|---|
| **Approach** | Grows the MST from a starting vertex. | Builds the MST by selecting edges in sorted order. |
| **Starting Point** | Starts from any vertex. | No starting vertex required. |
| **Main Data Structure** | Priority Queue (Min Heap). | Disjoint Set Union (DSU). |
| **Selection** | Minimum edge connecting the current MST to an outside vertex. | Minimum-weight edge that does not create a cycle. |
| **Cycle Detection** | Uses visited vertices to avoid adding an already included vertex. | Uses DSU to detect cycles. |
| **Graph Representation** | Commonly uses an adjacency list. | Commonly uses an edge list. |
| **Time Complexity** | \(O((V+E)\log V)\) | \(O(E\log E)\) |
| **Best Suited For** | Often convenient for dense graphs with an adjacency matrix or adjacency list with a heap. | Often convenient for sparse graphs with an edge list. |
| **Disconnected Graph** | A single run from one source only covers its connected component. | Returns a minimum spanning forest if all edges are processed. |
| **MST Result** | Minimum spanning tree. | Minimum spanning tree. |

### Important Difference

**Prim's Algorithm:**

```text
Start from a vertex
       ↓
Choose minimum connecting edge
       ↓
Add a new vertex
       ↓
Repeat until all vertices are included
```

**Kruskal's Algorithm:**

```text
Sort all edges
       ↓
Choose smallest edge
       ↓
Check cycle using DSU
       ↓
Include or skip edge
       ↓
Stop after V - 1 selected edges
```

---

# 6. Prim's vs Kruskal's vs Dijkstra's

These three algorithms are commonly asked in graph interviews, but they solve different problems.

| Parameters | Prim's | Kruskal's | Dijkstra's |
|---|---|---|---|
| **Purpose** | Minimum Spanning Tree | Minimum Spanning Tree | Single-Source Shortest Paths |
| **Main Goal** | Minimize total weight of selected edges. | Minimize total weight of selected edges. | Minimize distance from one source to every reachable vertex. |
| **Algorithm Type** | Greedy | Greedy | Greedy |
| **Main Data Structure** | Min Heap | DSU + Sorting | Min Heap |
| **Negative Weights** | Can handle negative edge weights. | Can handle negative edge weights. | Cannot guarantee correct results with negative edge weights. |
| **Result** | MST | MST | Distance array |

### Remember the Difference

- **Dijkstra:** Find the shortest distance from a source to other vertices.
- **Prim:** Connect all vertices with minimum total edge weight.
- **Kruskal:** Connect all vertices with minimum total edge weight using sorted edges and DSU.

---

# 7. Important Interview Questions

### MST Fundamentals

1. What is a Minimum Spanning Tree?
2. What are the properties of an MST?
3. Why does an MST contain exactly `V - 1` edges?
4. Can a graph have multiple MSTs?
5. What is the difference between a spanning tree and a minimum spanning tree?
6. Can an MST contain negative edge weights?

### Prim's Algorithm

1. What is Prim's Algorithm?
2. Why is Prim's Algorithm Greedy?
3. Why do we use a Priority Queue?
4. Why do we maintain a visited array?
5. Why do we skip an already visited vertex?
6. What is the Cut Property?
7. What happens if the graph is disconnected?

### Kruskal's Algorithm

1. What is Kruskal's Algorithm?
2. Why do we sort edges?
3. What is DSU?
4. What are Find and Union operations?
5. What is Path Compression?
6. What is Union by Rank?
7. How does DSU detect a cycle?
8. Why do we stop after `V - 1` edges?

### Comparison

1. What is the difference between Prim's and Kruskal's Algorithms?
2. When would you choose Prim over Kruskal?
3. What is the difference between MST and Shortest Path?
4. What is the difference between Prim's, Kruskal's, and Dijkstra's Algorithms?

---

# 8. Practice Problems

Practice these concepts after understanding the dry runs:

1. [Min Cost to Connect All Points — LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/)
2. [Connecting Cities With Minimum Cost — LeetCode 1135](https://leetcode.com/problems/connecting-cities-with-minimum-cost/)
3. [Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree — LeetCode 1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/)
4. [Optimize Water Distribution in a Village — LeetCode 1168](https://leetcode.com/problems/optimize-water-distribution-in-a-village/)

---

# Part 2: বাংলা (Bangla)

# ১. Minimum Spanning Tree (MST) কী?

Minimum Spanning Tree হলো একটি Connected, Weighted, Undirected Graph-এর এমন একটি Subset of Edges, যেটি:

1. Graph-এর সব Vertex-কে Connect করে।
2. কোনো Cycle তৈরি করে না।
3. মোট `V - 1` টি Edge থাকে।
4. সব সম্ভাব্য Spanning Tree-এর মধ্যে Total Weight সবচেয়ে কম হয়।

যেমন:

```mermaid
graph TD
    A((0)) ---|5| B((1))
    A ---|1| C((2))
    B ---|3| C
```

এখানে তিনটি সম্ভাব্য Spanning Tree:

| Selected Edges | Total Weight |
|---|---:|
| 0-1, 0-2 | 6 |
| 0-1, 1-2 | 8 |
| 0-2, 1-2 | 4 |

সুতরাং Minimum Weight হলো `4`।

MST:

```mermaid
graph TD
    A((0)) ---|1| C((2))
    C ---|3| B((1))
```

মনে রাখবে, MST এবং Shortest Path এক জিনিস নয়।

- MST পুরো Graph Connect করার Total Edge Weight কমায়।
- Shortest Path একটি Source থেকে অন্য Vertex-এ যাওয়ার Distance কমায়।

---

# ২. MST-এর গুরুত্বপূর্ণ বৈশিষ্ট্য

- MST-তে সব Vertex Connected থাকবে।
- কোনো Cycle থাকবে না।
- মোট Edge সংখ্যা হবে `V - 1`।
- একই Graph-এর একাধিক MST থাকতে পারে।
- সব Edge Weight আলাদা হলে MST Unique হয়।

---

# ৩. Prim's Algorithm

## ৩.১ Prim's Algorithm কী?

Prim's Algorithm একটি Greedy Algorithm, যা Weighted Undirected Connected Graph থেকে Minimum Spanning Tree তৈরি করে।

এটি যেকোনো একটি Vertex থেকে শুরু করে।

তারপর প্রতিবার এমন একটি Minimum Weight Edge নির্বাচন করে, যেটি:

- আগে থেকে MST-তে থাকা Vertex-এর সাথে যুক্ত।
- MST-তে এখনো যুক্ত হয়নি এমন একটি নতুন Vertex-কে Connect করে।

এভাবে সব Vertex MST-তে যুক্ত হওয়া পর্যন্ত কাজ চলতে থাকে।

## ৩.২ Input বুঝি

```cpp
vector<vector<vector<int>>> adj = {
    {{1, 5}, {2, 1}},
    {{0, 5}, {2, 3}},
    {{0, 1}, {1, 3}}
};
```

প্রতিটি Entry:

```cpp
{neighbor, weight}
```

Graph:

```mermaid
graph TD
    N0((0)) ---|5| N1((1))
    N0 ---|1| N2((2))
    N1 ---|3| N2
```

আমাদের কাজ হলো সব Vertex Connect করে সবচেয়ে কম Total Weight বের করা।

## ৩.৩ Prim's Algorithm-এর তিনটি গুরুত্বপূর্ণ বিষয়

### A. Priority Queue

প্রতিবার সবচেয়ে ছোট Weight-এর Edge নির্বাচন করার জন্য Min Heap ব্যবহার করি।

```cpp
priority_queue<
    pair<int, int>,
    vector<pair<int, int>>,
    greater<pair<int, int>>
> pq;
```

এখানে Store করি:

```cpp
{weight, vertex}
```

যেমন:

```cpp
pq.push({1, 2});
```

অর্থাৎ Weight `1` দিয়ে Vertex `2`-তে যাওয়া যাবে।

### B. Visited Array

কোন Vertex MST-তে যুক্ত হয়েছে, সেটি Track করার জন্য:

```cpp
vector<bool> visited(V, false);
```

প্রথমে:

```text
visited = [false, false, false]
```

কোনো Vertex MST-তে যুক্ত হলে:

```cpp
visited[u] = true;
```

### C. Result Variable

MST-এর Total Weight রাখার জন্য:

```cpp
int res = 0;
```

প্রতিবার নতুন Vertex MST-তে যুক্ত হলে তার Edge Weight যোগ করব:

```cpp
res += wt;
```

---

## ৩.৪ Prim's Algorithm-এর ধাপ

1. Min Heap তৈরি করব।
2. `visited[]` Array তৈরি করব এবং সব Vertex `false` রাখব।
3. `res = 0` সেট করব।
4. Vertex `0` থেকে শুরু করব এবং `{0, 0}` Min Heap-এ Push করব।
5. যতক্ষণ Min Heap খালি না হবে:
   - সবচেয়ে ছোট Weight-এর Entry বের করব।
   - Vertex আগে Visit করা থাকলে Skip করব।
   - না হলে Vertex-কে Visited করব।
   - তার Weight `res`-এর সাথে যোগ করব।
   - সব Neighbor Visit করব।
   - যেসব Neighbor Visited নয়, সেগুলো Min Heap-এ Push করব।
6. Min Heap খালি হলে `res` Return করব।

## ৩.৫ Prim's Algorithm Dry Run

Initial:

```text
visited = [false, false, false]
res = 0
pq = {}
```

### Step 1: Vertex 0 থেকে শুরু

```cpp
pq.push({0, 0});
```

Extract:

```text
{0, 0}
```

Vertex `0` Visited করি।

```text
visited = [true, false, false]
res = 0
```

Vertex `0`-এর Neighbor:

```text
(1, 5), (2, 1)
```

দুটিই Unvisited।

তাই Push করি:

```text
{5, 1}
{1, 2}
```

### Step 2: Vertex 2 Process করি

Min Heap থেকে সবচেয়ে ছোট Weight:

```text
{1, 2}
```

Vertex `2` Visited করি।

```text
visited = [true, false, true]
```

Result:

```text
res = 0 + 1 = 1
```

Vertex `2`-এর Neighbor:

```text
(0, 1), (1, 3)
```

- Vertex `0` আগে থেকেই Visited।
- Vertex `1` এখনো Unvisited।

তাই `{3, 1}` Push করি।

Min Heap:

```text
{3, 1}
{5, 1}
```

### Step 3: Vertex 1 Process করি

Extract:

```text
{3, 1}
```

Vertex `1` Visited করি।

```text
visited = [true, true, true]
```

Result:

```text
res = 1 + 3 = 4
```

Vertex `1`-এর সব Neighbor আগে থেকেই Visited।

### Step 4: Duplicate Entry Skip করি

Extract:

```text
{5, 1}
```

কিন্তু Vertex `1` আগেই Visited হয়েছে।

তাই Skip:

```cpp
if (visited[u])
    continue;
```

Min Heap খালি।

Algorithm শেষ।

Final Result:

```text
MST Weight = 4
```

Selected Edges:

```text
0 -- 2 = 1
2 -- 1 = 3
```

## ৩.৬ Prim's Algorithm C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int primMST(vector<vector<vector<int>>> &adj) {

    int V = adj.size();

    priority_queue<
        pair<int, int>,
        vector<pair<int, int>>,
        greater<pair<int, int>>
    > pq;

    vector<bool> visited(V, false);

    int res = 0;

    pq.push({0, 0});

    while (!pq.empty()) {

        auto p = pq.top();
        pq.pop();

        int wt = p.first;
        int u = p.second;

        if (visited[u]) {
            continue;
        }

        visited[u] = true;

        res += wt;

        for (auto &edge : adj[u]) {

            int v = edge[0];
            int weight = edge[1];

            if (!visited[v]) {
                pq.push({weight, v});
            }
        }
    }

    return res;
}

int main() {

    int V = 3;

    vector<vector<vector<int>>> adj(V);

    adj[0].push_back({1, 5});
    adj[1].push_back({0, 5});

    adj[0].push_back({2, 1});
    adj[2].push_back({0, 1});

    adj[1].push_back({2, 3});
    adj[2].push_back({1, 3});

    cout << primMST(adj) << endl;

    return 0;
}
```

Output:

```text
4
```

**মনে রাখবে:** এই Code ধরে নেয় Graph Connected। Disconnected Graph হলে Vertex `0` থেকে শুধু তার Connected Component-এর Weight পাওয়া যাবে।

## ৩.৭ Prim's Algorithm কীভাবে কাজ করে?

Prim's Algorithm-এর মূল ভিত্তি হলো **Cut Property**।

Graph-কে দুটি Group-এ ভাগ করি:

- একটি Group-এ MST-তে যুক্ত Vertex থাকবে।
- অন্য Group-এ এখনো যুক্ত হয়নি এমন Vertex থাকবে।

এই দুটি Group-এর মধ্যে সবচেয়ে কম Weight-এর Edge নির্বাচন করা যায়।

এভাবে প্রতিবার একটি নতুন Vertex MST-তে যুক্ত হয়।

## ৩.৮ Complexity

| Complexity | Value |
|---|---|
| Time Complexity | \(O((V+E)\log V)\) |
| Auxiliary Space | \(O(V+E)\) |

---

# ৪. Kruskal's Algorithm

## ৪.১ Kruskal's Algorithm কী?

Kruskal's Algorithm-ও একটি Greedy Algorithm, যা Minimum Spanning Tree বের করতে ব্যবহার করা হয়।

Prim's Algorithm-এর মতো নির্দিষ্ট Vertex থেকে শুরু করে না।

বরং:

1. প্রথমে সব Edge Weight অনুযায়ী Sort করে।
2. সবচেয়ে ছোট Weight-এর Edge নির্বাচন করে।
3. Edge যুক্ত করলে Cycle তৈরি হবে কি না Check করে।
4. Cycle তৈরি না হলে Edge MST-তে যুক্ত করে।
5. মোট `V - 1` টি Edge পাওয়া পর্যন্ত কাজ চালিয়ে যায়।

এখানে Cycle Detect করার জন্য **Disjoint Set Union (DSU)** ব্যবহার করা হয়।

## ৪.২ Input বুঝি

```cpp
vector<vector<int>> edges = {
    {0, 1, 10},
    {1, 3, 15},
    {2, 3, 4},
    {2, 0, 6},
    {0, 3, 5}
};
```

প্রতিটি Edge:

```cpp
{source, destination, weight}
```

যেমন:

```cpp
{0, 1, 10}
```

এর অর্থ:

- Source = `0`
- Destination = `1`
- Weight = `10`

### Graph Diagram

```mermaid
graph TD
    N0((0)) ---|10| N1((1))
    N1 ---|15| N3((3))
    N2((2)) ---|4| N3
    N2 ---|6| N0
    N0 ---|5| N3
```

## ৪.৩ Kruskal's Algorithm-এর তিনটি গুরুত্বপূর্ণ বিষয়

### A. Edge Sorting

সব Edge Weight অনুযায়ী Ascending Order-এ Sort করব।

Original:

| Edge | Weight |
|---|---:|
| 0 - 1 | 10 |
| 1 - 3 | 15 |
| 2 - 3 | 4 |
| 2 - 0 | 6 |
| 0 - 3 | 5 |

Sorted:

| Order | Edge | Weight |
|---|---|---:|
| 1 | 2 - 3 | 4 |
| 2 | 0 - 3 | 5 |
| 3 | 0 - 2 | 6 |
| 4 | 0 - 1 | 10 |
| 5 | 1 - 3 | 15 |

### B. Disjoint Set Union (DSU)

DSU হলো এমন একটি Data Structure, যা একাধিক আলাদা Set Maintain করে।

এর দুটি গুরুত্বপূর্ণ Operation:

**1. Find**

কোনো Vertex কোন Set-এর অন্তর্ভুক্ত, তা বের করে।

```cpp
int find(int x);
```

**2. Union**

দুটি আলাদা Set-কে একত্র করে।

```cpp
void unite(int x, int y);
```

### C. Cycle Detection

ধরো আমরা Edge যুক্ত করতে চাই:

```text
0 -- 2
```

প্রথমে Check করব:

```cpp
if (dsu.find(0) != dsu.find(2))
```

যদি দুই Vertex-এর Root আলাদা হয়, তাহলে Cycle তৈরি হবে না।

তাই Edge যুক্ত করব এবং দুই Set Merge করব।

আর যদি Root একই হয়, তাহলে Edge যুক্ত করলে Cycle তৈরি হবে।

তাই Skip করব।

---

## ৪.৪ DSU কীভাবে কাজ করে?

প্রথমে প্রত্যেক Vertex আলাদা Set-এ থাকে।

```text
{0} {1} {2} {3}
```

Parent Array:

```text
parent = [0, 1, 2, 3]
```

এখন:

```cpp
unite(2, 3);
```

তাহলে:

```text
{0} {1} {2, 3}
```

আবার:

```cpp
unite(0, 3);
```

তাহলে:

```text
{0, 2, 3} {1}
```

এখন:

```cpp
find(0) == find(2)
find(0) == find(3)
```

অর্থাৎ `0`, `2`, `3` একই Set-এর অন্তর্ভুক্ত।

এখন যদি Edge `(0, 2)` যুক্ত করতে চাই, তাহলে দুই Vertex-এর Root একই পাওয়া যাবে।

তাই Edge Skip করতে হবে। কারণ এটি Cycle তৈরি করবে।

---

## ৪.৫ Kruskal's Algorithm-এর ধাপ

1. সব Edge একটি List-এ রাখব।
2. Weight অনুযায়ী Ascending Order-এ Sort করব।
3. DSU তৈরি করব।
4. `cost = 0` এবং `count = 0` রাখব।
5. Sorted Edge একে একে Check করব:
   - Source, Destination এবং Weight বের করব।
   - দুই Vertex-এর Root আলাদা কি না Check করব।
   - Root আলাদা হলে Edge MST-তে যুক্ত করব।
   - Weight `cost`-এর সাথে যোগ করব।
   - DSU-এর মাধ্যমে দুই Set Merge করব।
   - `count` এক বাড়াব।
   - Root একই হলে Edge Skip করব।
6. `count == V - 1` হলে Stop করব।
7. `cost` Return করব।

---

## ৪.৬ Kruskal's Algorithm Dry Run

Sorted Edges:

```text
(2, 3, 4)
(0, 3, 5)
(0, 2, 6)
(0, 1, 10)
(1, 3, 15)
```

Initial:

```text
cost = 0
count = 0

Sets = {0} {1} {2} {3}
```

### Step 1: Edge (2, 3)

Weight:

```text
4
```

Check:

```cpp
find(2) != find(3)
```

Root আলাদা।

তাই Edge যুক্ত করব:

```text
2 -- 3 = 4
```

DSU Update:

```text
Sets = {0} {1} {2, 3}
```

```text
cost = 4
count = 1
```

### Step 2: Edge (0, 3)

Weight:

```text
5
```

Check:

```cpp
find(0) != find(3)
```

Root আলাদা।

তাই Edge যুক্ত করব:

```text
0 -- 3 = 5
```

DSU Update:

```text
Sets = {0, 2, 3} {1}
```

```text
cost = 4 + 5 = 9
count = 2
```

### Step 3: Edge (0, 2)

Weight:

```text
6
```

Check:

```cpp
find(0) == find(2)
```

Root একই।

তাই Edge যুক্ত করলে Cycle তৈরি হবে।

এটি Skip করব।

```text
cost = 9
count = 2
```

### Step 4: Edge (0, 1)

Weight:

```text
10
```

Check:

```cpp
find(0) != find(1)
```

Root আলাদা।

তাই Edge যুক্ত করব:

```text
0 -- 1 = 10
```

DSU Update:

```text
Sets = {0, 1, 2, 3}
```

```text
cost = 9 + 10 = 19
count = 3
```

এখন:

```text
V - 1 = 4 - 1 = 3
```

অর্থাৎ MST-তে প্রয়োজনীয় Edge সংখ্যা পূর্ণ হয়েছে।

Algorithm Stop।

### Final MST Diagram

```mermaid
graph TD
    N2((2)) ---|4| N3((3))
    N3 ---|5| N0((0))
    N0 ---|10| N1((1))
```

Final Answer:

```text
MST Weight = 4 + 5 + 10 = 19
```

### Dry Run Summary

| Step | Edge | Weight | Decision | Cost |
|---|---|---:|---|---:|
| 1 | 2 - 3 | 4 | Include | 4 |
| 2 | 0 - 3 | 5 | Include | 9 |
| 3 | 0 - 2 | 6 | Skip (Cycle) | 9 |
| 4 | 0 - 1 | 10 | Include | 19 |

---

## ৪.৭ Kruskal's Algorithm C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class DSU {

    vector<int> parent, rank;

public:

    DSU(int n) {

        parent.resize(n);
        rank.resize(n, 0);

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    // Path Compression
    int find(int x) {

        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }

        return parent[x];
    }

    // Union by Rank
    void unite(int x, int y) {

        int s1 = find(x);
        int s2 = find(y);

        if (s1 == s2) {
            return;
        }

        if (rank[s1] < rank[s2]) {
            parent[s1] = s2;
        }
        else if (rank[s1] > rank[s2]) {
            parent[s2] = s1;
        }
        else {
            parent[s2] = s1;
            rank[s1]++;
        }
    }
};

int kruskalsMST(int V, vector<vector<int>>& edges) {

    sort(edges.begin(), edges.end(),
        [](const vector<int>& a, const vector<int>& b) {
            return a[2] < b[2];
        }
    );

    DSU dsu(V);

    int cost = 0;
    int count = 0;

    for (auto &e : edges) {

        int u = e[0];
        int v = e[1];
        int w = e[2];

        if (dsu.find(u) != dsu.find(v)) {

            dsu.unite(u, v);

            cost += w;
            count++;

            if (count == V - 1) {
                break;
            }
        }
    }

    if (count != V - 1) {
        return -1;
    }

    return cost;
}

int main() {

    int V = 4;

    vector<vector<int>> edges = {
        {0, 1, 10},
        {1, 3, 15},
        {2, 3, 4},
        {2, 0, 6},
        {0, 3, 5}
    };

    cout << "Minimum MST Weight: "
         << kruskalsMST(V, edges) << endl;

    return 0;
}
```

Output:

```text
Minimum MST Weight: 19
```

---

## ৪.৮ Path Compression এবং Union by Rank

DSU-তে দুটি গুরুত্বপূর্ণ Optimization আছে।

### Path Compression

`find()` করার সময় প্রতিটি Node-কে সরাসরি Root-এর সাথে Connect করে দেওয়া হয়।

এতে Tree-এর Height কমে যায়।

### Union by Rank

দুটি Set Merge করার সময় ছোট Rank-এর Tree-কে বড় Rank-এর Tree-এর নিচে যুক্ত করা হয়।

এতে DSU Tree বেশি গভীর হয় না।

দুটি Optimization একসাথে ব্যবহার করলে DSU Operation-এর Amortized Time প্রায় Constant:

\[
O(\alpha(V))
\]

---

## ৪.৯ Complexity

| Complexity | Value |
|---|---|
| Sorting | \(O(E\log E)\) |
| DSU Operations | \(O(E\alpha(V))\) |
| Total Time | \(O(E\log E)\) |
| Auxiliary Space | \(O(V)\) |

Input Edge List-সহ মোট Storage হিসাব করলে `O(V + E)`।

---

# ৫. Prim's vs Kruskal's Algorithm

| বিষয় | Prim's Algorithm | Kruskal's Algorithm |
|---|---|---|
| **কাজ করার পদ্ধতি** | একটি Vertex থেকে MST তৈরি করে। | সব Edge Sort করে MST তৈরি করে। |
| **Starting Point** | যেকোনো একটি Vertex থেকে শুরু করে। | নির্দিষ্ট Starting Vertex লাগে না। |
| **Data Structure** | Priority Queue / Min Heap | DSU |
| **Selection** | MST-এর বাইরে থাকা Vertex-এর সাথে যুক্ত Minimum Edge নির্বাচন করে। | Minimum Weight Edge নির্বাচন করে, যদি Cycle তৈরি না হয়। |
| **Cycle Detection** | Visited Array ব্যবহার করে। | DSU ব্যবহার করে। |
| **Graph Representation** | Adjacency List | Edge List |
| **Time Complexity** | \(O((V+E)\log V)\) | \(O(E\log E)\) |
| **Negative Weight** | কাজ করে। | কাজ করে। |

### সহজে মনে রাখার কৌশল

**Prim's:**

```text
একটি Node থেকে শুরু
       ↓
Minimum Connecting Edge নির্বাচন
       ↓
নতুন Node MST-তে যুক্ত
       ↓
আবার Minimum Edge নির্বাচন
```

**Kruskal's:**

```text
সব Edge Sort
       ↓
সবচেয়ে ছোট Edge নির্বাচন
       ↓
DSU দিয়ে Cycle Check
       ↓
Cycle না হলে Include
       ↓
V - 1 Edge হলে Stop
```

---

# ৬. Prim's vs Kruskal's vs Dijkstra's

| বিষয় | Prim's | Kruskal's | Dijkstra's |
|---|---|---|---|
| **Purpose** | MST | MST | Shortest Path |
| **কাজ** | পুরো Graph-এর Total Weight কমানো | পুরো Graph-এর Total Weight কমানো | একটি Source থেকে অন্য Node-এর Distance কমানো |
| **Algorithm** | Greedy | Greedy | Greedy |
| **Data Structure** | Min Heap | DSU + Sorting | Min Heap |
| **Negative Edge** | Support করে | Support করে | Support করে না |
| **Output** | MST | MST | Distance Array |

মনে রাখবে:

- Dijkstra → একটি Source থেকে Shortest Distance।
- Prim → Minimum Total Weight দিয়ে সব Node Connect।
- Kruskal → Sorted Edge এবং DSU ব্যবহার করে Minimum Total Weight দিয়ে সব Node Connect।

---

# ৭. Interview Questions

### MST Fundamentals

1. What is a Minimum Spanning Tree?
2. Why does an MST contain exactly `V - 1` edges?
3. Can a graph have multiple MSTs?
4. What is the difference between a Spanning Tree and MST?
5. Can an MST contain negative edge weights?

### Prim's Algorithm

1. What is Prim's Algorithm?
2. Why is Prim's Algorithm Greedy?
3. Why do we use a Priority Queue?
4. Why do we maintain a visited array?
5. What is the Cut Property?
6. What happens if the graph is disconnected?

### Kruskal's Algorithm

1. What is Kruskal's Algorithm?
2. Why do we sort all edges?
3. What is DSU?
4. What are Find and Union operations?
5. What is Path Compression?
6. What is Union by Rank?
7. How does DSU detect a cycle?
8. Why do we stop after `V - 1` edges?

### Comparison

1. What is the difference between Prim's and Kruskal's Algorithms?
2. What is the difference between MST and Shortest Path?
3. What is the difference between Prim's, Kruskal's, and Dijkstra's Algorithms?

---

# ৮. Practice Problems

1. [Min Cost to Connect All Points — LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/)
2. [Connecting Cities With Minimum Cost — LeetCode 1135](https://leetcode.com/problems/connecting-cities-with-minimum-cost/)
3. [Find Critical and Pseudo-Critical Edges in MST — LeetCode 1489](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/)
4. [Optimize Water Distribution in a Village — LeetCode 1168](https://leetcode.com/problems/optimize-water-distribution-in-a-village/)

---