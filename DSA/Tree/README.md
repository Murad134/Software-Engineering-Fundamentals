# Complete Tree Data Structure Learning Guide

A structured, step-by-step guide to Tree Data Structures, Traversals, Binary Tree classifications, BST, and AVL Tree using C++.

> **How this guide is organized:** Topics are grouped by their actual purpose and properties. Structural classifications (Full, Perfect, Complete), balancing concepts, and ordering-based trees (BST, AVL) are kept separate because they describe different characteristics.

---

# Part 1: Tree Fundamentals

## 1. What is a Tree?

A **Tree** is a non-linear, hierarchical data structure consisting of nodes connected by edges. Unlike arrays and linked lists, it represents parent-child relationships.

### Real-world examples
- File and folder systems
- Organization hierarchies
- HTML DOM
- Database indexing
- Decision-making systems

### Basic Tree

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

### Tree Terminology

| Term | Meaning | Example |
|---|---|---|
| Root | Topmost node | 1 |
| Parent | A node that has children | 1 is parent of 2 and 3 |
| Child | A node directly below a parent | 2 and 3 |
| Siblings | Nodes with the same parent | 2 and 3 |
| Leaf | A node without children | 4, 5, 6, 7 |
| Edge | Connection between two nodes | 1 → 2 |
| Ancestor | Parent, grandparent, etc. | 1 is ancestor of 4 |
| Descendant | A node below another node | 4 is descendant of 1 |
| Degree | Number of children of a node | Degree of 1 = 2 |
| Depth | Number of edges from root to a node | Depth of 4 = 2 |
| Height | Longest downward path from a node to a leaf, measured in edges | Height of 1 = 2 |
| Subtree | A node and all its descendants | Subtree rooted at 2 |

**Convention:** In this guide, the root depth is 0 and a leaf height is 0. Some books use a different height convention.

### Important Properties

For a tree with `N` nodes:

- A tree has exactly `N - 1` edges.
- There is exactly one path between any two nodes.
- A tree is connected and contains no cycles.
- Every node except the root has exactly one parent.

### How to Think About a Tree Problem

1. Identify the root.
2. Identify parent-child relationships.
3. Find the leaf nodes.
4. Determine height and depth if needed.
5. Identify whether the task requires traversal, searching, insertion, or deletion.

---

# Part 2: Tree Traversal

## 2. What is Tree Traversal?

Tree Traversal means visiting every node of a tree in a specific order.

There are two major traversal approaches:

- **DFS (Depth First Search):** Explore a branch deeply before backtracking.
- **BFS (Breadth First Search):** Explore nodes level by level.

Use this tree for the examples:

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

## 2.1 DFS Traversals

DFS commonly has three tree traversal orders.

### A. Preorder — Root → Left → Right

1. Visit the root.
2. Traverse the left subtree.
3. Traverse the right subtree.

```text
Output: 1 2 4 5 3 6 7
```

### B. Inorder — Left → Root → Right

1. Traverse the left subtree.
2. Visit the root.
3. Traverse the right subtree.

```text
Output: 4 2 5 1 6 3 7
```

### C. Postorder — Left → Right → Root

1. Traverse the left subtree.
2. Traverse the right subtree.
3. Visit the root.

```text
Output: 4 5 2 6 7 3 1
```

## 2.2 BFS — Level Order Traversal

BFS visits nodes level by level, from left to right. It uses a **Queue (FIFO)**.

```text
Output: 1 2 3 4 5 6 7
```

Steps:
1. Insert the root into the queue.
2. Remove the front node and visit it.
3. Insert its left and right children if they exist.
4. Repeat until the queue is empty.

## 2.3 DFS vs BFS

| Parameter | DFS | BFS |
|---|---|---|
| Full form | Depth First Search | Breadth First Search |
| Main idea | Explore deeply, then backtrack | Explore level by level |
| Data structure | Stack or recursion | Queue |
| Principle | LIFO | FIFO |
| Tree traversal examples | Preorder, Inorder, Postorder | Level Order |
| Space | Depends on tree height | Depends on maximum width |
| Common uses | Tree traversal, cycle detection, topological sort | Level order, shortest path in an unweighted graph |

**Remember:** DFS uses a stack (explicitly or through recursion); BFS uses a queue.

## 2.4 C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int data;
    Node* left;
    Node* right;

    Node(int value) {
        data = value;
        left = right = nullptr;
    }
};

void preorder(Node* root) {
    if (!root) return;
    cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

void inorder(Node* root) {
    if (!root) return;
    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

void postorder(Node* root) {
    if (!root) return;
    postorder(root->left);
    postorder(root->right);
    cout << root->data << " ";
}

void levelOrder(Node* root) {
    if (!root) return;

    queue<Node*> q;
    q.push(root);

    while (!q.empty()) {
        Node* current = q.front();
        q.pop();

        cout << current->data << " ";

        if (current->left) q.push(current->left);
        if (current->right) q.push(current->right);
    }
}

int main() {
    Node* root = new Node(1);
    root->left = new Node(2);
    root->right = new Node(3);
    root->left->left = new Node(4);
    root->left->right = new Node(5);
    root->right->left = new Node(6);
    root->right->right = new Node(7);

    cout << "Preorder: ";
    preorder(root);

    cout << "\nInorder: ";
    inorder(root);

    cout << "\nPostorder: ";
    postorder(root);

    cout << "\nLevel Order: ";
    levelOrder(root);

    return 0;
}
```

### Output

```text
Preorder: 1 2 4 5 3 6 7
Inorder: 4 2 5 1 6 3 7
Postorder: 4 5 2 6 7 3 1
Level Order: 1 2 3 4 5 6 7
```

### Traversal Complexity

| Traversal | Time | Auxiliary space |
|---|---|---|
| Preorder | O(N) | O(H) |
| Inorder | O(N) | O(H) |
| Postorder | O(N) | O(H) |
| Level Order | O(N) | O(W) |

`N` = number of nodes, `H` = tree height, `W` = maximum tree width.

---

# Part 3: Binary Tree Fundamentals

## 3. What is a Binary Tree?

A **Binary Tree** is a tree in which each node can have at most two children:

1. Left child
2. Right child

A node may have no child, only a left child, only a right child, or both children.

```mermaid
flowchart TD
    A((10)) --> B((20))
    A --> C((30))
    B --> D((40))
    B --> E((50))
    C --> F((60))
```

Here, 10 is the root; 20 and 30 are its children; 40 and 50 are children of 20; and 60 is the left child of 30.

## 3.1 C++ Representation

```cpp
struct Node {
    int data;
    Node* left;
    Node* right;

    Node(int value) {
        data = value;
        left = nullptr;
        right = nullptr;
    }
};

int main() {
    Node* root = new Node(10);

    root->left = new Node(20);
    root->right = new Node(30);
    root->left->left = new Node(40);
    root->left->right = new Node(50);
    root->right->left = new Node(60);

    return 0;
}
```

Each node stores:
- `data`: the node's value.
- `left`: address of the left child.
- `right`: address of the right child.

## 3.2 Important Properties

Assuming the root is at level 0:

- Maximum nodes at level `L` = `2^L`.
- Maximum nodes in a binary tree of height `H` = `2^(H+1) - 1`.
- Each node can have at most two children.
- A binary tree does not necessarily follow any value-ordering rule.

> Every BST is a Binary Tree, but every Binary Tree is not a BST.

---

# Part 4: Structural Types of Binary Tree

This section compares tree structures based on **how many children nodes have and how levels are filled**. These types do not define how values are ordered.

## 4. Full Binary Tree

A **Full Binary Tree** is a binary tree where every node has either:
- Exactly 2 children, or
- 0 children.

A node cannot have exactly one child.

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

This is Full because every internal node has two children and every leaf has zero children.

### Invalid example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
```

This is not Full because node 2 has exactly one child.

### Full Binary Tree Formula

Let:
- `I` = number of internal nodes
- `L` = number of leaf nodes
- `N` = total number of nodes

```text
L = I + 1
N = 2I + 1
```

Example: If `I = 3`, then `L = 4` and `N = 7`.

## 5. Perfect Binary Tree

A **Perfect Binary Tree** is a binary tree where:

1. Every internal node has exactly two children.
2. All leaf nodes are at the same level.
3. Every level is completely filled.

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

### Perfect Binary Tree Formulas

If height is `H` and root level is 0:

```text
Total nodes:     N = 2^(H+1) - 1
Leaf nodes:      L = 2^H
Internal nodes:  I = 2^H - 1
```

For `H = 2`, total nodes = `2^3 - 1 = 7`.

## 6. Complete Binary Tree

A **Complete Binary Tree** is a binary tree where:

1. Every level is completely filled except possibly the last.
2. The last level is filled from left to right.
3. There cannot be a gap on the left before a later node on the right.

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
```

This is Complete because the last level is filled from the left without gaps.

### Invalid example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    C --> G((7))
```

This is not Complete because a right-side position is occupied after a missing position on the left.

### Array Representation

Complete Binary Trees can be efficiently represented using an array.

For a 0-based array index `i`:

```text
Left Child  = 2 * i + 1
Right Child = 2 * i + 2
Parent      = (i - 1) / 2
```

Example:

```text
        1
       / \
      2   3
     / \  /
    4  5 6

Array: [1, 2, 3, 4, 5, 6]
```

For node 2 at index 1:
- Left child index = `2 * 1 + 1 = 3` → value 4
- Right child index = `2 * 1 + 2 = 4` → value 5
- Parent index = `(1 - 1) / 2 = 0` → value 1

### Applications
- Binary Heap
- Priority Queue
- Heap Sort
- Dijkstra's Algorithm
- Prim's Algorithm

## 7. Full vs Perfect vs Complete Binary Tree

| Feature | Full | Perfect | Complete |
|---|---|---|---|
| Main condition | Every node has 0 or 2 children | All levels are completely filled | Last level is filled left to right |
| Can a node have one child? | No | No | Yes, in some valid shapes |
| Must all leaves be at same level? | No | Yes | No |
| Must every level be full? | No | Yes | All except possibly last |
| Key idea | Child count | All levels full | Left-to-right filling |

**Important relationship:**
- Every Perfect Binary Tree is Full.
- Every Perfect Binary Tree is Complete.
- A Full Binary Tree is not necessarily Perfect.
- A Complete Binary Tree is not necessarily Full.

**Quick memory trick:**
- Full → 0 or 2 children.
- Perfect → all levels full.
- Complete → last level fills from left to right.

---

# Part 5: Balanced Binary Tree

## 8. What is a Balanced Binary Tree?

A binary tree is **height-balanced** if, at every node, the difference between the heights of its left and right subtrees is at most 1.

### Balance Factor

```text
Balance Factor = Height(Left Subtree) - Height(Right Subtree)
```

For the height-balanced condition used in this guide:

```text
-1 <= Balance Factor <= 1
```

### Balanced example

```mermaid
flowchart TD
    A((10)) --> B((20))
    A --> C((30))
    B --> D((40))
    B --> E((50))
    C --> F((60))
```

### Unbalanced example

```mermaid
flowchart TD
    A((10)) --> B((20))
    B --> C((30))
    C --> D((40))
    D --> E((50))
```

This is a skewed tree. Its height is large compared with its number of nodes.

## 8.1 Why is Balance Important?

- A balanced search tree can keep its height around `O(log N)`.
- A skewed tree can have height `O(N)`.
- Smaller height can improve search, insertion, and deletion performance.

> Balanced does not simply mean visually symmetric. The height condition must hold at every node.

---

# Part 6: Ordered Binary Tree — Binary Search Tree

## 9. What is a Binary Search Tree (BST)?

A **Binary Search Tree** is a Binary Tree that follows an ordering rule.

For every node:
- All values in the left subtree are smaller than the node.
- All values in the right subtree are greater than the node.
- Both subtrees must also follow the BST rule.

**Duplicate values are not allowed in this guide's implementation.**

### Example

Insert:

```text
50, 30, 70, 20, 40, 60, 80
```

```mermaid
flowchart TD
    A((50)) --> B((30))
    A --> C((70))
    B --> D((20))
    B --> E((40))
    C --> F((60))
    C --> G((80))
```

## 9.1 How BST Insertion Works

Insert `50, 30, 70, 20`:

1. Insert 50. The tree is empty, so 50 becomes the root.
2. Insert 30. Since `30 < 50`, move left.
3. Insert 70. Since `70 > 50`, move right.
4. Insert 20. Since `20 < 50` and `20 < 30`, insert it as the left child of 30.

## 9.2 C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int data;
    Node* left;
    Node* right;

    Node(int value) {
        data = value;
        left = right = nullptr;
    }
};

Node* insert(Node* root, int value) {
    if (root == nullptr) return new Node(value);

    if (value < root->data)
        root->left = insert(root->left, value);
    else if (value > root->data)
        root->right = insert(root->right, value);

    return root;
}

bool search(Node* root, int key) {
    if (root == nullptr) return false;
    if (root->data == key) return true;

    if (key < root->data)
        return search(root->left, key);

    return search(root->right, key);
}

void inorder(Node* root) {
    if (root == nullptr) return;

    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

int main() {
    Node* root = nullptr;
    vector<int> values = {50, 30, 70, 20, 40, 60, 80};

    for (int value : values)
        root = insert(root, value);

    cout << "Inorder: ";
    inorder(root);

    cout << "\nSearch 40: ";
    cout << (search(root, 40) ? "Found" : "Not Found");

    return 0;
}
```

### Output

```text
Inorder: 20 30 40 50 60 70 80
Search 40: Found
```

## 9.3 Why Does Inorder Traversal Return Sorted Values?

- BST rule: `Left < Root < Right`.
- Inorder order: `Left → Root → Right`.
- Therefore, inorder traversal visits values in ascending order.

## 9.4 BST Complexity

| Operation | Average case* | Worst case |
|---|---:|---:|
| Search | O(log N) | O(N) |
| Insertion | O(log N) | O(N) |
| Deletion | O(log N) | O(N) |

`*` Average-case behavior assumes a reasonably balanced/random tree. A normal BST does not automatically remain balanced.

---

# Part 7: Self-Balancing BST — AVL Tree

## 10. What is an AVL Tree?

An **AVL Tree** is a self-balancing Binary Search Tree. It follows BST ordering rules and additionally maintains a balance condition.

```text
Balance Factor = Height(Left) - Height(Right)
Allowed balance factors: -1, 0, +1
```

If insertion or deletion makes a node unbalanced, AVL uses rotations to restore balance.

## 10.1 Why Do We Need AVL?

A normal BST can become skewed. For example, inserting `10, 20, 30, 40, 50` in order can create a chain-like tree.

A skewed BST may require `O(N)` time for searching. AVL maintains logarithmic height, so search, insertion, and deletion are `O(log N)`.

## 10.2 Four AVL Rotation Cases

| Case | Where the new value is inserted | Rotation |
|---|---|---|
| LL | Left subtree of left child | Right Rotation |
| RR | Right subtree of right child | Left Rotation |
| LR | Right subtree of left child | Left Rotation, then Right Rotation |
| RL | Left subtree of right child | Right Rotation, then Left Rotation |

### A. LL Case — Right Rotation

Insertion occurs in the left subtree of the left child.

Before:

```mermaid
flowchart TD
    A((30)) --> B((20))
    B --> C((10))
```

After right rotation:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### B. RR Case — Left Rotation

Insertion occurs in the right subtree of the right child.

Before:

```mermaid
flowchart TD
    A((10)) --> B((20))
    B --> C((30))
```

After left rotation:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### C. LR Case — Left Rotation + Right Rotation

Insertion occurs in the right subtree of the left child.

Before:

```mermaid
flowchart TD
    A((30)) --> B((10))
    B --> C((20))
```

Steps:
1. Left rotate the left child.
2. Right rotate the unbalanced node.

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### D. RL Case — Right Rotation + Left Rotation

Insertion occurs in the left subtree of the right child.

Before:

```mermaid
flowchart TD
    A((10)) --> B((30))
    B --> C((20))
```

Steps:
1. Right rotate the right child.
2. Left rotate the unbalanced node.

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### Easy Rotation Memory Trick

```text
LL → Right
RR → Left
LR → Left + Right
RL → Right + Left
```

## 10.3 AVL C++ Implementation (Insertion)

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Node {
    int key;
    Node* left;
    Node* right;
    int height;

    Node(int value) {
        key = value;
        left = right = nullptr;
        height = 1;
    }
};

int getHeight(Node* node) {
    return node ? node->height : 0;
}

int getBalance(Node* node) {
    if (!node) return 0;
    return getHeight(node->left) - getHeight(node->right);
}

void updateHeight(Node* node) {
    node->height = 1 + max(
        getHeight(node->left),
        getHeight(node->right)
    );
}

Node* rightRotate(Node* y) {
    Node* x = y->left;
    Node* T2 = x->right;

    x->right = y;
    y->left = T2;

    updateHeight(y);
    updateHeight(x);

    return x;
}

Node* leftRotate(Node* x) {
    Node* y = x->right;
    Node* T2 = y->left;

    y->left = x;
    x->right = T2;

    updateHeight(x);
    updateHeight(y);

    return y;
}

Node* insert(Node* root, int key) {
    // Normal BST insertion
    if (!root) return new Node(key);

    if (key < root->key)
        root->left = insert(root->left, key);
    else if (key > root->key)
        root->right = insert(root->right, key);
    else
        return root; // Ignore duplicates

    // Update height and calculate balance
    updateHeight(root);
    int balance = getBalance(root);

    // LL
    if (balance > 1 && key < root->left->key)
        return rightRotate(root);

    // RR
    if (balance < -1 && key > root->right->key)
        return leftRotate(root);

    // LR
    if (balance > 1 && key > root->left->key) {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    // RL
    if (balance < -1 && key < root->right->key) {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }

    return root;
}

void inorder(Node* root) {
    if (!root) return;
    inorder(root->left);
    cout << root->key << " ";
    inorder(root->right);
}

int main() {
    Node* root = nullptr;
    vector<int> values = {30, 20, 10, 40, 50, 25};

    for (int value : values)
        root = insert(root, value);

    cout << "AVL Inorder: ";
    inorder(root);

    return 0;
}
```

Output:

```text
AVL Inorder: 10 20 25 30 40 50
```

The inorder output is sorted because AVL is also a BST.

> This implementation demonstrates insertion and rebalancing. AVL deletion requires additional rebalancing logic.

## 10.4 AVL Complexity

| Operation | Time Complexity |
|---|---|
| Search | O(log N) |
| Insertion | O(log N) |
| Deletion | O(log N) |
| Single rotation | O(1) |

---

# Part 8: Difference-Based Comparison

## 11. Understand Which Concept Describes What

The most important point is that these terms describe different properties. They should not all be treated as mutually exclusive tree types.

| Concept | What does it describe? | Main rule |
|---|---|---|
| Binary Tree | Maximum number of children | At most 2 children |
| Full Binary Tree | Number of children | Every node has 0 or 2 children |
| Perfect Binary Tree | Level completion | Every level is full |
| Complete Binary Tree | Position of nodes | Last level fills left to right |
| Balanced Binary Tree | Height difference | Subtree height difference is at most 1 |
| BST | Value ordering | Left < Root < Right |
| AVL Tree | Ordering + balancing | BST rules + AVL balance condition |

## 11.1 Structural vs Ordering vs Balancing

| Category | Concepts | What to check |
|---|---|---|
| Basic structure | Binary Tree | Can a node have more than two children? |
| Structural shape | Full, Perfect, Complete | How many children does each node have? Are levels filled? |
| Height condition | Balanced Binary Tree | Is the subtree height difference at most 1 at every node? |
| Value ordering | BST | Are left values smaller and right values greater? |
| Self-balancing ordered tree | AVL | Does it follow BST rules and maintain balance? |

## 11.2 Important Relationships

- Full, Perfect, and Complete describe the **shape/structure** of a Binary Tree.
- Balanced describes a **height condition**.
- BST describes a **value-ordering rule**.
- AVL combines **BST ordering and a strict balancing condition**.
- A tree can satisfy more than one property at the same time. For example, a Perfect Binary Tree is also Full and Complete.

---

# Part 9: Interview Preparation

## 12. Important Interview Questions

### Tree Fundamentals
1. What is a Tree Data Structure?
2. What is the difference between a Tree and a Graph?
3. What are Root, Parent, Child, Leaf, Depth, and Height?
4. Why does a tree with `N` nodes have `N - 1` edges?

### Traversal
5. What is Tree Traversal?
6. What is the difference between DFS and BFS?
7. Explain Preorder, Inorder, and Postorder.
8. Why does BFS use a Queue?
9. Why does DFS use a Stack or Recursion?

### Binary Tree Structure
10. What is a Binary Tree?
11. What is the difference between Full and Perfect Binary Trees?
12. What is the difference between Perfect and Complete Binary Trees?
13. Can a Complete Binary Tree have a node with only one child?
14. Why are Complete Binary Trees useful for heaps?

### Balance and BST
15. What is a Balanced Binary Tree?
16. What is a Binary Search Tree?
17. Why does inorder traversal of a BST return sorted values?
18. What happens when a BST becomes skewed?
19. What are the average and worst-case BST complexities?

### AVL
20. What is an AVL Tree?
21. What is a Balance Factor?
22. Explain LL, RR, LR, and RL rotations.
23. Why does an AVL Tree need rotations?
24. Compare BST and AVL operation complexities.

---

# Part 10: Practice Problems

## 13. Beginner to Advanced Practice

| Level | Problem |
|---|---|
| Beginner | Implement a Binary Tree |
| Beginner | Preorder Traversal |
| Beginner | Inorder Traversal |
| Beginner | Postorder Traversal |
| Beginner | Level Order Traversal |
| Beginner | Count total nodes |
| Beginner | Find the height of a tree |
| Intermediate | Count leaf nodes |
| Intermediate | Find the maximum value |
| Intermediate | Search in a BST |
| Intermediate | Insert into a BST |
| Intermediate | Find minimum and maximum in a BST |
| Intermediate | Validate a BST |
| Intermediate | Find Lowest Common Ancestor |
| Advanced | Delete a node from a BST |
| Advanced | Check whether a tree is balanced |
| Advanced | Implement AVL insertion |
| Advanced | Implement all four AVL rotations |

---

# Part 11: Recommended Learning Roadmap

## 14. Follow This Order

```text
1. Tree Fundamentals
        ↓
2. Tree Terminology and Properties
        ↓
3. Tree Traversal (DFS and BFS)
        ↓
4. Binary Tree
        ↓
5. Full, Perfect and Complete Binary Trees
        ↓
6. Balanced Binary Tree
        ↓
7. Binary Search Tree
        ↓
8. AVL Tree and Rotations
        ↓
9. Interview Questions and Practice Problems
```

### Learning Goal

Before moving to the next topic, make sure you can:

1. Explain the concept in your own words.
2. Draw the tree structure.
3. Identify the differences from related concepts.
4. Perform a dry run with sample input.
5. Implement the basic operations in C++.
6. Explain time and space complexity.

---

# Part 12: বাংলা Version (বাংলায় শেখার জন্য)

> English section-এর topic order অনুসরণ করে নিচের বাংলা notes পড়বে। Code implementation-এর জন্য উপরের C++ section ব্যবহার করতে পারবে।

## ১. Tree Data Structure কী?

Tree হলো একটি Non-Linear Data Structure, যেখানে Node এবং Edge ব্যবহার করে Hierarchical Relationship তৈরি করা হয়। এখানে একটি Parent Node-এর অধীনে এক বা একাধিক Child Node থাকতে পারে।

### বাস্তব জীবনের উদাহরণ
- Computer-এর File ও Folder System
- Company Organization Structure
- HTML DOM
- Database Indexing
- Decision Tree

### গুরুত্বপূর্ণ Terminology

| Term | বাংলা অর্থ | Example |
|---|---|---|
| Root | সবচেয়ে উপরের Node | 1 |
| Parent | যে Node-এর Child আছে | 1 হলো 2 ও 3-এর Parent |
| Child | Parent-এর নিচের Node | 2 ও 3 |
| Siblings | একই Parent-এর Child | 2 ও 3 |
| Leaf | যার কোনো Child নেই | 4, 5, 6, 7 |
| Edge | দুইটি Node-এর সংযোগ | 1 → 2 |
| Ancestor | Parent, Grandparent ইত্যাদি | 1 হলো 4-এর Ancestor |
| Descendant | কোনো Node-এর নিচের Node | 4 হলো 1-এর Descendant |
| Degree | কোনো Node-এর Child সংখ্যা | 1-এর Degree = 2 |
| Depth | Root থেকে Node পর্যন্ত Edge সংখ্যা | 4-এর Depth = 2 |
| Height | Node থেকে সবচেয়ে দূরের Leaf পর্যন্ত Edge সংখ্যা | Root-এর Height = 2 |
| Subtree | একটি Node এবং তার সব Descendant | 2-কে Root ধরে Subtree |

**মনে রাখবে:** এই Guide-এ Root-এর Depth 0 এবং Leaf-এর Height 0 ধরা হয়েছে।

### Tree-এর Properties

যদি Tree-তে `N` সংখ্যক Node থাকে:

- মোট Edge হবে `N - 1`।
- যেকোনো দুইটি Node-এর মধ্যে একটি Unique Path থাকে।
- Tree Connected এবং এতে কোনো Cycle থাকে না।
- Root ছাড়া প্রত্যেক Node-এর একটি Parent থাকে।

## ২. Tree Traversal

Tree-এর প্রতিটি Node-কে নির্দিষ্ট Order অনুযায়ী Visit করাকে Tree Traversal বলে।

দুইটি প্রধান পদ্ধতি:

- **DFS:** একটি Branch যতদূর সম্ভব Explore করে, তারপর Backtracking করে।
- **BFS:** Level by Level Node Visit করে।

### DFS-এর তিনটি পদ্ধতি

| Traversal | Order | Output |
|---|---|---|
| Preorder | Root → Left → Right | 1 2 4 5 3 6 7 |
| Inorder | Left → Root → Right | 4 2 5 1 6 3 7 |
| Postorder | Left → Right → Root | 4 5 2 6 7 3 1 |

### BFS — Level Order

BFS প্রতিটি Level একে একে Visit করে এবং এখানে Queue (FIFO) ব্যবহার করা হয়।

Output:

```text
1 2 3 4 5 6 7
```

### DFS এবং BFS-এর পার্থক্য

| বিষয় | DFS | BFS |
|---|---|---|
| Full Form | Depth First Search | Breadth First Search |
| Data Structure | Stack অথবা Recursion | Queue |
| Approach | Branch by Branch | Level by Level |
| Principle | LIFO | FIFO |
| Application | Tree Traversal, Cycle Detection | Level Order, Unweighted Shortest Path |

**মনে রাখবে:** DFS-এ Stack/Recursion এবং BFS-এ Queue ব্যবহার করা হয়।

## ৩. Binary Tree

Binary Tree হলো এমন একটি Tree যেখানে প্রতিটি Node সর্বোচ্চ দুইটি Child রাখতে পারে:

1. Left Child
2. Right Child

একটি Node-এর কোনো Child না-ও থাকতে পারে, শুধু Left বা Right Child থাকতে পারে, অথবা উভয় Child থাকতে পারে।

### Properties

Root-এর Level 0 ধরে:

- Level `L`-এ সর্বোচ্চ Node = `2^L`
- Height `H` হলে সর্বোচ্চ Node = `2^(H+1) - 1`
- প্রতিটি Node-এর সর্বোচ্চ দুইটি Child থাকতে পারে।

**মনে রাখবে:** প্রত্যেক BST একটি Binary Tree, কিন্তু প্রত্যেক Binary Tree একটি BST নয়।

## ৪. Structural Types of Binary Tree

এই তিনটি Concept মূলত Tree-এর Structure এবং Child-এর অবস্থান বোঝায়।

### A. Full Binary Tree

Full Binary Tree-তে প্রতিটি Node-এর হয় ০টি, নয়তো ঠিক ২টি Child থাকবে। কোনো Node-এর একটি মাত্র Child থাকতে পারবে না।

Formula:

```text
L = I + 1
N = 2I + 1
```

এখানে:
- `I` = Internal Node-এর সংখ্যা
- `L` = Leaf Node-এর সংখ্যা
- `N` = মোট Node-এর সংখ্যা

### B. Perfect Binary Tree

Perfect Binary Tree-তে:

1. প্রতিটি Internal Node-এর ঠিক দুইটি Child থাকবে।
2. সব Leaf Node একই Level-এ থাকবে।
3. প্রতিটি Level সম্পূর্ণ Filled থাকবে।

Formula:

```text
Total Node:     N = 2^(H+1) - 1
Leaf Node:      L = 2^H
Internal Node:  I = 2^H - 1
```

### C. Complete Binary Tree

Complete Binary Tree-তে:

1. শেষ Level ছাড়া অন্য সব Level সম্পূর্ণ Filled থাকবে।
2. শেষ Level-এর Node-গুলো Left থেকে Right দিকে Filled হবে।
3. বাম পাশের Position খালি রেখে ডান পাশে Node রাখা যাবে না।

### Full, Perfect এবং Complete-এর পার্থক্য

| বিষয় | Full | Perfect | Complete |
|---|---|---|---|
| Main Rule | ০ অথবা ২টি Child | সব Level Filled | শেষ Level Left থেকে Right Filled |
| একটি Child থাকতে পারবে? | না | না | কিছু ক্ষেত্রে পারে |
| সব Leaf একই Level? | আবশ্যক নয় | হ্যাঁ | আবশ্যক নয় |
| সব Level Filled? | আবশ্যক নয় | হ্যাঁ | শেষ Level ছাড়া |
| মূল বিষয় | Child Count | Level Completion | Position of Nodes |

**Relationship:**
- প্রত্যেক Perfect Tree হলো Full।
- প্রত্যেক Perfect Tree হলো Complete।
- প্রত্যেক Full Tree Perfect নয়।
- প্রত্যেক Complete Tree Full নয়।

**সহজে মনে রাখবে:**
- Full = ০ অথবা ২টি Child।
- Perfect = সব Level Filled।
- Complete = শেষ Level বাম থেকে ডানে Filled।

### Complete Binary Tree-এর Array Representation

0-based Index হলে:

```text
Left Child  = 2 * i + 1
Right Child = 2 * i + 2
Parent      = (i - 1) / 2
```

Complete Binary Tree ব্যবহার হয় Binary Heap, Priority Queue, Heap Sort, Dijkstra's Algorithm এবং Prim's Algorithm-এ।

## ৫. Balanced Binary Tree

একটি Binary Tree-কে Height-Balanced বলা হয় যদি প্রত্যেক Node-এর Left এবং Right Subtree-এর Height-এর পার্থক্য সর্বোচ্চ 1 হয়।

```text
Balance Factor = Height(Left Subtree) - Height(Right Subtree)

-1 <= Balance Factor <= 1
```

Balanced Tree-এর Height সাধারণত `O(log N)`-এর মধ্যে থাকে। অন্যদিকে Skewed Tree-এর Height `O(N)` পর্যন্ত হতে পারে।

**মনে রাখবে:** Balanced Tree মানে দেখতে দুই পাশ সমান হওয়া নয়; প্রতিটি Node-এর Subtree Height-এর পার্থক্য সর্বোচ্চ 1 হতে হবে।

## ৬. Binary Search Tree (BST)

BST হলো একটি বিশেষ Binary Tree, যেখানে প্রতিটি Node-এর Value নির্দিষ্ট Ordering Rule মেনে চলে।

- Left Subtree-এর সব Value ছোট হবে।
- Right Subtree-এর সব Value বড় হবে।
- দুই Subtree-ও একই Rule মেনে চলবে।

এই Guide-এ Duplicate Value Allow করা হয়নি।

### BST-তে Inorder কেন Sorted Output দেয়?

BST Rule:

```text
Left < Root < Right
```

Inorder Traversal:

```text
Left → Root → Right
```

তাই Inorder Traversal করলে Value-গুলো Ascending Order-এ পাওয়া যায়।

### BST Complexity

| Operation | Average Case | Worst Case |
|---|---|---|
| Search | O(log N) | O(N) |
| Insertion | O(log N) | O(N) |
| Deletion | O(log N) | O(N) |

Normal BST নিজে থেকে Balanced থাকে না। Tree Skewed হয়ে গেলে Operation-এর Complexity `O(N)` হতে পারে।

## ৭. AVL Tree

AVL Tree হলো একটি Self-Balancing Binary Search Tree। এটি BST-এর Ordering Rule মেনে চলে এবং Balance Factor নিয়ন্ত্রণ করে।

```text
Balance Factor = Height(Left) - Height(Right)

Allowed: -1, 0, +1
```

কোনো Node Unbalanced হলে Rotation ব্যবহার করে Tree আবার Balance করা হয়।

### AVL-এর চারটি Rotation

| Case | Insertion কোথায় হয়েছে | Rotation |
|---|---|---|
| LL | Left Child-এর Left Subtree | Right Rotation |
| RR | Right Child-এর Right Subtree | Left Rotation |
| LR | Left Child-এর Right Subtree | Left তারপর Right |
| RL | Right Child-এর Left Subtree | Right তারপর Left |

সহজে মনে রাখবে:

```text
LL → Right
RR → Left
LR → Left + Right
RL → Right + Left
```

### AVL Complexity

| Operation | Time Complexity |
|---|---|
| Search | O(log N) |
| Insertion | O(log N) |
| Deletion | O(log N) |
| Rotation | O(1) |

উপরের English section-এ AVL Insertion-এর সম্পূর্ণ C++ Implementation দেওয়া হয়েছে। বাংলা অংশের পাশাপাশি সেই Code দেখে `getHeight()`, `getBalance()`, `leftRotate()`, `rightRotate()` এবং `insert()` বুঝে অনুশীলন করবে।

## ৮. সব Tree Concept-এর পার্থক্য

| Concept | কী বোঝায়? | Main Rule |
|---|---|---|
| Binary Tree | Child-এর সর্বোচ্চ সংখ্যা | সর্বোচ্চ ২টি Child |
| Full | Child-এর সংখ্যা | ০ অথবা ২টি Child |
| Perfect | Level-এর অবস্থা | সব Level Filled |
| Complete | Node-এর Position | শেষ Level Left থেকে Right Filled |
| Balanced | Height-এর পার্থক্য | প্রতিটি Node-এ পার্থক্য সর্বোচ্চ ১ |
| BST | Value Ordering | Left < Root < Right |
| AVL | Ordering + Balancing | BST + Balance Factor |

## ৯. Interview Questions

1. Tree Data Structure কী?
2. Tree এবং Graph-এর মধ্যে পার্থক্য কী?
3. Root, Parent, Child, Leaf, Depth এবং Height কী?
4. Tree Traversal কী?
5. DFS এবং BFS-এর পার্থক্য কী?
6. Preorder, Inorder এবং Postorder কীভাবে কাজ করে?
7. BFS-এ Queue ব্যবহার করা হয় কেন?
8. DFS-এ Stack অথবা Recursion ব্যবহার করা হয় কেন?
9. Binary Tree কী?
10. Full এবং Perfect Binary Tree-এর পার্থক্য কী?
11. Perfect এবং Complete Binary Tree-এর পার্থক্য কী?
12. Complete Binary Tree কি Heap-এর জন্য উপযোগী?
13. Balanced Binary Tree কী?
14. BST কী?
15. BST-এর Inorder Sorted Output দেয় কেন?
16. BST Skewed হয়ে গেলে কী সমস্যা হয়?
17. AVL Tree কী?
18. Balance Factor কী?
19. LL, RR, LR এবং RL Rotation কী?
20. BST এবং AVL-এর Time Complexity কত?

## ১০. Practice Problems

| Level | Problem |
|---|---|
| Beginner | Binary Tree তৈরি করা |
| Beginner | Preorder Traversal |
| Beginner | Inorder Traversal |
| Beginner | Postorder Traversal |
| Beginner | Level Order Traversal |
| Beginner | Total Node Count |
| Beginner | Tree Height বের করা |
| Intermediate | Leaf Node Count |
| Intermediate | Maximum Value বের করা |
| Intermediate | BST Search |
| Intermediate | BST Insert |
| Intermediate | BST-এর Minimum ও Maximum |
| Intermediate | Validate BST |
| Intermediate | Lowest Common Ancestor |
| Advanced | BST থেকে Node Delete |
| Advanced | Balanced Tree Check |
| Advanced | AVL Insertion |
| Advanced | চার ধরনের AVL Rotation |

## ১১. Recommended Learning Order

```text
1. Tree Fundamentals
        ↓
2. Tree Terminology and Properties
        ↓
3. Tree Traversal (DFS and BFS)
        ↓
4. Binary Tree
        ↓
5. Full, Perfect and Complete Binary Tree
        ↓
6. Balanced Binary Tree
        ↓
7. Binary Search Tree
        ↓
8. AVL Tree and Rotations
        ↓
9. Interview Questions and Practice
```

### শেখার লক্ষ্য

পরবর্তী Topic-এ যাওয়ার আগে নিশ্চিত হবে যে তুমি:

1. Concept নিজের ভাষায় Explain করতে পারো।
2. Tree Structure Draw করতে পারো।
3. Related Concept-গুলোর Difference বুঝিয়ে বলতে পারো।
4. Sample Input দিয়ে Dry Run করতে পারো।
5. C++-এ Basic Operation Implement করতে পারো।
6. Time এবং Space Complexity Explain করতে পারো।
