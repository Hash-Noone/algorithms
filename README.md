# Two Pointers & Sliding Window Practice

## Overview

This collection contains 18 Python drills on two array and string techniques: two pointers and sliding windows. Each problem has a prompt, a starter stub, and tests you can run locally.

## Topics

### Two Pointers

Start with the [two pointers guide](two_pointers/README.md).

| # | Problem | Pattern |
|---|---------|---------|
| 1 | [Valid Palindrome](two_pointers/01_valid_palindrome/) | Opposite-direction pointers |
| 2 | [Two Sum (Sorted Array)](two_pointers/02_two_sum_sorted/) | Opposite-direction pointers |
| 3 | [Container With Most Water](two_pointers/03_container_with_most_water/) | Opposite-direction pointers |
| 4 | [Remove Duplicates from Sorted Array](two_pointers/04_remove_duplicates_sorted/) | Same-direction (slow & fast) pointers |
| 5 | [Remove Element](two_pointers/05_remove_element/) | Same-direction (slow & fast) pointers |
| 6 | [Move Zeroes](two_pointers/06_move_zeroes/) | Same-direction (slow & fast) pointers |
| 7 | [3Sum](two_pointers/07_three_sum/) | Two pointers + sorting |
| 8 | [3Sum Closest](two_pointers/08_three_sum_closest/) | Two pointers + sorting |
| 9 | [4Sum](two_pointers/09_four_sum/) | Two pointers + sorting |

### Sliding Window

Start with the [sliding window guide](sliding_window/README.md).

| # | Problem | Pattern |
|---|---------|---------|
| 1 | [Maximum Average Subarray](sliding_window/01_maximum_average_subarray/) | Fixed-size window |
| 2 | [Sub-arrays of Size K With Average At Least Threshold](sliding_window/02_subarrays_average_threshold/) | Fixed-size window |
| 3 | [Maximum Number of Vowels in a Substring](sliding_window/03_max_vowels_in_substring/) | Fixed-size window |
| 4 | [Minimum Size Subarray Sum](sliding_window/04_minimum_size_subarray_sum/) | Variable-size window |
| 5 | [Longest Substring Without Repeating Characters](sliding_window/05_longest_substring_no_repeats/) | Variable-size window |
| 6 | [Longest Repeating Character Replacement](sliding_window/06_longest_repeating_character_replacement/) | Variable-size window |
| 7 | [Permutation in String](sliding_window/07_permutation_in_string/) | Window + frequency map |
| 8 | [Find All Anagrams in a String](sliding_window/08_find_all_anagrams/) | Window + frequency map |
| 9 | [Minimum Window Substring](sliding_window/09_minimum_window_substring/) | Window + frequency map |

## Tech Stack

- Python 3.8+
- Standard-library `unittest`; no packages to install

## How to Practice

1. Read the topic guide, then work through its problems in order.
2. In each problem folder, read `README.md` for the prompt, examples, constraints, and hint. Write your implementation in `solution.py`.
3. Run the problem's `test.py` from its folder. For example, from the repository root:

```bash
(cd two_pointers/01_valid_palindrome && python3 test.py)
```

From the repository root, run all problem tests or just one topic:

```bash
python3 run_all.py                 # All 18 problems
python3 run_all.py sliding_window  # One topic
```

The runner reports **PASS** for passing tests, **FAIL** for other test failures, and **TODO** when tests hit a starter stub's `NotImplementedError`. Running a single test file directly against an untouched stub reports that error instead.

## Why This Project Exists

Practise recognising when to move two pointers and when to maintain a window. Working through several variations of each technique helps you apply the pattern to unfamiliar problems instead of memorising individual answers.
