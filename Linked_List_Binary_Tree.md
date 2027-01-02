### 206. Reverse Linked List
#### Core Idea
**Iterative Pointer Reversal:** traverse the list with `prev` and `cur`. Before reversing `cur.next` to point backward to `prev`, save the rest of the list in `nxt = cur.next`.

#### Recommended Pattern
```python
class Solution:
    def reverseList(self, head: ListNode | None) -> ListNode | None:
        prev = None
        cur = head

        while cur:
            nxt = cur.next
            cur.next = prev
            prev = cur
            cur = nxt

        return prev
```

#### Mistakes to Remember
- Looping with `while n:` (where `n = head.next`) stops one step early and leaves the last node unreversed (returning only the tail node for any list of length `>= 2`).
- Use `while cur:` instead and save `nxt = cur.next` inside the loop; this naturally handles `[]` and `[1]` without explicit guards.
- When `while cur:` ends, `cur` is `None` and `prev` is the new head—return `prev`.
- Prefer `nxt` over `n` to avoid confusion with list length.

#### Complexity
- Time: `O(n)`; Space: `O(1)` (iterative). *(Recursive version uses `O(n)` call stack space.)*

#### Takeaway
Always save `nxt = cur.next` before rewiring pointers; `while cur:` + `return prev` is the cleanest reversal template.

---

### 21. Merge Two Sorted Lists
#### Core Idea
**Dummy Node + In-Place Splicing:** attach the smaller head of `list1` or `list2` to `cur.next` and advance both pointers. Once one list is exhausted, link the entire remainder of the other list directly.

#### Recommended Pattern
```python
class Solution:
    def mergeTwoLists(self, list1: ListNode | None, list2: ListNode | None) -> ListNode | None:
        dummy = ListNode()
        cur = dummy

        while list1 and list2:
            if list1.val <= list2.val:
                cur.next = list1
                list1 = list1.next
            else:
                cur.next = list2
                list2 = list2.next
            cur = cur.next

        cur.next = list1 or list2
        return dummy.next
```

#### Mistakes to Remember
- Creating new `ListNode(...)` objects costs `O(m + n)` extra space; splice existing nodes (`cur.next = list1`) for `O(1)` space unless asked not to mutate inputs.
- Replace the two trailing `while` loops with a single `cur.next = list1 or list2`.
- **Do not initialize `cur = dummy.next`:** in Python, reassigning `cur = ...` only rebinds the local variable and does **not** mutate `dummy.next`. Always stand on the previous node (`cur = dummy`) and mutate via `cur.next = ...`.
- Hoist `cur = cur.next` outside the `if/else` to avoid duplication.

#### Complexity
- Time: `O(m + n)` worst case (`O(min(m, n))` when lengths differ greatly); Space: `O(1)`.

#### Takeaway
Use a `dummy` node whenever the head may change, and always link nodes by mutating `.next` rather than reassigning a detached variable.

---

### 141. Linked List Cycle
#### Core Idea
**Fast & Slow Pointers (Floyd's Cycle Detection):** move `slow` by 1 step and `fast` by 2 steps. If a cycle exists, `fast` gains 1 step per iteration inside the cycle and must meet `slow`; otherwise `fast` reaches `None`.

#### Recommended Pattern
```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        slow = fast = head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow is fast:
                return True

        return False
```

#### Mistakes to Remember
- Starting both `slow` and `fast` at `head` eliminates separate edge-case checks for `[]` and `[1]`, and aligns with the math for **LC 142** (finding the cycle entry).
- Guard with `while fast and fast.next:` before accessing `fast.next.next` to avoid `AttributeError` on `None`.
- Use `is` (identity) when checking if two pointers reference the exact same node object.
- `Optional[ListNode]` is equivalent to `ListNode | None` (reminder to handle empty lists).

#### Complexity
- Time: `O(n)`; Space: `O(1)`.

#### Takeaway
`slow = fast = head` with `while fast and fast.next:` is the cleanest and safest cycle-detection template.

---

### 19. Remove Nth Node From End of List
#### Core Idea
**Dummy Node + Fixed-Gap Two Pointers (One-Pass):** start `slow` and `fast` at `dummy = ListNode(0, head)`. Advance `fast` by `n` steps first, then move both together until `fast.next` is `None`. `slow` lands directly on the **predecessor** of the target node.

#### Recommended Pattern
```python
class Solution:
    def removeNthFromEnd(self, head: ListNode | None, n: int) -> ListNode | None:
        dummy = ListNode(0, head)
        slow = fast = dummy

        for _ in range(n):
            fast = fast.next

        while fast.next:
            slow = slow.next
            fast = fast.next

        slow.next = slow.next.next
        return dummy.next
```

#### Mistakes to Remember
- A two-pass solution (count length, then walk to `length - n`) works in `O(L)` time and `O(1)` space, but interviewers typically ask for the **one-pass** two-pointer version as a follow-up.
- Using `dummy` before `head` handles removing the original head node (and single-node lists like `[1], n = 1`) without special cases.
- When writing a length-counting loop, start with `length = 0` and `cur = head` instead of `length = 1` and `cur = head.next` so empty lists never crash.

#### Complexity
- Time: `O(L)` (single pass); Space: `O(1)`.

#### Takeaway
To delete a node in a singly linked list, stop at its **predecessor** and rewire `slow.next = slow.next.next`; use a `dummy` node so even the head has a predecessor.

---

### 2. Add Two Numbers
#### Core Idea
**Dummy Node + Elementary Addition:** walk through `l1` and `l2` simultaneously (since digits are stored in reverse order), tracking `carry`. Combining everything into a single `while l1 or l2 or carry:` loop handles unequal lengths and a final leftover carry cleanly.

#### Recommended Pattern
```python
class Solution:
    def addTwoNumbers(self, l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
        dummy = ListNode()
        cur = dummy
        carry = 0

        while l1 or l2 or carry:
            v1 = l1.val if l1 else 0
            v2 = l2.val if l2 else 0

            carry, digit = divmod(v1 + v2 + carry, 10)
            cur.next = ListNode(digit)
            cur = cur.next

            l1 = l1.next if l1 else None
            l2 = l2.next if l2 else None

        return dummy.next
```

#### Mistakes to Remember
- Using three separate `while` loops plus `if carry != 0:` works, but merges cleanly into one `while l1 or l2 or carry:` loop by treating exhausted lists as `0`.
- `divmod(total, 10)` computes `(total // 10, total % 10)` in one step.
- Never forget the final carry (e.g., `99 + 1 = 100`).

#### Complexity
- Time: `O(max(m, n))`; Space: `O(1)` auxiliary space (`O(max(m, n))` including the output list).

#### Takeaway
`while l1 or l2 or carry:` is the cleanest template for linked-list addition—no duplicated loops and no missed trailing carry.

---

### 143. Reorder List
#### Core Idea
**Three-Step In-Place Composition:** do not reverse the entire list (which destroys forward pointers). Instead:
1. Find the middle node with fast/slow pointers and **split** the list (`slow.next = None`).
2. **Reverse** only the second half.
3. **Merge** the two halves alternately.

#### Recommended Pattern
```python
class Solution:
    def reorderList(self, head: ListNode | None) -> None:
        if not head or not head.next:
            return

        # 1. Find middle and split
        slow = fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        second = slow.next
        slow.next = None

        # 2. Reverse second half
        prev = None
        cur = second
        while cur:
            nxt = cur.next
            cur.next = prev
            prev = cur
            cur = nxt

        # 3. Merge alternately
        first, second = head, prev
        while second:
            tmp1, tmp2 = first.next, second.next
            first.next = second
            second.next = tmp1
            first, second = tmp1, tmp2
```

#### Mistakes to Remember
- **Always use the standard `while cur:` reversal template** (`prev = None, cur = second`). Initializing `cur = temp.next` / `nxt = cur.next` crashes on short lists (`[1, 2]`, `[1, 2, 3]`) and drops the tail node.
- **Do not reuse `fast` as the reversed-half head:** on `[1, 2]`, `second` is empty while `fast` still points to `2` (or `None` on even-length lists with `while fast and fast.next:`). Always merge using `prev`.
- **Advance both pointers properly:** during merging, set `first = tmp1` (not `tmp1.next`, which skips a node and can crash on `None`).
- Remember to sever the first half (`slow.next = None`) to avoid creating a cycle.
- Note: `while fast and fast.next:` guarantees the right `slow` position, but leaves `fast` at `None` on even-length lists. If you ever need `fast` to stop on the actual tail node, use `while fast.next:` with an inner check.

#### Complexity
- Time: `O(n)`; Space: `O(1)`.

#### Takeaway
LC 143 is just three classic templates glued together: find middle + LC 206 reverse + alternating merge.

---

### 138. Copy List with Random Pointer
#### Core Idea
**Two-Pass Hash Map (`old -> new`):** because a node's `random` pointer may point forward to a node not yet visited, and values are **not** unique, cannot match by `val`. Map each original `Node` object directly to its newly created copy:
1. Pass 1: create every empty-shell copy `Node(cur.val)` and store `old_to_new[cur] = copy`.
2. Pass 2: wire `copy.next` and `copy.random` via dictionary lookups.

#### Recommended Pattern
```python
class Solution:
    def copyRandomList(self, head: 'Optional[Node]') -> 'Optional[Node]':
        old_to_new = {None: None}

        cur = head
        while cur:
            old_to_new[cur] = Node(cur.val)
            cur = cur.next

        cur = head
        while cur:
            copy = old_to_new[cur]
            copy.next = old_to_new[cur.next]
            copy.random = old_to_new[cur.random]
            cur = cur.next

        return old_to_new[head]
```

#### Mistakes to Remember
- **Cannot look up copies by `val`:** duplicate values are allowed (e.g., `[[3,null],[3,0],[3,null]]`), and scanning from the head degrades to `O(n^2)`. Python `Node` objects are hashable by identity by default.
- Pre-seeding `old_to_new = {None: None}` avoids `if` checks for `None` pointers (and handles an empty `head`).
- No `dummy` node is needed as long as `head` is not mutated; reuse `cur = head` and return `old_to_new[head]`.
- `'Optional[Node]'` in quotes is a Python **forward reference** (equivalent to `Node | None`); treat it as a normal `Node` or `None`.
- **Follow-up (`O(1)` extra space — Interweaving):** insert each copy right after its original (`A -> A' -> B -> B'`), wire `cur.next.random = cur.random.next` (guarding `if cur.random:`), then separate the two lists while restoring the original list.

#### Complexity
- Time: `O(n)`; Space: `O(n)` (`O(1)` auxiliary space with the interweaving follow-up).

#### Takeaway
When copying a graph/list with forward or cyclic pointers, separate **node creation** (Pass 1) from **pointer wiring** (Pass 2) using an `old -> new` hash map.

---

### 146. LRU Cache
#### Core Idea
**Hash Map + Doubly Linked List:** to achieve `O(1)` average time for both `get` and `put`:
- `dict` maps `key -> Node` for `O(1)` lookup.
- A **doubly linked list** maintains recency order with `O(1)` removal from the middle and `O(1)` insertion at the end. Keep two sentinel dummy nodes: `left` (LRU / eviction end) and `right` (MRU / most-recent end).

#### Recommended Pattern
```python
class Node:
    def __init__(self, key: int = 0, val: int = 0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None


class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.cache = {}  # key -> Node

        self.left = Node()   # LRU end
        self.right = Node()  # MRU end
        self.left.next = self.right
        self.right.prev = self.left

    def _remove(self, node: Node) -> None:
        prev_node, next_node = node.prev, node.next
        prev_node.next = next_node
        next_node.prev = prev_node

    def _insert(self, node: Node) -> None:
        prev_node, next_node = self.right.prev, self.right
        prev_node.next = node
        next_node.prev = node
        node.prev = prev_node
        node.next = next_node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._insert(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self._remove(self.cache[key])
        node = Node(key, value)
        self.cache[key] = node
        self._insert(node)

        if len(self.cache) > self.cap:
            lru = self.left.next
            self._remove(lru)
            del self.cache[lru.key]
```

#### Mistakes to Remember
- **Store `key` inside `Node`:** when evicting `lru = self.left.next`, you must also delete it from `self.cache` via `del self.cache[lru.key]`.
- **Use two sentinel nodes (`left` and `right`):** ensures every real node always has non-`None` `prev` and `next`, eliminating empty/head/tail edge cases.
- **Extract `_remove` and `_insert` helpers:** both `get` (refresh) and `put` (update existing key) are simply `_remove` followed by `_insert`, avoiding duplicated 4-pointer wiring.
- Python's `collections.OrderedDict` implements this under the hood (`move_to_end` + `popitem(last=False)`), but interviews expect the manual doubly linked list implementation.

#### Complexity
- Time: `O(1)` average for both `get` and `put`; Space: `O(capacity)`.

#### Takeaway
Fast lookup (`dict`) + fast arbitrary reorder/eviction (doubly linked list with two sentinels) = `O(1)` LRU Cache.
