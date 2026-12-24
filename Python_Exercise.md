# 17. Letter Combinations of a Phone Number

## Core Idea

**Backtracking (DFS):** choose one letter per digit and save the path when all digits have been processed.

## Recommended Pattern

```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []

        letters = ["abc", "def", "ghi", "jkl",
                   "mno", "pqrs", "tuv", "wxyz"]
        available = [letters[int(d) - 2] for d in digits]
        output = []

        def backtrack(index, path):
            if index == len(available):
                output.append(path)
                return

            for letter in available[index]:
                backtrack(index + 1, path + letter)

        backtrack(0, "")
        return output
```

## Mistakes to Remember

- Iterate over a string directly; `split()` does not split it into characters.
- Stop at `index == len(available)`, not `>`.
- Use `path + letter` to keep sibling branches independent; `path += letter` inside the loop changes the local path for later iterations.
- Nested functions can access enclosing variables; `output.append(path)` does not require `nonlocal`.
- An iterative solution starts with `[""]`, not `[]`.

## Complexity

- Time: `O(n * 4^n)`; Space: `O(n * 4^n)` including output, for `n` digits.

## Takeaway

> Choose → Recurse → Return → Try the next choice.

---

# 217. Contains Duplicate

## Core Idea

Use a **Hash Set** to detect whether a number has already appeared.

## Recommended Pattern

```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        seen = set()

        for num in nums:
            if num in seen:
                return True
            seen.add(num)

        return False
```

Alternative: `return len(set(nums)) != len(nums)`.

## Mistakes to Remember

- Do not use arbitrary numbers as list indices; they may be negative or out of bounds.
- `set()` creates an empty set; `{}` creates a dictionary.
- `len(nums)` is an integer, not an iterable; use `range(len(nums))` for indices.
- Return `True` when a duplicate exists, not when all values are distinct.

## Complexity

- Time: `O(n)` on average; Space: `O(n)`.

## Takeaway

> Use a Hash Set when only existence matters.

---

# 242. Valid Anagram

## Core Idea

**Frequency Counting:** anagrams have identical character counts, not just identical sets of characters.

## Recommended Pattern

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False

        counts = {}
        for c in t:
            counts[c] = counts.get(c, 0) + 1

        for c in s:
            if counts.get(c, 0) == 0:
                return False
            counts[c] -= 1

        return True
```

Pythonic alternative: import `Counter` from `collections`, then use `return Counter(s) == Counter(t)` inside the method.

## Mistakes to Remember

- `set("aab") == set("abb")`, but the strings are not anagrams.
- `d.get(key, 0)` returns a default without inserting; `d.setdefault(key, 0)` inserts if missing.
- `Counter` is a `dict` subclass; accessing a missing key with `c[key]` returns `0` without inserting it.
- Equal lengths plus successful consumption of every character guarantee equal frequencies.

## Complexity

- Time: `O(n + m)` on average; Space: `O(a)` for alphabet size `a`, or `O(1)` for 26 letters.

## Takeaway

> Use a Hash Map when multiplicity matters; a set loses frequency information.

---

# 1. Two Sum

## Core Idea

Use a **Hash Map** from number to index. Search for `target - num` rather than enumerating all pairs.

## Recommended Pattern

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen = {}

        for i, num in enumerate(nums):
            complement = target - num
            if complement in seen:
                return [seen[complement], i]
            seen[num] = i
```

## Mistakes to Remember

- Check the complement BEFORE inserting the current element; otherwise `[3, 3]` with target `6` may return `[0, 0]`.
- Store indices, not just values.
- `enumerate(nums)` yields `(index, value)` pairs.

## Complexity

- Brute Force: `O(n^2)` time, `O(1)` space.
- Hash Map: `O(n)` average time, `O(n)` space.

## Takeaway

> Replace repeated searches with Hash Map lookups (space-time tradeoff).

---

# 49. Group Anagrams

## Core Idea

Use a **Canonical Representation** as a Hash Map key: anagrams share the same sorted string or frequency tuple.

## Recommended Pattern

**Sorting:**

```python
from collections import defaultdict

class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups = defaultdict(list)
        for s in strs:
            groups["".join(sorted(s))].append(s)
        return list(groups.values())
```

**Character Counting (Optimal asymptotic time):**

```python
from collections import defaultdict

class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups = defaultdict(list)
        for s in strs:
            count = [0] * 26
            for c in s:
                count[ord(c) - ord('a')] += 1
            groups[tuple(count)].append(s)
        return list(groups.values())
```

For an arbitrary alphabet, another key is `frozenset(Counter(s).items())` (import `Counter`).

## Mistakes to Remember

- Pairwise comparisons cause quadratic work even if counters are precomputed.
- `sorted(s)` returns a list; convert it to a string or tuple for a hashable key.
- Lists, sets and dictionaries are unhashable; a tuple is hashable when its elements are hashable.
- `defaultdict(list)` creates an empty list on missing-key subscript access.
- `tuple(Counter(s).items())` is order-sensitive; `frozenset` is not.
- `dict.values()` returns a view; convert it to a list when required.
- Built-in sorting can outperform Python-level counting for short strings despite its worse asymptotic complexity.

## Complexity

Let `n` be the number of strings, `k` the maximum length, and `L` the total character count. Hashing costs are average-case; space excludes output.

| Approach | Time | Space |
| --- | --- | --- |
| Pairwise Counter | `O(n^2 * (k + 1))` | `O(n + k)` |
| Sorting | `O(n + L log(k + 1))` | `O(n * (k + 1))` |
| Counting (26 letters) | `O(n + L)` | `O(n)` |

## Takeaway

> Group equivalent objects using identical hashable keys instead of pairwise comparisons.

---

# 347. Top K Frequent Elements

## Core Idea

Count frequencies, then keep the best `k` candidates in a **Min Heap**, or group numbers by frequency using **Bucket Sort**.

## Recommended Pattern

**Min Heap (General Top K pattern):**

```python
from collections import Counter
import heapq

class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        counts = Counter(nums)
        heap = []
        for num, freq in counts.items():
            if len(heap) < k:
                heapq.heappush(heap, (freq, num))
            else:
                heapq.heappushpop(heap, (freq, num))
        return [num for freq, num in heap]
```

**Bucket Sort (Optimal asymptotic time):**

```python
from collections import Counter

class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        buckets = [[] for _ in range(len(nums) + 1)]
        for num, freq in Counter(nums).items():
            buckets[freq].append(num)

        result = []
        for freq in range(len(nums), 0, -1):
            for num in buckets[freq]:
                result.append(num)
                if len(result) == k:
                    return result
```

## Mistakes to Remember

- Store `(freq, num)`, not just `num`; Python compares tuples lexicographically.
- `heap[0][0]` is the minimum frequency; return numbers, not tuples.
- `heapreplace()` always replaces the root; use it only when the new entry should be retained. `heappushpop()` removes the smallest among the old entries and the new entry.
- `counts.items()` yields `(key, value)` tuples through a view; direct iteration yields keys.
- A frequency cannot exceed `len(nums)`, so use `n + 1` buckets.
- Initialize independent buckets with a comprehension, not `[[]] * (n + 1)`.

## Complexity

Let `n` be the input length and `m` the number of distinct elements.

- Min Heap: `O(n + m log(k + 1))` average time, `O(m + k)` space.
- Bucket Sort: `O(n)` average time, `O(n)` space.

## Takeaway

> Top K → keep the weakest retained candidate at the heap root. Bounded integer priorities → consider buckets.

---

# 125. Valid Palindrome

## Core Idea

Use **Two Pointers** to compare valid characters from both ends, ignoring case.

## Recommended Pattern

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        left, right = 0, len(s) - 1
        while left < right:
            if not s[left].isalnum():
                left += 1
                continue
            if not s[right].isalnum():
                right -= 1
                continue
            if s[left].lower() != s[right].lower():
                return False
            left += 1
            right -= 1
        return True
```

Alternative: `clean = [c.lower() for c in s if c.isalnum()]`, then `return clean == clean[::-1]`.

## Mistakes to Remember

- Checking only `'a' <= c <= 'z'` discards uppercase letters and digits.
- `isalnum()` checks letters and numbers; `lower()` returns a new string.
- `//` is floor division; `[::-1]` creates a reversed copy.
- Recheck pointer boundaries after skipping invalid characters.

## Complexity

- Two Pointers: `O(n)` time, `O(1)` space.
- Filtering + Slicing: `O(n)` time, `O(n)` space.

## Takeaway

> Filter on the fly with pointers rather than allocating a new sequence.

---

# 167. Two Sum II - Input Array Is Sorted

## Core Idea

**Two Pointers:** if the sum is too small, discard the left element; if too large, discard the right element. Sorted order guarantees these eliminations are safe.

## Recommended Pattern

```python
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        left, right = 0, len(numbers) - 1
        while left < right:
            total = numbers[left] + numbers[right]
            if total == target:
                return [left + 1, right + 1]
            elif total < target:
                left += 1
            else:
                right -= 1
```

## Mistakes to Remember

- Hash Map is accepted by some tests but violates the constant auxiliary space requirement.
- Return 1-based indices; do not reuse the same element (`left < right`).
- In the Hash Map approach, `min()` and `max()` are unnecessary because previous indices are smaller.
- Python uses `False`, not `false`; a boolean is not a valid answer type here.

## Complexity

- Hash Map: `O(n)` average time, `O(n)` space.
- Two Pointers: `O(n)` time, `O(1)` space.

## Takeaway

> Unsorted pair search → Hash Map. Sorted pair search → Two Pointers.

---

# 238. Product of Array Except Self

## Core Idea

**Prefix & Suffix Products:** `result[i] = prefix[i] * suffix[i]`, excluding `nums[i]` from both products. Store prefixes in the output and maintain a rolling suffix.

```text
nums   = [ 1,  2, 3, 4]
prefix = [ 1,  1, 2, 6]
suffix = [24, 12, 4, 1]
result = [24, 12, 8, 6]
```

## Recommended Pattern

```python
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        result = [1] * n
        for i in range(1, n):
            result[i] = result[i - 1] * nums[i - 1]

        suffix = 1
        for i in range(n - 1, -1, -1):
            result[i] *= suffix
            suffix *= nums[i]
        return result
```

## Mistakes to Remember

- Use `1` as the empty product; no division is allowed.
- `range(n - 1, -1, -1)` includes index `0` because the stop value is exclusive.
- Loop invariant: before each reverse iteration, `suffix` contains only elements strictly to the right of `i`. Update `result[i]` BEFORE `suffix`.
- Multiplication handles zeros and negative numbers without special cases.

## Complexity

- Two auxiliary arrays: `O(n)` time, `O(n)` space.
- Output array + rolling suffix: `O(n)` time, `O(1)` auxiliary space (excluding output).

## Takeaway

> Reuse cumulative computations and replace unnecessary arrays with rolling variables.

---

# 36. Valid Sudoku

## Core Idea

Use **Hash Sets** for each row, column and box. Flatten box coordinates with `(i // 3) * 3 + j // 3`.

## Recommended Pattern

```python
class Solution:
    def isValidSudoku(self, board: list[list[str]]) -> bool:
        rows = [set() for _ in range(9)]
        cols = [set() for _ in range(9)]
        boxes = [set() for _ in range(9)]
        for i in range(9):
            for j in range(9):
                cur = board[i][j]
                if cur == ".":
                    continue
                b = (i // 3) * 3 + j // 3
                if cur in rows[i] or cur in cols[j] or cur in boxes[b]:
                    return False
                rows[i].add(cur)
                cols[j].add(cur)
                boxes[b].add(cur)
        return True
```

## Mistakes to Remember

- `[set()] * 9` shares one mutable set; use a comprehension for independent sets.
- Skip empty cells; validity does not imply solvability.
- A single set can also store tagged tuples: `("row", i, cur)`, `("col", j, cur)`, `("box", b, cur)`.
- Bitmask alternative: `mask = 1 << (int(cur) - 1)`, test with `x & mask`, insert with `x |= mask`.

## Complexity

- Generalized `n x n` board: `O(n^2)` average time, `O(n^2)` space.
- Fixed 9x9 board: `O(1)` time and space.

## Takeaway

> Track independent constraints separately; never multiply a list of mutable objects to initialize independent containers.

---

# 128. Longest Consecutive Sequence

## Core Idea

Use a **Hash Set** and search only from numbers whose predecessor is absent. Each consecutive sequence is explored exactly once.

## Recommended Pattern

```python
class Solution:
    def longestConsecutive(self, nums: list[int]) -> int:
        seen = set(nums)
        result = 0
        for num in seen:
            if num - 1 not in seen:
                length = 1
                while num + length in seen:
                    length += 1
                result = max(result, length)
        return result
```

## Mistakes to Remember

- Set iteration is not sorted; `num + 1 in seen` does not imply the next iteration visits `num + 1`.
- Keep `num` fixed and increase `length` to search explicitly in numerical order.
- Initialize `result = 0` for empty input.
- Iterate over the set to avoid duplicate starting points; searching from every element can take quadratic time.

## Complexity

- Time: `O(n)` on average; Space: `O(n)`.
- **Aggregate Analysis:** for `m` distinct numbers in `g` sequences, the inner loops perform `m - g` successful checks and `g` failed checks, for `m` total. The nested loops are linear overall.

## Takeaway

> Identify unique starting points to avoid repeated searches. Analyze total loop work, not just nesting depth.

---

### 392. Is Subsequence
#### Core Idea
**Two Pointers:** advance the pointer in `s` only when characters match, and always advance the pointer in `t`.
#### Recommended Pattern
```python
class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
        i = j = 0
        while i < len(s) and j < len(t):
            if s[i] == t[j]:
                i += 1
            j += 1
        return i == len(s)
```
Pythonic alternative: `it = iter(t)`, then `return all(ch in it for ch in s)`.
#### Mistakes to Remember
- Python `if` statements require a colon `:` (e.g., `if not s: return True`), unlike C/C++/Java; parentheses around conditions are unnecessary.
- Handle empty `s` cleanly—either guard with `if not s: return True` before indexing `s[index]`, or use a `while i < len(s) and j < len(t)` loop so empty strings never trigger `IndexError`.
- Iterate over a string directly (`for ch in t`) when the index is not needed.
- Follow-up (many `s` queries against a fixed `t`): preprocess `t` into a map of `{char: sorted indices}` and use binary search (`bisect_right`) for `O(|s| log |t|)` per query.
#### Complexity
- Time: `O(|t|)` (at most `|t|` steps); Space: `O(1)`.
#### Takeaway
Advance the target pointer greedily on matches; let loop bounds absorb empty-string edge cases.

---

### 20. Valid Parentheses
#### Core Idea
**Stack + Hash Map:** push opening brackets onto a stack; on each closing bracket, verify the stack is non-empty and its top matches the expected opening bracket.
#### Recommended Pattern
```python
class Solution:
    def isValid(self, s: str) -> bool:
        stack = []
        pairs = {")": "(", "]": "[", "}": "{"}

        for ch in s:
            if ch in pairs:
                if not stack or stack[-1] != pairs[ch]:
                    return False
                stack.pop()
            else:
                stack.append(ch)

        return not stack
```
#### Mistakes to Remember
- Do not name the stack `s`—it shadows the input parameter `s: str`, causing `for ch in s:` to iterate over an empty list and always return `True`.
- Always check `if not stack` before accessing `stack[-1]` or calling `stack.pop()`; otherwise inputs starting with a closing bracket (e.g., `"]"`) raise `IndexError`.
- Return `not stack` at the end, not `True`, to catch unclosed opening brackets (e.g., `"(("`).
- Python uses a regular `list` as a stack: `append()` to push, `pop()` to pop, `stack[-1]` to peek, and `not stack` to check if empty.
- Mapping closing brackets to opening brackets in a dictionary replaces verbose `if/or` chains.
#### Complexity
- Time: `O(n)`; Space: `O(n)`.
#### Takeaway
Matching nested structures in reverse order (LIFO) is the classic signature of a Stack; always guard empty-stack pops and leftover elements.

---

### 283. Move Zeroes
#### Core Idea
**Fast & Slow Pointers:** instead of pushing zeros to the back, pull all non-zero elements to the front in-place while preserving their relative order.
#### Recommended Pattern
**Single-Pass Swap (Optimal writes when mostly zeros):**
```python
class Solution:
    def moveZeroes(self, nums: list[int]) -> None:
        slow = 0
        for fast in range(len(nums)):
            if nums[fast] != 0:
                if slow != fast:
                    nums[slow], nums[fast] = nums[fast], nums[slow]
                slow += 1
```
**Overwrite & Fill (Alternative):** write every non-zero element to `nums[slow]` and increment `slow`, then fill `nums[slow:]` with `0`.
#### Mistakes to Remember
- Avoid `nums.pop(i)` inside a loop: removing from the front or middle of a Python `list` takes `O(n)` due to shifting, making the overall solution `O(n^2)`.
- When using `pop(i)`, do not reset `i = 0`; everything before `i` is already non-zero.
- Loop invariant: `nums[:slow]` holds non-zeros in final order; `nums[slow:fast]` holds only zeros.
- Use Python tuple unpacking `a, b = b, a` for in-place swaps; drop C/Java parentheses in `if`/`while`.
#### Complexity
- Time: `O(n)`; Space: `O(1)`.
#### Takeaway
For in-place array compaction, maintain a `slow` write pointer and a `fast` read pointer instead of calling `pop(i)`.

---

### 15. 3Sum
#### Core Idea
**Sort + Two Pointers:** sort the array, fix `nums[i]` in the outer loop, and reduce the remaining problem to **Two Sum II** on `nums[i + 1:]` with target `-nums[i]`.
#### Recommended Pattern
```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        nums.sort()
        n = len(nums)
        output = []

        for i in range(n - 2):
            if nums[i] > 0:
                break
            if i > 0 and nums[i] == nums[i - 1]:
                continue

            left, right = i + 1, n - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]
                if total == 0:
                    output.append([nums[i], nums[left], nums[right]])
                    left += 1
                    right -= 1
                    while left < right and nums[left] == nums[left - 1]:
                        left += 1
                    while left < right and nums[right] == nums[right + 1]:
                        right -= 1
                elif total < 0:
                    left += 1
                else:
                    right -= 1

        return output
```
#### Mistakes to Remember
- Three nested loops run in `O(n^3)` and trigger TLE for `n <= 3000`.
- Reverse `range` starts at `len(nums) - 1`, not `len(nums)` (start is inclusive).
- Compare the value (`nums[k] == target`), not the index (`k == target`).
- Deduplicate `nums[i]` against `nums[i - 1]`, not `nums[i + 1]`, so valid triplets reusing the same value (e.g., `[-1, -1, 2]`) are not skipped.
- Always guard inner deduplication loops with `left < right` to handle all-duplicate inputs like `[0, 0, 0, 0]`.
#### Complexity
- Time: `O(n^2)`; Space: `O(1)` to `O(n)` auxiliary space depending on sort implementation (Python's Timsort is up to `O(n)`), excluding output.
#### Takeaway
Reduce `kSum` to sorted `(k - 1)Sum`; sort first so Two Pointers collapses a nested loop and makes deduplication trivial.

---

### 11. Container With Most Water
#### Core Idea
**Greedy + Two Pointers:** start with the widest container (`left = 0`, `right = n - 1`) and always move the pointer at the shorter line inward.
#### Recommended Pattern
```python
class Solution:
    def maxArea(self, height: list[int]) -> int:
        left, right = 0, len(height) - 1
        max_water = 0

        while left < right:
            h_left, h_right = height[left], height[right]
            width = right - left

            if h_left < h_right:
                area = h_left * width
                left += 1
            else:
                area = h_right * width
                right -= 1

            if area > max_water:
                max_water = area

        return max_water
```
#### Mistakes to Remember
- **Proof:** moving inward strictly shrinks width; keeping the shorter line caps the height at `min(h_left, h_right)`, so no pair involving the shorter line can beat the current area.
- When `height[left] == height[right]`, moving either pointer (or both) is safe.
- Combine height comparison and pointer movement into one `if/else` to avoid calling `min()` redundantly.
#### Complexity
- Time: `O(n)`; Space: `O(1)`.
#### Takeaway
Eliminate the bottleneck (shorter line) when moving inward guarantees width can only shrink.

---

### 121. Best Time to Buy and Sell Stock
#### Core Idea
**Greedy / Rolling Minimum:** scan left to right treating each day as a potential sell day, tracking the minimum buy price seen so far.
#### Recommended Pattern
```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        min_price = float("inf")
        max_profit = 0

        for price in prices:
            if price < min_price:
                min_price = price
            elif price - min_price > max_profit:
                max_profit = price - min_price

        return max_profit
```
Same-direction pointer view: keep `left` as the buy day, move `right` forward, and jump `left = right` whenever `prices[right] <= prices[left]`.
#### Mistakes to Remember
- Opposite-direction pointers with a local `break` fail because profit is independent of width and `prices` is unsorted (e.g., `[2, 4, 1, 7]` stops early and returns `5` instead of `6`).
- Use `elif` when updating `max_profit`—if today is a new minimum, selling today cannot yield a positive profit.
#### Complexity
- Time: `O(n)`; Space: `O(1)`.
#### Takeaway
When order matters (buy before sell) and width does not, scan forward and maintain a rolling minimum instead of squeezing from both ends.

---

### 3. Longest Substring Without Repeating Characters
#### Core Idea
**Variable-Length Sliding Window:** expand `right` through the string; whenever a duplicate enters the window, shrink or jump `left` past its previous occurrence.
#### Recommended Pattern
**Hash Set (Standard Template):**
```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        seen = set()
        left = 0
        max_len = 0

        for right, ch in enumerate(s):
            while ch in seen:
                seen.remove(s[left])
                left += 1
            seen.add(ch)
            max_len = max(max_len, right - left + 1)

        return max_len
```
**Hash Map (Jump `left` directly):**
```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last_seen = {}
        left = 0
        max_len = 0

        for right, ch in enumerate(s):
            if ch in last_seen and last_seen[ch] >= left:
                left = last_seen[ch] + 1
            last_seen[ch] = right
            max_len = max(max_len, right - left + 1)

        return max_len
```
#### Mistakes to Remember
- Watch index vs. value: writing `c[left] -= 1` instead of `c[s[left]] -= 1` silently creates negative integer keys in a `Counter`, leaving stale characters stuck at count `1` (e.g., `"abbac"` returns `2` instead of `3`).
- Use a `set` (or `{char: last_index}` dict) instead of `Counter` when only uniqueness matters.
- In the Hash Map approach, guard with `last_seen[ch] >= left` so `left` never moves backward to a stale index outside the window.
- Looping `right` from `0` with `max_len = 0` handles empty strings without an explicit `if not s:` check; window size is always `right - left + 1`.
#### Complexity
- Time: `O(n)`; Space: `O(min(n, sigma))`, where `sigma` is the character set size.
#### Takeaway
Expand `right`, restore the window invariant by advancing `left`, and update the answer—never let `left` move backward.
