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
