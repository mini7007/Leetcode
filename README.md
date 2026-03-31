# LeetCode Solutions (Java)

A curated set of my LeetCode solutions in Java.

This repository is organized as **one file per problem**, where each file name is the exact LeetCode problem title (for example, `Two Sum`, `Add Two Numbers`, etc.). I’ll keep adding new problems over time.

---

## Repository Snapshot

- **Language:** Java
- **Current solved problems:** 11
- **Focus:** clean, interview-ready solutions with strong time/space complexity

---

## Solved Problems

| # | Problem | Approach | Time | Space | File |
|---:|---|---|---|---|---|
| 1 | Two Sum | Hash map lookup | `O(n)` | `O(n)` | [`Two Sum`](./Two%20Sum) |
| 2 | Add Two Numbers | Linked list simulation + carry | `O(max(m,n))` | `O(max(m,n))` | [`Add Two Numbers`](./Add%20Two%20Numbers) |
| 3 | Longest Substring Without Repeating Characters | Sliding window + frequency array | `O(n)` | `O(1)` | [`Longest Substring Without Repeating Characters`](./Longest%20Substring%20Without%20Repeating%20Characters) |
| 4 | Median of Two Sorted Arrays | Binary search partition | `O(log(min(m,n)))` | `O(1)` | [`Median of Two Sorted Arrays`](./Median%20of%20Two%20Sorted%20Arrays) |
| 5 | Longest Palindromic Substring | Expand around centers | `O(n^2)` | `O(1)` | [`Longest Palindromic Substring`](./Longest%20Palindromic%20Substring) |
| 6 | Zigzag Conversion | Row simulation | `O(n)` | `O(n)` | [`Zigzag Conversion`](./Zigzag%20Conversion) |
| 7 | Reverse Integer | Digit extraction + overflow guard | `O(log10(x))` | `O(1)` | [`Reverse Integer`](./Reverse%20Integer) |
| 8 | String to Integer (atoi) | Parsing + clamping | `O(n)` | `O(1)` | [`String to Integer (atoi)`](./String%20to%20Integer%20(atoi)) |
| 9 | Palindrome Number | Reverse-and-compare | `O(log10(x))` | `O(1)` | [`Palindrome Number`](./Palindrome%20Number) |
| 10 | Regular Expression Matching | Dynamic programming | `O(mn)` | `O(mn)` | [`Regular Expression Matching`](./Regular%20Expression%20Matching) |
| 11 | Container With Most Water | Two pointers | `O(n)` | `O(1)` | [`Container With Most Water`](./Container%20With%20Most%20Water) |

> Complexity can vary slightly depending on constraints and implementation details.

---

## How to Use This Repo

1. Open any problem file by its title.
2. Copy the `class Solution` implementation into the LeetCode editor.
3. Run LeetCode test cases and submit.

Because each file contains a standalone LeetCode `Solution` class, these files are designed primarily for direct platform submission rather than as a compiled multi-file Java project.

---

## Naming Convention

- File names match problem titles exactly.
- Each file contains a single Java `Solution` class.

---

## Planned Improvements

- Add tags (Array, DP, Two Pointers, etc.)
- Add difficulty labels (Easy / Medium / Hard)
- Add alternative approaches where useful
- Add brief explanations for each solution

---

## Contribution / Personal Workflow

This is currently a personal practice repository, but suggestions are welcome.

If you fork this:
- Keep one-problem-per-file for consistency
- Prefer concise, readable, interview-friendly code
- Include complexity notes whenever you add solutions

---

## License

No license file is currently attached. If you plan to reuse this code publicly, consider adding an open-source license (for example, MIT).
