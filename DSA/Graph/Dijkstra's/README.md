# Dijkstra's Algorithm
Dijkstra's Algorithm হলো একটি Shortest Path Algorithm, যা একটি Weighted Graph-এর নির্দিষ্ট Starting Node (Source) থেকে অন্য সব Node-এ যাওয়ার সর্বনিম্ন Cost বা Distance বের করে

## 1. Problem Statement

তোমাকে একটি **Undirected Weighted Graph** দেওয়া হয়েছে। প্রতিটি edge-এর একটি non-negative weight আছে।

তোমার কাজ হলো একটি নির্দিষ্ট **Source Vertex (0)** থেকে graph-এর বাকি সব vertex পর্যন্ত shortest distance বের করা।

**Given:**

- Number of Vertices: `V = 7`
- Number of Edges: `E = 10`
- Source Vertex: `0`
- Graph: Undirected Weighted Graph
- Edge weights: Non-negative


### Graph Visualization

```mermaid
graph TD
    a((a)) ---|4| b((b))
    a ---|4| c((c))
    b ---|2| c
    c ---|3| d((d))
    c ---|1| e((e))
    c ---|6| f((f))
    d ---|2| f
    e ---|3| f
```

### Adjacency List

| Node | Connected Nodes (Weight) |
|---|---|
| a | b(4), c(4) |
| b | a(4), c(2) |
| c | a(4), b(2), d(3), e(1), f(6) |
| d | c(3), f(2) |
| e | c(1), f(3) |
| f | c(6), d(2), e(3) |

## 2. Initial Setup

**Source Node = `a`**

প্রথমে সব Node-এর Distance Infinity (`∞`) দিয়ে Initialize করব। শুধু Source Node-এর Distance হবে `0`।

| Node | a | b | c | d | e | f |
|---|---:|---:|---:|---:|---:|---:|
| Distance | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |

**Min Heap:**

```cpp
(0, a)
```

## 3. Step-by-Step Execution

### Step 1: Visit a

বর্তমান Node = `a`, Distance = `0`

Adjacent Nodes:

- a → b = 0 + 4 = 4 (Update)
- a → c = 0 + 4 = 4 (Update)

দুটো Distance-ই Update হবে।

**Updated Distance:**

| Node | a | b | c | d | e | f |
|---|---:|---:|---:|---:|---:|---:|
| Distance | 0 | 4 | 4 | ∞ | ∞ | ∞ |

**Min Heap:**

```cpp
(4, b), (4, c)
```

### Step 2: Visit b

বর্তমান Node = `b`, Distance = `4`

Adjacent Nodes:

- b → a = 4 + 4 = 8; আগের Distance 0, তাই Update হবে না।
- b → c = 4 + 2 = 6; আগের Distance 4, তাই Update হবে না।

কোনো Update নেই।

**Updated Distance:**

| Node | a | b | c | d | e | f |
|---|---:|---:|---:|---:|---:|---:|
| Distance | 0 | 4 | 4 | ∞ | ∞ | ∞ |

**Min Heap:**

```cpp
(4, c)
```

### Step 3: Visit c

বর্তমান Node = `c`, Distance = `4`

Adjacent Nodes:

- c → a = 4 + 4 = 8; আগের Distance 0, Update হবে না।
- c → b = 4 + 2 = 6; আগের Distance 4, Update হবে না।
- c → d = 4 + 3 = 7; Update হবে।
- c → e = 4 + 1 = 5; Update হবে।
- c → f = 4 + 6 = 10; Update হবে।

মোট 3টি Distance Update হবে।

**Updated Distance:**

| Node | a | b | c | d | e | f |
|---|---:|---:|---:|---:|---:|---:|
| Distance | 0 | 4 | 4 | 7 | 5 | 10 |

**Min Heap:**

```cpp
(5, e), (7, d), (10, f)
```

### Step 4: Visit e

বর্তমান Node = `e`, Distance = `5`

Adjacent Nodes:

- e → c = 5 + 1 = 6; আগের Distance 4, তাই Update হবে না।
- e → f = 5 + 3 = 8; আগের Distance 10, তাই Update হবে।

এখন f-এর Distance 10 থেকে 8 হবে।

**Updated Distance:**

| Node | a | b | c | d | e | f |
|---|---:|---:|---:|---:|---:|---:|
| Distance | 0 | 4 | 4 | 7 | 5 | 8 |

**Min Heap:**

```cpp
(7, d), (8, f), (10, f)
```

এখানে `(10, f)` হলো Outdated Entry। কারণ বর্তমানে `dist[f] = 8`।

### Step 5: Visit d

বর্তমান Node = `d`, Distance = `7`

Adjacent Nodes:

- d → c = 7 + 3 = 10; আগের Distance 4, তাই Update হবে না।
- d → f = 7 + 2 = 9; আগের Distance 8, তাই Update হবে না।

কোনো Update নেই।

**Updated Distance:**

| Node | a | b | c | d | e | f |
|---|---:|---:|---:|---:|---:|---:|
| Distance | 0 | 4 | 4 | 7 | 5 | 8 |

**Min Heap:**

```cpp
(8, f), (10, f)
```

### Step 6: Visit f

বর্তমান Node = `f`, Distance = `8`

Adjacent Nodes:

- f → c = 8 + 6 = 14; আগের Distance 4, Update হবে না।
- f → d = 8 + 2 = 10; আগের Distance 7, Update হবে না।
- f → e = 8 + 3 = 11; আগের Distance 5, Update হবে না।

কোনো Update নেই।



#### 6. Process vs Skip (Min Heap Execution)

Dijkstra's Algorithm-এ একই Node একাধিকবার Min Heap-এ Insert হতে পারে। কিন্তু সব Entry Process করা হয় না।

প্রতিবার Min Heap থেকে কোনো Entry বের করার পর তার Distance-এর সাথে বর্তমান `dist[node]` Compare করা হয়।

- যদি `d == dist[node]` হয়, তাহলে Node Process হবে।
- যদি `d > dist[node]` হয়, তাহলে Entry-টি Outdated এবং Skip হবে।

##### **Process & Skip Table**

| Step | Heap Entry | Current Distance (`dist[node]`) | Condition | Decision |
|---|---|---:|---|---|
| 1 | (0, a) | 0 | 0 == 0 | Process |
| 2 | (4, b) | 4 | 4 == 4 | Process |
| 3 | (4, c) | 4 | 4 == 4 | Process |
| 4 | (5, e) | 5 | 5 == 5 | Process |
| 5 | (7, d) | 7 | 7 == 7 | Process |
| 6 | (8, f) | 8 | 8 == 8 | Process |
| 7 | (10, f) | 8 | 10 > 8 | Skip (Outdated Entry) |

##### **Why Skip (10, f)?**

Step 3-এ `c` থেকে `f`-এর Distance পাওয়া যায়:

`4 + 6 = 10`

তাই Min Heap-এ `(10, f)` Insert হয়।

পরবর্তীতে Step 4-এ `e` থেকে আরও ছোট Distance পাওয়া যায়:

`5 + 3 = 8`

তাই `dist[f]` Update হয়ে `8` হয় এবং নতুন Entry `(8, f)` Min Heap-এ Insert হয়।

এখন Min Heap-এ দুটি Entry রয়েছে:

```cpp
(8, f), (10, f)

**Updated Distance:**

| Node | a | b | c | d | e | f |
|---|---:|---:|---:|---:|---:|---:|
| Distance | 0 | 4 | 4 | 7 | 5 | 8 |

**Min Heap:**

```cpp
(10, f)
```

### Step 7: Skip Outdated Entry

বর্তমান Heap Entry = `(10, f)`

কিন্তু বর্তমানে `dist[f] = 8`।

তাই:

- Heap Distance = 10
- Actual Distance = 8
- 10 ≠ 8, তাই Entry-টি Outdated।
- এই Entry Skip হবে।

**Min Heap:**

```cpp
Empty
```

Algorithm শেষ।

## 4. Final Shortest Distance & Path

| Node | Shortest Distance | Shortest Path |
|---|---:|---|
| a | 0 | a |
| b | 4 | a → b |
| c | 4 | a → c |
| d | 7 | a → c → d |
| e | 5 | a → c → e |
| f | 8 | a → c → e → f |

### Final Distance Array

```cpp
[0, 4, 4, 7, 5, 8]
```

Index অনুযায়ী: `[a, b, c, d, e, f]`

## 5. Complete Execution Summary

| Step | Visited Node | Distance | Update |
|---|---|---:|---|
| 1 | a | 0 | b=4, c=4 |
| 2 | b | 4 | No Update |
| 3 | c | 4 | d=7, e=5, f=10 |
| 4 | e | 5 | f=8 |
| 5 | d | 7 | No Update |
| 6 | f | 8 | No Update |
| 7 | f | 10 | Outdated Entry → Skip |

## 6. Important Concepts

1. **Min Heap:** সবসময় সবচেয়ে কম Distance-এর Node আগে বের হবে।
2. **Relaxation:** নতুন Distance ছোট হলে আগের Distance Update হবে।
3. **Outdated Entry:** Heap-এ পুরোনো Distance থাকলে সেটি Skip করতে হবে।
4. **Shortest Path:** Parent Array ব্যবহার করে Actual Path বের করা যায়।
5. **Negative Weight:** Dijkstra Negative Edge Weight-এর জন্য উপযুক্ত নয়।

### Complexity

| Complexity | Value |
|---|---|
| Time | O((V + E) log V) |
| Space | O(V + E) |

### Min Heap কী?
Min Heap হলো একটি Complete Binary Tree-based Data Structure, যেখানে সবচেয়ে ছোট Value সবসময় Root-এ থাকে।

সহজভাবে বললে, অনেকগুলো Value থাকলে Min Heap আমাদের সবচেয়ে ছোট Value দ্রুত বের করে দিতে পারে।

Min Heap-এর কাজ হলো সবসময় সবচেয়ে কম Distance-এর Node আগে বের করে দেওয়া। আর Dijkstra-এর কাজ হলো সেই Node থেকে Shortest Distance খুঁজে বের করা