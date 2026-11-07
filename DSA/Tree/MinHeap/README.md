# Min Heap Root Deletion and Heapify Down
Min Heap কী?
Min Heap হলো একটি Complete Binary Tree-based Data Structure, যেখানে সবচেয়ে ছোট Value সবসময় Root-এ থাকে।
## English

### 1. Understanding a Min Heap

Consider the following Min Heap:

```text
          2
        /   \
       4     5
      / \   /
     8   7  6
```

Here:

- Root = `2`
- Left Child = `4`
- Right Child = `5`

The main property of a **Min Heap** is:

> Every parent node must be smaller than or equal to its children.

So:

```text
2 <= 4
2 <= 5
4 <= 8
4 <= 7
5 <= 6
```

Therefore, this is a valid Min Heap.

---

## 2. What Happens When We Delete the Root?

Suppose we want to delete the root:

```text
2
```

We cannot simply remove the root and leave an empty position because the heap must remain a **Complete Binary Tree**.

### Step 1: Remove the Root

Remove:

```text
2
```

The last node of the heap is:

```text
6
```

### Step 2: Move the Last Node to the Root

Move `6` to the root:

```text
          6
        /   \
       4     5
      / \
     8   7
```

Now the **heap structure is valid**, but the **Min Heap property is violated**.

Why?

Because:

```text
6 > 4
6 > 5
```

So we need to restore the Min Heap property.

This process is called:

> **Heapify Down / Sift Down**

---

## 3. Heapify Down (Sift Down)

We now start from the root:

```text
          6
        /   \
       4     5
      / \
     8   7
```

### Step 1: Compare the Parent with Its Children

Current parent:

```text
6
```

Children:

```text
Left Child  = 4
Right Child = 5
```

Among the children:

```text
min(4, 5) = 4
```

Since:

```text
6 > 4
```

we swap `6` and `4`.

After the swap:

```text
          4
        /   \
       6     5
      / \
     8   7
```

---

### Step 2: Continue Heapify Down

Now `6` is at this position:

```text
          4
        /   \
       6     5
      / \
     8   7
```

Its children are:

```text
Left Child  = 8
Right Child = 7
```

The smaller child is:

```text
min(8, 7) = 7
```

Compare:

```text
6 <= 7
```

So no further swap is required.

The Min Heap property is restored:

```text
          4
        /   \
       6     5
      / \
     8   7
```

---

## 4. Important Point: Why Do We Compare with the Smaller Child?

This is an important rule in **Min Heapify Down**.

Suppose:

```text
          6
        /   \
       4     5
```

Both children are smaller than `6`.

We must swap with the **smaller child**:

```text
4
```

not with:

```text
5
```

Because the smallest value should move upward.

If we swapped `6` with `5`:

```text
          5
        /   \
       4     6
```

The heap would still violate the Min Heap property because:

```text
5 > 4
```

Therefore:

> In Min Heap, when both children are smaller than the parent, swap with the smaller child.

---

## 5. Complete Root Deletion Process

The complete process can be summarized as follows.

### Initial Heap

```text
          2
        /   \
       4     5
      / \   /
     8   7  6
```

### Step 1: Delete Root

```text
          X
        /   \
       4     5
      / \   /
     8   7  6
```

Root `2` is removed.

### Step 2: Move Last Node to Root

```text
          6
        /   \
       4     5
      / \
     8   7
```

Heap property is temporarily violated.

### Step 3: Compare `6` with Children

```text
        6
       / \
      4   5
```

Smaller child = `4`

Swap:

```text
          4
        /   \
       6     5
      / \
     8   7
```

### Step 4: Continue

Compare:

```text
6
```

with:

```text
8, 7
```

Since:

```text
6 <= 7
```

stop.

### Final Heap

```text
          4
        /   \
       6     5
      / \
     8   7
```

The Min Heap property is restored.

---

## 6. Process in One Table

| Step | Operation | Heap Root |
|---|---|---:|
| Initial | Original Min Heap | `2` |
| 1 | Delete Root `2` | — |
| 2 | Move Last Node `6` to Root | `6` |
| 3 | Compare `6` with `4` and `5` | `6` |
| 4 | Swap `6` ↔ `4` | `4` |
| 5 | Compare `6` with `8` and `7` | `4` |
| 6 | No more swap required | `4` |
| Final | Min Heap Property Restored | `4` |

---

## 7. How Does C++ STL Do This?

In C++, we commonly use:

```cpp
priority_queue<int, vector<int>, greater<int>> pq;
```

This creates a **Min Heap**.

When we write:

```cpp
pq.pop();
```

C++ STL internally performs the required heap operation.

Conceptually, the process is:

1. Remove the root/minimum element.
2. Move the last element into the root position.
3. Perform **Heapify Down / Sift Down**.
4. Restore the Min Heap property.

So you do **not** need to manually implement heapify when using `std::priority_queue`.

Example:

```cpp
priority_queue<int, vector<int>, greater<int>> pq;

pq.push(2);
pq.push(4);
pq.push(5);
pq.push(8);
pq.push(7);
pq.push(6);

cout << pq.top() << endl;  // 2

pq.pop();

cout << pq.top() << endl;  // 4
```

Here:

```cpp
pq.top()
```

returns the minimum element.

And:

```cpp
pq.pop();
```

removes that minimum element while maintaining the heap structure.

---

## 8. Time Complexity

For a binary heap:

### Delete Root

```text
O(log n)
```

Why?

After removing the root, the last element may move down through the height of the heap.

The height of a binary heap is:

```text
O(log n)
```

Therefore:

```text
Delete Min = O(log n)
```

### Get Minimum

```cpp
pq.top();
```

takes:

```text
O(1)
```

because the minimum element is always at the root.

### Insert

```cpp
pq.push(x);
```

takes:

```text
O(log n)
```

---

# বাংলা

## ১. প্রথমে একটি Min Heap দেখি

ধরো আমাদের একটি Min Heap আছে:

```text
          2
        /   \
       4     5
      / \   /
     8   7  6
```

এখানে:

- Root = `2`
- Left Child = `4`
- Right Child = `5`

Min Heap-এর মূল নিয়ম হলো:

> প্রতিটি Parent তার Children-এর চেয়ে ছোট বা সমান হবে।

অর্থাৎ:

```text
2 <= 4
2 <= 5
4 <= 8
4 <= 7
5 <= 6
```

তাই এটি একটি valid Min Heap।

---

## ২. Root Node Delete করলে কী হয়?

আমরা Root:

```text
2
```

delete করতে চাই।

কিন্তু শুধু `2` remove করে দিলে Heap-এর **Complete Binary Tree structure** নষ্ট হয়ে যাবে।

তাই সাধারণত:

1. Root remove করি।
2. একদম শেষের node-কে Root-এ নিয়ে আসি।
3. তারপর Heapify Down করি।

---

## ৩. Step 1 — Root Remove

প্রথমে:

```text
2
```

remove করব।

Heap-এর শেষ node হলো:

```text
6
```

---

## ৪. Step 2 — Last Node → Root

`6`-কে Root-এ নিয়ে আসি:

```text
          6
        /   \
       4     5
      / \
     8   7
```

এখন Heap-এর **structure ঠিক আছে**।

কিন্তু Min Heap property ঠিক নেই।

কারণ:

```text
6 > 4
6 > 5
```

অর্থাৎ Parent `6` তার Children-এর চেয়ে বড়।

তাই এখন আমাদের:

> **Heapify Down / Sift Down**

করতে হবে।

---

## ৫. Heapify Down

বর্তমান Heap:

```text
          6
        /   \
       4     5
      / \
     8   7
```

### Step 1: Parent এবং Children Compare

Parent:

```text
6
```

Children:

```text
Left Child  = 4
Right Child = 5
```

দুইটি Child-এর মধ্যে ছোট:

```text
min(4, 5) = 4
```

এখন:

```text
6 > 4
```

তাই `6` এবং `4` swap করব।

```text
          4
        /   \
       6     5
      / \
     8   7
```

---

## ৬. আবার Heapify Down

এখন `6` এই position-এ আছে:

```text
          4
        /   \
       6     5
      / \
     8   7
```

`6`-এর Children:

```text
Left Child  = 8
Right Child = 7
```

ছোট Child:

```text
min(8, 7) = 7
```

এখন compare করি:

```text
6 <= 7
```

তাই আর Swap করার প্রয়োজন নেই।

Final Min Heap:

```text
          4
        /   \
       6     5
      / \
     8   7
```

Min Heap property আবার restore হয়েছে।

---

## ৭. কেন Smaller Child-এর সাথে Swap করি?

এটি খুব গুরুত্বপূর্ণ।

ধরো:

```text
          6
        /   \
       4     5
```

দুই Child-ই `6` থেকে ছোট।

আমাদের `6`-কে **ছোট Child `4`-এর সাথে** swap করতে হবে।

```text
          4
        /   \
       6     5
```

যদি ভুল করে `5`-এর সাথে swap করি:

```text
          5
        /   \
       4     6
```

তাহলে:

```text
5 > 4
```

হয়ে যাবে।

অর্থাৎ Min Heap property আবার ভেঙে যাবে।

তাই নিয়ম:

> **Min Heap-এ Heapify Down করার সময় দুই Child-এর মধ্যে smaller child-এর সাথে swap করতে হয়।**

---

## ৮. পুরো Process

### Initial Heap

```text
          2
        /   \
       4     5
      / \   /
     8   7  6
```

### Root Delete

```text
2 → Deleted
```

### Last Node Root-এ

```text
          6
        /   \
       4     5
      / \
     8   7
```

### `6` বনাম `4, 5`

Smaller Child:

```text
4
```

Swap:

```text
          4
        /   \
       6     5
      / \
     8   7
```

### `6` বনাম `8, 7`

```text
6 <= 7
```

তাই stop।

### Final Heap

```text
          4
        /   \
       6     5
      / \
     8   7
```

---

## ৯. C++ STL-এ কীভাবে হয়?

C++-এ Min Heap তৈরি করতে আমরা লিখতে পারি:

```cpp
priority_queue<int, vector<int>, greater<int>> pq;
```

তারপর:

```cpp
pq.push(2);
pq.push(4);
pq.push(5);
pq.push(8);
pq.push(7);
pq.push(6);
```

Minimum element দেখতে:

```cpp
cout << pq.top();
```

Output:

```text
2
```

এখন:

```cpp
pq.pop();
```

করলে `2` remove হবে।

এরপর:

```cpp
cout << pq.top();
```

Output হবে:

```text
4
```

কারণ `std::priority_queue` internally heap operation maintain করে।

Conceptually `pq.pop()` করার সময়:

```text
1. Root/Minimum remove
        ↓
2. Last element Root-এ আসে
        ↓
3. Heapify Down / Sift Down
        ↓
4. Min Heap Property restore
```

তোমাকে `priority_queue` ব্যবহার করার সময় আলাদাভাবে Heapify Down implement করতে হবে না।

---

## ১০. Time Complexity

### `pq.top()`

Minimum element Root-এ থাকে।

তাই:

```text
O(1)
```

### `pq.pop()`

Root remove করার পর Heapify Down করতে হয়।

Heap-এর height:

```text
O(log n)
```

তাই:

```text
Delete Min = O(log n)
```

### `pq.push(x)`

নতুন element insert করার পর Heapify Up হতে পারে।

তাই:

```text
Insert = O(log n)
```

---

## ১১. Interview-এ কীভাবে বলবে?

যদি interviewer জিজ্ঞেস করে:

**"What happens when you delete the root from a Min Heap?"**

তুমি বলতে পারো:

> "First, we remove the root and move the last element to the root position to maintain the complete binary tree structure. Then we compare it with its children and swap it with the smaller child if necessary. We continue this process until the Min Heap property is restored. This operation is called Heapify Down or Sift Down and takes O(log n) time."

বাংলায় সহজভাবে:

> **Root delete করার পর শেষের node-কে Root-এ আনি। তারপর তার Children-এর মধ্যে ছোটটার সাথে compare করে প্রয়োজন হলে swap করি। এভাবে নিচের দিকে যেতে থাকি যতক্ষণ না Min Heap property ঠিক হয়। এটাকেই Heapify Down বা Sift Down বলে।**