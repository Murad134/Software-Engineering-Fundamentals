# Graph Traversal in C++: Adjacency List, Graph Visualization, BFS & DFS

A step-by-step guide to understanding graph representation, drawing graphs using Mermaid, problem-solving approaches, and implementing BFS and DFS in C++.

---

# PART 1: ENGLISH VERSION

## 1. Given Graph (Adjacency List)

We will use the following undirected graph throughout this tutorial.

```cpp
vector<vector<int>> adj = {
    {1, 2, 3},       // 0
    {0, 2, 4},       // 1
    {0, 1, 5},       // 2
    {0, 6, 7},       // 3
    {1, 5, 8},       // 4
    {2, 4, 9},       // 5
    {3, 7},          // 6
    {3, 6, 8},       // 7
    {4, 7, 9},       // 8
    {5, 8}           // 9
};
```

### Understanding the Adjacency List

| Node | Connected Nodes |
|---|---|
| 0 | 1, 2, 3 |
| 1 | 0, 2, 4 |
| 2 | 0, 1, 5 |
| 3 | 0, 6, 7 |
| 4 | 1, 5, 8 |
| 5 | 2, 4, 9 |
| 6 | 3, 7 |
| 7 | 3, 6, 8 |
| 8 | 4, 7, 9 |
| 9 | 5, 8 |

---

## 2. How to Draw a Graph from an Adjacency List

Before solving BFS or DFS, understand how to convert an adjacency list into a graph.

### Step 1: Identify all vertices

The array contains 10 rows.

Therefore, our vertices are:

```text
0, 1, 2, 3, 4, 5, 6, 7, 8, 9
```

### Step 2: Identify the edges

For example:

```cpp
adj[0] = {1, 2, 3};
```

This means:

```text
0 -- 1
0 -- 2
0 -- 3
```

Similarly:

```cpp
adj[1] = {0, 2, 4};
```

This means:

```text
1 -- 0
1 -- 2
1 -- 4
```

**Important:** This is an undirected graph. Therefore, `0 -- 1` and `1 -- 0` represent the same edge. Draw it only once.

### Step 3: Complete Graph Visualization Using Mermaid

Copy this Mermaid code into your README.md file.

```mermaid
graph TD
    N0((0)) --- N1((1))
    N0 --- N2((2))
    N0 --- N3((3))

    N1 --- N2
    N1 --- N4((4))

    N2 --- N5((5))

    N3 --- N6((6))
    N3 --- N7((7))

    N4 --- N5
    N4 --- N8((8))

    N5 --- N9((9))

    N6 --- N7
    N7 --- N8
    N8 --- N9
```

### Graph Connection Explanation

```text
0 → 1, 2, 3
1 → 0, 2, 4
2 → 0, 1, 5
3 → 0, 6, 7
4 → 1, 5, 8
5 → 2, 4, 9
6 → 3, 7
7 → 3, 6, 8
8 → 4, 7, 9
9 → 5, 8
```

---

## 3. How to Think Before Solving a Graph Problem

Before writing code, ask yourself:

1. How many vertices are there?
2. How are the vertices connected?
3. Which node should I start from?
4. Do I need BFS or DFS?
5. Which data structure should I use?
6. Do I need a visited array?
7. Is the graph connected or disconnected?

### Select the Algorithm

| Requirement | Algorithm |
|---|---|
| Level-by-level traversal | BFS |
| Explore deeply before backtracking | DFS |
| Shortest path in an unweighted graph | BFS |
| Explore all possible paths | DFS |
| Traverse using FIFO | BFS + Queue |
| Traverse using LIFO | DFS + Stack |

### Why do we need a visited array?

Graphs can contain cycles.

Without tracking visited nodes, traversal might repeatedly visit the same nodes.

```cpp
vector<bool> visited(n, false);
```

---

# 4. BFS (Breadth-First Search)

## Concept

BFS explores nodes level by level.

It uses a Queue.

**Queue = FIFO (First In, First Out)**

### BFS Visualization

```mermaid
flowchart TD
    A["Start: 0"] --> B["Visit: 0"]
    B --> C["Visit neighbors: 1, 2, 3"]
    C --> D["Next level: 4, 5, 6, 7"]
    D --> E["Next level: 8, 9"]
    E --> F["Queue Empty: Stop"]
```

### BFS Algorithm

1. Create a visited array.
2. Create a queue.
3. Push the starting node into the queue.
4. Mark the starting node as visited.
5. While the queue is not empty:
   - Get the front node.
   - Remove it from the queue.
   - Print the node.
   - Find all unvisited neighbors.
   - Mark them visited and push them into the queue.
6. Stop when the queue becomes empty.

## BFS Dry Run

Starting node: `0`

Initial state:

```text
Queue: [0]
Visited: {0}
```

| Step | Removed | Newly Added | Queue |
|---|---|---|---|
| 1 | 0 | 1, 2, 3 | 1, 2, 3 |
| 2 | 1 | 4 | 2, 3, 4 |
| 3 | 2 | 5 | 3, 4, 5 |
| 4 | 3 | 6, 7 | 4, 5, 6, 7 |
| 5 | 4 | 8 | 5, 6, 7, 8 |
| 6 | 5 | 9 | 6, 7, 8, 9 |
| 7 | 6 | None | 7, 8, 9 |
| 8 | 7 | None | 8, 9 |
| 9 | 8 | None | 9 |
| 10 | 9 | None | Empty |

### BFS Traversal Order

```text
0 1 2 3 4 5 6 7 8 9
```

## BFS C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

void BFS(vector<vector<int>>& adj, int start) {

    int n = adj.size();

    vector<bool> visited(n, false);

    queue<int> q;

    q.push(start);
    visited[start] = true;

    while (!q.empty()) {

        int node = q.front();
        q.pop();

        cout << node << " ";

        for (int neighbor : adj[node]) {

            if (!visited[neighbor]) {

                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
}

int main() {

    vector<vector<int>> adj = {
        {1, 2, 3},
        {0, 2, 4},
        {0, 1, 5},
        {0, 6, 7},
        {1, 5, 8},
        {2, 4, 9},
        {3, 7},
        {3, 6, 8},
        {4, 7, 9},
        {5, 8}
    };

    BFS(adj, 0);

    return 0;
}
```

### Complexity

- Time Complexity: `O(V + E)`
- Space Complexity: `O(V)`

---

# 5. DFS (Depth-First Search)

## Concept

DFS explores one path as deeply as possible before backtracking.

It can be implemented using:

1. Stack (Iterative DFS)
2. Recursion (Recursive DFS)

### DFS Visualization

```mermaid
flowchart TD
    A["Start: 0"] --> B["Visit: 0"]
    B --> C["Visit: 1"]
    C --> D["Visit: 2"]
    D --> E["Visit: 5"]
    E --> F["Visit: 4"]
    F --> G["Visit: 8"]
    G --> H["Visit: 7"]
    H --> I["Visit: 3"]
    I --> J["Visit: 6"]
    J --> K["Visit: 9"]
```

The traversal shown follows the recursive DFS neighbor order of the given adjacency list.

## 5.1 DFS Using Stack (Iterative)

### Stack Concept

Stack follows:

**LIFO = Last In, First Out**

Example:

```text
Push 1
Push 2
Push 3

Stack: [1, 2, 3]

Pop → 3
Pop → 2
Pop → 1
```

### DFS Algorithm

1. Create a visited array.
2. Create a stack.
3. Push the starting node.
4. While the stack is not empty:
   - Get the top node.
   - Pop it.
   - If already visited, skip it.
   - Otherwise, mark it visited.
   - Print the node.
   - Push its unvisited neighbors in reverse order.
5. Stop when the stack is empty.

### DFS Dry Run

Starting node: `0`

| Step | Popped | Newly Added | Stack (Top at Right) |
|---|---|---|---|
| 1 | 0 | 3, 2, 1 | 3, 2, 1 |
| 2 | 1 | 4, 2 | 3, 2, 4, 2 |
| 3 | 2 | 5 | 3, 2, 4, 5 |
| 4 | 5 | 9, 4 | 3, 2, 4, 9, 4 |
| 5 | 4 | 8 | 3, 2, 4, 9, 8 |
| 6 | 8 | 9, 7 | 3, 2, 4, 9, 9, 7 |
| 7 | 7 | 6, 3 | 3, 2, 4, 9, 9, 6, 3 |
| 8 | 3 | 6 | 3, 2, 4, 9, 9, 6, 6 |
| 9 | 6 | None | 3, 2, 4, 9, 9, 6 |
| 10 | 6 | Already visited | 3, 2, 4, 9, 9 |
| 11 | 9 | None | 3, 2, 4, 9 |

Remaining stack elements are skipped because they are already visited.

### DFS Traversal Order

```text
0 1 2 5 4 8 7 3 6 9
```

### DFS Stack C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

void DFS(vector<vector<int>>& adj, int start) {

    int n = adj.size();

    vector<bool> visited(n, false);

    stack<int> st;

    st.push(start);

    while (!st.empty()) {

        int node = st.top();
        st.pop();

        if (visited[node]) {
            continue;
        }

        visited[node] = true;

        cout << node << " ";

        for (int i = adj[node].size() - 1; i >= 0; i--) {

            int neighbor = adj[node][i];

            if (!visited[neighbor]) {
                st.push(neighbor);
            }
        }
    }
}

int main() {

    vector<vector<int>> adj = {
        {1, 2, 3},
        {0, 2, 4},
        {0, 1, 5},
        {0, 6, 7},
        {1, 5, 8},
        {2, 4, 9},
        {3, 7},
        {3, 6, 8},
        {4, 7, 9},
        {5, 8}
    };

    DFS(adj, 0);

    return 0;
}
```

## 5.2 DFS Using Recursion

Recursive DFS uses the function call stack internally.

### DFS Recursive Code

```cpp
#include <bits/stdc++.h>
using namespace std;

void DFS(int node,
         vector<vector<int>>& adj,
         vector<bool>& visited) {

    visited[node] = true;

    cout << node << " ";

    for (int neighbor : adj[node]) {

        if (!visited[neighbor]) {
            DFS(neighbor, adj, visited);
        }
    }
}

int main() {

    vector<vector<int>> adj = {
        {1, 2, 3},
        {0, 2, 4},
        {0, 1, 5},
        {0, 6, 7},
        {1, 5, 8},
        {2, 4, 9},
        {3, 7},
        {3, 6, 8},
        {4, 7, 9},
        {5, 8}
    };

    vector<bool> visited(adj.size(), false);

    DFS(0, adj, visited);

    return 0;
}
```

Output:

```text
0 1 2 5 4 8 7 3 6 9
```

---

# 6. BFS vs DFS Comparison

| Feature | BFS | DFS |
|---|---|---|
| Full Form | Breadth-First Search | Depth-First Search |
| Data Structure | Queue | Stack |
| Principle | FIFO | LIFO |
| Traversal | Level by level | Depth first |
| Shortest Path | Yes, in unweighted graphs | Not guaranteed |
| Time Complexity | O(V + E) | O(V + E) |
| Space Complexity | O(V) | O(V) |

Where:

- `V` = Number of vertices.
- `E` = Number of edges.

---

# PART 2: বাংলা ভার্সন

## ১. Adjacency List থেকে Graph বোঝা

প্রথমে নিচের array-টি দেখো:

```cpp
vector<vector<int>> adj = {
    {1, 2, 3},
    {0, 2, 4},
    {0, 1, 5},
    {0, 6, 7},
    {1, 5, 8},
    {2, 4, 9},
    {3, 7},
    {3, 6, 8},
    {4, 7, 9},
    {5, 8}
};
```

এখানে প্রতিটি index একটি node এবং তার ভিতরের সংখ্যাগুলো connected node নির্দেশ করে।

| Node | Connected Nodes |
|---|---|
| 0 | 1, 2, 3 |
| 1 | 0, 2, 4 |
| 2 | 0, 1, 5 |
| 3 | 0, 6, 7 |
| 4 | 1, 5, 8 |
| 5 | 2, 4, 9 |
| 6 | 3, 7 |
| 7 | 3, 6, 8 |
| 8 | 4, 7, 9 |
| 9 | 5, 8 |

## ২. Array দেখে কীভাবে Graph আঁকবে?

### Step 1: Node বের করো

আমাদের array-তে ১০টি row আছে।

তাই node হবে:

```text
0, 1, 2, 3, 4, 5, 6, 7, 8, 9
```

### Step 2: Connection বের করো

যেমন:

```cpp
adj[0] = {1, 2, 3};
```

এর মানে:

```text
0 -- 1
0 -- 2
0 -- 3
```

আবার:

```cpp
adj[1] = {0, 2, 4};
```

এর মানে:

```text
1 -- 0
1 -- 2
1 -- 4
```

এভাবে সব node-এর connection বের করবে।

মনে রাখবে, undirected graph-এ একই edge দুইবার array-তে থাকলেও diagram-এ একবার আঁকবে।

### Step 3: Mermaid দিয়ে Complete Graph আঁকো

নিচের code-টি README.md-তে ব্যবহার করো:

```mermaid
graph TD
    N0((0)) --- N1((1))
    N0 --- N2((2))
    N0 --- N3((3))

    N1 --- N2
    N1 --- N4((4))

    N2 --- N5((5))

    N3 --- N6((6))
    N3 --- N7((7))

    N4 --- N5
    N4 --- N8((8))

    N5 --- N9((9))

    N6 --- N7
    N7 --- N8
    N8 --- N9
```

## ৩. Graph Problem দেখলে কীভাবে চিন্তা করবে?

প্রথমে এই প্রশ্নগুলো নিজেকে করবে:

1. মোট কয়টি node আছে?
2. কোন node-এর সাথে কোন node connected?
3. Starting node কোনটি?
4. BFS নাকি DFS ব্যবহার করতে হবে?
5. Queue নাকি Stack ব্যবহার করতে হবে?
6. Visited array লাগবে কি?

### কোন ক্ষেত্রে কোন Algorithm?

| প্রয়োজন | Algorithm |
|---|---|
| Level by level traversal | BFS |
| গভীরে গিয়ে explore করা | DFS |
| Unweighted graph-এর shortest path | BFS |
| Stack ব্যবহার করে traversal | DFS |
| Queue ব্যবহার করে traversal | BFS |

### Visited Array কেন লাগবে?

Graph-এ cycle থাকতে পারে। একই node বারবার visit করা আটকানোর জন্য visited array ব্যবহার করি।

```cpp
vector<bool> visited(n, false);
```

---

## ৪. BFS (Breadth-First Search)

### BFS কী?

BFS প্রথমে starting node-এর কাছের node-গুলো visit করে। তারপর পরবর্তী level-এ যায়।

এখানে Queue ব্যবহার করা হয়।

**Queue = FIFO (First In, First Out)**

### BFS Visualization

```mermaid
flowchart TD
    A["Start: 0"] --> B["Visit: 0"]
    B --> C["Visit: 1, 2, 3"]
    C --> D["Visit: 4, 5, 6, 7"]
    D --> E["Visit: 8, 9"]
    E --> F["Queue Empty: Stop"]
```

### BFS Algorithm

1. Visited array তৈরি করো।
2. Queue তৈরি করো।
3. Starting node Queue-তে push করো।
4. Starting node visited করো।
5. যতক্ষণ Queue empty না হবে:
   - Front node বের করো।
   - Node-টি print করো।
   - তার unvisited neighbor বের করো।
   - Neighbor-গুলো visited করে Queue-তে push করো।
6. Queue empty হলে শেষ।

### BFS Dry Run

Starting node:

```cpp
start = 0;
```

| Step | Pop | নতুন Node | Queue |
|---|---|---|---|
| 1 | 0 | 1, 2, 3 | 1, 2, 3 |
| 2 | 1 | 4 | 2, 3, 4 |
| 3 | 2 | 5 | 3, 4, 5 |
| 4 | 3 | 6, 7 | 4, 5, 6, 7 |
| 5 | 4 | 8 | 5, 6, 7, 8 |
| 6 | 5 | 9 | 6, 7, 8, 9 |
| 7 | 6 | নেই | 7, 8, 9 |
| 8 | 7 | নেই | 8, 9 |
| 9 | 8 | নেই | 9 |
| 10 | 9 | নেই | Empty |

Final BFS Output:

```text
0 1 2 3 4 5 6 7 8 9
```

### BFS C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

void BFS(vector<vector<int>>& adj, int start) {

    int n = adj.size();

    vector<bool> visited(n, false);

    queue<int> q;

    q.push(start);
    visited[start] = true;

    while (!q.empty()) {

        int node = q.front();
        q.pop();

        cout << node << " ";

        for (int neighbor : adj[node]) {

            if (!visited[neighbor]) {

                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
}

int main() {

    vector<vector<int>> adj = {
        {1, 2, 3},
        {0, 2, 4},
        {0, 1, 5},
        {0, 6, 7},
        {1, 5, 8},
        {2, 4, 9},
        {3, 7},
        {3, 6, 8},
        {4, 7, 9},
        {5, 8}
    };

    BFS(adj, 0);

    return 0;
}
```

---

## ৫. DFS (Depth-First Search)

### DFS কী?

DFS একটি path ধরে যতদূর সম্ভব গভীরে যায়। এরপর আর যাওয়ার জায়গা না থাকলে backtrack করে।

DFS দুইভাবে implement করা যায়:

1. Iterative DFS → Stack ব্যবহার করে।
2. Recursive DFS → Function Call Stack ব্যবহার করে।

### DFS Visualization

```mermaid
flowchart TD
    A["Start: 0"] --> B["Visit: 1"]
    B --> C["Visit: 2"]
    C --> D["Visit: 5"]
    D --> E["Visit: 4"]
    E --> F["Visit: 8"]
    F --> G["Visit: 7"]
    G --> H["Visit: 3"]
    H --> I["Visit: 6"]
    I --> J["Visit: 9"]
```

এটি নির্দিষ্ট adjacency order অনুসারে Recursive DFS-এর traversal।

### DFS Stack Algorithm

1. Visited array তৈরি করো।
2. Stack তৈরি করো।
3. Starting node push করো।
4. যতক্ষণ Stack empty না হবে:
   - Top node বের করো।
   - Pop করো।
   - আগে visited হলে skip করো।
   - না হলে visited করো।
   - Node print করো।
   - Neighbor-গুলো reverse order-এ push করো।
5. Stack empty হলে শেষ।

**Reverse order কেন?**

কারণ Stack LIFO অনুসরণ করে। তাই adjacency list-এর বাম থেকে ডান ক্রমে visit করতে চাইলে neighbor-গুলো উল্টোভাবে push করতে হবে।

### DFS Dry Run

| Step | Pop | নতুন Node | Stack (Top ডান পাশে) |
|---|---|---|---|
| 1 | 0 | 3, 2, 1 | 3, 2, 1 |
| 2 | 1 | 4, 2 | 3, 2, 4, 2 |
| 3 | 2 | 5 | 3, 2, 4, 5 |
| 4 | 5 | 9, 4 | 3, 2, 4, 9, 4 |
| 5 | 4 | 8 | 3, 2, 4, 9, 8 |
| 6 | 8 | 9, 7 | 3, 2, 4, 9, 9, 7 |
| 7 | 7 | 6, 3 | 3, 2, 4, 9, 9, 6, 3 |
| 8 | 3 | 6 | 3, 2, 4, 9, 9, 6, 6 |
| 9 | 6 | নেই | 3, 2, 4, 9, 9, 6 |
| 10 | 6 | Already visited | 3, 2, 4, 9, 9 |
| 11 | 9 | নেই | 3, 2, 4, 9 |

Final DFS Output:

```text
0 1 2 5 4 8 7 3 6 9
```

### DFS Using Stack: C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

void DFS(vector<vector<int>>& adj, int start) {

    int n = adj.size();

    vector<bool> visited(n, false);

    stack<int> st;

    st.push(start);

    while (!st.empty()) {

        int node = st.top();
        st.pop();

        if (visited[node]) {
            continue;
        }

        visited[node] = true;

        cout << node << " ";

        for (int i = adj[node].size() - 1; i >= 0; i--) {

            int neighbor = adj[node][i];

            if (!visited[neighbor]) {
                st.push(neighbor);
            }
        }
    }
}

int main() {

    vector<vector<int>> adj = {
        {1, 2, 3},
        {0, 2, 4},
        {0, 1, 5},
        {0, 6, 7},
        {1, 5, 8},
        {2, 4, 9},
        {3, 7},
        {3, 6, 8},
        {4, 7, 9},
        {5, 8}
    };

    DFS(adj, 0);

    return 0;
}
```

### DFS Using Recursion

```cpp
#include <bits/stdc++.h>
using namespace std;

void DFS(int node,
         vector<vector<int>>& adj,
         vector<bool>& visited) {

    visited[node] = true;

    cout << node << " ";

    for (int neighbor : adj[node]) {

        if (!visited[neighbor]) {
            DFS(neighbor, adj, visited);
        }
    }
}

int main() {

    vector<vector<int>> adj = {
        {1, 2, 3},
        {0, 2, 4},
        {0, 1, 5},
        {0, 6, 7},
        {1, 5, 8},
        {2, 4, 9},
        {3, 7},
        {3, 6, 8},
        {4, 7, 9},
        {5, 8}
    };

    vector<bool> visited(adj.size(), false);

    DFS(0, adj, visited);

    return 0;
}
```

---

## ৬. BFS vs DFS

| বিষয় | BFS | DFS |
|---|---|---|
| Data Structure | Queue | Stack |
| Principle | FIFO | LIFO |
| Traversal | Level by level | Depth first |
| Shortest Path | Unweighted graph-এ পাওয়া যায় | নিশ্চিত নয় |
| Time Complexity | O(V + E) | O(V + E) |
| Space Complexity | O(V) | O(V) |

---