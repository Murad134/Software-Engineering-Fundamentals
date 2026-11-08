# Binary Tree

## What is a Binary Tree?

A **Binary Tree** is a tree data structure in which each node can have **at most two children**.

These two children are called:

- **Left Child**
- **Right Child**

### Basic Structure

```text
          1
        /   \
       2     3
      / \
     4   5
```

Here:

- `1` is the root.
- `2` is the left child of `1`.
- `3` is the right child of `1`.
- `4` and `5` are children of `2`.

---

## Binary Tree Node Structure

Each binary tree node contains three main parts:

```text
+---------+-------------+--------------+
|  Data   | Left Child  | Right Child  |
+---------+-------------+--------------+
```

In C/C++, we can represent a binary tree node using a structure:

```cpp
struct Node {
    int data;
    Node* left;
    Node* right;
};
```

### Meaning

```text
data  → Stores the value
left  → Address of the left child
right → Address of the right child
```

---

# Types of Binary Tree

The commonly discussed types of binary trees are:

1. Full Binary Tree
2. Perfect Binary Tree
3. Complete Binary Tree
4. Degenerate / Pathological Tree
5. Skewed Binary Tree
6. Balanced Binary Tree

---

## 1. Full Binary Tree

A **Full Binary Tree** is a binary tree where every node has either:

- **0 children**, or
- **2 children**

A node cannot have exactly one child.

### Example

```text
          1
        /   \
       2     3
      / \
     4   5
```

Here:

```text
Node 1 → 2 children
Node 2 → 2 children
Node 3 → 0 children
Node 4 → 0 children
Node 5 → 0 children
```

Therefore, this is a **Full Binary Tree**.

### Key Point

> Every node has either **0 or 2 children**.

---

## 2. Perfect Binary Tree

A **Perfect Binary Tree** is a binary tree where:

1. Every internal node has exactly **2 children**.
2. All leaf nodes are at the **same level**.

### Example

```text
          1
        /   \
       2     3
      / \   / \
     4   5 6   7
```

All leaf nodes (`4, 5, 6, 7`) are at the same level.

### Key Point

> **All internal nodes have 2 children + all leaves are at the same level.**

---

## 3. Complete Binary Tree

A **Complete Binary Tree** is a binary tree where:

1. Every level is completely filled **except possibly the last level**.
2. The nodes in the last level are filled **from left to right**.

### Example

```text
          1
        /   \
       2     3
      / \   /
     4   5 6
```

The last level is filled from left to right.

### Important

A complete binary tree **does not necessarily have to be a full binary tree**.

For example:

```text
          1
        /   \
       2     3
      / 
     4
```

This is complete, but node `2` has only one child, so it is **not full**.

### Key Point

> **Complete = Last level fills from left to right.**

---

## 4. Degenerate / Pathological Tree

A **Degenerate Tree** is a tree where every parent node has only **one child**.

### Example

```text
1
 \
  2
   \
    3
     \
      4
```

Each node has only one child.

It behaves similarly to a **linked list**.

### Key Point

> Each parent has only **one child**.

---

## 5. Skewed Binary Tree

A **Skewed Binary Tree** is a special type of degenerate tree where all nodes are dominated by **one side**.

There are two types:

### Left-Skewed Tree

```text
      1
     /
    2
   /
  3
 /
4
```

All nodes extend toward the **left**.

### Right-Skewed Tree

```text
1
 \
  2
   \
    3
     \
      4
```

All nodes extend toward the **right**.

### Key Point

> **Left-skewed → only left side**

> **Right-skewed → only right side**

---

## 6. Balanced Binary Tree

A **Balanced Binary Tree** is a binary tree where the height difference between the left and right subtrees of a node is controlled.

For a height-balanced binary tree:

```text
| Height(left subtree) - Height(right subtree) | ≤ 1
```

### Example

```text
          1
        /   \
       2     3
      / \   /
     4   5 6
```

The left and right subtree heights are close to each other.

### Key Point

> The height difference between the left and right subtrees is at most **1**.

---

# Full vs Perfect vs Complete

These three are commonly confused.

| Type | Main Condition |
|---|---|
| **Full** | Every node has 0 or 2 children |
| **Perfect** | All internal nodes have 2 children and all leaves are at the same level |
| **Complete** | Last level is filled from left to right |

### Easy Memory Trick

```text
Full     → 0 or 2 children
Perfect  → Completely filled
Complete → Left to right filling
```

---

# Binary Tree Representation

A binary tree node can be represented using a structure containing:

- Data
- Pointer to the left child
- Pointer to the right child

### C++

```cpp
struct Node {
    int data;
    Node* left;
    Node* right;
};
```

### Creating a Node

```cpp
Node* newNode(int value) {
    Node* node = new Node();

    node->data = value;
    node->left = nullptr;
    node->right = nullptr;

    return node;
}
```

### Example Tree

```cpp
Node* root = newNode(1);

root->left = newNode(2);
root->right = newNode(3);

root->left->left = newNode(4);
root->left->right = newNode(5);
```

This creates:

```text
          1
        /   \
       2     3
      / \
     4   5
```

---

# Quick Revision

```text
Binary Tree
    ↓
At most 2 children
    ↓
Left Child + Right Child
```

### Types

```text
1. Full
   → 0 or 2 children

2. Perfect
   → 2 children + all leaves same level

3. Complete
   → Last level filled left → right

4. Degenerate
   → One child per node

5. Skewed
   → Degenerate tree leaning to one side

6. Balanced
   → Left/right subtree heights differ by at most 1
```

---

# বাংলা ব্যাখ্যা

## Binary Tree কী?

**Binary Tree** হলো এমন একটি tree যেখানে প্রতিটি node-এর সর্বোচ্চ **2টি child** থাকতে পারে।

এই দুইটি child হলো:

- **Left Child**
- **Right Child**

```text
          1
        /   \
       2     3
      / \
     4   5
```

এখানে `1` হলো root এবং এর দুইটি child হলো `2` ও `3`।

---

# Binary Tree Node

একটি binary tree node-এর মূলত তিনটি অংশ থাকে:

```text
+---------+-------------+--------------+
|  Data   | Left Child  | Right Child  |
+---------+-------------+--------------+
```

অর্থাৎ:

```text
data  → value রাখে
left  → left child-এর address রাখে
right → right child-এর address রাখে
```

C++:

```cpp
struct Node {
    int data;
    Node* left;
    Node* right;
};
```

---

# Binary Tree-এর Types

## 1. Full Binary Tree

যে binary tree-তে প্রতিটি node-এর হয়:

- `0`টি child, অথবা
- `2`টি child

থাকে, তাকে **Full Binary Tree** বলে।

```text
          1
        /   \
       2     3
      / \
     4   5
```

এখানে কোনো node-এর শুধু 1টি child নেই।

### মনে রাখুন

> **Full → 0 অথবা 2 children**

---

## 2. Perfect Binary Tree

যে binary tree-তে:

1. প্রতিটি internal node-এর ঠিক `2`টি child থাকে।
2. সব leaf node একই level-এ থাকে।

তাকে **Perfect Binary Tree** বলে।

```text
          1
        /   \
       2     3
      / \   / \
     4   5 6   7
```

### মনে রাখুন

> **Perfect → সব internal node-এর 2 child + সব leaf একই level-এ**

---

## 3. Complete Binary Tree

যে binary tree-তে:

1. শেষ level ছাড়া আগের সব level completely filled থাকে।
2. শেষ level-এর nodeগুলো **left থেকে right** fill হয়।

তাকে **Complete Binary Tree** বলে।

```text
          1
        /   \
       2     3
      / \   /
     4   5 6
```

এখানে শেষ level-এ `4, 5, 6` left থেকে right fill হয়েছে।

### মনে রাখুন

> **Complete → Last level left → right**

---

## 4. Degenerate / Pathological Tree

যে tree-তে প্রতিটি parent node-এর শুধুমাত্র **একটি child** থাকে, তাকে **Degenerate Tree** বলে।

```text
1
 \
  2
   \
    3
     \
      4
```

এটি দেখতে অনেকটা linked list-এর মতো।

### মনে রাখুন

> **Degenerate → প্রতি node-এর 1 child**

---

## 5. Skewed Binary Tree

যে degenerate tree-এর nodeগুলো মূলত একটি side-এ থাকে, তাকে **Skewed Binary Tree** বলে।

দুই ধরনের:

### Left-Skewed

```text
      1
     /
    2
   /
  3
 /
4
```

### Right-Skewed

```text
1
 \
  2
   \
    3
     \
      4
```

### মনে রাখুন

> **Left-Skewed → সব left side**

> **Right-Skewed → সব right side**

---

## 6. Balanced Binary Tree

যে binary tree-তে প্রতিটি node-এর left ও right subtree-এর height-এর difference সর্বোচ্চ `1`, তাকে **Balanced Binary Tree** বলা হয়।

```text
| Height(left) - Height(right) | ≤ 1
```

### মনে রাখুন

> **Balanced → Left ও Right subtree-এর height প্রায় সমান।**

---

# সবচেয়ে গুরুত্বপূর্ণ Comparison

| Type | সহজে মনে রাখার নিয়ম |
|---|---|
| **Full** | `0 বা 2` children |
| **Perfect** | সব internal node-এর `2` children + leaves একই level |
| **Complete** | Last level `left → right` fill |
| **Degenerate** | প্রতি node-এর `1` child |
| **Skewed** | এক side-এ dominated |
| **Balanced** | Height difference `≤ 1` |
