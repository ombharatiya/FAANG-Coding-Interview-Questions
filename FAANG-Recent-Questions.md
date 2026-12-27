# FAANG / MAANG+ Most Recently Asked Coding Interview Questions

> A comprehensive list of the most recently asked coding interview questions at top tech companies (2025-2026). Questions are organized by company and topic to help you prepare effectively. Last updated December 2026.
>
> **Looking for AI labs?** DeepMind, xAI, Mistral, Perplexity, Scale AI, Cohere, Cursor, Waymo, Sierra, Glean and more live in the companion [AI Labs & AI Companies guide](./AI-Companies-Interview-Questions.md).

> **More from this repo**: [All guides](./README.md) | [AI labs](./AI-Companies-Interview-Questions.md) | [System design](./SYSTEM_DESIGN_INTERVIEW.md) | [ML interviews](./ML_INTERVIEW_PREP.md) | [Blind 75](./Blind-75.md) | [NeetCode 150](./NeetCode-150.md)

## The Single Biggest Change in 2026: AI-Assisted Rounds

The format shifted more in the last year than in the previous five. The table covers what each company allows, checked in December 2026. Links go to the company's own page or to the press report; everything else comes from candidate reports, so confirm with your recruiter.

| Company | AI policy in interviews |
| ------- | ----------------------- |
| **Meta** | Using the assistant is expected in the AI-Native Coding Interview: CoderPad with Claude, ChatGPT, Gemini or Meta's own models, and no outside tools. [Meta's hiring page](https://www.metacareers.com/hiring-process/) says design interviews run in CoderPad with Mermaid and the same assistant. Through E6 the round usually replaces one of two onsite coding rounds. Some 2026 loops were described as two AI rounds, and E7+ reports describe a single coding round that is AI-enabled. |
| **Google** | A "code comprehension" round with Gemini as the only assistant. Google still calls it a pilot, but it has [rolled out more broadly](https://www.businessinsider.com/google-interview-process-ai-gemini-coding-comprehension-software-engineer-2026-10) since May 2026, and AI fluency is now a stated requirement for every software engineering job. Other rounds are AI-free, and many loops include at least one in-person round. |
| **Amazon** | The SDE online assessment can include a repository-debugging task with a built-in assistant ([Amazon's announcement](https://www.aboutamazon.com/news/workplace/artificial-intelligence-resume-jobs-hiring-amazon)). In most reports it explains code and errors but will not write the fix. Live coding rounds still ban AI: Amazon's guidelines, [as ITPro quotes them](https://www.itpro.com/business/careers-and-training/amazon-bans-ai-tools-during-job-interviews), say no GenAI tools "unless explicitly permitted". |
| **Apple** | Nothing published, and it varies by team. An AI-assisted round has been reported in some SWE loops since late April 2026, usually closer to a design conversation about using agents than to live prompting. Most loops still have none. |
| **Netflix** | Nothing published. Some early-career loops open with a two-part CodeSignal assessment, one part of which may be AI-assisted. |
| **Microsoft** | Team-dependent: mostly CoreAI, Copilot and GitHub teams, usually in your own IDE. Ask your recruiter: [Microsoft's hiring tips](https://careers.microsoft.com/v2/global/en/hiring-tips.html) want your own skills "without outside assistance unless explicitly permitted". |
| **LinkedIn** | "Coding with AI" is one of two onsite coding rounds, scored 1-4, where 3 passes. [LinkedIn's guide](https://careers.linkedin.com/Howwehire/ai-usage) bans AI in any live interview where it was not announced in advance. |
| **OpenAI** | [OpenAI's guide](https://openai.com/interview-guide/) says some formats allow AI, others test you without it, and your prep material says which. The live format that allows it is the agentic coding round, which some candidates can now choose for the technical screen. Take-homes allow AI for Applied AI roles. |
| **Anthropic** | [Off unless told otherwise](https://www.anthropic.com/candidate-ai-guidance). Allowed on the performance take-home and in an onsite round where you review four pull requests and then improve one. |
| **Stripe** | Since mid-2026 the onsite, and some senior phone screens, include an AI Programming Exercise on HackerRank with an embedded assistant. Integration and Bug Squash stay AI-free. |
| **DoorDash** | "AI Code Craft": 60 minutes in your own IDE with a real coding agent and full screen share. A chat tab is not enough. Every other live round bans AI. |
| **Uber** | [Uber's guide](https://jobs.uber.com/en/uber-interview-guide/backend-engineering-interview-guide/) says AI is off unless your recruiter says otherwise, and that some technical interviews provide an AI agent in the coding environment. |
| **Databricks** | No AI round reported in standard SWE loops. Solutions architect and forward-deployed loops include a vibe coding round, and November 2026 intern invites list an "AI-Assisted Algorithms" round. |
| **Rippling** | AI is optional in every round and the choice changes the rubric: AI-assisted work is graded against AI-assisted expectations. The phone screen runs in your own IDE with your own tools; pasting model output without tests or a defense is a rejection. |
| **Sierra** | Removed algorithm interviews entirely. Plan -> Build (2h with any AI) -> Review. |
| **Tesla** | Googling allowed; LLM use at interviewer discretion. |
| **NVIDIA** | Unapproved tools such as ChatGPT disqualify you, and you complete an in-person interview at an NVIDIA office before any offer ([NVIDIA's hiring page](https://www.nvidia.com/en-us/about-nvidia/careers/how-we-hire/)). |
| **ByteDance / TikTok** | Banned in the online assessment and in most technical rounds. One July 2026 TikTok screen was announced as AI-assisted in the candidate's own IDE, so read the invitation. |
| **Palantir, Airbnb** | No AI-assisted round reported. Palantir bans AI explicitly. |

**Outside this list**: Atlassian, Bloomberg (two AI codebase rounds in the 2027 campus loop), [Canva](https://www.canva.dev/blog/engineering/yes-you-can-use-ai-in-our-interviews/), [Coinbase](https://www.coinbase.com/blog/interviewing-engineers-in-the-ai-era-lessons-from-a-year-of-rebuilding), Datadog, Instacart and Shopify also run AI rounds, and [some Red Hat teams](https://www.redhat.com/en/jobs/ai-usage-guidelines) allow AI tools in technical interviews. Snowflake, Lyft and Robinhood tell candidates not to use AI in live interviews. So do [Salesforce](https://www.salesforce.com/blog/salesforce-candidate-interview-tips/) and [JPMorganChase](https://www.jpmorganchase.com/content/dam/jpmorganchase/documents/careers/jpmc-ec-application-reflection.pdf), unless they ask for it, and [IBM](https://www.ibm.com/careers/application-process) with no exception. The exact sentence of 34 employers, with the source and the day it was read: [Can you use AI in an interview?](https://interviewwhisperer.app/can-you-use-ai-in-an-interview)

Where AI is allowed, the rubric moved to **verification**: test before you trust, and explain the output. Where it is banned, expect proctoring, in-person rounds, and debug-the-supplied-code formats instead.

## How to Prepare for AI-Assisted Interview Rounds (2026 Guide)

"AI round" now means at least four different interviews. Practice for the wrong one is mostly wasted, so find out which one you have first.

### Ask Your Recruiter These Questions First

- Which of my rounds allow AI, and is using it expected or optional? Using AI in a round where it was not announced gets you rejected almost everywhere.
- Whose assistant is it: one built into CoderPad or HackerRank, or my own editor and agent?
- Can the assistant edit files and run tests, or does it only answer in a chat panel?
- Is there a practice environment, and can I open it before the day?
- Which rounds are in person, and what do I write on: a whiteboard, a supplied laptop or my own machine?

Watch the names. For some ML and research roles at Meta, a round called "AI coding" was ordinary algorithms with no assistant at all.

### The Four Formats and How Each Is Graded

| Format | Where it is reported | What you do | What decides it |
| ------ | -------------------- | ----------- | --------------- |
| Repository debugging | Amazon online assessment, Meta's first phase, Bloomberg's first campus round | Fix planted bugs until visible and hidden tests pass | Reading the code before editing, reproducing the bug, covering cases the visible tests miss |
| Extend a supplied codebase in stages | Meta, Google, LinkedIn, Atlassian, Stripe | Each stage adds a requirement or a larger input | Keeping the design open, verifying each change, explaining why the code is correct |
| Build with your own agent | DoorDash, OpenAI's agentic round, Rippling, Shopify, Sierra | Scope an ambiguous feature, direct the agent, ship something that runs | Requirements and output format agreed up front, tests, small reviewable changes |
| Pull request review | Anthropic, Datadog, a Sierra pilot | Explain what each change does, decide what blocks a merge, then improve one | Tracing the call path yourself before repeating a bug the assistant claims to have found |

### A 60-Minute Plan That Works in Most AI Rounds

1. **Minutes 0-8: read.** Open the README, the entry point and the tests. Say out loud what each module does. Candidates who skipped this step name it as their biggest regret.
2. **Minutes 8-12: agree on the contract.** Restate the requirement, the output format and the edge cases, including empty input. One DoorDash candidate lost ground for never defining the output format.
3. **Minutes 12-20: first bug or first stage, mostly by hand.** Some interviewers ask you not to use the assistant here, and solving it yourself builds confidence early.
4. **Minutes 20-45: build in small steps.** Name the algorithm yourself, then ask for one function at a time. Read every line before you accept it. A change too large to review is a change you cannot defend.
5. **Minutes 45-55: test and scale.** Write the test that would prove the change wrong, run it, then discuss complexity, concurrency and failure handling.
6. **Minutes 55-60: summarize.** Say what you would refactor, what you did not verify, and why.

Pick the fastest model that is good enough. LinkedIn candidates and interviewers both report that the largest model can be too slow to finish, and Stripe candidates report the page slowing down under heavy use. Keep a plan for the assistant stalling or being wrong.

### Questions You Will Be Asked About Your Use of AI

- Why do you trust this code when you did not write it? (Stripe)
- Why did you write this part by hand instead of using the assistant? (Stripe)
- Walk through a concrete AI-assisted workflow: what you delegated, what context you protected, how you verified the output. (Amazon)
- Do you ever give an assistant full ownership of a project, and how do you use it for debugging? (Google)
- How do you choose between models and tools? (DoorDash)

Prepare two real examples: one where the assistant saved you time, and one where it was wrong and you caught it.

### Two-Week Practice Plan

1. **Days 1-3**: solve medium problems without AI. If you cannot solve a problem alone, the assistant rarely rescues you, and candidates who passed these rounds say so themselves.
2. **Days 4-7**: take a small open-source project with tests, break three things, and fix them with an assistant that is only allowed to explain.
3. **Days 8-10**: build a multi-file feature in 60 minutes with the tool your company uses, recording your screen. Watch it back and count the changes you accepted without reading.
4. **Days 11-12**: review four real pull requests in 55 minutes, then improve one.
5. **Days 13-14**: one mock interview with a person who asks "why?" after every accepted change.

### In-Person Rounds Are Back

The other answer to AI cheating is a room with a whiteboard. NVIDIA requires an in-person interview before any offer. Snowflake holds one of its coding interviews in person. Google has put at least one in-person round back into many loops, and late-2026 reports describe two virtual rounds followed by two onsite. Practice on a whiteboard or on paper: no autocomplete, no test runner, and you trace the code by hand.

**Sources**: the company pages linked in the table above, plus [Datadog's AI guidelines](https://careers.datadoghq.com/candidate-experience/interviewing-at-datadog-ai-guidelines/), [Canva on AI interviews](https://www.canva.dev/blog/engineering/ai-interview-success/), [DoorDash's AI policy](https://careersatdoordash.com/blog/doordash-stance-ai-interviewing/), [Coinbase on rebuilding its loop](https://www.coinbase.com/blog/interviewing-engineers-in-the-ai-era-lessons-from-a-year-of-rebuilding) and the [Nyrion AI coding interview index](https://nyrion.ai/companies) (CC BY 4.0).

## Table of Contents

- [How to Prepare for AI-Assisted Interview Rounds (2026 Guide)](#how-to-prepare-for-ai-assisted-interview-rounds-2026-guide)
- [Meta (formerly Facebook)](#meta-formerly-facebook)
  - [Arrays and Strings](#meta-arrays-and-strings)
  - [Linked Lists](#meta-linked-lists)
  - [Trees and Graphs](#meta-trees-and-graphs)
  - [Recursion and Backtracking](#meta-recursion-and-backtracking)
  - [Sorting and Searching](#meta-sorting-and-searching)
  - [Dynamic Programming](#meta-dynamic-programming)
  - [Design](#meta-design)
  - [Custom and AI-Round Problems](#meta-custom-and-ai-round-problems-2026)
  - [System Design](#meta-system-design-2026-reports)
- [Amazon](#amazon)
  - [Arrays and Strings](#amazon-arrays-and-strings)
  - [Sliding Window and Two Pointers](#amazon-sliding-window-and-two-pointers)
  - [Trees and Graphs](#amazon-trees-and-graphs)
  - [Heaps and Priority Queues](#amazon-heaps-and-priority-queues)
  - [Dynamic Programming](#amazon-dynamic-programming)
  - [Design](#amazon-design)
  - [Custom OA Problems](#amazon-custom-oa-problems-2026-hackerrank)
  - [System Design](#amazon-system-design)
- [Apple](#apple)
  - [Arrays and Strings](#apple-arrays-and-strings)
  - [Trees and Graphs](#apple-trees-and-graphs)
  - [Design and System Coding](#apple-design-and-system-coding)
  - [Custom Problems](#apple-custom-problems)
  - [System Design](#apple-system-design)
- [Netflix](#netflix)
  - [System Design Coding](#netflix-system-design-coding)
  - [Algorithms](#netflix-algorithms)
  - [Custom Problems](#netflix-custom-problems)
  - [System Design](#netflix-system-design)
- [Google](#google)
  - [Arrays and Strings](#google-arrays-and-strings)
  - [Trees and Graphs](#google-trees-and-graphs)
  - [Dynamic Programming](#google-dynamic-programming)
  - [Binary Search and Special Topics](#google-binary-search-and-special-topics)
  - [Custom Problems](#google-custom-problems)
  - [System Design](#google-system-design)
- [Microsoft](#microsoft)
  - [Arrays and Strings](#microsoft-arrays-and-strings)
  - [Linked Lists](#microsoft-linked-lists)
  - [Trees and Graphs](#microsoft-trees-and-graphs)
  - [Design and Hard Problems](#microsoft-design-and-hard-problems)
  - [Custom Problems](#microsoft-custom-problems-2025-2026)
  - [System Design](#microsoft-system-design)
- [LinkedIn](#linkedin)
  - [Data Structure Design](#linkedin-data-structure-design)
  - [Trees and Graphs](#linkedin-trees-and-graphs)
  - [Arrays and DP](#linkedin-arrays-and-dp)
  - [Custom Problems](#linkedin-custom-problems)
  - [System Design](#linkedin-system-design)
- [OpenAI](#openai)
  - [Core Custom Problems](#openai-core-custom-problems)
  - [LeetCode-Equivalent Problems](#openai-leetcode-equivalent-problems)
  - [System Design](#openai-system-design)
  - [ML and AI Technical](#openai-ml-and-ai-technical)
- [Anthropic](#anthropic)
  - [Core Custom Coding Problems](#anthropic-core-custom-coding-problems)
  - [LeetCode Practice](#anthropic-leetcode-practice-mapped-to-focus-areas)
  - [System Design](#anthropic-system-design)
  - [ML and AI Safety](#anthropic-ml-and-ai-safety)
- [Palantir](#palantir)
  - [Coding Problems](#palantir-coding-problems)
  - [OA Problems](#palantir-oa-problems-2026-hackerrank-3-part)
  - [System Design](#palantir-system-design)
  - [Unique Rounds](#palantir-unique-rounds)
- [Tesla](#tesla)
  - [Algorithms](#tesla-algorithms)
  - [System Design](#tesla-system-design)
  - [Embedded Systems](#tesla-embedded-systems)
- [Databricks](#databricks)
  - [Algorithms and Design](#databricks-algorithms-and-design)
  - [Custom Problems](#databricks-custom-problems)
  - [Concurrency (Dedicated Round)](#databricks-concurrency-dedicated-round)
  - [System Design](#databricks-system-design)
- [Stripe](#stripe)
  - [Coding and Integration](#stripe-coding-and-integration)
  - [Bug Squash and API Design](#stripe-bug-squash-and-api-design)
- [NVIDIA](#nvidia)
  - [Algorithms](#nvidia-algorithms)
  - [Custom Problems](#nvidia-custom-problems-2026)
  - [GPU and Systems](#nvidia-gpu-and-systems)
  - [System Design](#nvidia-system-design)
- [Uber](#uber)
  - [Algorithms](#uber-algorithms)
  - [Custom Problems (Machine Coding)](#uber-custom-problems-machine-coding)
  - [System Design](#uber-system-design)
- [ByteDance / TikTok](#bytedance--tiktok)
  - [Algorithms](#bytedance-algorithms)
  - [Custom Problems](#bytedance-custom-problems)
  - [System Design](#bytedance-system-design)
- [Airbnb](#airbnb)
  - [Algorithms](#airbnb-algorithms)
  - [System Design](#airbnb-system-design)
- [DoorDash](#doordash)
  - [Algorithms](#doordash-algorithms)
  - [AI-Assisted and Custom Rounds](#doordash-ai-assisted-and-custom-rounds)
  - [System Design](#doordash-system-design)
- [Anduril](#anduril)
  - [Custom Problems](#anduril-custom-problems)
  - [LeetCode Practice](#anduril-leetcode-practice-mapped-to-reported-topics)
  - [System Design](#anduril-system-design)
- [Figma](#figma)
  - [Coding Problems](#figma-coding-problems)
  - [LeetCode Practice](#figma-leetcode-practice-mapped-to-reported-topics)
  - [System Design](#figma-system-design)
  - [Frontend Deep Dive](#figma-frontend-deep-dive-frontend-roles)
- [Ramp](#ramp)
  - [Coding Problems](#ramp-coding-problems)
  - [LeetCode Practice](#ramp-leetcode-practice-mapped-to-reported-topics)
  - [System Design](#ramp-system-design)
- [Rippling](#rippling)
  - [Coding Problems](#rippling-coding-problems)
  - [LeetCode Practice](#rippling-leetcode-practice-mapped-to-reported-topics)
  - [System Design](#rippling-system-design)
- [AI Labs & AI Companies](./AI-Companies-Interview-Questions.md), separate guide: DeepMind, xAI, Mistral, Perplexity, Scale AI, Cohere, Cursor, Waymo, and 10+ more
- [More Companies: Questions Reported October to December 2026](#more-companies-questions-reported-october-to-december-2026)
- [Topic-wise Questions](#topic-wise-questions)
  - [Array Manipulation](#array-manipulation)
  - [Trees and Graphs](#trees-and-graphs)
  - [Dynamic Programming](#dynamic-programming)
  - [Design](#design)
  - [Concurrency and Systems (Rising Category)](#concurrency-and-systems-rising-category)
  - [Machine Learning](#machine-learning)
  - [ML Coding From Scratch (Asked at AI Labs)](#ml-coding-from-scratch-asked-at-ai-labs)

---

## Meta (formerly Facebook)

> **2025-2026 Trends**: De-emphasis of DP, rise of expression parsing/stack problems, streaming and sparse data, speed and clean code prioritized over brute force. ~26% Easy, 60% Medium, 14% Hard.
>
> **New in 2026**: the AI-enabled coding round, which Meta now calls the AI-Native Coding Interview. 60 min in a 3-panel CoderPad (file explorer, editor, AI chat) with Claude, ChatGPT, Gemini or Meta's own models. Most reports say the assistant answers in chat and you paste; a few newer ones say it edits files, so check in the practice pad. Three phases: (1) fix a non-algorithmic bug, (2) build a 120+ line feature with AI expected, (3) optimize for larger datasets. Scored on problem solving, code quality, **verification of AI output**, and communication. Through E6 it normally replaces one of the two onsite coding rounds, so a traditional round remains. Rollout covers SWE and EM roles up through E7/M2. Reports differ for E7 and above: several 2026 guides say those loops have a single coding round and it is the AI-enabled one. Candidates report the in-interview AI is weaker than in practice mode. The behavioral round carries more weight than before and can downlevel E5 to E4 on its own. Candidates increasingly get *variants* of tagged problems rather than the originals. Two problems in 35 minutes for traditional rounds -- speed is king.
>
> **October-November 2026**: Meta's hiring page says candidates are expected to use the assistant, lists nine supported languages, and says design interviews run in CoderPad with Mermaid and the same assistant. One recruiter described an "AI native" E5/E6 loop with two AI coding rounds, so ask how many of yours are AI-enabled. The name can mislead: two ML and research candidates sat an "AI coding" round that was conventional algorithms with no assistant.

### Meta Arrays and Strings

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Minimum Remove to Make Valid Parentheses](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses) | Medium |
| 2 | [Valid Palindrome II](https://leetcode.com/problems/valid-palindrome-ii) | Easy |
| 3 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome) | Easy |
| 4 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k) | Medium |
| 5 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self) | Medium |
| 6 | [Move Zeroes](https://leetcode.com/problems/move-zeroes) | Easy |
| 7 | [Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii) | Medium |
| 8 | [Buildings With an Ocean View](https://leetcode.com/problems/buildings-with-an-ocean-view) | Medium |
| 9 | [Custom Sort String](https://leetcode.com/problems/custom-sort-string) | Medium |
| 10 | [Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum) | Medium |
| 11 | [Add Strings](https://leetcode.com/problems/add-strings) | Easy |
| 12 | [Maximum Swap](https://leetcode.com/problems/maximum-swap) | Medium |
| 13 | [Valid Word Abbreviation](https://leetcode.com/problems/valid-word-abbreviation) | Easy |
| 14 | [Merge Strings Alternately](https://leetcode.com/problems/merge-strings-alternately) | Easy |
| 15 | [Diagonal Traverse](https://leetcode.com/problems/diagonal-traverse) | Medium |
| 16 | [Next Permutation](https://leetcode.com/problems/next-permutation) | Medium |
| 17 | [Interval List Intersections](https://leetcode.com/problems/interval-list-intersections) | Medium |
| 18 | [Validate IP Address](https://leetcode.com/problems/validate-ip-address) | Medium |
| 19 | [Remove All Adjacent Duplicates in String II](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string-ii) | Medium |
| 20 | [Greatest Common Divisor of Strings](https://leetcode.com/problems/greatest-common-divisor-of-strings) | Easy |
| 21 | [Toeplitz Matrix](https://leetcode.com/problems/toeplitz-matrix) | Easy |
| 22 | [Find the Length of the Longest Common Prefix](https://leetcode.com/problems/find-the-length-of-the-longest-common-prefix) | Medium |
| 23 | [Longest Substring with At Most K Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters) | Medium |
| 24 | [Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable) | Medium |
| 25 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive) | Hard |
| 26 | [Integer to English Words](https://leetcode.com/problems/integer-to-english-words) | Hard |
| 27 | [Kth Missing Positive Number](https://leetcode.com/problems/kth-missing-positive-number) | Easy |

### Meta Linked Lists

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists) | Easy |
| 2 | [Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer) | Medium |
| 3 | [Reorder List](https://leetcode.com/problems/reorder-list) | Medium |
| 4 | [Insert into a Sorted Circular Linked List](https://leetcode.com/problems/insert-into-a-sorted-circular-linked-list) | Medium |
| 5 | [Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list) | Medium |

### Meta Trees and Graphs

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Binary Tree Vertical Order Traversal](https://leetcode.com/problems/binary-tree-vertical-order-traversal) | Medium |
| 2 | [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree) | Medium |
| 3 | [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view) | Medium |
| 4 | [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree) | Easy |
| 5 | [Clone Graph](https://leetcode.com/problems/clone-graph) | Medium |
| 6 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium |
| 7 | [Accounts Merge](https://leetcode.com/problems/accounts-merge) | Medium |
| 8 | [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix) | Medium |
| 9 | [Making a Large Island](https://leetcode.com/problems/making-a-large-island) | Hard |
| 10 | [Range Sum of BST](https://leetcode.com/problems/range-sum-of-bst) | Easy |
| 11 | [Lowest Common Ancestor of a Binary Tree III](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree-iii) | Medium |
| 12 | [All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree) | Medium |
| 13 | [Convert BST to Sorted Doubly Linked List](https://leetcode.com/problems/convert-binary-search-tree-to-sorted-doubly-linked-list) | Medium |
| 14 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin) | Medium |
| 15 | [Sum Root to Leaf Numbers](https://leetcode.com/problems/sum-root-to-leaf-numbers) | Medium |
| 16 | [Max Area of Island](https://leetcode.com/problems/max-area-of-island) | Medium |
| 17 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium |
| 18 | [Diagonal Traverse II](https://leetcode.com/problems/diagonal-traverse-ii) | Medium |
| 19 | [Course Schedule](https://leetcode.com/problems/course-schedule) | Medium |

### Meta Recursion and Backtracking

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number) | Medium |
| 2 | [Permutations](https://leetcode.com/problems/permutations) | Medium |
| 3 | [Subsets](https://leetcode.com/problems/subsets) | Medium |
| 4 | [Remove Invalid Parentheses](https://leetcode.com/problems/remove-invalid-parentheses) | Hard |
| 5 | [Expression Add Operators](https://leetcode.com/problems/expression-add-operators) | Hard |
| 6 | [Strobogrammatic Number II](https://leetcode.com/problems/strobogrammatic-number-ii) | Medium |

### Meta Sorting and Searching

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Random Pick with Weight](https://leetcode.com/problems/random-pick-with-weight) | Medium |
| 2 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array) | Medium |
| 3 | [Find Peak Element](https://leetcode.com/problems/find-peak-element) | Medium |
| 4 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium |
| 5 | [Pow(x, n)](https://leetcode.com/problems/powx-n) | Medium |
| 6 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements) | Medium |

### Meta Dynamic Programming

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock) | Easy |
| 2 | [Word Break](https://leetcode.com/problems/word-break) | Medium |
| 3 | [Decode Ways](https://leetcode.com/problems/decode-ways) | Medium |
| 4 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring) | Medium |

### Meta Design

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 2 | [Dot Product of Two Sparse Vectors](https://leetcode.com/problems/dot-product-of-two-sparse-vectors) | Medium |
| 3 | [Design Tic-Tac-Toe](https://leetcode.com/problems/design-tic-tac-toe) | Medium |
| 4 | [Nested List Weight Sum](https://leetcode.com/problems/nested-list-weight-sum) | Medium |

### Meta Custom and AI-Round Problems (2026)

| No. | Problem | Category | Description |
| --- | ------- | -------- | ----------- |
| 1 | Maze Solver with Path Printing | AI-Enabled Round | The most reported AI-round problem, still in use Nov 2026. A ladder inside an existing codebase: fix a rendering bug, implement the search, then add directional gates, keys and larger inputs |
| 2 | Maximize Unique Characters from Word List | AI-Enabled Round | Staged build + optimization (greedy -> trie switch forced by tests) |
| 3 | Card Game: Find Three Cards Summing to 15 | AI-Enabled Round | Fix a bug in a supplied simulator, write a strategy, benchmark how good it is, then improve it (still in use Nov 2026) |
| 4 | Friend Recommendation System | AI-Enabled Round / Graphs | Build then optimize for larger datasets |
| 5 | Task Management System | OOP / Design | Design and implement a small task manager class |
| 6 | Merge 3 Sorted Arrays | Arrays | Merge-k variant restricted to 3 arrays; follow-ups on duplicates |
| 7 | Minimum element per binary-tree level | Trees / BFS | Reported in late-2025 infra screens with matrix distance calculation |
| 8 | Kitchen Orders | AI-Enabled Round | An order has several dishes, each dish is a fixed sequence of station steps, and every step belongs to one of three chefs; schedule the whole order (onsite, Nov 2026) |
| 9 | Compiler time and memory cost | AI-Enabled Round | Estimate the cost of compiling a set of modules with dependencies (2026) |
| 10 | Dot product of run-length encoded vectors | Arrays / Two Pointers | Vectors stored as [value, count] runs; multiply two of them without expanding (onsite, Oct and Nov 2026) |
| 11 | Shortest unique prefix of every word | Trie / Strings | For each word return the shortest prefix no other word shares (phone screen, Oct 2026) |
| 12 | Same-length word with one wrong character | Strings / Hashing | Given a typed word, find a dictionary word of equal length that differs in exactly one position, then improve the time complexity (ML onsite, Oct 2026) |
| 13 | In-memory banking system | OA (CodeSignal) | One class, 90 minutes, four levels, each adding behavior to the last; the most reported Meta online assessment (Nov 2026) |
| 14 | Multi-head attention from scratch | ML Coding | Scaled dot-product attention, then the forward pass of a multi-head layer (Nov 2026) |
| 15 | Why do classifier logits differ slightly between batched and sequential inputs? | ML Debugging | Diagnose the numerical difference and say how you would handle it (ML onsite, Oct 2026) |

### Meta System Design (2026 reports)

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design "People You May Know" friend recommendations | Candidate generation from graph proximity, batch vs online freshness, ranking labels and signals, filters for existing friends, pending requests, blocks and privacy, high-degree and brand-new users (onsite, Sep 2026) |
| 2 | Design 24-hour ephemeral Stories | Direct-to-storage upload and CDN delivery, the tray of followed accounts with unwatched stories on every app open, hard 24-hour expiry vs background cleanup, per-viewer watched state (onsite, Sep 2026) |
| 3 | Design a reliable notification system | Storage choices, recipient fanout, behavior under high traffic, idempotent delivery (Senior+, Aug 2026) |
| 4 | Scale a cache or rate limiter across machines | Pick one, define its single-node behavior, then shard, replicate and handle hot keys (Aug 2026) |
| 5 | Design ride requests, driver matching and trip state | Request to match to pickup to completion, recording the trip outcome, consistency of state transitions (Sep 2026) |
| 6 | Design an ad click and impression aggregator | Ingest at Meta scale, aggregate by window, serve counts to advertisers; late and duplicate events (phone and onsite, Nov 2026) |
| 7 | Design an ML system that detects weapon sales in ads or marketplace posts | Define the policy target first: an offer to sell needs different labels from any depiction of a weapon (ML design, Nov 2026) |
| 8 | Design nearby place recommendations for moving users | Fresh location signal, candidate generation by distance, ranking, cold start (ML design, Oct 2026) |
| 9 | Design copyright-infringement detection for uploaded images or video | Fingerprinting vs embeddings, reference catalog scale, precision and appeals (ML design, Nov 2026) |
| 10 | Design an agent that investigates and triages issues for a large pipeline | Tool access, evidence gathering, when to escalate to a person, evaluation (AI design, Nov 2026) |

---

## Amazon

> **2025-2026 Trends**: Practical, real-world framing. Heap-based reasoning emphasized. OA structure: Q1 is Array/String/Sliding Window, Q2 is Graph/Trees/DP/Heap. ~19% Easy, 60% Medium, 21% Hard.
>
> **New in 2026**: HackerRank OA = 2 coding problems (~70 min) + Work Simulation (~20 min) + Work Style Assessment (~10-20 min); the SDE II OA adds a 20-minute System Design scenario section. ~75-80% of OA problems are Medium, wrapped in Amazon-themed framing (servers, warehouses, parcels). Onsite is ~50/50 coding vs Leadership Principles in every round, plus Bar Raiser. Rising: weighted-shortest-path/Dijkstra problems; system design now probes deployment topology and on-call readiness.
>
> **AI-assisted OA section reported since mid-2026**: some SDE I, intern, and SDE II candidates (July 2026 reports from India and the US) get a repository-debugging task alongside the DSA questions: fix several bugs in an existing application with an embedded assistant and pass visible plus hidden tests that encode validation, idempotency, authorization, and state-transition requirements. The format is not universal and differs by country; live coding rounds remain AI-free. Amazon also rotates custom OA problem sets aggressively, so pattern prep beats memorization. Under-prepared LPs to watch: "Have Backbone, Disagree & Commit", "Are Right A Lot", "Frugality".
>
> **Late-September 2026 OA report (Software Engineer, AI roles)**: the OA paired an AI-assisted Spring Boot bug-fix task (a movie search that must satisfy five rules, tests first, no endpoint contract changes) with two Hard algorithm problems (maximize bitwise AND under an increment budget; minimum-conflict string interleaving). New-grad screens in August 2026 included a full-stack debugging task (repair a Django POST endpoint and its React contract) and a question asking you to walk through a concrete AI-assisted engineering workflow: what you delegated, what context you protected, how you verified the output.
>
> **October-November 2026**: in most reports the OA assistant explains code and errors but declines to write the fix. A perfect score is not required: one candidate passed three of six tests on the AI task and still got the offer.

### Amazon Arrays and Strings

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum) | Easy |
| 2 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium |
| 3 | [Group Anagrams](https://leetcode.com/problems/group-anagrams) | Medium |
| 4 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self) | Medium |
| 5 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray) | Medium |
| 6 | [Rotate Image](https://leetcode.com/problems/rotate-image) | Medium |
| 7 | [3Sum](https://leetcode.com/problems/3sum) | Medium |
| 8 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard |
| 9 | [Integer to English Words](https://leetcode.com/problems/integer-to-english-words) | Hard |
| 10 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k) | Medium |
| 11 | [Maximum Frequency After Subarray Operation](https://leetcode.com/problems/maximum-frequency-after-subarray-operation) | Medium |
| 12 | [Max Difference You Can Get From Changing an Integer](https://leetcode.com/problems/max-difference-you-can-get-from-changing-an-integer) | Medium |
| 13 | [Analyze User Website Visit Pattern](https://leetcode.com/problems/analyze-user-website-visit-pattern) | Medium |
| 14 | [Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array) | Medium |
| 15 | [Max Points on a Line](https://leetcode.com/problems/max-points-on-a-line) | Hard |

### Amazon Sliding Window and Two Pointers

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters) | Medium |
| 2 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring) | Hard |
| 3 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water) | Medium |
| 4 | [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement) | Medium |
| 5 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum) | Hard |

### Amazon Trees and Graphs

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium |
| 2 | [Course Schedule](https://leetcode.com/problems/course-schedule) | Medium |
| 3 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges) | Medium |
| 4 | [Word Ladder](https://leetcode.com/problems/word-ladder) | Hard |
| 5 | [Making a Large Island](https://leetcode.com/problems/making-a-large-island) | Hard |
| 6 | [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree) | Medium |
| 7 | [Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal) | Medium |
| 8 | [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree) | Easy |
| 9 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard |
| 10 | [Word Search II](https://leetcode.com/problems/word-search-ii) | Hard |
| 11 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary) | Hard |
| 12 | [Word Search](https://leetcode.com/problems/word-search) | Medium |
| 13 | [Evaluate Division](https://leetcode.com/problems/evaluate-division) | Medium |

### Amazon Heaps and Priority Queues

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array) | Medium |
| 2 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements) | Medium |
| 3 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists) | Hard |
| 4 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream) | Hard |
| 5 | [Reorganize String](https://leetcode.com/problems/reorganize-string) | Medium |
| 6 | [Task Scheduler](https://leetcode.com/problems/task-scheduler) | Medium |
| 7 | [Maximize Y-Sum by Picking a Triplet of Distinct X-Values](https://leetcode.com/problems/maximize-ysum-by-picking-a-triplet-of-distinct-xvalues) | Medium |
| 8 | [Minimum Cost to Connect Sticks](https://leetcode.com/problems/minimum-cost-to-connect-sticks) | Medium |
| 9 | [The Skyline Problem](https://leetcode.com/problems/the-skyline-problem) | Hard |
| 10 | [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self) | Hard |
| 11 | [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream) | Easy |

### Amazon Dynamic Programming

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring) | Medium |
| 2 | [Coin Change](https://leetcode.com/problems/coin-change) | Medium |
| 3 | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray) | Medium |
| 4 | [Jump Game](https://leetcode.com/problems/jump-game) | Medium |
| 5 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock) | Easy |
| 6 | [Word Break II](https://leetcode.com/problems/word-break-ii) | Hard |
| 7 | [Burst Balloons](https://leetcode.com/problems/burst-balloons) | Hard |
| 8 | [Decode Ways](https://leetcode.com/problems/decode-ways) | Medium |
| 9 | [Word Break](https://leetcode.com/problems/word-break) | Medium |
| 10 | [Maximal Square](https://leetcode.com/problems/maximal-square) (onsite, Oct 2026) | Medium |

### Amazon Design

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 2 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1) | Medium |
| 3 | [LFU Cache](https://leetcode.com/problems/lfu-cache) | Hard |
| 4 | [Design In-Memory File System](https://leetcode.com/problems/design-in-memory-file-system) | Hard |
| 5 | [Design Search Autocomplete System](https://leetcode.com/problems/design-search-autocomplete-system) | Hard |
| 6 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium |
| 7 | [Reorder List](https://leetcode.com/problems/reorder-list) | Medium |

### Amazon Custom OA Problems (2026, HackerRank)

Amazon rotates a large bank of themed OA problems. Reported in 2026:

| No. | Problem | Difficulty | Pattern |
| --- | ------- | ---------- | ------- |
| 1 | Server Allocation Cost, customers pick servers with most idle instances; cost = max + min idle before selection | Medium | Heap simulation |
| 2 | Warehouse Distribution, maximize sum of the k/2 least-stocked warehouses from allocation logs | Medium | Binary search + greedy |
| 3 | Minimum Array Operations, min ops so every subarray of length > 1 has non-negative sum | Medium | Prefix-sum state reset |
| 4 | Bug Sorting by Frequency & Code, sort bug reports by frequency desc, then code asc | Medium | Hash + custom comparator |
| 5 | Server Security Level Grouping, minimize groups of equal/near-equal size per security level | Medium | Greedy / counting |
| 6 | Get DNA Sequence | Medium | Pattern matching |
| 7 | Distribute Parcels / Minimize Maximum Parcels | Medium | Load balancing / binary search |
| 8 | Suitable Warehouse Locations | Medium | Greedy / sorting |
| 9 | Check Similar Passwords | Medium | Strings / hashing |
| 10 | Min Cost To Add New Roads | Hard | MST / Union-Find |
| 11 | Dropped Requests | Hard | Sliding window / rate limiting |
| 12 | Checksum Logic | Hard | Simulation |
| 13 | Longest Match | Hard | Strings / DP |
| 14 | Min Subsegments | Hard | Greedy / partitioning |
| 15 | AI-assisted repository debugging: fix several planted bugs in an existing service with an embedded assistant; hidden tests cover validation, idempotency, and state transitions | Medium | Debugging (AI-assisted OA section, July 2026 reports) |
| 16 | Fix a buggy Spring Boot movie search against five rules: partial match, field selection, case-insensitive, popularity order with tie-breakers, published-only | Hard | AI-assisted debugging (SWE AI OA, Sep 2026): write tests per rule first, trace controller to repository, fix without changing the endpoint contract |
| 17 | Maximize bitwise AND of k elements after spending an increment budget | Hard | Greedy bit by bit from the top with shared-budget accounting (OA, Sep 2026) |
| 18 | Minimum priority conflicts when interleaving two lowercase strings | Hard | Interleave preserving each string's order; a conflict is a lower-priority letter before a higher one; DP over (i, j) (OA, Sep 2026) |
| 19 | Minimize grid inconvenience by adding one delivery center | Medium | Multi-source BFS for Chebyshev distance, then binary search on the answer with a bounding-box feasibility check (OA, Sep 2026) |
| 20 | Repair a Django POST endpoint and its React contract | Medium | Full-stack debugging (new grad, Aug 2026): validate required fields, resolve the user from the X-User-Id header, persist, return 201 in the shape React expects |
| 21 | Merge sorted event streams through an iterator | Medium | Heap-backed k-way merge exposed as next() and hasNext() without materializing all events (Sep 2026) |
| 22 | Message rate limiter over a timestamp stream | Medium | Decide per message whether it may print inside the window; Logger Rate Limiter re-skin (new grad, Aug 2026) |
| 23 | Priority message buffer with a size cap: when a new message overflows it, evict low priority first, then high, until it fits; drain() returns messages up to a total size limit | Medium | Queues / Design (onsite, Oct 2026) |
| 24 | Pizza price calculator: keep base, toppings, size and tax separate so the pricing rules can change | Medium | Object-oriented design (onsite, Oct 2026) |

### Amazon System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design a URL shortener | Hashing, storage, redirects (most-reported) |
| 2 | Design Amazon's recommendation system | Collaborative filtering, ranking, scale |
| 3 | Design a distributed rate limiter | Token bucket, distributed counters |
| 4 | Design a notification service | Fan-out, delivery guarantees |
| 5 | Design a parking lot (OOD) | Object modeling |
| 6 | Real-time error-log monitoring, 1M+ writes/sec with sub-second alerting | Kafka/Flink/Elasticsearch |
| 7 | Planet-scale storage; 100x traffic-spike handling; active-active global systems | Senior/Staff prompts |
| 8 | Design a video service with selectable resolutions | Transcoding, storage tiers, adaptive delivery (onsite, Oct 2026) |
| 9 | Design an inventory management system | Reservations, concurrent updates, preventing overselling (onsite, Oct 2026) |

---

## Apple

> **2025-2026 Trends**: Practical/applied problems over pure algo puzzles, real Apple workload framing (file dedup, iOS task simulation, API throttling). Stricter expectations on edge cases and memory behavior. Design-oriented coding (LRU Cache is most frequently reported).
>
> **There is still no single loop, and teams differ widely**: some teams ask standard LC mediums, embedded/hardware teams ask C/C++ memory/optimization, services teams ask API design or debug-broken-code, some skip LeetCode entirely for architecture or take-homes.
>
> **New in 2026**: design-style coding questions are disproportionately common (Time Based KV Store, Design Hit Counter, BST iterators); loops for experienced hires are getting longer, 8-9 rounds over several weeks reported; ICT4 candidates report up to 3 phone screens before onsite.
>
> **AI rounds are rare and team-specific**: most 2026 reports describe human-only interviews graded on correctness, memory behavior, and boundary handling rather than Hards. The exception is an AI-assisted round added to some SWE loops from late April 2026, which tends to become a design conversation about using agents.
>
> **September 2026 reports**: a Senior SWE candidate interviewing with Core Services and Apple Ads confirmed there was no AI-assisted round; an Austin IS&T ICT3 loop ran four rounds across one week (coding, technical, behavioral with the manager, system design), and IS&T and Ads teams can require Java on CoderPad. Technical screens lean on concurrency: a TTL token manager with a thread-safety follow-up (framed around an LLM application) and a first-successful-result-under-a-global-timeout problem were both reported in September 2026.
>
> **October-November 2026**: phone screens lean on LeetCode mediums with extensions (count subarrays with product below k, then equal to k, then print them), and onsite design prompts stay close to Apple's own stack: notifications that only target Apple devices, a sink service for hardware signals, role checks over an inheritance graph. One ICT3 candidate had an extra "AI" behavioral interview added after the main loop was finished.

### Apple Arrays and Strings

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum) | Easy |
| 2 | [3Sum](https://leetcode.com/problems/3sum) | Medium |
| 3 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium |
| 4 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses) | Easy |
| 5 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self) | Medium |
| 6 | [Group Anagrams](https://leetcode.com/problems/group-anagrams) | Medium |
| 7 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters) | Medium |
| 8 | [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement) | Medium |
| 9 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard |
| 10 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock) | Easy |
| 11 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k) | Medium |
| 12 | [Rotate Image](https://leetcode.com/problems/rotate-image) | Medium |
| 13 | [H-Index](https://leetcode.com/problems/h-index) | Medium |
| 14 | [Minimum Unique Word Abbreviation](https://leetcode.com/problems/minimum-unique-word-abbreviation) | Hard |
| 15 | [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array) | Medium |
| 16 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array) | Medium |
| 17 | [Permutations](https://leetcode.com/problems/permutations) | Medium |
| 18 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water) (phone screen, Nov 2026) | Medium |
| 19 | [Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k) (phone screen, Nov 2026; then count products equal to k, then print the subarrays) | Medium |

### Apple Trees and Graphs

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium |
| 2 | [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree) | Medium |
| 3 | [Course Schedule](https://leetcode.com/problems/course-schedule) | Medium |
| 4 | [Sum Root to Leaf Numbers](https://leetcode.com/problems/sum-root-to-leaf-numbers) | Medium |
| 5 | [Check Completeness of a Binary Tree](https://leetcode.com/problems/check-completeness-of-a-binary-tree) | Medium |
| 6 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard |
| 7 | [Bus Routes](https://leetcode.com/problems/bus-routes) | Hard |
| 8 | [Vertical Order Traversal of a Binary Tree](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree) | Hard |
| 9 | [Flood Fill](https://leetcode.com/problems/flood-fill) (both BFS and DFS required) | Easy |
| 10 | [Word Ladder](https://leetcode.com/problems/word-ladder) | Hard |
| 11 | [Coin Change](https://leetcode.com/problems/coin-change) | Medium |
| 12 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence) | Medium |
| 13 | [House Robber](https://leetcode.com/problems/house-robber) (circular II extension probed) | Medium |
| 14 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree) (phone screen, Nov 2026) | Medium |
| 15 | [Evaluate Division](https://leetcode.com/problems/evaluate-division) (phone screen, Nov 2026) | Medium |

### Apple Design and System Coding

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 2 | [Word Break](https://leetcode.com/problems/word-break) | Medium |
| 3 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements) | Medium |
| 4 | [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling) | Hard |
| 5 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays) | Hard |
| 6 | [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix) | Medium |
| 7 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store) | Medium |
| 8 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium |
| 9 | [Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure) | Medium |
| 10 | [Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator) (lazy inorder traversal) | Medium |
| 11 | [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks) | Easy |
| 12 | [Design a Food Rating System](https://leetcode.com/problems/design-a-food-rating-system) (phone screen, Nov 2026) | Medium |

### Apple Custom Problems

| No. | Problem | Category | Description |
| --- | ------- | -------- | ----------- |
| 1 | Memory-efficient ProRAW image decoder | Systems (ICT4) | Decode for iOS devices with <=1GB RAM |
| 2 | Lock-free queue for real-time watchOS sensor data | Concurrency (ICT4) | Lock-free implementation |
| 3 | Debug a PyTorch U-Net shape mismatch | ML Debugging | ML Engineer round |
| 4 | Bag-of-Words similarity search | ML Coding | ML Engineer round |
| 5 | Find Minimum Processing Rate | Binary Search | Koko-style binary search on answer (ML Engineer) |
| 6 | Minimum Cells to Bridge a Magic Grid | Graph / BFS | Islands/bridging grid hard |
| 7 | Library Management System | OOP Design | Actual class structure expected |
| 8 | AI agents for test coverage: design discussion on hallucination handling, oversight, and failure monitoring | AI Round (IC3) | Ran as a whiteboard design conversation in at least one 2026 loop; no live prompting required |
| 9 | Time-to-live token manager with renewal | Concurrency / Design (tech screen, Sep 2026) | generate, renew (only while unexpired) and count_unexpired, expiry wins ties at the same timestamp; part 2 makes it thread-safe under heavy concurrent reads and writes. Interviewer framed it around an LLM application |
| 10 | First successful result from parallel API calls under a global timeout | Concurrency (tech screen, Sep 2026) | Start all slow, failure-prone calls at once, return the first success, one deadline across all waits, tell "all failed" from "timed out", cancel in-flight work; follow-ups on hedged requests and capping concurrency at k |
| 11 | Merge two strings by longest suffix-prefix overlap | Strings (OA, Sep 2026) | Try both orders, keep the larger overlap, prefer the original order on ties, linear time (prefix function) |
| 12 | Count the nodes in a chain | Distributed / Message Passing (phone screen, Oct 2026) | Each node can talk only to its left and right neighbor and there is no coordinator; any node may be asked for the length |
| 13 | Diagonal walk on an 8 x 8 x 8 grid | DP / Probability (phone screen, Oct 2026) | A walker takes N random diagonal steps (N < 20) from a given cell; compute the probability with DP over position and steps left |
| 14 | Thread-safe linked list | Concurrency (onsite, Oct 2026) | insert, delete and read must be safe under many threads; start with one lock, then make it finer |

### Apple System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Redesign iCloud conflict resolution for 10M concurrent document edits | CRDTs / OT / version vectors (ICT4) |
| 2 | Unified privacy framework for HealthKit data across iOS/watchOS/ResearchKit | Encryption, compliance, sync (ICT4) |
| 3 | Monolith-to-microservices migration with data migration at scale | ICT3/4 |
| 4 | "Redesign Xcode for the next decade of platforms" / "Design a feature for 2030" | Open-ended innovation rounds |
| 5 | Design a log processing system that counts errors in real time | Continuous ingestion from a large fleet, windowed counts, dashboard and alerts (onsite, Oct 2026) |
| 6 | Design Dropbox | Sync protocol, chunking and dedup, conflict handling across devices (onsite, Oct 2026) |
| 7 | Design a notification system that only targets Apple devices | Device registration, fan-out, delivery guarantees, token expiry (onsite, Nov 2026) |
| 8 | Design a role and permission check system | Roles form a directed graph and inherit from each other; fast checks, cycles, cache invalidation (onsite, Oct 2026) |
| 9 | Design a sink service that writes hardware signals to object storage | A low-rate stream turned into efficient batches without losing data (onsite, Oct 2026) |

---

## Netflix

> **2025-2026 Trends**: Streaming/recommendation-themed problem wrappers. Graph-heavy focus (topological sort, shortest path, CDN routing). System design is the pass/fail determinant. Concurrency and rate limiting emphasized. Code must compile and run with unit tests.
>
> **Biggest 2026 change: formal engineering levels.** Netflix moved away from the single "Senior Engineer" rung to an explicit multi-band ladder (roughly E1/L4-E7). The same coding answer is now scored against the target level, so an answer that passes at E4 can fail at E6 for being "too tactical". Loops are decentralized and team-owned: hiring manager is involved from the first screen; 4-6 rounds; tech screen is 45 min on CodeSignal or 60 min on CoderPad depending on team; 1-2 directors often sit in onsites. Coding style favors practical mediums over puzzles, streaming aggregation, rate limiting, caching/TTL behavior, parsing, concurrency, frequently re-skinned with Netflix domain (shows, playlists, watch history). The culture/Keeper Test round remains mandatory in every loop.
>
> **September 2026 technical screens** stayed on-theme: a movie playlist that serves the highest-scoring unserved title with live score updates and a thread-safety follow-up, a custom record parser whose grammar is left deliberately underspecified, and a key-value cache with per-entry time limits.
>
> **October-November 2026**: caches still lead the phone screen (auto-expiring and weight-limited variants), ads teams add a data modeling round to the onsite, and some early-career loops open with a two-part CodeSignal assessment that may include an AI-assisted section.

### Netflix System Design Coding

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 2 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium |
| 3 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree) | Medium |
| 4 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream) | Hard |
| 5 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard |
| 6 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store) | Medium |
| 7 | [Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter) | Easy |
| 8 | [Min Stack](https://leetcode.com/problems/min-stack) | Medium |

### Netflix Algorithms

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium |
| 2 | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii) | Medium |
| 3 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium |
| 4 | [Network Delay Time](https://leetcode.com/problems/network-delay-time) | Medium |
| 5 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements) | Medium |
| 6 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard |
| 7 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures) | Medium |
| 8 | [Edit Distance](https://leetcode.com/problems/edit-distance) | Medium |
| 9 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring) | Hard |
| 10 | [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas) | Medium |
| 11 | [Rotating the Box](https://leetcode.com/problems/rotating-the-box) | Medium |
| 12 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists) | Hard |
| 13 | [Word Search II](https://leetcode.com/problems/word-search-ii) | Hard |
| 14 | [Reconstruct Itinerary](https://leetcode.com/problems/reconstruct-itinerary) | Hard |
| 15 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary) | Hard |
| 16 | [Parallel Courses](https://leetcode.com/problems/parallel-courses) | Medium |
| 17 | [Clone Graph](https://leetcode.com/problems/clone-graph) | Medium |
| 18 | [Course Schedule](https://leetcode.com/problems/course-schedule) | Medium |
| 19 | [Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree) | Medium |
| 20 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self) | Medium |
| 21 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water) | Medium |
| 22 | [Department Top Three Salaries](https://leetcode.com/problems/department-top-three-salaries) (data-adjacent roles) | Hard |

### Netflix Custom Problems

Netflix's custom set skews heavily toward caches and watch-history/domain re-skins:

| No. | Problem | Difficulty | Category |
| --- | ------- | ---------- | -------- |
| 1 | Simulate a TTL Cache with LRU Eviction | Medium-Hard | Design / Caching |
| 2 | Implement a Weighted Cache: capacity is a total weight budget rather than an entry count (still asked Nov 2026) | Hard | Design / Caching |
| 3 | Implement a Versioned Key-Value Store | Hard | Design (Senior+) |
| 4 | Implement Streaming Word Counter | Medium | Streaming aggregation |
| 5 | Group users with overlapping last-K watched movies | Medium | Hashing / Sets |
| 6 | Design playlist with add/remove/shuffle | Medium | Design |
| 7 | Find longest run of identical consecutive shows | Medium | Arrays |
| 8 | Dedupe titles in a per-shelf viewport; rotating homepage title selector | Medium | Domain simulation |
| 9 | Compute Minimum Task Completion Time | Medium | Scheduling |
| 10 | Implement ordering and undo executor | Medium | Command pattern / undo |
| 11 | Rate limiter for microservices, with graceful degradation when the limiter itself fails | Medium-Hard | Concurrency |
| 12 | Real-Time "Currently Watching" Tracker | Medium | LLD |
| 13 | Binary Array Partition, split binary array into 3 equal-value parts | Medium | Arrays |
| 14 | Movie playlist with live score updates and no repeats per loop; get() returns the highest-scoring unserved title, then a thread-safety follow-up | Medium | Design / Concurrency |
| 15 | Parse a custom record: four fixed fields, then a $[...]& free-form section with mapped keys, nested lists and duplicate keys; grammar left deliberately underspecified | Medium | Parsing |
| 16 | In-memory key-value cache with a per-entry time limit on every write; the Nov 2026 version is built in parts, each extending the last | Easy-Medium | Design / Caching |
| 17 | Command log with normal undo and undo filtered by tag | Medium | Design / Stacks (onsite, Oct 2026) |

### Netflix System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design the Netflix streaming pipeline (upload -> playable on all devices) | Encoding, storage, delivery |
| 2 | Design a recommendation system including cold-start | ML / ranking |
| 3 | Design a CDN with edge caching / ISP partnerships | Open Connect-flavored |
| 4 | Design a real-time A/B testing platform | Experiment assignment + metrics |
| 5 | Distributed counter abstraction | Based on Netflix's own Counter service, rising prompt |
| 6 | "Reverse system design", deep-dive on a system you built | Plus security/DDoS and multi-region failover |
| 7 | Design an ads frequency cap system | Per-user and per-ad limits inside a time window, low-latency checks, counting across devices (onsite, Nov 2026) |
| 8 | Design a product sales page with checkout | Prices and inventory that change, overselling, idempotent payment (onsite, Oct 2026) |
| 9 | Design a chatbot on top of the existing recommendation system | Turning a vague request into ranking constraints, grounding answers in the catalog (ML design, Oct 2026) |
| 10 | Model the data for an ads demand platform | Advertiser -> campaign -> ad group -> ad, with creatives reused across ads (data modeling round, Nov 2026) |

---

## Google

> **2025-2026 Trends**: Graphs appear in 76% of onsite loops at L4+. Sliding window and binary search on answer are top-tier patterns. Trie and Union-Find questions rising. Roughly 19% of reported problems are Hard. Follow-up questions are standard.
>
> **New in 2026**: an AI-assisted "Code Comprehension" round. Candidates read, debug, and optimize an existing codebase with **Gemini available** in a CoderPad-style environment (file explorer + editor + AI chat); interviewers explicitly score "AI fluency": prompt engineering, output validation, and debugging of AI output. It started with junior and mid-level roles on select US teams (context: Pichai's April 22, 2026 blog post that 75% of new Google code is AI-generated, up from 50% in fall 2025). **In-person round reinstated** for technical hires to combat AI-assisted cheating. Google Hiring Assessment (GHA) mandatory before the phone screen. The Googleyness & Leadership round is now part-technical: a design conversation about a real system you built, defended under scrutiny.
>
> **Third change, early-career only**: one traditional technical round is replaced by an open-ended engineering problem session, closer to a discussion of approach than a single correct answer. Reports emphasize deliberately ambiguous problem framing (you must derive the problem structure) and strict production-ready-code grading at L4. No system design round below L5.
>
> **Reported July-September 2026**: the code comprehension round is reaching L5 loops, not only junior and mid-level ones; an August 2026 L5 candidate describes it as unfamiliar, Gemini-generated code where you explain what it does, find the bug, and explain how you would refactor it. Late-September L4 reports describe a hybrid loop: two virtual rounds, recruiter feedback within a day, then two in-person rounds (one was a medium-hard stack problem). A September technical screen opened with about ten minutes of resume deep-dive (Kafka, Redis, a Go API gateway) before the coding problem.
>
> **October-December 2026**: the code comprehension format has [rolled out more broadly](https://www.businessinsider.com/google-interview-process-ai-gemini-coding-comprehension-software-engineer-2026-10) across the company, though Google still calls it a pilot. It can now appear at the phone screen: one October L5 report pairs a slide-free deep dive on a past project ("Technical Communication and Collaboration") with AI-assisted code comprehension on CoderPad. Experiences differ. Another October candidate got a medium and a hard algorithm problem and was told to finish pseudocode before touching the assistant. Intern rounds can end with three or four spoken questions about how you use AI.

### Google Arrays and Strings

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum) | Easy |
| 2 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters) | Medium |
| 3 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water) | Medium |
| 4 | [3Sum](https://leetcode.com/problems/3sum) | Medium |
| 5 | [Group Anagrams](https://leetcode.com/problems/group-anagrams) | Medium |
| 6 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self) | Medium |
| 7 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium |
| 8 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring) | Hard |
| 9 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard |
| 10 | [Find And Replace in String](https://leetcode.com/problems/find-and-replace-in-string) | Medium |
| 11 | [Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards) | Medium |
| 12 | [Longest String Chain](https://leetcode.com/problems/longest-string-chain) | Medium |
| 13 | [Minimum Area Rectangle](https://leetcode.com/problems/minimum-area-rectangle) | Medium |
| 14 | [Detect Squares](https://leetcode.com/problems/detect-squares) | Medium |
| 15 | [Number of Unequal Triplets in Array](https://leetcode.com/problems/number-of-unequal-triplets-in-array) | Easy |
| 16 | [Pour Water](https://leetcode.com/problems/pour-water) | Medium |
| 17 | [Best Meeting Point](https://leetcode.com/problems/best-meeting-point) | Hard |
| 18 | [Decode String](https://leetcode.com/problems/decode-string) | Medium |
| 19 | [H-Index](https://leetcode.com/problems/h-index) | Medium |
| 20 | [Amount of New Area Painted Each Day](https://leetcode.com/problems/amount-of-new-area-painted-each-day) | Hard |
| 21 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive) | Hard |
| 22 | [Jump Game](https://leetcode.com/problems/jump-game) | Medium |
| 23 | [Majority Element II](https://leetcode.com/problems/majority-element-ii) (phone screen, Nov 2026) | Medium |
| 24 | [Range Sum Query 2D - Immutable](https://leetcode.com/problems/range-sum-query-2d-immutable) (phone screen, Nov 2026) | Medium |
| 25 | [Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers) (phone screen, Dec 2026) | Hard |

### Google Trees and Graphs

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium |
| 2 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium |
| 3 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree) | Medium |
| 4 | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum) | Hard |
| 5 | [Word Ladder](https://leetcode.com/problems/word-ladder) | Hard |
| 6 | [Clone Graph](https://leetcode.com/problems/clone-graph) | Medium |
| 7 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard |
| 8 | [Accounts Merge](https://leetcode.com/problems/accounts-merge) | Medium |
| 9 | [Evaluate Division](https://leetcode.com/problems/evaluate-division) | Medium |
| 10 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary) | Hard |
| 11 | [The Earliest Moment When Everyone Become Friends](https://leetcode.com/problems/the-earliest-moment-when-everyone-become-friends) | Medium |
| 12 | [Checking Existence of Edge Length Limited Paths](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths) | Hard |
| 13 | [Step-By-Step Directions From a Binary Tree Node to Another](https://leetcode.com/problems/step-by-step-directions-from-a-binary-tree-node-to-another) | Medium |
| 14 | [Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water) | Hard |
| 15 | [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort) | Medium |
| 16 | [Find Leaves of Binary Tree](https://leetcode.com/problems/find-leaves-of-binary-tree) | Medium |
| 17 | [Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow) | Medium |
| 18 | [Longest Word in Dictionary](https://leetcode.com/problems/longest-word-in-dictionary) | Medium |
| 19 | [Delete Leaves With a Given Value](https://leetcode.com/problems/delete-leaves-with-a-given-value) | Medium |
| 20 | [Delete Nodes And Return Forest](https://leetcode.com/problems/delete-nodes-and-return-forest) (onsite, Nov 2026) | Medium |
| 21 | [Binary Tree Level Order Traversal II](https://leetcode.com/problems/binary-tree-level-order-traversal-ii) (onsite, Nov 2026) | Medium |
| 22 | [Lowest Common Ancestor of a Binary Tree III](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree-iii) (asked on an N-ary tree with parent pointers, onsite, Nov 2026) | Medium |
| 23 | [Shortest Distance from All Buildings](https://leetcode.com/problems/shortest-distance-from-all-buildings) (phone screen, Nov 2026) | Hard |
| 24 | [Sum of Distances in Tree](https://leetcode.com/problems/sum-of-distances-in-tree) (with a weighted-edge follow-up, Oct 2026) | Hard |

### Google Dynamic Programming

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Coin Change](https://leetcode.com/problems/coin-change) | Medium |
| 2 | [Edit Distance](https://leetcode.com/problems/edit-distance) | Medium |
| 3 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring) | Medium |
| 4 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence) | Medium |
| 5 | [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix) | Hard |
| 6 | [Burst Balloons](https://leetcode.com/problems/burst-balloons) | Hard |
| 7 | [Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum) | Hard |
| 8 | [Longest Arithmetic Subsequence of Given Difference](https://leetcode.com/problems/longest-arithmetic-subsequence-of-given-difference) | Medium |
| 9 | [Maximum Number of Points with Cost](https://leetcode.com/problems/maximum-number-of-points-with-cost) | Medium |
| 10 | [Count Square Submatrices with All Ones](https://leetcode.com/problems/count-square-submatrices-with-all-ones) | Medium |
| 11 | [Russian Doll Envelopes](https://leetcode.com/problems/russian-doll-envelopes) (Oct 2026) | Hard |

### Google Binary Search and Special Topics

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array) | Medium |
| 2 | [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas) | Medium |
| 3 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays) | Hard |
| 4 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree) | Medium |
| 5 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 6 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array) | Medium |
| 7 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream) | Hard |
| 8 | [Task Scheduler](https://leetcode.com/problems/task-scheduler) | Medium |
| 9 | [Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter) | Easy |
| 10 | [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable) | Medium |
| 11 | [Count of Range Sum](https://leetcode.com/problems/count-of-range-sum) | Hard |
| 12 | [Random Pick with Weight](https://leetcode.com/problems/random-pick-with-weight) (Oct 2026) | Medium |
| 13 | [Design Spreadsheet](https://leetcode.com/problems/design-spreadsheet) (onsite, Oct 2026) | Medium |

Segment tree / BIT problems are a Google-distinctive category rarely seen at other FAANG companies.

### Google Custom Problems

| No. | Problem | Round | Description |
| --- | ------- | ----- | ----------- |
| 1 | Restaurant waitlist data structure (still asked Nov 2026) | L4 phone screen | addGroup, group leaves anytime, seat best group for a table size by arrival order + size |
| 2 | Number of lakes on an island | L4 phone screen | Grid of water/land; given one land coordinate, count enclosed lakes (flood-fill variant) |
| 3 | Root an undirected acyclic graph as a binary tree | Phone screen | Nodes have <=3 edges; find a node that, when rooted, yields a valid binary tree |
| 4 | Alternating-color tree root | Phone screen | Graph nodes colored black/white; choose root so colors alternate per layer |
| 5 | Top-K most talkative users | L4 onsite | Parse chat-log files at given paths, return K users by word count |
| 6 | Network of teleporters | L4 onsite | Graph reachability over teleporter nodes/connections |
| 7 | Car rental bookings overlap | Coding | Batch of pickup/return times; find peak concurrent bookings |
| 8 | Guess-the-word sequence validation | Coding | Decide if guessed sequences produce a valid ordering (topological sort / cycle detection) |
| 9 | Coin collection on a board | 2026 OA | Grid DP / simulation |
| 10 | Text editor / book-keeping system | Phone screen | Implementation + language-fundamentals problem |
| 11 | Lines needed to write a string at a given width | L3 new grad, 2026 | "Given a string and an integer width, return how many lines you can write the string in." Phrasing is vague on purpose: wrapping rules, word breaks and whitespace are all unstated, and asking beats coding |
| 12 | URL router with placeholder patterns | Onsite, Sep 2026 | processHandler registers patterns such as /users/{userId}/photo/{photoId}; getHandler takes a concrete path and returns the matching pattern. Trie with literal and placeholder children, precedence when both match, follow-ups on wildcards, HTTP methods and concurrent registration |
| 13 | Timed-out RPC calls from paired log records | Onsite, Sep 2026 | Start and end records arrive in time order with a timeout; return calls whose duration exceeds it, measure open calls against the last timestamp, sort by start time then call id |
| 14 | Dependency-safe deletion order | Onsite, Aug 2026 | parents[] gives a forest, plus extra [a before b] constraints; return the lexicographically smallest child-before-parent order, or an empty list on a cycle (topological sort with a min-heap) |
| 15 | Trimmed sliding-window means | Technical screen, Sep 2026 | For each window of fixed size drop the k largest values by multiplicity and return the mean of the rest as a reduced fraction; two balanced heaps or an ordered multiset |
| 16 | Group courses into earliest possible rounds | L4 onsite, Sep 2026 | Round 1 has no prerequisites, a course goes in round r+1 where r is its latest prerequisite's round; nested lists sorted within rounds, empty on a cycle (Parallel Courses variant) |
| 17 | Deduplicate and order batch and streaming logs | Phone screen, Jul 2026 | Deterministic dedup under first-seen and latest-seen policies; late events, stale versions, state expiry, up to 200k operations |
| 18 | Connected clusters of 2D points | Technical screen, Jul 2026 | Points within a radius are linked, transitively; duplicate coordinates, exact integer distance comparison, overflow safety; Union-Find |
| 19 | Prefix-matching simple paths in a labeled graph | Senior onsite, Aug 2026 | Count simple paths whose labels spell every nonempty prefix of a query word; paths start anywhere and never revisit a vertex; DFS with pruning |
| 20 | Players with fixed rankings | Coding, Aug 2026 | N players and directed match results; return the players whose rank is fully determined by transitive wins and losses; transitive closure or bitsets, plus the correctness argument |
| 21 | Rectangle increments on a grid | Coding, Jul 2026 | Apply many inclusive rectangle +1 updates to an n x n grid and return final counts per cell; 2D difference array then prefix sums |
| 22 | Three path tasks on a weighted binary grid | Senior onsite, Jul 2026 | Top-to-bottom reachability, deterministic enumeration of simple paths, then minimum-cost weighted path on a blocked grid (BFS, backtracking, Dijkstra) |
| 23 | Timed train schedule reachability | In-person onsite, Oct 2026 | Trains are (from, to, departure, arrival). Decide whether you can get from station A to station B, where a train can only be boarded at or after you reach its departure station |
| 24 | Minimum hand movements on a piano | Phone and onsite, Dec 2026 | Play notes in order; a resting hand covers any keys whose range fits inside the span. Initial placement is free, count the moves (greedy on the running minimum and maximum) |
| 25 | Is this Mahjong hand a winner? | Phone screen, Dec 2026 | 14 single-suit tiles, values 1 to 9 with at most four of each; decide whether the whole hand forms a winning set (backtracking over counts) |
| 26 | Move pieces past walls and around a circular board | Phone and onsite, Dec 2026 | L moves left and R moves right into empty cells and pieces cannot cross; decide whether one board can become another, then add walls and wraparound |
| 27 | Super prime cut numbers | Intern phone screen, Dec 2026 | Primes below 10 qualify; a larger number qualifies if it is prime and still qualifies after dropping its last digit. Generate them instead of testing every number |
| 28 | Stored ranges with point queries | Phone screen, Dec 2026 | add_range with inclusive ends, then answer whether a point is covered by any range |
| 29 | Top K largest files in a directory tree | Onsite, Dec 2026 | The file system can be explored only through two supplied calls, and the size call raises an error on directories; traverse and keep a heap of size K |
| 30 | Expand %key% placeholders | Phone and onsite, Nov 2026 | Replace every placeholder in a template with its mapped value |
| 31 | Consolidate employee shifts | Phone and onsite, Nov 2026 | Given {name, start, end} half-open shifts, return the longest segments during which the set of on-call people does not change (sweep line) |
| 32 | Server distances with failures and a failure radius | Phone screen, ML engineer, Nov 2026 | Unweighted server network: shortest distances, then the same when servers fail, then when a failure takes out everything within a radius (multi-source BFS) |
| 33 | Swipe keyboard word matching | Onsite, Nov 2026 | The swiped string holds the intended letters in order mixed with letters the finger crossed; find the words that match |
| 34 | Price lookup at query timestamps | Phone screen, Nov 2026 | Price changes sorted by time; return the price in effect at each query time (binary search, or a merge if queries are sorted) |
| 35 | Assign people to apartments by housemate preference | Phone screen, Nov 2026 | Some people want housemates and some want to live alone; there are always enough rooms, but not always of the right kind |
| 36 | Mean intersection over union of bounding boxes | Phone screen, Nov 2026 | Score predicted boxes against ground truth for one image |
| 37 | Longest matrix path with momentum | Onsite, Oct 2026 | The first step may go only to an equal or lower height; the height allowed next depends on the step before it, so the state needs more than the cell |
| 38 | Perfect wake numbers | Phone and onsite, Oct 2026 | No zero, no repeated digit, no interior digit smaller than both neighbors; validate one number, then count them |
| 39 | Rebuild one parent sequence | Onsite, Oct 2026 | Merge several ordered sequences into one that contains every entity once and respects every relative order, or report a contradiction (topological sort) |
| 40 | Plant connected crop regions | Onsite, Oct 2026 | Fill every cell of a garden with K crops in given counts so that each crop forms one connected region |

### Google System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Connection-degree system for a social network | Degrees of separation, graph scale |
| 2 | Near-real-time logs and metrics pipeline | Streaming ingestion |
| 3 | Task scheduler for long-running opaque video-generation jobs ("Design Sora") | Async jobs, queuing |
| 4 | Security monitoring framework for cloud infrastructure | Detection, scale |
| 5 | Design Google Drive / Maps / YouTube / Search | Classics still rotating (crawl/index/serve) |
| 6 | AI/ML system design | Increasingly woven into L5+ loops |
| 7 | Polite distributed web crawler for ~10B pages with periodic recrawl | Host-aware frontier, robots.txt, dedup, politeness limits (Senior, Aug 2026) |
| 8 | Music recommendation system with an LLM agent in the loop | Candidate generation, ranking, feedback loops, cold start, diversity, offline and online evaluation (Aug 2026) |
| 9 | Review ingestion platform that summarizes reviews with an LLM for an internal dashboard | Trust and safety, prompt injection, data sanitization, PII handling (in-person onsite, Oct 2026) |
| 10 | Rate limiter for AI-agent billing tokens | The limited resource is model tokens, not requests, and true usage is known only after the call: reserve, then reconcile (onsite, Oct 2026) |
| 11 | Customer service with a virtual agent and human escalation | Carrying the conversation across the handoff, agent routing and queues (onsite, Oct 2026) |

---

## Microsoft

> **2025-2026 Trends**: Depth over speed. Higher proportion of backtracking and linked list problems (~29% linked lists). Design-heavy follow-ups standard.
>
> **New in 2026**: Process is stable but compressed. Codility/HackerRank-style OA (2 mediums) then 4 virtual onsite rounds usually on a single day; SDE2 loops = 2-3 DSA rounds + LLD + HLD + hiring-manager round. The **"As Appropriate" (AA) round** is formalized, run by Principal EMs, routing candidates into gap-probe / behavioral deep-dive / sell-Microsoft modes; ~85% of candidates reaching AA get offers, but it retains veto power. Behavioral "growth mindset" scoring is now level-banded (L60-62 vs L63-64 vs L65+).
>
> **AI-assisted coding rounds are org-specific, not universal**: mostly CoreAI/Copilot-adjacent teams, where you get a dev environment with GitHub Copilot and are evaluated on whether you validate suggestions, keep code readable, and debug incomplete AI output. Ask your recruiter whether your loop includes it. An October 2026 CoreAI intern loop ran one traditional coding round, one AI-assisted round, and a system design plus behavioral round. Post-2025 layoffs: junior SDE openings compressed; AI Engineer (Foundry), M365 Copilot Developer, and Azure Architect tracks expanded, adding ML fundamentals, RAG/grounding, multi-agent orchestration, and responsible-AI scenarios.
>
> **July-September 2026 reports**: in AI-assisted rounds candidates chose among GitHub Copilot, Claude, Claude Code and ChatGPT inside a HackerRank-linked session and were told not to paste the whole question into the assistant; a repository-based variant runs in a local IDE with Git and tests, and candidates lost time to cloning and AI-account setup. Senior screens can be short and concurrency-heavy (about 25 minutes to hand-code a bounded per-key ordered executor). Ads senior loops in September 2026 were three rounds: system design, one DSA problem, behavioral plus project deep dive. Teams working on AI trust ask a behavioral question on your view of AI tooling.

### Microsoft Arrays and Strings

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum) | Easy |
| 2 | [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array) | Easy |
| 3 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray) | Medium |
| 4 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters) | Medium |
| 5 | [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes) | Medium |
| 6 | [Rotate Image](https://leetcode.com/problems/rotate-image) | Medium |
| 7 | [Sort Colors](https://leetcode.com/problems/sort-colors) | Medium |
| 8 | [Permutation in String](https://leetcode.com/problems/permutation-in-string) | Medium |
| 9 | [Asteroid Collision](https://leetcode.com/problems/asteroid-collision) | Medium |
| 10 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard |
| 11 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water) | Medium |
| 12 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring) | Medium |
| 13 | [Next Permutation](https://leetcode.com/problems/next-permutation) | Medium |
| 14 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array) | Medium |
| 15 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix) | Medium |
| 16 | [Word Search](https://leetcode.com/problems/word-search) | Medium |
| 17 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive) | Hard |
| 18 | [Jump Game II](https://leetcode.com/problems/jump-game-ii) | Medium |
| 19 | [3Sum](https://leetcode.com/problems/3sum) | Medium |
| 20 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self) | Medium |
| 21 | [String to Integer (atoi)](https://leetcode.com/problems/string-to-integer-atoi) | Medium |

### Microsoft Linked Lists

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Add Two Numbers](https://leetcode.com/problems/add-two-numbers) | Medium |
| 2 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists) | Easy |
| 3 | [Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer) | Medium |
| 4 | [Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group) | Hard |
| 5 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists) | Hard |

### Microsoft Trees and Graphs

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium |
| 2 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal) | Medium |
| 3 | [Clone Graph](https://leetcode.com/problems/clone-graph) | Medium |
| 4 | [Symmetric Tree](https://leetcode.com/problems/symmetric-tree) | Easy |
| 5 | [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops) | Medium |
| 6 | [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal) | Medium |
| 7 | [Generate Parentheses](https://leetcode.com/problems/generate-parentheses) | Medium |
| 8 | [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number) | Medium |

### Microsoft Design and Hard Problems

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 2 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays) | Hard |
| 3 | [Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching) | Hard |
| 4 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram) | Hard |
| 5 | [Sudoku Solver](https://leetcode.com/problems/sudoku-solver) | Hard |
| 6 | [Interleaving String](https://leetcode.com/problems/interleaving-string) | Medium |
| 7 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array) | Medium |
| 8 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements) (asked as "Top K Frequent Error Codes") | Medium |
| 9 | [House Robber IV](https://leetcode.com/problems/house-robber-iv) | Medium |

### Microsoft Custom Problems (2025-2026)

| No. | Problem | Category | Description |
| --- | ------- | -------- | ----------- |
| 1 | Assemble/Reconstruct DNA payload strings | Strings | Order tagged fragments to rebuild a string |
| 2 | Build a CSV Query Engine | Parsing / Design | Parse CSV and support filtered queries |
| 3 | In-Memory URL Shortener: encode/decode | Design | Classic, framed as a product story |
| 4 | Implement Memory Allocation and In-Memory Records | Systems | Allocator-style simulation |
| 5 | Implement concurrent structures and debug queue code | Concurrency / Debugging | Broken queue code supplied |
| 6 | Throughput, Rate Limiting, and LFU | Design | Combined rate-limiter + LFU cache round |
| 7 | Traverse an Org Chart by Level | Trees | N-ary level-order on employee hierarchy |
| 8 | Return Top K Open Businesses / Retain Top K Elements | Heap | Heap-under-constraints variants |
| 9 | Minimum Moves on a Grid with k-Cell Jumps | BFS | BFS with jump moves |
| 10 | Shortest path in weighted grid with constraints | Graph | Dijkstra/BFS hybrid |
| 11 | LRU Cache as a HackerRank-style product story | Design | Standard SDE2 Round-1 opener with optimization + edge-case follow-ups |
| 12 | Bounded per-key ordered task executor | Concurrency | Senior tech screen, Aug 2026: at most 4 tasks run globally, per-key FIFO with no overlap, atomic admission, cancellation, deadline-bounded shutdown; about 25 minutes to hand-code |
| 13 | Lab machine fleet monitor | System Design | Onsite, Sep 2026: machines poll for payloads; dashboard shows downloading, running, completed, crashed or hung; hang detection vs silent failure, authorized remote reboot, reruns, two-minute inventory refresh |
| 14 | High-concurrency incident ticket correlation platform | System Design | Onsite, Aug 2026: interval-based status history, asynchronous idempotent correlation, indexing, freshness markers, reprocessing, audit trail |
| 15 | Sizes of 4-connected regions in a binary image, in scan order | Grid / BFS | Sep 2026: component sizes ordered by first-seen cell (Max Area of Island variant) |
| 16 | Greedy and top-k beam-search decoding with sentence probability | ML Coding / Heaps | Tech screen, Sep 2026: greedy decoder, then beam search keeping the top-k partial sequences, then explain and correct length bias |

### Microsoft System Design

**LLD** (SOLID + State/Strategy patterns explicitly probed): Vending Machine, Parking Lot, Snake & Ladder, Residential Elevator Control System.

**HLD**: Distributed Key-Value Store (Redis-like); Typeahead at scale (storage + precomputation); Microsoft Teams presence service; multi-tenant rate limiter; SharePoint at scale; multi-region failover; VPN/ExpressRoute hybrid-connectivity scenarios (Azure tracks).

**AI Engineer track**: Copilot-style grounding with Microsoft Graph data to reduce hallucination; deploy/secure ML models on Azure ML; implement part of an LLM post-training/eval pipeline in Python (Copilot team "AI Exercise").

---

## LinkedIn

> **2025-2026 Trends**: The **AI-enabled coding interview is now part of the standard SWE loop**: one of the two coding rounds is replaced by an AI-assisted round on CoderPad with an AI chat panel (choice of models, typically Claude/Opus tiers). In most reports the AI answers in chat and you paste and verify; a few October 2026 reports describe it writing into the editor. Graded on a **4-point scale where 3 passes**, relative to other candidates; interviewers score whether you direct and verify the AI (prompt -> review -> run -> confirm), not whether you can avoid it. **Follow-ups are the real bar**: after working code, questioning pivots to concurrency/thread safety (most common), scaling behavior, malformed input, and production readiness. That's where candidates struggle. Loop: screening (often LC medium + SQL for some roles) -> onsite of 2 coding (1 AI-enabled) + system design + "craftsmanship" (code quality/engineering practices) + hiring manager. Staff loops: 3 DSA (up to LC Hard) + 2 system design + managerial. LinkedIn's classic tagged set still dominates, now wrapped with AI-era production follow-ups.
>
> **Reported Aug to Sep 2026**: an **elimination round** (two quick tree problems such as Maximum Depth of Binary Tree and Zigzag Level Order Traversal) now precedes the IC2 onsite; the onsite is system design + coding + AI coding + project deep dive ("Technical Communication") + hiring manager; and the AI round is a graded ladder of four escalating tasks on one problem (standard LRU, add TTL, extend again, make it thread-safe) where finishing two of four is common.
>
> **October 2026**: pick a fast model. An interviewer says the largest one is usually too slow to finish in time, and a candidate who planned at length before running the agent got through only part of the ladder. Interviewers check whether you reviewed the code by hand and whether it is ready for production.

### LinkedIn Data Structure Design

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Nested List Weight Sum](https://leetcode.com/problems/nested-list-weight-sum) | Medium |
| 2 | [Nested List Weight Sum II](https://leetcode.com/problems/nested-list-weight-sum-ii) | Medium |
| 3 | [Max Stack](https://leetcode.com/problems/max-stack) | Hard |
| 4 | [All O'one Data Structure](https://leetcode.com/problems/all-oone-data-structure) | Hard |
| 5 | [Shortest Word Distance II](https://leetcode.com/problems/shortest-word-distance-ii) | Medium |
| 6 | [Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure) | Medium |
| 7 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1) | Medium |
| 8 | [LFU Cache](https://leetcode.com/problems/lfu-cache) (confirmed in AI-enabled round, eviction ranking with LRU tiebreaker) | Hard |
| 9 | [Insert Delete GetRandom O(1) - Duplicates allowed](https://leetcode.com/problems/insert-delete-getrandom-o1-duplicates-allowed) | Hard |
| 10 | [Design Authentication Manager](https://leetcode.com/problems/design-authentication-manager) | Medium |
| 11 | [Serialize and Deserialize BST](https://leetcode.com/problems/serialize-and-deserialize-bst) | Medium |

### LinkedIn Trees and Graphs

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Find Leaves of Binary Tree](https://leetcode.com/problems/find-leaves-of-binary-tree) (Aug 2026 follow-up: how would you handle it if the input were a graph) | Medium |
| 2 | [Find the Celebrity](https://leetcode.com/problems/find-the-celebrity) | Medium |
| 3 | [Lowest Common Ancestor of a BST](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree) | Medium |
| 4 | [Word Ladder](https://leetcode.com/problems/word-ladder) | Hard |
| 5 | [Generate Random Point in a Circle](https://leetcode.com/problems/generate-random-point-in-a-circle) | Medium |
| 6 | [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number) | Medium |
| 7 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree) (IC2 elimination round, Sep 2026) | Easy |
| 8 | [Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal) (IC2 elimination round, Sep 2026) | Medium |
| 9 | [Max Points on a Line](https://leetcode.com/problems/max-points-on-a-line) (IC2 onsite DSA round, Sep 2026) | Hard |

### LinkedIn Arrays and DP

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Can Place Flowers](https://leetcode.com/problems/can-place-flowers) | Easy |
| 2 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray) | Medium |
| 3 | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray) | Medium |
| 4 | [Edit Distance](https://leetcode.com/problems/edit-distance) | Medium |
| 5 | [Decode Ways](https://leetcode.com/problems/decode-ways) | Medium |
| 6 | [House Robber II](https://leetcode.com/problems/house-robber-ii) | Medium |
| 7 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium |
| 8 | [Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings) | Easy |
| 9 | [Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii) | Medium |
| 10 | [Max Consecutive Ones II](https://leetcode.com/problems/max-consecutive-ones-ii) | Medium |
| 11 | [Paint House III](https://leetcode.com/problems/paint-house-iii) | Hard |
| 12 | [Allocate Mailboxes](https://leetcode.com/problems/allocate-mailboxes) | Hard |
| 13 | [Valid Perfect Square](https://leetcode.com/problems/valid-perfect-square) | Easy |
| 14 | [Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array) | Easy |
| 15 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses) | Easy |
| 16 | [Largest Number](https://leetcode.com/problems/largest-number) (60-min phone screen, Aug 2026, paired with Shortest Word Distance II) | Medium |

### LinkedIn Custom Problems

| No. | Problem | Category | Description |
| --- | ------- | -------- | ----------- |
| 1 | Structured data processing from scratch | AI-Enabled Round | Build classes/methods to parse JSON-like objects. AI-round staple |
| 2 | Merge Intervals design variant | AI-Enabled Round | Reframed as a data-structure-choice design problem |
| 3 | LRU Cache with production follow-ups | Design / Concurrency | Thread safety, scaling; most-reported screening problem |
| 4 | Compute point-to-segment minimum distance | Geometry | Math-flavored coding |
| 5 | Count trips from vehicle logs | Parsing / Aggregation | Log processing |
| 6 | Find index with positive suffix sums | Arrays | Prefix/suffix reasoning |
| 7 | Merge two n-ary trees by key rules | Trees | Recursive merge; still the Sep 2026 phone-screen opener, ask up front whether the root keys match |
| 8 | LRU Cache with counters: predict and compute the cache hit/miss ratio under different workloads | AI-Enabled Round | IC2 onsite, Sep 2026 |
| 9 | LRU Cache ladder: standard LRU, then add TTL, then a third extension, then make it thread-safe | AI-Enabled Round | Four graded tasks on one problem in CoderPad with model choice (candidate picked Claude Opus); finishing 2 of 4 is typical, Aug 2026 |
| 10 | Inverse-depth weighted sum of a nested integer list (Nested List Weight Sum II) with a one-pass DFS follow-up | Trees / Recursion | Phone screen, Sep 2026, second problem after the n-ary tree merge |
| 11 | "Minimum Length Substring" | Strings / Sliding Window | IC2 onsite DSA round, Sep 2026 |
| 12 | Distance to the nearest fire station, then residential pricing | AI-Enabled Round | Onsite, Oct 2026: one multi-source search beats a separate search from each station; follow-ups price each home by distance |
| 13 | Scheduling problem built around an interval tree | AI-Enabled Round | Onsite, Aug 2026 |
| 14 | Roll a die with given side probabilities | Probability / Data Coding | ML onsite, Oct 2026: follow-ups on corner cases, paired with an interval-merging problem |
| 15 | Train-ride throughput in an amusement park | Simulation | Onsite, Oct 2026 |

### LinkedIn System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Kafka-like distributed message queue | Partitioning, replication, ordering (Staff) |
| 2 | Flexible in-memory cache with customizable capacity + pluggable eviction (LRU/priority) | Extensible design |
| 3 | LinkedIn-scale internal notification system | Microservices + Kafka async |
| 4 | Feed ranking, messaging, job-recommendation systems | Recurring domain themes |
| 5 | Design Google Calendar | Architecture, scalability, design rationale (IC2 onsite, Sep 2026) |
| 6 | Collect user activity events and answer queries over the last minute, hour and day | Time-windowed aggregation (onsite, Aug 2026) |
| 7 | Design a pull request approval service | One repository first, then many: rule evaluation, caching and pre-warming (onsite, Oct 2026) |
| 8 | Design CI job scheduling | Queues, isolation, retries, fairness between teams (onsite, Oct 2026) |

---

## OpenAI

> **2025-2026 Trends**: Production over puzzles. Problems come from a rotating bank with progressive difficulty layers. Python strongly recommended. The coding bar is non-negotiable: interviewers expect you to "fly through" problems, and candidates report typing the whole 60 minutes.
>
> **New in 2026**: (1) **Agentic coding round (beta)**: you get an existing codebase and must add features scoped "too large and complex to tackle by hand", so you are *expected* to drive an AI coding agent. This is the live format where AI use is permitted; traditional coding rounds prohibit it. (The take-home is the other carve-out, for Applied AI roles; see below.) Since October 2026 some candidates are offered a choice for the technical screen: a traditional 60-minute interview or a 60-minute agentic one on an unfamiliar Python codebase. (2) The 48-hour take-home is now widely reported as a **paid work trial (~$1,000)** under NDA, scoped for ~3-6 hours of work and graded like a senior engineer's PR review, **"missing test coverage" is the single most-cited rejection reason**. A design doc explaining tradeoffs is expected. AI tooling is allowed for Applied AI roles, restricted for Core Infra/Research. (3) Official candidate guide published: final loop is 4-6 hours with 4-6 people over 1-2 days; engineering criteria are explicitly "well-designed solutions, high-quality code, optimal performance, good test coverage." Loop = 2 coding + 1 system design + behavioral + hiring manager, plus a 45-min project presentation round (deep defense of a personal project). System design interviewers push 10x/100x/1000x scaling, fault tolerance, and idempotency.
>
> **Jul-Sep 2026 reports**: the coding bank is wide. One public tracker lists 36 active coding prompts, 19 design prompts and 8 ML coding prompts as of December 2026. The grid disease-spread simulation is now the single most-reported prompt (60+ reports), and newer entrants include a turn-based combat OOP problem, a social network with temporal queries, an IPv4/CIDR iterator, a delayed-feedback binary search and a dependency-aware concurrent tool scheduler. Design prompts from the same window: Sora video-generation scheduling, a cloud IDE/devbox service, online chess with ELO matchmaking, and command dispatch for unreliable devices. Recruiter screens ask for your view on AGI and AI safety alongside "why OpenAI" and why you are leaving your current role.

### OpenAI Core Custom Problems

These are unique to OpenAI and not standard LeetCode problems.

| No. | Problem | Difficulty | Category | Context |
| --- | ------- | ---------- | -------- | ------- |
| 1 | KV Store Serialize/Deserialize | Hard | Design / Strings | Multi-part: serialization, file persistence, multithreading, versioned store |
| 2 | CD Directory Navigation | Hard | String / Path Resolution | `cd()` with relative/absolute paths, `..`, `.`, `~`, symlink cycle detection |
| 3 | Excel/Spreadsheet Engine | Hard | Graph / Design | Cell get/set with formula dependencies, circular dependency detection |
| 4 | In-Memory Database | Hard | Database Design | `select()` with WHERE, AND, ORDER BY -- no SQL parsing |
| 5 | Resumable Iterator | Hard | Iterator / State | Stateful iterator with `getState()`/`setState()`, nested structures, async |
| 6 | Async Node Counting | Hard | Distributed / Trees | Count tree nodes using only async parent-child messaging |
| 7 | Toy Language Interpreter | Hard | Parsing / Compilers | 75-min round: lexer, parser, evaluator for variables, arithmetic, control flow |
| 8 | GPU Credit Allocation / Manager | Hard | Design / State | Add credits with expiration, auto-expire, deduct with history tracking |
| 9 | Rate Limiter with Sliding Window | Hard | Design / Algorithms | Sliding window or token bucket implementation |
| 10 | SQL Engine / Parser + Executor | Hard | Parsing / Design | Build parser + executor for basic SQL operations |
| 11 | Versioned KV Store | Hard | Design / Binary Search | Auto-incrementing versions, `get(key, version)` returns latest <= version; follow-ups: global vs per-key locks, optimistic locking, custom serialization + disk persistence |
| 12 | Dependency Version Finder (new 2026) | Medium-Hard | Iterative Refinement | Given a dependency version list + feature-support test data, find the earliest version supporting the current feature; requirements evolve as new test cases are revealed |
| 13 | Token Consumption Log Parser | Easy-Medium | Parsing | Parse an API-call log string, total token consumption per user, sort by user ID |
| 14 | Chatbot interface class with command tracking | Medium | OOP Design | Class-based chatbot interface tracking commands |
| 15 | Design a chess game | Medium | OOP Design | Classic OO design, coded live |
| 16 | Refactor nested code preserving tests | Medium | Refactoring | Restructure deeply nested code; all tests must keep passing |
| 17 | One-NN + feedforward NN from scratch | Medium | ML Coding | Implement 1-nearest-neighbor, then a basic feedforward net with activation layers |
| 18 | KL divergence / probability coding | Hard | Math / Stats Coding | KL divergence for continuous distributions; expected-iterations probability; cross-entropy minimization |
| 19 | Detect Duplicate Tool Calls | Hard | Agentic Round | Reported prompt for the beta agentic round: work over an existing agent codebase to identify and suppress repeated tool invocations within a run |
| 20 | Sandbox Agent Code Execution | Hard | Agentic Round | Reported prompt for the beta agentic round: add sandboxed execution of agent-generated code to an existing codebase, scoped too large to hand-write |
| 21 | Disease / Epidemic Spread Simulation | Medium-Hard | Grid Simulation / BFS | Most-reported OpenAI coding prompt of mid-2026 (60+ reports through Aug 2026). M x N grid of plants marked 'X' (infected), '.' (healthy) or 'I' (immune); five parts revealed one at a time: days until the grid stabilizes, immune cells, immunity countdown timers, death after a threshold of infected neighbors, then choose one row or column to burn to minimize deaths. Follow-ups: in-place vs simultaneous updates, why multi-source BFS stops working once death countdowns exist |
| 22 | Two-Team Turn-Based Combat System | Medium | OOP Design | 60-min phone screen, three graded parts plus a spoken fourth; pure object modeling with no algorithmic component. Candidates who finished only part two have passed. 19 reports through Sep 2026 |
| 23 | Social Network with Temporal Queries | Medium-Hard | Design / Snapshots | SocialNetwork class in three graded parts: follow/unfollow with snapshots, then follower/followee queries as of a past time, then recommendations. 18 reports through Aug 2026 |
| 24 | IPv4 / CIDR Iterator | Medium | Iterator / Bit Manipulation | Multi-part Python iterator (`__init__`, `__iter__`, `__next__`) that walks IPv4 addresses forward from a start address, then CIDR ranges; each part unlocks after tests pass. 17 reports through Jul 2026 |
| 25 | Toy Language: Type Inference and AST | Hard | Parsing / Type Systems | Variant of the toy interpreter: two graded parts in 60 or 75 min, build the AST then infer types. 32 reports through Jul 2026 |
| 26 | Three-Card Game Ranking | Medium | OOP / Refactoring | Technical screen, Sep 2026: deal three cards per player from one shuffled deck, rank hands (three of a kind > pair > high card, with tie-breaks), then add a flush category above pair and refactor so the ranking rules stay centralized; deterministic dealing for tests expected. A Nov 2026 version simulates the whole hand with fold rules |
| 27 | Hidden Number with One-Call-Delayed Feedback | Hard | Binary Search (custom) | Find a hidden integer in [1, n] when `check(g)` returns the comparison result for the previous guess; first a correct delayed binary search, then minimize worst-case calls as a function of n. Reported Aug to Nov 2026 |
| 28 | Dependency-Aware Concurrent Tool Scheduler | Hard | Concurrency / DAG | Technical screen, Aug 2026: validated per-agent tool-call DAGs, a global execution limit, fair ready queues, atomic state transitions, retries, failure propagation, cancellation and clean shutdown |
| 29 | Lexicographically Smallest Topological Order | Medium | Graph | Deterministic topological sort of a dependency graph (smallest valid ordering, empty result on a cycle); handle duplicate edges and isolated nodes. Reported Aug and Sep 2026 |
| 30 | Dynamic Human Labeling Task Scheduler | Medium-Hard | Design / Scheduling | Assign labeling tasks to human labelers as both arrive; two graded parts in 60 min. Reporters cite sheer code volume as the main difficulty. 3 reports through Jul 2026 |
| 31 | Bot Message Router Refactoring | Medium | Refactoring | Improve working but messy message-routing code for a chatbot while behavior stays fixed; related to the OOP chatbot prompt above. 15 reports through Sep 2026 |
| 32 | Buggy Rate Limiter Fix | Medium | Debugging / Design | Given a buggy Python rate limiter for a ChatGPT-like API, find and fix the bugs, then discuss limits and concurrency. 4 reports through Jul 2026 |
| 33 | Fault-Tolerant Task Queue (Oct 2026) | Hard | Concurrency / Design | Producers submit tasks and workers process them; a worker can crash or hang, so no task may be lost. Later variants add retries with cooldowns, a dead-letter queue and task dependencies |
| 34 | malloc and free over Fixed Memory (Oct 2026) | Hard | Systems / Data Structures | Implement an allocator over a fixed buffer, then make both operations logarithmic |
| 35 | Sliding-Window Chat Analytics (Oct 2026) | Medium-Hard | Streaming | Single-threaded service over a chat event stream: recent message counts, active chats per user, out-of-order events |
| 36 | Follow One-Way Links to the Endpoint (Oct 2026) | Hard | Graph / Cycle Detection | Follow links between nodes to the endpoint, or return the last node before a loop closes |
| 37 | Cheapest Daily Shirt Colors (Oct 2026) | Hard | Dynamic Programming | Minimise the total cost of one colour per day with no colour on consecutive days, a [Paint House](https://leetcode.com/problems/paint-house) variant |
| 38 | Microorganism Eating Simulation (Oct 2026) | Hard | Simulation | Organisms eat their neighbours in left-to-right rounds; return the largest survivor |
| 39 | Rectangle Board with Point Queries and Undo (Nov 2026) | Medium-Hard | Design / State | Place rectangles on a 2D board and answer which one covers a point, then add undo, then a replace operation; the difficulty is keeping the design open for the next part |
| 40 | Alert Router with Nested Routes (Nov 2026) | Medium | Parsing / Trees | Alerts carry labels, routes carry matchers and child routes; return the receivers each alert reaches |
| 41 | Elevator Simulation (Nov 2026) | Medium-Hard | Simulation | One elevator, discrete ticks; implement the single function that decides what the elevator does on each tick |
| 42 | Vector Store with a Checkpointed Linked List (Oct 2026) | Hard | Data Structures | Onsite. An ordered, growable sequence read by index, backed by a linked list with checkpoints so reads do not walk the whole list |
| 43 | Repair a Python Job Scheduler from Bug Reports (Oct 2026) | Hard | Debugging | For each report find the cause, write a test that reproduces it, then fix it |
| 44 | Count Paths Visiting One Shop of Each Type (OA, Oct 2026) | Medium-Hard | Counting / DP | Count the routes that visit each of four shop types |
| 45 | Android Rating Card in Jetpack Compose (Nov 2026) | Medium | Mobile UI | Pick stars, write a review, submit, then show a different confirmation state |

**Progressive layers reported in 2026**: *Resumable Iterator* now runs up to 6 parts (lists -> multi-file with empty files -> async/coroutines -> 2D -> 3D iterators). *CD Directory Navigation* adds `~` home-dir handling and symlink resolution with cycle detection. *GPU Credit Allocation* uses half-open intervals `[start, expiration)`, consumes soonest-expiring first (heap/queue), and must answer balance queries at an arbitrary timestamp.

### OpenAI LeetCode-Equivalent Problems

| No. | Question | Difficulty | Context |
| --- | -------- | ---------- | ------- |
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium | Inference KV cache -- most frequently reported |
| 2 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store) | Medium | Model checkpoint storage |
| 3 | [Snapshot Array](https://leetcode.com/problems/snapshot-array) | Medium | Model state checkpointing |
| 4 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary) | Hard | Tokenizer ordering |
| 5 | [Web Crawler Multithreaded](https://leetcode.com/problems/web-crawler-multithreaded) | Medium | Training data crawling |
| 6 | [LFU Cache](https://leetcode.com/problems/lfu-cache) | Hard | Advanced caching |
| 7 | [Design Memory Allocator](https://leetcode.com/problems/design-memory-allocator) | Medium | GPU memory management |
| 8 | [Game of Life](https://leetcode.com/problems/game-of-life) | Medium | Extended to infinite board |
| 9 | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii) | Medium | Interval scheduling |
| 10 | [Encode and Decode Strings](https://leetcode.com/problems/encode-and-decode-strings) | Medium | Serialization family |
| 11 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard | Data persistence |
| 12 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements) | Medium | ML preprocessing |
| 13 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium | Dependency resolution |
| 14 | [Decode String](https://leetcode.com/problems/decode-string) | Medium | String processing |
| 15 | [Word Ladder](https://leetcode.com/problems/word-ladder) | Hard | NLP transformations |
| 16 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium | Reported Sep 2026 as "count events in a trailing 15-minute window" with a fixed-size ring buffer: `record(ts)` and `count(now)` over `now - 900 < ts <= now`, bounded memory, late events, stale-slot detection |

### OpenAI System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design LLM-Powered Enterprise Search | Embeddings, vector DBs, chunking, hallucination prevention |
| 2 | Design a Real-Time Chatbot API | WebSocket vs REST, streaming, safety filters, rate limiting |
| 3 | Design a Large-Scale AI Model Serving System | Load balancing, GPU servers, autoscaling, model versioning |
| 4 | Design a Distributed Training System | Data/model parallelism, all-reduce, failure handling |
| 5 | Design a Vector Database | ANN algorithms, sharding, billions of embeddings |
| 6 | Design an Enterprise RAG System | Document ingestion, chunking, embedding, retrieval |
| 7 | Design a Rate Limiter | Token bucket, sliding window, distributed rate limiting |
| 8 | Design Slack (with 100x/1000x scaling scenarios) | Fan-out, presence, scaling pressure |
| 9 | Design the OpenAI Playground (UI through backend) | Full-stack: wireframes + API contract + storage |
| 10 | Design a GPU credits allocation system | Real-time deduction, top-ups, rate limiting, fairness across GPU nodes |
| 11 | Design a distributed job scheduler | Queuing, retries, idempotency |
| 12 | Design a payment-processing system | Idempotency, consistency |
| 13 | User profile system scaled to 100M users | Users/sessions/settings tables, batch migration logic |
| 14 | Design Sora's text-to-video job scheduler (one GPU per task, fair queueing) | GPU scheduling, fairness across users, long-running jobs, retries; 20 reports through Sep 2026 |
| 15 | Design a multi-tenant CI/CD pipeline (GitHub Actions-like, triggered on git push) | Job queueing, isolated runners, artifacts, log streaming; 48 reports, second most-reported design prompt |
| 16 | Design online chess with ELO-based matchmaking | Real-time move delivery, matchmaking queues, game-state persistence, reconnects; 19 reports through Aug 2026 |
| 17 | Design a cloud IDE / devbox service (on-demand remote dev environments with automatic cleanup) | Lifecycle (create, connect, suspend, resume, idle shutdown), control plane, fast provisioning for large repos, persistent workspace vs ephemeral compute, isolation; 50 min design + 10 min questions; 16 reports through Sep 2026 |
| 18 | Design a crossword / word-puzzle solver service | Dictionary indexing, constraint search, caching; 9 reports through Aug 2026 |
| 19 | Design command dispatch and telemetry reconciliation for unreliable smart-grid devices | At-least-once delivery, acks, state reconciliation, lost, delayed and duplicated status reports, offline devices; senior+ loops, Aug to Nov 2026 |
| 20 | Design an image-sharing service with deduplication | Upload/download paths, content-hash dedup, CDN; reported Aug to Nov 2026 |
| 21 | Design a real-time multiplayer typing race | Fair matchmaking for 2-8 players, typo freezes, live progress fan-out, players who disconnect; reported Oct and Nov 2026 |
| 22 | Design a Steam-like game platform | Publisher uploads, purchases, large downloads and patches, refunds; reported Oct 2026 |
| 23 | Design a log collection platform for IoT devices | Intermittent connectivity, buffering on the device, ingestion and query paths; reported Sep 2026 |
| 24 | Design multi-region infrastructure provisioning (Terraform-like) | Desired vs actual state, plan and apply, dependency order, partial failure; reported Aug 2026 |

### OpenAI ML and AI Technical

| No. | Topic | Category |
| --- | ----- | -------- |
| 1 | Implement scaled dot-product attention from scratch (NumPy/PyTorch) | Coding / Transformers |
| 2 | Implement full multi-head attention | Coding / Transformers |
| 3 | Debug a broken Transformer model | Debugging |
| 4 | Partition a 200B-parameter model across 2000 GPUs | Distributed Systems |
| 5 | Deploy a 70B model with low latency (quantization, MoE, continuous batching) | Inference Optimization |
| 6 | Detect and mitigate hallucinations in LLMs | Safety |
| 7 | Design red-teaming / adversarial evaluations for models | Safety / Evaluation |
| 8 | Evaluate RLHF impact on model responses | RLHF / Evaluation |
| 9 | Transformer bug-fixing in 400+ lines of PyTorch | ML Debugging |
| 10 | Debug a minimal causal LM whose loss never improves / goes NaN | ML Debugging |
| 11 | Transformer text classifier with 4 failing unit tests -- make it train and evaluate | ML Debugging |
| 12 | Implement attention from scratch in numpy / raw PyTorch tensor ops (no libraries) | Coding / Transformers |
| 13 | "Practical Engineering" round: interact with an API, parse log files, debug a broken system live | Applied Engineering |
| 14 | Graduate-level statistics round (research engineer loops) | Statistics |
| 15 | Shannon entropy of the softmax distribution from raw logits: numerically stable (log-sum-exp), then a streaming variant (Jul 2026) | Numerics / ML Coding |
| 16 | Matrix prefix products with backprop, then parallelize with a Hillis-Steele scan; 75-min ML coding round in four graded parts (8 reports through Aug 2026) | ML Coding / Parallel Algorithms |
| 17 | Debug a Transformer implementation, then implement a KV cache for decoding (MLE, Sep 2026) | ML Debugging / Inference |
| 18 | Train a classifier on labels from unreliable annotators: estimate annotator quality, then use it (60-min notebook, Nov 2026) | ML Coding / Noisy Labels |
| 19 | Simulate a point light source hitting a wall and explain why the hit positions follow a Cauchy distribution (Nov 2026) | Statistics / Simulation |
| 20 | MNIST: bound the cross-entropy loss for a correct and an incorrect prediction, then implement the ACE calibration metric (Nov 2026) | Evaluation / Calibration |
| 21 | Cross-entropy loss with a mask and label smoothing (Jul 2026) | ML Coding |

**Transformer bug-fixing specifics**: planted bugs include position-embedding init, mask values, missing `loss.backward()`, and wrong `nn.Linear` dims; follow-up discussion covers KV-cache optimization.

---

## Anthropic

> **2025-2026 Trends**: CodeSignal OA (90 min) then a 4-6 hour onsite with 4-6 rounds. Python expected. Live rounds moved to **CodeSignal** (replacing Replit), screen-share via Google Meet, and code must actually run.
>
> **Split AI policy**: AI tools are prohibited in most live interviews (candidates have been dropped for AI use), but **explicitly permitted on the performance take-home**.
>
> **New since mid-2026**: some onsites run an AI-assisted round in a VS Code-like environment with Claude Code available. You explain what each of four pull requests solves, comment on each, then pick one and improve it; one August 2026 report says TypeScript was required. On October 28, 2026 engineering manager Felix Rieseberg said he has stopped using traditional coding interviews for his team, scanning resumes and portfolios for prototypes instead. That is a team practice, not stated company policy. Google/Stack Overflow are allowed in live coding. Anthropic reportedly uses LLMs to analyze OA submissions for test-gaming patterns.
>
> **The performance take-home has been redesigned three times because Claude kept beating it** (Anthropic engineering blog + TechCrunch, Jan 2026): V1 (2024) was a 4-hour simulated-accelerator optimization (multicore, SIMD, VLIW); V2 (mid-2025) was cut to 2 hours after Claude Opus 4 outperformed most humans; V3 (late 2025) is a fully redesigned Zachtronics-puzzle-style constrained instruction set where you minimize instruction count with **no built-in debugging tools, building your own tooling is part of the test**. In Anthropic's words, "we no longer had a way to distinguish between the output of our top candidates and our most capable model." The original is open-sourced at [anthropics/original_performance_takehome](https://github.com/anthropics/original_performance_takehome).
>
> **Transparent question bank**: recruiters tell you which prompt family you'll get days before the round; the live-coding bank is small (one public tracker lists 11 live coding prompts and 6 online assessments as of December 2026). Scheduling emails describe "a pure programming problem solving interview which doesn't benefit from memorizing standard algorithms."
>
> **OA cutoff signals**: HR reportedly states 480 as the cutoff, but community reports put the realistic bar near 600. Candidates at 540-590 report not advancing, and near-perfect scores are still rejected under holistic review.
>
> **Values/Culture round (45 min)** is universal, identical across all roles and levels, and remains the #1 failure point. It is not a behavioral/STAR round: it evaluates holding complexity, admitting knowledge gaps, second-order reasoning, and intellectual honesty; scripted STAR stories are the top failure mode, and measured skepticism about the mission scores better than performed enthusiasm. Prep material: Core Views on AI Safety + the Responsible Scaling Policy. **Jul-Sep 2026 updates**: (1) A new phone-screen round, "Agents / Coding with LLMs", has you write code with an LLM as a building block: implement an agent loop with multi-step tool calling against the Anthropic API and prompt it through a task; the recruiter brief asks for conceptual familiarity with tool use and agent loops in the API. (2) The reapply wait after a rejection moved from six months to 12, no feedback is given, and team matching (the last stage before an offer) runs 2-8 weeks with little communication. (3) Values-round prompts reported Aug-Sep 2026: name the most important AI safety risk; would you delay a risky breakthrough; how you would react if your equity became worthless; a conflict about values; a strongly held view that proved wrong. Recruiter screens now ask what AI safety means to you and how AI could be misused.

### Anthropic Core Custom Coding Problems

These are Anthropic's own problems, not LeetCode ones. Each has multiple difficulty layers added progressively.

| No. | Problem | Difficulty | Category | Details |
| --- | ------- | ---------- | -------- | ------- |
| 1 | In-Memory Database | Hard | Design | 4 levels: SET/GET/DELETE -> filtered scans -> TTL -> backup/restore |
| 2 | Web Crawler | Hard | BFS / Concurrency | BFS crawl -> multithreaded/async optimization |
| 3 | LRU Cache (Bugfix + Extend) | Hard | Design / Debugging | Fix bugs in given code, add persistence, handle `*args`/`**kwargs` |
| 4 | Stack Trace / Profiler | Hard | Parsing / Design | Convert sampling profiler data to chronological events |
| 5 | Tokenization Engine | Hard | String / NLP | Code review, tokenize/detokenize with vocabulary coverage |
| 6 | Distributed Mode/Median | Hard | Distributed Systems | Compute statistics across 10 nodes with bandwidth constraints |
| 7 | Bank System / Bank Account | Hard | Design / Refactoring | Progressive: account creation -> merging -> cashback logic requiring redesign |
| 8 | File System Implementation | Hard | Design | Layered stages of increasing complexity |
| 9 | Package Manager | Hard | Graph / Design | Toy package manager with dependency resolution |
| 10 | Duplicate File Finder | Hard | Hashing / File System | File dedup via hashing; related to LC 609 |
| 11 | Recipe Catalog | Easy-Medium | Progressive OA | Store recipes with metadata; search by ingredient and prep time |
| 12 | Task Tracker | Medium | Progressive OA | Priority-based tasks, deadline tracking, completion reporting |
| 13 | Record Store | Hard | Progressive OA | In-memory DB extended with conditional writes and historical ("at timestamp") queries; L4 adds compression/persistence |
| 14 | Worker Mode Tracker | Medium | Distributed | Collect shard data from workers; track globally frequent values (distributed mode/median variant) |
| 15 | Profiler Trace Denoising | Hard | Algorithms | Filter short-lived calls from sampling profiler data; emit events only after N consecutive appearances |
| 16 | Parallel Word Segmentation | Hard | Concurrency | Parallelize segmentation over large datasets; task distribution, result merging, shared-memory safety |
| 17 | ML Notebook Bug Fixing (reported March 2026) | Hard | ML Debugging | Jupyter notebook of ML training/inference code with several planted bugs; find and fix them. Reported bugs: softmax taken over the wrong dimension (`dim=1` where `dim=-1` is needed) and a model moved to GPU while mask tensors stay on CPU |
| 18 | Image Processing Pipeline (26 reports through Sep 2026) | Hard | Applied Coding / Parallelism | Phone screen and onsite. Starter code gives input folders and path utilities; you write the transforms with Pillow (resize into a target box and rotate, predicting exact output dimensions), then a parallel batch run over tens of thousands of images (multiprocessing, then a staged read/transform/write pipeline with backpressure), then per-file error isolation for corrupt, truncated or oversized files. Follow-ups: object-storage inputs, skipping already-processed images on rerun, images too large for memory |
| 19 | Claude Agent Loop with Multi-Step Tool Calling (new "Agents / Coding with LLMs" round, Jun-Aug 2026) | Medium-Hard | Agentic Coding | Phone screen that uses an LLM as a building block: implement an agent loop with tool use against the Anthropic API and prompt it through a multi-step task. Recruiter brief asks for conceptual familiarity with tool use and agent loops in the API |
| 20 | Bootloader with Loop Detection (Jun-Jul 2026) | Medium-Hard | Simulation / Cycle Detection | Onsite, two graded parts plus a "can you do better?" optimization follow-up. Two of three reporters lost most of the hour misreading the prompt, so restate the spec before coding |
| 21 | Cloud File Storage System (OA, through Jul 2026) | Medium | Progressive OA | Toy cloud storage simulation using only the standard library, four CodeSignal levels all visible from the start; sibling of the File System OA |
| 22 | Streaming Token Usage Cost Calculator (Jul 2026) | Hard | Parsing / Numerics | Exact billing for LLM API requests with separate input and output token prices; treat streaming chunk deltas and non-streaming totals consistently, reject malformed counts, avoid floating-point drift, handle empty and very large workloads |
| 23 | Distributed Sorting Around a Helper Contract (Aug 2026) | Hard | Distributed Systems | Onsite sibling of distributed mode/median: workers each hold a shard and a distributed-computation helper API whose signatures, data placement and delivery guarantees are deliberately unspecified. State assumptions, then cover partitioning, redistribution, local sort and merge, skew and duplicate handling, and failure behavior |
| 24 | Review Four Pull Requests with Claude Code (Aug 2026) | Hard | AI-Assisted Code Review | Onsite: with an online VS Code environment, a GitHub-like site and Claude Code available, explain the problem each of four PRs solves and comment on it, then choose one and improve it. TypeScript required in the reported loops. An Oct 2026 report puts it at 55 minutes: decide which changes should be blocked and why, then fix one |
| 25 | Repair a Stock-Trading Agent Loop (Oct 2026) | Medium-Hard | Agentic Coding | Starter code calls an LLM API with tool schemas and Python functions to answer questions about prices and purchase costs; find why it fails and fix it |
| 26 | Fair Coin from an Unfair Coin (Nov 2026) | Medium | Probability | Produce a fair result from a coin of unknown bias, then build on it over four parts |
| 27 | Hashtag Selector (frontend phone screen, Nov 2026) | Medium | Frontend | Autocomplete input: suggestions while typing, then picking one |
| 28 | DNS Resolver (OA, Jun 2026) | Medium-Hard | Progressive OA | Four-level CodeSignal exercise in the same style as the banking and database assessments |

**Progressive layers reported in 2026**: *Bank Ledger* now adds delayed cashback and spending-analytics levels. *LRU Cache* goes beyond the bugfix to demand durability, survive a process restart and restore usage order from disk. *Web Crawler* runs up to 7 follow-up levels: single-threaded BFS with `htmlParser.getUrls(url)` -> threads/processes/async -> a GIL discussion -> multi-machine scaling. *Greedy Tokenizer* uses longest-match tokenization against a vocabulary with unknown-token merging, and also appears as a code-review exercise. **Sep 2026 layers**: the *LRU Cache* durability step is now specified as a write-ahead log (on-disk format, write ordering relative to the in-memory update, recovery from a partially written record, compaction or snapshots with an atomic switch-over). *Web Crawler* adds a same-hostname constraint with URL fragments stripped before dedup; follow-ups ask why a thread-safe set can still be misused in a check-then-fetch sequence and why an empty work queue does not mean the crawl is finished. *Distributed Mode/Median* adds a full distributed sort while minimizing traffic across the 10 nodes.

### Anthropic LeetCode Practice (Mapped to Focus Areas)

| No. | Question | Difficulty | Category |
| --- | -------- | ---------- | -------- |
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium | Design |
| 2 | [Web Crawler Multithreaded](https://leetcode.com/problems/web-crawler-multithreaded) | Medium | Concurrency / BFS |
| 3 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree) | Medium | Trie / NLP |
| 4 | [Word Break](https://leetcode.com/problems/word-break) | Medium | DP / Strings |
| 5 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium | Design |
| 6 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store) | Medium | Design / Binary Search |
| 7 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard | Trees / Design |
| 8 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists) | Hard | Heap / Distributed |
| 9 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium | Graph / Topological Sort |
| 10 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium | Graph / DFS |
| 11 | [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self) (phone screen; O(n log n) required) | Hard | Merge Sort / BIT |

### Anthropic System Design

| No. | Question | Key Concepts |
| --- | -------- | ------------ |
| 1 | Design RLHF training pipeline | Data collection, reward model, PPO loop |
| 2 | Design distributed training system | Model parallelism, gradient sync, fault tolerance |
| 3 | Design inference optimization system | KV cache, quantization, dynamic batching |
| 4 | Design red-teaming and adversarial evaluation platform | Attack generation, defense layers, metrics |
| 5 | Design Constitutional AI feedback loop | Principle-based critique, revision chains, scalable oversight |
| 6 | Design APIs for developers to access Anthropic's models securely and efficiently | CreateCompletion/StreamCompletion, key management, usage tracking, model routing, GPU-backed serving with batching |
| 7 | Design request batching + GPU utilization under variable load | Dynamic batching, queueing |
| 8 | Design the Claude chat service | End-to-end serving |
| 9 | Design a batch preprocessing service for LLM training data | Prioritization, Kubernetes elastic scaling |
| 10 | Design evaluation pipelines and a red-teaming workflow | Safety as a first-class requirement |
| 11 | Design distribution of model weights (hundreds of GB) from object storage to GPU workers; variant: stream one large file to 1000+ machines | Chunking, fan-out topology (tree or peer-to-peer), bandwidth limits, integrity checks; 16 reports through Aug 2026 |
| 12 | Design a prompt playground like the Anthropic Console | Product scoping plus UI/UX plus backend: prompt versioning, streaming, usage tracking. Oct and Nov 2026 follow-ups: the same prompt saved from two tabs, and access to cached content after a share link is revoked |
| 13 | Schedule one-GPU small-model and eight-GPU large-model inference on a shared GPU pool | Gang reservations, cache-safe batching, deadline-aware queues, fairness, backpressure, overload handling, workload simulation (MLE technical screen, Aug-Sep 2026) |
| 14 | Design a real-time one-to-one chat system (web only) | Connection fan-out, ordering, presence, persistence; 7 reports through Aug 2026 |
| 15 | Performance-model a sharded matrix multiply | FLOPs vs bytes vs network per shard, roofline analysis, which resource binds first (ML system design round, Sep 2026) |
| 16 | Design a telemetry system | Ingestion, aggregation and query paths, cardinality, cost (phone screen, Sep 2026) |

Anthropic's design rounds treat the safety/moderation layer as a first-class requirement and focus on AI/ML workloads rather than "design Twitter."

### Anthropic ML and AI Safety

| No. | Topic | Category |
| --- | ----- | -------- |
| 1 | Implement attention mechanism from scratch | Coding / Transformers |
| 2 | Explain and implement Constitutional AI approach | AI Safety |
| 3 | Design RLHF training pipeline | Training / Alignment |
| 4 | Red-teaming and adversarial evaluation design | Safety / Evaluation |
| 5 | Model interpretability and mechanistic understanding | Research |
| 6 | Scaling laws and compute-optimal training | Research / Scaling |
| 7 | Implement a recent paper (often an Anthropic paper) live | Research Coding |
| 8 | Mechanistic interpretability: activation patching, steering vectors, probing | Interpretability |
| 9 | Build attention-pattern visualizations | Interpretability |
| 10 | KV-cache management and GPU memory optimization | Inference |

**Research engineer loop**: recruiter -> tech screen -> 4-5 rounds including research-coding (implement a paper), an ML-systems round, a research-fluency round, a cross-functional round, and the values round.

---

## Palantir

> **2025-2026 Trends**: Unique 4-round format (you get 3 of 4: Decomposition, System Design, Re-engineering/Debugging, Coding). Each round includes 20 min behavioral. Loop: screen -> 60-min CodePair -> 3x60-min onsite -> hiring manager.
>
> **The OA is a 3-part practical HackerRank (~90 min): one coding + one SQL + one REST API/pagination task**: not pure DSA. Graph/BFS/DFS and hash map problems dominate, wrapped in narrative prompts that require extracting requirements before coding. **AI use is strictly prohibited in interviews**: a notable divergence from the industry's 2026 drift toward AI-assisted rounds.
>
> **New in 2026**: decomposition prompts have gone AI/LLM-flavored (LLM claim summarization for an insurer, a shipment-rerouting agent, retailer demand forecasting) alongside the classics. Design rounds treat correctness and fault tolerance as first-class constraints, data integrity, access control, auditability, failure modes. **Meritocracy Fellowship** (launched 2025) is an alternative pipeline for high-school grads (SAT >= 1460 / ACT >= 33, $5,400/mo, 4 months); the first cohort took 22 fellows from 500+ applicants, "more than a handful" converted to full-time offers in December 2025, and the second cohort runs August to December 2026. Fellows who excel interview for full-time roles without a degree.
>
> **Reported Jul to Aug 2026**: the FDE technical screen can itself pair a short LeetCode-style exercise with a long-file debugging task (multiple bugs), the FDE loop runs one decomposition round before the onsite and a second inside it alongside coding and the Learning interview, and candidates report about five weeks between the hiring-manager round and a decision. The intern OA has moved to a 3-part business-logic build (grocery coupon system) where rounding and stacking order decide the hidden tests.

### Palantir Coding Problems

| No. | Question | Difficulty | Category |
| --- | -------- | ---------- | -------- |
| 1 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium | Intervals / Sorting |
| 2 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium | Graph / DFS / BFS |
| 3 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium | Design / Hash Map |
| 4 | [Course Schedule](https://leetcode.com/problems/course-schedule) | Medium | Graph / Topological Sort |
| 5 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium | Graph / Topological Sort |
| 6 | [All Ancestors of a Node in DAG](https://leetcode.com/problems/all-ancestors-of-a-node-in-a-directed-acyclic-graph) | Medium | Graph / DFS |
| 7 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists) | Hard | Heap / Linked List |
| 8 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard | Two Pointers / Stack |
| 9 | [Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching) | Hard | DP / String |
| 10 | [Subdomain Visit Count](https://leetcode.com/problems/subdomain-visit-count) | Medium | Hash Map / String |
| 11 | [Find the Celebrity](https://leetcode.com/problems/find-the-celebrity) | Medium | Array / Logic |
| 12 | [UTF-8 Validation](https://leetcode.com/problems/utf-8-validation) | Medium | Bit Manipulation |
| 13 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water) | Medium | Two Pointers |
| 14 | [Max Area of Island](https://leetcode.com/problems/max-area-of-island) | Medium | Graph / DFS |
| 15 | [Integer to English Words](https://leetcode.com/problems/integer-to-english-words) | Hard | String / Math |
| 16 | [Minimum Time Difference](https://leetcode.com/problems/minimum-time-difference) | Medium | String / Sorting |
| 17 | [Flood Fill](https://leetcode.com/problems/flood-fill) | Easy | BFS / DFS |
| 18 | [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops) | Medium | Shortest Path |
| 19 | [Word Ladder](https://leetcode.com/problems/word-ladder) | Hard | BFS / State-Space Search |
| 20 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock) | Easy | Array |

### Palantir OA Problems (2026, HackerRank 3-part)

| No. | Problem | Part | Description |
| --- | ------- | ---- | ----------- |
| 1 | Shape classes | Coding (OOP) | Circle/rectangle/square area with ceiling of result |
| 2 | Client session duration | SQL | 3-table join (CITIES/CLIENTS/SESSIONS), sum durations per city |
| 3 | Finest Food Outlets | REST API | Fetch restaurant data from a paginated endpoint, aggregate JSON |
| 4 | Grocery coupon system (3 parts, FDE intern OA, Aug 2026) | Coding (multi-part) | Part 1: percentage coupons on items priced in integer cents, round each item discount to the nearest cent with round(); Part 2: item and category discounts stack multiplicatively, item first, 80% cap per item; Part 3: choose discounts under a 20-point budget (item = 2 points, category = 5) to maximize savings and output the selection |

**Phone screens reported October and November 2026** (about 40 minutes of coding): a session manager that keeps load balanced across servers; daily portfolio totals that carry the last known price forward; positions where two given words appear within k of each other; merging intervals with decimal endpoints and listing the gaps; merging k sorted arrays.

### Palantir System Design

Palantir system design ties directly to their product domain:

| No. | Question | Key Concepts |
| --- | -------- | ------------ |
| 1 | Design multi-source data integration platform | Schema normalization, CDC, ETL/ELT pipelines |
| 2 | Design fine-grained access control for sensitive datasets | ABAC vs RBAC, row/column-level security |
| 3 | Design a knowledge graph for entity tracking | Entity resolution, ontology versioning, temporal modeling |
| 4 | Design real-time anomaly detection on streaming data | Streaming ingestion, windowing, alerting |
| 5 | Design immutable audit log with data lineage | Event sourcing, replayability |

### Palantir Unique Rounds

**Decomposition Interview** (Non-coding, most distinctive round):
- Framework: Goal -> Inputs/Outputs -> Assumptions -> Subproblems -> Tests -> Integration
- *AI-flavored prompts (new in 2026)*: an insurer wants LLM-powered claim summarization; a logistics firm wants an agent to reroute shipments; unify bank fraud detection across legacy systems; an enterprise platform for 500 data sources; retailer demand forecasting; reduce 911 response times
- *Classics still rotating*: "How would you design technology to help elderly people with poor vision cook safely?"; chess game; parking garage management; social graph with friend recommendations; infection-spread tracking; taxi dispatch; hospital patient records; smart city traffic management

**Re-engineering (Debugging) Interview**:
- Debug 500-1000 lines of pre-written code with intentional bugs and red herrings
- Examples: HashMap with incorrect if-else logic, contact tracing double-counting bug

**FDSE vs SWE differences**: FDSE interviews weight decomposition higher with Easy-Medium coding; SWE interviews have Medium-Hard coding with infrastructure-scale system design

---

## Tesla

> **2025-2026 Trends**: Greedy + string manipulation heavily tested (Reorganize String is most-asked). Prefix sum / subarray problems common. For embedded/firmware roles, expect C/C++ and real-time constraints. OA is ~85-90 min, 3 problems on Codility.
>
> **New in 2026**: take-homes have been **replaced by a ~60-min practical CoderPad screen** for many teams, and Tesla is shifting back toward in-person onsites for stronger live signal. **Googling and documentation are allowed during coding rounds; LLM/Copilot use is at interviewer discretion**: evaluators explicitly watch whether you critically review code rather than paste blindly. Questions are team-tied rather than generic LeetCode: Autopilot/firmware/energy loops add domain exercises (sensor data parsing, state machines, scheduling). Autopilot loops of up to 7 rounds reported. Difficulty across ~47 tracked problems: 8 Easy / 33 Medium / 6 Hard, with arrays+sorting the highest volume. August to September 2026 reports skew toward backend design prompts (Supercharger backend, CDN, order fulfillment, blob storage for build artifacts, video sharing) plus a hiring-manager infrastructure walk-through: trace a change from monorepo commit to over-the-air vehicle update. Some final-round candidates are asked to submit an "Evidence of Excellence" write-up, a one-to-two page summary of their most significant technical achievement.

### Tesla Algorithms

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Reorganize String](https://leetcode.com/problems/reorganize-string) | Medium |
| 2 | [Two Sum](https://leetcode.com/problems/two-sum) | Easy |
| 3 | [Group Anagrams](https://leetcode.com/problems/group-anagrams) | Medium |
| 4 | [3Sum](https://leetcode.com/problems/3sum) | Medium |
| 5 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray) | Medium |
| 6 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k) | Medium |
| 7 | [Find Pivot Index](https://leetcode.com/problems/find-pivot-index) | Easy |
| 8 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array) | Medium |
| 9 | [Word Ladder](https://leetcode.com/problems/word-ladder) | Hard |
| 10 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive) | Hard |
| 11 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring) | Hard |
| 12 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary) | Hard |
| 13 | [Minimum Area Rectangle](https://leetcode.com/problems/minimum-area-rectangle) | Medium |
| 14 | [Find Peak Element](https://leetcode.com/problems/find-peak-element) | Medium |
| 15 | [Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string) | Medium |
| 16 | [Palindrome Permutation](https://leetcode.com/problems/palindrome-permutation) | Easy |
| 17 | [Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list) | Easy |
| 18 | [Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words) | Medium |
| 19 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array) | Medium |
| 20 | [Task Scheduler](https://leetcode.com/problems/task-scheduler) | Medium |
| 21 | [Sort Colors](https://leetcode.com/problems/sort-colors) | Medium |
| 22 | [Rotate Image](https://leetcode.com/problems/rotate-image) | Medium |
| 23 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium |
| 24 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists) | Hard |
| 25 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard |
| 26 | [Decode Ways](https://leetcode.com/problems/decode-ways) | Medium |
| 27 | [Shortest Bridge](https://leetcode.com/problems/shortest-bridge) | Medium |
| 28 | [Flatten a Multilevel Doubly Linked List](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list) | Medium |
| 29 | [Rearrange Array Elements by Sign](https://leetcode.com/problems/rearrange-array-elements-by-sign) | Medium |
| 30 | Implement reduce, then derive map and filter from it | Easy |
| 31 | Collect characters along a grid path, then extend DFS to branching paths | Medium |

### Tesla System Design

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 2 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree) | Medium |
| 3 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard |
| 4 | [Design HashMap](https://leetcode.com/problems/design-hashmap) | Easy |
| 5 | [Design Underground System](https://leetcode.com/problems/design-underground-system) | Medium |
| 6 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium |
| 7 | Design a Rate Limiter (LLD implementation round) | Medium |
| 8 | Design a Supercharger backend: billing, stall telemetry, nearest available charger | Hard |
| 9 | Design a non-mutating JSON merge API with pluggable overwrite or append behavior | Medium |
| 10 | Design an order fulfillment system (inventory, payment, warehouse orchestration) | Medium |
| 11 | Design a content delivery network | Medium |
| 12 | Design distributed blob storage for build artifacts | Hard |
| 13 | Design a video sharing platform (resumable uploads, idempotent transcoding, adaptive playback) | Hard |

Tesla-specific system design: telemetry pipeline for vehicle data, real-time monitoring for energy systems, shortest path between Tesla chargers. Architecture rounds (1-2, weighted more for staff) are tied to the team's actual work rather than a canonical public list. Interviewers start from "what are we trying to do?" and grade requirements-gathering. Domain variants: React/frontend implementation design, backend fundamentals, and embedded/hardware-aware design with HW-SW tradeoffs.

**Tesla custom problems**: sensor data parsing (parse/validate noisy sensor streams), state machine implementation (vehicle/charging states and transitions), scheduling/simulation problems from an internal question bank, and bitwise/register exercises for firmware roles.

### Tesla Embedded Systems

For firmware/embedded roles (Autopilot, battery management, motor controllers):

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits) | Easy |
| 2 | [Reverse Bits](https://leetcode.com/problems/reverse-bits) | Easy |
| 3 | [Single Number](https://leetcode.com/problems/single-number) | Easy |
| 4 | [Counting Bits](https://leetcode.com/problems/counting-bits) | Easy |
| 5 | [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number) | Medium |
| 6 | [Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers) | Medium |

Domain-specific: interrupt-safe circular buffers in C, CAN bus protocol design, RTOS task scheduling, mutex vs. semaphore, I2C/UART/SPI protocol selection.

---

## Databricks

> **2025-2026 Trends**: OA is 4 problems in 70 minutes on CodeSignal (2 easy, 2 medium), webcam-proctored, single browser, scored on a scale "resembling a credit score, up to 850" (~30% pass rate). Onsite is **fully virtual in 2026** and standardized: 2 algorithm rounds + a **dedicated 60-min concurrency/multithreading round** (unique among tech companies, "most companies wave at the topic; Databricks makes it an entire hour") + system design + behavioral; senior/staff sometimes get a second system design round.
>
> **Small question pool, deep follow-up variations**: candidates report the same core problems (SnapshotSet, Lazy Array, House Robber variants, Tic-Tac-Toe) recycled with escalating twists, including "now distribute this with Spark" follow-ups. ML and platform engineering interviews are increasingly intertwined post-acquisitions, feature-store and Spark-internals prompts now appear in generalist SWE loops. ~25% of candidates pivot teams post-onsite.
>
> **Reported Jun to Sep 2026**: the KV store with hit-counter or load statistics is now the most common phone screen; senior loops run phone screen plus five onsite rounds (two coding, System Programming, hiring manager, architecture); design rounds increasingly stop at API and schema level (chat system, bookseller) rather than scaling; and Databricks asks for references the day after the onsite, with one candidate who cleared the full loop rejected a week after reference checks.
>
> **November 2026**: software engineering intern invites list an "AI-Assisted Algorithms" round, and solutions architect and forward-deployed loops include a vibe coding round where the assistant writes most of the code and you explain it.

### Databricks Algorithms and Design

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days) | Medium |
| 2 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard |
| 3 | [Max Stack](https://leetcode.com/problems/max-stack) | Hard |
| 4 | [All O'one Data Structure](https://leetcode.com/problems/all-oone-data-structure) | Hard |
| 5 | [Word Break](https://leetcode.com/problems/word-break) | Medium |
| 6 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges) | Medium |
| 7 | [All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree) | Medium |
| 8 | [Decode String](https://leetcode.com/problems/decode-string) | Medium |
| 9 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin) | Medium |
| 10 | [Asteroid Collision](https://leetcode.com/problems/asteroid-collision) | Medium |
| 11 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium |
| 12 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store) | Medium |
| 13 | [Snapshot Array](https://leetcode.com/problems/snapshot-array) | Medium |
| 14 | [Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string) | Medium |
| 15 | [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops) | Medium |
| 16 | [IP to CIDR](https://leetcode.com/problems/ip-to-cidr) | Medium |
| 17 | [Max Area of Island](https://leetcode.com/problems/max-area-of-island) | Medium |
| 18 | [House Robber II](https://leetcode.com/problems/house-robber-ii) | Medium |
| 19 | [Design Tic-Tac-Toe](https://leetcode.com/problems/design-tic-tac-toe) (variable board size + configurable win condition) | Medium |
| 20 | [Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words) (in a stream, under memory constraints) | Medium |
| 21 | [LRU Cache](https://leetcode.com/problems/lru-cache) (with hit-count tracking + thread safety) | Medium |
| 22 | [Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator) | Medium |

### Databricks Custom Problems

| No. | Problem | Difficulty | Category |
| --- | ------- | ---------- | -------- |
| 1 | **SnapshotSet / versioned iterator**: set whose iterator reflects state at creation time; later put/remove must not affect it | Hard | Design (most-reported) |
| 2 | **Lazy Array**: lazy evaluation with chained `map` operations and `indexOf` | Hard | Design |
| 3 | Revenue System, track customer revenue including referral chains; top-k filtered queries | Hard | Design |
| 4 | In-place incremental (delta) encoding, store array as diffs; follow-up: distribute with Spark | Medium-Hard | Arrays / Distributed |
| 5 | Replaying shell commands, simulate history with `cp`/`ls`/`mv`/`!<index>` | Medium | Simulation (OA) |
| 6 | SMS message splitting, split text with `<x/y>` suffixes, minimize count | Hard | Strings (OA) |
| 7 | Lamps on a number line, interval coverage counting | Medium | Intervals (OA) |
| 8 | Path between two nodes of a k-th order Fibonacci tree given by its pre-order numbering, found in O(log n) without building the tree (still asked Oct 2026) | Hard | Trees |
| 9 | IP firewall ALLOW/DENY rules over CIDR blocks (still asked Nov 2026) | Medium | Bit manipulation (phone screen) |
| 10 | KV store with load stats: put/get plus averageGet/averagePut, extended to stats over the past 1 hour, 1 day and 1 week | Medium-Hard | Design (senior phone screen, Jul 2026) |
| 11 | KV store with get_load(): QPS for get and put over a 5-minute window using system time; the edge case is dividing by min(server uptime, 300), not a fixed 300; follow-ups: 300-day windows (hierarchical buckets), sparse vs bursty traffic | Medium | Design (phone screen, Jun 2026; one candidate was rejected on that edge case) |
| 12 | Encrypted file tree: given DirectoryNode/FileNode with is_encrypted flags, count encrypted vs unencrypted files, then pick file-level vs directory-level encryption calls to minimize total cost | Medium-Hard | Trees / Greedy (onsite, Jul 2026) |
| 13 | Referral credit tracker: credits per account, query accounts above a threshold; follow-up: indirect referral chains (variant of the Revenue System problem) | Medium-Hard | Design (onsite, Sep 2026) |
| 14 | Generic Tic-Tac-Toe on an N x M board with K in a row to win, checked after every move; Sep 2026 follow-up: automated play | Medium | Design (onsite, Jul and Sep 2026) |
| 15 | Optimal commute on a city grid: home, office, blocked cells, and street cells reserved for one transport mode; find the best mode with a search per mode | Medium | Graph / BFS (phone and onsite, Oct 2026) |

### Databricks Concurrency (Dedicated Round)

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Print in Order](https://leetcode.com/problems/print-in-order) | Easy |
| 2 | [Print FooBar Alternately](https://leetcode.com/problems/print-foobar-alternately) | Medium |
| 3 | [Building H2O](https://leetcode.com/problems/building-h2o) | Medium |
| 4 | [The Dining Philosophers](https://leetcode.com/problems/the-dining-philosophers) | Medium |
| 5 | [Fizz Buzz Multithreaded](https://leetcode.com/problems/fizz-buzz-multithreaded) | Medium |

Custom concurrency problems also reported: **multi-threaded logger** efficiently draining a message queue (classic prompt), thread-safe logger with disk flush, **rate limiter (token bucket)** with burst probing ("client sends 10x their limit in the first 100ms of the window"), producer-consumer with condition variables. A **concurrent file logger** (many threads writing to one file: locking, buffering, concurrent writes, then performance follow-ups) was the whole System Programming round in a July 2026 senior loop; the round still appears as "System Programming" on the schedule. The October and November 2026 version is a **durable log writer**: a library that thousands of threads call at once, where data must survive a crash. Expect questions on file I/O, batching writes to disk and when to acknowledge.

### Databricks System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Bookstore: return the cheapest copy of a book across 50-200 seller integrations within a 10-20s latency budget | Long-running Databricks staple |
| 2 | Throttle system: rate limiting + circuit breaker to prevent cascading failures | Resilience |
| 3 | Payment gateway: card routing, validation APIs, failure handling, load estimation | Distributed systems |
| 4 | Dependency-aware job scheduler for Spark workloads | Executor cores/memory as first-class constraints |
| 5 | Multi-tenant feature store at 50K QPS with sub-50ms p99 | ML platform round |
| 6 | Add delete + trash functionality to a database | New grad onsite |
| 7 | Spark internals as design: "what happens when you join two billion-row DataFrames"; Delta Lake transaction log vs Iceberg/Hudi | Domain depth |
| 8 | Design a chat system: interfaces, API and DB schema, basic message flows, little scaling discussion | Reported in Jul and Sep 2026 onsites |
| 9 | Design an online bookseller: browse/search, inventory, ordering, payment, order management | Architecture round, Jul 2026 senior loop |
| 10 | Design a music playlist service | Phone-screen system design on the full-stack track, Jul 2026 |
| 11 | Design a distributed file system | Create, list, put, get and delete for files and directories; metadata vs data path, replication (Nov 2026) |
| 12 | Design an ad marketplace | Choose an ad provider per request, track clicks, enforce daily budgets (phone screen, Nov 2026) |

---

## Stripe

> **2025-2026 Trends**: Stripe does NOT use traditional LeetCode-style interviews. Problems model real engineering work -- payment processing, debugging, API integration. Process spans 7-9 weeks. Unique rounds: Bug Squash (debug a GitHub repo with real issues), Integration (build with Stripe API), API Design (REST resource modeling, idempotency, versioning). Production code quality valued over algorithmic cleverness -- O(n^2) is fine if code is clean. Speed is NOT measured.
>
> **New in 2026**: the new-grad OA changed to a **single 60-minute multi-part question on HackerRank**: "measuring true coding ability with one question", with state-machine modeling and case-intensive hidden tests (some tracks still see 2 questions / 90 min).
>
> **Integration round rules clarified: web/docs search is allowed, but AI coding assistants are NOT permitted**; the round gives you a private GitHub repo + a real API, and you expose endpoints and handle paginated JSON. Bug Squash is unchanged as the signature round but now focuses sharply on financial-logic bugs: race conditions, missing idempotency checks, non-atomic check-then-act, and unvalidated refund logic, roughly 5-7 bugs in ~200 lines.
>
> **New since July 2026: Stripe runs a separate AI-assisted coding round** while the Integration round stays AI-free. Senior candidates report two AI-assisted phone screens where the model writes the code and you are scored on reviewing it and directing algorithm and class design; the onsite adds an "AI programming exercise" (the transaction risk rule parser) where you drive Claude Opus or a Codex-style agent, talk through every step, and write your own tests. One interviewer ended the round early once satisfied the model could carry the requirements. A Sep 2026 senior onsite was bug hunt + AI pairing + no-AI integration (BikeMap) + behavioral, with no system design and no LeetCode. Bug Squash now ships an IDE setup email: install the plugins beforehand, because one candidate lost 15 minutes to a VS Code debugger that would not start. The OA remains one multi-part problem in 60 minutes; the two problems in heavy rotation are the deployment window scheduler and data center routing.

### Stripe Coding and Integration

Stripe avoids LeetCode; these are the closest **analogues** to reported Stripe problems, useful for pattern practice, not literal questions.

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum) | Easy |
| 2 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 3 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium |
| 4 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium |
| 5 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements) | Medium |
| 6 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k) | Medium |
| 7 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store) | Medium |
| 8 | [Course Schedule](https://leetcode.com/problems/course-schedule) | Medium |
| 9 | [Coin Change](https://leetcode.com/problems/coin-change) | Medium |
| 10 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard |
| 11 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum) | Hard |
| 12 | [Evaluate Division](https://leetcode.com/problems/evaluate-division), analogue of the multi-hop currency-conversion problem | Medium |
| 13 | [Invalid Transactions](https://leetcode.com/problems/invalid-transactions), analogue of the fraud-detection OA | Medium |
| 14 | [Single-Threaded CPU](https://leetcode.com/problems/single-threaded-cpu), analogue of the subscription-notification scheduler | Medium |
| 15 | [Task Scheduler](https://leetcode.com/problems/task-scheduler), analogue of store-closing-time penalty ordering | Medium |
| 16 | [LFU Cache](https://leetcode.com/problems/lfu-cache), analogue of the duplicate-request/idempotency store | Hard |

### Stripe Bug Squash and API Design

**Custom Problems (unique to Stripe)**

| No. | Problem | Category | Description |
| --- | ------- | -------- | ----------- |
| 1 | **Accept-Language header parser** | Parsing | Parse q-values, sort by quality; the long-standing Stripe screen, still reported in 2026 |
| 2 | **Currency conversion string parsing** | Parsing / Graph | `"USD:CAD:DHL:5,USD:GBP:FEDX:10"`; part 2: multi-hop conversion; part 3: best rate over all paths |
| 3 | Invoice Reconciliation | Data Processing | Parse CSV of transactions, filter by status, output totals per user; match payments to invoices on memo lines. Sep 2026 three-part version: match by invoice ID in the payment memo; then exact-amount match with earliest due date first; then a forgiveness range, with priority rules when both exact and range matches exist; finishing part 2 was not enough |
| 4 | Request Deduplication | Integration | Build an idempotent request handler preventing duplicate charges |
| 5 | Webhook Handler Debug | Bug Squash | Find and fix bugs in a failing webhook handler with unit tests |
| 6 | API Response Parser | Bug Squash | Debug a parser that silently drops fields |
| 7 | Payment Retry Logic | Integration | Implement retry logic with exponential backoff |
| 8 | Shipping Cost Calculator | Multi-part | Multi-carrier business-logic simulation with extensibility follow-ups |
| 9 | Card range obfuscation | OA | Merge overlapping card-number ranges then mask digits |
| 10 | Fraud detection stream | OA | CHARGE/DISPUTE events, per-MCC fraud thresholds, real-time flagging |
| 11 | Subscription notification scheduler | OA | Start/interval/count, chronological output |
| 12 | CSV parse + validate (4 parts) | Onsite | Headers, row values, cross-column deps, circular dependency detection via graph |
| 13 | Atlas company name check | OA | Validation + blacklist |
| 14 | Integration round task | Integration | Private repo + docs: expose names/emails via a CLI endpoint, consume a paginated API, pick optimal endpoints from the API surface |
| 15 | Data center routing (3-part OA) | OA | REGISTER region lat lon capacity (defaults healthy) and SET_HEALTHZ region state with range validation, OK or ERROR; ROUTE lat lon using the given Haversine formula with integer rounding; then route to the nearest healthy region, alphabetical tiebreak, output "NONE 0" when none is healthy. Aug and Sep 2026, described as "almost entirely a math problem" |
| 16 | Deployment window scheduler (2-part OA) | OA | Part 1: merge allowed and freeze windows over a recurring 10,080-minute week into deployable slots; Part 2: given utc_now, lead_time_minutes, min_continuous_minutes and k, map per-rule timezone offsets onto the UTC week (handle week-boundary wraparound, split long intervals greedily) and return the first k windows. The most-reported Stripe OA from May to Sep 2026; most candidates do not finish part 2 |
| 17 | KYC business validation (4 parts) | Phone screen | Skip rows with no business name and require every other column; enforce a 5-32 character limit on one field and keyword checks on the description; mark verified only if at least half the name's words appear in a nickname field, ignoring suffixes like LLC and Inc; print verified/not verified per line in input order. Aug 2026 |
| 18 | Task tree renderer | Phone screen | Parse root records (timestamp, task_id, task_name) and subtask records (parent_id) into a parent-child map and print the tree with box-drawing connectors: a branch glyph for a non-final sibling, a corner glyph for the final one. Sep 2026 |
| 19 | requests 307 redirect bug | Bug Squash | Make the Python requests library resend a POST body after a 307: plain string, seekable BytesIO at offset 0, and a partially read stream with the cursor at 5. Root cause: the body stream is read to the end on the first send and never rewound. Sep 2026 |
| 20 | BikeMap GeoJSON renderer | Integration (no AI) | Parse GeoJSON ride coordinates and print the first ten; POST a JSON body to the open-source staticmap API and save the PNG; then draw start and end markers with alternating-color path segments in ten-point groups. Replaces the paginated-API task in Aug and Sep 2026 loops |
| 21 | Transaction risk rule parser | AI-Assisted Coding | Rule strings ("merchant name can't equal X") applied in order to transaction records with accept/block outcomes; part 2 adds Boolean fields and AND/OR (watch merchant names that contain "and" or "or"); part 3 adds parentheses and compound conditions. You write the tests yourself. Sep 2026 |
| 22 | Request replay | Integration (no AI) | Five API requests run in order against a service: the first two return 200 and the next three fail. Debug each failure. One Java candidate never got past a 403 caused by authentication and lost the rest of the hour to HTTP and JSON library setup. Oct and Nov 2026 |
| 23 | Incident monitor | OA | Read transaction logs and raise an alert when failed calls become too frequent, across several parts. Nov 2026 |
| 24 | RBAC role resolver | Phone screen | Resolve a user's effective roles across an organization with nested workspaces. Nov 2026 |
| 25 | Linked merchant matching | Phone screen | Group merchant records that share a name, email or phone number, directly or through another record. Nov 2026 |
| 26 | Transaction fee calculator | Phone and onsite | Compute fees per transaction from CSV input as the rules grow. Nov 2026 |
| 27 | Split tender payments | OA | One purchase paid with several methods, such as a gift card plus a card. Nov 2026 |
| 28 | Payout scheduler and reserve calculator | Phone screen | Decide which payout each transaction belongs to; a second problem computes how much to hold back as a reserve. Nov 2026 |
| 29 | Payment partner routing | OA | Pick a bank by country, currency and current availability. Nov 2026 |
| 30 | Reliable LLM API call | OA | Wrap a chat API: retry failed calls, validate the response, and retry when validation fails. Nov 2026 |
| 31 | Colander and Jackson Core bugs | Bug Squash | Colander: several validators run together and their errors must be combined correctly. Jackson Core: fix a planted parser bug. Oct and Nov 2026 |

**System Design**: Stripe's webhook delivery system (reliability while minimizing duplicate delivery, idempotency, retries, exactly-once reasoning); distributed API rate limiter handling burst traffic; payment system with idempotency and exactly-once semantics; fraud-detection pipeline (Radar-like); multi-currency payment routing; design an HTTP server. Domain knowledge expected: PCI compliance, idempotency patterns, double-entry bookkeeping. An Aug 2026 senior loop asked for a metrics monitoring system simplified to counters; a Sep 2026 senior onsite had no system design round at all. October and November 2026 loops asked for a ledger service, a feature flag SDK for internal teams, and checkout promotion codes limited to one per purchase.

---

## NVIDIA

> **2025-2026 Trends**: Most strategically central tech company in 2026 due to AI infrastructure dominance. Emphasizes performance awareness over generalist coding. After solving baseline, expect follow-ups: "How does this behave under memory pressure? What's the cache miss profile? How would you parallelize across 10,000 threads?" C++ essential for systems/GPU roles; Python acceptable for ML/infra. Difficulty: 8 Easy, 29 Medium, 9 Hard across 46 tracked problems.
>
> **New in 2026**: loops are team-scoped with genuine-medium coding and a **"build from scratch" preference: interviewers prefer you avoid built-in library functions**. Recruiter screen -> 1-2 phone screens -> a 4-6 interview final stage over 6-8 weeks.
>
> **In-person interview required**: [NVIDIA's hiring page](https://www.nvidia.com/en-us/about-nvidia/careers/how-we-hire/) says you complete an onsite interview at an NVIDIA office before you can be considered for an offer, and that unapproved tools such as ChatGPT lead to disqualification. Interns typically have phone interviews only. Candidates report bespoke variants over tagged problems ("brushing up on NVIDIA classification problems on LeetCode wasn't particularly helpful"). Classic problems now get systems extensions: LRU Cache follow-ups ask you to make it thread-safe with a read-write lock (and why RW lock vs mutex), or relate it to GPU memory caching semantics.
>
> **AI-infra system design is the new senior bar**: batch inference APIs on GPU clusters, tensor+pipeline parallelism across H100s, and naming TensorRT-LLM/vLLM tradeoffs. New grad rounds increasingly mix one PyTorch problem + one LC medium.
>
> **Reported Apr to Sep 2026**: senior loops include a **code review round** (read a Python script, find the bugs) both inside the coding phone screen and as its own onsite round, plus a low-level design round (sync LDAP user data to Slack and email) and a 30-minute hiring-manager design chat. July 2026 reports describe OA problems framed as "realistic day-to-day tasks" rather than tagged LeetCode, a 45-minute resume walk-through before any coding, brain teasers in some loops, and processes of about two months with long gaps; some international teams still run a take-home exam followed by a full C/C++ interview day.

### NVIDIA Algorithms

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Maximum Number of Events That Can Be Attended](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended) | Medium |
| 2 | [Min Stack](https://leetcode.com/problems/min-stack) | Medium |
| 3 | [Clone Graph](https://leetcode.com/problems/clone-graph) | Medium |
| 4 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin) | Medium |
| 5 | [Random Pick with Weight](https://leetcode.com/problems/random-pick-with-weight) | Medium |
| 6 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard |
| 7 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium |
| 8 | [Rotate Image](https://leetcode.com/problems/rotate-image) | Medium |
| 9 | [Word Break](https://leetcode.com/problems/word-break) | Medium |
| 10 | [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix) | Medium |
| 11 | [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix) | Hard |
| 12 | [Expression Add Operators](https://leetcode.com/problems/expression-add-operators) | Hard |
| 13 | [Word Ladder II](https://leetcode.com/problems/word-ladder-ii) | Hard |
| 14 | [Bus Routes](https://leetcode.com/problems/bus-routes) | Hard |
| 15 | [Making A Large Island](https://leetcode.com/problems/making-a-large-island) | Hard |
| 16 | [Special Binary String](https://leetcode.com/problems/special-binary-string) | Hard |
| 17 | [LRU Cache](https://leetcode.com/problems/lru-cache) (thread-safe RW-lock extension) | Medium |
| 18 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters) | Medium |
| 19 | [Maximum Binary Tree](https://leetcode.com/problems/maximum-binary-tree) | Medium |
| 20 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists) | Hard |
| 21 | [Group Anagrams](https://leetcode.com/problems/group-anagrams) | Medium |
| 22 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses) | Easy |
| 23 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock) | Easy |
| 24 | [Two Sum](https://leetcode.com/problems/two-sum) | Easy |
| 25 | [Course Schedule](https://leetcode.com/problems/course-schedule) | Medium |
| 26 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges) | Medium |
| 27 | [Coin Change](https://leetcode.com/problems/coin-change) | Medium |
| 28 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array) | Medium |
| 29 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list) | Easy |

### NVIDIA Custom Problems (2026)

| No. | Problem | Category | Description |
| --- | ------- | -------- | ----------- |
| 1 | Polynomial multiplication API in C | Systems / API Design | Design and implement the API from scratch |
| 2 | Temperature spike detection | Arrays / Streaming | Find spikes from (timestamp, CPU temp) pairs |
| 3 | Minimum sum after K operations | Greedy / Heap | Greedy-heap variant |
| 4 | Log processing/aggregation by HTTP status code | Hashing | Aggregate logs by status |
| 5 | Tree planting constraint satisfaction | Graph / Constraints | Constraint problem |
| 6 | Thread-safe LRU with read-write lock | Concurrency | Why RW lock vs mutex; GPU-cache semantics follow-up |
| 7 | PyTorch coding problem + LC medium in one round | ML / DSA | New grad format |
| 8 | Python code review: read a provided script and identify the bugs and problems | Code Review | Dedicated round in both the coding phone screen and the senior onsite (Apr 2026) |
| 9 | Sync user data from a directory (LDAP) to third-party apps such as Slack and email | Low-Level Design | Senior onsite LLD round, described as simple (Apr 2026) |
| 10 | Design a file scanner | Design | Senior phone-screen design round (Apr 2026) |
| 11 | Firmware protocol design with computer-networking concepts | Embedded / Systems | Embedded team technical round after an easy-to-medium LeetCode OA plus C++ data-structure questions (Jul 2026) |
| 12 | 10-coin split riddle | Brain teaser | Asked after a 45-minute resume walk-through and a practical DSA question (Jul 2026); brain teasers also reported in a Sep 2026 new-grad loop |

### NVIDIA GPU and Systems

**CUDA/GPU-Specific Problems**

| No. | Problem | Category | Description |
| --- | ------- | -------- | ----------- |
| 1 | CUDA Memory Optimization | GPU Programming | Optimize matrix operations for GPU memory hierarchy |
| 2 | CUDA Kernel Fusion | Performance | Fuse Transformer attention operations into efficient kernels |
| 3 | Matrix Multiplication Optimization | Parallel Computing | Implement GEMM considering cache locality and thread scheduling |
| 4 | Sorting Algorithm Parallelization | GPU Computing | Implement parallel sort analyzing stability and parallelizability |
| 5 | Memory Coalescing Analysis | CUDA | Fix uncoalesced memory access patterns in warp execution |
| 6 | Thread Synchronization | Concurrency | Implement barrier synchronization across thread blocks |
| 7 | Multi-GPU Communication | Distributed | Optimize communication patterns in distributed training |

**Key topics**: GPU memory architecture (SRAM vs HBM), CUDA thread hierarchy (threads/warps/blocks/grids), KV-cache optimization, LoRA fine-tuning, Mixture-of-Experts, beam search. **CUDA conceptual drills (2026)**: explain memory coalescing; profile a slow kernel with Nsight Compute; fix uncoalesced access / bank conflicts / thread divergence; make a kernel scale across GPU architectures; occupancy analysis.

### NVIDIA System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design a batch inference API for a GPU cluster | Queuing, batching under constraints, GPU-memory-aware load balancing (most-reported) |
| 2 | Design distributed inference at 10,000 RPS with sub-100ms P99 across H100s | Tensor parallelism intra-node via NVLink, pipeline parallelism across nodes via InfiniBand |
| 3 | Serve multiple LLMs efficiently on one GPU cluster | Multi-model serving |
| 4 | Multi-tenant inference platform with KV-cache sharing and fair scheduling | Isolation, fairness |
| 5 | HPC data pipelines, distributed storage, real-time telemetry | Role-dependent |

---

## Uber

> **2025-2026 Trends**: Interviews reflect product domain -- routing, dispatch, surge pricing map to graph traversal, streaming aggregation, sliding-window patterns. OA: 4 problems in 70-90 minutes on CodeSignal (easy/medium arrays + harder graph/DP), followed by a 4-6 round onsite. Code readability explicitly evaluated. L5A (Senior): 5 rounds total with elimination Round 0 (LeetCode Medium). Difficulty: 7% Easy, 73% Medium, 20% Hard.
>
> **New in 2026**: **machine-coding / LLD rounds are the differentiator at senior levels**: coding is the primary gate while system-design quality decides leveling (L5a/L5b/Senior/Staff). Original non-LeetCode problems appear in "Hack2Hire" assessments. Questions cluster into four families: graphs/BFS-DFS, sliding window/two pointers, heaps/streaming, and cache/design, with domain-flavored twists (quadtrees for geo points, rate limiters, autocomplete) rather than pure textbook problems. Frequent themes: Uber Eats cart pricing, geo heatmaps, surge, restaurant recommendation. AI is off by default: [Uber's guide](https://jobs.uber.com/en/uber-interview-guide/backend-engineering-interview-guide/) says tools such as ChatGPT and code completion are not allowed unless your recruiter says otherwise, and that some technical interviews provide an AI agent in the coding environment.
>
> **Reported Jun to Sep 2026**: the mid-level onsite is often four 45-minute rounds (two coding, system design, and a hiring manager who also asks a coding question), and every coding problem comes with three escalating follow-ups (return the assignment not the count, allow preemption, stream the input, replace the origin with a rider, make the points move, use road distance). Senior loops add a **Bar Raiser** round on architecture depth, technical influence and ownership. Intern and graduate OAs now arrive as **three HackerRank problems** (reports of 105 minutes in North America and 65 minutes in India) instead of the four-problem CodeSignal set, and candidates with strong OA scores still receive interview-capacity waitlist emails.

### Uber Algorithms

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Maximize Amount After Two Days of Conversions](https://leetcode.com/problems/maximize-amount-after-two-days-of-conversions) | Medium |
| 2 | [Bus Routes](https://leetcode.com/problems/bus-routes) | Hard |
| 3 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary) | Hard |
| 4 | [Number of Islands II](https://leetcode.com/problems/number-of-islands-ii) | Hard |
| 5 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium |
| 6 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium |
| 7 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix) | Medium |
| 8 | [Word Search](https://leetcode.com/problems/word-search) | Medium |
| 9 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 10 | [Evaluate Division](https://leetcode.com/problems/evaluate-division) | Medium |
| 11 | [Random Pick with Weight](https://leetcode.com/problems/random-pick-with-weight) | Medium |
| 12 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream) | Hard |
| 13 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium |
| 14 | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii) (Aug 2026 follow-ups: return each meeting's room, allow a meeting to move rooms mid-way, intervals arrive as a stream you cannot pre-sort) | Medium |
| 15 | [Longest Subarray With Absolute Diff <= Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit) | Medium |
| 16 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium |
| 17 | [Group Anagrams](https://leetcode.com/problems/group-anagrams) | Medium |
| 18 | [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst) (O(1)-space Morris-traversal follow-up at L5+) | Medium |
| 19 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard |
| 20 | [Design Search Autocomplete System](https://leetcode.com/problems/design-search-autocomplete-system) (as "Implement Store Autocomplete", Uber Eats framing) | Hard |
| 21 | [First Unique Number](https://leetcode.com/problems/first-unique-number) (phone screen, Jun 2026; Aug 2026 variant "earliest ID seen exactly once" with IDs up to about one million and a constant-time query follow-up: pop repeated IDs from the queue front, amortized) | Medium |
| 22 | [My Calendar I](https://leetcode.com/problems/my-calendar-i) (onsite DSA round, Jun 2026) | Medium |
| 23 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin) (Aug 2026 onsite; follow-ups: arbitrary rider location, tens of millions of moving points, road-network distance instead of straight-line; quickselect asked after the size-K heap) | Medium |
| 24 | [Construct Quad Tree](https://leetcode.com/problems/construct-quad-tree) (Dec 2026) | Medium |

### Uber Custom Problems (Machine Coding)

| No. | Problem | Difficulty | Category |
| --- | ------- | ---------- | -------- |
| 1 | Thread-Safe Token-Bucket Rate Limiter | Hard | Concurrency (Senior+) |
| 2 | Expiry Counter, counter whose entries expire over time (TTL-based driver sessions) | Medium | Design |
| 3 | Geo Heatmap builder, aggregate ride pings into a city heatmap | Medium-Hard | Geo / Aggregation |
| 4 | Driver-rider matching engine | Hard | Design |
| 5 | Surge pricing calculator (real-time supply/demand) | Hard | Design |
| 6 | Referral Revenue Tracker | Medium | Design |
| 7 | Simulate a Rank-Based Tournament | Medium | Frontend machine coding |
| 8 | Deep Equality of Two Records, write `deepEquals` for nested records | Medium | Recursion |
| 9 | Sort a String of Clothing Sizes, custom comparator ("XS < S < M") | Easy-Medium | Sorting (new grad) |
| 10 | Find Earliest Full Connectivity Timestamp | Medium | Union-Find |
| 11 | Cache Eviction + Seat Assignment (two-part) | Medium-Hard | Design |
| 12 | Adaptive bitrate selector | Medium | Streaming |
| 13 | Build a directory tree from file paths and return a file's full path; directory names repeat, full paths do not; follow-ups: very long paths (build from node names), then no recursion (maintain the stack yourself) | Medium | Trees (phone screen, Sep 2026) |
| 14 | Valid sequence of adjacent swaps that arranges a matrix into alternating-direction sorted rows; follow-up: reduce the number of operations; you write the tests under a tight limit | Medium-Hard | Simulation (senior phone screen, Sep 2026) |
| 15 | Repeated shortest-path queries in a grid constrained to strictly increasing values | Hard | Graph (senior onsite, Sep 2026) |
| 16 | Robot path with charging cells: minimize (charging cells used, max battery required, total moves) lexicographically; Dijkstra over (row, col, battery) states | Hard | Graph / Dijkstra (senior phone screen, Aug 2026) |
| 17 | Cheapest round trip: outbound prices A[i], return prices B[j] with j > i; follow-up: departure and return at least 3 days apart (suffix minimum, O(n)) | Medium | Arrays (hiring-manager round, Aug 2026) |
| 18 | Intern OA trio: min delivery cost between cities (abs charge difference, or cost 1 to a unique nearest city); last truck to leave a 1-D lane after velocity-swapping collisions; k-th employee reached when data broadcasts down an org tree in ascending child order | Medium | OA (Jul 2026) |
| 19 | Parking lot with spot compatibility rules: park(vehicle), unpark(license_plate), check_car(license_plate) | Medium | Design (Oct 2026) |
| 20 | Minimum of a strictly convex function you can only call: integer interval first, then a bounded 2D rectangle | Medium-Hard | Ternary / Binary Search (phone screen, Oct 2026) |
| 21 | Distinct travelers per three-city sequence from an unsorted trip log of (traveler, timestamp, destination) | Medium | Hashing / Sorting (ML onsite, Dec 2026) |

### Uber System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design a Ride-Hailing System | Distributed concurrency, real-time updates, consistency |
| 2 | Design Real-Time Surge Pricing Engine | Millions of GPS pings/sec, supply vs demand, 30-second multiplier |
| 3 | Design Location Tracking System | Millions of location updates/sec for drivers and riders |
| 4 | Design Notification System at Scale | Push notifications, SMS, emails for ride updates |
| 5 | Design ETA Prediction Service | ML-based arrival time estimation; still asked as an ML design round in Dec 2026 |
| 6 | Design a simplified global food-delivery marketplace | Merchant registration + restaurant management; Uber Eats cart pricing |
| 7 | Design a backend for a daily puzzle platform | Reported 2026 prompt |
| 8 | Model-drift monitoring for pricing; real-time analytics dashboard for city ops | ML / analytics |
| 9 | Nearby-driver proximity service: uniform grid vs QuadTree vs Geohash/S2, boundary handling, write pressure from 4-second location updates, debouncing jittery results | Aug 2026 onsite |
| 10 | Design a chat application similar to ChatGPT: start a new chat, continue past conversations | HLD round, SDE II backend, Jun 2026 |
| 11 | Storage for large structured datasets: caching, queues, failure handling, load balancing | Senior onsite, Sep 2026 |

---

## ByteDance / TikTok

> **2025-2026 Trends**: Among the most technically demanding interviews. Baseline is Medium, Hard is frequent. 2-3 problems per round (vs 1-2 at Google/Meta) -- speed matters. Interviewers write their own problems and progressively mutate them mid-round. Compile-ready, bug-free code expected (not pseudocode). Acceptance rate estimated at 1-2%. Max 2 applications allowed.
>
> **New in 2026**: the OA was overhauled, switched from HackerRank to **CodeSignal**, multiple-choice questions removed entirely, now **4 pure coding problems in 70-90 min** (down from ~120 in 2025), with strict proctoring (camera on, screen share, no leaving the window). **AI tools are explicitly banned** in coding assessments and technical interviews, violations mean immediate disqualification. Questions are increasingly scenario-wrapped (file systems, server infrastructure, data pipelines) instead of abstract puzzles, with live coding blended into system-design thinking. New OA emphasis on combinatorics. The hiring-manager round can include an LC-Hard DP under a strict clock, one candidate reported "two LeetCode hard DP questions in one hour." Fresh-grad rounds still include CS trivia (OS, networking, DB).
>
> August to September 2026 reports show infrastructure fundamentals mixed into technical rounds: REST versus WebSocket versus server-sent events for an agent runtime that streams progress, Kafka retained-log versus work-queue delivery semantics, virtual memory beyond physical RAM, and whether a MySQL to MongoDB migration is justified. One TikTok technical screen in July 2026 was announced as AI-assisted in the candidate's own IDE, the only exception to the ban reported so far.

### ByteDance Algorithms

| No. | Question | Difficulty |
| --- | -------- | ---------- |
| 1 | [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks) | Easy |
| 2 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures) | Medium |
| 3 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists) | Hard |
| 4 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium |
| 5 | [Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii) | Medium |
| 6 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum) | Hard |
| 7 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium |
| 8 | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum) | Hard |
| 9 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard |
| 10 | [3Sum](https://leetcode.com/problems/3sum) | Medium |
| 11 | [Longest Valid Parentheses](https://leetcode.com/problems/longest-valid-parentheses) | Hard |
| 12 | [N-Queens](https://leetcode.com/problems/n-queens) | Hard |
| 13 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard |
| 14 | [Coin Change](https://leetcode.com/problems/coin-change) | Medium |
| 15 | [Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching) | Hard |
| 16 | [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix) | Hard |
| 17 | [Minimum Difference in Sums After Removal of Elements](https://leetcode.com/problems/minimum-difference-in-sums-after-removal-of-elements) | Hard |
| 18 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array) | Medium |
| 19 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array) | Medium |
| 20 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium |
| 21 | [Gas Station](https://leetcode.com/problems/gas-station) | Medium |
| 22 | [The kth Factor of n](https://leetcode.com/problems/the-kth-factor-of-n) | Medium |
| 23 | [Zero Array Transformation I](https://leetcode.com/problems/zero-array-transformation-i) | Medium |
| 24 | [Maximum Area Rectangle With Point Constraints I](https://leetcode.com/problems/maximum-area-rectangle-with-point-constraints-i) | Medium |
| 25 | [Maximize Amount After Two Days of Conversions](https://leetcode.com/problems/maximize-amount-after-two-days-of-conversions) | Medium |
| 26 | [Count Unhappy Friends](https://leetcode.com/problems/count-unhappy-friends) | Medium |
| 27 | [Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum) | Medium |
| 28 | [Number of Islands II](https://leetcode.com/problems/number-of-islands-ii) | Hard |
| 29 | [K Inverse Pairs Array](https://leetcode.com/problems/k-inverse-pairs-array) | Hard |
| 30 | [Sliding Window Median](https://leetcode.com/problems/sliding-window-median) | Hard |
| 31 | [Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii) | Medium |
| 32 | [The Maze](https://leetcode.com/problems/the-maze) | Medium |
| 33 | [Decode Ways II](https://leetcode.com/problems/decode-ways-ii) | Hard |
| 34 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix) | Medium |
| 35 | [Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters) | Medium |
| 36 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium |
| 37 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays) | Hard |
| 38 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters) | Medium |
| 39 | [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree) | Easy |
| 40 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary) | Hard |
| 41 | [Design Tic-Tac-Toe](https://leetcode.com/problems/design-tic-tac-toe) | Medium |

### ByteDance Custom Problems

| No. | Problem | Category | Description |
| --- | ------- | -------- | ----------- |
| 1 | GPU Resource Management | Design / Scheduling | Job queue + scheduler + resource monitor with fairness and bin-packing |
| 2 | Server Investment | Optimization | New 2026 OA problem |
| 3 | Round Robin Load Balancer | Simulation | New 2026 OA problem |
| 4 | Map Async Limit | Frontend / Async | Implement async map with a concurrency limit |
| 5 | Middleware composition | Frontend | Koa/Express-style `compose()` implementation |
| 6 | Implement `bind` with `new` support | Frontend | `Function.prototype.bind` polyfill handling constructor calls |
| 7 | Video chunk scheduler | Design | Streaming domain |
| 8 | Hashtag trend detector | Streaming | Sliding window on streams |
| 9 | Comment tree flattening | Trees | Social domain |
| 10 | Content moderation priority queue | Heap | Moderation domain |
| 11 | Video deduplication via hashing | Hashing | Content dedup |
| 12 | Live viewer count at billion scale | Distributed | Counting at scale |
| 13 | Removable timestamp-ordered task scheduler | Heap / Design | Insert, remove, and bounded pop by timestamp with deterministic tie-breaking (Aug 2026) |
| 14 | Lexicographically smallest course order | Graph | Topological sort over prerequisite pairs, break ties with a min-heap (Sep 2026) |

### ByteDance System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design TikTok "For You" Page | Two-phase recommendation: candidate generation + ranking |
| 2 | Design Real-Time Live Streaming System | Billion-scale concurrent users |
| 3 | Design Content Moderation Pipeline | ML-based automated moderation at scale |
| 4 | Design Social Graph Service | Following/follower relationships, efficient traversal |
| 5 | Design Ad Serving Platform | Real-time bidding and targeting |
| 6 | Design near-real-time top-ten songs by country | Windowed ranking over high-volume listen events (Aug 2026) |
| 7 | Design an asynchronous video moderation pipeline | ML risk scores feeding a rules engine, async review queue (Sep 2026) |
| 8 | Prevent a cache stampede on a hot key | Request coalescing, locks, early refresh, jittered TTLs (Aug 2026) |
| 9 | Design a payment system, time-boxed HLD | Checkout, charge, confirmation; idempotency and failure handling (Sep 2026) |
| 10 | Design a monitoring dashboard with explicit latency goals | Metrics pipeline, visibility, latency budgets (Sep 2026) |

---

## Airbnb

> **2025-2026 Trends**: **No pseudocode, code must actually run and pass test cases** in the 45-60 min CoderPad screen (or HackerRank/CodeSignal OA). This remains Airbnb's most distinctive coding-round rule. **Hardest difficulty skew among peers**: ~33% of reported problems are Hard, with heavy DP and simulation emphasis. Problems arrive dressed as product features, interval merging framed as overlapping reservation windows, tree path sums with depth constraints. **Core values and cross-functional rounds are true gates**, not chats: dedicated rounds on Belonging / "Be a Host", then hiring-committee review. **Senior loops swap a coding round for a code review round**: at G9 and above the second coding interview was replaced by a dedicated code review, so the onsite is coding, code review, system design, technical deep dive, behavioral. You are graded on catching subtle correctness and security defects and on the feedback you give, not on style nits. No evidence Airbnb permits AI tools in interviews. July to September 2026 reports show the OA and some coding rounds in CodeSignal Industry Coding Framework shape: one scenario grown over four levels (time-aware banking with scheduled payments and account merges, capacity-aware file store with users, quotas and compression, task manager with priorities and expiring assignments, object store with TTL, workspace credit ledger with delayed cashback).

### Airbnb Algorithms

| No. | Question | Difficulty | Category |
| --- | -------- | ---------- | -------- |
| 1 | [Text Justification](https://leetcode.com/problems/text-justification) | Hard | String Simulation |
| 2 | [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling) | Hard | DP + Binary Search |
| 3 | [Palindrome Pairs](https://leetcode.com/problems/palindrome-pairs) | Hard | Trie / Hash + String |
| 4 | [Flatten 2D Vector](https://leetcode.com/problems/flatten-2d-vector) | Medium | Iterator Design |
| 5 | [Combination Sum](https://leetcode.com/problems/combination-sum) | Medium | Backtracking |
| 6 | [Smallest Common Region](https://leetcode.com/problems/smallest-common-region) | Medium | Hash / LCA |
| 7 | [Maximum Candies You Can Get from Boxes](https://leetcode.com/problems/maximum-candies-you-can-get-from-boxes) | Hard | BFS |
| 8 | [Pour Water](https://leetcode.com/problems/pour-water) | Medium | Simulation (Airbnb signature) |
| 9 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary) | Hard | Topological Sort |
| 10 | [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops) | Medium | BFS / Bellman-Ford |
| 11 | [Sliding Puzzle](https://leetcode.com/problems/sliding-puzzle) | Hard | BFS State Search |
| 12 | [Design Excel Sum Formula](https://leetcode.com/problems/design-excel-sum-formula) | Hard | Design / Topological |
| 13 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard | Two Pointers |
| 14 | [IP to CIDR](https://leetcode.com/problems/ip-to-cidr) | Medium | Bit Manipulation |
| 15 | [Employee Free Time](https://leetcode.com/problems/employee-free-time) | Hard | Intervals / Heap |
| 16 | [Simple Bank System](https://leetcode.com/problems/simple-bank-system) | Medium | Design / Simulation |
| 17 | [Word Search II](https://leetcode.com/problems/word-search-ii) | Hard | Trie + Backtracking |
| 18 | [Mini Parser](https://leetcode.com/problems/mini-parser) | Medium | Stack Parsing |
| 19 | [Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching) | Hard | DP |
| 20 | [Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator) | Medium | Iterator Design (variant: repeatable lookahead plus a once-per-item remove) |
| 21 | Time-aware in-memory banking system, four levels | Hard | Design / OA (transfers, top spenders, scheduled payments, account merges) |
| 22 | Capacity-aware in-memory file store | Medium-Hard | Design / OA (file operations, search, users, ownership, compression) |
| 23 | In-memory task management system | Medium-Hard | Design / OA (priorities, name search, user quotas, expiring assignments) |
| 24 | In-memory object manager with TTL | Medium | Design / OA |
| 25 | Timestamped workspace credit ledger | Hard | Design / Simulation (deposits, transfers, delayed cashback, rankings, merges) |
| 26 | Redact document phrases via a supplied mapping | Medium | String Replacement |
| 27 | Allocate an order from the oldest inventory batches | Medium | Greedy / FIFO (no input mutation, reference-ID tie-break) |
| 28 | Render wrapped paragraphs inside one text box | Medium | String Simulation (Text Justification family) |
| 29 | Format text into a fixed number of lines, then lay it out in columns of a set width | Medium | String Simulation (phone screen, Oct 2026) |
| 30 | Iterator that reads continuously across a list of sound tracks, moving on when one runs out | Medium | Iterator / Design (phone screen, Oct 2026) |

**Custom problems**: Boxes and Candies (custom optimization, paired with Alien Dictionary in a phone round); reservation-window merging (Merge Intervals reskinned as overlapping guest bookings); binary tree path sums with a depth constraint.

### Airbnb System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design a booking/reservation system | Time-based availability modeling, strict payment correctness, consistency boundaries, caching-vs-freshness |
| 2 | Design geo-aware search + ranking for listings at scale | Search / ranking |
| 3 | Design a notification service | Fan-out, delivery |
| 4 | Design a recommendation engine | ML / ranking |
| 5 | Design a payment processing flow | Consistency, idempotency |
| 6 | Design a reliable scheduler for one-time payment jobs | Durable claiming, retries, cancellation races (Aug 2026) |

---

## DoorDash

> **2025-2026 Trends**: DoorDash **publicly announced it is rebuilding its engineering interviews around AI**. The new format is a **60-min AI-assisted working session on your own machine/IDE**: Cursor, Claude Code, or Codex free tiers suffice, and all agent features are allowed. You're evaluated on pragmatic tradeoffs, turning ambiguity into a plan, minimal-repro validation, and narrating your reasoning. **The AI policy is transitional**: traditional algorithm rounds still ban AI use, while the new working-session round mandates it. 2026 loop: **CodeCraft** round (build a small business module from requirements, then extend as requirements are added), a dedicated **Debugging** round (find subtle bugs in an unfamiliar codebase, uninitialized maps, null pointers), System Design (60-75 min, logistics-centric), and Behavioral. Hiring has been decentralized since ~2025, so round mix varies by team.
>
> July to September 2026 reports: the CodeCraft exercise now doubles as the technical screen for some candidates, the onsite AI round is labeled "AI Code Craft" and in at least one loop ran inside a HackerRank-style environment rather than the candidate's own IDE, the debugging round is consistently a round-robin router bug followed by implementing consistent hashing, and behavioral rounds ask how you use AI tools day to day and how you choose a model for a task.

### DoorDash Algorithms

| No. | Question | Difficulty | Category |
| --- | -------- | ---------- | -------- |
| 1 | [Walls and Gates](https://leetcode.com/problems/walls-and-gates) | Medium | Multi-source BFS (DashMart framing) |
| 2 | [Shortest Distance from All Buildings](https://leetcode.com/problems/shortest-distance-from-all-buildings) | Hard | Multi-source BFS |
| 3 | [01 Matrix](https://leetcode.com/problems/01-matrix) | Medium | Multi-source BFS |
| 4 | [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling) | Hard | DP + Binary Search |
| 5 | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum) | Hard | Tree DP |
| 6 | [Basic Calculator](https://leetcode.com/problems/basic-calculator) | Hard | Stack Parsing |
| 7 | [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix) | Hard | DFS + Memo |
| 8 | [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas) | Medium | Binary Search on Answer |
| 9 | [Search Suggestions System](https://leetcode.com/problems/search-suggestions-system) | Medium | Trie / Sorting (store search) |
| 10 | [Find K Closest Elements](https://leetcode.com/problems/find-k-closest-elements) | Medium | Binary Search + Two Pointers |
| 11 | [Ways to Make a Fair Array](https://leetcode.com/problems/ways-to-make-a-fair-array) | Medium | Prefix Sums |
| 12 | [Check if One String Swap Can Make Strings Equal](https://leetcode.com/problems/check-if-one-string-swap-can-make-strings-equal) | Easy | String (phone-screen warmup) |
| 13 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram) | Hard | Monotonic Stack |
| 14 | [Making A Large Island](https://leetcode.com/problems/making-a-large-island) | Hard | Union-Find / DFS |
| 15 | [Design HashMap](https://leetcode.com/problems/design-hashmap) | Easy | Design |
| 16 | [Jump Game](https://leetcode.com/problems/jump-game) | Medium | Greedy / DP |
| 17 | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix) | Easy | String |
| 18 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1) | Medium | Design (constant-time random courier selection) |

### DoorDash AI-Assisted and Custom Rounds

| No. | Problem | Round | Description |
| --- | ------- | ----- | ----------- |
| 1 | Nearest DashMart | Coding | City grid with open/blocked roads and DashMarts; compute distance to the closest DashMart (multi-source BFS) |
| 2 | Dasher pay module with rule stacking | CodeCraft | Implement payment logic layering base pay, boosts, and tips per changing requirements |
| 3 | Support-ticket workflow automation engine | AI Working Session | Build an engine automating the self-help menu for tickets like "my order arrived late" |
| 4 | Unfamiliar multi-file codebase with planted bugs | Debugging | Fix bugs + discuss testing and production readiness |
| 5 | Aggregator service over user, payment and address services | CodeCraft (technical screen) | Extend a provided template so one call fans out to three services and runs end to end (Aug 2026) |
| 6 | Late-order refund DAG workflow engine as separate services | AI Working Session | Build a workflow engine for order-timeout refunds with real API calls between services; follow-ups add partial refunds and fix slow execution (Jul to Sep 2026) |
| 7 | Round-robin order router, then consistent hashing | Debugging | Fix a broken round-robin selector, write invariants and deterministic tests, then implement consistent hashing (Jul to Sep 2026) |
| 8 | Random worker allocator, last-element case | Debugging | Array-backed random pick with swap-remove; the planted bug is the removed element being last (Sep 2026) |
| 9 | Dasher daily pay with double rate in peak windows | Coding | Interval merging with weighted rates from order events; follow-up on upstream API failures (backoff with jitter, circuit breaker) (Jun to Sep 2026) |
| 10 | Bootstrap API | CodeCraft | One endpoint combines several internal services; decide which dependencies are critical, and degrade gracefully when the others fail (Oct to Dec 2026) |
| 11 | Warehouse order prioritization API | CodeCraft (technical screen) | For a warehouse, return the two orders to collect first by earliest ETA, calling external services for the data (Nov 2026) |
| 12 | Card grid from an API | CodeCraft (frontend screen) | Call a mock API and match a supplied mockup, with loading and error states (Nov 2026) |
| 13 | Live Dasher tracking over server-sent events | AI Code Craft | Build a frontend feature on a starter Node backend with a coding agent; graded on prompts, model choice, tests and how you would split the pull requests (Oct and Nov 2026) |
| 14 | Real-time prediction system | AI Code Craft (ML) | Design and build a small system that has to run on your own machine by the end (Nov 2026) |
| 15 | Restaurant order system | Debugging | Eight unit tests, about six failing; the prompt describes the symptoms (Dec 2026) |

### DoorDash System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design Dasher dispatch/matching | Geo-hashing, sharding |
| 2 | Design real-time Dasher location tracking; ETA estimation | Streaming, ML |
| 3 | Design DoorDash end-to-end (order -> matching -> dispatch -> ETA) | Full system |
| 4 | Design an order status notification system; item review & rating system | Fan-out, storage |
| 5 | Ingest donations and serve rolling 3-day totals | Streaming aggregation |
| 6 | Payment consistency | Idempotency keys, reconciliation/audit trails, webhook handling, async decoupling to prevent double charges |
| 7 | Design a donation service with reliable payment and payout tracking | Ten charities, a three-day drive, an outside payment processor, retries without double charges (Sep to Dec 2026) |
| 8 | Make a courier pay workflow resilient to downstream failures | Retries, backoff with jitter, circuit breaker, dead-letter queue (Aug 2026) |
| 9 | Design an alert notification service for downstream consumers | Producer events delivered independently to each matching consumer (Aug 2026) |
| 10 | Design food reviews with votes and reviewer rewards | Race-safe single upvote per user, reward issuance, review and vote separation (Jul to Sep 2026, most repeated prompt) |
| 11 | Design a job scheduler | One-off and recurring jobs, worker pool, missed runs (onsite, Nov 2026) |
| 12 | Design Instagram | Feed fan-out when a celebrity account posts (Nov 2026) |
| 13 | Design a customer-facing ordering chatbot | Building a cart from conversation, guardrails, evaluation after training (ML design, Nov 2026) |

---

## Anduril

> **2025-2026 Trends**: Ambiguity is the test. The 60-min HackerRank technical phone screen opens with a deliberately vague prompt, and one candidate reports the interviewer admitting it was confusing on purpose. You solve a simplified version, then constraints shift under you: uneven array sizes, empty slots, inputs that make the problem unsolvable. Each phase builds on your previous code, so refactoring is graded. Loop: recruiter screen (30 min) -> technical phone screen (60 min, HackerRank) -> onsite of four 60-min rounds (2 coding, 1 object-oriented design, 1 behavioral with a senior leader). Typically 3-4 weeks end to end, though new-grad pipelines have run months. C++ and Rust are the primary languages, Python secondary; C++ is expected for embedded and robotics roles. **AI use in interviews is strictly prohibited.** The standard follow-up is a constraint flip: "what if this is called 10 million times per second", or "what if memory is severely limited". Many roles require US citizenship and the ability to obtain Secret or Top Secret clearance, which Anduril sponsors. The behavioral round is a line-by-line resume review (return offers, performance ratings, manager feedback) plus a mission-alignment probe, and "tell me about a moral or ethical dilemma you faced at work" is reported repeatedly. July 2026 reports add two variants: some pipelines send the HackerRank as an asynchronous take-home instead of a live 60-min screen (one candidate heard nothing back after submitting), and at least one final onsite included presenting a past project to the team. July and August 2026 coding prompts leaned on memory-management themes: heap-graph reachability, a suffix search index, and expression evaluation.

### Anduril Custom Problems

| No. | Problem | Round | Description |
| --- | ------- | ----- | ----------- |
| 1 | Football team photo arrangement | Phone screen (HackerRank) | Two teams, shorter players in front, taller behind; constraints added live: unequal team sizes, empty spaces, arrangements that cannot exist |
| 2 | Which group goes in front | Phone screen | Two arrays representing groups; decide ordering from element values, then handle differing sizes and validity |
| 3 | Shortest distance between two points | Onsite coding | Starts in 2D, extends to 3D, then adds obstacles and becomes a pathfinding problem |
| 4 | Doubly linked list from scratch | Onsite coding | insert, delete, search; graded on refactoring and edge cases, not speed |
| 5 | Minimum time steps across a building | Coding | Rectangular grid, northwest corner to southeast corner (BFS) |
| 6 | Dijkstra shortest path from a known source | Coding | Weighted graph, written out rather than called from a library |
| 7 | Robot task management with priority tracking | Coding | Heap-backed scheduling over a stream of tasks |
| 8 | Graph cycle detection | Coding (mission software) | Dependency or route graph |
| 9 | Radar tower model for a moving ship | Object-oriented design | Class modeling, coverage and state updates |
| 10 | Drone field management | System design | Signal transmission, instruction issuing, degradation when a node drops |
| 11 | Heap-graph reachability | Coding | Given stack roots and heap objects with references, return the objects unreachable from the stack; handle cycles and dangling addresses (Jul 2026) |
| 12 | Dynamic exact-suffix search index | Coding | Reversed trie supporting interleaved add and lookup operations (Aug 2026) |
| 13 | Variadic addition or subtraction expression evaluator | Coding | Nested add and sub calls of any arity; subtraction is left-associative (Aug 2026) |
| 14 | Hash map collisions and operation complexity | Fundamentals | Separate chaining versus open addressing, expected versus worst case (Aug 2026) |
| 15 | Diagnose a memory leak in a JavaScript web app | Fundamentals (frontend) | Compare heap snapshots in browser devtools, find retained detached nodes (Aug 2026) |

### Anduril LeetCode Practice (Mapped to Reported Topics)

| No. | Question | Difficulty | Category |
| --- | -------- | ---------- | -------- |
| 1 | [Maximum Number of Visible Points](https://leetcode.com/problems/maximum-number-of-visible-points) | Hard | Geometry / Sliding Window |
| 2 | [Network Delay Time](https://leetcode.com/problems/network-delay-time) | Medium | Dijkstra |
| 3 | [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix) | Medium | BFS on grid |
| 4 | [Course Schedule](https://leetcode.com/problems/course-schedule) | Medium | Graph / Cycle Detection |
| 5 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin) | Medium | Heap / Geometry |
| 6 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream) | Hard | Heap / Streaming |
| 7 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring) | Medium | Strings |
| 8 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree) | Medium | Trie (reverse strings for the suffix index) |
| 9 | [Basic Calculator](https://leetcode.com/problems/basic-calculator) | Hard | Expression evaluation |

### Anduril System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Multi-sensor fusion pipeline | Latency budgets, out-of-order sensor readings, fixed memory |
| 2 | Command-and-control layer coordinating a fleet of vehicles | Failure modes, bandwidth limits, graceful degradation |
| 3 | Design TinyURL | Classic, still in rotation |
| 4 | Design Tetris | State modeling under a real-time loop |

---

## Figma

> **2025-2026 Trends**: Every problem is reskinned as a Figma feature. Coding rounds are LeetCode-medium in shape but dressed as layers, canvases, selection state, or undo/redo, and candidates report the phone screen sometimes arrives as a TypeScript class design rather than an algorithm. Loop: recruiter (30 min) -> hiring manager (45 min) -> technical phone screen (60 min, CoderPad) -> onsite of roughly four hours: coding, **two system design rounds conducted inside Figma itself**, behavioral, and a project deep dive. Staff candidates add an executive screen. Some pipelines insert a 3-5 hour take-home with a written code-review component. 3-4 weeks end to end. Interviews are language-agnostic, with TypeScript preferred for frontend roles and Python or Rust also accepted. One of the two design rounds is a **Figma Components round**: you get the public components guide in advance and design features on top of it. The frontend deep dive is unusually deep on browser internals, and collaborative-editing theory (CRDT versus operational transform) is a recurring gate. No AI policy has been published.

### Figma Coding Problems

| No. | Problem | Difficulty | Category |
| --- | ------- | ---------- | -------- |
| 1 | Implement a Figma doc with layers, properties, class definitions and update methods | Medium | OOP Design (signature problem) |
| 2 | Design a document layer supporting applying edits plus undo/redo | Medium-Hard | State Machine / Design |
| 3 | Print objects on a 2D canvas in sequential order, left to right then top to bottom | Medium | Sorting / Geometry |
| 4 | Data structure tied to a practical editor operation: range tree for selection, interval map for formatting, trie for autocomplete | Medium-Hard | Design |
| 5 | Parse or transform a structured stream: command log, event sequence, expression tree | Medium | Parsing |
| 6 | [Check if One String Swap Can Make Strings Equal](https://leetcode.com/problems/check-if-one-string-swap-can-make-strings-equal) | Easy | Strings (warmup) |
| 7 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle) | Easy | Linked List |
| 8 | [Two City Scheduling](https://leetcode.com/problems/two-city-scheduling) | Medium | Greedy |
| 9 | Convert leveled rich-text tokens into nested lists | Medium | Parsing / Stack (ordered tokens with depth levels become a nested-list structure) |
| 10 | Validate a balanced INDENT and DEDENT token stream at every prefix | Easy-Medium | Stack ([Valid Parentheses](https://leetcode.com/problems/valid-parentheses) family) |

### Figma LeetCode Practice (Mapped to Reported Topics)

| No. | Question | Difficulty | Category |
| --- | -------- | ---------- | -------- |
| 1 | [Design a Text Editor](https://leetcode.com/problems/design-a-text-editor) | Hard | Cursor / undo-redo family |
| 2 | [Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator) | Medium | Nested layer trees |
| 3 | [Range Module](https://leetcode.com/problems/range-module) | Hard | Interval map for formatting |
| 4 | [My Calendar III](https://leetcode.com/problems/my-calendar-iii) | Hard | Overlapping ranges |
| 5 | [The Skyline Problem](https://leetcode.com/problems/the-skyline-problem) | Hard | 2D geometry sweep |

### Figma System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Design the backend for live cursors | Presence protocol, WebSocket fan-out, scaling connections |
| 2 | Design conflict resolution for simultaneous text edits | CRDT versus OT; RGA for text, LSEQ for lists |
| 3 | Figma Components round: design a feature on top of the components model | Guide supplied in advance; component instances, overrides, inheritance |
| 4 | Design a poll feature inside a Figma file | Concurrent users, storage, scaling |
| 5 | Document sharding, offline sync, delta encoding | Persistence for large documents |
| 6 | Design permission-aware retrieval for design files | Short text queries, structured filters, permission checks at query time (Jul 2026) |
| 7 | Design trending collaborative files | Rank from billions of daily events, windowed counts with decay (Jul 2026) |
| 8 | Design comments for a collaborative whiteboard | Durable comments anchored to objects on a real-time canvas (Jul 2026) |

### Figma Frontend Deep Dive (Frontend Roles)

| No. | Topic | Why it comes up |
| --- | ----- | --------------- |
| 1 | Browser rendering pipeline: layout, paint, composite, reflow triggers | Canvas performance |
| 2 | Canvas versus DOM versus WebGL tradeoffs | Figma renders on WebGL |
| 3 | Bundle splitting and code-loading strategy | Editor startup time |
| 4 | Memory profiling and leak detection | Long-lived editor sessions |
| 5 | IME composition, pointer events, gesture recognition | You cannot treat every keystroke as a finished character |

---

## Ramp

> **2025-2026 Trends**: The application itself is a filter. Ramp gates applicants behind a **capture-the-flag puzzle**: decode a base64 string, inspect DOM elements for a hidden URL, chain API calls, parse a file tree, and only then do you reach the real application link. It tests resourcefulness, not algorithms. Loop: CTF gate -> recruiter (25-30 min) -> CodeSignal OA (90 min, **four progressive levels** on one theme) -> optional recorded async behavioral (15-20 min) -> technical phone screen (60 min live coding) -> virtual onsite of roughly four hours: practical coding, a product-focused coding round, system design, and a values conversation with the hiring manager. Some pipelines substitute an automated take-home with a 3-day deadline. Almost nothing is LeetCode-shaped: expect to implement a small system quickly with clean OOP, then defend it against concurrency and edge-case follow-ups. Ramp is among the most aggressive engineering hirers of 2026, and the loop leans on implementation speed and API manipulation rather than memorized patterns. Some 2026 loops add an AI-assisted round: implement a feature in an unfamiliar repository with an AI coding assistant, then defend the change (reported January and May 2026). A September 29, 2026 CodeSignal report describes the four-level OA built around a prefix tree rather than the banking scenario; the July 2026 techinterview.org guide describes level 3 adding TTL expiry and level 4 adding backups, rollback, or account merging.

### Ramp Coding Problems

| No. | Problem | Difficulty | Category |
| --- | ------- | ---------- | -------- |
| 1 | Banking System API, four progressive levels | Hard | CodeSignal OA signature: accounts, transfers, then time-window queries, then history |
| 2 | In-memory file system with mkdir and ls | Hard | Design |
| 3 | API rate limiter with a sliding-window request tracker | Medium | Design / Sliding Window |
| 4 | Hotel reservation system | Medium-Hard | Design (phone screen) |
| 5 | Web crawler, then concurrency follow-ups | Medium-Hard | Concurrency |
| 6 | Storage system with OOP design | Medium | Design (take-home) |
| 7 | Prefix tree grown over four progressive levels | Medium-Hard | CodeSignal OA (reported Sep 29, 2026) |
| 8 | Spreadsheet cells with dependencies and string concatenation | Medium | Design (recalculation order, cycle handling) |
| 9 | Resilient chain of clue-driven HTTP requests | Hard | API manipulation (follow clues in responses, retries) |
| 10 | Find a user's airport at a given time from flight records | Medium | Intervals / Sorting |
| 11 | Single-screen tic-tac-toe with state management | Medium | Frontend (React) |
| 12 | Wordle-style game in React | Medium | Frontend (React) |

### Ramp LeetCode Practice (Mapped to Reported Topics)

| No. | Question | Difficulty | Category |
| --- | -------- | ---------- | -------- |
| 1 | [Simple Bank System](https://leetcode.com/problems/simple-bank-system) | Medium | Design |
| 2 | [Design In-Memory File System](https://leetcode.com/problems/design-in-memory-file-system) | Hard | Design (premium) |
| 3 | [Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter) | Easy | Design (premium) |
| 4 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium | Sliding Window (premium) |
| 5 | [Web Crawler Multithreaded](https://leetcode.com/problems/web-crawler-multithreaded) | Medium | Concurrency (premium) |
| 6 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium | Design |
| 7 | [Number of Flowers in Full Bloom](https://leetcode.com/problems/number-of-flowers-in-full-bloom) | Hard | Intervals / reservations |
| 8 | [Design Excel Sum Formula](https://leetcode.com/problems/design-excel-sum-formula) | Hard | Spreadsheet dependencies (premium) |
| 9 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree) | Medium | OA prefix tree, level 1 |

### Ramp System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Corporate card transaction pipeline | Authorization, settlement, ledger correctness |
| 2 | Payment processing system | Idempotency, reconciliation, double-charge prevention |
| 3 | Notification service | Fan-out, delivery guarantees |

---

## Rippling

> **2025-2026 Trends**: Rippling grades the same loop two ways. AI use is optional in every round, you may bring any IDE and any tool, and the rubric changes with your choice: AI-assisted work is judged against AI-assisted expectations (more scope, tests, and a defense of the output), unaided work against the traditional bar. Decide before the loop which mode shows you better and practice that mode. Loop: recruiter (30 min) -> technical phone screen (60 min, CodePair or your own IDE with screen share; one base problem plus two follow-ups in about 45 min) -> hiring manager screen (60 min, some teams ask for a slide walkthrough of a past project) -> virtual onsite: a **90-minute build-then-retrospect round** (about 45 min implementing a component or small service against requirements, then an honest self-critique of your own code), a 60-min LeetCode-style round of progressive difficulty, system design (60 min) and a values conversation. Four to six weeks typical, two weeks achievable. Almost every coding prompt is a multi-part, stateful class modeled on Rippling's own domains (payroll, expenses, delivery billing), and reports dated June to September 2026 add rate histories, deferred rounding and rules-as-data on top of the older variants. Candidates who treat the AI as the solver rather than a tool are rejected even when the code runs.
>
> **October-November 2026**: the onsite coding round is now most often an employee app where a salary change must take effect on a future date, and several candidates say the discussion of when the change applies used up their time.

### Rippling Coding Problems

| No. | Problem | Difficulty | Category |
| --- | ------- | ---------- | -------- |
| 1 | Delivery cost tracking system, three parts: record deliveries and costs, then payments and unpaid balance, then interval queries | Medium | Design / Intervals (phone screen signature) |
| 2 | Bill deliveries with historical rates and deferred rounding: rates change over time, duplicate protection, exact accumulation | Hard | Design / Numeric (Sep 2026 report) |
| 3 | Expense rules engine: evaluate corporate-card expenses against nested boolean rules supplied as data, then extend to trip-level rules | Hard | Design / Predicate Composition (Sep 2026 report) |
| 4 | Camel Cards: compare two five-card numeric hands, then find the best and worst completion of a partial hand | Medium | OOP / Sorting (AI-assisted phone screen) |
| 5 | Configurable in-memory logger with keyword search, paired with card ranking; the Nov 2026 version uses pluggable handlers | Medium | Design (AI-allowed round, Apr 2026) |
| 6 | Peak concurrent drivers in a 24-hour window from overlapping delivery intervals, with tie-breaking | Medium | Sweep Line / Intervals |
| 7 | Driver payroll system: time-series aggregation over shifts, complexity analysis | Medium | Design / Aggregation |
| 8 | Article vote tracker: per-user upvote, downvote and no-vote, detect flips, report the last three flips | Medium | Design / Hash Map |
| 9 | Prioritized task scheduler with parent dependencies | Hard | Graph / Topological Sort |
| 10 | Employee org tree level calculation, then an optimized tree under a height constraint | Hard | Trees (OA) |
| 11 | Flatten a nested array with a custom ordering, top-level elements first | Medium | Recursion (frontend screen, Apr 2026) |
| 12 | Song play analytics: unique users by play count, recent unique songs per user | Medium | Hash Map / Design |
| 13 | Future-dated salary changes in an HR app: schedule the change, show it in the history, merge same-day updates field by field | Medium-Hard | Full-stack / AI-optional (onsite, Oct and Nov 2026) |
| 14 | Task manager: filter, sort and deduplicate task records, then schedule them | Medium | Design (phone screen, Nov 2026) |

### Rippling LeetCode Practice (Mapped to Reported Topics)

| No. | Question | Difficulty | Category |
| --- | -------- | ---------- | -------- |
| 1 | [Simple Bank System](https://leetcode.com/problems/simple-bank-system) | Medium | Design / delivery cost tracker |
| 2 | [Number of Flowers in Full Bloom](https://leetcode.com/problems/number-of-flowers-in-full-bloom) | Hard | Intervals / concurrent drivers |
| 3 | [Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii) | Medium | Intervals (premium) |
| 4 | [Parsing A Boolean Expression](https://leetcode.com/problems/parsing-a-boolean-expression) | Hard | Rules engine |
| 5 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium | Task scheduler with dependencies |
| 6 | [Time Needed to Inform All Employees](https://leetcode.com/problems/time-needed-to-inform-all-employees) | Medium | Org tree |
| 7 | [Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator) | Medium | Nested arrays |
| 8 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays) | Hard | Reported in the SDE I OA |
| 9 | [Design A Leaderboard](https://leetcode.com/problems/design-a-leaderboard) | Medium | Vote tracker (premium) |
| 10 | [Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter) | Easy | Logger (premium) |

### Rippling System Design

| No. | Question | Key Focus |
| --- | -------- | --------- |
| 1 | Personalized news aggregator (Google News style) with polling and relational storage at 5M writes per day | Feed generation, write path, storage choice |
| 2 | Hotel reservation system like Expedia: search, reserve, availability | Inventory consistency, double booking |
| 3 | Stack Overflow questions and answers: data models and APIs | API design, pagination, voting |
| 4 | Employee access management system | RBAC, audit trail (low-level design) |
| 5 | File-sharing system | Permissions, versioning |
| 6 | Shopping recommendation engine | Ranking, freshness |
| 7 | Low-latency hotel room availability under concurrent booking | Correctness under contention, read latency (Jul 2026) |
| 8 | Payment-count dashboard that scales from one reader to high traffic | Aggregation, caching, separating reads from writes (Jul 2026) |
| 9 | Tunable, explainable recurring-transaction detector | Noisy subscription data, precision and recall knobs (Jul 2026) |
| 10 | Ad and product event aggregator | About a billion events a day, enrichment with location, minute-level dashboards, weekly queries in 500 ms at p99 (onsite, Oct and Nov 2026) |

---

## More Companies: Questions Reported October to December 2026

Short lists for companies without a full section on this page. Each row comes from dated candidate reports.

| No. | Company | Question | Category | Round and Date |
| --- | ------- | -------- | -------- | -------------- |
| 1 | **Pinterest** | [Bus Routes](https://leetcode.com/problems/bus-routes), [Optimal Account Balancing](https://leetcode.com/problems/optimal-account-balancing), [Target Sum](https://leetcode.com/problems/target-sum), [Count and Say](https://leetcode.com/problems/count-and-say) | LeetCode | Phone and onsite, Oct to Dec 2026 |
| 2 | **Pinterest** | Violation records: count unique pins by policy and date range | Design / Hashing | Phone and onsite, Nov 2026 |
| 3 | **Pinterest** | Assign the nearest eligible elevator to each passenger and simulate assignments over time | Simulation / Heaps | Phone and onsite, Dec 2026 |
| 4 | **Pinterest** | Delete a subtree in a forest stored as a parent-index array | Trees / Arrays | Phone and onsite, Oct 2026 |
| 5 | **Pinterest** | Add and multiply sparse matrices given as (row, col, value) triples | Hashing | ML phone screen, Nov 2026 |
| 6 | **Pinterest** | Design a leaderboard by category; design bulk updates for a product catalog; design ad event tracking | System Design | Onsite, Oct to Dec 2026 |
| 7 | **Reddit** | Filter comment subtrees in a dictionary of comments keyed by id | Trees / Hash Map | Phone and onsite, Nov 2026 |
| 8 | **Reddit** | Report chain: build the org chart from [manager, report, ...] lists, then answer chain queries | Trees | Phone and onsite, Nov 2026 |
| 9 | **Reddit** | Merge overlapping chat windows returned by an API that gives the messages around an id | Intervals | Phone and onsite, Nov 2026 |
| 10 | **Reddit** | Tennis score game, then print the score the way tennis does | OOP / Simulation | Phone and onsite, Oct 2026 |
| 11 | **Reddit** | Design live chat for major events; design comment ranking; design a BigQuery agent | System Design | Onsite, Oct and Nov 2026 |
| 12 | **Roblox** | Most frequent call stack from enter and return trace logs | Stack / Hashing | Phone and onsite, Nov 2026 |
| 13 | **Roblox** | Match-three grid: clear runs of three or more, apply gravity, repeat | Matrix / Simulation | Phone and onsite, Oct 2026 |
| 14 | **Roblox** | Sliding-window rate limiter, first global, then per user and per experience | Design / Queue | Phone and onsite, Oct 2026 |
| 15 | **Roblox** | Design a like and favorite system; design a resource loader for a game client | System Design | Phone and onsite, Nov 2026 |
| 16 | **Coinbase** | Fill a block with transactions to maximize fees under a size limit | Greedy / Knapsack | Phone and onsite, Oct 2026 |
| 17 | **Coinbase** | Decide on every frame whether a Flappy Bird style player should jump | Simulation | Online assessment, Oct 2026 |
| 18 | **Coinbase** | Design order flow for a crypto brokerage that routes to several exchanges | System Design | Onsite, Oct 2026 |
| 19 | **Datadog** | Match a live stream of log lines against registered queries | Streaming / Hashing | Phone and onsite, Nov 2026 |
| 20 | **Datadog** | Build a Snowflake query client with your own coding agent | AI-Assisted Coding | Phone and onsite, Nov 2026 |
| 21 | **Datadog** | Design a personal finance app that syncs linked accounts | System Design | Phone and onsite, Nov 2026 |
| 22 | **Robinhood** | Referral leaderboard where downstream referrals count toward the original referrer | Trees / Hash Map | Phone and onsite, Nov 2026 |
| 23 | **Robinhood** | Fractional shares: fill customer orders from a small inventory and trade only whole shares on the exchange | Simulation | Phone and onsite, Nov 2026 |
| 24 | **Robinhood** | iOS: place orders one at a time with retries | Concurrency (Swift) | Onsite, Nov 2026 |
| 25 | **Robinhood** | Design a job scheduler; design real-time stock prices with history charts | System Design | Phone and onsite, Oct and Nov 2026 |
| 26 | **Snap** | Allocate and release ids from 0 to N-1 | Design | Phone screen, Nov 2026 |
| 27 | **Snap** | Org chart and skip-level pairs | AI-Assisted Coding / Trees | ML onsite, Nov 2026 |
| 28 | **Snap** | Design a CI/CD system with separate control and data planes; design harmful content detection with a tight latency budget | System Design | Onsite, Oct 2026 |
| 29 | **Instacart** | Evaluate variable assignments that reference each other, then add arithmetic, cycles and conflicting values | Graphs / Parsing | Onsite, Oct 2026 |
| 30 | **Instacart** | Cart totals with percentage and buy-some-get-some offers, then sort items by aisle with frozen goods last | Design / Sorting | Onsite, Oct 2026 |
| 31 | **Harvey** | Spreadsheet with formulas and automatic dependency updates | Graphs / Design | Phone and onsite, Dec 2026 |
| 32 | **Harvey** | Highlight exact source phrases inside a generated document | Strings / Intervals | Phone and onsite, Nov 2026 |
| 33 | **Harvey** | Design an LLM gateway that prioritizes some products over others; design bulk Q&A over 100k documents | System Design | Onsite, Nov and Dec 2026 |

---

## Topic-wise Questions

### Array Manipulation

| No. | Question | Difficulty | Companies |
| --- | -------- | ---------- | --------- |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum) | Easy | All |
| 2 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water) | Medium | Google, Amazon |
| 3 | [3Sum](https://leetcode.com/problems/3sum) | Medium | All |
| 4 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self) | Medium | Meta, Apple, Amazon |
| 5 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k) | Medium | Meta, Amazon |
| 6 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water) | Hard | Amazon, Netflix, Google |
| 7 | [Merge Intervals](https://leetcode.com/problems/merge-intervals) | Medium | All |
| 8 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum) | Hard | Amazon, Google |
| 9 | [Next Permutation](https://leetcode.com/problems/next-permutation) | Medium | Meta, Microsoft, Cerebras |
| 10 | [First Missing Positive](https://leetcode.com/problems/first-missing-positive) | Hard | Meta, Microsoft, Tesla |
| 11 | [Minimum Area Rectangle](https://leetcode.com/problems/minimum-area-rectangle) | Medium | Google, Tesla, Waymo |
| 12 | [Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum) | Medium | Meta, ByteDance, Cerebras |

### Trees and Graphs

| No. | Question | Difficulty | Companies |
| --- | -------- | ---------- | --------- |
| 1 | [Number of Islands](https://leetcode.com/problems/number-of-islands) | Medium | All |
| 2 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii) | Medium | Google, Amazon, Netflix, Tesla, Uber |
| 3 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree) | Hard | All |
| 4 | [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree) | Medium | Meta, Amazon, Apple, Scale AI |
| 5 | [Accounts Merge](https://leetcode.com/problems/accounts-merge) | Medium | Meta, Google |
| 6 | [Word Ladder](https://leetcode.com/problems/word-ladder) | Hard | Google, Amazon, OpenAI, Apple, Palantir, Tesla |
| 7 | [Alien Dictionary](https://leetcode.com/problems/alien-dictionary) | Hard | Google, OpenAI, Palantir, Databricks, Netflix, Airbnb, Uber, Waymo, Tesla |
| 8 | [Number of Islands II](https://leetcode.com/problems/number-of-islands-ii) | Hard | Uber, ByteDance, Waymo |
| 9 | [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort) | Medium | Google, Waymo |
| 10 | [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops) | Medium | Microsoft, Databricks, Palantir, Airbnb |
| 11 | [Maximize Amount After Two Days of Conversions](https://leetcode.com/problems/maximize-amount-after-two-days-of-conversions) | Medium | Uber, ByteDance, Cerebras |
| 12 | [Find Leaves of Binary Tree](https://leetcode.com/problems/find-leaves-of-binary-tree) | Medium | LinkedIn, Google, Cerebras |

### Dynamic Programming

| No. | Question | Difficulty | Companies |
| --- | -------- | ---------- | --------- |
| 1 | [Word Break](https://leetcode.com/problems/word-break) | Medium | Meta, Amazon, Apple |
| 2 | [Coin Change](https://leetcode.com/problems/coin-change) | Medium | Google, Amazon |
| 3 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock) | Easy | Meta, Amazon, Apple |
| 4 | [Edit Distance](https://leetcode.com/problems/edit-distance) | Medium | Google, Netflix, LinkedIn |
| 5 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring) | Medium | All |
| 6 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence) | Medium | Google, Tesla, Palantir, Apple |
| 7 | [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling) | Hard | Apple, Airbnb, DoorDash |
| 8 | [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix) | Hard | Google, NVIDIA, ByteDance, DoorDash, Waymo |

### Design

| No. | Question | Difficulty | Companies |
| --- | -------- | ---------- | --------- |
| 1 | [LRU Cache](https://leetcode.com/problems/lru-cache) | Medium | All |
| 2 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree) | Medium | Google, OpenAI, Anthropic, Databricks, DeepMind, Perplexity |
| 3 | [Design Hit Counter](https://leetcode.com/problems/design-hit-counter) | Medium | Netflix, Anthropic, Databricks, Amazon, Apple, Uber, Tesla |
| 4 | [LFU Cache](https://leetcode.com/problems/lfu-cache) | Hard | Amazon, OpenAI, LinkedIn, Waymo |
| 5 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store) | Medium | OpenAI, Databricks, Apple, Netflix, Perplexity |
| 6 | [Snapshot Array](https://leetcode.com/problems/snapshot-array) | Medium | OpenAI, Google, Databricks, DeepMind |
| 7 | [Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter) | Easy | Google, Netflix, Waymo, Perplexity |
| 8 | [Design Tic-Tac-Toe](https://leetcode.com/problems/design-tic-tac-toe) | Medium | Meta, Databricks, Waymo |
| 9 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream) | Hard | Netflix, Uber, Google, Meta, DeepMind, Perplexity |

### Concurrency and Systems (Rising Category)

Concurrency follow-ups are now standard at LinkedIn, Anthropic, Databricks, xAI, Cohere, and NVIDIA, often as the *second half* of an otherwise ordinary problem.

| No. | Question | Difficulty | Companies |
| --- | -------- | ---------- | --------- |
| 1 | [Web Crawler Multithreaded](https://leetcode.com/problems/web-crawler-multithreaded) | Medium | OpenAI, Anthropic |
| 2 | [Print in Order](https://leetcode.com/problems/print-in-order) | Easy | Databricks |
| 3 | [Building H2O](https://leetcode.com/problems/building-h2o) | Medium | Databricks |
| 4 | [The Dining Philosophers](https://leetcode.com/problems/the-dining-philosophers) | Medium | Databricks |
| 5 | Thread-safe LRU with read-write lock | Hard | NVIDIA, LinkedIn, Databricks |
| 6 | Token-bucket rate limiter (thread-safe) | Hard | Uber, Cohere, Databricks, xAI |

### Machine Learning

| No. | Question | Difficulty | Companies |
| --- | -------- | ---------- | --------- |
| 1 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin) | Medium | OpenAI, Google |
| 2 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements) | Medium | OpenAI, Google, Amazon, Anthropic |
| 3 | [Word Ladder](https://leetcode.com/problems/word-ladder) | Hard | OpenAI, Google, Amazon |
| 4 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store) | Medium | OpenAI, Databricks |
| 5 | [Design Search Autocomplete System](https://leetcode.com/problems/design-search-autocomplete-system) | Hard | Amazon, Netflix, OpenAI, Uber |
| 6 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree) | Medium | OpenAI, Google, Meta, Anthropic |

### ML Coding From Scratch (Asked at AI Labs)

These recur across OpenAI, Anthropic, Mistral, DeepMind, xAI, Perplexity, and NVIDIA loops. See the [AI Labs guide](./AI-Companies-Interview-Questions.md) for company-by-company detail.

| No. | Task | Companies |
| --- | ---- | --------- |
| 1 | Implement scaled dot-product / multi-head attention from scratch (numpy or raw PyTorch, no libraries) | OpenAI, Anthropic, Mistral, DeepMind |
| 2 | Debug a broken Transformer (position-embedding init, mask values, missing `loss.backward()`, wrong `nn.Linear` dims) | OpenAI, Amazon AGI, Mistral, Apple |
| 3 | Implement top-k / top-p (nucleus) sampling | Mistral |
| 4 | Write a BPE-style / greedy tokenizer | Mistral, Anthropic, Perplexity |
| 5 | Implement KV-cache management for batched inference | Mistral, NVIDIA, Together AI |
| 6 | Implement beam search | xAI, Perplexity |
| 7 | Implement a request batching / inference engine | xAI, Cohere, Together AI |
| 8 | Implement KL divergence / cross-entropy from first principles | OpenAI |
| 9 | Online softmax entropy and prefix matrix products with backpropagation | OpenAI |
| 10 | Data-parallel and fully sharded matrix multiplication over a simulated device communicator | xAI |
| 11 | Speculative edits: use the original file as the draft when a model rewrites code | xAI |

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
