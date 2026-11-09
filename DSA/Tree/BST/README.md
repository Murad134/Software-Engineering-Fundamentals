# Binary Search Tree (BST)

## What is a Binary Search Tree?

A Binary Search Tree (BST-preorder(l-Root-R)) is a type of binary tree data structure in which each node contains a unique key and satisfies a specific ordering property:

- All nodes in the left subtree of a node contain values strictly less than the node’s value.
- All nodes in the right subtree of a node contain values strictly greater than the node’s value.

A BST follows a specific ordering rule:

```text
All values in Left Subtree
        <
      Root
        <
All values in Right Subtree
```

### Example

```text
          8
        /   \
       3     10
      / \      \
     1   6      14
        / \    /
       4   7  13
```

For every node:

- Values in the **left subtree** are smaller.
- Values in the **right subtree** are larger.
- Both left and right subtrees must also be BSTs.

---

# BST Properties

For every node:

```text
Left Subtree < Node < Right Subtree
```

For example:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

For node `8`:

```text
Left  → 3, 1, 6, 4, 7
Right → 10
```

So:

```text
All Left values  < 8
All Right values > 8
```

For node `3`:

```text
Left  → 1
Right → 6, 4, 7
```

Again:

```text
1 < 3
6, 4, 7 > 3
```

This rule must be true **recursively for every node**.

---

# BST vs Binary Tree

A **Binary Tree** only requires that each node has at most two children.

A **BST** has an additional ordering rule.

| Binary Tree | Binary Search Tree |
|---|---|
| At most 2 children | At most 2 children |
| No ordering requirement | Left < Root < Right |
| Searching may require checking many nodes | Searching can eliminate half of the search space in a balanced BST |
| Not necessarily sorted | Inorder traversal gives sorted order |

### Example of a Binary Tree but NOT a BST

```text
          8
        /   \
       3     10
            /
           5
```

This is **not a BST** because `5` is in the right subtree of `8`, but:

```text
5 < 8
```

The BST rule is violated.

---

# BST Operations

The three fundamental BST operations are:

1. **Search**
2. **Insert**
3. **Delete**

---

# 1. Search Operation

## Idea

To search for a value, compare it with the current node.

```text
If target == node
    → Found

If target < node
    → Go to Left Subtree

If target > node
    → Go to Right Subtree
```

The important idea is:

> **At every step, eliminate one entire subtree.**

---

## Search Algorithm

```text
SEARCH(root, target)

1. If root is NULL:
      return NOT FOUND

2. If target == root:
      return FOUND

3. If target < root:
      search in the LEFT subtree

4. If target > root:
      search in the RIGHT subtree
```

---

## Search Example

Consider:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

Suppose we want to search for:

```text
Target = 4
```

### Step 1

Compare `4` with `8`.

```text
4 < 8
```

So go **left**.

```text
          8
        /
       3
```

### Step 2

Compare `4` with `3`.

```text
4 > 3
```

So go **right**.

```text
       3
        \
         6
```

### Step 3

Compare `4` with `6`.

```text
4 < 6
```

So go **left**.

```text
       6
      /
     4
```

### Step 4

```text
4 == 4
```

Therefore:

```text
4 → FOUND
```

### Search Path

```text
8 → 3 → 6 → 4
```

---

# Searching for a Value That Does Not Exist

Suppose we search for:

```text
Target = 5
```

Using the same tree:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

Search path:

```text
8 → 3 → 6 → 4 → NULL
```

Because `5` is not found:

```text
5 → NOT FOUND
```

---

# 2. Insert Operation

## Idea

Insertion follows the same comparison process as searching.

For every value:

```text
If value < current node
    → Go Left

If value > current node
    → Go Right

When NULL is reached
    → Insert the new node there
```

---

## Insert Algorithm

```text
INSERT(root, value)

1. If root is NULL:
      create a new node
      return the new node

2. If value < root:
      insert into the LEFT subtree

3. If value > root:
      insert into the RIGHT subtree

4. Return the current root
```

---

## Insert Example

Consider:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

Insert:

```text
5
```

### Step 1

Compare with `8`:

```text
5 < 8
```

Go left.

### Step 2

Compare with `3`:

```text
5 > 3
```

Go right.

### Step 3

Compare with `6`:

```text
5 < 6
```

Go left.

### Step 4

Compare with `4`:

```text
5 > 4
```

Go right.

The right position of `4` is empty.

So insert `5` there.

### Final Tree

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
        \
         5
```

### Insert Path

```text
8 → 3 → 6 → 4 → NULL
```

---

# 3. Delete Operation

Deletion is more complicated because removing a node can affect the BST structure.

There are **three cases**.

```text
Case 1 → Node has 0 children
Case 2 → Node has 1 child
Case 3 → Node has 2 children
```

---

# Case 1: Delete a Leaf Node

A **leaf node** has no children.

Example:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

Suppose we delete:

```text
7
```

`7` has no children.

So simply remove it.

### Before

```text
       6
      / \
     4   7
```

### After

```text
       6
      /
     4
```

### Algorithm

```text
If node has 0 children:

    Remove the node
```

---

# Case 2: Delete a Node with One Child

Suppose:

```text
          8
        /   \
       3     10
        \
         6
        /
       4
```

We want to delete:

```text
6
```

Node `6` has one child:

```text
Left child = 4
```

So connect the parent of `6` directly to `4`.

### Before

```text
      3
       \
        6
       /
      4
```

### After

```text
      3
       \
        4
```

### Algorithm

```text
If node has exactly one child:

    Replace the node with its child
    Remove the original node
```

---

# Case 3: Delete a Node with Two Children

This is the most important deletion case.

Suppose:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

We want to delete:

```text
3
```

Node `3` has two children:

```text
Left  → 1
Right → 6
```

We cannot simply remove `3`.

Instead, find its **Inorder Successor**.

---

## What is Inorder Successor?

The **Inorder Successor** of a node is the **smallest value in its right subtree**.

For node `3`:

```text
Right Subtree of 3:

      6
     / \
    4   7
```

The smallest value is:

```text
4
```

Therefore:

```text
Inorder Successor of 3 = 4
```

---

## Deletion Steps

### Step 1

Find the inorder successor:

```text
3 → Successor = 4
```

### Step 2

Replace the value `3` with `4`.

```text
          8
        /   \
       4     10
      / \
     1   6
        / \
       4   7
```

Now there are two `4`s temporarily.

### Step 3

Delete the original inorder successor `4`.

Final tree:

```text
          8
        /   \
       4     10
      / \
     1   6
          \
           7
```

### Algorithm

```text
If node has 2 children:

    1. Find the inorder successor
    2. Replace the node's value with the successor's value
    3. Delete the original successor node
```

---

# BST Deletion Summary

```text
             Delete Node
                  |
        +---------+---------+
        |         |         |
       0 child   1 child   2 children
        |         |         |
      Remove    Replace   Find Inorder
      directly  with child Successor
                              |
                         Replace value
                              |
                         Delete successor
```

---

# Inorder Successor

For a node with two children:

```text
Inorder Successor
        ↓
Smallest value in Right Subtree
```

Example:

```text
       3
        \
         6
        / \
       4   7
```

The inorder successor of `3` is:

```text
4
```

because `4` is the smallest value in `3`'s right subtree.

---

# BST Traversal

One important property of a BST is:

> **Inorder traversal of a BST produces values in sorted ascending order.**

Example:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

Inorder:

```text
1 → 3 → 4 → 6 → 7 → 8 → 10
```

Therefore:

```text
BST + Inorder Traversal
        ↓
Sorted Order
```

---

# Time Complexity

The time complexity depends on the **height of the BST**.

For a balanced BST:

```text
Search  → O(log n)
Insert  → O(log n)
Delete  → O(log n)
```

For a highly skewed BST:

```text
Search  → O(n)
Insert  → O(n)
Delete  → O(n)
```

### Why?

A balanced BST reduces the search space approximately by half at every step.

A skewed BST can behave like a linked list:

```text
1
 \
  2
   \
    3
     \
      4
       \
        5
```

In this case, we may need to visit almost every node.

---

# Quick Revision

## BST Rule

```text
Left < Root < Right
```

## Search

```text
Target < Node → Go Left
Target > Node → Go Right
Target = Node → Found
```

## Insert

```text
Compare
   ↓
Go Left / Right
   ↓
Reach NULL
   ↓
Insert
```

## Delete

```text
0 Children → Remove

1 Child → Replace with Child

2 Children → Inorder Successor
             ↓
        Replace Value
             ↓
        Delete Successor
```

## Important Point

```text
Inorder Traversal of BST
          ↓
   Sorted Ascending Order
```

---

# বাংলা ব্যাখ্যা

## Binary Search Tree (BST) কী?

**Binary Search Tree (BST)** হলো এমন একটি Binary Tree যেখানে node-গুলোর value একটি নির্দিষ্ট ordering rule মেনে সাজানো থাকে।

মূল rule:

```text
Left Subtree < Root < Right Subtree
```

অর্থাৎ:

- Left subtree-এর সব value ছোট।
- Right subtree-এর সব value বড়।
- Left এবং Right subtree নিজেরাও BST হতে হবে।

### Example

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

---

# BST-এর মূল নিয়ম

প্রতিটি node-এর জন্য:

```text
Left < Node < Right
```

যেমন `8`:

```text
Left  → 3, 1, 6, 4, 7
Right → 10
```

তাই:

```text
সব Left value < 8
সব Right value > 8
```

আবার `3`:

```text
Left  → 1
Right → 6, 4, 7
```

এখানেও:

```text
1 < 3
6, 4, 7 > 3
```

---

# BST Search

কোনো value খুঁজতে current node-এর সাথে target compare করতে হয়।

```text
Target == Node
    ↓
Found

Target < Node
    ↓
Left-এ যাও

Target > Node
    ↓
Right-এ যাও
```

### Search Algorithm

```text
SEARCH(root, target)

1. root NULL হলে:
      NOT FOUND

2. target == root হলে:
      FOUND

3. target < root হলে:
      LEFT subtree-তে search করো

4. target > root হলে:
      RIGHT subtree-তে search করো
```

### Example: Search `4`

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

Path:

```text
4 < 8  → Left
4 > 3  → Right
4 < 6  → Left
4 = 4  → Found
```

তাই:

```text
8 → 3 → 6 → 4
```

---

# BST Insert

নতুন value insert করার সময়ও একই comparison ব্যবহার করি।

```text
Value < Node
    ↓
Left

Value > Node
    ↓
Right

NULL পাওয়া গেলে
    ↓
সেখানে Insert
```

### Insert Algorithm

```text
INSERT(root, value)

1. root NULL হলে:
      নতুন node তৈরি করো

2. value < root হলে:
      Left subtree-তে যাও

3. value > root হলে:
      Right subtree-তে যাও

4. Current root return করো
```

### Example: Insert `5`

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

Comparison:

```text
5 < 8 → Left
5 > 3 → Right
5 < 6 → Left
5 > 4 → Right
```

তাই `5` বসবে `4`-এর right side-এ।

Final:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
        \
         5
```

---

# BST Delete

BST-তে node delete করার সময় **৩টি case** মনে রাখতে হবে।

```text
Case 1 → 0 child
Case 2 → 1 child
Case 3 → 2 children
```

---

## Case 1: Leaf Node Delete

যদি node-এর কোনো child না থাকে:

```text
      6
     / \
    4   7
```

`7` delete করতে হলে সরাসরি remove করব।

### Rule

```text
0 child
   ↓
Directly Remove
```

---

## Case 2: One Child

যদি node-এর একটি child থাকে:

```text
      3
       \
        6
       /
      4
```

এখানে `6`-এর একটি child আছে:

```text
Child = 4
```

তাই `6`-কে remove করে `3`-এর সাথে `4` connect করব।

```text
      3
       \
        4
```

### Rule

```text
1 child
   ↓
Node-এর জায়গায় তার child বসবে
```

---

# Case 3: Two Children

যদি node-এর দুইটি child থাকে:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

এখানে `3`-কে delete করতে চাই।

`3`-এর দুইটি child আছে:

```text
Left  → 1
Right → 6
```

তাই **Inorder Successor** ব্যবহার করব।

### Inorder Successor কী?

কোনো node-এর **right subtree-এর সবচেয়ে ছোট value** হলো তার inorder successor।

`3`-এর right subtree:

```text
      6
     / \
    4   7
```

সবচেয়ে ছোট value:

```text
4
```

তাই:

```text
Inorder Successor of 3 = 4
```

### Steps

```text
1. Successor বের করো → 4

2. 3-এর জায়গায় 4 বসাও

3. Original 4 node delete করো
```

Final:

```text
          8
        /   \
       4     10
      / \
     1   6
          \
           7
```

---

# BST Delete Shortcut

```text
0 Child
   ↓
Remove

1 Child
   ↓
Replace with Child

2 Children
   ↓
Find Inorder Successor
   ↓
Replace Value
   ↓
Delete Successor
```

---

# BST Inorder Traversal

BST-এর একটি খুব গুরুত্বপূর্ণ property:

> **BST-এর Inorder Traversal করলে values ascending sorted order-এ পাওয়া যায়।**

Example:

```text
          8
        /   \
       3     10
      / \
     1   6
        / \
       4   7
```

Inorder:

```text
1 → 3 → 4 → 6 → 7 → 8 → 10
```

অর্থাৎ:

```text
BST
 ↓
Inorder Traversal
 ↓
Sorted Order
```

---

# Time Complexity

Balanced BST হলে:

```text
Search  → O(log n)
Insert  → O(log n)
Delete  → O(log n)
```

কিন্তু BST যদি skewed হয়ে যায়:

```text
Search  → O(n)
Insert  → O(n)
Delete  → O(n)
```

কারণ skewed BST দেখতে linked list-এর মতো হয়ে যায়:

```text
1
 \
  2
   \
    3
     \
      4
       \
        5
```

---

# Interview Quick Revision

```text
BST Rule
→ Left < Root < Right

Search
→ Smaller → Left
→ Larger  → Right
→ Equal   → Found

Insert
→ Compare
→ Go Left/Right
→ NULL এ পৌঁছালে Insert

Delete
→ 0 Child → Remove
→ 1 Child → Replace with Child
→ 2 Children → Inorder Successor

Inorder Traversal
→ Sorted Ascending Order

Balanced BST
→ O(log n)

Skewed BST
→ O(n)
```