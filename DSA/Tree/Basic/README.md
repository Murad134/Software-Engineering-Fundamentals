# Tree Data Structure

A **Tree** is a **non-linear hierarchical data structure** consisting of **nodes connected by edges**.

Unlike arrays, linked lists, stacks, and queues, a tree represents data in a **hierarchical relationship**.

### Basic Tree

```text
          A          ← Root
        /   \
       B     C
      / \     \
     D   E     F
```

---

## Why Do We Need Trees?

Linear data structures store data sequentially, while trees store data hierarchically.

Trees are useful when we need to represent relationships such as:

- File and folder systems
- Organization structures
- HTML/XML DOM
- Database indexes
- Searching and sorting structures
- Routing and decision systems

Some tree structures can provide efficient **search, insertion, and deletion** operations.

---

# Tree Terminologies

## 1. Node

A **Node** is an element of a tree that stores data and may contain links to child nodes.

```text
      A
     / \
    B   C
```

Here, `A`, `B`, and `C` are nodes.

---

## 2. Edge

An **Edge** is the connection between two nodes.

```text
      A
      |
      B
```

The line between `A` and `B` is an edge.

---

## 3. Root

The **Root** is the topmost node of a tree.

```text
      A  ← Root
     / \
    B   C
```

Here, `A` is the root.

A tree has exactly **one root**.

---

## 4. Leaf Node

A **Leaf Node** is a node that has **no children**.

```text
      A
     / \
    B   C
```

`B` and `C` are leaf nodes.

---

## 5. Internal Node

An **Internal Node** is a node that has **at least one child**.

```text
      A
     / \
    B   C
```

`A` is an internal node because it has children.

---

## 6. Degree of a Node

The **degree of a node** is the number of its children.

```text
       A
     / | \
    B  C  D
```

Degree of `A` = `3`

---

## 7. Depth of a Node

The **depth** of a node is the number of edges from the **root to that node**.

```text
          A        depth = 0
         /
        B          depth = 1
       /
      C            depth = 2
```

So:

```text
Depth(A) = 0
Depth(B) = 1
Depth(C) = 2
```

---

## 8. Height of a Node

The **height** of a node is the number of edges on the **longest path from that node to a leaf**.

```text
      A
     /
    B
   /
  C
```

```text
Height(C) = 0
Height(B) = 1
Height(A) = 2
```

---

## 9. Height of a Tree

The **height of a tree** is the height of its root.

It is also equal to the **maximum depth of any node**.

```text
          A
         / \
        B   C
       /
      D
```

```text
Height of Tree = 2
```

---

## 10. Forest

A **Forest** is a collection of **disjoint trees**.

```text
Tree 1       Tree 2

   A            X
  / \          / \
 B   C        Y   Z
```

Together, these trees form a forest.

---

# Quick Revision

| Term | Meaning |
|---|---|
| **Node** | Element that stores data |
| **Edge** | Connection between two nodes |
| **Root** | Topmost node |
| **Leaf** | Node with no children |
| **Internal Node** | Node with at least one child |
| **Degree** | Number of children |
| **Depth** | Distance from root to node |
| **Height** | Longest distance from node to leaf |
| **Tree Height** | Height of the root |
| **Forest** | Collection of disjoint trees |

---

# Important Relationship

```text
Depth → Root → Node

Height → Node → Deepest Leaf
```

Remember:

> **Depth is measured from the Root down to a Node.**

> **Height is measured from a Node down to its Deepest Leaf.**

---

# বাংলা ব্যাখ্যা

## Tree কী?

**Tree হলো একটি non-linear hierarchical data structure**, যেখানে একাধিক **node** থাকে এবং node-গুলোর মধ্যে **edge** দিয়ে connection থাকে।

```text
          A          ← Root
        /   \
       B     C
      / \     \
     D   E     F
```

এখানে `A, B, C, D, E, F` হলো node এবং node-গুলোর connection হলো edge।

---

## কেন Tree ব্যবহার করি?

Array, Linked List, Stack, Queue-এর মতো linear data structure-এ data সাধারণত sequentialভাবে থাকে।

কিন্তু Tree-তে data **hierarchical relationship** আকারে থাকে।

Tree ব্যবহার হয়:

- File/Folder structure
- Organization hierarchy
- HTML DOM
- Database Index
- Searching
- Routing
- Decision making

---

# Tree Terminologies

### 1. Node

Tree-এর প্রতিটি data element-কে **Node** বলে।

```text
      A
     / \
    B   C
```

এখানে `A, B, C` হলো node।

---

### 2. Edge

দুইটি node-এর মধ্যে connection-কে **Edge** বলে।

```text
A
|
B
```

`A` এবং `B`-এর মাঝের connection হলো edge।

---

### 3. Root

Tree-এর সবচেয়ে উপরের node-কে **Root** বলে।

```text
      A ← Root
     / \
    B   C
```

একটি tree-তে সাধারণত **একটি root** থাকে।

---

### 4. Leaf Node

যে node-এর কোনো child নেই তাকে **Leaf Node** বলে।

```text
      A
     / \
    B   C
```

এখানে `B` এবং `C` হলো leaf node।

---

### 5. Internal Node

যে node-এর অন্তত একটি child আছে তাকে **Internal Node** বলে।

```text
      A
     / \
    B   C
```

এখানে `A` হলো internal node।

---

### 6. Degree of a Node

একটি node-এর **কতগুলো child আছে**, সেটাই সেই node-এর degree।

```text
       A
     / | \
    B  C  D
```

এখানে:

```text
Degree(A) = 3
```

---

### 7. Depth

Root থেকে কোনো node পর্যন্ত **কতগুলো edge**, সেটাই সেই node-এর depth।

```text
A       depth = 0
|
B       depth = 1
|
C       depth = 2
```

তাই:

```text
Depth(A) = 0
Depth(B) = 1
Depth(C) = 2
```

---

### 8. Height

কোনো node থেকে তার সবচেয়ে গভীর leaf পর্যন্ত **longest path-এর edge সংখ্যা** হলো সেই node-এর height।

```text
A
|
B
|
C
```

```text
Height(C) = 0
Height(B) = 1
Height(A) = 2
```

---

### 9. Height of Tree

পুরো tree-এর height হলো **root-এর height**।

অর্থাৎ root থেকে সবচেয়ে গভীর node পর্যন্ত maximum edge সংখ্যা।

```text
          A
         / \
        B   C
       /
      D
```

```text
Tree Height = 2
```

---

### 10. Forest

একাধিক **disjoint tree-এর collection**-কে Forest বলে।

```text
Tree 1       Tree 2

   A            X
  / \          / \
 B   C        Y   Z
```

এই দুইটি tree মিলে একটি **Forest** তৈরি করেছে।

---

# Quick Revision

```text
Node      → Data রাখে
Edge      → দুই Node-এর connection
Root      → সবচেয়ে উপরের Node
Leaf      → কোনো Child নেই
Internal  → অন্তত একটি Child আছে
Degree    → কতটি Child আছে
Depth     → Root থেকে Node পর্যন্ত distance
Height    → Node থেকে deepest Leaf পর্যন্ত distance
Forest    → একাধিক disjoint Tree
```

### সহজে মনে রাখার নিয়ম

```text
Depth  → Root থেকে নিচে
Height → Node থেকে নিচে
```

**Depth = Root → Node**

**Height = Node → Deepest Leaf**