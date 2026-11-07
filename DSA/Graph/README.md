# Graph Algorithms & Data Structures: Time and Space Complexity

##### Adjacency List
হলো Graph Represent করার একটি পদ্ধতি, যেখানে প্রতিটি Vertex-এর Connected Neighbor এবং তাদের Edge Weight Store করা হয়।

## 1. BFS (Breadth-First Search)

### What is BFS?

BFS (Breadth-First Search) হলো একটি Graph Traversal Algorithm, যা একটি নির্দিষ্ট Starting Node থেকে Level by Level অর্থাৎ কাছের Node-গুলো আগে Visit করে। BFS-এ Queue (FIFO) ব্যবহার করা হয়।

**Time Complexity: `O(V + E)`**

- BFS প্রতিটি Vertex সর্বোচ্চ একবার Visit করে।
- প্রতিটি Vertex-এর Adjacent Edge Check করা হয়।
- তাই Time Complexity `O(V + E)`।

**Space Complexity: `O(V)`**

- Visited Array এবং Queue ব্যবহার করা হয়।
- Worst Case-এ Queue-তে সর্বোচ্চ `V` টি Vertex থাকতে পারে।
- তাই Space Complexity `O(V)`।

## 2. DFS (Depth-First Search)

### What is DFS?

DFS (Depth-First Search) হলো একটি Graph Traversal Algorithm, যা একটি Starting Node থেকে শুরু করে যতদূর সম্ভব একটি Path অনুসরণ করে। এরপর Backtrack করে অন্য Path Explore করে। DFS-এ Recursion অথবা Stack ব্যবহার করা হয়।

**Time Complexity: `O(V + E)`**

- DFS প্রতিটি Vertex সর্বোচ্চ একবার Visit করে।
- প্রতিটি Vertex-এর Adjacent Edge Check করা হয়।
- তাই Time Complexity `O(V + E)`।

**Space Complexity: `O(V)`**

- Visited Array এবং Recursion Stack (অথবা Explicit Stack) ব্যবহার করা হয়।
- Worst Case-এ Stack-এ `V` টি Vertex থাকতে পারে।
- তাই Space Complexity `O(V)`।

## 3. Kruskal's Algorithm

### What is Kruskal's Algorithm?

Kruskal's Algorithm হলো একটি Greedy Minimum Spanning Tree (MST) Algorithm, যা Weighted Undirected Graph-এর Edge-গুলোকে Weight অনুযায়ী ছোট থেকে বড় ক্রমে Sort করে। এরপর Cycle তৈরি না করে সবচেয়ে কম Weight-এর Edge নির্বাচন করে MST তৈরি করে।

**Time Complexity: `O(E log E)`**

- প্রথমে সব Edge Weight অনুযায়ী Sort করতে হয়।
- Sorting-এর Time Complexity `O(E log E)`।
- এরপর DSU (Disjoint Set Union) ব্যবহার করে Cycle Check করা হয়।
- DSU-এর Operation প্রায় Constant Time (Amortized)।
- তাই মোট Time Complexity `O(E log E)`।

**Space Complexity: `O(V + E)`**

- Edge List সংরক্ষণের জন্য `O(E)` Space লাগে।
- DSU-এর Parent এবং Size/Rank Array-এর জন্য `O(V)` Space লাগে।
- তাই মোট Space Complexity `O(V + E)`।

## 4. Prim's Algorithm

### What is Prim's Algorithm?

Prim's Algorithm হলো একটি Greedy Minimum Spanning Tree (MST) Algorithm, যা একটি Starting Vertex থেকে শুরু করে প্রতিবার সবচেয়ে কম Weight-এর Edge নির্বাচন করে Tree বড় করতে থাকে। এভাবে সব Vertex Connect করে MST তৈরি করে।

**Time Complexity: `O((V + E) log V)`**

- Min Heap ব্যবহার করে সবচেয়ে কম Weight-এর Edge নির্বাচন করা হয়।
- প্রতিটি Vertex এবং তার Adjacent Edge Process করতে হয়।
- Min Heap-এর Insert এবং Extract Operation-এর জন্য `O(log V)` সময় লাগে।
- তাই Adjacency List + Min Heap ব্যবহার করলে Time Complexity `O((V + E) log V)`।

**Space Complexity: `O(V + E)`**

- Adjacency List-এর জন্য `O(V + E)` Space লাগে।
- Min Heap এবং Visited Array-এর জন্য অতিরিক্ত Space লাগে।
- তাই মোট Space Complexity `O(V + E)`।

## 5. Dijkstra's Algorithm

### What is Dijkstra's Algorithm?

Dijkstra's Algorithm হলো একটি Greedy Shortest Path Algorithm, যা একটি Weighted Graph-এর নির্দিষ্ট Starting Node (Source) থেকে অন্য সব Reachable Node-এ যাওয়ার সর্বনিম্ন Distance বের করে। এটি Negative Edge Weight-এর ক্ষেত্রে সঠিক ফলাফল নিশ্চিত করতে পারে না।

**Time Complexity: `O((V + E) log V)`**

- Min Heap থেকে সর্বনিম্ন Distance-এর Node বের করতে `O(log V)` সময় লাগে।
- প্রতিটি Vertex Process করা হয় এবং তার Adjacent Edge Relax করা হয়।
- Min Heap-এর Insert এবং Extract Operation-এর জন্য Logarithmic Time লাগে।
- তাই Adjacency List + Min Heap ব্যবহার করলে Time Complexity `O((V + E) log V)`।

**Space Complexity: `O(V + E)`**

- Adjacency List-এর জন্য `O(V + E)` Space লাগে।
- Distance Array এবং Parent Array-এর জন্য `O(V)` Space লাগে।
- Lazy Priority Queue Implementation-এ Heap-এ সর্বোচ্চ `O(E)` Entry থাকতে পারে।
- তাই মোট Space Complexity `O(V + E)`।

## 6. Min Heap

### What is Min Heap?

Min Heap হলো একটি Complete Binary Tree-based Data Structure, যেখানে Parent Node-এর Value তার Child Nodes-এর Value থেকে ছোট বা সমান থাকে। তাই সবচেয়ে ছোট Element সবসময় Root-এ থাকে।

### Time Complexity

| Operation | Time Complexity | Explanation |
|---|---|---|
| Insert | `O(log N)` | নতুন Element Insert করে Heap Property ঠিক রাখতে হয়। |
| Extract Min | `O(log N)` | Root Remove করে Heap Property ঠিক রাখতে হয়। |
| Get Min | `O(1)` | সবচেয়ে ছোট Element সবসময় Root-এ থাকে। |
| Build Heap | `O(N)` | Bottom-up পদ্ধতিতে Heap তৈরি করা হয়। |
| Search | `O(N)` | নির্দিষ্ট Element খুঁজতে Worst Case-এ সব Element Check করতে হয়। |

**Space Complexity: `O(N)`**

- Min Heap-এ মোট `N` টি Element সংরক্ষণ করা হয়।
- তাই Space Complexity `O(N)`।

---
## What is MST (Minimum Spanning Tree)?

MST (Minimum Spanning Tree) হলো একটি Connected, Undirected, Weighted Graph-এর এমন একটি Subgraph, যা সব Vertex-কে Connect করে, কোনো Cycle তৈরি করে না এবং সব Edge-এর মোট Weight সর্বনিম্ন রাখে।

### Important Properties of MST

- Connected: Graph-এর প্রতিটি Vertex একে অপরের সাথে Connected থাকবে।

- No Cycle: MST-তে কোনো Cycle থাকবে না।

- Minimum Weight: সব Selected Edge-এর Total Weight সর্বনিম্ন হবে।

- V - 1 Edges: V সংখ্যক Vertex থাকলে MST-তে অবশ্যই V - 1 টি Edge থাকবে।

## 7. Quick Revision Table

| Algorithm / Data Structure | Time Complexity | Space Complexity |
|---|---|---|
| BFS | `O(V + E)` | `O(V)` |
| DFS | `O(V + E)` | `O(V)` |
| Kruskal's | `O(E log E)` | `O(V + E)` |
| Prim's | `O((V + E) log V)` | `O(V + E)` |
| Dijkstra's | `O((V + E) log V)` | `O(V + E)` |
| Min Heap | Operation-dependent | `O(N)` |

## 8. Important Terms

- `V` = Number of Vertices (Nodes)
- `E` = Number of Edges
- `N` = Number of Elements in Min Heap
- `log N` = Height of a Binary Heap

**Note:** Graph Algorithm-এর Complexity সাধারণত Adjacency List ভিত্তিক Implementation ধরে দেওয়া হয়েছে। Prim's Algorithm-এর জন্য Binary Min Heap এবং Dijkstra's Algorithm-এর জন্য Lazy Priority Queue ব্যবহার করা হয়েছে।