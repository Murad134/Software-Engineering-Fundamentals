# Linked List Data Structure — Learning Guide

A **Linked List** is a linear data structure where elements are stored in separate nodes, and each node points to the next node.

Unlike an array, linked-list nodes are **not required to be stored in contiguous memory**.

---

# Part 1: Linked List Fundamentals

## 1. What is a Linked List?

A linked list is made of **nodes**.

Each node contains:

1. `data` — the value stored in the node.
2. `next` — a pointer/reference to the next node.

Example:

```text
10 -> 20 -> 30 -> 40 -> NULL
```

Here:

```text
head
 |
 v
10 -> 20 -> 30 -> 40 -> NULL
```

The first node is called the **head**.

The last node points to `NULL` / `nullptr`.

### C++ Node

```cpp
struct Node {
    int data;
    Node* next;

    Node(int value) {
        data = value;
        next = nullptr;
    }
};
```

Create nodes:

```cpp
Node* first = new Node(10);
Node* second = new Node(20);
Node* third = new Node(30);

first->next = second;
second->next = third;
```

Now:

```text
first
  |
  v
10 -> 20 -> 30 -> NULL
```

Usually we store the first node in a variable called `head`:

```cpp
Node* head = first;
```

---

# 2. Why Do We Need Linked Lists?

Arrays have some limitations.

For example:

```text
Array:

[10][20][30][40][50]
```

If we insert `25` between `20` and `30`, elements may need to be shifted.

```text
Before:

10 20 30 40 50

After:

10 20 25 30 40 50
```

A linked list can simply change pointers:

```text
Before:

10 -> 20 -> 30

After:

10 -> 20 -> 25 -> 30
```

The nodes themselves do not need to be shifted.

### Important Comparison

| Feature | Array | Linked List |
|---|---|---|
| Memory | Usually contiguous | Non-contiguous |
| Random access | O(1) | O(n) |
| Insert at beginning | O(n) | O(1) |
| Delete from beginning | O(n) | O(1) |
| Search | O(n) | O(n) |
| Extra pointer memory | No | Yes |
| Cache locality | Better | Usually worse |

### Main idea

> **Array:** easy access  
> **Linked List:** flexible insertion/deletion

---

# 3. How to Think About a Linked List

When solving a linked-list problem, always think about:

```text
1. Where is my current node?
2. What node should I move to?
3. Which pointer needs to change?
4. Do I need the previous node?
5. What happens if the head is affected?
6. What happens if the list is empty?
7. What happens if there is only one node?
8. What happens at the last node?
```

Most linked-list problems are basically about **moving pointers and changing links safely**.

---

# Part 2: Traversal

## 4. Traversing a Linked List

Traversal means visiting every node from `head` to `NULL`.

Example:

```text
10 -> 20 -> 30 -> 40 -> NULL
```

We start at `10`.

Then:

```text
10
 |
 v
20
 |
 v
30
 |
 v
40
 |
 v
NULL
```

### C++ Code

```cpp
void printList(Node* head) {
    Node* curr = head;

    while (curr != nullptr) {
        cout << curr->data << " ";
        curr = curr->next;
    }
}
```

### How it works

Initially:

```text
curr = head
```

Then:

```cpp
curr = curr->next;
```

moves to the next node.

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# Part 3: Length of a Linked List

## 5. Find Length — Iterative Approach

Given:

```text
10 -> 20 -> 30 -> 40 -> 50 -> NULL
```

Answer:

```text
5
```

### Thinking

Every time we visit a node:

```text
count++
```

Then move to the next node.

### C++ Code

```cpp
int length(Node* head) {
    int count = 0;

    Node* curr = head;

    while (curr != nullptr) {
        count++;
        curr = curr->next;
    }

    return count;
}
```

### Dry Run

```text
curr = 10, count = 1
curr = 20, count = 2
curr = 30, count = 3
curr = 40, count = 4
curr = 50, count = 5
curr = NULL -> stop
```

Answer:

```text
5
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# 6. Find Length — Recursive Approach

The recursive idea is:

```text
length(node) = 1 + length(node->next)
```

Base case:

```text
node == NULL
```

Then length is:

```text
0
```

### C++ Code

```cpp
int length(Node* head) {
    if (head == nullptr)
        return 0;

    return 1 + length(head->next);
}
```

For:

```text
10 -> 20 -> 30 -> NULL
```

The calls become:

```text
length(10)
= 1 + length(20)

= 1 + 1 + length(30)

= 1 + 1 + 1 + length(NULL)

= 3
```

### Complexity

```text
Time:  O(n)
Space: O(n)
```

The extra space comes from the recursion call stack.

---

# Part 4: Accessing a Node

## 7. Node at Given Position

Suppose:

```text
10 -> 20 -> 30 -> 40 -> 50
```

Find the node at position:

```text
3
```

Answer:

```text
30
```

Positions are 1-based:

```text
Position:  1    2    3    4    5
           |    |    |    |    |
           v    v    v    v    v
Value:    10 -> 20 -> 30 -> 40 -> 50
```

### Thinking

We need to move:

```text
k - 1
```

times from the head.

### C++ Code

```cpp
int getNode(Node* head, int k) {
    Node* curr = head;

    int position = 1;

    while (curr != nullptr) {
        if (position == k)
            return curr->data;

        curr = curr->next;
        position++;
    }

    return -1;
}
```

### Example

```cpp
getNode(head, 3);
```

Output:

```text
30
```

### Invalid Position

If:

```text
k = 10
```

but the list contains only 5 nodes:

```text
return -1
```

### Complexity

```text
Time:  O(k)
Space: O(1)
```

Worst case:

```text
O(n)
```

---

# Part 5: Searching / Counting

## 8. Count Occurrences in a Linked List

Given:

```text
1 -> 2 -> 1 -> 2 -> 1 -> 3 -> 1
```

Find how many times:

```text
key = 1
```

appears.

Answer:

```text
4
```

### Thinking

Traverse every node.

If:

```cpp
curr->data == key
```

then:

```cpp
count++;
```

### C++ Code

```cpp
int countOccurrences(Node* head, int key) {
    int count = 0;

    Node* curr = head;

    while (curr != nullptr) {
        if (curr->data == key)
            count++;

        curr = curr->next;
    }

    return count;
}
```

### Dry Run

```text
1 -> 2 -> 1 -> 2 -> 1 -> 3 -> 1
^

key = 1
count = 1
```

Continue:

```text
1 -> 2 -> 1 -> 2 -> 1 -> 3 -> 1
          ^

count = 2
```

Finally:

```text
count = 4
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# Part 6: Insertion

Insertion means adding a new node to the linked list.

There are several common cases:

1. Insert at beginning
2. Insert after a given node
3. Insert before a given node
4. Insert at a specific position
5. Insert at end

---

# 9. Insert at Beginning

Suppose:

```text
10 -> 20 -> 30 -> NULL
```

Insert:

```text
5
```

Result:

```text
5 -> 10 -> 20 -> 30 -> NULL
```

### Most Important Pointer Idea

First:

```text
newNode->next = head;
```

Then:

```text
head = newNode;
```

### C++ Code

```cpp
void insertFront(Node*& head, int value) {
    Node* newNode = new Node(value);

    newNode->next = head;
    head = newNode;
}
```

### Why must we do this order?

Correct:

```cpp
newNode->next = head;
head = newNode;
```

If we change `head` first, we may lose the original list connection.

### Complexity

```text
Time:  O(1)
Space: O(1) auxiliary
```

---

# 10. Insert After a Given Node

Suppose:

```text
10 -> 20 -> 30 -> NULL
```

Insert `25` after `20`.

Result:

```text
10 -> 20 -> 25 -> 30 -> NULL
```

### Pointer Changes

Before:

```text
20 -> 30
```

We want:

```text
20 -> 25 -> 30
```

So:

```cpp
newNode->next = curr->next;
curr->next = newNode;
```

### C++ Code

```cpp
void insertAfter(Node* head, int key, int value) {
    Node* curr = head;

    while (curr != nullptr && curr->data != key) {
        curr = curr->next;
    }

    if (curr == nullptr)
        return;

    Node* newNode = new Node(value);

    newNode->next = curr->next;
    curr->next = newNode;
}
```

### Complexity

Searching for the node:

```text
O(n)
```

If the target node is already given:

```text
O(1)
```

---

# 11. Insert Before a Given Node

Suppose:

```text
10 -> 20 -> 30 -> NULL
```

Insert `15` before `20`.

Result:

```text
10 -> 15 -> 20 -> 30 -> NULL
```

### Important Idea

To insert before a node, we generally need the:

```text
previous node
```

Because:

```text
previous -> current
```

must become:

```text
previous -> newNode -> current
```

### C++ Code

```cpp
void insertBefore(Node*& head, int key, int value) {
    if (head == nullptr)
        return;

    if (head->data == key) {
        Node* newNode = new Node(value);
        newNode->next = head;
        head = newNode;
        return;
    }

    Node* prev = nullptr;
    Node* curr = head;

    while (curr != nullptr && curr->data != key) {
        prev = curr;
        curr = curr->next;
    }

    if (curr == nullptr)
        return;

    Node* newNode = new Node(value);

    newNode->next = curr;
    prev->next = newNode;
}
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# 12. Insert at a Specific Position

Suppose:

```text
10 -> 20 -> 30 -> 40
```

Insert:

```text
25
```

at position:

```text
3
```

Result:

```text
10 -> 20 -> 25 -> 30 -> 40
```

### Thinking

For position `3`, reach:

```text
position 2
```

Then insert after it.

```text
10 -> 20 -> 30
       ^
       |
      prev
```

### C++ Code

```cpp
void insertAtPosition(Node*& head, int position, int value) {
    if (position <= 0)
        return;

    if (position == 1) {
        insertFront(head, value);
        return;
    }

    Node* curr = head;

    for (int i = 1; i < position - 1 && curr != nullptr; i++) {
        curr = curr->next;
    }

    if (curr == nullptr)
        return;

    Node* newNode = new Node(value);

    newNode->next = curr->next;
    curr->next = newNode;
}
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# 13. Insert at End

Suppose:

```text
10 -> 20 -> 30
```

Insert:

```text
40
```

Result:

```text
10 -> 20 -> 30 -> 40 -> NULL
```

### Thinking

Find the last node:

```text
curr->next == nullptr
```

Then:

```cpp
curr->next = newNode;
```

### C++ Code

```cpp
void insertEnd(Node*& head, int value) {
    Node* newNode = new Node(value);

    if (head == nullptr) {
        head = newNode;
        return;
    }

    Node* curr = head;

    while (curr->next != nullptr) {
        curr = curr->next;
    }

    curr->next = newNode;
}
```

### Complexity

Without a tail pointer:

```text
Time: O(n)
```

With a tail pointer:

```text
Time: O(1)
```

---

# Part 7: Deletion

Deletion means removing a node from the linked list.

Common cases:

1. Delete beginning
2. Delete specific position
3. Delete end

---

# 14. Delete from Beginning

Suppose:

```text
10 -> 20 -> 30 -> NULL
```

Delete first node.

Result:

```text
20 -> 30 -> NULL
```

### Thinking

Save the old head:

```cpp
Node* temp = head;
```

Move head:

```cpp
head = head->next;
```

Delete old head:

```cpp
delete temp;
```

### C++ Code

```cpp
void deleteBeginning(Node*& head) {
    if (head == nullptr)
        return;

    Node* temp = head;

    head = head->next;

    delete temp;
}
```

### Complexity

```text
Time:  O(1)
Space: O(1)
```

---

# 15. Delete Node at Specific Position

Suppose:

```text
10 -> 20 -> 30 -> 40 -> 50
```

Delete position:

```text
3
```

Result:

```text
10 -> 20 -> 40 -> 50
```

### Thinking

We need:

```text
previous node
```

For position 3:

```text
10 -> 20 -> 30 -> 40
       ^
       |
      prev
```

Then:

```text
prev->next = nodeToDelete->next
```

### C++ Code

```cpp
void deleteAtPosition(Node*& head, int position) {
    if (head == nullptr || position <= 0)
        return;

    if (position == 1) {
        deleteBeginning(head);
        return;
    }

    Node* prev = head;

    for (int i = 1; i < position - 1 && prev != nullptr; i++) {
        prev = prev->next;
    }

    if (prev == nullptr || prev->next == nullptr)
        return;

    Node* temp = prev->next;

    prev->next = temp->next;

    delete temp;
}
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# 16. Delete from End

Suppose:

```text
10 -> 20 -> 30 -> 40
```

Delete last node.

Result:

```text
10 -> 20 -> 30
```

### Important Idea

We need to find the:

```text
second-last node
```

because:

```text
secondLast->next = nullptr
```

### C++ Code

```cpp
void deleteEnd(Node*& head) {
    if (head == nullptr)
        return;

    if (head->next == nullptr) {
        delete head;
        head = nullptr;
        return;
    }

    Node* curr = head;

    while (curr->next->next != nullptr) {
        curr = curr->next;
    }

    delete curr->next;
    curr->next = nullptr;
}
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# Part 8: Middle Node

## 17. Find Middle Node

Given:

```text
10 -> 20 -> 30 -> 40 -> 50
```

Middle:

```text
30
```

For an even-sized list:

```text
10 -> 20 -> 30 -> 40 -> 50 -> 60
```

There are two middle nodes:

```text
30, 40
```

We return the **second middle node**:

```text
40
```

---

# 18. Middle Node — Two Pass Approach

### Step 1

Count the number of nodes.

```text
n = 6
```

### Step 2

Move to:

```text
n / 2
```

position.

### C++ Code

```cpp
Node* middleTwoPass(Node* head) {
    int n = 0;

    Node* curr = head;

    while (curr != nullptr) {
        n++;
        curr = curr->next;
    }

    curr = head;

    for (int i = 0; i < n / 2; i++) {
        curr = curr->next;
    }

    return curr;
}
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# 19. Middle Node — Slow and Fast Pointer

This is the more important interview technique.

Use two pointers:

```text
slow
fast
```

Rules:

```text
slow -> moves 1 step
fast -> moves 2 steps
```

Example:

```text
10 -> 20 -> 30 -> 40 -> 50
```

Initially:

```text
slow = 10
fast = 10
```

After one iteration:

```text
slow = 20
fast = 30
```

After another:

```text
slow = 30
fast = 50
```

Now `fast` reaches the end.

Therefore:

```text
slow = 30
```

### C++ Code

```cpp
Node* middle(Node* head) {
    Node* slow = head;
    Node* fast = head;

    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;
        fast = fast->next->next;
    }

    return slow;
}
```

### Why does it work?

Because `fast` moves twice as quickly as `slow`.

When `fast` travels the whole list:

```text
fast = 2x
slow = 1x
```

So `slow` is approximately halfway.

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# Part 9: Circular Linked List

## 20. What is a Circular Linked List?

Normal linked list:

```text
10 -> 20 -> 30 -> 40 -> NULL
```

Circular linked list:

```text
10 -> 20 -> 30 -> 40
^                   |
|___________________|
```

The last node points back to the head.

```cpp
last->next = head;
```

There is no `NULL` at the end.

---

# 21. Check if Linked List is Circular

Suppose:

```text
3 -> 5 -> 7 -> 8 -> 6
^                   |
|___________________|
```

Node `6` points back to `3`.

Therefore:

```text
Circular = true
```

### Simple Approach

Start from head and keep moving.

If:

```cpp
curr->next == head
```

then the list is circular.

If:

```cpp
curr == nullptr
```

then it is not circular.

### C++ Code

```cpp
bool isCircular(Node* head) {
    if (head == nullptr)
        return true;

    Node* curr = head->next;

    while (curr != nullptr && curr != head) {
        curr = curr->next;
    }

    return curr == head;
}
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# Part 10: Remove Every K-th Node

## 22. Remove Every K-th Node

Example:

```text
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> NULL
```

For:

```text
k = 2
```

Remove:

```text
2, 4, 6
```

Result:

```text
1 -> 3 -> 5 -> NULL
```

---

## 23. How to Think About It

Maintain:

```text
position
```

While traversing:

```text
1 2 3 4 5 6
  X   X   X
```

Whenever:

```text
position % k == 0
```

remove that node.

The important part is maintaining the previous node.

Example:

```text
1 -> 2 -> 3
     ^
     |
    delete
```

We need:

```text
1 -> 3
```

So:

```cpp
prev->next = curr->next;
```

### C++ Code

```cpp
void removeEveryKth(Node*& head, int k) {
    if (head == nullptr || k <= 0)
        return;

    Node* curr = head;
    Node* prev = nullptr;

    int position = 1;

    while (curr != nullptr) {

        if (position % k == 0) {

            Node* temp = curr;

            if (prev == nullptr) {
                head = curr->next;
            } else {
                prev->next = curr->next;
            }

            curr = curr->next;
            delete temp;
        }
        else {
            prev = curr;
            curr = curr->next;
        }

        position++;
    }
}
```

### Example

Input:

```text
1 -> 2 -> 3 -> 4 -> 5 -> 6
k = 2
```

Output:

```text
1 -> 3 -> 5
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# Part 11: Delete Entire Linked List

## 24. Delete the Complete Linked List

Given:

```text
10 -> 20 -> 30 -> 40 -> NULL
```

Delete all nodes.

Result:

```text
NULL
```

The important rule is:

> Save the next node before deleting the current node.

Otherwise, after deleting the current node, you cannot safely access:

```cpp
curr->next
```

---

# 25. Delete Entire List — Iterative

### Thinking

For every node:

```text
save next
delete current
move to next
```

### C++ Code

```cpp
void deleteList(Node*& head) {
    Node* curr = head;

    while (curr != nullptr) {
        Node* nextNode = curr->next;

        delete curr;

        curr = nextNode;
    }

    head = nullptr;
}
```

### Example

```text
10 -> 20 -> 30 -> NULL
```

Step 1:

```text
nextNode = 20
delete 10
curr = 20
```

Step 2:

```text
nextNode = 30
delete 20
curr = 30
```

Step 3:

```text
nextNode = NULL
delete 30
curr = NULL
```

Finally:

```text
head = NULL
```

### Complexity

```text
Time:  O(n)
Space: O(1)
```

---

# 26. Delete Entire List — Recursive

The recursive idea is:

```text
deleteList(head->next)
delete head
```

### C++ Code

```cpp
void deleteListRecursive(Node* head) {
    if (head == nullptr)
        return;

    deleteListRecursive(head->next);

    delete head;
}
```

### How it works

For:

```text
10 -> 20 -> 30 -> NULL
```

Calls:

```text
deleteList(10)
    |
    -> deleteList(20)
            |
            -> deleteList(30)
                    |
                    -> deleteList(NULL)
```

Then recursion returns:

```text
delete 30
delete 20
delete 10
```

### Complexity

```text
Time:  O(n)
Space: O(n)
```

because of the recursion stack.

---

# Part 12: Important Linked List Problem-Solving Patterns

The above problems teach several reusable patterns.

## Pattern 1: Simple Traversal

Used for:

- Print list
- Length
- Count occurrences
- Search

Basic structure:

```cpp
Node* curr = head;

while (curr != nullptr) {
    // process curr

    curr = curr->next;
}
```

---

# Pattern 2: Previous + Current

Used for:

- Delete a node
- Insert before a node
- Remove every K-th node

Structure:

```cpp
Node* prev = nullptr;
Node* curr = head;

while (curr != nullptr) {

    // use prev and curr

    prev = curr;
    curr = curr->next;
}
```

Think:

```text
prev -> curr -> next
```

---

# Pattern 3: Slow + Fast Pointer

Used for:

- Find middle node
- Detect cycle
- Other two-pointer problems

Structure:

```cpp
Node* slow = head;
Node* fast = head;

while (fast != nullptr && fast->next != nullptr) {
    slow = slow->next;
    fast = fast->next->next;
}
```

Think:

```text
slow = 1 step
fast = 2 steps
```

---

# Pattern 4: Save Next Before Delete

Whenever you delete the current node:

```cpp
Node* nextNode = curr->next;

delete curr;

curr = nextNode;
```

Why?

Because after:

```cpp
delete curr;
```

you must not access:

```cpp
curr->next
```

---

# Pattern 5: Head Special Case

Many linked-list operations become tricky when the target is the head.

For example:

```text
10 -> 20 -> 30
^
head
```

After deleting `10`:

```text
20 -> 30
^
head
```

Therefore, always ask:

```text
Can the operation change the head?
```

If yes, usually use:

```cpp
Node*& head
```

in C++ when the function needs to modify the caller's head pointer.

---

# Part 13: Complete Learning Example

Let's create a list:

```text
10 -> 20 -> 30 -> 40 -> 50
```

Then perform common operations.

### Create

```cpp
Node* head = nullptr;

insertEnd(head, 10);
insertEnd(head, 20);
insertEnd(head, 30);
insertEnd(head, 40);
insertEnd(head, 50);
```

List:

```text
10 -> 20 -> 30 -> 40 -> 50 -> NULL
```

### Length

```cpp
cout << length(head);
```

Output:

```text
5
```

### Get position 3

```cpp
cout << getNode(head, 3);
```

Output:

```text
30
```

### Count 30

```cpp
cout << countOccurrences(head, 30);
```

Output:

```text
1
```

### Middle

```cpp
Node* mid = middle(head);

cout << mid->data;
```

Output:

```text
30
```

### Insert 25 at position 3

```cpp
insertAtPosition(head, 3, 25);
```

Now:

```text
10 -> 20 -> 25 -> 30 -> 40 -> 50
```

### Delete position 3

```cpp
deleteAtPosition(head, 3);
```

Now:

```text
10 -> 20 -> 30 -> 40 -> 50
```

---

# Part 14: Complexity Cheat Sheet

| Operation | Time | Extra Space |
|---|---:|---:|
| Traverse | O(n) | O(1) |
| Find length | O(n) | O(1) |
| Find node at k | O(k) | O(1) |
| Search | O(n) | O(1) |
| Count occurrences | O(n) | O(1) |
| Insert beginning | O(1) | O(1) |
| Insert after known node | O(1) | O(1) |
| Insert before by searching | O(n) | O(1) |
| Insert at position | O(n) | O(1) |
| Insert at end | O(n) | O(1) |
| Delete beginning | O(1) | O(1) |
| Delete specific position | O(n) | O(1) |
| Delete end | O(n) | O(1) |
| Middle — two pointer | O(n) | O(1) |
| Circular check | O(n) | O(1) |
| Remove every K-th | O(n) | O(1) |
| Delete complete list | O(n) | O(1) iterative |

---

# Part 15: What You Should Learn in Order

A good learning order is:

```text
Linked List
    |
    +-- Node
    |
    +-- Head / Tail
    |
    +-- next pointer
    |
    +-- Traversal
    |
    +-- Length
    |
    +-- Search
    |
    +-- Access by position
    |
    +-- Insertion
    |      |
    |      +-- Beginning
    |      +-- After node
    |      +-- Before node
    |      +-- Specific position
    |      +-- End
    |
    +-- Deletion
    |      |
    |      +-- Beginning
    |      +-- Specific position
    |      +-- End
    |
    +-- Middle Node
    |      |
    |      +-- Two-pass
    |      +-- Slow/Fast pointer
    |
    +-- Circular Linked List
    |
    +-- Remove Every K-th Node
    |
    +-- Delete Entire List
    |
    +-- Pointer Patterns
           |
           +-- Current
           +-- Previous + Current
           +-- Slow + Fast
```

---

# Part 16: Interview Thinking Checklist

When you receive a linked-list problem, don't immediately start coding.

First ask:

### Step 1 — What type of linked list?

```text
Singly?
Doubly?
Circular?
```

### Step 2 — What does the problem require?

```text
Search?
Insert?
Delete?
Count?
Reverse?
Middle?
Cycle?
```

### Step 3 — Which pointer pattern?

```text
Simple traversal
        ↓
prev + curr
        ↓
slow + fast
        ↓
other pointer technique
```

### Step 4 — Check edge cases

Always consider:

```text
1. Empty list
2. One node
3. Two nodes
4. Target is head
5. Target is tail
6. Target doesn't exist
7. Position is invalid
8. k <= 0
9. Even number of nodes
10. Circular list
```

### Step 5 — Protect your pointers

Before deleting:

```cpp
Node* nextNode = curr->next;
```

Before changing links, understand:

```text
previous -> current -> next
```

After deletion:

```text
previous -> next
```

---

# Part 17: Most Important Pointer Visualizations

## Insert

Before:

```text
A -> B
```

Insert X:

```text
A -> X -> B
```

Code:

```cpp
X->next = A->next;
A->next = X;
```

---

## Delete

Before:

```text
A -> X -> B
```

After:

```text
A -> B
```

Code:

```cpp
A->next = X->next;
delete X;
```

---

## Move

```cpp
curr = curr->next;
```

means:

```text
curr
 |
 v
10 -> 20 -> 30
       ^
       |
      new curr
```

---

## Slow/Fast

```text
10 -> 20 -> 30 -> 40 -> 50
 ^                   ^
 |                   |
slow                fast
```

Then:

```text
slow -> 20
fast -> 40
```

Then:

```text
slow -> 30
fast -> 50
```

Therefore `slow` reaches the middle.

---

# Part 18: Final Mental Model

A linked list is mainly about **nodes and connections**.

Think of it like this:

```text
Node

+---------+----------+
|  data   |   next   |
+---------+----------+
              |
              v
          next node
```

The entire list:

```text
head
 |
 v
+----+------+     +----+------+     +----+------+
| 10 | next | --> | 20 | next | --> | 30 | NULL |
+----+------+     +----+------+     +----+------+
```

Most problems are solved by changing these connections.

For example:

```text
Insert:

A -> B

A -> X -> B
```

```text
Delete:

A -> X -> B

A -> B
```

```text
Middle:

slow = 1 step
fast = 2 steps
```

```text
Delete every K-th:

1 -> 2 -> 3 -> 4 -> 5 -> 6
     X         X         X

1 -> 3 -> 5
```

The key skill is therefore not memorizing code.

> **Understand where each pointer is, where it should move, and which link needs to change.**

---

# বাংলা অংশ

# Linked List কী?

Linked List হলো একটি linear data structure যেখানে প্রতিটি element একটি **node** হিসেবে থাকে।

প্রতিটি node-এর মধ্যে থাকে:

```text
data
next
```

উদাহরণ:

```text
10 -> 20 -> 30 -> 40 -> NULL
```

এখানে:

```text
10 = প্রথম node
20 = দ্বিতীয় node
30 = তৃতীয় node
40 = শেষ node
```

প্রথম node-কে বলা হয়:

```text
head
```

শেষ node-এর:

```text
next = NULL
```

---

# 1. Node কীভাবে তৈরি হয়?

C++:

```cpp
struct Node {
    int data;
    Node* next;

    Node(int value) {
        data = value;
        next = nullptr;
    }
};
```

এখানে:

```cpp
Node* node = new Node(10);
```

মানে একটি node তৈরি হলো:

```text
+------+-------+
|  10  | NULL  |
+------+-------+
```

---

# 2. Linked List কেন ব্যবহার করি?

Array:

```text
10 20 30 40
```

মাঝখানে নতুন value insert করলে shifting লাগতে পারে।

Linked List:

```text
10 -> 20 -> 30
```

এখানে নতুন node-এর pointer change করলেই হয়:

```text
10 -> 20 -> 25 -> 30
```

তাই linked list-এর মূল সুবিধা:

> **Pointer পরিবর্তন করে insertion/deletion সহজে করা যায়।**

তবে random access নেই।

Array:

```cpp
arr[100]
```

সরাসরি access করা যায়।

Linked List-এ 100তম node পেতে শুরু থেকে যেতে হবে।

---

# 3. Traversal

Traversal মানে head থেকে এক এক করে সব node visit করা।

```cpp
Node* curr = head;

while (curr != nullptr) {
    cout << curr->data << " ";
    curr = curr->next;
}
```

মূল চিন্তা:

```text
current node
     |
     v
next node
     |
     v
next node
```

---

# 4. Length

List:

```text
10 -> 20 -> 30 -> 40
```

Length:

```text
4
```

প্রতিটি node visit করে:

```cpp
count++;
```

তারপর:

```cpp
curr = curr->next;
```

Complexity:

```text
O(n) time
O(1) space
```

---

# 5. Node at Given Position

List:

```text
10 -> 20 -> 30 -> 40 -> 50
```

Position:

```text
3
```

Answer:

```text
30
```

১-based position হলে:

```text
1 -> 10
2 -> 20
3 -> 30
```

`k` position-এ যেতে প্রায় `k-1` বার move করতে হয়।

---

# 6. Count Occurrences

List:

```text
1 -> 2 -> 1 -> 2 -> 1 -> 3 -> 1
```

`key = 1`

প্রতিটি node check:

```cpp
if (curr->data == key)
    count++;
```

Answer:

```text
4
```

---

# 7. Insertion

Insertion-এর মূল concept:

```text
পুরোনো connection
A -> B
```

নতুন node `X` দিলে:

```text
A -> X -> B
```

Pointer:

```cpp
X->next = A->next;
A->next = X;
```

---

## Beginning-এ Insert

Before:

```text
10 -> 20 -> 30
```

Insert `5`:

```text
5 -> 10 -> 20 -> 30
```

Code:

```cpp
newNode->next = head;
head = newNode;
```

এটি খুব গুরুত্বপূর্ণ কারণ:

```text
head change হচ্ছে
```

---

## After a Given Node

Before:

```text
10 -> 20 -> 30
```

20-এর পরে 25:

```text
10 -> 20 -> 25 -> 30
```

Pointer:

```cpp
newNode->next = curr->next;
curr->next = newNode;
```

---

## Before a Given Node

Before:

```text
10 -> 20 -> 30
```

20-এর আগে 15:

```text
10 -> 15 -> 20 -> 30
```

এখানে `previous` node দরকার:

```text
previous -> current
```

এটাকে করতে হবে:

```text
previous -> newNode -> current
```

---

## Specific Position

```text
10 -> 20 -> 30 -> 40
```

Position 3-এ `25`:

```text
10 -> 20 -> 25 -> 30 -> 40
```

Position `3` হলে position `2` পর্যন্ত যেতে হবে।

---

## End-এ Insert

```text
10 -> 20 -> 30
```

Insert 40:

```text
10 -> 20 -> 30 -> 40
```

শেষ node খুঁজতে:

```cpp
curr->next == nullptr
```

---

# 8. Deletion

Deletion-এর মূল idea:

```text
A -> X -> B
```

`X` delete করলে:

```text
A -> B
```

Code:

```cpp
A->next = X->next;
delete X;
```

---

## Beginning Delete

```text
10 -> 20 -> 30
```

Delete 10:

```text
20 -> 30
```

Code:

```cpp
Node* temp = head;
head = head->next;
delete temp;
```

---

## Specific Position Delete

```text
10 -> 20 -> 30 -> 40
```

Delete position 3:

```text
10 -> 20 -> 40
```

এখানে:

```text
previous = 20
current = 30
next = 40
```

তাই:

```cpp
previous->next = current->next;
```

---

## End Delete

```text
10 -> 20 -> 30
```

30 delete:

```text
10 -> 20
```

এখানে `second-last` node দরকার।

```text
10 -> 20 -> 30
     ^
     |
 second-last
```

তার:

```cpp
next = nullptr;
```

করতে হবে।

---

# 9. Middle Node

Odd:

```text
10 -> 20 -> 30 -> 40 -> 50
              ^
            middle
```

Even:

```text
10 -> 20 -> 30 -> 40 -> 50 -> 60
              ^      ^
            middle middle
```

দ্বিতীয় middle return করলে:

```text
40
```

---

# 10. Slow and Fast Pointer

এটি খুব important interview technique।

```text
slow = 1 step
fast = 2 steps
```

Example:

```text
10 -> 20 -> 30 -> 40 -> 50
```

শেষে:

```text
slow -> 30
fast -> 50
```

তাই:

```cpp
while (fast != nullptr && fast->next != nullptr) {
    slow = slow->next;
    fast = fast->next->next;
}
```

Middle বের করার জন্য:

```text
Time: O(n)
Space: O(1)
```

---

# 11. Circular Linked List

Normal:

```text
10 -> 20 -> 30 -> NULL
```

Circular:

```text
10 -> 20 -> 30
^            |
|____________|
```

শেষ node-এর:

```cpp
last->next = head;
```

---

# 12. Circular Check

যদি traversal করতে করতে:

```cpp
curr->next == head
```

হয়, তাহলে circular।

যদি:

```cpp
curr == nullptr
```

হয়, তাহলে circular নয়।

---

# 13. Remove Every K-th Node

Example:

```text
1 -> 2 -> 3 -> 4 -> 5 -> 6
```

`k = 2`

Delete:

```text
2, 4, 6
```

Result:

```text
1 -> 3 -> 5
```

মূল চিন্তা:

```text
position % k == 0
```

হলে node delete করতে হবে।

এখানে `prev` এবং `curr` ব্যবহার করা সবচেয়ে গুরুত্বপূর্ণ।

---

# 14. Entire Linked List Delete

List:

```text
10 -> 20 -> 30 -> NULL
```

প্রতিটি node delete করতে হবে।

সবচেয়ে গুরুত্বপূর্ণ:

> **Current node delete করার আগে next node-এর address save করতে হবে।**

```cpp
Node* nextNode = curr->next;

delete curr;

curr = nextNode;
```

কারণ:

```cpp
delete curr;
```

করার পর:

```cpp
curr->next
```

ব্যবহার করা unsafe।

---

# 15. সবচেয়ে গুরুত্বপূর্ণ Linked List Patterns

## Pattern 1 — Simple Traversal

ব্যবহার হয়:

```text
Length
Search
Count
Print
```

```cpp
while (curr != nullptr) {
    // work
    curr = curr->next;
}
```

---

## Pattern 2 — Previous + Current

ব্যবহার হয়:

```text
Delete
Insert Before
Remove K-th
```

Visual:

```text
prev -> curr -> next
```

---

## Pattern 3 — Slow + Fast

ব্যবহার হয়:

```text
Middle Node
Cycle Detection
```

```text
slow = 1 step
fast = 2 steps
```

---

## Pattern 4 — Save Next Before Delete

সবসময়:

```cpp
Node* nextNode = curr->next;
delete curr;
curr = nextNode;
```

---

# 16. Edge Cases

Linked List problem solve করার সময় সবসময় এগুলো check করবে:

```text
1. Empty list
2. One node
3. Two nodes
4. Head target
5. Tail target
6. Target doesn't exist
7. Invalid position
8. k <= 0
9. Even number of nodes
10. Circular list
```

---