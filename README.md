# DSA Master Sheet

A pattern-wise collection of LeetCode problems, each explained step by step: **brute force → better → optimal**, with Java code, dry runs, edge cases and a "pattern to remember" summary.

The goal is not just to store answers, but to build the intuition behind each optimal solution so the same idea can be reused on new problems.

---

## 📚 Topics

| # | Topic | Problems |
| - | ----- | -------: |
| 1 | [Prefix Sum & Hashing on Arrays](#1-prefix-sum--hashing-on-arrays) | 7 |

---

## 1. Prefix Sum & Hashing on Arrays

📁 Folder: [`Prefix Sum & Hashing on Arrays`](Prefix%20Sum%20%26%20Hashing%20on%20Arrays)

| # | Problem | Difficulty | Notes | Approaches covered | Key idea |
| - | ------- | ---------- | ----- | ------------------ | -------- |
| 1 | [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium | [Notes](Prefix%20Sum%20%26%20Hashing%20on%20Arrays/1%20-%20560.%20Subarray%20Sum%20Equals%20K.md) | O(n³) → O(n²) → **O(n)** | Prefix sum + HashMap of `prefixSum → count`; look for `sum - k` |
| 2 | [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | [Notes](Prefix%20Sum%20%26%20Hashing%20on%20Arrays/2%20-%2053.%20Maximum%20Subarray.md) | O(n³) → O(n²) → **O(n)** | Kadane's algorithm; update the answer before resetting a negative sum |
| 3 | [238. Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | Medium | [Notes](Prefix%20Sum%20%26%20Hashing%20on%20Arrays/3%20-%20238.%20Product%20of%20Array%20Except%20Self.md) | O(n²) → O(n) with extra arrays → **O(n), O(1) extra space** | Prefix product × suffix product, no division |
| 4 | [304. Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable/) | Medium | [Notes](Prefix%20Sum%20%26%20Hashing%20on%20Arrays/4%20-%20304.%20Range%20Sum%20Query%202D%20-%20Immutable.md) | O(m × n) per query → **O(1) per query** | 2D prefix sum + inclusion-exclusion (with diagrams) |
| 5 | [1. Two Sum](https://leetcode.com/problems/two-sum/) | Easy | [Notes](Prefix%20Sum%20%26%20Hashing%20on%20Arrays/5%20-%201.%20Two%20Sum.md) | O(n²) → **O(n) HashMap**, plus sort + two pointers | Remember what you have seen; look for `target - num` |
| 6 | [525. Contiguous Array](https://leetcode.com/problems/contiguous-array/) | Medium | [Notes](Prefix%20Sum%20%26%20Hashing%20on%20Arrays/6%20-%20525.%20Contiguous%20Array.md) | O(n³) → O(n²) → **O(n)** | Map `0 → -1`, `1 → +1`; longest subarray with sum 0 using first occurrence |
| 7 | [523. Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/) | Medium | [Notes](Prefix%20Sum%20%26%20Hashing%20on%20Arrays/7%20-%20523.%20Continuous%20Subarray%20Sum.md) | O(n³) → O(n²) → **O(n)** | Same prefix-sum remainder `% k` means a multiple of `k`; length must be at least 2 |

### Patterns in this topic

- **Count subarrays with sum K** → prefix sum + HashMap of frequencies, start with `map.put(0, 1)`.
- **Longest subarray with a sum or balance condition** → prefix sum + HashMap of the **first** index, start with `map.put(0, -1)`.
- **Sum divisible by K** → store `prefixSum % k` instead of the full sum.
- **Answer at every index using all other elements** → split into prefix and suffix.
- **Many range-sum queries on a fixed grid** → precompute a 2D prefix sum with an extra row and column of zeros.
- **Why not sliding window?** These problems can have negative numbers, so the window sum does not move in one direction.

---

## 📝 How Each Note Is Organised

Every problem file uses the same collapsible sections, so revision is quick:

1. **📝 Problem Statement**: description, examples and constraints
2. **🐢 Brute Force**: the simplest correct idea, with code and complexity
3. **⚡ Better Approach**: removing repeated work
4. **🚀 Optimal Approach**: the intuition built step by step, with the algorithm and complexity
5. **💻 Optimal Code**: clean Java solution with short comments
6. **💡 / ⚠️ Details**: edge cases and common mistakes (for example, why `map.put(0, 1)` or `map.put(0, -1)`)
7. **🔍 Dry Run**: a small example traced line by line (where useful)
8. **🧠 Pattern to Remember**: the one idea to carry to new problems

## 🗂️ Folder Structure

```text
DSA-Master-Sheet/
├── Prefix Sum & Hashing on Arrays/
│   ├── 1 - 560. Subarray Sum Equals K.md
│   ├── 2 - 53. Maximum Subarray.md
│   ├── 3 - 238. Product of Array Except Self.md
│   ├── 4 - 304. Range Sum Query 2D - Immutable.md
│   ├── 5 - 1. Two Sum.md
│   ├── 6 - 525. Contiguous Array.md
│   └── 7 - 523. Continuous Subarray Sum.md
└── images/          # Diagrams used in problem 304
    ├── 4a.png       # Building the 2D prefix sum
    ├── 4b.png       # Range sum with inclusion-exclusion
    └── 4c.png       # Example rectangles
```

Files are named `<order> - <LeetCode number>. <Title>.md`, so they sort in the order they are meant to be solved.

## ▶️ Running the Solutions

All solutions are in **Java** and use the LeetCode `class Solution` format (problem 304 uses `class NumMatrix`).

- **Easiest:** paste the optimal code into the problem's page on LeetCode and submit.
- **Locally:** add `import java.util.*;` at the top, then add a `main` method that creates the class and calls the method with an example input, and run it with a JDK:

  ```bash
  javac Solution.java
  java Solution
  ```

## 💡 How to Use This Sheet

1. Try the problem yourself first.
2. Read the brute force and better approaches, and see what work they repeat.
3. Read the optimal intuition and dry run, then write the code without looking.
4. Before an interview, revise only the **🧠 Pattern to Remember** sections.
