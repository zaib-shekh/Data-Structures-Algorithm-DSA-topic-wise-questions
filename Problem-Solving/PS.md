# 🚀 DSA Roadmap — Contest Prep (Prefix Sum • Kadane • Subarray • Moore • Pair Sum • Sliding Window)

Welcome to your **DSA Contest Prep Repository** 🎯  
This roadmap is focused on 6 core concepts that dominate most coding interviews & contests.

> 💡 Goal: Build strong intuition + fast implementation skill with minimal confusion.

---

## 🧩 1️⃣ PREFIX SUM
> Used for subarray sums, range queries, or counting subarrays efficiently.

| Difficulty | Problem | Why it fits |
|-------------|----------|-------------|
| 🟢 Easy | [LeetCode 1480 – Running Sum of 1D Array](https://leetcode.com/problems/running-sum-of-1d-array/) | Basic prefix sum construction |
| 🟡 Medium | [LeetCode 560 – Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Prefix sum + hashmap |
| 🟡 Medium | [LeetCode 523 – Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/) | Uses mod prefix sums |
| 🔴 Hard | [LeetCode 1074 – Number of Submatrices That Sum to Target](https://leetcode.com/problems/number-of-submatrices-that-sum-to-target/) | 2D prefix sums |

🧠 **Concept:**  
Prefix Sum → sum up to `i` stored in `prefix[i]`.  
`subarray_sum(i, j) = prefix[j] - prefix[i-1]`

---

## ⚡ 2️⃣ KADANE’S ALGORITHM (Maximum Subarray)
> Finds the maximum sum of a contiguous subarray.

| Difficulty | Problem | Why it fits |
|-------------|----------|-------------|
| 🟢 Easy | [LeetCode 53 – Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | The original Kadane problem |
| 🟡 Medium | [LeetCode 918 – Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/) | Kadane + circular wrap |
| 🟡 Medium | [LeetCode 152 – Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | Kadane variant for products |
| 🔴 Hard | [LeetCode 174 – Dungeon Game](https://leetcode.com/problems/dungeon-game/) | Dynamic Kadane-like idea |

💡 **Tip:** Keep track of `current_sum` and `max_sum`.

---

## 🧮 3️⃣ SUBARRAY (General)
> Problems that deal with subarray logic, counting, or range handling.

| Difficulty | Problem | Why it fits |
|-------------|----------|-------------|
| 🟢 Easy | [LeetCode 1343 – Number of Subarrays of Size K and Average ≥ Threshold](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/) | Fixed-size window |
| 🟡 Medium | [LeetCode 560 – Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Prefix sum approach |
| 🟡 Medium | [LeetCode 1248 – Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/) | Counting subarrays |
| 🔴 Hard | [LeetCode 992 – Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/) | Advanced sliding window |

---

## 🧠 4️⃣ MOORE’S VOTING ALGORITHM
> Identify majority element (> n/2 or > n/3 frequency).

| Difficulty | Problem | Why it fits |
|-------------|----------|-------------|
| 🟢 Easy | [LeetCode 169 – Majority Element](https://leetcode.com/problems/majority-element/) | Basic Moore’s algorithm |
| 🟡 Medium | [LeetCode 229 – Majority Element II](https://leetcode.com/problems/majority-element-ii/) | Handles > n/3 cases |
| 🟡 Medium | [LeetCode 1157 – Online Majority Element in Subarray](https://leetcode.com/problems/online-majority-element-in-subarray/) | Advanced usage |

💡 **Idea:** Track a candidate and a counter — reset when counter hits 0.

---

## ❤️ 5️⃣ PAIR SUM / TWO POINTERS
> Classic technique after sorting or for pair problems.

| Difficulty | Problem | Why it fits |
|-------------|----------|-------------|
| 🟢 Easy | [LeetCode 1 – Two Sum](https://leetcode.com/problems/two-sum/) | Hashmap approach |
| 🟡 Medium | [LeetCode 167 – Two Sum II – Sorted Input](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Two-pointer version |
| 🟡 Medium | [LeetCode 15 – 3Sum](https://leetcode.com/problems/3sum/) | Two pointers inside a loop |
| 🔴 Hard | [LeetCode 18 – 4Sum](https://leetcode.com/problems/4sum/) | Extension of 3Sum |

💡 **Time Tip:** `O(n)` for sorted two-pointer, `O(n²)` for 3Sum.

---

## 🔄 6️⃣ SLIDING WINDOW
> Efficient for subarrays or substrings with changing window size.

| Difficulty | Problem | Why it fits |
|-------------|----------|-------------|
| 🟢 Easy | [LeetCode 643 – Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) | Fixed window |
| 🟡 Medium | [LeetCode 3 – Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Variable window |
| 🟡 Medium | [LeetCode 209 – Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | Variable window + target |
| 🟡 Medium | [LeetCode 424 – Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | Frequency tracking |
| 🔴 Hard | [LeetCode 76 – Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | Classic hard window problem |

💡 **Pattern:**  
Expand → Check condition → Shrink → Update answer.

---

## 🎮 7️⃣ DAILY DSA GAME PLAN

| Day | Focus | Practice Problems |
|-----|--------|------------------|
| Day 1 | Prefix Sum + Pair Sum | #1480, #560, #1, #167 |
| Day 2 | Kadane + Subarray | #53, #918, #1343 |
| Day 3 | Sliding Window | #3, #209, #424 |
| Day 4 | Moore’s + Mixed | #169, #229, #325 |

🎯 **Pro Tip:**  
Keep a `notes.md` in this repo — after each problem, write:
