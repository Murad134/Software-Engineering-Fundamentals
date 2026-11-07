# Disjoint Set Union (DSU) — Union-Find

## 1. What is DSU?

**DSU (Disjoint Set Union)** is a Data Structure used to manage multiple non-overlapping groups (sets) of elements.

It efficiently supports two main operations:

1. **Find:** Determines which group an element belongs to.
2. **Union:** Merges two different groups into one group.

DSU is also known as the **Union-Find Data Structure**.

### Real-World Example

ধরো, একটি University-তে ৫ জন Student আছে:

`1, 2, 3, 4, 5`

শুরুতে প্রত্যেক Student আলাদা Group-এ আছে।

কিন্তু Student 1, 2 এবং 3 একই Project Team-এ কাজ শুরু করল।

তাহলে তাদের Group একত্রিত করতে হবে।

DSU এই Group Management সহজে করতে পারে।

## 2. Understanding Disjoint Sets

Initially, প্রত্যেক Element নিজের আলাদা Set তৈরি করে।

```text
{1}   {2}   {3}   {4}   {5}
```

এখন `Union(1, 2)` করলে:

```text
{1, 2}   {3}   {4}   {5}
```

এরপর `Union(2, 3)` করলে:

```text
{1, 2, 3}   {4}   {5}
```

এখন 1, 2 এবং 3 একই Set-এর সদস্য।

অর্থাৎ:

```cpp
find(1) == find(3); // true
find(1) == find(5); // false
```

## 3. Two Main Operations of DSU

### A. Find Operation

`Find(x)` determines the representative (root) of the set containing element `x`.

Example:

```cpp
find(1);
find(3);
```

যদি দুইটি Element-এর root একই হয়, তাহলে তারা একই Set-এর অন্তর্ভুক্ত।

```cpp
if (find(1) == find(3)) {
    cout << "Same Set";
}
```

### B. Union Operation

`Union(a, b)` merges the sets containing elements `a` and `b`.

Example:

```cpp
unionSet(1, 2);
unionSet(2, 3);
```

এখন 1, 2 এবং 3 একই Set-এ থাকবে।

**Important:** দুটি Element আগে থেকেই একই Set-এ থাকলে নতুন করে Merge করার প্রয়োজন নেই।

## 4. How DSU Works Internally

DSU সাধারণত দুটি Array ব্যবহার করে:

| Array | Purpose |
|---|---|
| `parent[]` | প্রতিটি Element-এর Parent সংরক্ষণ করে। |
| `size[]` | প্রতিটি Set-এর Size সংরক্ষণ করে। |

Initially:

```text
Element:  1  2  3  4  5
Parent:   1  2  3  4  5
Size:     1  1  1  1  1
```

প্রত্যেক Element নিজের Parent, অর্থাৎ Root হিসেবে কাজ করে।

ধরো:

```cpp
unionSet(1, 2);
unionSet(2, 3);
```

Possible Parent Structure:

```text
       1
      / \
     2   3

     4   5
```

এখানে 1 হলো Group `{1, 2, 3}`-এর Root।

অর্থাৎ:

```text
find(1) = 1
find(2) = 1
find(3) = 1
```

**Note:** Root নির্দিষ্ট নয়; Union-এর Strategy অনুযায়ী Root পরিবর্তিত হতে পারে।

## 5. DSU Optimization Techniques

Basic DSU implement করলে কিছু ক্ষেত্রে Tree অনেক গভীর হয়ে যেতে পারে। এতে Find Operation ধীর হতে পারে।

এই সমস্যা সমাধানের জন্য দুটি Optimization ব্যবহার করা হয়।

### A. Path Compression

Path Compression হলো Find Operation-এর একটি Optimization।

এটি Find করার সময় প্রতিটি visited Node-কে সরাসরি Root-এর সাথে Connect করে দেয়।

Before Path Compression:

```text
1
|
2
|
3
|
4
```

এখানে `find(4)` করলে Root পর্যন্ত যেতে একাধিক Step প্রয়োজন।

After Path Compression:

```text
    1
  / | \
 2  3  4
```

এখন 2, 3 এবং 4 সরাসরি Root 1-এর সাথে Connected।

**Implementation:**

```cpp
int find(int x) {
    if (parent[x] == x)
        return x;

    return parent[x] = find(parent[x]);
}
```

এখানে:

```cpp
parent[x] = find(parent[x]);
```

এই Line-টি Path Compression implement করে।

### B. Union by Size

Union by Size হলো দুটি Set Merge করার একটি Optimization।

যখন দুটি Set Merge হবে, তখন ছোট Set-কে বড় Set-এর সাথে যুক্ত করা হবে।

Example:

```text
Set A: {1, 2, 3, 4}
Size = 4

Set B: {5, 6}
Size = 2
```

Union করার পর:

```text
       1
     / | \ \
    2  3  4  5
              |
              6
```

ছোট Set-কে বড় Set-এর Root-এর অধীনে যুক্ত করা হয়েছে।

**Implementation:**

```cpp
void unionSet(int a, int b) {
    a = find(a);
    b = find(b);

    if (a == b)
        return;

    if (size[a] < size[b])
        swap(a, b);

    parent[b] = a;
    size[a] += size[b];
}
```

এখানে:

- প্রথমে দুইটি Element-এর Root বের করা হয়।
- Root একই হলে Merge করা হয় না।
- ছোট Set-এর Root-কে বড় Set-এর Root-এর অধীনে যুক্ত করা হয়।
- নতুন Set-এর Size Update করা হয়।

## 6. Complete C++ Implementation

এখানে Path Compression এবং Union by Size ব্যবহার করে একটি Optimized DSU Implement করা হয়েছে।

```cpp
#include <bits/stdc++.h>
using namespace std;

class DSU {
private:
    vector<int> parent, sz;

public:
    // Initialize DSU
    DSU(int n) {
        parent.resize(n + 1);
        sz.assign(n + 1, 1);

        for (int i = 1; i <= n; i++) {
            parent[i] = i;
        }
    }

    // Find with Path Compression
    int find(int x) {
        if (parent[x] == x)
            return x;

        return parent[x] = find(parent[x]);
    }

    // Union by Size
    void unionSet(int a, int b) {
        a = find(a);
        b = find(b);

        if (a == b)
            return;

        if (sz[a] < sz[b])
            swap(a, b);

        parent[b] = a;
        sz[a] += sz[b];
    }

    // Check whether two elements belong to the same set
    bool same(int a, int b) {
        return find(a) == find(b);
    }
};

int main() {
    DSU dsu(5);

    dsu.unionSet(1, 2);
    dsu.unionSet(2, 3);

    cout << dsu.same(1, 3) << endl; // 1 (true)
    cout << dsu.same(1, 5) << endl; // 0 (false)

    dsu.unionSet(4, 5);

    cout << dsu.same(4, 5) << endl; // 1 (true)

    return 0;
}
```

## 7. Step-by-Step Dry Run

Consider the following operations:

```cpp
DSU dsu(5);

dsu.unionSet(1, 2);
dsu.unionSet(2, 3);
dsu.unionSet(4, 5);
dsu.same(1, 3);
dsu.same(1, 5);
```

| Step | Operation | Resulting Groups |
|---|---|---|
| 1 | Initial State | `{1} {2} {3} {4} {5}` |
| 2 | `unionSet(1, 2)` | `{1, 2} {3} {4} {5}` |
| 3 | `unionSet(2, 3)` | `{1, 2, 3} {4} {5}` |
| 4 | `unionSet(4, 5)` | `{1, 2, 3} {4, 5}` |
| 5 | `same(1, 3)` | `true` |
| 6 | `same(1, 5)` | `false` |

Final Groups:

```text
{1, 2, 3}    {4, 5}
```

## 8. Time and Space Complexity

When Path Compression and Union by Size are used together:

| Operation | Time Complexity |
|---|---|
| Initialization | `O(N)` |
| Find | `O(α(N))` Amortized |
| Union | `O(α(N))` Amortized |
| Same | `O(α(N))` Amortized |
| Space Complexity | `O(N)` |

Here, `α(N)` represents the **Inverse Ackermann Function**.

It grows extremely slowly, so for all practical input sizes, its value is very small.

Therefore, Find and Union operations are effectively almost constant time.

## 9. Applications of DSU

DSU is widely used in Graph Algorithms and Connectivity Problems.

### 1. Kruskal's Algorithm

Kruskal's Algorithm uses DSU to detect cycles while constructing a Minimum Spanning Tree.

Before adding an edge `(u, v)`:

```cpp
if (dsu.find(u) != dsu.find(v)) {
    dsu.unionSet(u, v);
    // Select this edge
}
```

If both vertices have the same Root, adding that edge would create a cycle.

### 2. Cycle Detection

In an Undirected Graph, DSU can detect whether adding an edge creates a cycle.

### 3. Connected Components

DSU can efficiently determine which vertices belong to the same Connected Component.

### 4. Dynamic Connectivity

DSU can answer whether two elements are connected after a sequence of Union operations.

**Limitation:** Standard DSU efficiently supports merging components, but does not directly support arbitrary edge deletion.

## 10. DSU vs Graph Traversal (BFS/DFS)

| Feature | DSU | BFS / DFS |
|---|---|---|
| Main Purpose | Manage and merge groups | Traverse graph |
| Connectivity Check | Very efficient after unions | Requires traversal |
| Graph Representation | Parent Array | Adjacency List / Matrix |
| Cycle Detection | Useful for undirected graphs | Also supports cycle detection |
| Component Management | Union and Find | Traversal-based |
| Edge Deletion | Not directly supported | Can handle updated graph after rebuilding/traversing |

## 11. Interview Questions and Answers

### Q1. What is DSU?

**Answer:** DSU is a Data Structure that manages disjoint sets and supports efficient Find and Union operations.

### Q2. Why is DSU also called Union-Find?

**Answer:** Because its two main operations are Union, which merges two sets, and Find, which identifies the representative of a set.

### Q3. What is Path Compression?

**Answer:** Path Compression optimizes the Find operation by connecting visited nodes directly to the root.

### Q4. What is Union by Size?

**Answer:** Union by Size attaches the smaller set to the larger set to keep the tree relatively shallow.

### Q5. Why do we use DSU in Kruskal's Algorithm?

**Answer:** DSU helps detect cycles efficiently. If two vertices already belong to the same set, adding an edge between them creates a cycle.

### Q6. What is the time complexity of optimized DSU?

**Answer:** With Path Compression and Union by Size, Find and Union operations take `O(α(N))` amortized time.

### Q7. Is DSU a Graph Algorithm?

**Answer:** No. DSU is a Data Structure that is commonly used to solve Graph-related problems.

## 12. Key Takeaways

| Concept | Remember |
|---|---|
| DSU | Manages Disjoint Sets |
| Find | Finds the Root / Representative |
| Union | Merges Two Sets |
| Path Compression | Connects visited nodes directly to Root |
| Union by Size | Attaches smaller Set to larger Set |
| Cycle Detection | Checks whether two vertices have the same Root |
| Main Application | Kruskal's Algorithm |
| Optimized Complexity | `O(α(N))` amortized per operation |

**One-Line Summary:**

DSU is a Data Structure that efficiently manages connected groups using Find and Union operations, with Path Compression and Union by Size making these operations almost constant time.