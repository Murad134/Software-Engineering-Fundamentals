# DSA Interview Preparation — LeetCode / NeetCode

**Language:** C++  
**Level:** Beginner to Intermediate  
**Focus:** Problem Solving, Algorithms & Data Structures

## Table of Contents

1. [Two Sum](#1-two-sum)
2. [Top K Frequent Elements](#2-top-k-frequent-elements)
3. [Longest Consecutive Sequence](#3-longest-consecutive-sequence)
4. [Contains Duplicate](#4-contains-duplicate)
5. [Valid Palindrome](#5-valid-palindrome)
6. [Longest Substring Without Repeating Characters](#6-longest-substring-without-repeating-characters)
7. [Longest Repeating Character Replacement](#7-longest-repeating-character-replacement)
8. [Permutation in String](#8-permutation-in-string)
9. [Remove Nth Node From End of List](#9-remove-nth-node-from-end-of-list)
10. [Combination Sum](#10-combination-sum)
11. [Permutations](#11-permutations)
12. [Subsets](#12-subsets)
13. [Kth Largest Element in an Array](#13-kth-largest-element-in-an-array)
14. [Maximum Subarray](#14-maximum-subarray)
15. [Sum of Two Integers](#15-sum-of-two-integers)
16. [Counting Bits](#16-counting-bits)
17. [Number of 1 Bits](#17-number-of-1-bits)

---

# 1. Two Sum

**Difficulty:** Easy  
**Topics:** Array, Hash Map

### Problem

Given an integer array `nums` and an integer `target`, return the indices of two numbers whose sum equals the target.

- Each input has exactly one valid pair.
- Both indices must be different.
- Return the smaller index first.

**Example:**

```text
Input:
nums = [3,4,5,6]
target = 7

Output:
[0,1]
```

### Approach: Hash Map

1. Create an `unordered_map` to store numbers and their indices.
2. Traverse the array.
3. Calculate `complement = target - nums[i]`.
4. Check whether the complement exists in the map.
5. If found, return `{mp[complement], i}`.
6. Otherwise, store the current number and index.

### C++ Solution

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        unordered_map<int, int> mp;

        for (int i = 0; i < nums.size(); i++) {
            int complement = target - nums[i];

            if (mp.find(complement) != mp.end()) {
                return {mp[complement], i};
            }

            mp[nums[i]] = i;
        }

        return {};
    }
};
```

**Complexity:**
- Time: `O(n)` average
- Space: `O(n)`

---

# 2. Top K Frequent Elements

**Difficulty:** Medium  
**Topics:** Array, Hash Map, Bucket Sort

### Problem

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements.

The answer is guaranteed to be unique. You may return the output in any order.

**Example:**

```text
Input:
nums = [1,2,2,3,3,3]
k = 2

Output:
[2,3]
```

### Approach: Hash Map + Bucket Sort

1. Count the frequency of each number using `unordered_map`.
2. Create a 2D vector `bucket` of size `n + 1`.
3. Store each number in the bucket corresponding to its frequency.
4. Traverse buckets from highest frequency to lowest.
5. Collect elements until `k` elements are found.
6. Return the answer.

### C++ Solution

```cpp
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> freq;

        for (int num : nums) {
            freq[num]++;
        }

        vector<vector<int>> bucket(nums.size() + 1);

        for (auto& it : freq) {
            bucket[it.second].push_back(it.first);
        }

        vector<int> ans;

        for (int i = nums.size(); i >= 1; i--) {
            for (int num : bucket[i]) {
                ans.push_back(num);

                if (ans.size() == k) {
                    return ans;
                }
            }
        }

        return ans;
    }
};
```

**Complexity:**
- Time: `O(n)`
- Space: `O(n)`

---

# 3. Longest Consecutive Sequence

**Difficulty:** Medium  
**Topics:** Array, Hash Set

### Problem

Given an unsorted integer array `nums`, return the length of the longest consecutive sequence.

A consecutive sequence contains numbers where each number is exactly one greater than the previous number.

The algorithm must run in `O(n)` time.

**Example:**

```text
Input:
nums = [2,20,4,10,3,4,5]

Output:
4

Explanation:
[2,3,4,5] is the longest consecutive sequence.
```

### Approach: Hash Set

1. Insert all elements into an `unordered_set`.
2. Traverse the set.
3. Check whether `num - 1` exists.
4. If it does not exist, the current number is the starting point.
5. Count consecutive numbers using `num + 1`.
6. Update the maximum sequence length.

### C++ Solution

```cpp
class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        unordered_set<int> st(nums.begin(), nums.end());

        int maxLen = 0;

        for (int num : st) {
            if (st.find(num - 1) == st.end()) {
                int current = num;
                int len = 1;

                while (st.find(current + 1) != st.end()) {
                    current++;
                    len++;
                }

                maxLen = max(maxLen, len);
            }
        }

        return maxLen;
    }
};
```

**Complexity:**
- Time: `O(n)` average
- Space: `O(n)`

---

# 4. Contains Duplicate

**Difficulty:** Easy  
**Topics:** Array, Sorting, Hash Set

### Problem

Given an integer array `nums`, return `true` if any value appears more than once. Otherwise, return `false`.

**Example 1:**

```text
Input: nums = [1,2,3,3]
Output: true
```

**Example 2:**

```text
Input: nums = [1,2,3,4]
Output: false
```

### Approach: Sorting

1. Sort the array in ascending order.
2. Traverse the array from index `1`.
3. Compare the current element with the previous element.
4. If both are equal, return `true`.
5. Otherwise, return `false` after completing the loop.

### C++ Solution

```cpp
class Solution {
public:
    bool hasDuplicate(vector<int>& nums) {
        sort(nums.begin(), nums.end());

        int n = nums.size();

        for (int i = 1; i < n; i++) {
            if (nums[i] == nums[i - 1]) {
                return true;
            }
        }

        return false;
    }
};
```

**Complexity:**
- Time: `O(n log n)`
- Space: Typically `O(log n)` auxiliary stack space.

---

# 5. Valid Palindrome

**Difficulty:** Easy  
**Topics:** String, Two Pointers

### Problem

Given a string `s`, return `true` if it is a palindrome; otherwise, return `false`.

Conditions:
- Ignore uppercase and lowercase differences.
- Ignore all non-alphanumeric characters.
- Consider only letters and digits.

**Example:**

```text
Input:
s = "Was it a car or a cat I saw?"

Output:
true
```

### Approach: String Cleaning + Two Pointers

1. Remove all non-alphanumeric characters.
2. Convert the remaining characters to lowercase.
3. Initialize `left = 0` and `right = n - 1`.
4. Compare characters at both pointers.
5. If they are different, return `false`.
6. Move `left` forward and `right` backward.
7. If all characters match, return `true`.

### C++ Solution

```cpp
class Solution {
public:
    bool isPalindrome(string s) {
        s.erase(
            remove_if(s.begin(), s.end(),
                [](char c) {
                    return !isalnum((unsigned char)c);
                }),
            s.end()
        );

        transform(
            s.begin(), s.end(),
            s.begin(),
            [](unsigned char c) {
                return tolower(c);
            }
        );

        int n = s.length();

        for (int i = 0; i < n / 2; i++) {
            if (s[i] != s[n - i - 1]) {
                return false;
            }
        }

        return true;
    }
};
```

**Complexity:**
- Time: `O(n)`
- Auxiliary Space: `O(1)` excluding the modified string.

---

# 6. Longest Substring Without Repeating Characters

**Difficulty:** Medium  
**Topics:** String, Sliding Window, Hashing

### Problem

Given a string `s`, find the length of the longest substring without duplicate characters.

**Example 1:**

```text
Input: s = "zxyzxyz"
Output: 3

Explanation: "xyz" is the longest substring.
```

**Example 2:**

```text
Input: s = "xxxx"
Output: 1
```

### Approach: Sliding Window + Hash Array

1. Create a hash array of size `256`, initialized with `-1`.
2. Initialize `left = 0`.
3. Traverse the string using the `right` pointer.
4. If the current character appeared inside the current window, move `left` to `lastIndex + 1`.
5. Update the character's latest index.
6. Calculate the window length: `right - left + 1`.
7. Update the maximum length.

### C++ Solution

```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        int n = s.size();
        int maxLen = 0;

        vector<int> hash(256, -1);

        int left = 0;

        for (int right = 0; right < n; right++) {

            unsigned char c = s[right];

            if (hash[c] >= left) {
                left = hash[c] + 1;
            }

            hash[c] = right;

            maxLen = max(maxLen, right - left + 1);
        }

        return maxLen;
    }
};
```

**Complexity:**
- Time: `O(n)`
- Space: `O(1)` fixed-size array.

---

# 7. Longest Repeating Character Replacement

**Difficulty:** Medium  
**Topics:** String, Sliding Window, Hashing

### Problem

Given a string `s` containing only uppercase English letters and an integer `k`, you can replace at most `k` characters.

Return the length of the longest substring containing only one distinct character after replacement.

**Example:**

```text
Input:
s = "XYYX"
k = 2

Output:
4
```

### Approach: Sliding Window + Frequency Array

1. Create a frequency array of size `26`.
2. Initialize `left = 0`, `maxFreq = 0`, and `maxLen = 0`.
3. Traverse the string using `right`.
4. Update the current character's frequency.
5. Maintain the maximum character frequency.
6. Calculate replacements: `windowSize - maxFreq`.
7. If replacements exceed `k`, shrink the window from the left.
8. Update the maximum window length.

### C++ Solution

```cpp
class Solution {
public:
    int characterReplacement(string s, int k) {
        vector<int> freq(26, 0);

        int left = 0;
        int maxFreq = 0;
        int maxLen = 0;

        for (int right = 0; right < s.size(); right++) {

            freq[s[right] - 'A']++;

            maxFreq = max(
                maxFreq,
                freq[s[right] - 'A']
            );

            int windowSize = right - left + 1;

            if (windowSize - maxFreq > k) {
                freq[s[left] - 'A']--;
                left++;
            }

            maxLen = max(
                maxLen,
                right - left + 1
            );
        }

        return maxLen;
    }
};
```

**Complexity:**
- Time: `O(n)`
- Space: `O(1)`

---

# 8. Permutation in String

**Difficulty:** Medium  
**Topics:** String, Sliding Window, Hashing

### Problem

Given two strings `s1` and `s2`, return `true` if `s2` contains a permutation of `s1`.

A permutation means both strings have the same character frequencies, but their order can be different.

**Example 1:**

```text
Input:
s1 = "abc"
s2 = "lecabee"

Output:
true

Explanation:
"cab" is a permutation of "abc".
```

**Example 2:**

```text
Input:
s1 = "abc"
s2 = "lecaabee"

Output:
false
```

### Approach: Fixed-Size Sliding Window

1. If `s1.size() > s2.size()`, return `false`.
2. Create two frequency arrays of size `26`.
3. Store the character frequencies of `s1`.
4. Initialize a window of size `s1.length()` in `s2`.
5. Compare both frequency arrays.
6. Slide the window:
   - Remove the outgoing character.
   - Add the incoming character.
7. If both arrays match, return `true`.

### C++ Solution

```cpp
class Solution {
public:
    bool checkInclusion(string s1, string s2) {
        int n = s1.size();
        int m = s2.size();

        if (n > m) {
            return false;
        }

        vector<int> freq1(26, 0);
        vector<int> freq2(26, 0);

        for (char c : s1) {
            freq1[c - 'a']++;
        }

        for (int i = 0; i < n; i++) {
            freq2[s2[i] - 'a']++;
        }

        if (freq1 == freq2) {
            return true;
        }

        for (int i = n; i < m; i++) {

            freq2[s2[i] - 'a']++;

            freq2[s2[i - n] - 'a']--;

            if (freq1 == freq2) {
                return true;
            }
        }

        return false;
    }
};
```

**Complexity:**
- Time: `O(n + m)`
- Space: `O(1)`

---

# 9. Remove Nth Node From End of List

**Difficulty:** Medium  
**Topics:** Linked List, Two Pointers

### Problem

Given the head of a linked list and an integer `n`, remove the nth node from the end of the list and return the updated head.

**Example 1:**

```text
Input:
head = [1,2,3,4]
n = 2

Output:
[1,2,4]
```

**Example 2:**

```text
Input:
head = [5]
n = 1

Output:
[]
```

### Approach: Fast & Slow Pointers

1. Create a dummy node pointing to `head`.
2. Initialize `fast` and `slow` at the dummy node.
3. Move `fast` forward by `n + 1` positions.
4. Move both pointers until `fast` becomes `nullptr`.
5. Now `slow` points to the node before the target node.
6. Remove the target node.
7. Return `dummy.next`.

### C++ Solution

```cpp
class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int n) {
        ListNode dummy(0);
        dummy.next = head;

        ListNode* slow = &dummy;
        ListNode* fast = &dummy;

        for (int i = 0; i <= n; i++) {
            fast = fast->next;
        }

        while (fast != nullptr) {
            slow = slow->next;
            fast = fast->next;
        }

        ListNode* temp = slow->next;

        slow->next = slow->next->next;

        delete temp;

        return dummy.next;
    }
};
```

**Complexity:**
- Time: `O(n)` where `n` is the number of nodes.
- Space: `O(1)`

---

# 10. Combination Sum

**Difficulty:** Medium  
**Topics:** Array, Backtracking, Recursion

### Problem

Given an array of distinct integers `nums` and a target integer `target`, return all unique combinations where the chosen numbers sum to the target.

The same number may be chosen unlimited times.

**Example:**

```text
Input:
nums = [2,5,6,9]
target = 9

Output:
[[2,2,5],[9]]
```

### Approach: Backtracking

1. Create a recursive function with `index`, `target`, and `current`.
2. If `target == 0`, store the current combination.
3. If `target < 0` or all elements are processed, return.
4. Pick the current element and stay at the same index.
5. Backtrack by removing the last element.
6. Skip the current element and move to the next index.
7. Return all valid combinations.

### C++ Solution

```cpp
class Solution {
public:
    vector<vector<int>> ans;
    vector<int> current;

    void solve(int index, int target, vector<int>& nums) {

        if (target == 0) {
            ans.push_back(current);
            return;
        }

        if (index == nums.size() || target < 0) {
            return;
        }

        // Pick current element
        current.push_back(nums[index]);

        solve(index, target - nums[index], nums);

        current.pop_back();

        // Skip current element
        solve(index + 1, target, nums);
    }

    vector<vector<int>> combinationSum(
        vector<int>& nums,
        int target
    ) {
        solve(0, target, nums);

        return ans;
    }
};
```

**Complexity:**
- Time: Exponential, depending on the number of combinations and search paths.
- Auxiliary Space: `O(target / min(nums))` recursion depth for positive candidates.

---

# 11. Permutations

**Difficulty:** Medium  
**Topics:** Array, Backtracking, Recursion

### Problem

Given an array of unique integers `nums`, return all possible permutations.

**Example:**

```text
Input:
nums = [1,2,3]

Output:
[
 [1,2,3],
 [1,3,2],
 [2,1,3],
 [2,3,1],
 [3,1,2],
 [3,2,1]
]
```

### Approach: Backtracking + Used Array

1. Create an empty `current` vector.
2. Create a `used` array to track selected elements.
3. Traverse all elements.
4. If an element is already used, skip it.
5. Otherwise, add it to the current permutation.
6. Recursively generate the remaining permutations.
7. Backtrack by removing the last element and marking it unused.
8. Store the permutation when its size equals `nums.size()`.

### C++ Solution

```cpp
class Solution {
public:
    vector<vector<int>> ans;

    void solve(
        vector<int>& nums,
        vector<int>& current,
        vector<bool>& used
    ) {
        if (current.size() == nums.size()) {
            ans.push_back(current);
            return;
        }

        for (int i = 0; i < nums.size(); i++) {

            if (used[i]) {
                continue;
            }

            used[i] = true;
            current.push_back(nums[i]);

            solve(nums, current, used);

            current.pop_back();
            used[i] = false;
        }
    }

    vector<vector<int>> permute(vector<int>& nums) {
        vector<int> current;
        vector<bool> used(nums.size(), false);

        solve(nums, current, used);

        return ans;
    }
};
```

**Complexity:**
- Time: `O(n × n!)`
- Auxiliary Space: `O(n)`, excluding output.

---

# 12. Subsets

**Difficulty:** Medium  
**Topics:** Array, Backtracking, Recursion

### Problem

Given an array of unique integers `nums`, return all possible subsets.

The result must not contain duplicate subsets.

**Example:**

```text
Input:
nums = [1,2,3]

Output:
[
 [],
 [1],
 [2],
 [1,2],
 [3],
 [1,3],
 [2,3],
 [1,2,3]
]
```

### Approach: Backtracking

1. Create an empty `current` vector.
2. Start recursion from index `0`.
3. Store the current subset in the answer at every recursive call.
4. Traverse the remaining elements.
5. Add an element to the current subset.
6. Recursively explore the next index.
7. Remove the last element using backtracking.
8. Return all subsets.

### C++ Solution

```cpp
class Solution {
public:
    vector<vector<int>> ans;

    void solve(
        int index,
        vector<int>& nums,
        vector<int>& current
    ) {
        ans.push_back(current);

        for (int i = index; i < nums.size(); i++) {

            current.push_back(nums[i]);

            solve(i + 1, nums, current);

            current.pop_back();
        }
    }

    vector<vector<int>> subsets(vector<int>& nums) {
        vector<int> current;

        solve(0, nums, current);

        return ans;
    }
};
```

**Complexity:**
- Time: `O(n × 2^n)`
- Auxiliary Space: `O(n)`, excluding output.

---

# 13. Kth Largest Element in an Array

**Difficulty:** Medium  
**Topics:** Array, Heap, Priority Queue

### Problem

Given an unsorted integer array `nums` and an integer `k`, return the kth largest element.

Duplicate values are counted.

**Example 1:**

```text
Input:
nums = [2,3,1,5,4]
k = 2

Output:
4
```

**Example 2:**

```text
Input:
nums = [2,3,1,1,5,5,4]
k = 3

Output:
4
```

### Approach: Min Heap

1. Create a min heap using `priority_queue`.
2. Insert each array element into the heap.
3. If heap size exceeds `k`, remove the smallest element.
4. After processing all elements, the heap contains the `k` largest elements.
5. The top element is the kth largest element.
6. Return `pq.top()`.

### C++ Solution

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {

        priority_queue<
            int,
            vector<int>,
            greater<int>
        > pq;

        for (int num : nums) {

            pq.push(num);

            if (pq.size() > k) {
                pq.pop();
            }
        }

        return pq.top();
    }
};
```

**Complexity:**
- Time: `O(n log k)`
- Space: `O(k)`

---

# 14. Maximum Subarray

**Difficulty:** Medium  
**Topics:** Array, Dynamic Programming, Kadane's Algorithm

### Problem

Given an integer array `nums`, find the contiguous subarray with the largest sum and return that sum.

A subarray must contain at least one element.

**Example:**

```text
Input:
nums = [2,-3,4,-2,2,1,-1,4]

Output:
8

Explanation:
[4,-2,2,1,-1,4] has the maximum sum.
```

### Approach: Kadane's Algorithm

1. Initialize `currentSum` and `maxSum` with the first element.
2. Traverse the array from index `1`.
3. Decide whether to extend the previous subarray or start a new one.
4. Update `currentSum`:

   `currentSum = max(nums[i], currentSum + nums[i])`

5. Update `maxSum`.
6. Return `maxSum`.

### C++ Solution

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {

        int currentSum = nums[0];
        int maxSum = nums[0];

        for (int i = 1; i < nums.size(); i++) {

            currentSum = max(
                nums[i],
                currentSum + nums[i]
            );

            maxSum = max(maxSum, currentSum);
        }

        return maxSum;
    }
};
```

**Complexity:**
- Time: `O(n)`
- Space: `O(1)`

---

# 15. Sum of Two Integers

**Difficulty:** Medium  
**Topics:** Bit Manipulation, XOR, AND

### Problem

Given two integers `a` and `b`, return their sum without using the `+` and `-` operators.

**Example 1:**

```text
Input:
a = 1
b = 1

Output:
2
```

**Example 2:**

```text
Input:
a = 4
b = 7

Output:
11
```

### Approach: Bit Manipulation

1. Use XOR (`^`) to calculate the sum without carry.
2. Use AND (`&`) to identify carry bits.
3. Left shift the carry using `<< 1`.
4. Update `a` with the XOR result.
5. Update `b` with the carry.
6. Repeat until `b == 0`.
7. Return `a`.

**Important Operations:**

| Operator | Purpose |
|---|---|
| `^` | XOR: Addition without carry |
| `&` | AND: Identifies carry bits |
| `<<` | Left shift: Moves carry to next position |

### C++ Solution

```cpp
class Solution {
public:
    int getSum(int a, int b) {

        while (b != 0) {

            int carry = (a & b) << 1;

            a = a ^ b;

            b = carry;
        }

        return a;
    }
};
```

**Complexity:**
- Time: `O(1)` for fixed-width 32-bit integers.
- Space: `O(1)`

---

# 16. Counting Bits

**Difficulty:** Easy  
**Topics:** Dynamic Programming, Bit Manipulation

### Problem

Given an integer `n`, count the number of set bits (`1`s) in the binary representation of every number from `0` to `n`.

Return an array `output` where `output[i]` represents the number of `1` bits in the binary representation of `i`.

**Example:**

```text
Input:
n = 4

Output:
[0,1,1,2,1]
```

**Explanation:**

```text
0 = 000 → 0
1 = 001 → 1
2 = 010 → 1
3 = 011 → 2
4 = 100 → 1
```

### Approach: Dynamic Programming + Bit Manipulation

1. Create a DP array of size `n + 1`.
2. Initialize `dp[0] = 0`.
3. Traverse from `1` to `n`.
4. Apply the recurrence:

   `dp[i] = dp[i >> 1] + (i & 1)`

5. `i >> 1` removes the last binary bit.
6. `i & 1` checks whether the last bit is `1`.
7. Return the DP array.

### C++ Solution

```cpp
class Solution {
public:
    vector<int> countBits(int n) {

        vector<int> dp(n + 1, 0);

        for (int i = 1; i <= n; i++) {

            dp[i] = dp[i >> 1] + (i & 1);
        }

        return dp;
    }
};
```

**Complexity:**
- Time: `O(n)`
- Space: `O(n)`

---

# 17. Number of 1 Bits

**Difficulty:** Easy  
**Topics:** Bit Manipulation, Brian Kernighan's Algorithm

### Problem

Given an unsigned 32-bit integer `n`, return the number of `1` bits in its binary representation.

**Example 1:**

```text
Input:
n = 23

Binary:
10111

Output:
4
```

**Example 2:**

```text
Input:
n = 2147483645

Output:
30
```

### Approach: Brian Kernighan's Algorithm

1. Initialize a counter `cnt = 0`.
2. Run a loop while `n != 0`.
3. Use `n & (n - 1)` to remove the rightmost set bit.
4. Increment the counter.
5. Repeat until all set bits are removed.
6. Return `cnt`.

**Key Concept:**

```cpp
n = n & (n - 1);
```

This operation removes the rightmost `1` bit from the binary representation.

### C++ Solution

```cpp
class Solution {
public:
    int hammingWeight(uint32_t n) {

        int cnt = 0;

        while (n) {

            n &= (n - 1);

            cnt++;
        }

        return cnt;
    }
};
```

**Complexity:**
- Time: `O(k)`, where `k` is the number of set bits; worst case `O(32)`.
- Space: `O(1)`

---

# Final Revision — Important DSA Patterns

Understanding the problem-solving pattern is more important than memorizing individual solutions.

| Pattern / Technique | Related Problems |
|---|---|
| Hash Map | Two Sum, Top K Frequent Elements |
| Hash Set | Longest Consecutive Sequence |
| Sorting | Contains Duplicate |
| Two Pointers | Valid Palindrome, Remove Nth Node |
| Sliding Window | Longest Substring, Character Replacement, Permutation in String |
| Backtracking | Combination Sum, Permutations, Subsets |
| Heap / Priority Queue | Kth Largest Element |
| Dynamic Programming | Counting Bits, Maximum Subarray |
| Kadane's Algorithm | Maximum Subarray |
| Bit Manipulation | Sum of Two Integers, Counting Bits, Number of 1 Bits |

## Time Complexity Cheat Sheet

| Complexity | Name | Example |
|---|---|---|
| `O(1)` | Constant | Array index access |
| `O(log n)` | Logarithmic | Binary Search |
| `O(n)` | Linear | Two Sum |
| `O(n log n)` | Linearithmic | Sorting |
| `O(n²)` | Quadratic | Nested loops |
| `O(2^n)` | Exponential | Subsets |
| `O(n!)` | Factorial | Permutations |

## Recommended Learning Order

1. **Array & Hashing:** Maps, Sets, Frequency Counting
2. **Two Pointers:** Left and Right Pointers
3. **Sliding Window:** Fixed-Size and Variable-Size Windows
4. **Linked List:** Pointer Manipulation
5. **Recursion & Backtracking:** Decision Trees and Recursive Calls
6. **Heap:** Min Heap, Max Heap, Priority Queue
7. **Dynamic Programming:** State Transitions and Recurrence Relations
8. **Bit Manipulation:** XOR, AND, OR, Shifts, Set Bits
