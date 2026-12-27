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

---

### 26. Remove Duplicates from Sorted Array
#### Core Idea
**Fast & Slow Pointers:** because the array is sorted, all duplicates are adjacent. Compare each new element `nums[fast]` with the last kept unique element `nums[slow - 1]` and overwrite in-place.
#### Recommended Pattern
```python
class Solution:
    def removeDuplicates(self, nums: list[int]) -> int:
        if not nums:
            return 0

        slow = 1
        for fast in range(1, len(nums)):
            if nums[fast] != nums[slow - 1]:
                nums[slow] = nums[fast]
                slow += 1

        return slow
```
#### Mistakes to Remember
- Using a `set` to track seen elements costs `O(n)` extra space and ignores the **sorted** property.
- Loop invariant: `nums[:slow]` holds all unique elements found so far; `nums[slow - 1]` is the latest one.
- Use `range(1, len(nums))` instead of slicing `nums[1:]` to avoid creating an `O(n)` copy.
- Avoid `if cond: continue` followed by `else:`; invert the condition for flatter code.
#### Complexity
- Time: `O(n)`; Space: `O(1)`.
#### Takeaway
Sorted array → duplicates are neighbors; compare `nums[fast]` with `nums[slow - 1]` instead of using a Hash Set.

---

### 643. Maximum Average Subarray I
#### Core Idea
**Fixed-Length Sliding Window:** compute the sum of the first `k` elements, then slide right one step at a time—adding `nums[right]` and subtracting `nums[right - k]`.
#### Recommended Pattern
```python
class Solution:
    def findMaxAverage(self, nums: list[int], k: int) -> float:
        cur = sum(nums[i] for i in range(k))
        max_sum = cur

        for right in range(k, len(nums)):
            cur += nums[right] - nums[right - k]
            if cur > max_sum:
                max_sum = cur

        return max_sum / k
```
#### Mistakes to Remember
- Always **update `cur`** inside the loop (`cur += nums[right] - nums[left]`) before updating `max_sum`; computing the expression only inside `max(...)` leaves `cur` stuck at the first window's sum.
- `sum(nums[:k])` slices the list and uses `O(k)` extra space; use a loop or generator expression for strict `O(1)` space.
- Divide by `k` once at the end to return a `float` and avoid repeated floating-point division inside the loop.
- No separate `if len(nums) == 1` guard is needed when `1 <= k <= len(nums)` (returning `nums[0]` directly also returns `int` instead of `float`).
#### Complexity
- Time: `O(n)`; Space: `O(1)`.
#### Takeaway
For fixed-size windows, drop `left` and use `right - k` as the outgoing index; always persist the updated window state.

---

### 209. Minimum Size Subarray Sum
#### Core Idea
**Variable-Length Sliding Window (Shortest):** expand `right` to grow `cur`; while `cur >= target`, record the minimum length and shrink `left`.
#### Recommended Pattern
```python
class Solution:
    def minSubArrayLen(self, target: int, nums: list[int]) -> int:
        left = 0
        cur = 0
        min_len = len(nums) + 1

        for right, num in enumerate(nums):
            cur += num
            while cur >= target:
                min_len = min(min_len, right - left + 1)
                cur -= nums[left]
                left += 1

        return 0 if min_len == len(nums) + 1 else min_len
```
#### Mistakes to Remember
- Always **subtract before incrementing** (`cur -= nums[left]`, then `left += 1`); incrementing first removes the wrong element.
- Using `while right < len(nums) - 1` exits before processing/shrinking when `right` lands on the last element (e.g., `target = 4, nums = [1, 4]` returns `0` instead of `1`).
- Contrast with **LC 3 (longest)**: for *shortest*, update `min_len` **inside** the `while` loop while the window is valid; for *longest*, update `max_len` **after** the `while` loop once the window is valid again.
- **Why Sliding Window works here:** all numbers are strictly positive (`nums[i] >= 1`), guaranteeing monotonicity. Negative numbers break this (requires prefix sum + monotonic deque, LC 862).
#### Complexity
- Time: `O(n)` (each element enters and leaves the window at most once); Space: `O(1)`.
#### Takeaway
Expand with `for right`, shrink with `while valid`, update `min_len` inside the `while`, and always remove `nums[left]` before advancing `left`.

---

### 567. Permutation in String
#### Core Idea
**Fixed-Length Sliding Window + Frequency Counting:** a permutation of `s1` is an anagram of length `k = len(s1)`. Slide a window of size `k` across `s2` and compare character frequencies.
#### Recommended Pattern
```python
class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        k, n = len(s1), len(s2)
        if k > n:
            return False

        count1 = [0] * 26
        count2 = [0] * 26

        for i in range(k):
            count1[ord(s1[i]) - ord("a")] += 1
            count2[ord(s2[i]) - ord("a")] += 1

        if count1 == count2:
            return True

        for right in range(k, n):
            count2[ord(s2[right]) - ord("a")] += 1
            count2[ord(s2[right - k]) - ord("a")] -= 1
            if count1 == count2:
                return True

        return False
```
#### Mistakes to Remember
- Only resetting the window on characters not in `s1` fails when a valid character appears too many times (e.g., `s1 = "ab", s2 = "aab"` grows to `{'a': 2, 'b': 1}` and returns `False`). You must evict `s2[right - k]` once `right >= k`.
- Guard with `if len(s1) > len(s2): return False` up front.
- If using a plain `dict` instead of a 26-element list or `Counter`, delete keys whose count reaches `0` before comparing with `==`.
- Optional optimization: track a `matches` counter (0–26) to avoid even the `O(26)` list comparison each step.
#### Complexity
- Time: `O(n)` (since comparing length-26 arrays is `O(1)`); Space: `O(1)`.
#### Takeaway
"Permutation in substring" = fixed-size `len(s1)` sliding window + frequency array match.

---

### 424. Longest Repeating Character Replacement
#### Core Idea
**Variable-Length Sliding Window + Frequency Array:** a window is valid if `window_len - max_freq <= k`. Track the historical `max_freq` seen while expanding `right`—no need to decrement it when shrinking `left`, because only a strictly larger `max_freq` can yield a longer valid window.
#### Recommended Pattern
**Standard `while` Template:**
```python
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        count = [0] * 26
        max_freq = 0
        left = 0
        result = 0

        for right, ch in enumerate(s):
            idx = ord(ch) - ord("A")
            count[idx] += 1
            if count[idx] > max_freq:
                max_freq = count[idx]

            while right - left + 1 - max_freq > k:
                count[ord(s[left]) - ord("A")] -= 1
                left += 1

            result = max(result, right - left + 1)

        return result
```
*(Note: replacing `while` with `if` also works because `right - left + 1 - max_freq` can exceed `k` by at most 1 per step; the window simply slides at its maximum valid size, ending with `len(s) - left`.)*
#### Mistakes to Remember
- Watch the inequality direction: valid means `max_freq + k >= right - left + 1` (i.e., `right - left + 1 - max_freq <= k`), **not** `<=` when reversed. Writing it in physical form (`replacements_needed <= k`) prevents sign flips.
- Avoid using a Heap here: Python's `heapq` does not support efficient arbitrary updates/deletions without lazy deletion, whereas a 26-element array for `'A'`–`'Z'` is `O(1)` space and much simpler.
- Use `ord(ch) - ord("A")` for uppercase letters (not `"a"`).
- `len(heap)` would count distinct characters, not the total window length (`right - left + 1`).
#### Complexity
- Time: `O(n)`; Space: `O(1)`.
#### Takeaway
When searching for the **longest** valid window, `max_freq` only ever needs to increase—stale `max_freq` values never inflate the final answer.

---

### 27. Remove Element
#### Core Idea
**Fast & Slow Pointers:** overwrite valid elements (`num != val`) to the front in-place using a write pointer `left`. Since elements beyond `left` do not matter, no swaps or extra space are needed.
#### Recommended Pattern
**Overwrite (Standard):**
```python
class Solution:
    def removeElement(self, nums: list[int], val: int) -> int:
        left = 0
        for num in nums:
            if num != val:
                nums[left] = num
                left += 1
        return left
```
**Opposite-Direction Swap (Minimizes writes when `val` is rare):**
```python
class Solution:
    def removeElement(self, nums: list[int], val: int) -> int:
        left, right = 0, len(nums) - 1
        while left <= right:
            if nums[left] == val:
                nums[left] = nums[right]
                right -= 1
            else:
                left += 1
        return left
```
#### Mistakes to Remember
- Watch variable names: indexing `num[left]` instead of `nums[left]` raises `TypeError` when `num` is an element from `enumerate`.
- Return `left`, **not** `left + 1` — `left` starts at `0` and increments once per kept element, so it already equals the count of valid elements (and handles `nums = []` correctly).
- No swap (`temp`) is needed here because trailing values are ignored; when swapping is needed, use `a, b = b, a`.
- In the opposite-direction version, do **not** increment `left` after replacing `nums[left]` with `nums[right]`, because the swapped-in value may also equal `val`.
#### Complexity
- Time: `O(n)`; Space: `O(1)`.
#### Takeaway
When trailing elements do not matter, overwrite at `left` instead of swapping; `left` itself is the new length.

---

### 977. Squares of a Sorted Array
#### Core Idea
**Opposite-Direction Two Pointers:** squaring a sorted array with negatives produces a U-shaped sequence where the largest square is always at one of the two ends. Compare `nums[left]^2` and `nums[right]^2` and fill the result array from back to front.
#### Recommended Pattern
```python
class Solution:
    def sortedSquares(self, nums: list[int]) -> list[int]:
        n = len(nums)
        result = [0] * n
        left, right = 0, n - 1

        for pos in range(n - 1, -1, -1):
            left_sq = nums[left] * nums[left]
            right_sq = nums[right] * nums[right]
            if left_sq > right_sq:
                result[pos] = left_sq
                left += 1
            else:
                result[pos] = right_sq
                right -= 1

        return result
```
#### Mistakes to Remember
- Squaring in-place and calling `nums.sort()` is `O(n log n)` and ignores the **sorted** property (plus modifies the input).
- If using a `while` loop, use `left <= right` (not `<`) so the middle element is not skipped; `for pos in range(n - 1, -1, -1)` avoids this edge case automatically.
- Pre-allocating `[0] * n` avoids appending and reversing at the end.
#### Complexity
- Time: `O(n)`; Space: `O(1)` auxiliary space (`O(n)` including the output array).
#### Takeaway
Sorted array with largest values at both ends → converge inward with two pointers and write results from the back.

---

### 438. Find All Anagrams in a String
#### Core Idea
**Fixed-Length Sliding Window + Frequency Counting:** sister problem to LC 567. Maintain a window of length `k = len(p)` over `s` using two 26-element frequency arrays and collect every starting index where the counts match.
#### Recommended Pattern
```python
class Solution:
    def findAnagrams(self, s: str, p: str) -> list[int]:
        n, k = len(s), len(p)
        if n < k:
            return []

        s_count = [0] * 26
        p_count = [0] * 26
        result = []

        for i in range(k):
            s_count[ord(s[i]) - ord("a")] += 1
            p_count[ord(p[i]) - ord("a")] += 1

        if s_count == p_count:
            result.append(0)

        for left in range(1, n - k + 1):
            s_count[ord(s[left + k - 1]) - ord("a")] += 1
            s_count[ord(s[left - 1]) - ord("a")] -= 1
            if s_count == p_count:
                result.append(left)

        return result
```
#### Mistakes to Remember
- Guard with `if len(s) < len(p): return []` up front.
- Cache `n, k = len(s), len(p)` and use descriptive names (`s_count`, `p_count`, `left`) for readability.
- Iterating by `left` (`range(1, n - k + 1)`) lets you append `left` directly; iterating by `right` (`range(k, n)`) appends `right - k + 1`.
- Optional optimization: track a `matches` counter (0–26) to avoid comparing the full length-26 arrays on every step.
#### Complexity
- Time: `O(n)` (comparing length-26 arrays is `O(1)`); Space: `O(1)` auxiliary space (excluding output).
#### Takeaway
Fixed-size window + 26-letter frequency array: add incoming char, remove outgoing char, compare, and record the start index.

---

### 1004. Max Consecutive Ones III
#### Core Idea
**Variable-Length Sliding Window (Longest):** equivalent to finding the longest subarray containing at most `k` zeros. Expand `right`, always adding `nums[right]` to the window first; while `zeros > k`, shrink `left`; then update `max_len`.
#### Recommended Pattern
**Standard `while` Template:**
```python
class Solution:
    def longestOnes(self, nums: list[int], k: int) -> int:
        zeros = 0
        left = 0
        max_len = 0

        for right, num in enumerate(nums):
            if num == 0:
                zeros += 1

            while zeros > k:
                if nums[left] == 0:
                    zeros -= 1
                left += 1

            max_len = max(max_len, right - left + 1)

        return max_len
```
*(Note: replacing `while` with `if` also works to slide the window at its maximum valid size, returning `len(nums) - left` at the end—just like LC 424.)*
#### Mistakes to Remember
- **Always add `nums[right]` first** before deciding to shrink `left`. Using `if/elif/else` to evict `nums[left]` without adding the incoming `0` desyncs the counter (e.g., `nums = [1, 1, 0, 1, 1], k = 0` returns `3` instead of `2`).
- Only one integer `zeros` is needed (no `count = [0, 0]` array), and window length is always `right - left + 1`.
#### Complexity
- Time: `O(n)`; Space: `O(1)`.
#### Takeaway
In every sliding window step: unconditionally admit `right`, restore validity by moving `left`, then update the answer.

---

### 75. Sort Colors
#### Core Idea
**Three Pointers (Dutch National Flag):** partition the array into four regions in a single pass using `low` (next slot for `0`), `mid` (current element), and `high` (next slot for `2`).
- `[0, low - 1]` → all `0`s
- `[low, mid - 1]` → all `1`s
- `[mid, high]` → unexplored
- `[high + 1, n - 1]` → all `2`s
#### Recommended Pattern
```python
class Solution:
    def sortColors(self, nums: list[int]) -> None:
        low = mid = 0
        high = len(nums) - 1

        while mid <= high:
            if nums[mid] == 0:
                nums[low], nums[mid] = nums[mid], nums[low]
                low += 1
                mid += 1
            elif nums[mid] == 1:
                mid += 1
            else:
                nums[high], nums[mid] = nums[mid], nums[high]
                high -= 1
```
#### Mistakes to Remember
- Use **`elif`**, not a second independent `if`, for `nums[mid] == 1`. After handling `0` and incrementing `mid`, falling through to a second `if` can raise `IndexError` (e.g., `[0]`) or misclassify a following `0` into the `else` branch (e.g., `[0, 0, 2, 1]`).
- When swapping with `low` (`0`), advance **both** `low` and `mid` (the swapped-in value is already inspected). When swapping with `high` (`2`), decrement **only** `high` (the swapped-in value is unexplored).
- Loop condition must be `mid <= high` so the element at `mid == high` is still inspected.
- Drop C/Java parentheses in `while mid <= high:`.
#### Complexity
- Time: `O(n)` (single pass); Space: `O(1)`.
#### Takeaway
When an array has only 3 distinct values, use the Dutch National Flag three-pointer partition for a one-pass, `O(1)`-space sort.
