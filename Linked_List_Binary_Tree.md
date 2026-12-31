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
