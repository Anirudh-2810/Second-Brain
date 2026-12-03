---
course_code: "CSF"
course_name: "CS Fundamentals — Placement Kit"
unit: "DSA"
tags: [cs-fundamentals, dsa, placements, interview, resources, concept]
last_updated: "2026-11-19"
description: "DSA placement kit: complexity cheatsheet, recurring problem patterns, top-50 interview questions by pattern, free resources, curated LeetCode list."
confidence: high
---

## For future agent

This note is the resource-and-question-bank companion to [[dsa-interview-playbook]] (which holds the deep pattern walkthroughs — do not duplicate them here). It distills the raw-sources DSA folder: a complexity cheatsheet, recurring interview patterns, the Top-50 question list regrouped by pattern, free learning links, and a curated LeetCode list. Links and problem sets are as of the raw sources (extracted 2026-11-19); Drive links and external sheets were not re-verified — mark stale items `(TBC)`.

---

## Complexity cheat-sheet

Condensed from `DSA_DSA-Cheatsheet.pdf.txt` (burcuco via cheatography, 2021). Complexities in $O(\cdot)$.

### Common structures — core operations

| Structure | Index | Search | Insert / Append | Notes |
|---|---|---|---|---|
| Array (linear/dynamic) | $O(1)$ | $O(n)$, optimized $O(\log n)$ | $O(n)$ (dynamic array) | sort = $O(n \log n)$ |
| Linked list | $O(n)$ | $O(n)$ | append/prepend $O(1)$, insert $O(n)$ | no random access |
| Hash table / map | $O(1)$ | $O(1)$ | $O(1)$ | average case; `Set` disallows duplicates |
| Stack (LIFO) | — | $O(1)$ peek | push/pop $O(1)$ | |
| Queue / Deque (FIFO) | — | $O(1)$ peek | offer/poll $O(1)$ | |
| Heap (ascending / priority queue) | — | $O(1)$ min peek | offer/poll $O(\log n)$ (TBC — heap op cost not stated in source) | |

### Graph / tree traversal

| Algorithm | Time | Space | When better |
|---|---|---|---|
| DFS | $O(E+V)$ | $O(\text{height})$ | target close to source; recursive; preorder/inorder/postorder |
| BFS | $O(E+V)$ | $O(\text{length})$ (max nodes on a level) | target far from source; level-order; iterative |

### Searching & sorting

| Algorithm | Best | Average | Space |
|---|---|---|---|
| Binary search | $O(\log n)$ | $O(\log n)$ | $O(1)$ |
| Merge sort | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ |
| Heap sort | $O(n \log n)$ | $O(n \log n)$ | $O(1)$ |
| Quick sort | $O(n \log n)$ | $O(n \log n)$ | $O(\log n)$ |
| Insertion sort | $O(n)$ | $O(n^2)$ | $O(1)$ |
| Selection sort | $O(n^2)$ | $O(n^2)$ | $O(1)$ |
| Bubble sort | $O(n)$ | $O(n^2)$ | $O(1)$ |

### Bit manipulation quick facts (from cheatsheet)

- Left shift `<<` multiplies by 2, right shift `>>` divides by 2.
- Clear lowest set bit: `n = n & (n - 1)` (also counts 1s in a loop); extract lowest bit: `n & -n`.
- `n ^ n → 0`, `n ^ 0 → n`; sign bit: 0 positive, 1 negative.

---

## Recurring problem patterns

Each: when-to-use + one representative problem drawn from the sources. For full treatment see [[dsa-interview-playbook]].

1. **Two pointers** — sorted arrays / pair-scan problems; move ends inward based on sum/comparison. *Representative:* `3sum` / `container-with-most-water` (Arrays → Medium).
2. **Sliding window** — contiguous subarray/substring with a constraint (distinct chars, at most k flips). Maintain window with `left/right`, expand and shrink. *Representative:* `longest-substring-without-repeating-characters` (Strings → Medium); hard cap: `minimum-window-substring`.
3. **Hash map / set** — O(1) lookup for pairs, frequency counts, seen-state. *Representative:* `two-sum` (Arrays → Easy); `top-k-frequent-elements` (Hash table → Medium).
4. **Prefix sum** — repeated range-sum / subarray-sum queries; precompute running totals so any range is $O(1)$, pair with a map for "sum equals k". *Representative:* `subarray-sum-equals-k` (Arrays → Medium); `find-pivot-index` (Easy).
5. **Binary search on answer** — search space is a numeric answer (min capacity, min max-sum), not an index; monotone predicate over candidates. *Representative:* `capacity-to-ship-packages-within-d-days`, `split-array-largest-sum` (Binary search → Medium/Hard).
6. **BFS / DFS on grid or graph** — connectivity, islands, shortest path in unweighted graph. BFS = queue/level-order, DFS = stack/recursion; both $O(E+V)$. *Representative:* `number-of-islands` (BFS Medium), `word-ladder` (BFS Hard), `clone-graph` (DFS Medium).
7. **Topological sort** — ordering with prerequisites on a DAG; detect cycle if order impossible. *Representative:* `course-schedule` / `course-schedule-ii` (DFS section; also in Karun Karthik's graph list).
8. **Heap (priority queue)** — repeatedly need min/max among a changing set; k-th smallest/largest, merge k streams. *Representative:* `kth-largest-element-in-an-array`, `merge-k-sorted-lists` (Heap Hard).
9. **DP tabulation** — overlapping subproblems with optimal substructure; fill a table bottom-up (memoization = top-down). Cheatsheet's five recurring DP shapes: min/max path to target, distinct ways (`routes[i] = routes[i-1] + routes[i-2] … + routes[i-k]`), merging intervals (`dp[i][j] = dp[i][k] + result[k] + dp[k+1][j]`), DP on strings (compare `s1[i-1]` vs `s2[j-1]`), decision making (take vs skip: `dp[i][j] = max(dp[i][j], dp[i-1][j] + arr[i], dp[i-1][j-1])`). *Representative:* `coin-change`, `house-robber`, `unique-paths` (DP Medium).
10. **Backtracking** — enumerate all subsets/permutations/partitions with prune-on-invalid; choose → explore → unchoose. Four canonical templates in the cheatsheet: **combination sum** (reuse allowed: recurse with same index `i`), **subsets** (recurse with `i + 1`, skip `i > start && nums[i] == nums[i-1]` duplicates), **permutations** (skip if already in temp list), **palindrome partitioning** (cut at `i` only if `s[start..i]` is a palindrome). *Representative:* `n-queens`, `sudoku-solver` (Backtracking Hard).

Python-flavoured pseudocode for the subsets template (adapted from the cheatsheet's Java):

```python
def subsets(nums):
    nums.sort()
    result = []

    def backtrack(temp, start):
        result.append(list(temp))
        for i in range(start, len(nums)):
            if i > start and nums[i] == nums[i - 1]:
                continue  # skip duplicates
            temp.append(nums[i])
            backtrack(temp, i + 1)
            temp.pop()

    backtrack([], 0)
    return result
```

---

## Top-50 interview questions, grouped by pattern

Source: `DSA_Top-50-DSA-Interview-Questions.docx.txt` (Lets Code; original grouped into Array / Linked List / String / Binary Tree / Misc sections — regrouped here by pattern, count preserved: 50). Solutions pointer from source: https://medium.com/javarevisited/50-data-structure-and-algorithms-interview-questions-for-programmers-b4b1ac61f5b0

**Arrays + hashing (9)**
1. Missing number in an integer array of 1–100
2. Duplicate number in a given integer array
3. Largest and smallest number in an unsorted array
4. All pairs whose sum equals a given number
5. Duplicate numbers when the array contains multiple duplicates
6. Remove duplicates from a given array (Java)
7. Remove duplicates in place
8. Reverse an array in place (Java)
9. Remove duplicates without using any library

**Sorting (8)**
1. Integer array sorted in place using quicksort
2. Bubble sort implementation
3. Iterative quicksort implementation
4. Insertion sort implementation
5. Merge sort implementation
6. Bucket sort implementation
7. Counting sort implementation
8. Radix sort implementation

**Linked list — two pointers & cycles (8)**
1. Middle element of a singly linked list in one pass
2. Does a linked list contain a cycle? Find the starting node
3. Reverse a linked list
4. Reverse a singly linked list without recursion
5. Remove duplicate nodes in an unsorted linked list
6. Length of a singly linked list
7. Third node from the end
8. Sum of two linked lists using a stack

**Strings (12)**
1. Print duplicate characters from a string
2. Check if two strings are anagrams
3. First non-repeated character
4. Reverse a string using recursion
5. Check if a string contains only digits
6. Find duplicate characters in a string
7. Count vowels and consonants
8. Count occurrences of a given character
9. All permutations of a string
10. Reverse words in a sentence without library methods
11. Check if two strings are rotations of each other
12. Check if a string is a palindrome

**Trees & traversal (9 + 1 binary search)**
1. Implement a binary search tree
2. Preorder traversal of a binary tree
3. Preorder traversal without recursion
4. Inorder traversal of a binary tree
5. Inorder traversal without recursion (print all nodes)
6. Implement postorder traversal
7. Postorder traversal without recursion
8. Print all leaves of a binary search tree
9. Count leaf nodes in a binary tree
10. Binary search in a given array

**Misc — bit / geometry / design (3)**
1. Swap two numbers without a third variable
2. Check if two rectangles overlap
3. Design a vending machine

---

## Free learning resources

Links preserved exactly as in `DSA_Learn-DSA-for-Free.docx.txt` (Lets Code) and `raw-sources/CS-Fundamentals/DSA/README.md`.

**Core practice sheets (README)**
- Striver's A-Z DSA Sheet: https://takeuforward.org/strivers-a2z-dsa-course/
- NeetCode 150: https://neetcode.io/practice
- LeetCode: https://leetcode.com/
- GeeksforGeeks DSA: https://www.geeksforgeeks.org/data-structures/

**GitHub repos**
- The Algorithms: https://github.com/TheAlgorithms
- Awesome Algorithms: https://github.com/tayllan/awesome-algorithms
- The Complete FAANG Preparation: https://github.com/AkashSingh3031/The-Complete-FAANG-Preparation
- DSA in JavaScript: https://github.com/amejiarosario/dsa.js-data-structures-algorithms-javascript
- Algo Deck: https://github.com/teivah/algodeck
- Algorithms and Data Structures: https://github.com/mandliya/algorithms_and_data_structures
- Algorithms (JS): https://github.com/felipernb/algorithms.js

**Topic-wise Drive notes** (as listed; link health `(TBC)`)
- Linked List: https://drive.google.com/file/d/1gMJ_uHb3puo-42TGTb5Qs9-1vhh8oECa/view
- Heap: https://drive.google.com/file/d/1YkD7hxvtzb7-IOU7xo4o7LSZyGYjNDJi/view
- Hashing: https://drive.google.com/file/d/17qRyJkDNQTsmDwQ0yzo33gj7YMPOXys-/view
- Greedy Algo: https://drive.google.com/file/d/1O7YbJgaadUTXryo9Yeuwl7RMyf7XeEZl/view
- Graphs: https://drive.google.com/drive/folders/16PNZ9fmvKdR5Q5BlsiDZH90_xSGzPR1x
- Analysis of Algorithms: https://drive.google.com/file/d/1nq7EyiJmVa5ZLc8nLOn8m9aoNMw45aCD/view
- Tree: https://drive.google.com/drive/u/3/folders/1ji9yPFgpehT7Ce_oWaBAmoyRK0GDAL5p
- Stacks: https://drive.google.com/file/d/12QE3uurx9tupwPzRD4t1rnSZ4Ox9y0Oj/view
- Sorting: https://drive.google.com/file/d/1N_VmYv5t2LWG7EZd2x2zjtdqk2VjyuIu/view
- Recursion: https://drive.google.com/file/d/1lpyNoJ_JSrXeivuul_6ReDoGf7H6B0Z9/view
- Randomized Algorithms: https://drive.google.com/file/d/1pGf2FDOX-BEI4CWWgooTLEeOL_bD_qbf/view
- Priority queue: https://drive.google.com/file/d/1K483h3UwQMzzm4ZXciOn8u_cxKSAiTzL/view
- Matrix: https://drive.google.com/file/d/19Or-ShlXaoGlu5N5AflYM0nE7-Wq2zDx/view
- Geometry: https://drive.google.com/file/d/1lwBPYo4i0aphGx_iZBxbziwVH5zWlbOt/view
- Game Theory: https://drive.google.com/file/d/1Z2adaSpUh6HVJZwBCgK3EPdHakG_I3hg/view
- DP (two files): https://drive.google.com/file/d/1wQasY4b4ftjsftIk-vT6hyAvnw9B1vWl/view , https://drive.google.com/file/d/1mOq74TmlGDyFi5W0IAUZVz2Muov-ve3S/view
- Design Pattern: https://drive.google.com/file/d/1ub2c5gTxZydawTU5glVajflN4rhk5mTO/view
- CP tips and tricks: https://drive.google.com/file/d/1EaRhf0KBxS2-PxxW5OHw6pnw9Q1sWFvN/view
- Combinatorics: https://drive.google.com/file/d/1wuruJcmBxezKvGRaDPkZumYAFO5J6Y-O/view
- BST: https://drive.google.com/file/d/1F7bbnj00vwCqVoeS23G14X4VZURQWF-Q/view
- BS and D&C: https://drive.google.com/file/d/1rD9ZLCUuSQeAxb5LU6O6che0Cs2i0uqc/view
- Bits: https://drive.google.com/file/d/1jtYJHxJThPmt0TEl1eyrfXKe3r20Ol0u/view
- Backtracking: https://drive.google.com/file/d/1LltBBPbyNG3xnsFE6zHj_57RXAgSbnUo/view
- Pattern Finding: https://drive.google.com/file/d/1nsV5a4laz2fFc-Uz9twVXjePJtYqG0zi/view

**`DSA_Complete-Resources-of-DSA.pdf.txt`** is an index (filenames only, no links) of a Lets Code drive, sectioned as: Algorithms PDFs (Kleinberg & Tardos, sorting, graph algorithms) · company-wise material (tagged LeetCode for Google, Amazon, Microsoft, Meta/Facebook, Oracle, Adobe, JP Morgan, Walmart, VMware, Visa, Uber, Twitter, LinkedIn, Apple, Goldman Sachs) · DSA common notes (incl. Narasimha Karumanchi book, "DSA PATTERNS.pdf") · topic-wise resources · dynamic programming · interview prep (Cracking the Coding Interview, "100 IMPORTANT LEETCODE Q&A") · time-complexity PDFs. Access to that drive `(TBC)`.

---

## Curated LeetCode list (by topic / difficulty)

Source: `LeetCode-Problems.pdf.txt` — 19 topic sections. Most-cited picks below; full list in the raw file. Companion drill bank: [[example-question-bank]]; for how to actually run a mock session, [[interview-counter-guide]].

| Topic | Easy | Medium (picks) | Hard (picks) |
|---|---|---|---|
| Arrays | two-sum, best-time-to-buy-and-sell-stock, move-zeroes, majority-element, remove-duplicates-from-sorted-array | merge-intervals, 3sum, product-of-array-except-self, subarray-sum-equals-k, find-the-duplicate-number, jump-game-ii | first-missing-positive, largest-rectangle-in-histogram |
| Dynamic programming | maximum-subarray, climbing-stairs, counting-bits | decode-ways, word-break, coin-change, house-robber, unique-paths, longest-increasing-subsequence | trapping-rain-water, edit-distance, regular-expression-matching, longest-valid-parentheses |
| Strings | longest-common-prefix, roman-to-integer, valid-palindrome-ii | longest-substring-without-repeating-characters, group-anagrams, longest-palindromic-substring, generate-parentheses | minimum-window-substring, text-justification, distinct-subsequences |
| Maths | reverse-integer, palindrome-number, missing-number, happy-number | string-to-integer-atoi, multiply-strings, integer-break | basic-calculator, permutation-sequence |
| Greedy | — (source: too easy, starts at Medium) | task-scheduler, gas-station, remove-k-digits, non-overlapping-intervals | candy, minimum-number-of-taps-to-open-to-water-a-garden |
| DFS | — | letter-combinations-of-a-phone-number, course-schedule-ii, clone-graph, house-robber-iii | critical-connections-in-a-network, longest-increasing-path-in-a-matrix |
| Tree | invert-binary-tree, diameter-of-binary-tree, maximum-depth-of-binary-tree, lowest-common-ancestor-of-a-bst | binary-tree-level-order-traversal, validate-binary-search-tree, kth-smallest-element-in-a-bst, path-sum-iii | binary-tree-maximum-path-sum, serialize-and-deserialize-binary-tree |
| Hash table | design-hashmap | top-k-frequent-elements, design-twitter | — |
| Binary search | binary-search, sqrtx, peak-index-in-a-mountain-array | search-in-rotated-sorted-array, find-peak-element, capacity-to-ship-packages-within-d-days | median-of-two-sorted-arrays, split-array-largest-sum, shortest-subarray-with-sum-at-least-k |
| BFS | — | number-of-islands, rotting-oranges, is-graph-bipartite | word-ladder, word-ladder-ii |
| Two pointer | — | partition-labels, sort-colors, longest-repeating-character-replacement, subarrays-with-k-different-integers | maximum-number-of-visible-points |
| Backtracking | — | subsets, combination-sum-ii, permutations-ii, palindrome-partitioning | n-queens, sudoku-solver, word-search-ii |
| Stack | min-stack, next-greater-element-i, implement-queue-using-stacks | daily-temperatures, evaluate-reverse-polish-notation, sum-of-subarray-minimums | — |
| Tree traversals | binary-tree-inorder-traversal (also with stack) | remove-all-adjacent-duplicates-in-string-ii, online-stock-span | — |
| Design | — | lru-cache, find-median-from-data-stream, lfu-cache | — |
| Graph | find-the-town-judge | accounts-merge, network-delay-time, possible-bipartition, keys-and-rooms | — |
| Linked list | reverse-linked-list, merge-two-sorted-lists, linked-list-cycle, palindrome-linked-list, intersection-of-two-linked-lists | add-two-numbers, remove-nth-node-from-end-of-list, sort-list, reorder-list | merge-k-sorted-lists, reverse-nodes-in-k-group |
| Heap | — | kth-largest-element-in-an-array, k-closest-points-to-origin, cheapest-flights-within-k-stops | merge-k-sorted-lists, sliding-window-maximum, the-skyline-problem |
| Sliding window | — | max-consecutive-ones-iii, longest-substring-with-at-least-k-repeating-characters, sliding-window-median | — |

---

## Related

- [[dsa-interview-playbook]] — deep pattern playbook (this page is its resource/question-bank companion).
- [[01-Areas/Programming/INDEX|Programming INDEX]] — module map for CS-fundamentals pages.
- [[c-interview-revision-plain-language]] / [[python-interview-revision-plain-language]] — language-specific interview drills to pair with these questions.
- [[systems-design/system-design-interview]] — design half of the interview (this kit covers only DSA).
- [[interview-counter-guide]] — running a timed practice session over this question bank.
- [[market-analysis-tech-2026]] — why DSA weight in placements matters right now.

---

## Source coverage

Read (staging extracts under `C:\Users\Asus\AppData\Local\Temp\opencode\csfund\`, originals in `raw-sources/CS-Fundamentals/DSA/`):

- `DSA_DSA-Cheatsheet.pdf.txt` — primary; complexity tables, DP patterns, backtrack templates (Java). Fully read.
- `DSA_Top-50-DSA-Interview-Questions.docx.txt` — all 50 questions; regrouped by pattern here.
- `DSA_Learn-DSA-for-Free.docx.txt` — all resource links preserved as-is.
- `DSA_Complete-Resources-of-DSA.pdf.txt` — filename-only index; summarized by section, no URLs in source.
- `DSA_DSA-Resource.pdf.txt` — **partial extraction**: topic-wise numbered problem lists readable (recursion/backtracking, linked list ×18, stacks/queues ×12, trees ×40, graphs ×22, DP ×15+, memo vs tabulation notes by Karun Karthik); most page bodies are image-only and not extracted `(TBC)`.
- `LeetCode-Problems.pdf.txt` — 19 topic sections; sampled and summarized, not dumped line-by-line.
- `raw-sources/CS-Fundamentals/DSA/README.md` — topic checklist + core sheet links.

Not extractable:
- `DSA\Striver-SDE-Sheet-Solution.pdf` (58 pages) — **image-only scan, no text layer; NOT read.** Any claim about its contents is `(TBC)`.
- Complete-Resources drive contents and all Google Drive links — access unverified `(TBC)`.
