# Week - 26
*7/12/26 - 13/12/26*

## DSA

### Binary Search
Instead of checking elements one by one, Binary Search starts with the middle element. By comparing it with our target, we can determine which half of the array might contain the answer. This only works if the array is sorted.

#### Why <= vs <

**Core idea**: Every binary search maintains an invariant, a claim about the window that is always true. The loop condition and updates follow from what lo and hi mean.

**Convention 1**: closed interval `[lo, hi]` (exact-match search)

- `hi = n - 1`, loop while `lo <= hi`
- Updates: `lo = mid + 1`, `hi = mid - 1` (mid was already checked, so exclude it)
- `lo == hi` still leaves one unchecked element, so `<` would skip it
- Stops when `lo > hi` (window empty, not found)

**Convention 2**: boundary search (find the first position where a predicate becomes true)

- Picture: `F F F T T T`, and I want the first `T`
- `hi = n` (a sentinel meaning "none satisfy it", so the answer may be `n`)
- Loop while `lo < hi`. When `lo == hi`, one position remains and it is the answer
- Updates: `lo = mid + 1` (mid is false, eliminate it), `hi = mid` (mid is true, might be the answer, keep it)
- Note: the source called this "half-open," but the range here is really inclusive of hi. What matters is that hi can be a position never read from the array.

Why the `+1` in `lo = mid + 1`: if `lo = mid` and `hi - lo == 1`, then `mid == lo`, the window never shrinks, and the loop runs forever.

Round-up rule (last-true search):

- When the update is `lo = mid`, use `mid = lo + (hi - lo + 1) // 2` (ceil)
- Otherwise with `hi - lo == 1`, floor gives `mid == lo` and it stalls
- Pairing rule: floor-mid pairs with `hi = mid`, ceil-mid pairs with `lo = mid`

#### Variant:, First Occurrence (Lower Bound)
- Problem: with duplicates, plain search returns any match. I want the leftmost.
- Trick: don't ask "is it equal?" Ask "is `nums[mid] >= target`?" The first T is the first element >= target.
- Code shape: if `nums[mid] < target: left = mid + 1 else: right = mid`
- On `nums[mid] == target`, don't return. Keep squeezing left (right = mid).
- After the loop, left is only the insertion point. It does not prove the target exists.
- Final check: if `left < len(nums)` and `nums[left] == target`: return `left`, else -1
    - Bounds check first (short-circuit and) to avoid reading out of range
    - Failure cases: `left == len(nums)` (everything smaller), or `nums[left] != target` (target missing)
- Example: [1,2,4,4,4,4,7], target 4 gives index 2
- Dropping the final check and returning `left` gives Python's `bisect_left`
- `(left + right) // 2` is fine in Python (no overflow). Use `lo + (hi - lo) // 2` in Java/C++.

#### Similar Variants
```
while left < right:
    mid = left + (right - left) // 2
    if PREDICATE(mid): right = mid
    else: left = mid + 1
return left
```

**Variant: first element >= target**. Predicate `nums[mid] >= target` (uses `<` in the false branch). Returns the insertion point (`bisect_left`).

**Variant: first element > target**. Predicate `nums[mid] > target` (false branch uses `<=`). One character differs from above Variant, but it skips past all copies. Returns `len(nums)` if none is greater (`bisect_right`).

**Variant:  last occurrence**. No separate "last true" loop. Run above Variant, then step back one: the last occurrence is at left `- 1`.
- Check `left > 0` (otherwise `nums[-1]` silently reads the last element in Python, giving a wrong answer)
- Check `nums[left - 1] == target`
- Example: [1,2,4,4,4,7], target 4: first > 4 is index 5, so the answer is 4

**Counting occurrences:** `(first index > target) - (first index >= target)`. Example: 5 - 2 = 3 copies.

#### Binary search on the answer space.

- No array. Search a range of candidate numbers for the smallest one where `is_feasible` is true.
- Requires monotonicity: if a value works, every more lenient value works (F F F T T T).
- Example, Koko eating bananas: piles [3,6,7,11], h = 8, answer k = 4. Feasible if sum(ceil(p / k)) <= h. Bounds: 1 to max(piles).

Maximizing instead of minimizing: feasibility is a prefix (T T T F F), and I want the last T. Either:
- flip it: find the first infeasible value, then subtract 1, or
- use ceil-mid with `left = mid` on success and `right = mid - 1` on failure

#### Answer-Space Search in Depth

**Recognizing it:** the question is "smallest/largest value such that some condition holds," not "where is X."

**Monotonicity check:** if this answer works, does a more generous one also work? If feasibility is scattered (T F T F), binary search is invalid.

Classic problems (all "find the minimum X such that it's doable"):

- Koko Eating Bananas (LC 875): `candidate = speed`; feasible if total hours `<= h`
- Capacity to Ship Packages (LC 1011): `candidate = capacity`; feasible if greedy loading fits in `<= D` days
- Split Array Largest Sum (LC 410): `candidate = cap` on largest subarray sum; feasible if greedy `needs <= m subarrays`

The hard part is writing `is_feasible` (usually a greedy O(n) scan). Total cost: O(n log(range)).

Choosing bounds:

- Lower = smallest value that could possibly be valid. Upper = a value guaranteed feasible.
- Koko: 1 to max(piles)
- Shipping: max(weights) to sum(weights)
- Split array: max(nums) to sum(nums)
- Loose bounds are fine (a range of 10^9 is about 30 iterations). Bounds that exclude the answer give wrong results.
- Sanity check: is_feasible(right) must be True.
