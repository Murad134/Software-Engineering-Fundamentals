# Dijkstra's Algorithm — Complete Learning Guide

## Part 1: English

## 1. What is Dijkstra's Algorithm?

Dijkstra's Algorithm is a **Greedy Graph Algorithm** used to find the shortest distance from a given source vertex to all other vertices in a weighted graph.

It works with:

- Weighted graphs.
- Directed and undirected graphs.
- Non-negative edge weights (zero or positive).

**Important:** Dijkstra's Algorithm does not work correctly with negative edge weights.

### Real-World Examples

- Finding the shortest route between two cities.
- GPS navigation systems.
- Network routing.
- Finding the minimum-cost path between two locations.

---

## 2. Understand the Problem

Suppose we are given:

- A weighted undirected graph.
- A source vertex `src = 0`.
- Each edge has a weight representing its cost or distance.

Our task is to calculate the shortest distance from vertex `0` to every other vertex.

### Input

```cpp
vector<vector<vector<int>>> adj = {
    {{1, 4}, {2, 8}},
    {{0, 4}, {4, 6}, {2, 3}},
    {{0, 8}, {3, 2}, {1, 3}},
    {{2, 2}, {4, 10}},
    {{1, 6}, {3, 10}}
};

int src = 0;
```

### 2.1 Understand the Adjacency List

Each entry represents:

```cpp
{neighbor, weight}
```

For example:

```cpp
adj[0] = {{1, 4}, {2, 8}};
```

It means:

- Vertex `0` is connected to vertex `1` with weight `4`.
- Vertex `0` is connected to vertex `2` with weight `8`.

Complete adjacency list:

| Vertex | Connected Vertices (Neighbor, Weight) |
|---|---|
| 0 | (1, 4), (2, 8) |
| 1 | (0, 4), (4, 6), (2, 3) |
| 2 | (0, 8), (3, 2), (1, 3) |
| 3 | (2, 2), (4, 10) |
| 4 | (1, 6), (3, 10) |

### 2.2 Draw the Graph

```mermaid
graph TD
    N0((0)) ---|4| N1((1))
    N0 ---|8| N2((2))
    N1 ---|3| N2
    N1 ---|6| N4((4))
    N2 ---|2| N3((3))
    N3 ---|10| N4
```

**How to read this graph:**

- `0 → 1` has weight `4`.
- `0 → 2` has weight `8`.
- `1 → 2` has weight `3`.
- `1 → 4` has weight `6`.
- `2 → 3` has weight `2`.
- `3 → 4` has weight `10`.

Because this is an undirected graph, every edge can be traversed in both directions.

---

## 3. Understand the Main Concept

Before writing code, understand these three important components.

### 3.1 Distance Array — `dist[]`

The distance array stores the currently known shortest distance from the source vertex to every other vertex.

Initially, we don't know the distance to any vertex.

So, initialize every distance with infinity (`INT_MAX`).

```cpp
vector<int> dist(V, INT_MAX);
```

Since the source is vertex `0`, its distance is always `0`.

```cpp
dist[src] = 0;
```

Initial distance array:

| Vertex | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Distance | 0 | ∞ | ∞ | ∞ | ∞ |

### 3.2 Priority Queue — Min Heap

A Priority Queue helps us select the vertex with the smallest current distance.

Why do we need it?

Suppose we have these distances:

| Vertex | Distance |
|---|---:|
| 1 | 4 |
| 2 | 8 |
| 3 | 9 |

We should process vertex `1` first because its distance is the smallest.

A Min Heap automatically gives us the smallest distance first.

```cpp
priority_queue<
    pair<int, int>,
    vector<pair<int, int>>,
    greater<pair<int, int>>
> pq;
```

We store:

```cpp
{distance, vertex}
```

Example:

```cpp
pq.push({0, 0});
```

Meaning:

- Distance = `0`
- Vertex = `0`

**Remember:**

- BFS uses a Queue.
- DFS uses a Stack.
- Dijkstra uses a Min Heap (Priority Queue).

### 3.3 Relaxation — The Most Important Concept

Relaxation means checking whether we can reach a vertex using a shorter path.

Suppose:

```text
Current distance to vertex 2 = 8

Path:
0 → 1 → 2

Cost:
4 + 3 = 7
```

The new path costs `7`, which is smaller than `8`.

So, update:

```cpp
dist[2] = 7;
```

General formula:

```cpp
if (dist[v] > dist[u] + weight)
{
    dist[v] = dist[u] + weight;
}
```

Where:

- `u` = Current vertex.
- `v` = Neighbor vertex.
- `weight` = Edge weight between `u` and `v`.

In simple words:

**If the new path is shorter than the previously known path, update the distance.**

---

## 4. Dijkstra's Algorithm — Step-by-Step Approach

Follow these steps:

1. Create a distance array `dist[]` and initialize every vertex with infinity.
2. Set the source distance to `0`.
3. Create a Min Heap and insert `{0, src}`.
4. While the Priority Queue is not empty:
   - Extract the vertex with the minimum distance.
   - Check whether the extracted distance is outdated.
   - If outdated, skip it.
   - Otherwise, visit all adjacent vertices.
   - Calculate the new distance through the current vertex.
   - If the new distance is smaller, update `dist[]` and push the updated pair into the Priority Queue.
5. When the Priority Queue becomes empty, return `dist[]`.

### Algorithm Flow

```mermaid
flowchart TD
    A["Start"] --> B["Initialize dist[] = Infinity"]
    B --> C["Set dist[src] = 0"]
    C --> D["Push {0, src} into Min Heap"]
    D --> E{"Is Priority Queue empty?"}
    E -->|No| F["Extract minimum {distance, vertex}"]
    F --> G{"Is distance > dist[vertex]?"}
    G -->|Yes| E
    G -->|No| H["Visit all adjacent vertices"]
    H --> I["Calculate new distance"]
    I --> J{"Is new distance smaller?"}
    J -->|Yes| K["Update dist[] and push into Min Heap"]
    J -->|No| H
    K --> H
    E -->|Yes| L["Return dist[]"]
```

---

## 5. Dry Run — Understand Every Iteration

This is the most important part of learning Dijkstra's Algorithm.

**Source vertex = 0**

Initial state:

```text
dist = [0, INF, INF, INF, INF]
pq   = {(0, 0)}
```

### Iteration 1: Process Vertex 0

Extract minimum:

```text
{0, 0}
```

Current vertex:

```text
u = 0
d = 0
```

Neighbors of vertex `0`:

```text
(1, 4), (2, 8)
```

Calculate distances:

**For vertex 1:**

```text
newDistance = 0 + 4 = 4

4 < INF
```

Update:

```cpp
dist[1] = 4;
```

Push:

```text
{4, 1}
```

**For vertex 2:**

```text
newDistance = 0 + 8 = 8

8 < INF
```

Update:

```cpp
dist[2] = 8;
```

Push:

```text
{8, 2}
```

Current state:

```text
dist = [0, 4, 8, INF, INF]

pq = {
    {4, 1},
    {8, 2}
}
```

### Iteration 2: Process Vertex 1

Extract minimum:

```text
{4, 1}
```

Current vertex:

```text
u = 1
d = 4
```

Neighbors:

```text
(0, 4), (4, 6), (2, 3)
```

**For vertex 0:**

```text
newDistance = 4 + 4 = 8

8 > dist[0] = 0
```

No update.

**For vertex 4:**

```text
newDistance = 4 + 6 = 10

10 < INF
```

Update:

```cpp
dist[4] = 10;
```

Push:

```text
{10, 4}
```

**For vertex 2:**

```text
newDistance = 4 + 3 = 7

7 < dist[2] = 8
```

Update:

```cpp
dist[2] = 7;
```

Push:

```text
{7, 2}
```

Notice: The old `{8, 2}` entry is still in the Priority Queue. We will skip it later because it is outdated.

Current state:

```text
dist = [0, 4, 7, INF, 10]

pq = {
    {7, 2},
    {8, 2},
    {10, 4}
}
```

### Iteration 3: Process Vertex 2

Extract minimum:

```text
{7, 2}
```

Current vertex:

```text
u = 2
d = 7
```

Neighbors:

```text
(0, 8), (3, 2), (1, 3)
```

**For vertex 0:**

```text
newDistance = 7 + 8 = 15

15 > 0
```

No update.

**For vertex 3:**

```text
newDistance = 7 + 2 = 9

9 < INF
```

Update:

```cpp
dist[3] = 9;
```

Push:

```text
{9, 3}
```

**For vertex 1:**

```text
newDistance = 7 + 3 = 10

10 > dist[1] = 4
```

No update.

Current state:

```text
dist = [0, 4, 7, 9, 10]

pq = {
    {8, 2},
    {9, 3},
    {10, 4}
}
```

### Iteration 4: Process Outdated Entry

Extract minimum:

```text
{8, 2}
```

Check:

```cpp
if (d > dist[u])
```

Here:

```text
d = 8
dist[2] = 7

8 > 7
```

This is an outdated entry.

Skip it:

```cpp
continue;
```

Why?

Because vertex `2` has already been reached with a smaller distance (`7`).

### Iteration 5: Process Vertex 3

Extract:

```text
{9, 3}
```

Neighbors:

```text
(2, 2), (4, 10)
```

For vertex `2`:

```text
9 + 2 = 11

11 > 7
```

No update.

For vertex `4`:

```text
9 + 10 = 19

19 > 10
```

No update.

### Iteration 6: Process Vertex 4

Extract:

```text
{10, 4}
```

Neighbors:

```text
(1, 6), (3, 10)
```

For vertex `1`:

```text
10 + 6 = 16

16 > 4
```

No update.

For vertex `3`:

```text
10 + 10 = 20

20 > 9
```

No update.

Priority Queue is now empty. Stop.

### Final Result

```text
dist = [0, 4, 7, 9, 10]
```

### Complete Dry Run Summary

| Step | Extracted (Distance, Vertex) | Update | Distance Array |
|---|---|---|---|
| Initial | — | Source = 0 | [0, ∞, ∞, ∞, ∞] |
| 1 | (0, 0) | 1 = 4, 2 = 8 | [0, 4, 8, ∞, ∞] |
| 2 | (4, 1) | 4 = 10, 2 = 7 | [0, 4, 7, ∞, 10] |
| 3 | (7, 2) | 3 = 9 | [0, 4, 7, 9, 10] |
| 4 | (8, 2) | Outdated, skip | [0, 4, 7, 9, 10] |
| 5 | (9, 3) | No update | [0, 4, 7, 9, 10] |
| 6 | (10, 4) | No update | [0, 4, 7, 9, 10] |

---

## 6. C++ Implementation

### Recommended Implementation Using Pair

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<long long> dijkstra(
    vector<vector<pair<int, int>>> &adj,
    int src
) {
    int V = adj.size();

    // Min Heap: {distance, vertex}
    priority_queue<
        pair<long long, int>,
        vector<pair<long long, int>>,
        greater<pair<long long, int>>
    > pq;

    // Initialize distances
    vector<long long> dist(V, LLONG_MAX);

    // Source distance = 0
    dist[src] = 0;

    pq.push({0, src});

    while (!pq.empty()) {

        // Extract minimum distance
        long long d = pq.top().first;
        int u = pq.top().second;

        pq.pop();

        // Skip outdated entries
        if (d != dist[u]) {
            continue;
        }

        // Traverse adjacent vertices
        for (auto &edge : adj[u]) {

            int v = edge.first;
            int weight = edge.second;

            // Relaxation
            if (dist[v] > d + weight) {

                dist[v] = d + weight;

                pq.push({dist[v], v});
            }
        }
    }

    return dist;
}

int main() {

    int V = 5;

    vector<vector<pair<int, int>>> adj(V);

    // Undirected weighted graph
    adj[0].push_back({1, 4});
    adj[0].push_back({2, 8});

    adj[1].push_back({0, 4});
    adj[1].push_back({4, 6});
    adj[1].push_back({2, 3});

    adj[2].push_back({0, 8});
    adj[2].push_back({3, 2});
    adj[2].push_back({1, 3});

    adj[3].push_back({2, 2});
    adj[3].push_back({4, 10});

    adj[4].push_back({1, 6});
    adj[4].push_back({3, 10});

    int src = 0;

    vector<long long> dist = dijkstra(adj, src);

    cout << "Shortest Distances: ";

    for (int i = 0; i < V; i++) {
        if (dist[i] == LLONG_MAX) {
            cout << "INF ";
        }
        else {
            cout << dist[i] << " ";
        }
    }

    return 0;
}
```

### Output

```text
Shortest Distances: 0 4 7 9 10
```

### Understand Important Code Parts

**1. Why use a Min Heap?**

```cpp
priority_queue<
    pair<long long, int>,
    vector<pair<long long, int>>,
    greater<pair<long long, int>>
> pq;
```

It automatically extracts the pair with the smallest distance.

**2. Why store `{distance, vertex}`?**

```cpp
pq.push({dist[v], v});
```

We need both the current shortest distance and the vertex whose neighbors we need to explore.

**3. Why use `d != dist[u]`?**

```cpp
if (d != dist[u]) {
    continue;
}
```

The Priority Queue can contain multiple entries for the same vertex.

For example:

```text
Initially: {8, 2}
Later:     {7, 2}
```

The updated distance is `7`, so `{8, 2}` is outdated.

We skip outdated entries to avoid unnecessary work.

**4. Why update the distance before pushing?**

```cpp
dist[v] = d + weight;
pq.push({dist[v], v});
```

We must record the improved distance and then insert the updated candidate into the Priority Queue.

---

## 7. Why Does Dijkstra's Algorithm Work?

Dijkstra uses a greedy approach.

At each iteration, it selects the vertex with the smallest tentative distance.

Because all edge weights are non-negative, no alternative path through an unprocessed vertex can later produce a smaller distance for that selected vertex.

Therefore, when a vertex is extracted with its current minimum distance, that distance is final.

This is the fundamental reason Dijkstra's Algorithm works.

---

## 8. Why Does Dijkstra Fail with Negative Weights?

Dijkstra assumes that once a vertex is processed with its minimum distance, its shortest distance is finalized.

This assumption is valid only when edge weights are non-negative.

Consider this directed graph:

```mermaid
graph LR
    A((S)) -->|2| B((A))
    A -->|5| C((B))
    C -->|-10| B
```

Starting from `S`:

Initially:

```text
dist[S] = 0
dist[A] = 2
dist[B] = 5
```

Dijkstra processes `A` first because its distance is `2`.

It may then finalize `A` with distance `2`.

But consider another path:

```text
S → B → A

Cost = 5 + (-10) = -5
```

The actual shortest distance to `A` is `-5`, not `2`.

This violates Dijkstra's greedy assumption.

**For negative edge weights, use Bellman-Ford Algorithm instead.**

---

## 9. Time and Space Complexity

Let:

- `V` = Number of vertices.
- `E` = Number of edges.

| Complexity | Value | Explanation |
|---|---|---|
| Time Complexity | \(O((V + E)\log V)\) | Each vertex is processed and edge relaxations may insert entries into the Min Heap. |
| Auxiliary Space | \(O(V + E)\) | Distance array, Priority Queue, and graph representation. |

For a connected graph, this is commonly simplified to:

\[
O(E\log V)
\]

---

## 10. Important Interview Questions

1. What is Dijkstra's Algorithm?
2. Why is it called a Greedy Algorithm?
3. Why does Dijkstra require non-negative edge weights?
4. Why do we use a Priority Queue?
5. What is a Min Heap?
6. What is Relaxation in Dijkstra?
7. Why do we initialize `dist[]` with infinity?
8. Why is the source distance initialized to zero?
9. Why can the Priority Queue contain duplicate vertices?
10. Why do we skip outdated entries?
11. What is the time complexity of Dijkstra using a Priority Queue?
12. Can Dijkstra work with negative edge weights?
13. What is the difference between Dijkstra and Bellman-Ford?
14. How can we modify Dijkstra to print the actual shortest path instead of only distances?
15. What happens if a vertex is unreachable from the source?

---

## 11. Practice Tasks

Try solving these problems yourself:

- [Network Delay Time — LeetCode 743](https://leetcode.com/problems/network-delay-time/)
- [Path With Minimum Effort — LeetCode 1631](https://leetcode.com/problems/path-with-minimum-effort/)
- [Cheapest Flights Within K Stops — LeetCode 787](https://leetcode.com/problems/cheapest-flights-within-k-stops/)
- [Number of Ways to Arrive at Destination — LeetCode 1976](https://leetcode.com/problems/number-of-ways-to-arrive-at-destination/)

---

# Part 2: বাংলা (Bangla)

## ১. Dijkstra's Algorithm কী?

Dijkstra's Algorithm হলো একটি **Greedy Graph Algorithm**, যা একটি নির্দিষ্ট Source Node থেকে Graph-এর বাকি সব Node পর্যন্ত সর্বনিম্ন Distance বের করতে ব্যবহার করা হয়।

এটি Weighted Graph-এর ক্ষেত্রে ব্যবহার করা হয়।

উদাহরণ:

- এক শহর থেকে অন্য শহরে যাওয়ার shortest route বের করা।
- Google Maps-এর মতো navigation system।
- Network routing।
- সর্বনিম্ন খরচের পথ বের করা।

**গুরুত্বপূর্ণ:** Dijkstra's Algorithm-এর ক্ষেত্রে কোনো Negative Edge Weight থাকা যাবে না।

---

## ২. Problem বুঝি

আমাদের একটি Weighted Undirected Graph দেওয়া আছে।

Source Node:

```cpp
src = 0;
```

আমাদের কাজ হলো Node `0` থেকে বাকি সব Node-এর shortest distance বের করা।

Input:

```cpp
vector<vector<vector<int>>> adj = {
    {{1, 4}, {2, 8}},
    {{0, 4}, {4, 6}, {2, 3}},
    {{0, 8}, {3, 2}, {1, 3}},
    {{2, 2}, {4, 10}},
    {{1, 6}, {3, 10}}
};
```

### ২.১ Adjacency List বুঝি

প্রতিটি Entry:

```cpp
{neighbor, weight}
```

যেমন:

```cpp
adj[0] = {{1, 4}, {2, 8}};
```

এর অর্থ:

- Node `0` থেকে Node `1`-এ যেতে Weight `4`।
- Node `0` থেকে Node `2`-এ যেতে Weight `8`।

### ২.২ Graph Diagram

```mermaid
graph TD
    N0((0)) ---|4| N1((1))
    N0 ---|8| N2((2))
    N1 ---|3| N2
    N1 ---|6| N4((4))
    N2 ---|2| N3((3))
    N3 ---|10| N4
```

এখানে প্রতিটি Edge-এর পাশে দেওয়া Number হলো সেই Edge-এর Weight।

---

## ৩. Dijkstra বুঝতে তিনটি বিষয় জানতে হবে

### ৩.১ Distance Array — `dist[]`

`dist[]` Array-এর মধ্যে Source Node থেকে প্রতিটি Node-এর বর্তমান Shortest Distance রাখা হয়।

প্রথমে সব Node-এর Distance হবে Infinity।

```cpp
vector<int> dist(V, INT_MAX);
```

কিন্তু Source Node-এর নিজের কাছে যেতে Distance `0`।

```cpp
dist[src] = 0;
```

Initial State:

```text
dist = [0, INF, INF, INF, INF]
```

### ৩.২ Priority Queue — Min Heap

Priority Queue ব্যবহার করি যাতে প্রতিবার সবচেয়ে কম Distance-এর Node আগে পাওয়া যায়।

যেমন:

```text
{4, 1}
{8, 2}
{10, 4}
```

এখানে প্রথমে `{4, 1}` বের হবে।

কারণ তার Distance সবচেয়ে কম।

আমরা Store করি:

```cpp
{distance, vertex}
```

মনে রাখবে:

- BFS → Queue
- DFS → Stack
- Dijkstra → Priority Queue (Min Heap)

### ৩.৩ Relaxation

Relaxation হলো কোনো Node-এ যাওয়ার নতুন Path আগের Path থেকে ছোট কি না, তা পরীক্ষা করা।

ধরো:

```text
আগের Distance = 8

নতুন Path:
0 → 1 → 2

Cost = 4 + 3 = 7
```

এখানে নতুন Distance `7`, যা আগের Distance `8` থেকে ছোট।

তাই Update করব:

```cpp
dist[2] = 7;
```

সাধারণ নিয়ম:

```cpp
if (dist[v] > dist[u] + weight)
{
    dist[v] = dist[u] + weight;
}
```

সহজ ভাষায়:

**নতুন কোনো Path যদি আগের Path থেকে কম খরচের হয়, তাহলে Distance Update করব।**

---

## ৪. Dijkstra কীভাবে কাজ করে?

ধাপে ধাপে:

1. প্রথমে `dist[]` Array তৈরি করব এবং সব Distance Infinity রাখব।
2. Source Node-এর Distance `0` করব।
3. Min Heap-এ `{0, src}` Insert করব।
4. যতক্ষণ Priority Queue খালি না হবে:
   - সবচেয়ে কম Distance-এর Node বের করব।
   - বের করা Distance পুরোনো কি না Check করব।
   - পুরোনো হলে Skip করব।
   - না হলে তার সব Neighbor Visit করব।
   - নতুন Distance Calculate করব।
   - নতুন Distance ছোট হলে `dist[]` Update করব এবং Priority Queue-তে Push করব।
5. Priority Queue খালি হলে `dist[]` Return করব।

---

## ৫. Dry Run — প্রতিটি Step বুঝি

Source Node:

```cpp
src = 0;
```

Initial State:

```text
dist = [0, INF, INF, INF, INF]

pq = {(0, 0)}
```

### Step 1: Node 0 Process করি

Priority Queue থেকে বের হবে:

```text
{0, 0}
```

Node `0`-এর Neighbor:

```text
(1, 4), (2, 8)
```

Node `1`-এর জন্য:

```text
0 + 4 = 4
```

তাই:

```cpp
dist[1] = 4;
```

Node `2`-এর জন্য:

```text
0 + 8 = 8
```

তাই:

```cpp
dist[2] = 8;
```

এখন:

```text
dist = [0, 4, 8, INF, INF]

pq = {
    {4, 1},
    {8, 2}
}
```

### Step 2: Node 1 Process করি

সবচেয়ে ছোট Distance হলো:

```text
{4, 1}
```

Node `1`-এর Neighbor:

```text
(0, 4), (4, 6), (2, 3)
```

Node `0`:

```text
4 + 4 = 8
```

আগের Distance `0`, তাই Update হবে না।

Node `4`:

```text
4 + 6 = 10
```

তাই:

```cpp
dist[4] = 10;
```

Node `2`:

```text
4 + 3 = 7
```

আগের Distance ছিল `8`।

নতুন Distance `7` ছোট।

তাই:

```cpp
dist[2] = 7;
```

এখন:

```text
dist = [0, 4, 7, INF, 10]

pq = {
    {7, 2},
    {8, 2},
    {10, 4}
}
```

লক্ষ্য করো, `{8, 2}` এখনো Priority Queue-তে আছে। কিন্তু Node `2`-এর Distance ইতোমধ্যে `7` হয়ে গেছে।

### Step 3: Node 2 Process করি

Extract:

```text
{7, 2}
```

Neighbor:

```text
(0, 8), (3, 2), (1, 3)
```

Node `0`:

```text
7 + 8 = 15
```

আগের Distance `0`, তাই Update হবে না।

Node `3`:

```text
7 + 2 = 9
```

তাই:

```cpp
dist[3] = 9;
```

Node `1`:

```text
7 + 3 = 10
```

আগের Distance `4`, তাই Update হবে না।

এখন:

```text
dist = [0, 4, 7, 9, 10]
```

### Step 4: Outdated Entry Skip করি

Extract:

```text
{8, 2}
```

Check:

```cpp
if (d > dist[u])
```

এখানে:

```text
d = 8
dist[2] = 7

8 > 7
```

তাই এটি পুরোনো Entry।

আমরা Skip করব:

```cpp
continue;
```

কারণ Node `2`-এর Shortest Distance ইতোমধ্যে `7` পাওয়া গেছে।

### Step 5: Node 3 Process করি

Extract:

```text
{9, 3}
```

Neighbor:

```text
(2, 2), (4, 10)
```

Node `2`:

```text
9 + 2 = 11
```

আগের Distance `7`, তাই Update হবে না।

Node `4`:

```text
9 + 10 = 19
```

আগের Distance `10`, তাই Update হবে না।

### Step 6: Node 4 Process করি

Extract:

```text
{10, 4}
```

Neighbor:

```text
(1, 6), (3, 10)
```

Node `1`:

```text
10 + 6 = 16
```

আগের Distance `4`, তাই Update হবে না।

Node `3`:

```text
10 + 10 = 20
```

আগের Distance `9`, তাই Update হবে না।

Priority Queue এখন খালি।

তাই Algorithm শেষ।

### Final Answer

```text
dist = [0, 4, 7, 9, 10]
```

এর অর্থ:

| Source থেকে | Shortest Distance |
|---|---:|
| 0 → 0 | 0 |
| 0 → 1 | 4 |
| 0 → 2 | 7 |
| 0 → 3 | 9 |
| 0 → 4 | 10 |

---

## ৬. কেন Priority Queue ব্যবহার করি?

আমাদের প্রতিবার সবচেয়ে কম Distance-এর Node Process করতে হবে।

যদি সাধারণ Array ব্যবহার করি, তাহলে প্রতিবার Minimum Distance খুঁজতে পুরো Array Scan করতে হতে পারে।

কিন্তু Min Heap ব্যবহার করলে Minimum Element বের করা যায় \(O(\log V)\) সময়ে।

তাই Dijkstra Algorithm-এ Priority Queue ব্যবহার করলে Performance ভালো হয়।

---

## ৭. কেন Dijkstra Negative Weight-এর ক্ষেত্রে কাজ করে না?

Dijkstra ধরে নেয়:

**একবার কোনো Node-এর Minimum Distance পাওয়া গেলে সেটি আর পরিবর্তন হবে না।**

কিন্তু Negative Weight থাকলে পরে অন্য কোনো Path দিয়ে আরও ছোট Distance পাওয়া সম্ভব।

উদাহরণ:

```mermaid
graph LR
    S((S)) -->|2| A((A))
    S -->|5| B((B))
    B -->|-10| A
```

Source `S` থেকে:

প্রথমে:

```text
dist[S] = 0
dist[A] = 2
dist[B] = 5
```

Dijkstra প্রথমে `A` Process করবে, কারণ তার Distance `2`।

কিন্তু অন্য একটি Path:

```text
S → B → A

Cost = 5 + (-10) = -5
```

এখন দেখা যাচ্ছে:

```text
আগের Distance = 2
নতুন Distance = -5
```

অর্থাৎ আগের Distance আর Shortest Distance নয়।

এ কারণে Dijkstra Negative Weight-এর ক্ষেত্রে সঠিক ফলাফল নিশ্চিত করতে পারে না।

**Negative Edge Weight থাকলে Bellman-Ford Algorithm ব্যবহার করো।**

---

## ৮. Time এবং Space Complexity

ধরি:

- `V` = মোট Vertex সংখ্যা।
- `E` = মোট Edge সংখ্যা।

| Complexity | Value |
|---|---|
| Time Complexity | \(O((V + E)\log V)\) |
| Auxiliary Space | \(O(V + E)\) |

Connected Graph-এর ক্ষেত্রে Time Complexity সাধারণত এভাবে লেখা হয়:

\[
O(E\log V)
\]

---

## ৯. Interview-এর জন্য গুরুত্বপূর্ণ প্রশ্ন

1. Dijkstra's Algorithm কী?
2. কেন Dijkstra একটি Greedy Algorithm?
3. কেন Negative Weight থাকলে Dijkstra কাজ করে না?
4. কেন Priority Queue ব্যবহার করি?
5. Min Heap কী?
6. Relaxation কী?
7. কেন `dist[]` Array Infinity দিয়ে Initialize করি?
8. কেন Source-এর Distance `0` হয়?
9. Priority Queue-তে একই Vertex একাধিকবার আসতে পারে কেন?
10. Outdated Entry কী এবং কেন Skip করি?
11. Dijkstra এবং Bellman-Ford-এর মধ্যে পার্থক্য কী?
12. Unreachable Node থাকলে কী হবে?
13. কীভাবে শুধু Distance নয়, Actual Shortest Path বের করব?

---
