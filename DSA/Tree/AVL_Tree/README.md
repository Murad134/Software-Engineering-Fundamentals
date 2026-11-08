# AVL Tree

## 1. What is an AVL Tree?

An **AVL Tree** is a **self-balancing Binary Search Tree (BST)**.

That means an AVL Tree follows all the rules of a BST, but it also continuously checks whether the tree has become **too left-heavy or too right-heavy**.

If the tree becomes unbalanced, AVL Tree uses **rotations** to balance it again.

### Main Idea

```text
BST
 ↓
Keep the tree balanced
 ↓
Use Balance Factor
 ↓
If unbalanced
 ↓
Perform Rotation
```

So, the easiest way to understand AVL Tree is:

> **AVL = BST + Automatic Balancing**

---

# 2. Why Do We Need AVL Tree?

First, remember the problem with a normal BST.

Suppose we insert:

```text
10, 20, 30, 40, 50
```

A normal BST can become:

```text
10
  \
   20
     \
      30
        \
         40
           \
            50
```

This tree is highly skewed.

Instead of behaving like a tree, it almost behaves like a **Linked List**.

So searching may require checking many nodes:

```text
Search → O(n)
```

---

## AVL's Solution

AVL tries to keep the tree balanced:

```text
          30
        /    \
      20      40
     /          \
   10            50
```

Now the height is much smaller.

Therefore:

```text
Search → O(log n)
Insert → O(log n)
Delete → O(log n)
```

### Important Idea

> **AVL Tree does not allow the tree to become arbitrarily skewed.**

---

# 3. What Does "Balanced" Mean?

This is the most important concept in AVL Tree.

Consider:

```text
        30
       /  \
     20    40
```

The left and right sides have similar heights.

So the tree is balanced.

But:

```text
        30
       /
     20
    /
   10
```

The left side is much taller than the right side.

So the tree is **unbalanced**.

AVL uses something called the **Balance Factor** to measure this difference.

---

# 4. Balance Factor

For every node:

```text
Balance Factor
=
Height(Left Subtree) - Height(Right Subtree)
```

### Example

```text
        30
       /  \
     20    40
```

Suppose:

```text
Height(Left)  = 1
Height(Right) = 1
```

Then:

```text
BF = 1 - 1
   = 0
```

So node `30` is balanced.

---

## Balance Factor Meaning

```text
BF =  0
→ Left and Right have equal height

BF = +1
→ Left is 1 level taller

BF = -1
→ Right is 1 level taller
```

All three are valid in AVL:

```text
-1, 0, +1
```

But:

```text
BF = +2
```

means the node is too **left-heavy**.

And:

```text
BF = -2
```

means the node is too **right-heavy**.

Therefore:

```text
Valid:
-1, 0, +1

Invalid:
+2, -2, +3, -3, ...
```

---

# 5. The Main Question After Every Insert/Delete

Whenever we insert or delete something, ask:

```text
"Did this operation make any node unbalanced?"
```

To answer:

```text
1. Calculate height
2. Calculate Balance Factor
3. Find the unbalanced node
4. Identify the direction of imbalance
5. Perform the correct rotation
```

This is the core idea behind AVL Tree.

---

# 6. What is Rotation?

A **rotation** is a restructuring operation that changes the shape of a subtree while preserving the BST ordering.

For example:

Before:

```text
      30
     /
    20
   /
  10
```

After right rotation:

```text
      20
     /  \
    10   30
```

Notice:

- The values are still in BST order.
- The tree became shorter/balanced.

So:

> **Rotation changes the structure, not the BST ordering.**

---

# 7. Why Are There Four Rotation Cases?

There are only two basic rotation directions:

```text
Left Rotation
Right Rotation
```

But an imbalance can happen in four patterns:

```text
LL
RR
LR
RL
```

Think of these letters as describing **where the newly inserted node went**.

For example:

```text
LL
```

means:

```text
Left subtree
    ↓
Left subtree
```

Similarly:

```text
LR
```

means:

```text
Left subtree
    ↓
Right subtree
```

This way of thinking makes the rotations much easier.

---

# 8. LL Case

## What does LL mean?

The new node was inserted:

```text
Left → Left
```

Example:

Insert:

```text
30
20
10
```

Tree becomes:

```text
        30
       /
      20
     /
    10
```

The problem is at `30`.

Its balance factor is:

```text
BF(30) = +2
```

So `30` is left-heavy.

And the heavy path is:

```text
30
 ↓ Left
20
 ↓ Left
10
```

Therefore:

```text
LL Case
```

### Solution

Perform:

```text
Right Rotation
```

Result:

```text
        20
       /  \
      10   30
```

### Remember

```text
LL → Right Rotation
```

---

# 9. RR Case

## What does RR mean?

The new node was inserted:

```text
Right → Right
```

Example:

Insert:

```text
10
20
30
```

Tree:

```text
10
  \
   20
     \
      30
```

The problem is at `10`.

Its balance factor becomes:

```text
BF(10) = -2
```

So `10` is right-heavy.

The heavy path is:

```text
10
 ↓ Right
20
 ↓ Right
30
```

Therefore:

```text
RR Case
```

### Solution

Perform:

```text
Left Rotation
```

Result:

```text
        20
       /  \
      10   30
```

### Remember

```text
RR → Left Rotation
```

---

# 10. LR Case

This is slightly more interesting.

## What does LR mean?

The new node was inserted:

```text
Left → Right
```

Example:

Insert:

```text
30
10
20
```

Tree:

```text
        30
       /
      10
        \
         20
```

Look at the path:

```text
30
 ↓ Left
10
 ↓ Right
20
```

Therefore:

```text
LR Case
```

A single rotation is not enough.

We need **two rotations**.

---

## Step 1: Left Rotation

First rotate the left child:

```text
        30
       /
      20
     /
    10
```

Now the problem has effectively become an LL case.

---

## Step 2: Right Rotation

Now rotate right:

```text
        20
       /  \
      10   30
```

Therefore:

```text
LR
→ Left Rotation
→ Right Rotation
```

### Remember

```text
LR → Left + Right
```

---

# 11. RL Case

## What does RL mean?

The new node was inserted:

```text
Right → Left
```

Example:

Insert:

```text
10
30
20
```

Tree:

```text
10
  \
   30
   /
  20
```

Path:

```text
10
 ↓ Right
30
 ↓ Left
20
```

Therefore:

```text
RL Case
```

Again, we need two rotations.

---

## Step 1: Right Rotation

Rotate the right child:

```text
10
  \
   20
     \
      30
```

Now it becomes an RR case.

---

## Step 2: Left Rotation

Rotate left:

```text
        20
       /  \
      10   30
```

Therefore:

```text
RL
→ Right Rotation
→ Left Rotation
```

### Remember

```text
RL → Right + Left
```

---

# 12. The Most Important Rotation Table

| Case | Heavy Path | Rotation |
|---|---|---|
| **LL** | Left → Left | Right Rotation |
| **RR** | Right → Right | Left Rotation |
| **LR** | Left → Right | Left + Right |
| **RL** | Right → Left | Right + Left |

### Super Easy Shortcut

```text
LL → R
RR → L
LR → L → R
RL → R → L
```

---

# 13. How to Identify the Case?

This is more useful than memorizing the four names.

Suppose you find an unbalanced node.

Ask two questions:

### Question 1

Which side is heavy?

```text
BF > +1
→ Left Heavy

BF < -1
→ Right Heavy
```

### Question 2

Which side of that child is heavy?

Then:

```text
Left Heavy
   |
   +-- Left Heavy  → LL
   |
   +-- Right Heavy → LR
```

And:

```text
Right Heavy
   |
   +-- Right Heavy → RR
   |
   +-- Left Heavy  → RL
```

This is the easiest way to identify the rotation.

---

# 14. AVL Insertion — How to Think

AVL insertion is basically:

```text
Normal BST Insertion
        ↓
Update Height
        ↓
Calculate Balance Factor
        ↓
Is it balanced?
     /       \
   Yes       No
    |         |
  Done      Identify Case
                ↓
             Rotate
```

---

# 15. AVL Insertion Algorithm

```text
INSERT(value)

1. Insert the value using normal BST rules.

2. The new node becomes a leaf.

3. Move upward from the inserted node.

4. Update the height of each ancestor.

5. Calculate:

   BF = Height(Left) - Height(Right)

6. If:
   -1 ≤ BF ≤ +1

   → Node is balanced.

7. If BF > +1:
   → Node is Left Heavy.

   Check the path:

   Left → Left
      → LL
      → Right Rotation

   Left → Right
      → LR
      → Left Rotation
      → Right Rotation

8. If BF < -1:
   → Node is Right Heavy.

   Check the path:

   Right → Right
      → RR
      → Left Rotation

   Right → Left
      → RL
      → Right Rotation
      → Left Rotation
```

---

# 16. Complete Insertion Example

Insert:

```text
30, 20, 10
```

### Insert 30

```text
30
```

Balanced.

### Insert 20

```text
   30
  /
20
```

Balance factor of `30`:

```text
BF = +1
```

Still balanced.

### Insert 10

```text
     30
    /
   20
  /
 10
```

Now:

```text
BF(30) = +2
```

Unbalanced.

Path:

```text
30 → Left → 20 → Left → 10
```

So:

```text
LL Case
```

Apply:

```text
Right Rotation
```

Final:

```text
     20
    /  \
   10   30
```

---

# 17. AVL Deletion — How to Think

Deletion is slightly harder than insertion.

Why?

Because after deleting a node, **multiple ancestors may become unbalanced**.

The general idea is:

```text
Normal BST Deletion
        ↓
Update Height
        ↓
Calculate Balance Factor
        ↓
Check Imbalance
        ↓
Rotate if necessary
        ↓
Continue toward Root
```

---

# 18. AVL Deletion Cases

Just like BST deletion, there are three basic cases.

## Case 1: Leaf Node

No child:

```text
Remove it directly
```

---

## Case 2: One Child

One child:

```text
Replace the node with its child
```

---

## Case 3: Two Children

Two children:

```text
Find Inorder Successor
        ↓
Replace the node's value
        ↓
Delete the successor
```

After that:

```text
Update Height
      ↓
Calculate BF
      ↓
Rebalance
```

---

# 19. AVL Deletion Algorithm

```text
DELETE(value)

1. Find the node using BST rules.

2. Delete it using normal BST deletion:

   Case 1:
   No child
   → Remove directly

   Case 2:
   One child
   → Replace with child

   Case 3:
   Two children
   → Find inorder successor
   → Replace value
   → Delete successor

3. Move upward toward the root.

4. Update the height of every ancestor.

5. Calculate the balance factor.

6. If BF > +1:

   If Left Child BF >= 0:
       LL
       → Right Rotation

   Otherwise:
       LR
       → Left Rotation
       → Right Rotation

7. If BF < -1:

   If Right Child BF <= 0:
       RR
       → Left Rotation

   Otherwise:
       RL
       → Right Rotation
       → Left Rotation
```

---

# 20. Important Difference: Insertion vs Deletion

### Insertion

Usually, after fixing the first unbalanced ancestor, the height is restored and you can stop moving upward in the classic insertion algorithm.

### Deletion

Deletion can reduce subtree height, so **more than one ancestor may need rebalancing**.

Therefore:

```text
Insertion
→ Find imbalance
→ Rotate
→ Continue as required

Deletion
→ Delete
→ Recalculate upward
→ Rebalance every affected ancestor
```

This distinction is useful in interviews.

---

# 21. AVL vs Normal BST

Suppose we insert sorted values:

```text
10, 20, 30, 40, 50
```

### Normal BST

```text
10
  \
   20
     \
      30
        \
         40
           \
            50
```

Height becomes large.

### AVL Tree

AVL performs rotations:

```text
        30
       /  \
     20    40
    /        \
   10         50
```

So AVL keeps the height small.

---

# 22. Time Complexity

Because AVL Tree keeps itself balanced:

| Operation | Average | Worst Case |
|---|---:|---:|
| Search | `O(log n)` | `O(log n)` |
| Insert | `O(log n)` | `O(log n)` |
| Delete | `O(log n)` | `O(log n)` |
| Rotation | `O(1)` | `O(1)` |

The important reason is:

```text
AVL Tree Height = O(log n)
```

---

# 23. Important AVL Properties

```text
1. AVL is a Binary Search Tree.

2. Left subtree values are smaller.

3. Right subtree values are larger.

4. Every node has a Balance Factor.

5. Balance Factor must be:
   -1, 0, +1

6. If a node becomes unbalanced,
   rotations are performed.

7. AVL maintains O(log n) height.

8. Inorder traversal of AVL gives
   sorted ascending values.
```

---

# 24. AVL Tree Mental Model

When solving an AVL problem, think in this order:

```text
             AVL Tree
                ↓
        Is it a valid BST?
                ↓
        Insert / Delete
                ↓
       Update the height
                ↓
      Calculate Balance Factor
                ↓
       Is BF outside [-1, +1]?
             /         \
           No           Yes
           ↓             ↓
        Balanced     Find direction
                         ↓
                  LL / RR / LR / RL
                         ↓
                      Rotate
                         ↓
                      Balanced
```

---

# 25. Final Quick Revision

## AVL

```text
AVL = Self-Balancing BST
```

## Balance Factor

```text
BF = Height(Left) - Height(Right)
```

Valid:

```text
-1, 0, +1
```

Unbalanced:

```text
BF > +1 → Left Heavy
BF < -1 → Right Heavy
```

## Rotations

```text
LL → Right Rotation

RR → Left Rotation

LR → Left Rotation + Right Rotation

RL → Right Rotation + Left Rotation
```

## How to Think

```text
Insert/Delete
     ↓
Update Height
     ↓
Calculate BF
     ↓
Find Heavy Side
     ↓
Find Heavy Child Side
     ↓
Identify LL/RR/LR/RL
     ↓
Rotate
```

## One-Line Memory Trick

> **Same direction → Single rotation.**

```text
LL → Right
RR → Left
```

> **Different direction → Double rotation.**

```text
LR → Left + Right
RL → Right + Left
```

---

# বাংলা সংক্ষেপে

AVL Tree বুঝতে সবচেয়ে গুরুত্বপূর্ণ হলো **Balance Factor + Rotation**।

```text
AVL = BST + Self Balancing
```

প্রতিটি node-এর:

```text
BF = Left Height - Right Height
```

হতে হবে:

```text
-1, 0, +1
```

যদি:

```text
BF = +2
→ Left Heavy

BF = -2
→ Right Heavy
```

তখন rotation করতে হবে।

### Rotation মনে রাখার সবচেয়ে সহজ উপায়:

```text
LL → Right

RR → Left

LR → Left তারপর Right

RL → Right তারপর Left
```

অর্থাৎ **একই দিকে গেলে single rotation, direction change হলে double rotation**।

এটাই AVL Tree-এর মূল logic।