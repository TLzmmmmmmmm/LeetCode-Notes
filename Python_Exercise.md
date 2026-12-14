# 17. Letter Combinations of a Phone Number

## Core Idea

Use **Backtracking (DFS)** to generate all possible letter combinations.

For each digit, choose one letter, recursively process the next digit, and save the combination when all digits have been processed.

```python
def backtrack(index, path):
    if index == len(available):
        output.append(path)
        return

    for letter in available[index]:
        backtrack(index + 1, path + letter)
```

- `index`: current digit position
- `path`: letters selected so far
- **Base case:** `index == len(available)` means a complete combination has been formed
- `path + letter` creates a new string without modifying the original path

## Recommended Pattern

```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []

        letters = [
            "abc", "def", "ghi", "jkl",
            "mno", "pqrs", "tuv", "wxyz"
        ]

        available = [
            letters[int(number) - 2]
            for number in digits
        ]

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

- Python uses `len(array)`, not `array.length()`
- `digits.split()` splits by whitespace, not individual characters; directly iterate over the string
- `"abc".split()` returns `["abc"]`, not `["a", "b", "c"]`
- Use `int(number)`, not `(int)number`
- The base case is `index == len(available)`, not `>`
- Use `path + letter` instead of `path += letter` to avoid accumulating letters across sibling branches
- Nested functions can access enclosing variables (`available`, `output`) through Python's **LEGB scope rule**
- `output.append(path)` modifies the existing list and does not require `nonlocal`
- In the iterative approach, initialize `output = [""]`, not `[]`, to provide an initial empty combination

## Complexity

Let `n` be the number of digits. Each digit has at most 4 possible letters.

- Time: `O(n * 4^n)` — generate up to `4^n` combinations, each of length `n`
- Space: `O(n * 4^n)` including the output

## Takeaway

> Backtracking = Choose → Recurse → Return → Try the next choice.
>
> Use DFS to explore all combinations, stop when the path is complete, and keep recursive branches independent.

---

# 217. Contains Duplicate

## Core Idea

Use a **Hash Set** to record the elements that have already been visited.

If an element is already in the set, a duplicate has been found. Otherwise, insert the element and continue.

```python
visited = set()

for num in nums:
    if num in visited:
        return True
    visited.add(num)
```

- A set stores unique elements and supports average `O(1)` membership checks.
- Unlike a list indexed by value, a set can handle negative numbers and large integers without allocating unused positions.

## Recommended Pattern

```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        visited = set()

        for num in nums:
            if num in visited:
                return True
            visited.add(num)

        return False
```

**Alternative: Set conversion**

```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        return len(set(nums)) != len(nums)
```

`set(nums)` removes duplicate elements. If its size is smaller than the original list, a duplicate exists.

## Mistakes to Remember

- `len(nums)` returns an integer and is not iterable. Use `range(len(nums))` instead.
- Initialize a list of zeros with `[0] * len(nums)` or `[0 for _ in range(len(nums))]`.
- `visited[num]` is unsafe when `num` is not a valid list index; negative indices may also refer to unrelated positions.
- Python uses `True` and `False`, not `true` and `false`.
- Return `True` when a duplicate is found, not when all elements are distinct.
- Use `set()` for an empty set; `{}` creates an empty dictionary.
- Use `visited.add(num)` to insert and `num in visited` to check membership.

## Complexity

Let `n` be the number of elements.

- Time: `O(n)` on average for both approaches
- Space: `O(n)` in the worst case for the set

The first approach can terminate early when it finds a duplicate.

## Takeaway

> Hash Set = Record existence → Check membership in average O(1) time.
>
> Use a set when only the existence of an element matters, not its frequency or index.

---

# 242. Valid Anagram

## Core Idea

Use a **Hash Map** to count character frequencies.

Two strings are anagrams if and only if every character appears the same number of times in both strings.

For example, `"aab"` and `"abb"` have the same set of characters, but different frequencies. A set alone cannot distinguish them.

```python
counts = {}

for char in t:
    counts[char] = counts.get(char, 0) + 1
```

- Key: character
- Value: number of occurrences
- Subtract one from the corresponding count for each character in `s`.
- If a character is missing or its remaining count is zero, the strings are not anagrams.

## Recommended Pattern

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False

        counts = {}

        for char in t:
            counts[char] = counts.get(char, 0) + 1

        for char in s:
            if char not in counts or counts[char] == 0:
                return False
            counts[char] -= 1

        return True
```

Because the strings have equal lengths, consuming one available character per iteration guarantees that all counts are zero at the end.

**Alternative: Counter**

```python
from collections import Counter

class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        return Counter(s) == Counter(t)
```

`Counter` is a subclass of `dict` designed for frequency counting.

```python
c = Counter("aab")
c["a"]                    # 2
c["z"]                    # 0 (does not insert the key)
dict(c)                   # {'a': 2, 'b': 1}
```

## Mistakes to Remember

- A set records existence, not frequency. Equal lengths and equal sets do not imply anagrams.
- An ordinary dictionary raises `KeyError` when accessing a missing key with `d[key]`.
- `d.get(key, 0)` returns the default value if the key is missing; it does not insert the key.
- `d[key] = d.get(key, 0) + 1` creates or updates the key through assignment.
- `d.setdefault(key, 0)` inserts the default value if the key is missing, unlike `get()`.
- `Counter` returns zero for missing keys, so `c[key] += 1` works without manual initialization.

## Complexity

Let `n` and `m` be the lengths of the strings and `a` be the alphabet size.

- Time: `O(n + m)` on average for either approach (the manual approach rejects unequal lengths immediately)
- Space: `O(a)` for frequency counts; `O(1)` for the fixed 26-letter alphabet

## Takeaway

> Hash Map = Record an element and its associated information.
>
> Use frequency counting when repeated occurrences matter. A Hash Set loses multiplicity information.

---

# 1. Two Sum

## Core Idea

Use a **Hash Map** to store previously visited numbers and their indices.

Instead of checking every pair, rewrite the equation:

`nums[i] + nums[j] = target` → `nums[j] = target - nums[i]`

For each number, compute its complement and check whether the complement has already been visited.

```python
complement = target - num

if complement in visited:
    return [visited[complement], i]

visited[num] = i
```

- Key: number
- Value: index of that number
- Check for the complement before inserting the current number to avoid using the same index twice.

## Recommended Pattern

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        visited = {}

        for i, num in enumerate(nums):
            complement = target - num

            if complement in visited:
                return [visited[complement], i]

            visited[num] = i
```

For `nums = [3, 2, 4, 7]` and `target = 6`, the map stores `{3: 0, 2: 1}` before processing `4`. Its complement `2` is already present, so the answer is `[1, 2]`.

## Mistakes to Remember

- The original nested-loop solution is correct, but takes `O(n^2)` time in the worst case.
- `range(i + 1, n, 1)` can be simplified to `range(i + 1, n)` because the default step is 1.
- `enumerate(nums)` yields `(index, value)` pairs, avoiding manual indexing.
- Store the original indices, not just the numbers, because the problem asks for indices.
- Always check the complement before inserting the current element. For `[3, 3]` and target `6`, inserting first can incorrectly return `[0, 0]`.
- The problem guarantees exactly one valid answer, so no fallback return is required for valid input.

## Complexity

Let `n` be the number of elements.

| Approach | Time | Auxiliary Space |
| --- | --- | --- |
| Brute Force | `O(n^2)` | `O(1)` |
| Hash Map | `O(n)` on average | `O(n)` |

## Takeaway

> Space-Time Tradeoff = Store previous information to avoid repeated searches.
>
> When a nested loop searches for a specific complement, consider replacing the inner search with a Hash Map lookup.

---

# 49. Group Anagrams

## Core Idea

Use a **Hash Map with a Canonical Representation** to group strings without comparing every pair.

Anagrams have the same sorted characters and the same character frequencies. Either representation can be used as a key.

```text
eat → aet → [eat, tea, ate]
tea → aet
ate → aet

tan → ant → [tan, nat]
nat → ant

bat → abt → [bat]
```

- Key: a canonical representation of the string
- Value: list of original strings belonging to that group
- A canonical representation must be identical for anagrams and different for non-anagrams.

## Recommended Pattern

**Approach 1: Hash Map + Sorting**

```python
from collections import defaultdict

class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups = defaultdict(list)

        for s in strs:
            key = "".join(sorted(s))
            groups[key].append(s)

        return list(groups.values())
```

`sorted(s)` returns a sorted list of characters. `"".join(...)` converts it into a hashable string.

`tuple(sorted(s))` is also a valid key, though it is not necessarily faster or more memory-efficient.

**Approach 2: Hash Map + Character Counting (Optimal asymptotic time)**

Because the input contains only 26 lowercase English letters, use a fixed-length frequency array instead of sorting.

```python
from collections import defaultdict

class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups = defaultdict(list)

        for s in strs:
            count = [0] * 26

            for char in s:
                count[ord(char) - ord('a')] += 1

            key = tuple(count)
            groups[key].append(s)

        return list(groups.values())
```

- `ord(char) - ord('a')` maps `a` through `z` to indices `0` through `25`, equivalent to `char - 'a'` in C++.
- `tuple(count)` converts the frequency list to a hashable tuple of integers.
- Anagrams always produce identical frequency tuples.

**Approach 3: Counter + Frozenset**

```python
from collections import Counter, defaultdict

class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups = defaultdict(list)

        for s in strs:
            key = frozenset(Counter(s).items())
            groups[key].append(s)

        return list(groups.values())
```

`frozenset` is an immutable, hashable set when its elements are hashable. Unlike a tuple of unsorted items, it ignores the order of the character-frequency pairs. This approach also works for a non-fixed alphabet.

## Mistakes to Remember

- The original `visited` + pairwise `Counter` comparison is logically correct, but can cause TLE because it performs quadratic comparisons and repeatedly counts characters.
- Precomputing all counters removes repeated counting but does not eliminate the quadratic comparison step.
- `sorted(s)` returns a list, not a string. Use `"".join(sorted(s))` or `tuple(sorted(s))` for a dictionary key.
- Lists, dictionaries, sets and `Counter` objects are not hashable and cannot be dictionary keys.
- A tuple is hashable only when all its elements are hashable.
- Do not use `tuple(Counter(s).items())` directly: character insertion order may differ between anagrams. Use a `frozenset` or sort the items first.
- `defaultdict(list)` automatically creates an empty list when a missing key is accessed using `groups[key]`.
- `groups.values()` returns a view, not a list. Use `list(groups.values())` for the required return type.
- Better asymptotic complexity does not guarantee a better LeetCode runtime. CPython's built-in sorting and string operations can be faster for short strings than a Python-level character-counting loop.

## Complexity

Let `n` be the number of strings, `k` the maximum string length, `L` the total number of characters and `g` the number of distinct anagram groups.

| Approach | Time (average hash operations) | Auxiliary Space (excluding output) |
| --- | --- | --- |
| Pairwise Counter comparison | `O(n^2 * (k + 1))` | `O(n + k)` |
| Hash Map + Sorting | `O(n + L log(k + 1))` | `O(g * (k + 1) + k)` |
| Hash Map + Character Counting | `O(n + L)` | `O(26 * g + 26)` |
| Counter + Frozenset | `O(n + L)` | `O(g * (min(k, 26) + 1) + min(k, 26))` for lowercase English letters |

The counting approach is commonly written as `O(nk)` time for nonempty strings, or more precisely `O(n + L)`, which also accounts for empty strings. Its auxiliary space is `O(n)` in the worst case because the alphabet size is fixed. The returned groups contain `O(n)` string references; the input strings themselves are not copied.

## Takeaway

> Canonical Representation = Transform equivalent objects into identical hashable keys.
>
> Replace pairwise comparisons with Hash Map grouping whenever a suitable canonical key exists.

---

# 347. Top K Frequent Elements

## Core Idea

Use a **Counter** to compute frequencies, then maintain a **Min Heap of size k** containing the most frequent elements seen so far.

Store each heap entry as `(frequency, number)` so the heap is ordered primarily by frequency.

```python
for num, freq in counts.items():
    if len(heap) < k:
        heapq.heappush(heap, (freq, num))
    elif freq > heap[0][0]:
        heapq.heapreplace(heap, (freq, num))
```

- The heap root is the least frequent element among the current candidates.
- When a more frequent element arrives, replace the root.
- A Min Heap is appropriate because the least frequent retained element is the one that should be removed.

## Recommended Pattern

**Approach 1: Counter + Min Heap**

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
            elif freq > heap[0][0]:
                heapq.heapreplace(heap, (freq, num))

        return [num for freq, num in heap]
```

The replacement condition can also be simplified using `heappushpop()`:

```python
for num, freq in counts.items():
    if len(heap) < k:
        heapq.heappush(heap, (freq, num))
    else:
        heapq.heappushpop(heap, (freq, num))
```

`heappushpop()` keeps the larger entries and removes the smallest entry, so the heap never exceeds size `k` after the operation.

**Approach 2: Counter + Bucket Sort (Optimal asymptotic time)**

For an input of length `n`, no number can occur more than `n` times. Use the frequency directly as a bucket index.

```python
from collections import Counter

class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        counts = Counter(nums)
        buckets = [[] for _ in range(len(nums) + 1)]

        for num, freq in counts.items():
            buckets[freq].append(num)

        result = []

        for freq in range(len(nums), 0, -1):
            for num in buckets[freq]:
                result.append(num)

                if len(result) == k:
                    return result
```

For `nums = [1, 1, 1, 2, 2, 3]`, bucket 3 contains `[1]`, bucket 2 contains `[2]`, and bucket 1 contains `[3]`. Traverse from the highest frequency to the lowest until `k` numbers have been collected.

## Mistakes to Remember

- Iterating directly over a `Counter` yields its keys (the original numbers), not their frequencies.
- Storing only `num` in a heap orders entries by numerical value instead of frequency. Store `(freq, num)`.
- Python compares tuples lexicographically: frequency first, then number if frequencies are equal.
- `heap[0]` is the entire root tuple; `heap[0][0]` is its frequency and `heap[0][1]` is its number.
- Do not compare a frequency to a number; compare `freq` with `heap[0][0]`.
- Return the original numbers, not the `(frequency, number)` tuples.
- `heapq` is a Min Heap by default; the underlying list is not fully sorted.
- `heapreplace()` always removes the existing root and inserts the new entry. Only call it when the new entry should be retained.
- `heappushpop()` removes the smallest of the new entry and the existing heap entries.
- `buckets = [[] for _ in range(n + 1)]` creates independent lists. Do not use `[[]] * (n + 1)`, which makes all buckets reference the same list.
- `counts.items()` returns a dynamic `dict_items` view of `(key, value)` tuples, not a list.

```python
c = Counter([1, 1, 1, 2, 2, 3])
list(c.keys())          # [1, 2, 3]
list(c.values())        # [3, 2, 1]
list(c.items())         # [(1, 3), (2, 2), (3, 1)]

for num, freq in c.items():
    print(num, freq)    # Tuple unpacking
```

Useful heap operations (let `h` be the heap size):

| Operation | Purpose | Time |
| --- | --- | --- |
| `heapq.heappush(heap, x)` | Insert an entry | `O(log(h + 1))` |
| `heapq.heappop(heap)` | Remove and return the minimum | `O(log(h + 1))` |
| `heapq.heapreplace(heap, x)` | Remove the root, then insert x | `O(log(h + 1))` |
| `heapq.heappushpop(heap, x)` | Insert x, then remove the minimum | `O(log(h + 1))` worst case |
| `heap[0]` | Access the minimum | `O(1)` |
| `heapq.heapify(heap)` | Build a heap in place | `O(h)` |

## Complexity

Let `n` be the number of input elements, `m` the number of distinct elements and `k` the number of requested elements.

| Approach | Time (average hash operations) | Auxiliary Space |
| --- | --- | --- |
| Counter + Sorting | `O(n + m log(m + 1))` | `O(m)` |
| Counter + Min Heap | `O(n + m log(k + 1))` | `O(m + k)` |
| Counter + Bucket Sort | `O(n)` | `O(n)` |

Bucket Sort achieves linear time because every distinct element is inserted into one bucket and the total number of buckets is bounded by `n + 1`. The Min Heap approach can use less auxiliary space when the number of distinct elements is small relative to the input length.

## Takeaway

> Top K = Maintain the best k candidates and efficiently remove the weakest candidate.
>
> Use a size-k Min Heap for general Top K problems. When priorities are bounded integers, consider Bucket Sort to eliminate logarithmic heap operations.
