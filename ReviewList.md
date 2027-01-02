# LeetCode Review List

*Last Updated: 2027-01-01*

## Mastery Legend

| Grade | Definition | Next Review |
| :---: | :--- | :--- |
| **A** | Solved independently with optimal/solid approach; can explain clearly | 7–14 days |
| **B** | Solved independently, but complexity or implementation has clear room to optimize | 3–7 days |
| **C** | Needed algorithm hint or external help debugging | 2–3 days |
| **D** | Needed to read the solution before implementing | Next day |
| **E** | Still cannot rewrite independently after reading the solution | Re-learn topic |

---

## Review Queue

> Sorted by **Next Review** (earliest first). During review: no solution, no notes, no AI hints.

| Next Review | Problem | Stage | Mastery | Last Attempt | Attempts | Key Focus |
| :--- | :--- | :---: | :---: | :--- | :---: | :--- |
| 2027-01-01 | 1011. Capacity To Ship Packages Within D Days | Stage 2 | C | 2026-12-30 | 1 | Do not sort; lower bound `max(weights)`; `cur + w <= capacity` |
| 2027-01-01 | 981. Time Based Key-Value Store | Stage 2 | C | 2026-12-30 | 1 | Closed interval + `ans = ""` right boundary; avoid `low = mid` infinite loop |
| 2027-01-02 | 146. LRU Cache | Stage 3 | D | 2027-01-01 | 1 | Dict + doubly linked list (two sentinels, store `key` in `Node`, `_remove`/`_insert`) |
| 2027-01-02 | 162. Find Peak Element | Stage 2 | C | 2026-12-30 | 1 | Compare `nums[mid]` vs `nums[mid + 1]`; `high = mid` when descending |
| 2027-01-02 | 206. Reverse Linked List | Stage 3 | C | 2026-12-31 | 1 | Use `while cur:` + `return prev`; save `nxt` inside loop |
| 2027-01-03 | 141. Linked List Cycle | Stage 3 | C | 2026-12-31 | 1 | Write `slow = fast = head` with `while fast and fast.next:` |
| 2027-01-03 | 143. Reorder List | Stage 3 | C | 2027-01-01 | 1 | Split middle → reverse second half (`while cur:`) → merge using `prev` |
| 2027-01-04 | 138. Copy List with Random Pointer | Stage 3 | C | 2027-01-01 | 1 | `old_to_new = {None: None}` two-pass; reuse `cur = head` without `dummy` |
| 2027-01-04 | 69. Sqrt(x) | Stage 2 | B | 2026-12-30 | 1 | Write `O(log x)` binary search directly instead of `O(sqrt(x))` |
| 2027-01-05 | 21. Merge Two Sorted Lists | Stage 3 | B | 2026-12-31 | 1 | Splice nodes in-place (`O(1)` space) + `cur.next = list1 or list2` |
| 2027-01-05 | 19. Remove Nth Node From End of List | Stage 3 | B | 2026-12-31 | 1 | Write one-pass two-pointer version directly |
| 2027-01-06 | 875. Koko Eating Bananas | Stage 2 | B | 2027-01-01 | 2 | Code AC; explain search space, monotonicity, `O(n log m)` time / `O(1)` space |
| 2027-01-10 | 739. Daily Temperatures | Stage 2 | A | 2026-12-31 | 2 | Non-increasing stack; explain why `i` is the *first* strictly warmer day |
| 2027-01-11 | 2. Add Two Numbers | Stage 3 | A | 2027-01-01 | 1 | Simplify with single `while l1 or l2 or carry:` loop and `divmod` |
