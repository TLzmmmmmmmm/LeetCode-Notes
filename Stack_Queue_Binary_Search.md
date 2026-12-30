### 232. Implement Queue using Stacks
#### Core Idea
**Two Stacks (Lazy Transfer):** separate responsibilities into `in_stack` (for `push`) and `out_stack` (for `pop`/`peek`). Only pour all elements from `in_stack` into `out_stack` when `out_stack` is empty, reversing the order into FIFO.
#### Recommended Pattern
```python
class MyQueue:

    def __init__(self):
        self.in_stack = []
        self.out_stack = []

    def push(self, x: int) -> None:
        self.in_stack.append(x)

    def pop(self) -> int:
        self.peek()
        return self.out_stack.pop()

    def peek(self) -> int:
        if not self.out_stack:
            while self.in_stack:
                self.out_stack.append(self.in_stack.pop())
        return self.out_stack[-1]

    def empty(self) -> bool:
        return not self.in_stack and not self.out_stack
```
#### Mistakes to Remember
- Transferring eagerly on every `push` works but makes `push` `O(n)` instead of amortized `O(1)`.
- **Only** transfer from `in_stack` to `out_stack` when `out_stack` is completely empty; otherwise newer elements get placed on top of older ones.
- Use `not self.in_stack` instead of `len(self.in_stack) == 0` for idiomatic Python emptiness checks.
- Reuse `self.peek()` inside `pop()` to avoid duplicating the transfer logic.
#### Complexity
- Time: `O(1)` amortized for all operations (each element is pushed and popped at most twice across both stacks); Space: `O(n)`.
#### Takeaway
Lazy transfer between an input stack and an output stack yields amortized `O(1)` queue operations.

---

### 155. Min Stack
#### Core Idea
**Auxiliary Stack (Space-Time Tradeoff):** store a parallel snapshot of the minimum value seen so far at each stack depth. When the main stack pops, the minimum stack pops in sync, restoring the previous minimum in `O(1)`.
#### Recommended Pattern
**Synchronized Two Stacks:**
```python
class MinStack:

    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val: int) -> None:
        self.stack.append(val)
        if not self.min_stack:
            self.min_stack.append(val)
        else:
            self.min_stack.append(min(val, self.min_stack[-1]))

    def pop(self) -> None:
        self.stack.pop()
        self.min_stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMin(self) -> int:
        return self.min_stack[-1]
```
**Single Stack of Tuples:**
```python
class MinStack:

    def __init__(self):
        self.stack = []

    def push(self, val: int) -> None:
        cur_min = val if not self.stack else min(val, self.stack[-1][1])
        self.stack.append((val, cur_min))

    def pop(self) -> None:
        self.stack.pop()

    def top(self) -> int:
        return self.stack[-1][0]

    def getMin(self) -> int:
        return self.stack[-1][1]
```
#### Mistakes to Remember
- Scanning the stack inside `getMin()` is `O(n)` per call and causes TLE (`O(n^2)` total).
- A single `min_val` variable cannot recover the next smallest element after popping the current minimum.
- If using an *unsynchronized* `min_stack` (only pushing new minimums), use `val <= self.min_stack[-1]` (not `<`) so duplicate minimums are not prematurely lost.
- Prefer `float("inf")` or explicit `from math import inf` over bare `inf` in standard Python interviews.
#### Complexity
- Time: `O(1)` for all operations; Space: `O(n)`.
#### Takeaway
When a stack needs `O(1)` historical queries (like `getMin`), save the running state alongside each pushed element.

---

### 150. Evaluate Reverse Polish Notation
#### Core Idea
**Stack for Postfix Evaluation:** push integers onto the stack. When encountering an operator, pop the top two values (`n2` first, then `n1`), apply `n1 op n2`, and push the integer result back.
#### Recommended Pattern
```python
class Solution:
    def evalRPN(self, tokens: list[str]) -> int:
        stack = []
        ops = {"+", "-", "*", "/"}

        for t in tokens:
            if t in ops:
                n2 = stack.pop()
                n1 = stack.pop()
                if t == "+":
                    stack.append(n1 + n2)
                elif t == "-":
                    stack.append(n1 - n2)
                elif t == "*":
                    stack.append(n1 * n2)
                else:
                    stack.append(int(n1 / n2))
            else:
                stack.append(int(t))

        return stack[-1]
```
#### Mistakes to Remember
- **Python division:** `//` performs **floor division** (e.g., `-7 // 2 == -4`, `6 // -132 == -1`), whereas RPN requires **truncation toward zero** — use `int(n1 / n2)`.
- Check `t in ops` instead of `t.isdigit()`, because `isdigit()` returns `False` for negative strings like `"-11"`.
- Pop order matters for `-` and `/`: the first popped element is the **right** operand (`n2`), the second is the **left** operand (`n1`).
- Keep stack element types uniform: convert to `int` when **pushing** instead of mixing `str`, `int`, and `float`.
#### Complexity
- Time: `O(n)`; Space: `O(n)`.
#### Takeaway
For postfix expressions, store uniform integers on the stack, pop `n2` then `n1`, and use `int(a / b)` for truncation toward zero in Python.

---

### 739. Daily Temperatures
#### Core Idea
**Monotonic Decreasing Stack:** traverse left to right, storing **indices** of days still waiting for a warmer temperature. Whenever the current temperature exceeds the stack top's temperature, pop and record the day difference `i - prev`.
#### Recommended Pattern
```python
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
        stack = []
        res = [0] * len(temperatures)

        for i, temp in enumerate(temperatures):
            while stack and temperatures[stack[-1]] < temp:
                prev = stack.pop()
                res[prev] = i - prev
            stack.append(i)

        return res
```
#### Mistakes to Remember
- Store **indices**, not temperatures, so you can both index into `res[prev]` and compute the distance `i - prev`.
- Combine the emptiness guard and comparison into `while stack and temperatures[stack[-1]] < temp:` instead of nesting `if ... else: break`.
- Use strict `<` (not `<=`) since the target day must be strictly warmer.
- Pre-initialize `res = [0] * len(temperatures)` so unresolved indices left in the stack default to `0`.
#### Complexity
- Time: `O(n)` (each index is pushed and popped at most once); Space: `O(n)`.
#### Takeaway
"Next greater element" → monotonic decreasing stack storing indices; each element enters and leaves the stack at most once.

---

### 394. Decode String
#### Core Idea
**Stack for Nested Context:** maintain the current string `cur_str` and current multiplier `cur_num`. On `[`, push `(cur_str, cur_num)` onto the stack and reset both; on `]`, pop `(prev_str, k)` and set `cur_str = prev_str + cur_str * k`.
#### Recommended Pattern
```python
class Solution:
    def decodeString(self, s: str) -> str:
        cur_str = ""
        cur_num = 0
        stack = []

        for c in s:
            if c.isdigit():
                cur_num = cur_num * 10 + int(c)
            elif c == "[":
                stack.append((cur_str, cur_num))
                cur_str = ""
                cur_num = 0
            elif c == "]":
                prev_str, k = stack.pop()
                cur_str = prev_str + cur_str * k
            else:
                cur_str += c

        return cur_str
```
#### Mistakes to Remember
- **Variable shadowing:** avoid naming the stack `s` when the input parameter is `s: str`; it overwrites the input string with `[]` and returns `""`. Always name it `stack`.
- Multi-digit multipliers (e.g., `"12[a]"`) require `cur_num = cur_num * 10 + int(c)`, not `cur_num = int(c)`.
- Reset both `cur_str` and `cur_num` right after pushing them on `[`.
- Keep concatenation order `prev_str + cur_str * k` (outer prefix first, repeated inner segment second).
#### Complexity
- Time: `O(n + M)`; Space: `O(n + M)`, where `n` is the input length and `M` is the decoded output length.
#### Takeaway
For nested structures, treat `[` as saving the current frame to a stack and `]` as popping and merging the inner result back into the outer frame.

---

### 704. Binary Search
#### Core Idea
**Standard Binary Search (Closed Interval `[low, high]`):** compare `nums[mid]` with `target` and discard the half that cannot contain `target`, including `mid` itself.
#### Recommended Pattern
```python
class Solution:
    def search(self, nums: list[int], target: int) -> int:
        low, high = 0, len(nums) - 1

        while low <= high:
            mid = (low + high) // 2
            if nums[mid] == target:
                return mid
            elif nums[mid] > target:
                high = mid - 1
            else:
                low = mid + 1

        return -1
```
#### Mistakes to Remember
- **Condition:** in a closed interval `[low, high]`, use `while low <= high:` (not `<`), otherwise the final single-element interval is skipped.
- **Shrink direction:** when `nums[mid] > target` in an ascending array, `target` is on the **left** (`high = mid - 1`), not the right.
- **Exclude `mid`:** once `nums[mid] != target`, always update with `mid - 1` and `mid + 1`; setting `low = mid` or `high = mid` causes an infinite loop when `low + 1 == high`.
#### Complexity
- Time: `O(log n)`; Space: `O(1)`.
#### Takeaway
Closed interval `[low, high]` pairs `while low <= high:` with `low = mid + 1` and `high = mid - 1`.

---

### 34. Find First and Last Position of Element in Sorted Array
#### Core Idea
**Two Binary Searches (Boundary Finding):** reuse the closed-interval template. When `nums[mid] == target`, record `ans = mid` instead of returning immediately, then keep shrinking left (`high = mid - 1`) for the first position or right (`low = mid + 1`) for the last position.
#### Recommended Pattern
```python
class Solution:
    def searchRange(self, nums: list[int], target: int) -> list[int]:
        def find_bound(is_left: bool) -> int:
            low, high = 0, len(nums) - 1
            ans = -1

            while low <= high:
                mid = (low + high) // 2
                if nums[mid] == target:
                    ans = mid
                    if is_left:
                        high = mid - 1
                    else:
                        low = mid + 1
                elif nums[mid] > target:
                    high = mid - 1
                else:
                    low = mid + 1

            return ans

        left = find_bound(True)
        if left == -1:
            return [-1, -1]
        return [left, find_bound(False)]
```
#### Mistakes to Remember
- Expanding linearly outward from a single match degrades to `O(n)` when all elements equal `target`, violating the `O(log n)` requirement.
- When indexing neighbors in Python, always guard against `0` and `len(nums) - 1` — `nums[0 - 1]` wraps around to `nums[-1]` silently instead of stopping.
- Return `[-1, -1]` early if the left bound is `-1` to skip the second search.
#### Complexity
- Time: `O(log n)`; Space: `O(1)`.
#### Takeaway
To find the first or last occurrence, save `mid` as a candidate and keep binary searching in the target direction.

---

### 74. Search a 2D Matrix
#### Core Idea
**Virtual Flattening:** treat the sorted `m x n` matrix as a single sorted 1D array of length `m * n`. Map 1D index `mid` to 2D coordinates via `(mid // n, mid % n)` and run standard binary search.
#### Recommended Pattern
```python
class Solution:
    def searchMatrix(self, matrix: list[list[int]], target: int) -> bool:
        m, n = len(matrix), len(matrix[0])
        low, high = 0, m * n - 1

        while low <= high:
            mid = (low + high) // 2
            val = matrix[mid // n][mid % n]
            if val == target:
                return True
            elif val > target:
                high = mid - 1
            else:
                low = mid + 1

        return False
```
#### Mistakes to Remember
- Always divide and modulo by the **number of columns `n`** (not rows `m`): `row = mid // n`, `col = mid % n`.
- Avoid nesting two binary searches inside the same `while` loop; either flatten into one loop or run two separate sequential loops (find row, then find column).
- Watch out for unreachable `elif` branches after exhausting `==`, `>`, and `<`.
#### Complexity
- Time: `O(log(m * n))`; Space: `O(1)`.
#### Takeaway
When a 2D matrix is globally sorted row by row, map `mid` with `(mid // n, mid % n)` to reuse the exact 1D binary search template.

---

### 153. Find Minimum in Rotated Sorted Array
#### Core Idea
**Compare `mid` with `high`:** a rotated sorted array splits into two ascending slopes. Every element on the left slope is strictly greater than `nums[high]`. If `nums[mid] > nums[high]`, the minimum lies strictly to the right (`low = mid + 1`); otherwise `mid` itself could be the minimum (`high = mid`).
#### Recommended Pattern
```python
class Solution:
    def findMin(self, nums: list[int]) -> int:
        low, high = 0, len(nums) - 1

        while low < high:
            mid = (low + high) // 2
            if nums[mid] > nums[high]:
                low = mid + 1
            else:
                high = mid

        return nums[low]
```
#### Mistakes to Remember
- **Why `while low < high:` (no `=`):** because the `else` branch keeps `mid` (`high = mid`), using `low <= high` loops forever once `low == high` (since `nums[mid] > nums[high]` is always `False`, so `high` never changes).
- Do not compare `nums[mid]` with `nums[mid + 1]` — both slopes are ascending, and `mid + 1` can go out of bounds on a single-element array.
- Do not compare with `nums[low]`, because it fails on unrotated arrays like `[1, 2, 3, 4, 5]`.
- With `low < high` and floor division `mid = (low + high) // 2`, we always have `low <= mid < high`, so both branches strictly shrink the interval.
#### Complexity
- Time: `O(log n)`; Space: `O(1)`.
#### Takeaway
When `mid` must be retained as a valid candidate (`high = mid`), pair it with `while low < high:` and return `nums[low]` after the loop.

---

### 33. Search in Rotated Sorted Array
#### Core Idea
**Identify the Sorted Half:** splitting a rotated sorted array at `mid` guarantees that at least one side (`[low, mid]` or `[mid, high]`) is strictly sorted. Check whether `target` falls within the sorted half's bounds; if so, search inside it, otherwise search the other half.
#### Recommended Pattern
```python
class Solution:
    def search(self, nums: list[int], target: int) -> int:
        low, high = 0, len(nums) - 1

        while low <= high:
            mid = (low + high) // 2
            if nums[mid] == target:
                return mid
            elif nums[low] <= nums[mid]:
                if nums[low] <= target < nums[mid]:
                    high = mid - 1
                else:
                    low = mid + 1
            else:
                if nums[mid] < target <= nums[high]:
                    low = mid + 1
                else:
                    high = mid - 1

        return -1
```
#### Mistakes to Remember
- **Must use `<=` in `nums[low] <= nums[mid]`:** on a 2-element subarray like `[3, 1]` with `target = 1`, `low == mid == 0`. Using strict `<` misclassifies the right half as sorted and discards `1`.
- Exclude `mid` in the range checks (`nums[low] <= target < nums[mid]`, `nums[mid] < target <= nums[high]`) and use chained comparisons for clarity.
- Prefer descriptive pointer names (`low, high` or `left, right`) over `l, h` to avoid confusing `l` with `1`.
#### Complexity
- Time: `O(log n)`; Space: `O(1)`.
#### Takeaway
At each step, only make range decisions on the **guaranteed sorted half**; keep `<=` when checking `nums[low] <= nums[mid]`.
