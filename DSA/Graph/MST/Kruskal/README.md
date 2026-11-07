# Kruskal’s Minimum Spanning Tree (MST) Algorithm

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

So, the MST will contain exactly 8 edges.

---

## 2. What is Kruskal’s Algorithm?

Kruskal’s Algorithm is a **Greedy Algorithm** used to find the Minimum Spanning Tree of a weighted, connected, and undirected graph.

The main idea is:

**Always try to select the minimum-weight edge without creating a cycle.**

In other words:

- Select the smallest-weight edge first.
- Check whether adding the edge creates a cycle.
- If no cycle is formed, include the edge.
- If a cycle is formed, discard the edge.
- Continue until `V - 1` edges are selected.

Kruskal’s Algorithm uses **Disjoint Set Union (DSU)**, also known as **Union-Find**, to detect cycles efficiently.

---

## 3. Understanding the Given Graph

Let's consider the following weighted, undirected graph.

### Graph Information

| Component | Value |
|---|---:|
| Vertices (V) | 9 |
| Edges (E) | 14 |
| Required MST Edges | 8 |
| Algorithm | Kruskal's Algorithm |

### All Edges and Their Weights

| Edge | Weight |
|---|---:|
| (6, 7) | 1 |
| (2, 8) | 2 |
| (5, 6) | 2 |
| (0, 1) | 4 |
| (2, 5) | 4 |
| (6, 8) | 6 |
| (2, 3) | 7 |
| (7, 8) | 7 |
| (0, 7) | 8 |
| (1, 2) | 8 |
| (3, 4) | 9 |
| (4, 5) | 10 |
| (1, 7) | 11 |
| (3, 5) | 14 |

---

## 4. Step 1: Sort All Edges

First, sort all edges in **non-decreasing order of their weights**.

Non-decreasing means arranging edges from the smallest weight to the largest weight.

After sorting:

```text
(6, 7)  -> 1
(2, 8)  -> 2
(5, 6)  -> 2
(0, 1)  -> 4
(2, 5)  -> 4
(6, 8)  -> 6
(2, 3)  -> 7
(7, 8)  -> 7
(0, 7)  -> 8
(1, 2)  -> 8
(3, 4)  -> 9
(4, 5)  -> 10
(1, 7)  -> 11
(3, 5)  -> 14
```

Now, we will process these edges one by one.

---

## 5. Step 2: Select Edges Using Kruskal’s Algorithm

The most important part of Kruskal's Algorithm is understanding:

- Why do we accept an edge?
- Why do we reject an edge?

Let's understand each step.

### Step 1: Select Edge (6, 7)

- Weight = 1
- Vertices 6 and 7 belong to different components.
- Adding this edge will not create a cycle.

**Decision: ACCEPT**

```text
Selected Edge: (6, 7)
Weight: 1
```

### Step 2: Select Edge (2, 8)

- Weight = 2
- Vertices 2 and 8 belong to different components.
- No cycle will be formed.

**Decision: ACCEPT**

```text
Selected Edge: (2, 8)
Weight: 2
```

### Step 3: Select Edge (5, 6)

- Weight = 2
- Vertices 5 and 6 belong to different components.
- No cycle will be formed.

**Decision: ACCEPT**

```text
Selected Edge: (5, 6)
Weight: 2
```

Now, one component is:

```text
{5, 6, 7}
```

### Step 4: Select Edge (0, 1)

- Weight = 4
- Vertices 0 and 1 belong to different components.
- No cycle will be formed.

**Decision: ACCEPT**

```text
Selected Edge: (0, 1)
Weight: 4
```

### Step 5: Select Edge (2, 5)

- Weight = 4
- Vertices 2 and 5 belong to different components.
- No cycle will be formed.

**Decision: ACCEPT**

```text
Selected Edge: (2, 5)
Weight: 4
```

Now, these vertices belong to the same component:

```text
{2, 5, 6, 7, 8}
```

### Step 6: Check Edge (6, 8)

- Weight = 6
- Vertices 6 and 8 already belong to the same component.
- Adding this edge will create a cycle.

**Decision: REJECT**

```text
Rejected Edge: (6, 8)
Reason: Cycle Formation
```

**Why?**

Because vertices 6 and 8 are already connected through another path:

```text
6 -> 5 -> 2 -> 8
```

Adding another edge between 6 and 8 would create a cycle.

### Step 7: Select Edge (2, 3)

- Weight = 7
- Vertices 2 and 3 belong to different components.
- No cycle will be formed.

**Decision: ACCEPT**

```text
Selected Edge: (2, 3)
Weight: 7
```

### Step 8: Check Edge (7, 8)

- Weight = 7
- Vertices 7 and 8 already belong to the same component.
- Adding this edge will create a cycle.

**Decision: REJECT**

```text
Rejected Edge: (7, 8)
Reason: Cycle Formation
```

### Step 9: Select Edge (0, 7)

- Weight = 8
- Vertices 0 and 7 belong to different components.
- No cycle will be formed.

**Decision: ACCEPT**

```text
Selected Edge: (0, 7)
Weight: 8
```

Now, all vertices except vertex 4 are connected in one component.

### Step 10: Select Edge (3, 4)

- Weight = 9
- Vertices 3 and 4 belong to different components.
- No cycle will be formed.

**Decision: ACCEPT**

```text
Selected Edge: (3, 4)
Weight: 9
```

Now, all 9 vertices are connected.

The selected edge count is:

```text
8 = V - 1
```

Therefore, Kruskal's Algorithm stops here.

---

## 6. Final Minimum Spanning Tree

### Selected Edges

| Selected Edge | Weight |
|---|---:|
| (6, 7) | 1 |
| (2, 8) | 2 |
| (5, 6) | 2 |
| (0, 1) | 4 |
| (2, 5) | 4 |
| (2, 3) | 7 |
| (0, 7) | 8 |
| (3, 4) | 9 |
| **Total** | **37** |

### Calculate Minimum Total Weight

\[
MST = 1+2+2+4+4+7+8+9
\]

\[
\boxed{MST = 37}
\]

**Final Result:**

- Total Vertices = 9
- Selected Edges = 8
- Minimum Total Weight = 37
- Cycle Formation = None

---

## 7. Understanding Disjoint Set Union (DSU)

Now, an important question:

**How can we detect whether adding an edge creates a cycle?**

We use a data structure called **Disjoint Set Union (DSU)** or **Union-Find**.

DSU maintains a collection of disjoint (non-overlapping) sets.

It has two important operations.

### 7.1 Find Operation

`find(x)` determines which component a vertex belongs to by returning its representative (root).

Example:

```text
Component A = {0, 1, 2}
Component B = {3, 4}
```

```cpp
find(0) = 0
find(1) = 0
find(2) = 0

find(3) = 3
find(4) = 3
```

Here, vertices in the same component have the same representative.

### 7.2 Union Operation

`unionSet(a, b)` combines two different components into one component.

Example:

Before Union:

```text
Component A = {0, 1}
Component B = {2, 3}
```

After `unionSet(1, 2)`:

```text
Component = {0, 1, 2, 3}
```

### 7.3 Cycle Detection Logic

This is the most important logic in Kruskal's Algorithm.

```cpp
if (find(u) != find(v)) {

    // Different components
    // No cycle will be formed

    unionSet(u, v);

    // Accept the edge
}
else {

    // Same component
    // Cycle will be formed

    // Reject the edge
}
```

Remember:

| Condition | Meaning | Decision |
|---|---|---|
| `find(u) != find(v)` | Different components | Accept |
| `find(u) == find(v)` | Same component | Reject |

**Important:** DSU does not directly search for a cycle in the graph. It checks whether two vertices already belong to the same connected component.

---

## 8. C++ Implementation of Kruskal's Algorithm

We will implement Kruskal's Algorithm using:

1. Edge List
2. Sorting
3. Disjoint Set Union (DSU)
4. Path Compression
5. Union by Size

### Complete Code

```cpp
#include <bits/stdc++.h>
using namespace std;

class DSU {
    vector<int> parent, sz;

public:

    DSU(int n) {
        parent.resize(n);
        sz.assign(n, 1);

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    // Find with Path Compression
    int find(int x) {

        if (parent[x] == x)
            return x;

        return parent[x] = find(parent[x]);
    }

    // Union by Size
    bool unite(int a, int b) {

        a = find(a);
        b = find(b);

        if (a == b)
            return false;

        if (sz[a] < sz[b])
            swap(a, b);

        parent[b] = a;
        sz[a] += sz[b];

        return true;
    }
};

int main() {

    int V = 9;

    // {weight, u, v}
    vector<tuple<int, int, int>> edges = {

        {4, 0, 1},
        {8, 0, 7},
        {8, 1, 2},
        {11, 1, 7},
        {7, 2, 3},
        {2, 2, 8},
        {4, 2, 5},
        {9, 3, 4},
        {14, 3, 5},
        {10, 4, 5},
        {2, 5, 6},
        {1, 6, 7},
        {6, 6, 8},
        {7, 7, 8}
    };

    // Step 1: Sort edges by weight
    sort(edges.begin(), edges.end());

    DSU dsu(V);

    int mstWeight = 0;
    int edgeCount = 0;

    // Step 2: Process edges
    for (auto [w, u, v] : edges) {

        // Step 3: Check cycle
        if (dsu.unite(u, v)) {

            // Step 4: Accept edge
            mstWeight += w;
            edgeCount++;

            cout << u << " - " << v
                 << " : " << w << endl;

            // Step 5: Stop at V - 1 edges
            if (edgeCount == V - 1)
                break;
        }
    }

    cout << "MST Weight: "
         << mstWeight << endl;

    return 0;
}
```

### Output

```text
6 - 7 : 1
2 - 8 : 2
5 - 6 : 2
0 - 1 : 4
2 - 5 : 4
2 - 3 : 7
0 - 7 : 8
3 - 4 : 9

MST Weight: 37
```

---

## 9. Understanding Time and Space Complexity

Let:

- `V` = Number of Vertices
- `E` = Number of Edges

| Operation | Time Complexity |
|---|---|
| Sorting all edges | O(E log E) |
| Find operation | O(α(V)) amortized |
| Union operation | O(α(V)) amortized |
| Processing all edges | O(E α(V)) |

### Overall Time Complexity

\[
O(E\log E)
\]

Because sorting the edges takes the dominant amount of time.

### Space Complexity

\[
O(V+E)
\]

- Edge List requires `O(E)` space.
- DSU requires `O(V)` space.

---

## 10. Common Interview Questions

### Q1. Why does an MST contain exactly V-1 edges?

Because a tree with `V` vertices always contains exactly `V-1` edges.

### Q2. Why is Kruskal's Algorithm called a Greedy Algorithm?

Because it selects the minimum-weight available edge at each step without creating a cycle.

### Q3. Why do we sort all edges?

To process edges from the smallest weight to the largest weight.

### Q4. Why do we use DSU in Kruskal's Algorithm?

To efficiently check whether two vertices belong to the same connected component and prevent cycle formation.

### Q5. What happens if an edge creates a cycle?

We reject that edge because a spanning tree cannot contain a cycle.

### Q6. When does Kruskal's Algorithm stop?

When the number of selected edges becomes `V-1`.

### Q7. Can a graph have multiple MSTs?

Yes. If different combinations of edges produce the same minimum total weight, the graph can have multiple MSTs.

### Q8. What happens if the graph is disconnected?

A spanning tree covering all vertices does not exist. Kruskal's Algorithm instead produces a Minimum Spanning Forest.

### Q9. What is the difference between Find and Union?

- Find identifies the representative of a component.
- Union combines two different components.

### Q10. What is Path Compression?

Path Compression optimizes the Find operation by directly connecting visited vertices to their component's root.

---

## 11. Quick Revision

Remember these steps to understand Kruskal's Algorithm:

```text
1. Sort all edges by weight.

2. Pick the smallest-weight edge.

3. Check whether both vertices belong
   to different components using DSU.

4. If different:
      Accept the edge.
      Perform Union.

5. If same:
      Reject the edge.
      Cycle would be formed.

6. Stop when selected edges = V - 1.
```

### One-Line Summary

**Kruskal's Algorithm = Sorting + Greedy Selection + DSU (Cycle Detection).**

### Important Concepts to Remember

| Concept | Purpose |
|---|---|
| MST | Connect all vertices with minimum total weight |
| Greedy Algorithm | Select the smallest available edge |
| Sorting | Process edges in ascending order |
| DSU | Maintain connected components |
| Find | Identify a component's representative |
| Union | Merge two components |
| Cycle Detection | Prevent invalid edge selection |
| V - 1 | Required number of MST edges |

---

## 12. Practice Problems

After understanding Kruskal's Algorithm, practice these problems:

1. [Min Cost to Connect All Points - LeetCode 1584](https://leetcode.com/problems/min-cost-to-connect-all-points/)
2. [Connecting Cities With Minimum Cost - LeetCode 1135](https://leetcode.com/problems/connecting-cities-with-minimum-cost/)
3. [Minimum Spanning Tree - GeeksforGeeks](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)

**Learning Goal:** Understand how Greedy Algorithms, Sorting, and DSU work together to solve Minimum Spanning Tree problems.