# Data Structures and Algorithms (Exam Preparation)

## 1. What is an Array?

An array is a data structure that stores multiple elements of the same data type in consecutive memory locations. Each element can be accessed using an index, which usually starts from 0.

---

## 2. Difference Between Array and Linked List

| Array | Linked List |
|---|---|
| Stores elements in consecutive memory locations. | Stores elements in separate memory locations connected through pointers. |
| Usually has a fixed size. | Has a dynamic size. |
| Supports direct access using an index. | Requires sequential traversal to access an element. |
| Access time is O(1). | Access time is O(n). |
| Insertion and deletion may require shifting elements. | Insertion and deletion require updating pointers. |
| Uses less extra memory. | Requires extra memory for pointers. |
| Better cache performance. | Generally poorer cache performance. |
| Implementation is simple. | Implementation is comparatively complex. |

---

## 3. What is a Linked List?

A Linked List is a linear data structure where elements are stored in separate memory locations and connected through pointers. Each element is called a node, which contains data and one or more pointers to connect with other nodes.

Each node generally contains two parts:

1. **Data:** Stores the actual value.
2. **Pointer:** Stores the address of another node.

### Types of Linked List

**1. Singly Linked List**

A singly linked list is a type of linked list where each node contains data and a pointer to the next node. We can traverse it only in the forward direction. The last node points to NULL.

**2. Doubly Linked List**

A doubly linked list is a type of linked list where each node contains data and two pointers: one points to the previous node and another points to the next node. We can traverse it in both forward and backward directions.

**3. Circular Singly Linked List**

A circular singly linked list is a type of linked list where the last node points back to the first node instead of NULL. It allows continuous traversal in the forward direction.

---

## 4. What is a Stack? Explain its Operations.

### What is a Stack?

A Stack is a linear data structure that follows the LIFO (Last In, First Out) principle. It means the element that is inserted last will be removed first.

### Basic Operations of Stack

| Operation | Explanation |
|---|---|
| Push | Inserts a new element at the top of the stack. |
| Pop | Removes the top element from the stack. |
| Peek / Top | Returns the top element without removing it. |
| isEmpty() | Checks whether the stack is empty. |
| isFull() | Checks whether the stack is full in a fixed-size implementation. |

---

## 5. What is a Queue? Explain its Operations.

### What is a Queue?

A Queue is a linear data structure that follows the FIFO (First In, First Out) principle. It means the element inserted first will be removed first.

Insertion happens at the Rear, and deletion happens at the Front.

**Example:** People standing in a line to buy tickets.

### Queue Operations

| Operation | Explanation |
|---|---|
| Enqueue | Adds a new element at the rear of the queue. |
| Dequeue | Removes an element from the front of the queue. |
| Peek / Front | Returns the front element without removing it. |
| Rear | Returns the last element of the queue. |
| isEmpty() | Checks whether the queue is empty. |
| isFull() | Checks whether the queue is full in a fixed-size implementation. |

---

## 6. Difference Between Stack and Queue

| Stack | Queue |
|---|---|
| Follows LIFO (Last In, First Out). | Follows FIFO (First In, First Out). |
| Main operations are Push, Pop and Peek. | Main operations are Enqueue, Dequeue, Front and Rear. |
| Insertion and deletion happen at the same end (Top). | Insertion happens at Rear and deletion happens at Front. |
| Used in function call management, expression evaluation and undo operations. | Used in CPU scheduling, printer management and BFS in graphs. |
| Example: Browser back button and reversing a word. | Example: Ticket counter line and customer service queue. |
| Push, Pop and Peek take O(1) time. | Enqueue, Dequeue, Front and Rear take O(1) time in standard implementations. |
| Typically implemented using arrays or linked lists. | Typically implemented using arrays, linked lists or circular buffers. |

---

## 7. What is a Tree? Explain its Basic Terminology.

### What is a Tree?

A Tree is a non-linear hierarchical data structure that consists of nodes connected by edges. It starts with a top node called the Root and contains parent-child relationships.

**Example:** A family tree or folder structure in a computer.

### Basic Terminology of Tree

| Term | Explanation |
|---|---|
| Node | A basic element of a tree that stores data. |
| Root | The topmost node of a tree. It has no parent. |
| Edge | A connection between two nodes. |
| Parent | A node that has one or more child nodes. |
| Child | A node directly connected below another node. |
| Siblings | Nodes that have the same parent. |
| Leaf Node | A node that has no children. |
| Internal Node | A node that has at least one child. |
| Degree of Node | The number of children a node has. |
| Level | The position of a node in the tree, starting from level 0 for the root. |
| Depth | The number of edges from the root to a particular node. |
| Height | The number of edges in the longest path from a node to a leaf. |
| Subtree | A smaller tree formed from any node and its descendants. |

---

## 8. What is a Binary Search Tree (BST)?

A Binary Search Tree (BST) is a type of Binary Tree where each node has at most two children and follows a specific ordering rule:

- The left subtree contains smaller values than the parent node.
- The right subtree contains greater values than the parent node.
- Both left and right subtrees also follow the BST rules.

### Basic Operations

| Operation | Explanation |
|---|---|
| Insertion | Adds a new node in the correct position. |
| Searching | Finds a specific value in the tree. |
| Deletion | Removes a node from the tree. |
| Traversal | Visits all nodes in the tree. |

---
## graph
A graph is a non-linear data structure consisting of vertices (nodes) and edges (connections). It is used to represent relationships between different objects. Unlike arrays and linked lists, graphs do not store elements in a fixed sequential order.
## 9. Difference Between Graph and Tree

| Graph | Tree |
|---|---|
| A collection of vertices (nodes) and edges. | A hierarchical data structure of nodes and edges. |
| Can have cycles. | Cannot have cycles. |
| Does not necessarily have a root node. | Has a root node. |
| A node can have multiple connections. | Each node (except root) has only one parent. |
| Can be connected or disconnected. | Always connected. |
| Can have any number of edges. | For n nodes, it has exactly n−1 edges. |
| Example: Social networks and road maps. | Example: File systems and family trees. |
| Used in network and route management. | Used in hierarchical data management. |

---

## 10. What is Hashing and a Hash Table?

### 1. Hashing

Hashing is a technique that converts a key into a specific index using a Hash Function. It helps to store and search data quickly.

### 2. Hash Table

A Hash Table is a data structure that stores data in key-value pairs. It uses a hash function to calculate the index where data will be stored.

### Basic Operations

- **Insert:** Adds a new key-value pair.
- **Search:** Finds data using its key.
- **Delete:** Removes data using its key.

### Example

Suppose we want to store a student's ID using this hash function:

`hash(key) = key % 10`

If the student ID is 101:

`hash(101) = 101 % 10 = 1`

So, the student's data will be stored at index 1 in the Hash Table.

---

## 11. What are Time Complexity and Space Complexity?

### 1. Time Complexity

Time Complexity measures how much time or how many operations an algorithm takes as the input size increases. It helps us understand the efficiency of an algorithm.

### 2. Space Complexity

Space Complexity measures how much memory an algorithm needs to execute as the input size increases.

### Common Time Complexities

| Complexity | Meaning |
|---|---|
| O(1) | Constant Time |
| O(log n) | Logarithmic Time |
| O(n) | Linear Time |
| O(n log n) | Linearithmic Time |
| O(n²) | Quadratic Time |

### Example

Suppose we have an array of 5 elements:

`[10, 20, 30, 40, 50]`

- **Time Complexity:** If we search for an element one by one, the algorithm may check all 5 elements. Its time complexity is O(n).
- **Space Complexity:** If we use only one extra variable to store a value, its auxiliary space complexity is O(1).

---

## 12. What is an Algorithm?

An Algorithm is a step-by-step procedure or set of instructions used to solve a particular problem or perform a specific task.

**Example:** Steps to find the largest number among three numbers.

### Characteristics of a Good Algorithm

1. **Input:** It should accept zero or more inputs.
2. **Output:** It should produce at least one output.
3. **Definiteness:** Every step should be clear and unambiguous.
4. **Finiteness:** It must finish after a finite number of steps.
5. **Effectiveness:** Every step should be simple and executable.
6. **Efficiency:** It should use time and memory resources efficiently.

---

## 13. Explain Big O Notation with Examples.

Big O notation is used to describe how the time or number of operations of an algorithm grows as the input size increases. It helps us compare the efficiency of different algorithms.

### Common Big O Notations

| Big O | Name | Simple Explanation | Example |
|---|---|---|---|
| O(1) | Constant | Takes the same time regardless of input size. | Accessing an array element by index. |
| O(log n) | Logarithmic | Reduces the search space step by step. | Binary Search. |
| O(n) | Linear | Time increases proportionally to input size. | Searching an array one by one. |
| O(n log n) | Linearithmic | Combines linear work and logarithmic steps. | Merge Sort. |
| O(n²) | Quadratic | Each element may be compared with every other element. | Nested loops. |
| O(2ⁿ) | Exponential | Work roughly doubles with each additional input. | Recursive Fibonacci (basic version). |

---

## 14. What is Recursion?

Recursion is a programming technique where a function calls itself to solve a problem. It continues until a Base Case is reached, which stops the recursion.

### Example: Factorial

Factorial of 5:

5! = 5 × 4 × 3 × 2 × 1 = 120

```cpp
int factorial(int n) {
    if (n == 1) return 1;  // Base case
    return n * factorial(n - 1); // Recursive call
}
```

### How it Works

- factorial(5) = 5 × factorial(4)
- factorial(4) = 4 × factorial(3)
- factorial(3) = 3 × factorial(2)
- factorial(2) = 2 × factorial(1)
- factorial(1) = 1 (Base case)

**Final result: 120**

### Important Parts of Recursion

- **Base Case:** The condition that stops recursion.
- **Recursive Case:** The part where the function calls itself.

---

## 15. Explain BFS and DFS.

### 1. BFS (Breadth-First Search)

BFS (Breadth-First Search) is a graph traversal algorithm that visits nodes level by level. It visits all the neighboring nodes first before moving to the next level.

- Uses a Queue (FIFO).
- Visits nodes level by level.
- Finds the shortest path in an unweighted graph.
- Time Complexity: O(V+E).

### 2. DFS (Depth-First Search)

DFS (Depth-First Search) is a graph traversal algorithm that explores one path as deeply as possible before backtracking to explore other paths.

- Uses a Stack (LIFO) or recursion.
- Goes deep into one path before exploring others.
- Does not guarantee the shortest path.
- Time Complexity: O(V+E).

---

## 16. Difference Between DFS and BFS

BFS (Breadth-First Search) and DFS (Depth-First Search) are two graph traversal algorithms used to visit nodes in a graph or tree.

| BFS (Breadth-First Search) | DFS (Depth-First Search) |
|---|---|
| BFS traverses nodes level by level. | DFS traverses as deep as possible before backtracking. |
| It uses a Queue data structure. | It uses a Stack data structure or recursion. |
| It explores all neighboring nodes before moving to the next level. | It explores one path deeply before exploring another path. |
| It can find the shortest path in an unweighted graph. | It does not guarantee the shortest path. |
| It is commonly used in shortest path and level-order traversal. | It is commonly used in cycle detection and backtracking. |
| Time complexity is O(V+E). | Time complexity is O(V+E). |

---

## 17. Difference Between Greedy Algorithm and Dynamic Programming

Greedy Algorithm and Dynamic Programming are two algorithmic techniques used to solve optimization problems.

| Greedy Algorithm | Dynamic Programming (DP) |
|---|---|
| Makes the best choice at each step. | Solves smaller subproblems and combines their results. |
| Chooses a locally optimal solution. | Considers subproblem solutions to find a global optimal solution. |
| Does not reconsider previous choices. | Stores and reuses previously computed results. |
| May not always produce the optimal solution. | Produces an optimal solution when the problem satisfies the required DP properties and is correctly formulated. |
| Usually simpler and faster to implement. | Usually requires more memory and implementation effort. |
| Examples: Kruskal's, Prim's, Huffman Coding. | Examples: 0/1 Knapsack, Fibonacci, Longest Common Subsequence (LCS). |

**In short:** Greedy makes the best immediate choice, whereas Dynamic Programming solves and reuses smaller subproblems to find the overall solution.

---

## 18. What is a Minimum Spanning Tree (MST)? Explain Prim's and Kruskal's Algorithms.

A **Minimum Spanning Tree (MST)** is a spanning tree of a connected, undirected, weighted graph that connects every vertex without forming a cycle and has the minimum possible total edge weight.

### Properties of an MST

- It connects all vertices in the graph.
- It contains exactly `V - 1` edges, where `V` is the number of vertices.
- It contains no cycles.
- Its total edge weight is as small as possible among all spanning trees of the graph.

**Example:** For edges `A-B (1)`, `B-C (2)`, `A-C (3)`, and `C-D (4)`, an MST contains `A-B`, `B-C`, and `C-D`. It connects all four vertices without a cycle, and its total weight is `1 + 2 + 4 = 7`.

### Difference Between Prim's and Kruskal's Algorithms

Both are greedy algorithms used to find an MST.

| Basis | Prim's Algorithm | Kruskal's Algorithm |
|---|---|---|
| **Approach** | Grows one tree step by step. | Starts with separate components and merges them into a tree. |
| **Edge selection** | Selects the cheapest edge connecting the current tree to a vertex outside it. | Selects the globally cheapest edge that does not create a cycle. |
| **Starting point** | Starts from any vertex. | Does not require a starting vertex. |
| **Data structure** | Usually uses a priority queue (min-heap). | Uses a Disjoint Set (Union-Find). |
| **Cycle handling** | Adds an unvisited vertex, avoiding cycles. | Explicitly checks for cycles before adding an edge. |
| **Graph suitability** | Often preferred for dense graphs. | Often preferred for sparse graphs. |
| **Time complexity** | `O(E log V)` with an adjacency list and binary min-heap. | `O(E log E)`, dominated by sorting the edges. |
| **Selection type** | Vertex-based growth. | Edge-based selection. |

**Easy way to remember:**

- **Prim's:** Grow one tree from a starting vertex.
- **Kruskal's:** Pick the cheapest edges and merge components without creating cycles.