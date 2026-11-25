# C++ Programming Problem Solving – Interview Preparation

A collection of common programming problems solved in C++ for technical interviews and written examinations. This repository covers arrays, strings, number theory, recursion, and basic algorithms.

---

# Part 1: Array Problems

## 1. Find the Second-Largest Distinct Element in an Array (Without Sorting)

### Problem
Find the second-largest distinct element in an array without sorting the array.

### Approach
I use two variables, `largest` and `secondLargest`, initialized with `INT_MIN`. I traverse the array once. If the current element is greater than `largest`, I update `secondLargest` with `largest` and then update `largest`. Otherwise, if the current element is smaller than `largest` but greater than `secondLargest`, I update `secondLargest`. This approach avoids sorting and takes O(n) time complexity and O(1) space complexity.

### Code (C++)

```cpp
#include <iostream>
#include <climits>
using namespace std;

int main() {
    int arr[] = {10, 5, 20, 8, 20, 15};
    int n = sizeof(arr) / sizeof(arr[0]);

    int largest = INT_MIN;
    int secondLargest = INT_MIN;

    for (int i = 0; i < n; i++) {
        if (arr[i] > largest) {
            secondLargest = largest;
            largest = arr[i];
        }
        else if (arr[i] < largest && arr[i] > secondLargest) {
            secondLargest = arr[i];
        }
    }

    if (secondLargest == INT_MIN)
        cout << "No second-largest distinct element";
    else
        cout << "Second largest: " << secondLargest;

    return 0;
}
```

### Output

```text
Second largest: 15
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

---

## 2. Find Duplicate Elements in an Array

### Problem
Find all duplicate elements in an array.

### Approach
I use two unordered sets to find duplicate elements efficiently. The first set stores the elements I have already visited. While traversing the array, I check whether the current element already exists in the first set. If it exists, I insert it into the second set of duplicates. Otherwise, I insert it into the first set. This solution takes O(n) average time complexity and O(n) extra space.

### Code (C++)

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    int arr[] = {1, 2, 3, 4, 2, 5, 3, 6};
    int n = sizeof(arr) / sizeof(arr[0]);

    unordered_set<int> seen;
    unordered_set<int> duplicates;

    for (int i = 0; i < n; i++) {
        if (seen.find(arr[i]) != seen.end()) {
            duplicates.insert(arr[i]);
        }
        else {
            seen.insert(arr[i]);
        }
    }

    if (duplicates.empty()) {
        cout << "No duplicates found";
    }
    else {
        cout << "Duplicate elements: ";
        for (int x : duplicates) {
            cout << x << " ";
        }
    }

    return 0;
}
```

### Output

```text
Duplicate elements: 2 3
```

### Complexity
- Time Complexity: O(n) average
- Space Complexity: O(n)

---

## 3. Find the Frequency of Each Element in an Array

### Problem
Count how many times each element appears in an array.

### Approach
I use an unordered map to store the frequency of each element. While traversing the array, I increment the frequency of the current element. Finally, I iterate through the map and print each element with its frequency. This approach takes O(n) average time complexity and O(n) extra space.

### Code (C++)

```cpp
#include <iostream>
#include <unordered_map>
using namespace std;

int main() {
    int arr[] = {1, 2, 3, 2, 1, 4, 2, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    unordered_map<int, int> freq;

    for (int i = 0; i < n; i++) {
        freq[arr[i]]++;
    }

    for (auto it : freq) {
        cout << it.first << " -> " << it.second << endl;
    }

    return 0;
}
```

### Output

```text
4 -> 1
3 -> 2
2 -> 3
1 -> 2
```

### Complexity
- Time Complexity: O(n) average
- Space Complexity: O(n)

---

## 4. Find the Missing Number in an Array (Sum Approach)

### Problem
Find the missing number from an array containing numbers from 1 to n, where exactly one number is missing.

### Approach
I calculate the expected sum of numbers from 1 to n using the formula `n * (n + 1) / 2`. Then, I calculate the sum of the array elements. The difference between the expected sum and the array sum gives the missing number. This approach takes O(n) time complexity and O(1) space complexity.

### Code (C++)

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {1, 2, 4, 5};
    int n = 5;

    int totalSum = n * (n + 1) / 2;
    int arraySum = 0;

    for (int i = 0; i < n - 1; i++) {
        arraySum += arr[i];
    }

    int missing = totalSum - arraySum;

    cout << "Missing number: " << missing;

    return 0;
}
```

### Output

```text
Missing number: 3
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

---

## 5. Find the Missing Number in an Array (XOR Approach)

### Problem
Find the missing number from an array containing numbers from 1 to n, where exactly one number is missing, using XOR.

### Approach
I use the XOR operator to cancel out matching numbers. First, I XOR all numbers from 1 to n. Then, I XOR all the elements in the array. Finally, I XOR the two results. Since identical numbers cancel out using XOR, the remaining value is the missing number. This approach takes O(n) time complexity and O(1) space complexity.

### Code (C++)

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {1, 2, 4, 5};
    int n = 5;

    int XOR1 = 0;
    int XOR2 = 0;

    for (int i = 1; i <= n; i++) {
        XOR1 ^= i;
    }

    for (int i = 0; i < n - 1; i++) {
        XOR2 ^= arr[i];
    }

    int missing = XOR1 ^ XOR2;

    cout << "Missing number: " << missing;

    return 0;
}
```

### Output

```text
Missing number: 3
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

---

## 6. Remove Duplicate Elements from an Array

### Problem
Remove duplicate elements from an array while preserving the original order of the unique elements.

### Approach
I use an unordered set to keep track of elements that have already been encountered. While traversing the array, I use the `insert()` function. If the insertion is successful, the element is unique and I print it. If the element already exists in the set, I skip it. This approach takes O(n) average time complexity and O(n) extra space.

### Code (C++)

```cpp
#include <iostream>
#include <unordered_set>
using namespace std;

int main() {
    int arr[] = {4, 2, 4, 1, 2, 5, 1};
    int n = sizeof(arr) / sizeof(arr[0]);

    unordered_set<int> seen;

    cout << "Array after removing duplicates: ";

    for (int i = 0; i < n; i++) {
        if (seen.insert(arr[i]).second) {
            cout << arr[i] << " ";
        }
    }

    return 0;
}
```

### Output

```text
Array after removing duplicates: 4 2 1 5
```

### Complexity
- Time Complexity: O(n) average
- Space Complexity: O(n)

---

## 7. Find Maximum and Minimum Elements in an Array

### Problem
Find the maximum and minimum elements in an array.

### Approach
I initialize both the maximum and minimum variables with the first element of the array. Then, I traverse the remaining elements. If an element is greater than the maximum, I update the maximum. If it is smaller than the minimum, I update the minimum. This approach takes O(n) time complexity and O(1) space complexity.

### Code (C++)

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {10, 5, 20, 8, 2, 15};
    int n = sizeof(arr) / sizeof(arr[0]);

    int maxi = arr[0];
    int mini = arr[0];

    for (int i = 1; i < n; i++) {
        if (arr[i] > maxi) {
            maxi = arr[i];
        }

        if (arr[i] < mini) {
            mini = arr[i];
        }
    }

    cout << "Maximum: " << maxi << endl;
    cout << "Minimum: " << mini << endl;

    return 0;
}
```

### Output

```text
Maximum: 20
Minimum: 2
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

---

## 8. Sort an Array Without Using Built-in Sorting

### Problem
Sort an array in ascending order without using built-in sorting functions.

### Approach
I use the Bubble Sort algorithm. I compare adjacent elements and swap them if they are in the wrong order. After each pass, the largest unsorted element moves to its correct position. I repeat this process until the array is sorted. This approach takes O(n²) time complexity and O(1) space complexity.

### Code (C++)

```cpp
#include <iostream>
using namespace std;

int main() {
    int arr[] = {5, 2, 8, 1, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }

    cout << "Sorted array: ";

    for (int i = 0; i < n; i++) {
        cout << arr[i] << " ";
    }

    return 0;
}
```

### Output

```text
Sorted array: 1 2 3 5 8
```

### Complexity
- Time Complexity: O(n²)
- Space Complexity: O(1)

---

# Part 2: Number Problems

## 9. Check Whether a Number Is Prime

### Problem
Determine whether a given number is prime or not.

### Approach
First, I check whether the number is less than or equal to 1. If it is, then it is not a prime number. Otherwise, I check divisibility from 2 up to the square root of the number. If any number divides it evenly, it is not prime. If no divisor is found, the number is prime. This approach takes O(√n) time complexity and O(1) space complexity.

### Code (C++)

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;

    if (n <= 1) {
        cout << "Not Prime";
        return 0;
    }

    bool isPrime = true;

    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) {
            isPrime = false;
            break;
        }
    }

    if (isPrime)
        cout << "Prime";
    else
        cout << "Not Prime";

    return 0;
}
```

### Output

```text
Input: 7
Output: Prime
```

### Complexity
- Time Complexity: O(√n)
- Space Complexity: O(1)

---

## 10. Find Fibonacci Numbers

### Problem
Print the first n Fibonacci numbers.

### Approach
I initialize two variables, `a = 0` and `b = 1`. In each iteration, I print the current value of `a`, calculate the next Fibonacci number by adding `a` and `b`, and then update both variables. This approach takes O(n) time complexity and O(1) space complexity.

### Code (C++)

```cpp
#include <iostream>
using namespace std;

int main() {
    int n = 10;

    int a = 0, b = 1;

    for (int i = 0; i < n; i++) {
        cout << a << " ";

        int next = a + b;
        a = b;
        b = next;
    }

    return 0;
}
```

### Output

```text
0 1 1 2 3 5 8 13 21 34
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

---

## 11. Find Factorial Using Recursion

### Problem
Calculate the factorial of a number using recursion.

### Approach
I use a recursive function that calls itself with `n - 1`. The base case is when n equals 0 or 1, where the function returns 1. Otherwise, it returns n multiplied by the factorial of n - 1. This approach takes O(n) time complexity and O(n) space complexity because of the recursive call stack.

### Code (C++)

```cpp
#include <iostream>
using namespace std;

int factorial(int n) {
    if (n == 0 || n == 1) {
        return 1;
    }

    return n * factorial(n - 1);
}

int main() {
    int n = 5;

    cout << "Factorial: " << factorial(n);

    return 0;
}
```

### Output

```text
Factorial: 120
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(n) due to the recursion stack

---

# Part 3: String Problems

## 12. Reverse a String Without Using a Built-in Function

### Problem
Reverse a string without using a built-in reverse function.

### Approach
I use the two-pointer technique to reverse the string. One pointer starts from the beginning and another starts from the end. I swap their characters using a temporary variable and move both pointers toward the middle. I continue until both pointers meet or cross. This approach takes O(n) time and O(1) extra space.

### Code (C++)

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "hello";

    int left = 0;
    int right = s.length() - 1;

    while (left < right) {
        char temp = s[left];
        s[left] = s[right];
        s[right] = temp;

        left++;
        right--;
    }

    cout << "Reversed string: " << s;

    return 0;
}
```

### Output

```text
Reversed string: olleh
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

---

## 13. Check Whether a String Is Palindrome

### Problem
Check whether a string reads the same forward and backward.

### Approach
I use the two-pointer technique to check whether a string is a palindrome. One pointer starts from the beginning, and another starts from the end. I compare both characters. If they are different, the string is not a palindrome. Otherwise, I move both pointers toward the middle. If all characters match, the string is a palindrome. This takes O(n) time and O(1) extra space.

### Code (C++)

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s = "madam";

    int left = 0;
    int right = s.length() - 1;

    bool isPalindrome = true;

    while (left < right) {
        if (s[left] != s[right]) {
            isPalindrome = false;
            break;
        }

        left++;
        right--;
    }

    if (isPalindrome)
        cout << "Palindrome";
    else
        cout << "Not Palindrome";

    return 0;
}
```

### Output

```text
Palindrome
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

---

## 14. Count Vowels and Consonants in a String

### Problem
Count the number of vowels and consonants in a given string.

### Approach
I traverse the string character by character. If a character is uppercase, I convert it to lowercase. Then, I check whether it is one of the five vowels: a, e, i, o, or u. If it is a vowel, I increment the vowel count. Otherwise, if it is an English alphabet letter, I increment the consonant count. Spaces, digits and special characters are ignored. This approach takes O(n) time complexity and O(1) space complexity.

### Code (C++)

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string str;
    int vowels = 0, consonants = 0;

    cout << "Enter a string: ";
    getline(cin, str);

    for (int i = 0; i < str.length(); i++) {
        char ch = str[i];

        if (ch >= 'A' && ch <= 'Z') {
            ch = ch + 32;
        }

        if (ch == 'a' || ch == 'e' || ch == 'i' ||
            ch == 'o' || ch == 'u') {
            vowels++;
        }
        else if (ch >= 'a' && ch <= 'z') {
            consonants++;
        }
    }

    cout << "Vowels: " << vowels << endl;
    cout << "Consonants: " << consonants << endl;

    return 0;
}
```

### Output

```text
Input: Hello World

Vowels: 3
Consonants: 7
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

---

## 15. Find Whether Two Strings Are Anagrams

### Problem
Check whether two strings contain the same characters with the same frequencies.

### Approach
I use a frequency array of size 26 to count the lowercase English letters. First, I check whether both strings have the same length. Then, I increment the frequency of each character in the first string and decrement the frequency of each character in the second string. If all frequency values are zero, the strings are anagrams. This approach takes O(n) time complexity and O(1) space complexity.

### Code (C++)

```cpp
#include <iostream>
#include <string>
using namespace std;

bool isAnagram(string s1, string s2) {
    if (s1.length() != s2.length())
        return false;

    int freq[26] = {0};

    for (int i = 0; i < s1.length(); i++) {
        freq[s1[i] - 'a']++;
        freq[s2[i] - 'a']--;
    }

    for (int i = 0; i < 26; i++) {
        if (freq[i] != 0)
            return false;
    }

    return true;
}

int main() {
    string s1, s2;

    cout << "Enter first string: ";
    cin >> s1;

    cout << "Enter second string: ";
    cin >> s2;

    if (isAnagram(s1, s2))
        cout << "Anagrams" << endl;
    else
        cout << "Not Anagrams" << endl;

    return 0;
}
```

### Output

```text
Input:
listen
silent

Output:
Anagrams
```

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1) because the frequency array has a fixed size of 26

---

# Summary of Time and Space Complexity

| No. | Problem | Time Complexity | Space Complexity |
|---|---|---|---|
| 1 | Second-Largest Distinct Element | O(n) | O(1) |
| 2 | Find Duplicate Elements | O(n) average | O(n) |
| 3 | Frequency of Each Element | O(n) average | O(n) |
| 4 | Missing Number (Sum) | O(n) | O(1) |
| 5 | Missing Number (XOR) | O(n) | O(1) |
| 6 | Remove Duplicate Elements | O(n) average | O(n) |
| 7 | Maximum and Minimum | O(n) | O(1) |
| 8 | Sort an Array (Bubble Sort) | O(n²) | O(1) |
| 9 | Check Prime Number | O(√n) | O(1) |
| 10 | Fibonacci Numbers | O(n) | O(1) |
| 11 | Factorial Using Recursion | O(n) | O(n) |
| 12 | Reverse a String | O(n) | O(1) |
| 13 | Check Palindrome | O(n) | O(1) |
| 14 | Count Vowels and Consonants | O(n) | O(1) |
| 15 | Check Anagrams | O(n) | O(1) |

---

## Topics Covered

- Array Traversal
- Two-Pointer Technique
- Frequency Counting
- Hashing (`unordered_set`, `unordered_map`)
- XOR Bitwise Operation
- Bubble Sort
- Number Theory
- Recursion
- String Manipulation
- Time and Space Complexity Analysis
