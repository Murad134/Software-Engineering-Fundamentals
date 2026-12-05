# Data Structures & Algorithms (DSA)
## 10-Mark Written Examination — Questions & Model Answers

For a Software Programmer written examination, Data Structures and Algorithms (DSA) is an important subject. The following question bank focuses on definitions, diagrams, operations, time complexity, comparisons, advantages, disadvantages, and practical applications.

Answers are structured for 10-mark questions, with technical explanations and examples suitable for a CSE graduate appearing in a Software Programmer recruitment examination.

---

# Part 1: Fundamental Data Structure Questions

## Question 1: What is a Data Structure? Explain its types and importance with examples.

### Answer:

### 1. Introduction

A Data Structure is a way of organizing, storing, and managing data in a computer so that it can be accessed, modified, and processed efficiently.

The main objective of using data structures is to improve the efficiency of data operations such as searching, insertion, deletion, and sorting.

### 2. Types of Data Structures

Data structures are generally classified into two main categories.

**A. Linear Data Structures**

In linear data structures, elements are arranged sequentially.

- **Array:** Stores elements in contiguous memory locations.
- **Linked List:** Stores elements in nodes connected through pointers.
- **Stack:** Follows the Last In, First Out (LIFO) principle.
- **Queue:** Follows the First In, First Out (FIFO) principle.

**B. Non-Linear Data Structures**

In non-linear data structures, elements are organized hierarchically or as interconnected networks.

- **Tree:** Organizes data in a hierarchical structure.
- **Graph:** Represents relationships between vertices using edges.
- **Heap:** A specialized tree-based structure used for priority-based operations.

### 3. Classification Diagram

**Data Structures**

```text
                Data Structures
                       |
             +---------+---------+
             |                   |
           Linear             Non-Linear
             |                   |
       +-----+-----+       +-----+-----+
       |     |     |       |     |     |
     Array  Stack Queue   Tree  Graph Heap
             |
         Linked List
```

### 4. Importance of Data Structures

- Efficient data storage and management.
- Faster searching and sorting.
- Better memory utilization.
- Improved application performance.
- Supports complex algorithms.
- Makes software more scalable and maintainable.

### 5. Practical Applications

- Arrays: Storing student marks.
- Stack: Function calls and undo operations.
- Queue: Printer job scheduling.
- Linked List: Dynamic data management.
- Tree: File systems and database indexing.
- Graph: Social networks and route finding.

### 6. Conclusion

Data structures are fundamental to computer science because they provide efficient ways to organize and process data. Selecting the appropriate data structure improves application performance and resource utilization.

---

## Question 2: What is an Array? Explain its operations, advantages, disadvantages, and time complexity.

### Answer:

### 1. Introduction

An Array is a linear data structure that stores elements of the same data type in contiguous memory locations. Each element can be accessed using its index.

In most programming languages, array indexing starts from zero.

### 2. Example

Consider an array:

```text
Array Elements:

10      20      30      40      50
 |       |       |       |       |
Index 0 Index 1 Index 2 Index 3 Index 4
```

Elements are stored sequentially in the array.

### 3. Basic Operations

- **Traversal:** Visiting each element.
- **Insertion:** Adding a new element.
- **Deletion:** Removing an element.
- **Searching:** Finding an element.
- **Updating:** Modifying an element.

### 4. Time Complexity

| Operation | Time Complexity |
|---|---|
| Access by index | O(1) |
| Search (unsorted) | O(n) |
| Search (sorted, binary search) | O(log n) |
| Insertion at end (available capacity) | O(1) |
| Insertion at beginning | O(n) |
| Deletion from beginning | O(n) |

**Note:** Dynamic array resizing can make insertion at the end O(n) for an individual resize, but amortized O(1) over multiple insertions.

### 5. Advantages

- Fast random access.
- Simple implementation.
- Efficient memory locality.
- Suitable for storing fixed-size collections.

### 6. Disadvantages

- Fixed-size arrays cannot grow automatically.
- Insertion and deletion may require shifting elements.
- Requires contiguous memory allocation.

### 7. Practical Applications

- Student marks management.
- Matrix operations.
- Image processing.
- Lookup tables.
- Implementing other data structures.

### 8. Conclusion

Arrays provide fast indexed access and simple data management. However, insertion and deletion can be expensive, making other structures such as linked lists more suitable for certain dynamic operations.

---

## Question 3: What is a Linked List? Explain its types, operations, advantages, and disadvantages.

### Answer:

### 1. Introduction

A Linked List is a linear data structure consisting of nodes, where each node contains data and one or more pointers that connect it to other nodes.

Unlike arrays, linked list elements are not necessarily stored in contiguous memory locations.

### 2. Structure of a Node

A singly linked list node contains:

- **Data:** Stores the actual value.
- **Next:** Stores the address/reference of the next node.

### 3. Types of Linked Lists

**A. Singly Linked List**

Each node points to the next node.

```text
Singly Linked List

+------+-----+    +------+-----+    +------+------+
|  10  |  o------>|  20  |  o------>|  30  | NULL |
+------+-----+    +------+-----+    +------+------+
```

**B. Doubly Linked List**

Each node contains pointers to both the previous and next nodes.

```text
Doubly Linked List

NULL <--> 10 <--> 20 <--> 30 <--> NULL
```

**C. Circular Linked List**

The last node points back to the first node instead of NULL.

```text
Circular Linked List

       +-----------------------+
       |                       |
       v                       |
      10 ------> 20 ------> 30-+
```

### 4. Basic Operations

- **Insertion:** Add a node at the beginning, end, or a specific position.
- **Deletion:** Remove a node.
- **Traversal:** Visit nodes sequentially.
- **Searching:** Find a particular value.
- **Updating:** Modify node data.

### 5. Time Complexity

| Operation | Complexity |
|---|---|
| Access by position | O(n) |
| Search | O(n) |
| Insert at beginning | O(1) |
| Delete at beginning | O(1) |
| Insert after a known node | O(1) |
| Delete a known node (with previous reference in singly list) | O(1) |

### 6. Advantages

- Dynamic memory allocation.
- Efficient insertion and deletion at known positions.
- Does not require contiguous memory.
- Flexible size.

### 7. Disadvantages

- No direct random access.
- Requires extra memory for pointers.
- Traversal is slower than array indexing.
- Pointer management increases implementation complexity.

### 8. Array vs. Linked List

| Array | Linked List |
|---|---|
| Contiguous memory | Non-contiguous nodes |
| Fixed size in static arrays | Dynamic size |
| O(1) indexed access | O(n) indexed access |
| Insertion often requires shifting | Insertion at a known position can be O(1) |
| No pointer overhead | Extra pointer memory |

### 9. Conclusion

Linked lists are useful when dynamic memory allocation and frequent insertion or deletion are important. Arrays are generally preferable when fast random access is required.

---

## Question 4: What is a Stack? Explain its operations and applications with an example.

### Answer:

### 1. Introduction

A Stack is a linear data structure that follows the LIFO (Last In, First Out) principle. The last element inserted into the stack is the first element removed.

Insertion and deletion take place at one end called the TOP.

### 2. Stack Operations

- **Push:** Inserts an element into the stack.
- **Pop:** Removes the top element.
- **Peek/Top:** Returns the top element without removing it.
- **IsEmpty:** Checks whether the stack is empty.
- **IsFull:** Checks whether a fixed-size stack is full.

### 3. Stack Diagram

**Stack — LIFO**

```text
             TOP
              |
              v
          +-------+
          |  30   |  <-- Pop direction
          +-------+
          |  20   |
          +-------+
          |  10   |
          +-------+

30 is removed first, then 20, then 10.
```

### 4. Example

Suppose we perform the following operations:

```text
Push(10)

Push(20)

Push(30)

Pop()
```

After these operations, 30 is removed, and the remaining stack is:

```text
TOP → 20 → 10
```

### 5. Time Complexity

| Operation | Complexity |
|---|---|
| Push | O(1) |
| Pop | O(1) |
| Peek | O(1) |
| IsEmpty | O(1) |
| Search | O(n) |

### 6. Stack Overflow and Underflow

- **Stack Overflow:** Occurs when trying to insert an element into a full fixed-size stack.
- **Stack Underflow:** Occurs when trying to remove an element from an empty stack.

### 7. Applications

- Function call management and recursion.
- Undo and redo operations.
- Browser navigation history.
- Expression evaluation.
- Parentheses matching.
- Depth First Search (DFS).
- Backtracking algorithms.

### 8. Conclusion

Stack is an important data structure for problems requiring reverse-order processing. Its LIFO behavior makes it useful in function calls, expression evaluation, and backtracking.

---

## Question 5: What is a Queue? Explain its types, operations, and applications.

### Answer:

### 1. Introduction

A Queue is a linear data structure that follows the FIFO (First In, First Out) principle. The first element inserted is the first element removed.

Insertion occurs at the REAR, and deletion occurs at the FRONT.

### 2. Queue Operations

- **Enqueue:** Insert an element at the rear.
- **Dequeue:** Remove an element from the front.
- **Front/Peek:** View the first element.
- **IsEmpty:** Check whether the queue is empty.
- **IsFull:** Check whether a fixed-size queue is full.

### 3. Queue Diagram

**Queue — FIFO**

```text
Dequeue                         Enqueue
   |                                |
   v                                v
+--------+--------+--------+--------+
|   10   |   20   |   30   |        |
+--------+--------+--------+--------+
    ^                       ^
  FRONT                    REAR
```

### 4. Types of Queue

1. **Simple Queue:** Follows FIFO ordering.
2. **Circular Queue:** The last position connects logically to the first position, allowing efficient reuse of empty spaces.
3. **Priority Queue:** Elements are processed according to priority rather than simply insertion order.
4. **Deque (Double-Ended Queue):** Insertion and deletion can occur at both ends.

### 5. Time Complexity

| Operation | Complexity |
|---|---|
| Enqueue | O(1) |
| Dequeue | O(1) |
| Front | O(1) |
| Search | O(n) |

These complexities assume a properly implemented queue, such as a circular array or linked list.

### 6. Applications

- CPU scheduling.
- Printer job scheduling.
- Network packet processing.
- Breadth First Search (BFS).
- Customer service systems.
- Task scheduling.

### 7. Stack vs. Queue

| Stack | Queue |
|---|---|
| LIFO | FIFO |
| Insertion: Push | Insertion: Enqueue |
| Deletion: Pop | Deletion: Dequeue |
| One main end: TOP | Two ends: FRONT and REAR |
| Used in DFS | Used in BFS |

### 8. Conclusion

Queues are useful for scheduling and processing tasks in arrival order. They are widely used in operating systems, networking, and graph algorithms.

---

## Question 6: What is a Tree? Explain Binary Tree and Binary Search Tree with examples.

### Answer:

### 1. Introduction

A Tree is a non-linear hierarchical data structure consisting of nodes connected by edges. It has a root node and zero or more child nodes.

A tree does not contain cycles.

### 2. Important Terminologies

- **Root:** The topmost node.
- **Parent:** A node that has child nodes.
- **Child:** A node connected below a parent.
- **Leaf:** A node with no children.
- **Edge:** Connection between two nodes.
- **Height:** The number of edges on the longest downward path from a node to a leaf.
- **Depth:** The number of edges from the root to a node.

### 3. Binary Tree

A Binary Tree is a tree in which each node has at most two children: a left child and a right child.

**Binary Tree**

```text
           10
          /  \
         5    15
        /      \
      Leaf     Leaf
```

### 4. Binary Search Tree (BST)

A Binary Search Tree is a binary tree where:

- Values in the left subtree are smaller than the node.
- Values in the right subtree are greater than the node.
- Both subtrees also follow the BST property.

**Example:**

```text
             50
            /  \
           30   70
          /      \
     Left subtree  Right subtree
```

### 5. Tree Traversal

Traversal means visiting every node in a tree.

- **Inorder:** Left → Root → Right.
- **Preorder:** Root → Left → Right.
- **Postorder:** Left → Right → Root.
- **Level Order:** Visit nodes level by level using a queue.

For the example BST:

- Inorder: 30, 50, 70.
- Preorder: 50, 30, 70.
- Postorder: 30, 70, 50.
- Level Order: 50, 30, 70.

### 6. BST Time Complexity

| Operation | Average | Worst |
|---|---|---|
| Search | O(log n) | O(n) |
| Insertion | O(log n) | O(n) |
| Deletion | O(log n) | O(n) |

A balanced BST provides logarithmic height, while an unbalanced BST may become similar to a linked list.

### 7. Applications

- Database indexing.
- File systems.
- Hierarchical data representation.
- Searching and sorting.
- Expression parsing.

### 8. Conclusion

Trees provide an efficient way to represent hierarchical relationships. Binary Search Trees support efficient searching, insertion, and deletion when their height remains balanced.

---

## Question 7: What is a Graph? Explain its types, representations, and applications.

### Answer:

### 1. Introduction

A Graph is a non-linear data structure consisting of vertices (nodes) and edges (connections between vertices).

It is commonly represented as:

\[
G = (V,E)
\]

Where:

- V = Set of vertices.
- E = Set of edges.

### 2. Types of Graphs

- **Undirected Graph:** Edges have no direction.
- **Directed Graph:** Edges have a specific direction.
- **Weighted Graph:** Edges have associated weights or costs.
- **Unweighted Graph:** Edges do not have associated weights.
- **Cyclic Graph:** Contains at least one cycle.
- **Acyclic Graph:** Contains no cycles.

### 3. Graph Representation

**A. Adjacency Matrix**

A 2D matrix represents connections between vertices.

Example:

For edges A–B and A–C:

| | A | B | C |
|---|---:|---:|---:|
| A | 0 | 1 | 1 |
| B | 1 | 0 | 0 |
| C | 1 | 0 | 0 |

- Space Complexity: O(V²).
- Edge lookup: O(1).

**B. Adjacency List**

Each vertex stores a list of its neighboring vertices.

```text
A → B → C
B → A
C → A
```

- Space Complexity: O(V + E).
- Efficient for sparse graphs.

### 4. Graph Traversal Algorithms

**1. BFS (Breadth First Search)**

- Visits vertices level by level.
- Uses a Queue.
- Useful for finding shortest paths in unweighted graphs.

**2. DFS (Depth First Search)**

- Explores as far as possible before backtracking.
- Uses a Stack or recursion.
- Useful for cycle detection and connected components.

### 5. BFS vs. DFS

| BFS | DFS |
|---|---|
| Breadth-wise traversal | Depth-wise traversal |
| Uses Queue | Uses Stack/Recursion |
| Finds shortest path in unweighted graphs | Does not guarantee shortest path |
| Useful for level-order exploration | Useful for backtracking |
| O(V + E) | O(V + E) |

### 6. Applications

- Social networking connections.
- Google Maps and route finding.
- Computer networks.
- Dependency management.
- Recommendation systems.
- Network routing.

### 7. Conclusion

Graphs are useful for representing relationships and connections. BFS, DFS, Dijkstra, and other graph algorithms help solve practical problems involving networks, routes, and dependencies.

---

# Part 2: Searching, Sorting and Algorithm Analysis

## Question 8: What is Searching? Explain Linear Search and Binary Search with examples and time complexity.

### Answer:

### 1. Introduction

Searching is the process of finding a particular element from a collection of data. Searching algorithms help locate data efficiently.

Two common searching algorithms are Linear Search and Binary Search.

### 2. Linear Search

Linear Search checks each element sequentially until the target element is found or the collection ends.

**Example:**

Array: `[10, 20, 30, 40, 50]`

Target: `40`

**Steps:**

1. Compare 40 with 10 → Not found.
2. Compare 40 with 20 → Not found.
3. Compare 40 with 30 → Not found.
4. Compare 40 with 40 → Found.

**Time Complexity:**

- Best Case: O(1)
- Average Case: O(n)
- Worst Case: O(n)

### 3. Binary Search

Binary Search is an efficient searching algorithm that repeatedly divides a sorted collection into two halves.

**Important:** Binary Search requires sorted data and efficient access to the middle element.

**Example:**

Array: `[10, 20, 30, 40, 50, 60, 70]`

Target: `60`

**Steps:**

1. Middle element = 40. Since 60 is greater, search the right half.
2. Middle of the remaining range = 60.
3. Target found.

**Binary Search Process**

```text
Target = 60

10   20   30   40   50   60   70
               |
        First comparison: 40.
        Discard the left half.

                    50   60   70
                         |
                      60 found
```

**Time Complexity:**

- Best Case: O(1)
- Average Case: O(log n)
- Worst Case: O(log n)

### 4. Comparison

| Criteria | Linear Search | Binary Search |
|---|---|---|
| Approach | Sequential | Divide and conquer |
| Sorted data required | No | Yes |
| Best Case | O(1) | O(1) |
| Average Case | O(n) | O(log n) |
| Worst Case | O(n) | O(log n) |
| Suitable for | Small or unsorted data | Large sorted data |

### 5. Practical Applications

- Linear Search: Searching through a small unsorted list.
- Binary Search: Searching in sorted arrays, dictionaries, and lookup tables.

### 6. Conclusion

Linear Search is simple and works with unsorted data, whereas Binary Search is more efficient for sorted data. The appropriate algorithm should be selected based on data organization and access requirements.

---

## Question 9: What is Sorting? Explain Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, and Quick Sort.

### Answer:

### 1. Introduction

Sorting is the process of arranging data in a specific order, usually ascending or descending.

Sorting improves data organization and makes searching and data processing more efficient.

### 2. Types of Sorting Algorithms

**1. Bubble Sort**

Bubble Sort repeatedly compares adjacent elements and swaps them if they are in the wrong order.

Example:

```text
[5, 3, 2, 4]

After sorting:

[2, 3, 4, 5]
```

**Complexity:**

- Best: O(n) with an early-exit optimization.
- Average: O(n²).
- Worst: O(n²).

**2. Selection Sort**

Selection Sort repeatedly finds the smallest element from the unsorted portion and places it at the correct position.

**Complexity:**

- Best: O(n²).
- Average: O(n²).
- Worst: O(n²).

**3. Insertion Sort**

Insertion Sort builds a sorted portion of the array by inserting each new element into its correct position.

**Complexity:**

- Best: O(n).
- Average: O(n²).
- Worst: O(n²).

**4. Merge Sort**

Merge Sort uses the Divide and Conquer technique. It divides the array into smaller parts, sorts them, and merges the sorted parts.

**Complexity:**

- Best: O(n log n).
- Average: O(n log n).
- Worst: O(n log n).

**5. Quick Sort**

Quick Sort selects a pivot element and partitions the array into elements smaller and larger than the pivot. It recursively sorts the partitions.

**Complexity:**

- Best: O(n log n).
- Average: O(n log n).
- Worst: O(n²).

### 3. Comparison of Sorting Algorithms

| Algorithm | Best | Average | Worst |
|---|---|---|---|
| Bubble Sort | O(n)* | O(n²) | O(n²) |
| Selection Sort | O(n²) | O(n²) | O(n²) |
| Insertion Sort | O(n) | O(n²) | O(n²) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) |

*Bubble Sort best case assumes an optimized implementation that stops when no swaps occur.

### 4. Advantages and Disadvantages

| Algorithm | Advantage | Disadvantage |
|---|---|---|
| Bubble | Easy to understand | Slow for large data |
| Selection | Fewer swaps | Always O(n²) |
| Insertion | Efficient for small or nearly sorted data | Slow for large random data |
| Merge | Predictable O(n log n) | Requires extra memory for arrays |
| Quick | Fast average performance | Worst case O(n²) |

### 5. Practical Applications

- Sorting student marks.
- Sorting products by price.
- Organizing employee records.
- Database query processing.
- Ranking search results.

### 6. Conclusion

Different sorting algorithms have different performance characteristics. For large datasets, Merge Sort and Quick Sort are generally more efficient than simple quadratic sorting algorithms.

---

## Question 10: What is Time Complexity and Space Complexity? Explain Big O Notation with examples.

### Answer:

### 1. Introduction

Algorithm complexity measures the resources required by an algorithm as the input size increases.

The two major types are:

- **Time Complexity:** Measures how the running time grows with input size.
- **Space Complexity:** Measures how the memory requirement grows with input size.

### 2. Big O Notation

Big O notation describes the asymptotic upper bound of an algorithm's growth rate.

It helps compare algorithms independently of specific hardware or programming languages.

### 3. Common Time Complexities

| Complexity | Name | Example |
|---|---|---|
| O(1) | Constant | Array index access |
| O(log n) | Logarithmic | Binary Search |
| O(n) | Linear | Linear Search |
| O(n log n) | Linearithmic | Merge Sort |
| O(n²) | Quadratic | Nested-loop comparison |
| O(2ⁿ) | Exponential | Basic recursive subset generation |
| O(n!) | Factorial | Brute-force permutation generation |

### 4. Example of Time Complexity

**O(1) — Constant Time**

```cpp
int getFirst(int arr[]) {
    return arr[0];
}
```

Only one element is accessed, regardless of array size.

**O(n) — Linear Time**

```cpp
for (int i = 0; i < n; i++) {
    cout << i;
}
```

The loop runs n times.

**O(n²) — Quadratic Time**

```cpp
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        cout << i << " " << j;
    }
}
```

The inner loop executes n times for each outer iteration, resulting in n × n operations.

### 5. Time Complexity vs. Space Complexity

| Time Complexity | Space Complexity |
|---|---|
| Measures execution-time growth | Measures memory-usage growth |
| Focuses on operations | Focuses on memory |
| Example: Binary Search O(log n) | Iterative Binary Search O(1) auxiliary space |
| Affected by algorithm operations | Affected by additional data structures and recursion |

### 6. Importance

- Helps select efficient algorithms.
- Predicts performance for large inputs.
- Helps optimize application performance.
- Supports memory-efficient programming.
- Helps compare different solutions.

### 7. Conclusion

Time and Space Complexity are essential tools for analyzing algorithm efficiency. A good software engineer considers both when designing solutions for large-scale applications.

---

# Part 3: Advanced Data Structures

## Question 11: What is a Hash Table? Explain Hashing, Collision, and Collision Resolution Techniques.

### Answer:

### 1. Introduction

A Hash Table is a data structure that stores data in key-value pairs. It uses a hash function to convert a key into an index where the corresponding value is stored.

Hash Tables provide efficient average-case insertion, deletion, and searching.

### 2. Hash Function

A hash function maps a key to an index in the hash table.

For example:

\[
h(key) = key \bmod 10
\]

If the key is 25:

\[
h(25) = 25 \bmod 10 = 5
\]

Therefore, the value is stored at index 5.

### 3. Hash Table Example

```text
Hash Table

Index     Value
----------------
  0       Empty
  1       21
  2       32
  3       Empty
  4       14
  5       25
  6       Empty
```

### 4. Collision

A collision occurs when two or more different keys produce the same hash index.

Example:

\[
h(25) = 25 \bmod 10 = 5
\]

\[
h(35) = 35 \bmod 10 = 5
\]

Both keys map to index 5.

### 5. Collision Resolution Techniques

**1. Separate Chaining**

Each table index maintains a linked list or another collection of entries.

Example:

```text
Index 5 → 25 → 35 → 45
```

**2. Open Addressing**

All elements are stored directly in the hash table. When a collision occurs, another available position is searched.

Common methods:

- **Linear Probing:** Check the next available position.
- **Quadratic Probing:** Check positions using quadratic increments.
- **Double Hashing:** Use a second hash function to determine the next position.

### 6. Load Factor

Load factor measures how full a hash table is.

\[
\alpha = \frac{\text{Number of stored elements}}{\text{Table capacity}}
\]

A high load factor generally increases collision probability.

### 7. Time Complexity

| Operation | Average | Worst |
|---|---|---|
| Search | O(1) | O(n) |
| Insertion | O(1) | O(n) |
| Deletion | O(1) | O(n) |

### 8. Applications

- Database indexing.
- Caching systems.
- Password lookup systems (using secure password hashing where appropriate).
- Dictionaries and maps.
- Duplicate detection.
- Symbol tables in compilers.

### 9. Conclusion

Hash Tables provide fast average-case data access through hashing. However, good hash functions and collision resolution techniques are important for maintaining performance.

---

## Question 12: What is a Heap? Explain Min Heap and Max Heap with applications.

### Answer:

### 1. Introduction

A Heap is a specialized complete binary tree that satisfies the heap property. It is commonly implemented using an array.

Heaps are widely used in priority queues and scheduling algorithms.

### 2. Types of Heap

**A. Min Heap**

In a Min Heap, the parent node is smaller than or equal to its children.

Therefore, the smallest element is at the root.

**Example:**

```text
             10
            /  \
           20   30
          / \
         40  50
```

**B. Max Heap**

In a Max Heap, the parent node is greater than or equal to its children.

Therefore, the largest element is at the root.

### 3. Heap Operations

- **Insertion:** Add an element and restore heap property.
- **Deletion:** Remove the root and restore heap property.
- **Peek:** Access the root element.
- **Heapify:** Rearrange elements to satisfy the heap property.
- **Build Heap:** Convert an array into a heap.

### 4. Time Complexity

| Operation | Complexity |
|---|---|
| Access root | O(1) |
| Insertion | O(log n) |
| Delete root | O(log n) |
| Heapify | O(log n) |
| Build Heap | O(n) |
| Search arbitrary element | O(n) |

### 5. Applications

- Priority Queue implementation.
- CPU scheduling.
- Heap Sort.
- Dijkstra's shortest path algorithm.
- Event scheduling.
- Finding the largest or smallest K elements.

### 6. Heap vs. Binary Search Tree

| Heap | Binary Search Tree |
|---|---|
| Follows heap property | Follows BST ordering property |
| Root is minimum or maximum | Root is not necessarily min or max |
| Efficient priority access | Efficient ordered searching when balanced |
| Arbitrary search O(n) | Average search O(log n) in a balanced BST |
| Commonly used in priority queues | Commonly used in searching |

### 7. Conclusion

Heaps are efficient for priority-based processing because the minimum or maximum element can be accessed in constant time. They are widely used in scheduling, graph algorithms, and sorting.

---

## Question 13: What is a Trie? Explain its structure, operations, and applications.

### Answer:

### 1. Introduction

A Trie is a tree-based data structure used to store and search strings efficiently. It is also known as a Prefix Tree.

Each node represents a character or a position in a string, and paths from the root represent prefixes or complete words.

### 2. Example

Consider the words:

`CAT, CAR, DOG`

**Trie Structure**

```text
              Root
             /    \
            C      D
            |      |
            A      O
           / \     |
          T   R    G
          |   |    |
         CAT CAR  DOG
```

### 3. Main Operations

- **Insertion:** Add a word character by character.
- **Search:** Check whether a complete word exists.
- **Prefix Search:** Check whether any word starts with a given prefix.
- **Deletion:** Remove a word while preserving shared prefixes.

### 4. Time Complexity

For a word of length L:

| Operation | Complexity |
|---|---|
| Insert | O(L) |
| Search | O(L) |
| Prefix Search | O(L) |
| Delete | O(L) |

The actual memory requirement depends on the number of nodes and their child representation.

### 5. Advantages

- Efficient prefix searching.
- Useful for autocomplete.
- Shared prefixes can be stored once.
- Search time depends primarily on word length.

### 6. Disadvantages

- Can consume significant memory.
- Implementation is more complex than a simple hash table.
- Large character sets may require efficient child-node representation.

### 7. Applications

- Search engine autocomplete.
- Dictionary applications.
- Spell checking.
- IP routing.
- Prefix-based word searching.

### 8. Conclusion

Trie is an efficient data structure for prefix-based string operations. It is particularly useful in autocomplete, dictionary, and text-search applications.

---

# Part 4: Algorithms and Problem-Solving Techniques

## Question 14: Explain BFS and DFS Graph Traversal Algorithms with examples and complexity.

### Answer:

### 1. Introduction

Graph Traversal is the process of visiting all vertices of a graph systematically.

Two fundamental graph traversal algorithms are:

- BFS (Breadth First Search).
- DFS (Depth First Search).

### 2. Breadth First Search (BFS)

BFS explores a graph level by level, visiting all neighboring vertices before moving to the next level.

It uses a Queue data structure.

**Algorithm:**

1. Start from a source vertex.
2. Mark the source as visited.
3. Insert it into the queue.
4. Remove a vertex from the queue.
5. Visit all its unvisited adjacent vertices.
6. Mark them visited and insert them into the queue.
7. Repeat until the queue becomes empty.

**Pseudocode:**

```text
BFS(graph, start):
    create an empty queue
    mark start as visited
    enqueue(start)

    while queue is not empty:
        vertex = dequeue()

        for each neighbor of vertex:
            if neighbor is not visited:
                mark neighbor as visited
                enqueue(neighbor)
```

### 3. Depth First Search (DFS)

DFS explores one path as deeply as possible before backtracking.

It uses a Stack or recursion.

**Algorithm:**

1. Start from a source vertex.
2. Mark the vertex as visited.
3. Visit an unvisited adjacent vertex.
4. Continue exploring deeper.
5. Backtrack when no unvisited adjacent vertex remains.

**Pseudocode:**

```text
DFS(graph, vertex):
    mark vertex as visited

    for each neighbor of vertex:
        if neighbor is not visited:
            DFS(graph, neighbor)
```

### 4. Example

Consider the following graph:

**Graph Traversal Example**

Illustrative undirected graph, starting from A.

Possible traversal orders:

- BFS: A → B → C → D → E → F → G.
- DFS: A → B → D → E → C → F → G.

Traversal order depends on the order in which adjacent vertices are processed.

### 5. Complexity Analysis

| Criteria | BFS | DFS |
|---|---|---|
| Data Structure | Queue | Stack / Recursion |
| Time Complexity | O(V + E) | O(V + E) |
| Space Complexity | O(V) | O(V) |
| Traversal | Level by level | Depth first |
| Shortest Path | Yes, in unweighted graphs | Not guaranteed |

### 6. Applications

**BFS:**
- Shortest path in unweighted graphs.
- Social network connections.
- Level-order traversal.
- Network broadcasting.

**DFS:**
- Cycle detection.
- Topological sorting.
- Connected components.
- Maze solving.
- Backtracking.

### 7. Conclusion

BFS and DFS are fundamental graph algorithms. BFS is suitable for shortest-path problems in unweighted graphs, whereas DFS is useful for deep exploration, cycle detection, and backtracking.

---

## Question 15: What is Dijkstra's Algorithm? Explain how it finds the shortest path in a weighted graph.

### Answer:

### 1. Introduction

Dijkstra's Algorithm is a greedy graph algorithm used to find the shortest paths from a single source vertex to all other reachable vertices in a weighted graph with non-negative edge weights.

It repeatedly selects the unvisited vertex with the smallest known distance and updates the distances of its neighbors.

### 2. Working Procedure

1. Initialize the source distance to 0.
2. Set the distance of all other vertices to infinity.
3. Select the unvisited vertex with the smallest tentative distance.
4. Examine all its adjacent vertices.
5. Update their distances if a shorter path is found.
6. Mark the current vertex as processed.
7. Repeat until all reachable vertices are processed or the destination is finalized.

### 3. Example

Consider a weighted graph:

**Weighted Graph**

Edge weights are illustrative. Assume the edges are undirected.

Starting from A:

| Vertex | Shortest Distance |
|---|---|
| A | 0 |
| B | 2 |
| C | 6 |
| D | 6 |

For example, the shortest path from A to C is:

\[
A \rightarrow B \rightarrow D \rightarrow C
\]

Total cost:

\[
2 + 3 + 1 = 6
\]

### 4. Time Complexity

| Implementation | Complexity |
|---|---|
| Adjacency Matrix | O(V²) |
| Adjacency List + Binary Heap | O((V+E) log V) |

### 5. Advantages

- Finds shortest paths efficiently.
- Suitable for non-negative weighted graphs.
- Can be implemented using a priority queue.
- Useful for route optimization.

### 6. Limitations

- Does not correctly handle negative edge weights.
- Requires additional memory for distances and priority queues.
- Bellman-Ford is more appropriate when negative edge weights are present.

### 7. Applications

- GPS navigation.
- Network routing.
- Transportation systems.
- Shortest-path problems.
- Communication networks.

### 8. Conclusion

Dijkstra's Algorithm is an important shortest-path algorithm used in weighted graphs. It efficiently finds shortest paths when all edge weights are non-negative.

---

## Question 16: What is Dynamic Programming? Explain Memoization and Tabulation with examples.

### Answer:

### 1. Introduction

Dynamic Programming (DP) is an algorithmic technique used to solve complex problems by breaking them into smaller overlapping subproblems and storing their results to avoid repeated calculations.

It is particularly useful when a problem has:

- Overlapping Subproblems.
- Optimal Substructure.

### 2. Two Approaches to Dynamic Programming

**A. Memoization (Top-Down)**

- Uses recursion.
- Stores previously calculated results.
- Calculates only required subproblems.

**B. Tabulation (Bottom-Up)**

- Uses iteration.
- Starts with smaller subproblems.
- Builds solutions step by step.

### 3. Example: Fibonacci Series

The Fibonacci sequence is:

\[
F(n) = F(n-1) + F(n-2)
\]

Base cases:

\[
F(0) = 0,\quad F(1) = 1
\]

Sequence:

`0, 1, 1, 2, 3, 5, 8, 13`

**Without Dynamic Programming:**

A simple recursive solution repeatedly calculates the same Fibonacci values.

Its time complexity is O(2ⁿ) as an upper-bound description.

**With Memoization:**

```cpp
int fib(int n, vector<int>& dp) {
    if (n <= 1)
        return n;

    if (dp[n] != -1)
        return dp[n];

    return dp[n] =
        fib(n - 1, dp) + fib(n - 2, dp);
}
```

**With Tabulation:**

```cpp
int fib(int n) {
    vector<int> dp(n + 1);

    dp[0] = 0;

    if (n >= 1)
        dp[1] = 1;

    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }

    return dp[n];
}
```

### 4. Complexity Comparison

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Simple Recursion | O(2ⁿ) upper bound | O(n) recursion stack |
| Memoization | O(n) | O(n) |
| Tabulation | O(n) | O(n) |
| Space-Optimized DP | O(n) | O(1) |

### 5. Memoization vs. Tabulation

| Memoization | Tabulation |
|---|---|
| Top-down approach | Bottom-up approach |
| Uses recursion | Uses iteration |
| Computes needed states | Usually computes all required states |
| Has recursion overhead | Avoids recursion overhead |
| Uses cache | Uses DP table |

### 6. Applications

- Fibonacci sequence.
- 0/1 Knapsack Problem.
- Longest Common Subsequence.
- Coin Change Problem.
- Matrix Chain Multiplication.
- Shortest-path algorithms such as Floyd-Warshall.

### 7. Conclusion

Dynamic Programming improves efficiency by storing and reusing solutions to overlapping subproblems. It is especially useful for optimization and combinatorial problems.

---

## Question 17: What is Recursion? Explain its working, advantages, disadvantages, and applications.

### Answer:

### 1. Introduction

Recursion is a programming technique in which a function calls itself to solve a problem by breaking it into smaller subproblems.

A recursive function must contain a base condition to stop further recursive calls.

### 2. Main Components

- **Base Case:** Defines when recursion should stop.
- **Recursive Case:** Calls the same function with a smaller or simpler input.

### 3. Example: Factorial

The factorial of a positive integer is:

\[
n! = n \times (n-1)!
\]

Base condition:

\[
0! = 1
\]

**C++ implementation:**

```cpp
int factorial(int n) {
    if (n == 0 || n == 1)
        return 1;

    return n * factorial(n - 1);
}
```

For n = 5:

\[
5! = 5 \times 4 \times 3 \times 2 \times 1 = 120
\]

### 4. Working Process

**Recursive Factorial**

```text
factorial(5) = 5 × factorial(4)

factorial(4) = 4 × factorial(3)

factorial(3) = 3 × factorial(2)

factorial(2) = 2 × factorial(1)

factorial(1) = 1
```

### 5. Advantages

- Makes some complex problems easier to solve.
- Useful for tree and graph traversal.
- Produces concise code for divide-and-conquer algorithms.
- Useful in backtracking.

### 6. Disadvantages

- Uses additional memory for the call stack.
- May cause stack overflow with excessive recursion.
- Can have repeated computations.
- Sometimes less efficient than iteration.

### 7. Recursion vs. Iteration

| Recursion | Iteration |
|---|---|
| Function calls itself | Uses loops |
| Uses call stack | Usually uses less auxiliary memory |
| Requires base condition | Requires loop termination condition |
| Can be concise | Often more memory-efficient |
| Example: Tree traversal | Example: Array traversal |

### 8. Applications

- Tree traversal.
- Graph DFS.
- Merge Sort.
- Quick Sort.
- Backtracking.
- Factorial and Fibonacci problems.

### 9. Conclusion

Recursion is a powerful technique for solving problems that can be divided into smaller subproblems. However, recursion depth and memory usage should be considered when designing efficient algorithms.

---

## Question 18: What is a Greedy Algorithm? Explain its working, advantages, disadvantages, and applications.

### Answer:

### 1. Introduction

A Greedy Algorithm is an algorithmic approach that makes the locally optimal choice at each step with the goal of obtaining a globally optimal solution.

It does not generally reconsider previous decisions.

### 2. Working Principle

1. Identify available choices.
2. Select the locally best choice.
3. Check whether the choice satisfies problem constraints.
4. Add the choice to the solution.
5. Repeat until the solution is complete.

### 3. Example: Coin Change

Suppose we need to make an amount of 18 using coin denominations:

`10, 5, 2, 1`

**Greedy approach:**

- Select 10 → Remaining 8.
- Select 5 → Remaining 3.
- Select 2 → Remaining 1.
- Select 1 → Remaining 0.

**Final solution:**

\[
10 + 5 + 2 + 1 = 18
\]

### 4. Advantages

- Simple to understand and implement.
- Often efficient in terms of time.
- Can provide optimal solutions for suitable problems.
- Useful for optimization problems.

### 5. Disadvantages

- Does not guarantee an optimal solution for every problem.
- Local optimal choices may lead to a globally suboptimal result.
- Requires proof that the greedy strategy is valid.

### 6. Applications

- Kruskal's Algorithm.
- Prim's Algorithm.
- Dijkstra's Algorithm with non-negative weights.
- Huffman Coding.
- Activity Selection.
- Fractional Knapsack.

### 7. Greedy vs. Dynamic Programming

| Greedy | Dynamic Programming |
|---|---|
| Makes local optimal choices | Solves and combines subproblems |
| Usually does not reconsider choices | Stores and reuses subproblem results |
| Often simpler | May require more memory |
| Not always globally optimal | Can guarantee optimality when correctly formulated |
| Example: Kruskal's Algorithm | Example: 0/1 Knapsack |

### 8. Conclusion

Greedy algorithms provide efficient solutions for problems that satisfy the greedy-choice property and optimal substructure. Their correctness must be established before using them for optimization.

---

## Question 19: What is a Minimum Spanning Tree (MST)? Explain Prim's and Kruskal's Algorithms.

### Answer:

### 1. Introduction

A Minimum Spanning Tree is a spanning tree of a connected, undirected, weighted graph that connects all vertices with the minimum possible total edge weight without forming any cycle.

For a graph containing V vertices, an MST contains exactly:

\[
V - 1 \text{ edges}
\]

### 2. Prim's Algorithm

Prim's Algorithm constructs an MST by starting from an arbitrary vertex and repeatedly selecting the minimum-weight edge connecting the current tree to a vertex outside the tree.

**Steps:**

1. Start from any vertex.
2. Select the minimum-weight edge connecting the current tree to an unvisited vertex.
3. Add the selected vertex and edge.
4. Repeat until all vertices are included.

### 3. Kruskal's Algorithm

Kruskal's Algorithm constructs an MST by sorting all edges in ascending order of weight and selecting edges that do not form a cycle.

**Steps:**

1. Sort all edges by weight.
2. Select the smallest edge.
3. Check whether adding the edge creates a cycle.
4. If no cycle is formed, add the edge to the MST.
5. Repeat until V−1 edges are selected.

Kruskal's Algorithm commonly uses Disjoint Set Union (DSU), also called Union-Find, for efficient cycle detection.

### 4. Prim vs. Kruskal

| Prim's Algorithm | Kruskal's Algorithm |
|---|---|
| Grows a single tree | Builds a forest and merges components |
| Selects minimum connecting edge | Selects globally smallest eligible edge |
| Commonly uses a priority queue | Uses sorting and DSU |
| Often suitable for dense graphs | Often suitable for sparse graphs |
| Does not normally require sorting all edges | Requires sorting edges |

### 5. Time Complexity

| Algorithm | Common Implementation |
|---|---|
| Prim | O(E log V) with adjacency list and binary heap |
| Kruskal | O(E log E) |

### 6. Applications

- Electrical network design.
- Road network planning.
- Telecommunications infrastructure.
- Computer network design.
- Connecting locations with minimum total cable cost.

### 7. Conclusion

Prim's and Kruskal's algorithms are fundamental greedy algorithms for finding minimum spanning trees. They help minimize the total connection cost while ensuring all vertices are connected.

---

# Part 5: Important Comparison and Application-Based Questions

## Question 20: Differentiate between Linear and Non-Linear Data Structures.

### Answer:

A Linear Data Structure stores elements sequentially, whereas a Non-Linear Data Structure organizes elements hierarchically or through interconnected relationships.

| Criteria | Linear | Non-Linear |
|---|---|---|
| Organization | Sequential | Hierarchical or network-based |
| Relationships | Usually predecessor/successor | Multiple relationships possible |
| Traversal | Generally sequential | Multiple traversal paths |
| Implementation | Often simpler | Generally more complex |
| Examples | Array, Stack, Queue | Tree, Graph, Heap |
| Applications | Sequential processing | Networks and hierarchies |

**Conclusion:** Linear structures are suitable for sequential data processing, whereas non-linear structures are useful for representing complex relationships.

---

## Question 21: Differentiate between Static and Dynamic Data Structures.

### Answer:

A Static Data Structure has a fixed size determined before or during allocation, while a Dynamic Data Structure can grow or shrink during program execution.

| Criteria | Static | Dynamic |
|---|---|---|
| Size | Fixed | Flexible |
| Memory allocation | Typically predetermined | Allocated/deallocated dynamically |
| Memory usage | May waste allocated capacity | Can adapt to requirements |
| Resizing | Usually requires creating a new structure | Can expand or shrink |
| Example | Fixed-size array | Linked list |
| Flexibility | Lower | Higher |

**Conclusion:** Static structures are useful when data size is predictable, while dynamic structures are appropriate when the amount of data changes frequently.

---

## Question 22: What is a Circular Queue? How does it solve the limitations of a Simple Queue?

### Answer:

### 1. Introduction

A Circular Queue is a linear data structure in which the last position is logically connected to the first position. It follows the FIFO principle.

### 2. Problem with Simple Queue

In an array-based simple queue, after several dequeue operations, empty positions may exist at the beginning of the array.

However, if the rear pointer reaches the final array position, new elements cannot be inserted without shifting elements, even when earlier positions are empty.

This is called false overflow.

### 3. How Circular Queue Solves It

A Circular Queue reuses previously freed positions through circular indexing.

The next position is calculated using:

\[
next = (rear + 1) \bmod capacity
\]

### 4. Operations

- **Enqueue:** Insert an element at the rear.
- **Dequeue:** Remove an element from the front.
- **Peek:** View the front element.
- **IsFull:** Check whether the queue is full.
- **IsEmpty:** Check whether the queue is empty.

### 5. Advantages

- Efficient memory utilization.
- Reuses empty positions.
- No element shifting is required.
- Enqueue and dequeue can be O(1).

### 6. Applications

- CPU scheduling.
- Circular buffers.
- Network data buffering.
- Streaming systems.
- Producer-consumer problems.

### 7. Conclusion

Circular Queue solves the space-utilization problem of a simple array-based queue by reusing available positions through circular indexing.

---

## Question 23: What is a Priority Queue? Explain its types and implementation.

### Answer:

### 1. Introduction

A Priority Queue is an abstract data type in which each element is associated with a priority, and elements are processed according to their priority rather than simply their insertion order.

### 2. Types

- **Min Priority Queue:** The element with the smallest priority value is removed first.
- **Max Priority Queue:** The element with the largest priority value is removed first.

### 3. Implementation

A Priority Queue can be implemented using:

- Array.
- Linked List.
- Binary Heap.

A Binary Heap is commonly used because it provides efficient insertion and removal.

### 4. Time Complexity Using Binary Heap

| Operation | Complexity |
|---|---|
| Insert | O(log n) |
| Peek | O(1) |
| Remove highest/lowest priority | O(log n) |

### 5. Applications

- CPU scheduling.
- Dijkstra's Algorithm.
- Emergency patient management.
- Event-driven simulation.
- Network packet scheduling.

### 6. Conclusion

Priority Queues are useful when tasks must be processed according to importance or priority. Binary Heaps provide an efficient implementation for these operations.

---

## Question 24: What is the difference between BFS, DFS, Dijkstra, and Minimum Spanning Tree algorithms?

### Answer:

These algorithms solve different graph-related problems.

| Algorithm | Purpose | Data Structure / Technique |
|---|---|---|
| BFS | Level-wise graph traversal and unweighted shortest path | Queue |
| DFS | Deep graph traversal | Stack / Recursion |
| Dijkstra | Single-source shortest paths with non-negative weights | Priority Queue |
| Prim | Minimum Spanning Tree | Priority Queue |
| Kruskal | Minimum Spanning Tree | Sorting + DSU |

**Important distinctions:**

- BFS finds shortest paths in unweighted graphs.
- DFS explores graph paths but does not guarantee shortest paths.
- Dijkstra finds minimum-distance paths in weighted graphs with non-negative weights.
- Prim and Kruskal find a minimum-cost spanning tree, not shortest paths from a particular source.

**Conclusion:** The choice of graph algorithm depends on the problem. Understanding the difference between traversal, shortest path, and minimum spanning tree problems is essential.

---