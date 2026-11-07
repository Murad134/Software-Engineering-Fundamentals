# Complete Tree Data Structure Learning Guide

A step-by-step guide to understanding Tree Data Structures, Tree Traversals, Binary Trees, Binary Search Trees, and AVL Trees using C++.

---

# Part 1: English Version

# 1. Tree Data Structure

## 1.1 What is a Tree?

A **Tree** is a non-linear hierarchical data structure consisting of nodes connected by edges.

Unlike arrays, linked lists, and stacks, a tree represents hierarchical relationships between data.

### Real-World Examples

- File and folder systems.
- Organization hierarchies.
- HTML DOM structure.
- Database indexing.
- Decision-making systems.

### Basic Tree Terminology

Consider the following tree:

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

| Term | Description | Example |
|---|---|---|
| Root | The topmost node | 1 |
| Parent | A node that has children | 1 is parent of 2 and 3 |
| Child | A node connected below a parent | 2 and 3 are children of 1 |
| Siblings | Nodes having the same parent | 2 and 3 |
| Leaf | A node with no children | 4, 5, 6, 7 |
| Edge | Connection between two nodes | 1 → 2 |
| Ancestor | Parent, grandparent, etc. | 1 is ancestor of 4 |
| Descendant | A node below another node | 4 is descendant of 1 |
| Degree | Number of children of a node | Degree of 1 = 2 |
| Depth | Number of edges from root to a node | Depth of 4 = 2 |
| Height | Longest downward path from a node to a leaf, measured in edges | Height of 1 = 2 |
| Subtree | A node and all its descendants | Subtree rooted at 2 |

**Important:** In this guide, the height of a leaf is 0 and the depth of the root is 0. Some books use different conventions.

## 1.2 Important Properties

For a tree with `N` nodes:

- A tree has exactly `N - 1` edges.
- There is exactly one path between any two nodes.
- A tree is connected and contains no cycles.
- Every node except the root has exactly one parent.
- A tree with `N` nodes has at least one root.

## 1.3 How to Think About a Tree

When you see a tree problem, identify:

1. Which node is the root?
2. What are the parent-child relationships?
3. Which nodes are leaves?
4. What is the height or depth?
5. Do you need to search, insert, delete, or traverse nodes?

---

# 2. Tree Traversal

## 2.1 What is Tree Traversal?

Tree Traversal means visiting every node of a tree in a specific order.

For example, consider:

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

We can visit these nodes in different ways.

There are two major traversal categories:

1. Depth First Search (DFS)
2. Breadth First Search (BFS)

## 2.2 DFS Traversal

DFS explores a branch as deeply as possible before backtracking.

There are three common DFS traversal methods.

### A. Preorder Traversal

**Order: Root → Left → Right**

How it works:

1. Visit the root.
2. Traverse the left subtree.
3. Traverse the right subtree.

Example:

```mermaid
flowchart TD
    A["1 (First)"] --> B["2 (Second)"]
    A --> C["3 (Fifth)"]
    B --> D["4 (Third)"]
    B --> E["5 (Fourth)"]
    C --> F["6 (Sixth)"]
    C --> G["7 (Seventh)"]
```

Output:

```text
1 2 4 5 3 6 7
```

### B. Inorder Traversal

**Order: Left → Root → Right**

How it works:

1. Traverse the left subtree.
2. Visit the root.
3. Traverse the right subtree.

Output:

```text
4 2 5 1 6 3 7
```

### C. Postorder Traversal

**Order: Left → Right → Root**

How it works:

1. Traverse the left subtree.
2. Traverse the right subtree.
3. Visit the root.

Output:

```text
4 5 2 6 7 3 1
```

## 2.3 BFS Traversal (Level Order)

BFS visits nodes level by level, from left to right.

It uses a **Queue (FIFO)** data structure.

Output:

```text
1 2 3 4 5 6 7
```

How it works:

1. Insert the root into the queue.
2. Remove the front node.
3. Visit that node.
4. Insert its left and right children if they exist.
5. Repeat until the queue becomes empty.

## 2.4 C++ Implementation of Tree Traversals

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

// Preorder: Root -> Left -> Right
void preorder(Node* root) {
    if (root == nullptr) return;

    cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

// Inorder: Left -> Root -> Right
void inorder(Node* root) {
    if (root == nullptr) return;

    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

// Postorder: Left -> Right -> Root
void postorder(Node* root) {
    if (root == nullptr) return;

    postorder(root->left);
    postorder(root->right);
    cout << root->data << " ";
}

// Level Order: BFS
void levelOrder(Node* root) {
    if (root == nullptr) return;

    queue<Node*> q;
    q.push(root);

    while (!q.empty()) {
        Node* current = q.front();
        q.pop();

        cout << current->data << " ";

        if (current->left)
            q.push(current->left);

        if (current->right)
            q.push(current->right);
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

Output:

```text
Preorder: 1 2 4 5 3 6 7
Inorder: 4 2 5 1 6 3 7
Postorder: 4 5 2 6 7 3 1
Level Order: 1 2 3 4 5 6 7
```

## 2.5 Traversal Complexity

| Traversal | Time Complexity | Auxiliary Space |
|---|---|---|
| Preorder | O(N) | O(H) |
| Inorder | O(N) | O(H) |
| Postorder | O(N) | O(H) |
| Level Order | O(N) | O(W) |

Where:

- `N` = Number of nodes.
- `H` = Height of the tree (recursive call stack).
- `W` = Maximum width of the tree (queue).

---

# 3. Binary Tree

## 3.1 What is a Binary Tree?

A **Binary Tree** is a tree data structure in which each node can have at most two children:

1. Left Child
2. Right Child

A node can have:

- No children.
- Only a left child.
- Only a right child.
- Both left and right children.

Example:

```mermaid
flowchart TD
    A((10)) --> B((20))
    A --> C((30))
    B --> D((40))
    B --> E((50))
    C --> F((60))
```

Here:

- 10 is the root.
- 20 and 30 are children of 10.
- 40 and 50 are children of 20.
- 60 is the left child of 30.

## 3.2 How to Implement a Binary Tree in C++

```cpp
#include <bits/stdc++.h>
using namespace std;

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

## 3.3 Important Properties

For a binary tree:

- Maximum number of nodes at level `L` = `2^L`, assuming root level is 0.
- Maximum number of nodes in a binary tree of height `H` = `2^(H+1) - 1`.
- A binary tree can be empty.
- Each node can have at most two children.

**Remember:** Every Binary Search Tree is a Binary Tree, but every Binary Tree is not a Binary Search Tree.

---

# 4. Full Binary Tree

## 4.1 What is a Full Binary Tree?

A **Full Binary Tree** is a binary tree where every node has either:

- Exactly 2 children, or
- 0 children.

A node cannot have exactly one child.

## 4.2 Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

This is a Full Binary Tree because:

- Node 1 has two children.
- Node 2 has two children.
- Node 3 has two children.
- Nodes 4, 5, 6, and 7 have zero children.

## 4.3 Invalid Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
```

This is NOT a Full Binary Tree because node 2 has exactly one child.

## 4.4 Important Properties

If:

- `I` = Number of internal nodes.
- `L` = Number of leaf nodes.
- `N` = Total number of nodes.

Then:

```text
L = I + 1
N = 2I + 1
```

Example:

If there are 3 internal nodes:

```text
L = 3 + 1 = 4
N = 3 + 4 = 7
```

**Key idea:** Every internal node must have exactly two children.

---

# 5. Perfect Binary Tree

## 5.1 What is a Perfect Binary Tree?

A **Perfect Binary Tree** is a binary tree where:

1. Every internal node has exactly two children.
2. All leaf nodes are at the same level.

In simple words, every level is completely filled.

## 5.2 Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

This is a Perfect Binary Tree because:

- Every internal node has two children.
- All leaf nodes are at level 2.
- Every level is completely filled.

## 5.3 Important Formula

If the height is `H` and the root is at level 0:

**Total number of nodes:**

```text
N = 2^(H+1) - 1
```

**Number of leaf nodes:**

```text
L = 2^H
```

**Number of internal nodes:**

```text
I = 2^H - 1
```

Example:

For height 2:

```text
N = 2^(2+1) - 1
N = 8 - 1
N = 7
```

## 5.4 Full vs Perfect Binary Tree

| Full Binary Tree | Perfect Binary Tree |
|---|---|
| Every node has either 0 or 2 children. | Every internal node has 2 children. |
| Leaf nodes may be at different levels. | All leaf nodes are at the same level. |
| Every full tree does not need to be perfect. | Every perfect tree is full. |

**Remember:** Perfect Binary Tree = Full Binary Tree + All leaves at the same level.

---

# 6. Complete Binary Tree

## 6.1 What is a Complete Binary Tree?

A **Complete Binary Tree** is a binary tree where:

1. Every level is completely filled except possibly the last level.
2. Nodes at the last level are filled from left to right.
3. There must not be a gap before a later node at the last level.

## 6.2 Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
```

This is a Complete Binary Tree because:

- Levels 0 and 1 are completely filled.
- The last level is filled from left to right.
- There is no missing position before node 6.

## 6.3 Invalid Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    C --> G((7))
```

This is NOT a Complete Binary Tree because node 7 appears after missing positions on the left side of the last level.

## 6.4 Array Representation

Complete Binary Trees can be efficiently stored in arrays.

For a 0-based array index `i`:

```text
Left Child  = 2 * i + 1
Right Child = 2 * i + 2
Parent      = (i - 1) / 2
```

Example:

```text
Tree:

        1
       / \
      2   3
     / \  /
    4  5 6

Array:
[1, 2, 3, 4, 5, 6]
```

For node at index 1:

```text
Left Child  = 2 * 1 + 1 = 3  → 4
Right Child = 2 * 1 + 2 = 4 → 5
Parent      = (1 - 1) / 2 = 0 → 1
```

## 6.5 Real-World Application

Complete Binary Trees are especially important for implementing **Binary Heaps**, which are used in:

- Priority Queues.
- Heap Sort.
- Dijkstra's Algorithm.
- Prim's Algorithm.

**Remember:** Complete Binary Tree = All levels full except possibly the last, which is filled from left to right.

---

# 7. Balanced Binary Tree

## 7.1 What is a Balanced Binary Tree?

A binary tree is height-balanced if, for every node, the difference between the heights of its left and right subtrees is at most 1.

Formula:

```text
Balance Factor = Height(Left Subtree) - Height(Right Subtree)
```

For a height-balanced tree:

```text
-1 <= Balance Factor <= 1
```

## 7.2 Balanced Example

```mermaid
flowchart TD
    A((10)) --> B((20))
    A --> C((30))
    B --> D((40))
    B --> E((50))
    C --> F((60))
```

The height difference at every node is at most 1.

## 7.3 Unbalanced Example

```mermaid
flowchart TD
    A((10)) --> B((20))
    B --> C((30))
    C --> D((40))
    D --> E((50))
```

This is a skewed tree and is not height-balanced.

## 7.4 Why Do We Need Balanced Trees?

Consider searching for a value in a tree.

If the tree is balanced, its height is approximately logarithmic:

```text
O(log N)
```

If the tree becomes skewed, its height can become:

```text
O(N)
```

A balanced tree keeps the height small, improving operations such as searching, insertion, and deletion.

**Important:** Height-balanced is a specific structural property. It does not simply mean that the tree looks visually symmetric.

---

# 8. Binary Search Tree (BST)

## 8.1 What is a Binary Search Tree?

A **Binary Search Tree (BST)** is a binary tree that follows a specific ordering rule.

For every node:

- Values in the left subtree are smaller than the node.
- Values in the right subtree are greater than the node.
- Both left and right subtrees must also follow BST rules.

For this guide, duplicate values are not allowed.

## 8.2 Example

Insert these values:

```text
50, 30, 70, 20, 40, 60, 80
```

BST:

```mermaid
flowchart TD
    A((50)) --> B((30))
    A --> C((70))
    B --> D((20))
    B --> E((40))
    C --> F((60))
    C --> G((80))
```

## 8.3 How BST Insertion Works

Let's insert:

```text
50, 30, 70, 20
```

Step 1: Insert 50.

The tree is empty, so 50 becomes the root.

Step 2: Insert 30.

```text
30 < 50
```

Move to the left of 50.

Step 3: Insert 70.

```text
70 > 50
```

Move to the right of 50.

Step 4: Insert 20.

```text
20 < 50
20 < 30
```

Insert 20 as the left child of 30.

## 8.4 C++ Implementation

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

// Insert a value
Node* insert(Node* root, int value) {
    if (root == nullptr) {
        return new Node(value);
    }

    if (value < root->data) {
        root->left = insert(root->left, value);
    }
    else if (value > root->data) {
        root->right = insert(root->right, value);
    }

    return root;
}

// Search a value
bool search(Node* root, int key) {
    if (root == nullptr) {
        return false;
    }

    if (root->data == key) {
        return true;
    }

    if (key < root->data) {
        return search(root->left, key);
    }

    return search(root->right, key);
}

// Inorder traversal
void inorder(Node* root) {
    if (root == nullptr) return;

    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

int main() {
    Node* root = nullptr;

    vector<int> values = {50, 30, 70, 20, 40, 60, 80};

    for (int value : values) {
        root = insert(root, value);
    }

    cout << "Inorder: ";
    inorder(root);

    cout << "\nSearch 40: ";
    cout << (search(root, 40) ? "Found" : "Not Found");

    return 0;
}
```

Output:

```text
Inorder: 20 30 40 50 60 70 80
Search 40: Found
```

## 8.5 Why Does Inorder Traversal Matter in BST?

Inorder traversal follows:

```text
Left → Root → Right
```

Since BST values are ordered:

- Left values are smaller.
- Root comes next.
- Right values are greater.

Therefore, inorder traversal of a BST produces values in ascending order.

## 8.6 BST Search Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(log N), under reasonably balanced/random structure |
| Worst Case | O(N), when the tree is skewed |

**Important:** A normal BST does not automatically remain balanced.

---

# 9. AVL Tree

## 9.1 What is an AVL Tree?

An **AVL Tree** is a self-balancing Binary Search Tree.

It follows all BST ordering rules and additionally maintains a balance condition.

For every node:

```text
Balance Factor = Height(Left) - Height(Right)
```

Allowed balance factors:

```text
-1, 0, +1
```

If insertion or deletion makes a node unbalanced, the AVL Tree performs rotations to restore balance.

## 9.2 Why Do We Need AVL Trees?

A normal BST can become skewed.

Example:

Insert:

```text
10, 20, 30, 40, 50
```

Normal BST:

```mermaid
flowchart TD
    A((10)) --> B((20))
    B --> C((30))
    C --> D((40))
    D --> E((50))
```

Searching can take `O(N)` time.

An AVL Tree automatically balances itself to keep its height `O(log N)`.

## 9.3 Four Types of AVL Rotations

There are four imbalance cases:

1. LL (Left Left)
2. RR (Right Right)
3. LR (Left Right)
4. RL (Right Left)

### A. LL Case — Right Rotation

Occurs when a node becomes unbalanced because a value is inserted into the left subtree of its left child.

Before:

```mermaid
flowchart TD
    A((30)) --> B((20))
    B --> C((10))
```

Solution: Perform a Right Rotation.

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### B. RR Case — Left Rotation

Occurs when a value is inserted into the right subtree of the right child.

Before:

```mermaid
flowchart TD
    A((10)) --> B((20))
    B --> C((30))
```

Solution: Perform a Left Rotation.

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### C. LR Case — Left Rotation + Right Rotation

Occurs when a value is inserted into the right subtree of the left child.

Before:

```mermaid
flowchart TD
    A((30)) --> B((10))
    B --> C((20))
```

Solution:

1. Left rotate the left child.
2. Right rotate the unbalanced node.

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### D. RL Case — Right Rotation + Left Rotation

Occurs when a value is inserted into the left subtree of the right child.

Before:

```mermaid
flowchart TD
    A((10)) --> B((30))
    B --> C((20))
```

Solution:

1. Right rotate the right child.
2. Left rotate the unbalanced node.

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

## 9.4 How to Identify the Rotation?

| Case | Insertion Location | Required Rotation |
|---|---|---|
| LL | Left subtree of left child | Right Rotation |
| RR | Right subtree of right child | Left Rotation |
| LR | Right subtree of left child | Left Rotation, then Right Rotation |
| RL | Left subtree of right child | Right Rotation, then Left Rotation |

**Easy memory trick:**

- LL → Right
- RR → Left
- LR → Left + Right
- RL → Right + Left

## 9.5 AVL Tree C++ Implementation

The following implementation demonstrates AVL insertion and all four rotation cases.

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

    return getHeight(node->left) -
           getHeight(node->right);
}

void updateHeight(Node* node) {
    node->height = 1 + max(
        getHeight(node->left),
        getHeight(node->right)
    );
}

// Right Rotation
Node* rightRotate(Node* y) {
    Node* x = y->left;
    Node* T2 = x->right;

    x->right = y;
    y->left = T2;

    updateHeight(y);
    updateHeight(x);

    return x;
}

// Left Rotation
Node* leftRotate(Node* x) {
    Node* y = x->right;
    Node* T2 = y->left;

    y->left = x;
    x->right = T2;

    updateHeight(x);
    updateHeight(y);

    return y;
}

// AVL Insertion
Node* insert(Node* root, int key) {
    // Normal BST insertion
    if (!root) {
        return new Node(key);
    }

    if (key < root->key) {
        root->left = insert(root->left, key);
    }
    else if (key > root->key) {
        root->right = insert(root->right, key);
    }
    else {
        return root; // Ignore duplicates
    }

    // Update height
    updateHeight(root);

    // Check balance
    int balance = getBalance(root);

    // LL Case
    if (balance > 1 && key < root->left->key) {
        return rightRotate(root);
    }

    // RR Case
    if (balance < -1 && key > root->right->key) {
        return leftRotate(root);
    }

    // LR Case
    if (balance > 1 && key > root->left->key) {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    // RL Case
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

    for (int value : values) {
        root = insert(root, value);
    }

    cout << "AVL Inorder: ";
    inorder(root);

    return 0;
}
```

Output:

```text
AVL Inorder: 10 20 25 30 40 50
```

The inorder output is sorted because an AVL Tree is also a BST.

**Note:** This code demonstrates insertion and rebalancing. AVL deletion requires additional rebalancing logic.

## 9.6 AVL Tree Complexity

| Operation | Time Complexity |
|---|---|
| Search | O(log N) |
| Insertion | O(log N) |
| Deletion | O(log N) |
| Rotation | O(1) |

---

# 10. Comparison of Tree Types

| Tree Type | Main Rule | Important Property |
|---|---|---|
| Binary Tree | At most 2 children | No ordering rule required |
| Full Binary Tree | 0 or 2 children | No node has exactly 1 child |
| Perfect Binary Tree | All levels completely filled | All leaves at the same level |
| Complete Binary Tree | Last level filled left to right | Used in Binary Heaps |
| Balanced Binary Tree | Height difference at each node is at most 1 | Keeps height small |
| Binary Search Tree | Left < Root < Right | Inorder gives sorted values |
| AVL Tree | BST + balance factor constraint | Self-balancing BST |

# 11. Important Interview Questions

1. What is a Tree Data Structure?
2. What is the difference between a tree and a graph?
3. What are root, parent, child, leaf, depth, and height?
4. What is Tree Traversal?
5. What is the difference between DFS and BFS?
6. What are Preorder, Inorder, and Postorder traversals?
7. Why does BFS use a Queue?
8. Why does DFS use a Stack or Recursion?
9. What is a Binary Tree?
10. What is the difference between Full and Perfect Binary Trees?
11. What is the difference between Perfect and Complete Binary Trees?
12. What is a Balanced Binary Tree?
13. What is a Binary Search Tree?
14. Why does Inorder Traversal of a BST return sorted values?
15. What happens when a BST becomes skewed?
16. What is an AVL Tree?
17. What is a Balance Factor?
18. Explain LL, RR, LR, and RL rotations.
19. Why do AVL Trees need rotations?
20. What is the time complexity of BST and AVL operations?

# 12. Practice Problems

Practice these in order:

| Level | Problem |
|---|---|
| Beginner | Implement a Binary Tree |
| Beginner | Preorder Traversal |
| Beginner | Inorder Traversal |
| Beginner | Postorder Traversal |
| Beginner | Level Order Traversal |
| Beginner | Count the Number of Nodes |
| Beginner | Find the Height of a Tree |
| Intermediate | Count Leaf Nodes |
| Intermediate | Find the Maximum Value |
| Intermediate | Search in a BST |
| Intermediate | Insert into a BST |
| Intermediate | Find Minimum and Maximum in a BST |
| Intermediate | Validate a BST |
| Intermediate | Find the Lowest Common Ancestor |
| Advanced | Delete a Node from a BST |
| Advanced | Check Whether a Tree is Balanced |
| Advanced | Implement AVL Insertion |
| Advanced | Implement All Four AVL Rotations |

# 13. Recommended Learning Order

Follow this order instead of jumping directly into AVL Trees:

```text
1. Tree Data Structure
       ↓
2. Tree Terminology
       ↓
3. Tree Traversal
       ↓
4. Binary Tree
       ↓
5. Full Binary Tree
       ↓
6. Perfect Binary Tree
       ↓
7. Complete Binary Tree
       ↓
8. Balanced Binary Tree
       ↓
9. Binary Search Tree
       ↓
10. AVL Tree
```

**Learning Goal:** Before moving to the next topic, you should be able to explain the concept, draw its structure, perform a dry run, and implement the basic operations in C++.

---

# Part 2: বাংলা Version

# ১. Tree Data Structure

## ১.১ Tree কী?

Tree হলো একটি Non-Linear Data Structure, যেখানে Node এবং Edge ব্যবহার করে hierarchical relationship তৈরি করা হয়।

Array বা Linked List-এর মতো data একটার পর একটা সাজানো থাকে না। বরং একটি parent node-এর অধীনে একাধিক child node থাকতে পারে।

### বাস্তব জীবনের উদাহরণ

- Computer-এর File ও Folder System।
- Company Organization Structure।
- HTML DOM।
- Database Indexing।
- Decision Tree।

### Tree-এর গুরুত্বপূর্ণ Terminology

নিচের Tree-টি দেখো:

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

| Term | অর্থ | Example |
|---|---|---|
| Root | Tree-এর সবচেয়ে উপরের Node | 1 |
| Parent | যে Node-এর Child আছে | 1 হলো 2 ও 3-এর Parent |
| Child | Parent-এর নিচের Node | 2 ও 3 |
| Siblings | একই Parent-এর Child | 2 ও 3 |
| Leaf | যার কোনো Child নেই | 4, 5, 6, 7 |
| Edge | দুইটি Node-এর সংযোগ | 1 → 2 |
| Ancestor | Parent, Grandparent ইত্যাদি | 1 হলো 4-এর Ancestor |
| Descendant | কোনো Node-এর নিচের Node | 4 হলো 1-এর Descendant |
| Degree | কোনো Node-এর Child সংখ্যা | 1-এর Degree = 2 |
| Depth | Root থেকে কোনো Node পর্যন্ত Edge সংখ্যা | 4-এর Depth = 2 |
| Height | কোনো Node থেকে সবচেয়ে দূরের Leaf পর্যন্ত Edge সংখ্যা | 1-এর Height = 2 |
| Subtree | একটি Node এবং তার সব Descendant | 2-কে Root ধরে Subtree |

**মনে রাখবে:** এখানে Leaf-এর Height 0 এবং Root-এর Depth 0 ধরা হয়েছে।

## ১.২ গুরুত্বপূর্ণ Properties

যদি Tree-তে `N` সংখ্যক Node থাকে:

- মোট Edge হবে `N - 1`।
- যেকোনো দুইটি Node-এর মধ্যে ঠিক একটি Unique Path থাকে।
- Tree Connected এবং এতে কোনো Cycle থাকে না।
- Root ছাড়া প্রত্যেক Node-এর একটি Parent থাকে।

## ১.৩ কীভাবে চিন্তা করবে?

কোনো Tree Problem দেখলে প্রথমে চিন্তা করবে:

1. Root Node কোনটি?
2. কোন Node কার Parent এবং Child?
3. Leaf Node কোনগুলো?
4. Tree-এর Height এবং Depth কত?
5. তোমাকে Search, Insert, Delete নাকি Traversal করতে হবে?

---

# ২. Tree Traversal

## ২.১ Tree Traversal কী?

Tree-এর প্রতিটি Node-কে একটি নির্দিষ্ট Order অনুযায়ী Visit করাকে Tree Traversal বলে।

Tree Traversal মূলত দুই ধরনের:

1. DFS (Depth First Search)
2. BFS (Breadth First Search)

## ২.২ DFS Traversal

DFS একটি Branch যতদূর সম্ভব Explore করে, তারপর Backtracking করে অন্য Branch-এ যায়।

DFS-এর তিনটি গুরুত্বপূর্ণ পদ্ধতি রয়েছে।

### A. Preorder Traversal

**Order: Root → Left → Right**

কাজের ধাপ:

1. প্রথমে Root Visit করবে।
2. এরপর Left Subtree Traverse করবে।
3. সবশেষে Right Subtree Traverse করবে।

Example:

```text
       1
      / \
     2   3
    / \ / \
   4  5 6  7
```

Output:

```text
1 2 4 5 3 6 7
```

### B. Inorder Traversal

**Order: Left → Root → Right**

কাজের ধাপ:

1. প্রথমে Left Subtree Traverse করবে।
2. এরপর Root Visit করবে।
3. সবশেষে Right Subtree Traverse করবে।

Output:

```text
4 2 5 1 6 3 7
```

### C. Postorder Traversal

**Order: Left → Right → Root**

কাজের ধাপ:

1. প্রথমে Left Subtree Traverse করবে।
2. এরপর Right Subtree Traverse করবে।
3. সবশেষে Root Visit করবে।

Output:

```text
4 5 2 6 7 3 1
```

## ২.৩ BFS বা Level Order Traversal

BFS Tree-এর প্রতিটি Level একে একে Visit করে।

এখানে **Queue (FIFO)** ব্যবহার করা হয়।

Output:

```text
1 2 3 4 5 6 7
```

কাজের ধাপ:

1. Root-কে Queue-তে Insert করবে।
2. Queue-এর Front থেকে Node বের করবে।
3. Node-টিকে Visit করবে।
4. তার Left এবং Right Child থাকলে Queue-তে Insert করবে।
5. Queue Empty না হওয়া পর্যন্ত একই কাজ করবে।

## ২.৪ BFS এবং DFS-এর পার্থক্য

| Parameters | BFS | DFS |
|---|---|---|
| Full Form | Breadth First Search | Depth First Search |
| Data Structure | Queue | Stack অথবা Recursion |
| Approach | FIFO | LIFO |
| Traversal | Level by Level | Branch by Branch |
| Shortest Path | Unweighted Graph-এ Shortest Path বের করতে পারে | সাধারণভাবে Shortest Path নিশ্চিত করে না |
| Suitable For | কাছের Node আগে Explore করা | গভীরভাবে Branch Explore করা |
| Applications | Level Order, Unweighted Shortest Path | Cycle Detection, Topological Sort, Tree Traversal |

**মনে রাখবে:** BFS Queue ব্যবহার করে এবং DFS Stack অথবা Recursion ব্যবহার করে।

---

# ৩. Binary Tree

## ৩.১ Binary Tree কী?

Binary Tree হলো এমন একটি Tree যেখানে প্রতিটি Node সর্বোচ্চ দুইটি Child রাখতে পারে।

দুইটি Child হলো:

1. Left Child
2. Right Child

একটি Node-এর হতে পারে:

- কোনো Child নেই।
- শুধু Left Child আছে।
- শুধু Right Child আছে।
- Left এবং Right উভয় Child আছে।

Example:

```mermaid
flowchart TD
    A((10)) --> B((20))
    A --> C((30))
    B --> D((40))
    B --> E((50))
    C --> F((60))
```

এখানে:

- 10 হলো Root।
- 20 এবং 30 হলো 10-এর Child।
- 40 এবং 50 হলো 20-এর Child।
- 60 হলো 30-এর Left Child।

## ৩.২ C++-এ Binary Tree তৈরি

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

এখানে প্রতিটি Node-এর মধ্যে তিনটি জিনিস রয়েছে:

- `data` — Node-এর Value।
- `left` — Left Child-এর Address।
- `right` — Right Child-এর Address।

## ৩.৩ গুরুত্বপূর্ণ Properties

Root-এর Level 0 ধরে:

- Level `L`-এ সর্বোচ্চ Node = `2^L`
- Height `H` হলে সর্বোচ্চ Node = `2^(H+1) - 1`
- প্রতিটি Node-এর সর্বোচ্চ দুইটি Child থাকতে পারে।

**মনে রাখবে:** প্রত্যেক BST একটি Binary Tree, কিন্তু প্রত্যেক Binary Tree একটি BST নয়।

---

# ৪. Full Binary Tree

## ৪.১ Full Binary Tree কী?

Full Binary Tree হলো এমন একটি Binary Tree যেখানে প্রতিটি Node-এর:

- ঠিক ২টি Child থাকবে, অথবা
- ০টি Child থাকবে।

কোনো Node-এর ঠিক ১টি Child থাকতে পারবে না।

## ৪.২ Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

এটি Full Binary Tree কারণ:

- Node 1-এর দুইটি Child।
- Node 2-এর দুইটি Child।
- Node 3-এর দুইটি Child।
- Node 4, 5, 6, 7-এর কোনো Child নেই।

## ৪.৩ Invalid Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
```

এটি Full Binary Tree নয়। কারণ Node 2-এর মাত্র একটি Child রয়েছে।

## ৪.৪ গুরুত্বপূর্ণ Formula

ধরি:

- `I` = Internal Node-এর সংখ্যা।
- `L` = Leaf Node-এর সংখ্যা।
- `N` = মোট Node-এর সংখ্যা।

তাহলে:

```text
L = I + 1
N = 2I + 1
```

Example:

যদি Internal Node 3টি হয়:

```text
L = 3 + 1 = 4
N = 3 + 4 = 7
```

**মনে রাখবে:** Full Binary Tree-তে Internal Node-এর ঠিক দুইটি Child থাকতে হবে।

---

# ৫. Perfect Binary Tree

## ৫.১ Perfect Binary Tree কী?

Perfect Binary Tree হলো এমন একটি Binary Tree যেখানে:

1. প্রতিটি Internal Node-এর ঠিক দুইটি Child থাকবে।
2. সব Leaf Node একই Level-এ থাকবে।
3. প্রতিটি Level সম্পূর্ণ Filled থাকবে।

## ৫.২ Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
    C --> G((7))
```

এটি Perfect Binary Tree কারণ:

- প্রত্যেক Internal Node-এর দুইটি Child আছে।
- সব Leaf Node একই Level-এ রয়েছে।
- কোনো Level অসম্পূর্ণ নয়।

## ৫.৩ Formula

Height `H` হলে:

মোট Node:

```text
N = 2^(H+1) - 1
```

Leaf Node:

```text
L = 2^H
```

Internal Node:

```text
I = 2^H - 1
```

Example:

Height 2 হলে:

```text
N = 2^(2+1) - 1
N = 8 - 1
N = 7
```

## ৫.৪ Full এবং Perfect Binary Tree-এর পার্থক্য

| Full Binary Tree | Perfect Binary Tree |
|---|---|
| প্রতিটি Node-এর ০ অথবা ২টি Child থাকবে। | প্রতিটি Internal Node-এর ২টি Child থাকবে। |
| Leaf Node ভিন্ন Level-এ থাকতে পারে। | সব Leaf একই Level-এ থাকবে। |
| সব Full Tree Perfect নয়। | প্রত্যেক Perfect Tree Full। |

**মনে রাখবে:**

Perfect Binary Tree = Full Binary Tree + সব Leaf একই Level-এ।

---

# ৬. Complete Binary Tree

## ৬.১ Complete Binary Tree কী?

Complete Binary Tree হলো এমন একটি Binary Tree যেখানে:

1. শেষ Level ছাড়া অন্য সব Level সম্পূর্ণ Filled থাকবে।
2. শেষ Level-এর Node-গুলো Left থেকে Right দিকে Filled হবে।
3. শেষ Level-এ বাম পাশে কোনো Position খালি রেখে ডান পাশে Node রাখা যাবে না।

## ৬.২ Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    B --> E((5))
    C --> F((6))
```

এটি Complete Binary Tree কারণ:

- প্রথম দুইটি Level সম্পূর্ণ Filled।
- শেষ Level বাম দিক থেকে Filled হয়েছে।
- কোনো Missing Position নেই।

## ৬.৩ Invalid Example

```mermaid
flowchart TD
    A((1)) --> B((2))
    A --> C((3))
    B --> D((4))
    C --> G((7))
```

এটি Complete Binary Tree নয়। কারণ শেষ Level-এ বাম দিকের Position খালি রেখে ডান পাশে Node রাখা হয়েছে।

## ৬.৪ Array Representation

Complete Binary Tree-কে Array দিয়ে Efficiently Store করা যায়।

যদি Array Index 0 থেকে শুরু হয়:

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
```

Array:

```text
[1, 2, 3, 4, 5, 6]
```

Node 2-এর Index 1।

```text
Left Child  = 2 * 1 + 1 = 3 → 4
Right Child = 2 * 1 + 2 = 4 → 5
Parent      = (1 - 1) / 2 = 0 → 1
```

## ৬.৫ কোথায় ব্যবহার হয়?

Complete Binary Tree ব্যবহার করা হয়:

- Binary Heap।
- Priority Queue।
- Heap Sort।
- Dijkstra's Algorithm।
- Prim's Algorithm।

**মনে রাখবে:** Complete Binary Tree-এর শেষ Level বাম থেকে ডানে Filled হয়।

---

# ৭. Balanced Binary Tree

## ৭.১ Balanced Binary Tree কী?

একটি Binary Tree-কে Height-Balanced বলা হয় যদি প্রত্যেক Node-এর Left এবং Right Subtree-এর Height-এর পার্থক্য সর্বোচ্চ 1 হয়।

Formula:

```text
Balance Factor = Height(Left Subtree) - Height(Right Subtree)
```

Balanced হওয়ার শর্ত:

```text
-1 <= Balance Factor <= 1
```

## ৭.২ Balanced Example

```mermaid
flowchart TD
    A((10)) --> B((20))
    A --> C((30))
    B --> D((40))
    B --> E((50))
    C --> F((60))
```

এখানে প্রতিটি Node-এর Left এবং Right Subtree-এর Height-এর পার্থক্য সর্বোচ্চ 1।

## ৭.৩ Unbalanced Example

```mermaid
flowchart TD
    A((10)) --> B((20))
    B --> C((30))
    C --> D((40))
    D --> E((50))
```

এটি একটি Skewed Tree। এখানে Height বেশি হয়ে গেছে, তাই এটি Balanced নয়।

## ৭.৪ কেন Balanced Tree দরকার?

ধরো, তোমাকে একটি Tree-তে কোনো Value Search করতে হবে।

Tree Balanced হলে Height প্রায় `log N` হয়।

তাই Search-এর সময়:

```text
O(log N)
```

কিন্তু Tree Skewed হলে Height `N` পর্যন্ত হতে পারে।

তখন Search-এর সময়:

```text
O(N)
```

Balanced Tree Height ছোট রাখে, ফলে Searching, Insertion এবং Deletion Efficient হয়।

**মনে রাখবে:** Balanced Tree মানে দেখতে দুই পাশ সমান হওয়া নয়। প্রতিটি Node-এর Subtree Height-এর পার্থক্য সর্বোচ্চ 1 হওয়াই এখানে শর্ত।

---

# ৮. Binary Search Tree (BST)

## ৮.১ BST কী?

Binary Search Tree হলো একটি বিশেষ ধরনের Binary Tree যেখানে প্রতিটি Node-এর Value একটি নির্দিষ্ট Ordering Rule মেনে চলে।

প্রতিটি Node-এর জন্য:

- Left Subtree-এর সব Value ছোট হবে।
- Right Subtree-এর সব Value বড় হবে।
- Left এবং Right Subtree-ও একই BST Rule মেনে চলবে।

এই Guide-এ Duplicate Value Allow করা হয়নি।

## ৮.২ Example

নিচের Value-গুলো Insert করব:

```text
50, 30, 70, 20, 40, 60, 80
```

BST:

```mermaid
flowchart TD
    A((50)) --> B((30))
    A --> C((70))
    B --> D((20))
    B --> E((40))
    C --> F((60))
    C --> G((80))
```

## ৮.৩ BST-তে Insertion কীভাবে কাজ করে?

ধরো Insert করতে হবে:

```text
50, 30, 70, 20
```

**Step 1:** 50 Insert করব।

Tree Empty, তাই 50 হবে Root।

**Step 2:** 30 Insert করব।

```text
30 < 50
```

তাই 50-এর Left Side-এ যাবে।

**Step 3:** 70 Insert করব।

```text
70 > 50
```

তাই 50-এর Right Side-এ যাবে।

**Step 4:** 20 Insert করব।

```text
20 < 50
20 < 30
```

তাই 20, Node 30-এর Left Child হবে।

## ৮.৪ BST-এর C++ Implementation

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

// Insert
Node* insert(Node* root, int value) {
    if (root == nullptr) {
        return new Node(value);
    }

    if (value < root->data) {
        root->left = insert(root->left, value);
    }
    else if (value > root->data) {
        root->right = insert(root->right, value);
    }

    return root;
}

// Search
bool search(Node* root, int key) {
    if (root == nullptr) {
        return false;
    }

    if (root->data == key) {
        return true;
    }

    if (key < root->data) {
        return search(root->left, key);
    }

    return search(root->right, key);
}

// Inorder
void inorder(Node* root) {
    if (root == nullptr) return;

    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

int main() {
    Node* root = nullptr;

    vector<int> values = {50, 30, 70, 20, 40, 60, 80};

    for (int value : values) {
        root = insert(root, value);
    }

    cout << "Inorder: ";
    inorder(root);

    cout << "\nSearch 40: ";
    cout << (search(root, 40) ? "Found" : "Not Found");

    return 0;
}
```

Output:

```text
Inorder: 20 30 40 50 60 70 80
Search 40: Found
```

## ৮.৫ BST-তে Inorder কেন Sorted Output দেয়?

Inorder-এর Order:

```text
Left → Root → Right
```

BST-এর Rule:

```text
Left < Root < Right
```

তাই প্রথমে ছোট Value, তারপর Root, এরপর বড় Value পাওয়া যায়।

ফলে Inorder Traversal করলে সব Value Ascending Order-এ পাওয়া যায়।

## ৮.৬ BST-এর Time Complexity

| Operation | Complexity |
|---|---|
| Best Case Search | O(1) |
| Average Case | O(log N), Tree মোটামুটি Balanced হলে |
| Worst Case | O(N), Tree Skewed হলে |

**মনে রাখবে:** Normal BST নিজে থেকে Balanced থাকে না।

---

# ৯. AVL Tree

## ৯.১ AVL Tree কী?

AVL Tree হলো একটি **Self-Balancing Binary Search Tree**।

এটি BST-এর সব Ordering Rule মেনে চলে। পাশাপাশি প্রতিটি Node-এর Balance Factor নিয়ন্ত্রণ করে।

Formula:

```text
Balance Factor = Height(Left) - Height(Right)
```

Allowed Balance Factor:

```text
-1, 0, +1
```

যদি Insertion বা Deletion-এর কারণে কোনো Node Unbalanced হয়ে যায়, AVL Tree Rotation ব্যবহার করে আবার Balance করে।

## ৯.২ কেন AVL Tree প্রয়োজন?

Normal BST Skewed হয়ে যেতে পারে।

ধরো Insert করলে:

```text
10, 20, 30, 40, 50
```

Normal BST:

```mermaid
flowchart TD
    A((10)) --> B((20))
    B --> C((30))
    C --> D((40))
    D --> E((50))
```

এখানে Searching-এর Complexity `O(N)` পর্যন্ত হতে পারে।

AVL Tree Automatic Rotation করে Height ছোট রাখে, তাই Search, Insert এবং Delete-এর Complexity `O(log N)` থাকে।

## ৯.৩ AVL Tree-এর চার ধরনের Rotation

AVL Tree-তে চার ধরনের Imbalance হতে পারে:

1. LL — Left Left
2. RR — Right Right
3. LR — Left Right
4. RL — Right Left

### A. LL Case — Right Rotation

যখন কোনো Node-এর Left Child-এর Left Subtree-তে নতুন Value Insert হয় এবং Tree Unbalanced হয়।

Before:

```mermaid
flowchart TD
    A((30)) --> B((20))
    B --> C((10))
```

Solution: Right Rotation।

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### B. RR Case — Left Rotation

যখন কোনো Node-এর Right Child-এর Right Subtree-তে নতুন Value Insert হয়।

Before:

```mermaid
flowchart TD
    A((10)) --> B((20))
    B --> C((30))
```

Solution: Left Rotation।

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### C. LR Case — Left Rotation + Right Rotation

যখন কোনো Node-এর Left Child-এর Right Subtree-তে নতুন Value Insert হয়।

Before:

```mermaid
flowchart TD
    A((30)) --> B((10))
    B --> C((20))
```

Solution:

1. প্রথমে Left Child-এর উপর Left Rotation।
2. এরপর Unbalanced Node-এর উপর Right Rotation।

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

### D. RL Case — Right Rotation + Left Rotation

যখন কোনো Node-এর Right Child-এর Left Subtree-তে নতুন Value Insert হয়।

Before:

```mermaid
flowchart TD
    A((10)) --> B((30))
    B --> C((20))
```

Solution:

1. প্রথমে Right Child-এর উপর Right Rotation।
2. এরপর Unbalanced Node-এর উপর Left Rotation।

After:

```mermaid
flowchart TD
    A((20)) --> B((10))
    A --> C((30))
```

## ৯.৪ কোন Case-এ কোন Rotation হবে?

| Case | কোথায় Insertion হয়েছে | Rotation |
|---|---|---|
| LL | Left Child-এর Left Subtree | Right Rotation |
| RR | Right Child-এর Right Subtree | Left Rotation |
| LR | Left Child-এর Right Subtree | Left তারপর Right |
| RL | Right Child-এর Left Subtree | Right তারপর Left |

সহজে মনে রাখার উপায়:

```text
LL → Right
RR → Left
LR → Left + Right
RL → Right + Left
```

## ৯.৫ AVL Tree-এর C++ Implementation

উপরের English section-এ সম্পূর্ণ AVL Insertion Code দেওয়া হয়েছে। একই Code ব্যবহার করে LL, RR, LR এবং RL Rotation অনুশীলন করবে।

বিশেষভাবে বুঝবে:

- `getHeight()` কীভাবে Height বের করে।
- `getBalance()` কীভাবে Balance Factor বের করে।
- `leftRotate()` কীভাবে Left Rotation করে।
- `rightRotate()` কীভাবে Right Rotation করে।
- `insert()` কীভাবে BST Insertion-এর পরে Balance ঠিক করে।

## ৯.৬ AVL Tree-এর Complexity

| Operation | Time Complexity |
|---|---|
| Search | O(log N) |
| Insertion | O(log N) |
| Deletion | O(log N) |
| Rotation | O(1) |

**মনে রাখবে:** AVL Tree হলো BST-এর উন্নত সংস্করণ, যা নিজে থেকে Balance বজায় রাখে।

---

# ১০. সব Tree-এর মধ্যে পার্থক্য

| Tree Type | Main Rule | বিশেষ বৈশিষ্ট্য |
|---|---|---|
| Binary Tree | সর্বোচ্চ ২টি Child | Ordering Rule নেই |
| Full Binary Tree | ০ অথবা ২টি Child | কোনো Node-এর একটি Child নেই |
| Perfect Binary Tree | সব Level সম্পূর্ণ Filled | সব Leaf একই Level-এ |
| Complete Binary Tree | শেষ Level Left থেকে Right Filled | Binary Heap-এ ব্যবহার হয় |
| Balanced Binary Tree | Height Difference সর্বোচ্চ ১ | Height ছোট রাখে |
| Binary Search Tree | Left < Root < Right | Inorder Sorted Output দেয় |
| AVL Tree | BST + Balance Factor | Self-Balancing BST |

# ১১. Interview-এর জন্য গুরুত্বপূর্ণ প্রশ্ন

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
12. Balanced Binary Tree কী?
13. Binary Search Tree কী?
14. BST-এর Inorder Traversal Sorted Output দেয় কেন?
15. BST Skewed হয়ে গেলে কী সমস্যা হয়?
16. AVL Tree কী?
17. Balance Factor কী?
18. LL, RR, LR এবং RL Rotation কী?
19. AVL Tree-তে Rotation প্রয়োজন কেন?
20. BST এবং AVL-এর Time Complexity কত?

# ১২. Practice Problems

নিচের Order অনুযায়ী Practice করবে:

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

# ১৩. Recommended Learning Order

```text
1. Tree Data Structure
       ↓
2. Tree Terminology
       ↓
3. Tree Traversal
       ↓
4. Binary Tree
       ↓
5. Full Binary Tree
       ↓
6. Perfect Binary Tree
       ↓
7. Complete Binary Tree
       ↓
8. Balanced Binary Tree
       ↓
9. Binary Search Tree
       ↓
10. AVL Tree
```