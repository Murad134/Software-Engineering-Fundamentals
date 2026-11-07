# Graph Traversal — BFS & DFS

## Table of Contents

1. [DFS (Depth First Search)](#1-dfs-depth-first-search)
   - [Graph Representation](#graph-representation-dfs)
   - [Stack Execution](#step-by-step-stack-execution)
   - [DFS Traversal](#dfs-traversal)
   - [C++ Implementation](#cpp-code-iterative-dfs)
2. [BFS (Breadth First Search)](#2-bfs-breadth-first-search)
   - [Graph Representation](#graph-representation-bfs)
   - [Queue Execution](#step-by-step-queue-execution)
   - [BFS Traversal](#bfs-traversal)
   - [C++ Implementation](#cpp-code-bfs)
3. [BFS vs DFS](#3-bfs-vs-dfs)

---

# 1. DFS (Depth First Search)

**DFS (Depth First Search)** হলো একটি Graph Traversal Algorithm, যেখানে একটি Node থেকে শুরু করে যতদূর সম্ভব একটি Path অনুসরণ করা হয়। এরপর প্রয়োজন হলে Backtracking করা হয়।

DFS-এ **Stack (LIFO)** ব্যবহার করা হয়।

- LIFO = Last In, First Out
- সর্বশেষে Push করা Node প্রথমে Pop হবে।
- Visited Array ব্যবহার করে একই Node একাধিকবার Visit করা বন্ধ করা হয়।

## Graph Representation (DFS)

```text
1 → 2, 6
2 → 1, 3, 4
3 → 2
4 → 2, 5
5 → 4
6 → 1, 7, 9
7 → 6, 8
8 → 7
9 → 6
```

**Starting Node:** 1

## Step-by-step Stack Execution

Stack-এর বাম পাশে Bottom এবং ডান পাশে Top দেখানো হয়েছে।

| Step | Pop | Visited | Stack (Bottom → Top) |
|---|---:|---|---|
| 1 | 1 | 1 | `[6, 2]` |
| 2 | 2 | 1, 2 | `[6, 4, 3]` |
| 3 | 3 | 1, 2, 3 | `[6, 4]` |
| 4 | 4 | 1, 2, 3, 4 | `[6, 5]` |
| 5 | 5 | 1, 2, 3, 4, 5 | `[6]` |
| 6 | 6 | 1, 2, 3, 4, 5, 6 | `[9, 7]` |
| 7 | 7 | 1, 2, 3, 4, 5, 6, 7 | `[9, 8]` |
| 8 | 8 | 1, 2, 3, 4, 5, 6, 7, 8 | `[9]` |
| 9 | 9 | 1, 2, 3, 4, 5, 6, 7, 8, 9 | `[]` |

## DFS Traversal

```text
1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9
```

## C++ Code (Iterative DFS)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<vector<int>> adj(10);

    adj[1] = {2, 6};
    adj[2] = {1, 3, 4};
    adj[3] = {2};
    adj[4] = {2, 5};
    adj[5] = {4};
    adj[6] = {1, 7, 9};
    adj[7] = {6, 8};
    adj[8] = {7};
    adj[9] = {6};

    vector<bool> visited(10, false);
    stack<int> st;

    st.push(1);
    visited[1] = true;

    while (!st.empty()) {
        int node = st.top();
        st.pop();

        cout << node << " ";

        // Reverse order to preserve adjacency order
        for (int i = (int)adj[node].size() - 1; i >= 0; i--) {
            int neighbor = adj[node][i];

            if (!visited[neighbor]) {
                visited[neighbor] = true;
                st.push(neighbor);
            }
        }
    }

    return 0;
}
```

**Output:**

```text
1 2 3 4 5 6 7 8 9
```

**Complexity Analysis:**

- Time Complexity: `O(V + E)`
- Space Complexity: `O(V)`

---

# 2. BFS (Breadth First Search)

**BFS (Breadth First Search)** হলো একটি Graph Traversal Algorithm, যেখানে Starting Node থেকে শুরু করে Level by Level বা কাছের Node আগে Visit করা হয়।

BFS-এ **Queue (FIFO)** ব্যবহার করা হয়।

- FIFO = First In, First Out
- সর্বপ্রথমে Enqueue করা Node প্রথমে Dequeue হবে।
- Visited Array ব্যবহার করে একই Node একাধিকবার Queue-তে প্রবেশ করা বন্ধ করা হয়।

## Graph Representation (BFS)

```text
1 → 2
2 → 1, 3, 4
3 → 2
4 → 2, 5, 6
5 → 4
6 → 4
```

**Starting Node:** 1

## Step-by-step Queue Execution

Queue-এর বাম পাশে Front এবং ডান পাশে Rear দেখানো হয়েছে।

| Step | Dequeue | Visited | Queue (Front → Rear) |
|---|---:|---|---|
| 1 | 1 | 1 | `[2]` |
| 2 | 2 | 1, 2 | `[3, 4]` |
| 3 | 3 | 1, 2, 3 | `[4]` |
| 4 | 4 | 1, 2, 3, 4 | `[5, 6]` |
| 5 | 5 | 1, 2, 3, 4, 5 | `[6]` |
| 6 | 6 | 1, 2, 3, 4, 5, 6 | `[]` |

## BFS Traversal

```text
1 → 2 → 3 → 4 → 5 → 6
```

## C++ Code (BFS)

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<vector<int>> adj(7);

    adj[1] = {2};
    adj[2] = {1, 3, 4};
    adj[3] = {2};
    adj[4] = {2, 5, 6};
    adj[5] = {4};
    adj[6] = {4};

    vector<bool> visited(7, false);
    queue<int> q;

    q.push(1);
    visited[1] = true;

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

    return 0;
}
```

**Output:**

```text
1 2 3 4 5 6
```

**Complexity Analysis:**

- Time Complexity: `O(V + E)`
- Space Complexity: `O(V)`

---

# 3. BFS vs DFS

| বিষয় | BFS | DFS |
|---|---|---|
| Full Form | Breadth First Search | Depth First Search |
| Data Structure | Queue | Stack |
| Principle | FIFO | LIFO |
| Traversal | Level by Level | Depth by Depth |
| Visited | Enqueue করার সময় | Push করার সময় |
| Shortest Path | Unweighted Graph-এ পাওয়া যায় | Guaranteed নয় |
| Time Complexity | `O(V + E)` | `O(V + E)` |
| Space Complexity | `O(V)` | `O(V)` |

## Important Concepts for Interviews

1. **BFS:** প্রথমে কাছের Node Visit করে, তারপর পরবর্তী Level-এ যায়।
2. **DFS:** একটি Path ধরে যতদূর সম্ভব যায়, তারপর Backtracking করে।
3. **Queue:** FIFO Principle অনুসরণ করে।
4. **Stack:** LIFO Principle অনুসরণ করে।
5. **Visited Array:** একই Node বারবার Visit করা প্রতিরোধ করে।
6. **BFS Shortest Path:** Unweighted Graph-এ Minimum Number of Edges-এর Path খুঁজে বের করতে পারে।
7. **Graph Complexity:** Adjacency List ব্যবহার করলে BFS ও DFS-এর Time Complexity `O(V + E)`।

## Final Note

- BFS → Queue → Level Order Traversal
- DFS → Stack → Depth First Traversal
- Both → Visited Array + Adjacency List

**Remember:** Graph-এর Neighbor Order পরিবর্তন হলে BFS এবং DFS Traversal Order-ও পরিবর্তিত হতে পারে।