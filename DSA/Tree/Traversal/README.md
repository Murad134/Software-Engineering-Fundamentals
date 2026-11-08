# Tree Traversal

## What is Tree Traversal?

**Tree traversal** refers to the process of **visiting or accessing each node of a tree exactly once in a specific order**.

There are three fundamental types of Depth-First Tree Traversal:

1. **Preorder Traversal**
2. **Inorder Traversal**
3. **Postorder Traversal**

---

## Example Tree

We will use the following tree to understand the traversals:

```text
          1
        /   \
      12     9
     /  \
    5    6
```

---

# 1. Preorder Traversal

### Order

```text
Root → Left → Right
```

### How to Think

First visit the **Root**, then traverse the **Left subtree**, and finally traverse the **Right subtree**.

For the given tree:

```text
          1
        /   \
      12     9
     /  \
    5    6
```

Step-by-step:

```text
1 → 12 → 5 → 6 → 9
```

### Answer

```text
1, 12, 5, 6, 9
```

### Easy Rule

> **Preorder = Root comes first**

---

# 2. Inorder Traversal

### Order

```text
Left → Root → Right
```

### How to Think

First visit the **Left subtree**, then the **Root**, and finally the **Right subtree**.

For the given tree:

```text
          1
        /   \
      12     9
     /  \
    5    6
```

Step-by-step:

```text
5 → 12 → 6 → 1 → 9
```

### Answer

```text
5, 12, 6, 1, 9
```

### Easy Rule

> **Inorder = Root comes in the middle**

---

# 3. Postorder Traversal

### Order

```text
Left → Right → Root
```

### How to Think

First visit the **Left subtree**, then the **Right subtree**, and finally the **Root**.

For the given tree:

```text
          1
        /   \
      12     9
     /  \
    5    6
```

Step-by-step:

```text
5 → 6 → 12 → 9 → 1
```

### Answer

```text
5, 6, 12, 9, 1
```

### Easy Rule

> **Postorder = Root comes last**

---

# Quick Comparison

| Traversal | Order | Result |
|---|---|---|
| **Preorder** | Root → Left → Right | `1, 12, 5, 6, 9` |
| **Inorder** | Left → Root → Right | `5, 12, 6, 1, 9` |
| **Postorder** | Left → Right → Root | `5, 6, 12, 9, 1` |

---

# Easy Way to Remember

```text
Preorder
Root → Left → Right

Inorder
Left → Root → Right

Postorder
Left → Right → Root
```

Think about the position of **Root**:

```text
Preorder  → Root FIRST
Inorder   → Root MIDDLE
Postorder → Root LAST
```

---

# বাংলা ব্যাখ্যা

## Tree Traversal কী?

**Tree Traversal** হলো এমন একটি process যেখানে একটি tree-এর প্রতিটি node-কে **ঠিক একবার করে নির্দিষ্ট order-এ visit/access করা হয়**।

Tree traversal-এর প্রধান তিনটি ধরন:

1. **Preorder**
2. **Inorder**
3. **Postorder**

আমরা নিচের tree ব্যবহার করব:

```text
          1
        /   \
      12     9
     /  \
    5    6
```

---

## 1. Preorder Traversal

### নিয়ম

```text
Root → Left → Right
```

অর্থাৎ:

1. প্রথমে Root visit করব
2. তারপর Left subtree
3. তারপর Right subtree

```text
1 → 12 → 5 → 6 → 9
```

### Answer

```text
1, 12, 5, 6, 9
```

### মনে রাখার উপায়

> **Preorder → Root আগে**

---

## 2. Inorder Traversal

### নিয়ম

```text
Left → Root → Right
```

অর্থাৎ:

1. প্রথমে Left subtree
2. তারপর Root
3. তারপর Right subtree

```text
5 → 12 → 6 → 1 → 9
```

### Answer

```text
5, 12, 6, 1, 9
```

### মনে রাখার উপায়

> **Inorder → Root মাঝখানে**

---

## 3. Postorder Traversal

### নিয়ম

```text
Left → Right → Root
```

অর্থাৎ:

1. প্রথমে Left subtree
2. তারপর Right subtree
3. সবশেষে Root

```text
5 → 6 → 12 → 9 → 1
```

### Answer

```text
5, 6, 12, 9, 1
```