# Blind 75 - The Ultimate LeetCode Interview Preparation List

> **Blind 75** is the most famous curated list of LeetCode problems, originally shared on the Blind platform on December 30, 2018 by Yangshun Tay, then an engineer at Facebook. This collection of 75 carefully selected problems covers all the essential patterns needed to ace coding interviews at top tech companies. It's the gold standard for efficient interview preparation.

> **More from this repo**: [All guides](./README.md) | [Latest company questions](./FAANG-Recent-Questions.md) | [AI labs](./AI-Companies-Interview-Questions.md) | [System design](./SYSTEM_DESIGN_INTERVIEW.md) | [ML interviews](./ML_INTERVIEW_PREP.md) | [NeetCode 150](./NeetCode-150.md)

<div align="center">
  
**🏆 The Original FAANG Interview List | ⚡ 75 Essential Problems | 🎯 Maximum Impact**

<p>
  <a href="https://neetcode.io/practice?tab=blind75">
    <img src="https://img.shields.io/badge/🎥%20Video%20Solutions-NeetCode-red?style=for-the-badge" alt="Blind 75 Video Solutions" />
  </a>
  <a href="https://leetcode.com/problem-list/oizxjoit/">
    <img src="https://img.shields.io/badge/📋%20LeetCode%20List-View-orange?style=for-the-badge" alt="LeetCode Blind 75" />
  </a>
  <a href="https://www.techinterviewhandbook.org/best-practice-questions/">
    <img src="https://img.shields.io/badge/📖%20Tech%20Interview%20Handbook-blue?style=for-the-badge" alt="Tech Interview Handbook" />
  </a>
</p>

</div>

## Why Blind 75?

- **🎯 Proven Success**: Used by thousands to land offers at FAANG and top tech companies
- **⚡ Time-Efficient**: Only 75 problems vs. thousands on LeetCode - maximum ROI
- **📈 Pattern Coverage**: Covers all major algorithmic patterns and data structures
- **🔥 Community Approved**: Born from the Blind community's collective wisdom
- **🎯 Interview-Focused**: Every problem has been asked in real interviews

## What Makes It Special?

The original author curated this list based on:
- **Real Interview Experience**: Problems actually asked in interviews
- **Pattern Recognition**: Each problem teaches a fundamental pattern
- **Time Optimization**: The minimum viable set for interview success
- **Difficulty Balance**: Mix of easy, medium, and hard problems

## Problem Distribution

| Category | Count | Difficulty Split | LeetCode Premium |
|----------|-------|------------------|-------------|
| **Array** | 10 | 3 Easy, 7 Medium | 0 |
| **Binary** | 5 | 4 Easy, 1 Medium | 0 |
| **Dynamic Programming** | 11 | 1 Easy, 10 Medium | 0 |
| **Graph** | 8 | 7 Medium, 1 Hard | 3 |
| **Interval** | 5 | 1 Easy, 4 Medium | 2 |
| **Linked List** | 6 | 3 Easy, 2 Medium, 1 Hard | 0 |
| **Matrix** | 4 | 4 Medium | 0 |
| **String** | 10 | 3 Easy, 6 Medium, 1 Hard | 1 |
| **Tree** | 14 | 4 Easy, 7 Medium, 3 Hard | 0 |
| **Heap** | 3 | 1 Medium, 2 Hard | 0 |
| **Total** | 75 unique | 19 Easy, 49 Medium, 7 Hard | 6 |

Counts and difficulty labels were checked against LeetCode on December 16, 2026. The tables below have 76 rows because Merge k Sorted Lists is listed under both Linked List and Heap.

---

## 📋 Complete Problem List

### Array (10 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Hash Map | All FAANG | **Most asked question** |
| 2 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Easy | One Pass | All FAANG | Classic DP starter |
| 3 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Easy | Hash Set | All FAANG | Array fundamentals |
| 4 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | Medium | Prefix/Suffix | Meta, Apple | No division allowed |
| 5 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | Kadane's Algorithm | All FAANG | Dynamic programming |
| 6 | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | Medium | DP Variation | All FAANG | Handles negatives |
| 7 | [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Medium | Binary Search | All FAANG | Modified binary search |
| 8 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Medium | Binary Search | All FAANG | Advanced binary search |
| 9 | [3Sum](https://leetcode.com/problems/3sum/) | Medium | Two Pointers | All FAANG | Avoid duplicates |
| 10 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | Medium | Two Pointers | All FAANG | Greedy approach |

### Binary (5 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 11 | [Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers/) | Medium | Bit Manipulation | Apple, Amazon | No +/- operators |
| 12 | [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) | Easy | Bit Counting | All FAANG | Brian Kernighan's algorithm |
| 13 | [Counting Bits](https://leetcode.com/problems/counting-bits/) | Easy | DP + Bits | All FAANG | Optimal DP solution |
| 14 | [Missing Number](https://leetcode.com/problems/missing-number/) | Easy | XOR/Math | All FAANG | Multiple approaches |
| 15 | [Reverse Bits](https://leetcode.com/problems/reverse-bits/) | Easy | Bit Manipulation | Apple, Amazon | Bit reversal |

<a name="dynamic-programming-9-problems"></a>

### Dynamic Programming (11 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 16 | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Easy | Basic DP | All FAANG | Fibonacci variant |
| 17 | [Coin Change](https://leetcode.com/problems/coin-change/) | Medium | Unbounded Knapsack | All FAANG | Bottom-up DP |
| 18 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | Medium | LIS | All FAANG | O(n log n) solution |
| 19 | [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | Medium | 2D DP | All FAANG | String DP |
| 20 | [Word Break](https://leetcode.com/problems/word-break/) | Medium | String DP | All FAANG | Dictionary lookup |
| 21 | [Combination Sum IV](https://leetcode.com/problems/combination-sum-iv/) | Medium | Permutation DP | Amazon, Google | Order matters |
| 22 | [House Robber](https://leetcode.com/problems/house-robber/) | Medium | Linear DP | All FAANG | Space optimization |
| 23 | [House Robber II](https://leetcode.com/problems/house-robber-ii/) | Medium | Circular DP | All FAANG | Circular array |
| 24 | [Decode Ways](https://leetcode.com/problems/decode-ways/) | Medium | String DP | All FAANG | String parsing |
| 25 | [Unique Paths](https://leetcode.com/problems/unique-paths/) | Medium | Grid DP | All FAANG | Combinatorics |
| 26 | [Jump Game](https://leetcode.com/problems/jump-game/) | Medium | Greedy/DP | All FAANG | Reachability |

### Graph (8 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 27 | [Clone Graph](https://leetcode.com/problems/clone-graph/) | Medium | DFS/BFS Clone | All FAANG | Graph cloning |
| 28 | [Course Schedule](https://leetcode.com/problems/course-schedule/) | Medium | Topological Sort | All FAANG | Cycle detection |
| 29 | [Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) | Medium | DFS | Google, Amazon | Multi-source DFS |
| 30 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | Medium | DFS/BFS | All FAANG | Connected components |
| 31 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | Medium | Union Find | Google, Meta | O(n) solution |
| 32 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary/) | Hard | Topological Sort | Google, Meta | **Premium problem** |
| 33 | [Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/) | Medium | Union Find | Google, Meta | **Premium problem** |
| 34 | [Number of Connected Components in an Undirected Graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | Medium | Union Find | Google, Meta | **Premium problem** |

### Interval (5 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 35 | [Insert Interval](https://leetcode.com/problems/insert-interval/) | Medium | Interval Merge | All FAANG | Linear scan |
| 36 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | Medium | Sorting + Merge | All FAANG | Sort by start time |
| 37 | [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | Medium | Greedy | Amazon, Google | Activity selection |
| 38 | [Meeting Rooms](https://leetcode.com/problems/meeting-rooms/) | Easy | Sorting | All FAANG | **Premium problem** |
| 39 | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/) | Medium | Heap/Greedy | All FAANG | **Premium problem** |

### Linked List (6 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 40 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Easy | Iterative/Recursive | All FAANG | Fundamental operation |
| 41 | [Detect Cycle in Linked List](https://leetcode.com/problems/linked-list-cycle/) | Easy | Two Pointers | All FAANG | Floyd's algorithm |
| 42 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Easy | Two Pointers | All FAANG | Merge operation |
| 43 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | Hard | Divide & Conquer | All FAANG | Priority queue |
| 44 | [Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Medium | Two Pointers | Amazon, Google | One pass solution |
| 45 | [Reorder List](https://leetcode.com/problems/reorder-list/) | Medium | Multiple Steps | Meta, Amazon | Reverse + merge |

### Matrix (4 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 46 | [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) | Medium | In-place Modification | Amazon, Apple | O(1) space |
| 47 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) | Medium | Matrix Traversal | All FAANG | Direction control |
| 48 | [Rotate Image](https://leetcode.com/problems/rotate-image/) | Medium | Matrix Rotation | All FAANG | In-place rotation |
| 49 | [Word Search](https://leetcode.com/problems/word-search/) | Medium | Backtracking | All FAANG | DFS + backtrack |

### String (10 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 50 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Medium | Sliding Window | All FAANG | Variable window |
| 51 | [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | Medium | Sliding Window | Google, Meta | Character frequency |
| 52 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | Hard | Sliding Window | Meta, Amazon | Template matching |
| 53 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | Easy | Hash Map | All FAANG | Character counting |
| 54 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | Medium | Hash Map | Google, Amazon | String grouping |
| 55 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Easy | Stack | All FAANG | Stack matching |
| 56 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | Easy | Two Pointers | Meta, Apple | Character filtering |
| 57 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | Medium | Expand Centers | All FAANG | Multiple approaches |
| 58 | [Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/) | Medium | Expand Centers | Amazon, Google | Count palindromes |
| 59 | [Encode and Decode Strings](https://leetcode.com/problems/encode-and-decode-strings/) | Medium | String Encoding | Google, Meta | **Premium problem** |

<a name="tree-13-problems"></a>

### Tree (14 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 60 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy | DFS/BFS | All FAANG | Tree traversal |
| 61 | [Same Tree](https://leetcode.com/problems/same-tree/) | Easy | DFS | All FAANG | Tree comparison |
| 62 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | Easy | DFS/BFS | All FAANG | Tree modification |
| 63 | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Hard | DFS | All FAANG | Path sum variant |
| 64 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Medium | BFS | All FAANG | Level by level |
| 65 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | Hard | DFS/BFS | All FAANG | Tree serialization |
| 66 | [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/) | Easy | DFS | Amazon, Meta | Subtree matching |
| 67 | [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | Medium | Recursion | All FAANG | Tree construction |
| 68 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | Medium | DFS | All FAANG | BST validation |
| 69 | [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | Medium | Inorder | All FAANG | BST property |
| 70 | [Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | Medium | BST Property | All FAANG | BST traversal |
| 71 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) | Medium | Trie Design | All FAANG | Data structure |
| 72 | [Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | Medium | Trie + DFS | Google, Meta | Wildcard search |
| 73 | [Word Search II](https://leetcode.com/problems/word-search-ii/) | Hard | Trie + Backtrack | All FAANG | Multiple word search |

### Heap (3 Problems)

| No. | Problem | Difficulty | Pattern | Companies | Notes |
|-----|---------|------------|---------|-----------|-------|
| 74 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | Hard | Min Heap | All FAANG | **Also in Linked List** |
| 75 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Medium | Max Heap | All FAANG | Frequency counting |
| 76 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | Hard | Two Heaps | All FAANG | Streaming median |

---

## 📚 Study Schedule

### Week 1: Foundation (20 Problems)
**Focus**: Arrays, Binary, Basic Strings
- **Day 1-2**: Array problems (1-10)
- **Day 3**: Binary problems (11-15) 
- **Day 4-5**: Basic string problems (50-53, 55-56)
- **Day 6**: Basic tree problems (60-62)
- **Day 7**: Review and practice

### Week 2: Core Patterns (18 Problems)
**Focus**: Dynamic Programming, Linked Lists
- **Day 1-3**: Dynamic Programming (16-26)
- **Day 4-5**: Linked List (40-45)
- **Day 6**: Matrix problems (46-49)
- **Day 7**: Review and practice

### Week 3: Advanced Patterns (18 Problems)
**Focus**: Graphs, Trees, Advanced Strings
- **Day 1-2**: Graph problems (27-34)
- **Day 3-4**: Tree problems (63-73)
- **Day 5**: Advanced strings (54, 57-59)
- **Day 6**: Interval problems (35-39)
- **Day 7**: Review and practice

### Week 4: Mastery (19 Problems + Review)
**Focus**: Heaps, Hard problems, Mock interviews
- **Day 1**: Heap problems (74-76)
- **Day 2-3**: Hardest problems review
- **Day 4-5**: Timed practice sessions
- **Day 6**: Mock interviews
- **Day 7**: Final review

---

## 🎯 Success Strategies

### ⏰ Time Management
- **Easy**: 15-20 minutes max
- **Medium**: 25-35 minutes max  
- **Hard**: 45-60 minutes max
- Set timers and stick to them

### 🧠 Learning Approach
1. **Try First**: Spend 5-10 minutes thinking before looking up hints
2. **Understand Patterns**: Don't just memorize - understand the why
3. **Multiple Solutions**: Learn different approaches for each problem
4. **Code Quality**: Write clean, bug-free code with proper variable names

### 📝 Practice Tips
- **Whiteboard First**: Practice on paper before coding
- **Explain Aloud**: Practice explaining your approach
- **Handle Edge Cases**: Always consider empty inputs, single elements
- **Optimize**: Know your time/space complexities

### 🔄 Review Strategy
- **Day 1**: Solve new problems
- **Day 3**: Review Day 1 problems without looking at solutions
- **Week 1**: Review all problems from week
- **Month 1**: Full review of all 75 problems

---

## 🚀 Advanced Tips

### Company-Specific Focus
- **Google**: Graphs, Trees, Advanced algorithms
- **Meta**: Strings, Arrays, Medium difficulty
- **Amazon**: Arrays, Trees, System design
- **Apple**: Arrays, Trees, Bit manipulation
- **Netflix**: System design, Heaps

### Interview Performance
- **Clarify Requirements**: Always ask questions first
- **Start Simple**: Begin with brute force, then optimize
- **Think Aloud**: Communicate your thought process
- **Test Your Code**: Walk through examples
- **Handle Follow-ups**: Be ready for variations

---

## 📊 Progress Tracking

Use this checklist to track your progress:

### Arrays (10/10)
- [ ] Two Sum
- [ ] Best Time to Buy and Sell Stock
- [ ] Contains Duplicate
- [ ] Product of Array Except Self
- [ ] Maximum Subarray
- [ ] Maximum Product Subarray
- [ ] Find Minimum in Rotated Sorted Array
- [ ] Search in Rotated Sorted Array
- [ ] 3Sum
- [ ] Container With Most Water

### Binary (5/5)
- [ ] Sum of Two Integers
- [ ] Number of 1 Bits
- [ ] Counting Bits
- [ ] Missing Number
- [ ] Reverse Bits

### Dynamic Programming (11/11)
- [ ] Climbing Stairs
- [ ] Coin Change
- [ ] Longest Increasing Subsequence
- [ ] Longest Common Subsequence
- [ ] Word Break
- [ ] Combination Sum IV
- [ ] House Robber
- [ ] House Robber II
- [ ] Decode Ways
- [ ] Unique Paths
- [ ] Jump Game

### Continue for all categories...

---

## 🔗 Resources

- **[Original Blind Post](https://www.teamblind.com/post/New-Year-Gift---Curated-List-of-Top-75-LeetCode-Questions-to-Save-Your-Time-OaM1orEU)**: The original post, dated December 30, 2018
- **[NeetCode Videos](https://neetcode.io/practice?tab=blind75)**: Free video solutions
- **[Tech Interview Handbook](https://www.techinterviewhandbook.org/best-practice-questions/)**: Updated approach
- **[Grind 75](https://www.techinterviewhandbook.org/grind75/)**: The evolved version with 169 problems

---

<div align="center">

## 🏆 The Journey to Success

**Remember**: The Blind 75 isn't just a list of problems - it's a carefully crafted journey through the essential patterns of computer science. Master these 75 problems, and you'll have the foundation to solve any coding interview question.

**"Success is where preparation and opportunity meet."**

*Good luck with your interviews! 🚀*

</div>

---

## 💡 Evolution: Grind 75

The original author later created **Grind 75**, an improved version that:
- Contains 169 problems (but shows 75 by default)
- Includes a customizable study plan
- Has better difficulty progression
- Provides time estimates for each problem

Consider exploring Grind 75 after mastering the original Blind 75!

---

<div align="center">

### 🔔 You Found the Shortcut. Don't Lose It.

New questions, papers, and strategies drop here **every single week**, before they surface anywhere else.

The engineers who land FAANG offers aren't the ones who *find* a resource. They're the ones who **never lose it**.

⚡ **One click. Every update. Zero effort.**

<a href="https://github.com/ombharatiya/FAANG-Coding-Interview-Questions/subscription">
  <img src="https://img.shields.io/badge/🔔 Watch This Repo-Get Every Update-blue?style=for-the-badge" alt="Watch Repo" />
</a>&nbsp;
<a href="https://github.com/ombharatiya/FAANG-Coding-Interview-Questions">
  <img src="https://img.shields.io/badge/⭐ Star-Show Support-yellow?style=for-the-badge" alt="Star Repo" />
</a>

**Follow [@ombharatiya](https://github.com/ombharatiya)** for exclusive tips, paper breakdowns, and career moves that never make it into the repo:

[![GitHub](https://img.shields.io/badge/GitHub-@ombharatiya-181717?style=flat-square&logo=github)](https://github.com/ombharatiya)
[![Twitter](https://img.shields.io/badge/Twitter-@ombharatiya-1DA1F2?style=flat-square&logo=twitter)](https://twitter.com/ombharatiya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ombharatiya-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/ombharatiya)

**Preparing for a loop right now?** Book a mock interview or a 1:1 mentorship session with the maintainer: [Engine Bogie](https://enginebogie.com/u/ombharatiya) for mock interviews, [Topmate](https://topmate.io/ombharatiya) for mentorship and consultancy.

</div>