# Binary Search

## 1. What is Binary Search?

**Binary Search** is a searching algorithm used to find an element's position in a **sorted array**.

Instead of checking every element one by one, it checks the middle element and eliminates half of the remaining search space in each step.

> **Core Idea:** Check Middle → Compare → Go Left/Right → Repeat.

### Important Condition

Binary Search works only on sorted data.

```text
Sorted Array:
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

---

## 2. How Binary Search Works

Suppose:

```text
Array = [1, 2, 3, 4, 5, 6, 7, 8, 9]
Target = 7
```

Initially:

```text
low = 0
high = 8
```

Calculate the middle index:

```text
mid = low + (high - low) / 2
mid = 4

arr[mid] = 5
```

Compare:

```text
Target = 7
Middle = 5
```

Since `7 > 5`, search the right half.

```text
low = mid + 1
```

Repeat the process until:

```text
arr[mid] == target
```

Target found at index `6`.

### Remember

```text
target == arr[mid]  → Found
target < arr[mid]   → Search Left
target > arr[mid]   → Search Right
```

---

## 3. Iterative Binary Search

**Approach:** Uses a loop to repeatedly reduce the search space.

### Algorithm

```text
1. Initialize low = 0 and high = n - 1.
2. Repeat while low <= high.
3. Calculate mid.
4. If arr[mid] == target, return mid.
5. If target < arr[mid], update high = mid - 1.
6. Otherwise, update low = mid + 1.
7. If the loop ends, return -1.
```

### Pseudocode

```text
low = 0
high = n - 1

while low <= high:

    mid = low + (high - low) / 2

    if arr[mid] == target:
        return mid

    else if target < arr[mid]:
        high = mid - 1

    else:
        low = mid + 1

return -1
```

---

## 4. Recursive Binary Search

**Approach:** Uses recursion, where the function calls itself to search in the left or right half.

### Algorithm

```text
1. If low > high, return -1.
2. Calculate mid.
3. If arr[mid] == target, return mid.
4. If target < arr[mid], search the left half.
5. Otherwise, search the right half.
```

### Pseudocode

```text
binarySearch(arr, target, low, high):

    if low > high:
        return -1

    mid = low + (high - low) / 2

    if arr[mid] == target:
        return mid

    else if target < arr[mid]:
        return binarySearch(arr, target, low, mid - 1)

    else:
        return binarySearch(arr, target, mid + 1, high)
```

### Recursive Example

```text
Array = [1, 3, 5, 7, 9, 11, 13]
Target = 11
```

**Call 1:**

```text
low = 0, high = 6
mid = 3
arr[mid] = 7
```

Since `11 > 7`, search right half.

```text
binarySearch(arr, 11, 4, 6)
```

**Call 2:**

```text
low = 4, high = 6
mid = 5
arr[mid] = 11
```

Target found at index `5`.

---

## 5. Iterative vs Recursive

| Feature | Iterative | Recursive |
|---|---|---|
| Approach | Loop | Function calls itself |
| Time Complexity | O(log n) | O(log n) |
| Space Complexity | O(1) | O(log n) |
| Extra Memory | Constant | Recursion stack |

---

## 6. Time and Space Complexity

| Case | Time Complexity |
|---|---|
| Best Case | O(1) |
| Average Case | O(log n) |
| Worst Case | O(log n) |

```text
Iterative:
Time  = O(log n)
Space = O(1)

Recursive:
Time  = O(log n)
Space = O(log n)
```

### Why O(log n)?

Because each step eliminates approximately half of the remaining elements.

```text
n → n/2 → n/4 → n/8 → ...
```

---

## 7. Important Edge Cases

- Empty array.
- Array containing only one element.
- Target at the first position.
- Target at the last position.
- Target does not exist.
- Array containing duplicate values.

---

## 8. Interview Quick Revision

- **Requirement:** Array must be sorted.
- **Approach:** Divide and Conquer.
- **Main Variables:** `low`, `high`, `mid`.
- **Best Time:** O(1).
- **Worst Time:** O(log n).
- **Iterative Space:** O(1).
- **Recursive Space:** O(log n).

---

# বাংলা

## Binary Search কী?

**Binary Search** হলো একটি searching algorithm, যা sorted array থেকে নির্দিষ্ট কোনো element-এর অবস্থান খুঁজে বের করতে ব্যবহৃত হয়। এটি প্রতিবার middle element-এর সাথে target-এর তুলনা করে এবং search space-এর প্রায় অর্ধেক বাদ দিয়ে দেয়। এভাবে target পাওয়া পর্যন্ত search চলতে থাকে।