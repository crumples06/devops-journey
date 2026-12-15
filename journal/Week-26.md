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

#### Search in Rotated Sorted Array
Given an ascending integer array nums with distinct values, possibly rotated at an unknown pivot k (1 <= k < nums.length), and an integer target, return the index of target in nums, or -1 if absent.
At each step, determine which half is sorted, then decide where the target could be. Because a sorted half is bounded by its two endpoints, a range check on those endpoints tells us whether the target can be inside it. If it can, search that half. If it cannot, the target must be in the other half. Either way, half the array is discarded.

To determine which half is sorted, compare `nums[left]` with `nums[mid]`:
- If `nums[left] <= nums[mid]`, the left half `[left...mid]` is sorted.
- Otherwise, the right half `[mid...right]` is sorted.

#### Find Peak Element
A peak element is an element that is strictly greater than its neighbors.

- If `nums[mid] < nums[mid + 1]`, the terrain is going uphill to the right. The array ends at negative infinity on the right, so the uphill must eventually come back down. A peak exists somewhere in the range `[mid + 1, right]`.
- If `nums[mid] > nums[mid + 1]`, the terrain is going downhill to the right. The array starts at negative infinity on the left, so either mid itself is a peak or a peak lies to its left. Either way, a peak exists in the range `[left, mid]`.

#### Koko Eating Bananas
Koko has n piles of bananas, where piles[i] is the number of bananas in the ith pile. She eats at a speed of k bananas per hour, choosing one pile per hour. If a pile has fewer than k bananas, she eats the rest and stops for that hour. Return the minimum integer k such that she can eat all bananas within h hours.

Instead of trying every speed one by one, binary search over the range [1, max(piles)]. At each step, pick the middle speed, check if it is feasible, and eliminate half the range. The feasibility check computes the total hours at that speed and compares it with h.

#### Search a 2D Matrix
Given an m x n matrix where each row is sorted ascending and each row's first element exceeds the previous row's last element, return true if target exists in the matrix, else false.

The matrix is one long sorted sequence when read row by row. We run a standard binary search over the indices 0 through m*n - 1 of that virtual sequence. To read the actual value at a virtual index mid, convert it to a 2D position: the row is mid / n and the column is mid % n, where n is the number of columns. 

#### Search a 2D Matrix II
Given an m x n matrix with rows sorted ascending left-to-right and columns sorted ascending top-to-bottom, write an efficient algorithm to find target.

Each row is individually sorted in ascending order, so we can binary search a single row in O(log n) time instead of scanning it in O(n). Iterate through each row, run binary search on it, and return true if any row contains the target. If no row contains it, the target is absent.

Start at the top-right corner. Moving left decreases the value; moving down increases it, so every comparison eliminates a row or column. If the current value is greater than the target, move left; if smaller, move down. This finishes in at most m + n steps.


#### Find K Closest Elements
Given a sorted integer array `arr` and integers `k` and `x`, return the `k` integers closest to `x`, sorted in ascending order, where an integer `a` is considered closer to `x` than `b` if `|a - x| < |b - x|`, or if `|a - x| == |b - x|` and `a < b`.

Start with the whole array and repeatedly remove the element farthest from `x`. Since the answer is a contiguous subarray, the farthest element is always at one end: compare the leftmost and rightmost elements and remove whichever is farther from `x` (removing the rightmost on ties, since smaller elements are preferred). After `n - k` removals, what remains is the answer.

A length-`k` window is determined by its start index in `[0, n - k]`, so the task is to find the best start. For a candidate `mid`, compare the distance of the window's leftmost element (`x - arr[mid]`) with that of the element just past its right edge (`arr[mid + k] - x`). If the leftmost is farther, shifting right (dropping `arr[mid]`, gaining `arr[mid + k]`) can only help, so search right; otherwise keep `mid` and search left. This boundary is monotonic, once shifting right stops helping, it never helps again, which makes binary search valid.


### Cyclic Sort
Cyclic sort is a sorting trick for when you know the values are the numbers 1 to n (or 0 to n-1). Since each value has exactly one correct index, you don't compare elements against each other. You just send each value to the index it belongs at.

The key idea is to look at the element at position `i`. Its correct home is `index value - 1`. If it isn't there, swap it into its home. Keep doing that at the same `i` until the element at `i` belongs there, then move on.


### Bit Manipulation

#### Single Number II
Given an integer array nums where every element appears three times except for one, which appears exactly once. Find the single element and return it.
You must implement a solution with a linear runtime complexity and use only constant extra space.

Instead of counting per bit with a loop, track every bit position's count mod 3 at once using two integers. Each bit position cycles through three states: 0 seen, 1 seen, 2 seen, then back to 0.
```
python
def singleNumber(nums):
    ones = twos = 0
    for x in nums:
        ones = (ones ^ x) & ~twos
        twos = (twos ^ x) & ~ones
    return ones
```
Here ones holds the bits that have appeared 1 time (mod 3) and twos the bits that have appeared 2 times. A bit moves `00 → 01 → 10 → 00` as it's seen. The `& ~twos` and `& ~ones` terms are what clear a bit when it hits its third appearance. After the loop, everything that appeared three times has reset to zero, and ones holds the single number.

#### Single Number III
Given an integer array `nums`, in which exactly two elements appear only once and all the other elements appear exactly twice. Find the two elements that appear only once.

XOR-ing every element in the array makes each duplicate pair cancel to zero, leaving `x ^ y`, where `x` and `y` are the two singletons. That combined value still hides the individual numbers, so the second step splits it apart.

Because `x != y`, the value `x ^ y` has at least one bit set to 1. A bit set at position `k` means `x` and `y` differ there: one has a 0 at bit `k`, the other has a 1. That single differing bit partitions the entire array into two groups:

- Group A: numbers with bit `k` set to 1
- Group B: numbers with bit `k` set to 0
The two copies of any duplicate share identical bits, so both copies fall in the same group and still cancel there. The singletons `x` and `y` differ at bit `k`, so they fall in different groups. XOR-ing each group on its own then recovers `x` from one group and `y` from the other.

```
        # XOR all elements to get x ^ y
        xor_all = 0
        for num in nums:
            xor_all ^= num

        # Isolate the rightmost set bit (where x and y differ)
        diff_bit = xor_all & (-xor_all)

        # XOR only the elements with diff_bit set
        x = 0
        for num in nums:
            if num & diff_bit:
                x ^= num

        # The other unique number is xor_all ^ x
        return [x, xor_all ^ x]
```

#### Number of 1 Bits
Given a positive integer n, write a function that returns the number of set bits in its binary representation (also known as the Hamming weight).

Count set bits by looking at each bit position one at a time. The expression n & 1 is 1 if the least significant bit is set and 0 otherwise. After inspecting that bit, right-shift n to move the next bit into the least significant position, and repeat until n reaches 0.





## Cloud Computing

I enrolled into the 'AWS‍‍‌‌‍‍‍‍ Cloud‍‍‍ Practitioner‍‌‍‍ Essentials‌‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‍‍‍‌‌‍‍‌‌‌‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‌‍‍‍‌‌‌‌‌‌‌‌‌‌‌‌‌‍‌‌‌‌‌‍‍‍‍‌‌‍‍‌‌‌‍‍‍‌‌‌‍‍‍‌‌‌‍‍‍‌‌‍‍‌‌‌‌‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‍‌‍‍‌‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‌‌‍‍‍‍‍‍‍‍‍‌‌‍‌‍‌‍‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‍‍‍‌‌‍‍‌‌‌‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‌‍‍‍‌‌‌‌‌‌‌‌‌‌‌‌‌‍‌‌‌‌‌‍‍‍‍‌‌‍‍‌‌‌‍‍‍‌‌‌‍‍‍‌‌‌‍‍‍‌‌‍‍‌‌‌‌‌‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‍‌‍‌‌‍‍‍‍‍‌‌‌‍‍‍‌‌‍‍‌‌‍‌‌‌‍‌‍‌‌‌‌‌‌‍‌‍‌‌‌‍‍‌‌‍‍‌‌‌‍‍‍‌‌‍‍‌‌‌‌‌‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‌‍‌‌‌‍‍‌‌‍‍‌‌‍‌‌‌‍‍‍‌‌‍‌‍‌‍‌‍‌‍‍‍‌‍‌‍‌‍‌‌‌‌‍‌‌‌‌‍‍‍‌‌‍‍‌‌‌‌‌‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‍‍‍‍‍‌‍‍‍‌‍‌‍‌‌‍‍‍‍‍‍‍‍‍‌‌‍‍‍‌‍‍‍‍‌‍‍‌‌‍‌‌‌‌‍‌‌‌‌‍‍‍‌‌‍‍‌‌‌‌‌‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‍‍‍‌‍‍‍‌‌‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‌‍‌‍‍‌‍‌‍‌‌‍‌‌‍‍‍‌‍‌` course on AWS Skill Builder.

Cloud computing is the on-demand delivery of IT resources over the internet with pay-as-you-go pricing.
*On-demand‌‍‍‌‍ delivery‍‌‌‍* means‍‍‌ that‍‌ customers‍‌ can‍ access‍‌ computing‍‍‍‍ resources,‌‌‍‌‌ such‍‍‌ as‍‌‍‍ storage‌‌ or‍‌ compute‌‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‍‍‌‍‍‌‌‌‍‌‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‌‍‌‍‌‌‌‍‌‍‌‌‌‍‍‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‌‌‌‌‌‌‍‍‌‍‍‌‌‌‍‌‍‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‌‌‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‍‍‌‌‌‌‌‍‍‍‍‌‌‍‌ power,‌‌‌‍‍ within‌‌‍ seconds‍‍‍‌ and‍‍‌‍ as‌‌ needed.‌‌‍‌
*The‍‍‌‌‌ of‌‍ IT‍‌‍‌‌ resources‌‌‌‌* aspect‌‌‌‍ highlights‌‌‍‌‍ the‍‍ wide‍‍‍‍‌ array‌‍ of‍‍ information‍‍‍‌ technology‍‌‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‌‍‍‍‌‍‍‍‍‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‍‍‍‍‌‍‍‌‍‍‍‍‌‍‍‍‍‌‍‌‌‌‍‍‍‌‍‍‍‍‌‌‌‌‍‌‌‌‍‌‌‍‌‍‍‍‌‍‍‍‍‍‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‍‍‌‌‌‌‌‌‌‍‌‌‍‌‌‌‌‌‍‌‌‌‌‍‌‍‌‌‍‍‍‌ assets‌‍ in‌‍ the‍‌ cloud-computing‍‍‌‌ space.‍‍‍‌‌ These‍‍‌‍‌‍‍‍ resources‍‌‍‍ include‌‌ servers,‍‌‌‍‌ storage‍‍‍‍ solutions,‌‌‍‍ databases,‌‌‌‌‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‌‍‍‍‌‍‍‍‍‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‍‍‍‍‌‍‍‌‍‍‍‍‌‍‍‍‍‌‍‌‌‌‍‍‍‌‍‍‍‍‌‌‌‌‍‌‌‌‍‌‌‍‌‍‍‍‌‍‍‍‍‍‍‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‍‍‌‍‌‌‍‌‌‍‍‌‌‌‌‌‌‌‍‌‌‍‌‌‌‍‍‍‌‌‌‍ networking‍‍‍‍‌ components,‌‍‌‌‍‌‌ artificial‌‌‌‍‌‍ intelligence‌‍‌‍‍ and‌‌ machine‌‌ learning‌‍‌‌‍ (AI/ML)‌‌‍‌‌‍‌ tools,‍‌‍‍‍ etc.
*Over‌‌‍‌‍‌ the‍‍ internet‍‍* signifies‌‍ that‍‌ cloud‍‌‍‍ computing‍‍ delivers‌‌‍ IT‍‍‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‍‌‍‍‌‍‌‌‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‍‌‍‌‍‌‍‍‌‌‌‍‍‌‍‍‌‍‌‍‌‌‍‌‍‌‌‌‍‌‍‍‌‍‍‌‌‌‌‍‌‍‌‍‌‍‍‌‍‌‌‍‌‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‍‌‍‌‌‍‍‌‍‌‍‍‌‍‍‌‌‍‍‍‍‌‌‍‍‍‌‍‌‌‌‍ resources‌‍ through‍‍‍‌ internet‌‍ connectivity.‌‌‌‍ This‌‍‌‌ means‌ that‍‍‍ users‌‍‍‌ access‌‍‍‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‍‌‍‍‌‍‌‌‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‍‌‍‌‍‌‍‍‌‌‌‍‍‌‍‍‌‍‌‍‌‌‍‌‍‌‌‌‍‌‍‍‌‍‍‌‌‌‌‍‌‍‌‍‌‍‍‌‍‌‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‍‍‍‍‍‌‍‌‍‍‍‌‌‌‍‌‌‌‍‍‌‍‌‍‌‌‌‌‌‍‍‌ and‌‍‌‌ use‍‍‍ these‍‌‌ resources‌‌‌ through‌‌‍‌ web-based‌‌‍‍‍ services‌‌‌ rather‍‍‌‍‍ than‌‍‌‍ maintaining‍‌ local‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‍‌‍‍‌‍‌‌‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‍‌‍‌‍‌‍‍‌‌‌‍‍‌‍‍‌‍‌‍‌‌‍‌‍‌‌‌‍‌‍‍‌‍‍‌‌‌‌‍‌‍‌‍‌‍‍‌‍‌‌‍‌‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‍‌‌‌‍‌‍‌‌‍‌‌‍‌‌‌‍‌‌‌‍‌‌‍‍‌‍‌‌‌‍‍‍‌‌‍‍ hardware‍‌‌‌ or‍‍ software.‍‍‌‍
Flexible‍‌‌‌‌‍‌ pricing‍‍ is‍ a‍ fundamental‌‍‌‍ economic‍‍‌ aspect‌‍ of‌‍‍‌ cloud‍‌‍ computing.‌‌‍‍‍‌‍ Users‍‍‌‍‌ pay‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‍‌‌‌‍‍‍‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‍‍‌‌‌‌‌‌‍‌‍‍‌‌‌‍‌‌‍‌‌‌‍‍‌‌‌‍‌‍‌‌‍‍‍‍‍‌‌‍‍‌‌‍‍‌‌‌‍‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‍‍‍‍‌‌‌‌‍‌‍‍‍‍‍‌‌‍‌‌‌‌‍‍‍‌‍‌‌‌‍‍ only‍‍‍ for‍‍ the‍‌ resources‍‍‍‌ they‌‍‌ actually‍‌‌‍‍‌‌ consume,‍‍‍‌ rather‌‍‍‌‍ than‍‍‍‌ committing‌‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‍‌‌‌‍‍‍‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‍‍‌‌‌‌‌‌‍‌‍‍‌‌‌‍‌‌‍‌‌‌‍‍‌‌‌‍‌‍‌‌‍‍‍‍‍‌‌‍‍‌‌‍‍‌‌‌‍‍‍‍‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‌‌‍‌‍‌‌‌‌‌‌‌‌‌‍‌‌‌‌‍‍‍‌‌‍‌‌‍‌‍‌‍ to‍‌ fixed,‍‌‌‍ long-term‍‍‌‍ contracts.‍‍‌‍‍ 

### AWS‍‍‍‍‌‍‍‍ Regions‌ and‌‍‍‍ Availability‌‌‍‌‌ Zones‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‌‍‍‌‌‍‍‍‌‌‌‌‍‌‍‌‌‍‍‌‍‍‍‍‍‍‌‌‍‍‍‌‌‌‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‌‍‍‌‍‍‌‍‌‍‌‌‍‍‌‌‍‍‍‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‌‍‍‌‌‍‍‍‌‌‌‌‍‌‍‌‌‍‍‌‍‍‍‍‍‍‌‌‍‍‍‌‌‌‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‍‌‌‍‍‌‌‍‌‍‌‌‌‍‌‌‌‍‌‍‌‌‌‍‌‍‌‍‌‍‍‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‍‌‌‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‍‍‍‍‍‍‍‍‌‍‍‍‌‍‌‌‍‌‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‌‍‌‍‌‍‍‍‍‌‌‍‌‍‍‍‌‌‍‍‍‍‌‌‌‍‍‍‌‍‌‌‌‍‍‌‍‌‍‌‌‌‍‍‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‌‌‍‍‌‌‌‍‌‌‌‍‌‌‍‍‍‍‍‍‍‌‍‌‍‌‌‌‍‌‌‍‍‌‍‌‌‌‍‌‍‍‍

AWS‌‍‌‌‌‌‍‍ Regions‍‍ are physical‌‌ locations‌‍‍‍ around‍‍‌ the‍‌ world‌‌ that‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‌‌‍‍‌‌‌‍‍‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‌‌‍‌‌‌‌‌‌‍‍‌‌‌‌‍‍‍‍‍‍‌‍‌‌‌‌‌‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‌‍‍‌‌‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‌‌‍‍‍‍‌‍‍‌‌‍‌‌‍‍‌‍‍‌‌‌‌‌‌‌‍‍‍‌‍‍ contain‍‌ groups‍‍ of‌ data‌‍‌‌ centers.‌‍‍‌ These‌‍‍‍ groups‌‍ of‌‌ data‌‌‍‍‍‌‍‌ centers‍‌‍ are‌‌ called‌‍‌‌ Availability‍‌‌‍‍ Zones.‍‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‌‌‍‍‌‌‌‍‍‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‌‌‍‌‌‌‌‌‌‍‍‌‌‌‌‍‍‍‍‍‍‌‍‌‌‌‌‌‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‌‍‍‌‌‌‍‍‍‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‍‌‌‌‌‌‌‍‌‍‍‍‌‍‍‍‌‍‌‌‌‍‌‍‍‍‍‍‌‍‌‌ Each‌‍‍ AWS‌‍‍‌‍‌‌ Region‍‌ consists‌‌‌‍ of‍‌ a minimum‍‌ of‍ three‍‌‌ physically‌‍‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‌‌‍‍‌‌‌‍‍‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‌‌‍‌‌‌‌‌‌‍‍‌‌‌‌‍‍‍‍‍‍‌‍‌‌‌‌‌‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‌‍‍‌‌‌‍‍‍‍‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‍‌‌‌‍‌‌‌‍‌‍‌‍‌‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‍‌‍‍‌‌‌‍ separate‍‍ Availability‌‍‌‌‌‍‍ Zones‌‌‌‌ within‍‌ a‍ geographic‍‍‍‌ area.‌‍‌‍‌‌‌‌‍‍‌‌‌‍‍‍‍‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‌‍‌‍‌‍‍‍‍‌‌‍‌‌‍‌‍‌‍‌‍‍‍‌‌‍‌‌‌‌‍‌‍‍‍‌‍‍‌‌‌‌‍‌‍‍‌‌‌‌‍‍‌‌‌‍‍‍‍‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‌‌‍‍‌‌‌‍‌‌‌‌‌‌‌‍‍‌‍‌‍‍‍‍‌‍‍‌‌‍‍‍‌‍‌‍‌‌‍‌‍‌‌

An‍‌‌‍‍‍‌ Availability‌‌‍‍‍ Zone‌‍‍‍ consists‍‌‌‌ of‍‌‍ one‌‌ or‌‌ more‌‌‍ data‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‍‌‌‍‍‌‌‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‌‌‌‍‌‍‍‌‌‌‍‍‌‍‍‍‍‍‍‍‍‌‌‍‍‍‍‍‌‍‍‌‍‍‍‍‌‌‌‌‍‍‍‍‍‌‌‍‍‌‌‌‌‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‍‍‌‌‌‌‍‌‌‌‍‍‍‍‍‌‍‌‌‌‍‌‍‌‍‌‌‌‌‌‍‌ centers‍ with‍‍ redundant‍‌‌ power,‌‌‌ networking,‌‍‍‍‍‍ and‌‍‌‍ connectivity.‌‌‍‍‌‌‍ Regions‌‌‌‍ and‍‌‌‍‍ Availability‌‌‌‍‍‍ Zones‍‍‌ are‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‍‌‌‍‍‌‌‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‌‌‌‍‌‍‍‌‌‌‍‍‌‍‍‍‍‍‍‍‍‌‌‍‍‍‍‍‌‍‍‌‍‍‍‍‌‌‌‌‍‍‍‍‍‌‌‍‍‌‌‌‌‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‌‌‌‌‌‍‌‍‌‌‍‍‌‍‌‌‌‍‌‍‍‍‍‌‌‌‌‌‌‌‌‌ designed‍‌ to‌‍‌‍ provide‌‍ low-latency,‍‌‍‌‍ fault-tolerant‍‌‌‍ access‍‌‌‍ to‌‍‍ services‍‍‍‍‍ for‍‍‍ users‍‍‌‍ within‌‌‌‍‍ a‍ given‌‍‌‌‌ area.‌‌‍‌‍‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‍‌‌‍‍‌‌‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‌‌‌‍‌‍‍‌‌‌‍‍‌‍‍‍‍‍‍‍‍‌‌‍‍‍‍‍‌‍‍‌‍‍‍‍‌‌‌‌‍‍‍‍‍‌‌‍‍‌‌‌‌‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‍‌‌‌‍‍‌‍‌‌‍‍‍‌‌‍‍‍‌‌‍‌‍‌‌‍‍‌‍‍‌‌‌‍‌‌‌‌‍‍‍‍‍‌‌‍‍‌‌‌‌‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‌‍‌‍‌‍‍‍‍‌‌‍‌‌‌‍‌‍‌‍‌‌‌‍‍‌‌‍‍‌‌‍‌‍‌‌‍‍‌‍‍‌‌‌‌‌‍‍‍‍‍‌‌‍‍‌‌‌‌‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‌‌‍‍‌‌‌‍‌‌‌‍‌‍‌‍‌‌‌‍‍‍‌‌‍‍‍‍‍‌‍‌‌‌‌‌‌‍‌‌‍‍‍

### AWS‌‍‌‌ Shared‌‍‍‍ Responsibility‍‌‌‍ Model‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‍‍‍‍‍‌‍‌‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‍‌‍‍‍‍‍‌‌‍‌‍‍‌‌‌‍‍‌‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‍‌‌‌‌‍‍‍‍‍‌‍‌‌‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‍‍‍‍‍‍‌‌‍‍‍‌‌‍‌‍‌‌‌‌‌‌‍‍‍‌‍‌‍‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‍‍‍‍‍‌‍‌‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‍‌‍‍‍‍‍‌‌‍‌‍‍‌‌‌‍‍‌‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‍‌‌‌‌‍‍‍‍‍‌‍‌‌‍‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‌‍‌‍‌‍‍‍‍‍‍‍‍‌‍‍‌‍‍‍‍‌‍‍‍‍‍‍‍‌‌‍‌‌‌‌‍‍‍‍‍‌‍‌‌‍‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‍‌‌‌‍‌‌‍‍‌‌‌‍‌‌‍‍‍‍‌‍‍‌‌‌‌‌‌‍‍‍‍‌‌‌‍‌‌‌‌‌‍‍‍‍‍‌‍‌‌‍‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‌‍‌‍‌‍‍‍‍‌‌‍‌‍‍‍‍‌‍‍‍‌‌‍‌‌‍‌‍‌‌‌‍‍‌‍‌‌‍‍‍‌‌‌‌‌‌‌‌‍‍‍‍‍‌‍‌‌‍‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‌‌‍‍‌‌‌‍‌‌‌‌‌‌‌‍‌‍‌‍‌‍‍‍‍‌‍‍‍‍‌‍‍‍‌‍‍‍‌‌‌‌‍

Customers‌‍‍‍‌ are‍ responsible‍‌‍‍ for‍‍ managing‍‌ security‍ requirements‌‌‍‍ for‌‍ their‌‌ data,‍‍‌‌‍ including‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‌‌‌‌‍‍‍‌‍‍‌‌‌‌‌‍‍‍‌‌‌‌‌‍‍‍‌‌‌‌‌‌‌‌‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‍‌‌‌‍‌‌‌‌‌‌‌‌‍‍‍‍‍‌‍‌‌‍‍‌‍‍‍‌‌‍‍ which‌‍ data‌‍‍ they‍‌ store‍‌‌‌ on‍‍‍ AWS‍‍‌‌‍ and‍‌‍ who‍ has‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‌‌‌‌‍‍‍‌‍‍‌‌‌‌‌‍‍‍‌‌‌‌‌‍‍‍‌‌‌‌‌‌‌‌‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‌‍‍‌‌‌‍‍‍‍‍‍‍‌‍‌‍‌‍‌‌‌‍‍‍‌‌‌‍‍‍‌ access‍‌ to‌‍ that‍‌‍ data.‍‌‍‌ Customers‌‌‍‌ also‍‌ control‍‌‍ how‍‍‍‌ access‌‍ to‍‍‌‍ the‍‌ data‌‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‌‌‌‌‍‍‍‌‍‍‌‌‌‌‌‍‍‍‌‌‌‌‌‍‍‍‌‌‌‌‌‌‌‌‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‍‌‌‌‍‍‌‍‌‍‌‍‍‍‌‍‍‌‍‍‍‌‌‌‍‍‌‌‌‍‌‍‍‌‍‌‍ is‌‍‍ granted,‌‌‍‍ managed,‌‍‌‌‍‍ and‍‌‍ revoked.‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‌‍‌‍‌‍‍‍‍‌‌‍‌‌‌‌‍‌‍‍‍‍‌‌‍‌‍‌‌‌‌‍‌‌‌‍‍‌‍‍‍‌‌‍‍‌‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‌‌‍‍‌‌‌‍‌‌‌‍‌‌‍‌‌‍‌‍‍‌‌‍‌‍‍‍‌‍‌‌‍‍‍‍‍‌‌‍‍‍‍

Components‍‌‍‌‍‌ such‍‍‌‍ as‍‍ server-side‌‌‍‍‌ encryption,‌‌‌‍‍‌‍‌‍ network‍‌‌‌ traffic‍‌ protection,‍‍‌‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‌‌‌‌‌‌‌‌‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‌‌‍‍‍‌‍‍‌‌‌‌‌‌‌‌‍‍‍‌‍‍‍‌‌‌‍‍‍‍‍‌‍‌‍‍‍‍‍‌‍‍‍‍‌‌‌‌‌‌‌‌‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‍‌‌‍‍‍‌‌‍‍‍‌‍‌‌‌‌‌‍‌‍‌‌‌‍‍‌‌‌‍‌‌ platform‌‌‍‌‍ and‍‍‍‍ application‍‍‍‍ management,‌‌‌‍‍‍‍ and‌‍‌‌ OS,‍‌‍‌‍ network,‌‍‌‌‌ and‍‍ firewall‍‌‍‌ configuration‍‍‌‍ vary‌‌ by‌‍‍ service‌ in‍‌‍‍ terms‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‌‌‌‌‌‌‌‌‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‌‌‍‍‍‌‍‍‌‌‌‌‌‌‌‌‍‍‍‌‍‍‍‌‌‌‍‍‍‍‍‌‍‌‍‍‍‍‍‌‍‍‍‍‌‌‌‌‌‌‌‌‌‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‍‌‌‌‍‌‍‍‌‌‍‍‍‍‍‌‌‍‍‌‌‍‌‌‌‌‍‍‌‌‍‌‌‌‍‌‌ of‌‌ who‍‌‌‌ is‌‍‍ responsible‌‍ for‍‍‍ these‍‍‌ items.‍‌‍

AWS‌‍‌‌‌‍ is‌ responsible‌‍‍‌ for‌‌ protecting‍‌‍‍‍ the‌ infrastructure‍‌‍‍ that‍‌ runs‍‌ all‌‍‍ of‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‌‌‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‌‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‌‌‌‌‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍‌‍‌‍‍‌‌‌‍‌‍‍‌‌‌‍‍‌‌‍‍‌‍‌‍‌‌‌‌‍‍‌‌‌‌‍‌‌‍‍‍‍‍‍ the‍‍ services‍‌ offered‌ in‌‍ the‌ AWS‍‌‌‌‍ Cloud.‌‌‌‍‍‌ This‍‍‍‌ infrastructure‍‌‍‍‍‌ is‍ composed‍‌‌‌ of‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‌‌‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‌‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‌‌‌‌‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‌‌‌‍‍‍‍‌‌‍‌‍‍‍‍‍‌‌‌‌‍‌‍‍‌‍‌‌‌‍‍‍‍‍‍ the‍ hardware,‌‍‌‍ software,‍‍‍‍‌ networking,‍‌‌‌‌‍‍ and‍‌‌ facilities‌‌‍‍ that‌‌‌ run‍‌‍‌‌ AWS‌‌‍‍ Cloud‌‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‌‌‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‌‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‌‌‌‌‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‍‌‌‌‍‍‌‍‍‌‍‌‌‌‌‍‌‍‍‌‌‍‌‌‌‌‍‍‍‍‍‍‍‌‍‍‌ services.‌‌‍‌‍‌‍‌‌‍‍‍‍‍‌‌‌‌‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‌‍‌‍‌‍‍‍‍‌‌‍‌‍‍‍‍‌‍‌‍‍‍‍‍‍‌‌‌‍‍‍‌‍‍‌‍‍‍‌‍‌‍‍‍‍‌‍‌‌‍‍‍‍‍‌‌‌‌‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‌‌‍‍‌‌‌‍‌‌‌‌‍‌‌‍‍‍‌‌‌‌‌‌‌‌‌‍‍‌‌‍‌‍‍‌‌‍‌‌‍‍‍

AWS is responsible for security of the cloud, and customers are responsible for security in the cloud.

### AWS EC2

It‍‌‍‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‌‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‌‍‌‌‍‍‍‌‍‌‍‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‌‌‍‌‌‍‍‌‌‍‍‍‍‍‌‍‌‌‌‌‍‍‍‌‍‌‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‌‌‍‍‍‍‍‌‍‍‌‌‍‍‍‌‌‌‍‌‌‍‍‍‌‌‍‌‍‍‌ offers‍‍‍‍ on-demand‌‌‍‍‍ compute‌‍‍‌ capacity‌‍ that‌‌‍‌‌‌ can‍‌‌‌ be‌‌‌‌ quickly‍‌‍‍ launched,‍‍‌‍‍ scaled,‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‌‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‌‍‌‌‍‍‍‌‍‌‍‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‌‌‍‌‌‍‍‌‌‍‍‍‍‍‌‍‌‌‌‌‍‍‍‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‌‌‍‍‍‌‌‍‍‌‌‍‌‌‌‍‌‍‌‍‍ and‌ terminated,‍‌‌‌ with‍‍‌ costs‍‌‌ based‍‍‌‌ only‌‌‍‍ on‍‍ active‍‍‍ usage.‍‍‍‍‍‍‌‍‌‌‌‌‍‍‍‌‍‌‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‍‍‌‍‌‌‍‌‍‍‌‌‍‌‌‍‌‍‍‍‍‌‌‍‌‍‍‍‍‍‍‍‌‍‌‌‌‌‍‍‍‌‍‌‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‌‌‍‍‌‌‍‍‍‌‍‍‍‌‍‍‌‍‌‌‌‌‌‍‍‍‌‍‍‍‍‍‍‌‍‌‌‌‌‍‍‍‌‍‌‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‍‌‍‌‌‌‍‌‍‍‌‌‍‍‌
EC2 instances are vitual machines (VMs). VMs share an underlying physical host machine (in this case, the data centre of aws) with multiple other instances which is a concept called multi-tenancy. The job of resource sharing and isolation is done by hypervisor. For EC2, amazon manages the host, the hypervisor and the isolation. 

When‌‍‍‌‌‍ launching‌‍‍‍ an‍‌ EC2‍‍‍‌‌‍‍ instance,‌‌ the first choice is selecting‌‌ an‍‌ Amazon‌‌ Machine‍‍ Image‌‌‍ (AMI),‍‌‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‍‍‍‌‌‍‍‌‌‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‍‍‍‍‍‍‍‍‌‌‍‍‍‌‍‌‌‍‌‌‌‌‌‍‌‌‌‍‌‍‍‍‍‌‌‌‌‌‍‌‌‍‍‍‌‌‍‍‌‌‍‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‍‌‌‌‌‍‌‍‍‍‌‍ which‌‌‌‌ defines‌‌ the‍‍ operating‍‍‌‍‍ system‍‌‍ and‍‌ might‍‌ include‌‌‌‌ additional‌‌‌‍‍ software.‍‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‍‍‍‌‌‍‍‌‌‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‍‍‍‍‍‍‍‍‌‌‍‍‍‌‍‌‌‍‌‌‌‌‌‍‌‌‌‍‌‍‍‍‍‌‌‌‌‌‍‌‌‍‍‍‌‌‍‍‌‌‍‍‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‍‍‌‌‌‍‍‍‌‍‌‌‌‍‌‍‌‍‍‌‍‍‌‍‌‌‌‌‌‌‍ An instance‌‍‍ type can be chosen,‌‌‍‌‍ which‍‍‍‌‍ determines‍‍‍‌‌ the‌‌‌ underlying‌‍‍‍‍‍ hardware‌‍‍‍‍ resources,‌‍‍‌‍ such‌‍‍‍ as‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‍‍‍‌‌‍‍‌‌‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‍‍‍‍‍‍‍‍‌‌‍‍‍‌‍‌‌‍‌‌‌‌‌‍‌‌‌‍‌‍‍‍‍‌‌‌‌‌‍‌‌‍‍‍‌‌‍‍‌‌‍‍‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‍‌‌‍‌‌‍‌‍‌‌‌‍‌‍‌‌‍‌‍‍‍‍‌‍‌‌‍‌ CPU,‍‍‍‌‍ memory,‌‌‌‍‌‌‌‌ and‍‍‌‍ network‌‍ performance.‍‌‍‌‍‍‌‌‍‍‍‌‌‍‍‌‌‍‍‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‍‌‌‌‌‍‌‌‌‌‌‍‍‌‍‍‍‌‌‍‍‌‌‌‍‍‌‍‌‍‌‍‌‌‍‍‍‌‌‍‍‌‌‍‍‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‍‍‌‌‍‌‍‌‍‌‌‍‌‍‍‌‌‍‌‌‍‍‍‌‍‍‌‍‌‌‍

Users‍‍‍‍‍‍‌ or‍ administrators‌‍‌‍ can‌‍ connect‌‍‍‌ to the EC2 instance using‌‍‌‌ SSH‍‍‍‍‌ for‌‌ Linux‌‍‌‌ instances‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‍‍‌‌‍‍‌‌‌‍‍‌‍‌‌‍‍‌‍‌‌‍‌‌‌‌‍‌‌‍‌‌‌‍‌‍‍‍‌‌‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‌‌‍‍‍‌‌‌‍‍‍‍‌‌‌‌‌‍‌‍‌‌‌‌‍‌‌‌‍‍‍ or‌‌ Remote‍‍‍‍ Desktop‌‌‌‌ Protocol‍‌‌‌ (RDP)‌‌‍‍‌‍ for‍‌ Windows‌‌‌‌ instances.‍‍‍‍‍‍‌‍‌‍ Alternatively,‍‍‌‍‍‌ AWS‌‌‍‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‍‍‌‌‍‍‌‌‌‍‍‌‍‌‌‍‍‌‍‌‌‍‌‌‌‌‍‌‌‍‌‌‌‍‌‍‍‍‌‌‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‍‍‍‍‍‍‍‍‍‌‌‍‍‍‌‍‌‍ services‍‌‍‍ like‍‌‍‍ AWS‌‍‍‍‍ Systems‌‍‍ Manager‍‌‌‍ offer‍‍‍‌ a‍‍ secure‌‌ and‍ simplified‌‍‍‌ method‍‍ for‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‍‍‌‌‍‍‌‌‌‍‍‌‍‌‌‍‍‌‍‌‌‍‌‌‌‌‍‌‌‍‌‌‌‍‌‍‍‍‌‌‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‍‍‍‌‌‌‍‌‍‌‍‌‌‌‌‌‍‍‌‌‍‍‌‌‍‍‌‌‍ accessing‌‍‌‌ instances.‌‍‌‍‌‍‍‌‌‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‌‍‍‍‌‌‍‌‍‌‍‌‍‍‌‌‌‍‌‌‍‍‍‌‍‍‌‍‌‌‍‌‌‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‌‌‌‌‍‍‍‍‌‌‌‌‌‌‌‌‍‌‍‍‍‍‌‌‌‍‌‌‍‌‍

#### EC2‌‌‌‍‌‌‌‌ instance‍‍ types‌‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‌‍‌‍‍‌‌‍‌‍‍‌‍‍‍‍‌‍‍‌‍‌‌‌‍‍‌‌‌‍‍‌‌‌‍‍‌‌‍‌‍‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‍‍‌‌‌‍‍‍‌‍‌‍‌‌‌‌‌‍‌‍‌‌‍‍‌‌‌‌‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‌‍‌‍‍‌‌‍‌‍‍‌‍‍‍‍‌‍‍‌‍‌‌‌‍‍‌‌‌‍‍‌‌‌‍‍‌‌‍‌‍‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‍‍‍‌‌‌‍‍‍‌‌‍‌‌‍‌‌‍‍‌‌‍‌‍‍‌‌‍‌‍‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‍‌‌‍‌‍‌‍‍‍‍‌‍‍‌‌‌‌‍‍‌‌‍‍‌‌‍‍‌‍‌‍‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‌‍‍‌‌‍‍‍‌‌‌‌‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‌‌‍‌‍‌‌‌‌‌‍‍‌‍‍‍‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‌‍‍‌‍‌‌‌‍‍‍‌‍‍‍‍‍‌‍‍‍‍‍‍‍‌‌‍‌‌‌

1. General Purpose
General‍‌‍‍‌ purpose‍‌‍ instances‌‍ provide‌‌ a‌ balanced‌ mix‌ of‍‌ compute,‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‌‌‍‍‍‍‌‍‍‍‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‍‌‍‍‌‌‌‍‍‌‌‌‍‍‌‍‍‌‌‌‌‍‌‌‌‍‌‍‍‌‍‌‌‍‍‍‍‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‍‍‌‌‌‌‍‍‌‍‍‍‍‌‌‍‍‍‍‌‍‌‌‌‌‌‌‍‌‍‍ memory,‌‍‍ and‌ networking‌‌‍‌‌ resources.‍‌‍‍‌

2. Compute‌‌‌‌‍‌‍ optimized‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‌‌‌‌‌‍‍‍‌‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‍‌‌‌‍‍‌‍‌‌‍‍‍‍‍‍‌‍‌‌‍‌‌‍‌‌‌‌‌‍‍‍‌‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‌‍‌‌‌‍‌‍‍‍‌‌‌‍‍‌‌‌‍‌‍‍‍‌‌‍‍‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‌‌‌‌‌‍‍‍‌‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‌‌‌‍‍‍‍‌‍‌‌‌‍‌‍‍‍‍‌‌‌‍‍‌‍‌‌‍‍‍‍‍‍‌‍‌‌‍‌‌‍‌‌‌‌‌‍‍‍‌‍‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‌‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‌‌‌‍‌‍‌‍‍‍‌‍‍‌‍‌‌‍‌‌‌‌‌‍‍‍‌‍‍‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‌‍‍‌‍‌‌‍‌‌‍‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‍‍‌‌‌‍‌‌‌‌‌‍‍‍‌‍‍‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‍‌‌‌‌‌‍‌‍‌‍‌‌‍‍‍‍‌‍‍‍‌‍‍‍‌‍‌‌‍‍‌‌‍‌‌‌‌‌‍‍‍‌‍‍‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‍‍‍‌‍‌‍‍‌‍‍‍‍‌‍‍‌‌‌‍‌‍‌‌‍‌‌‌‍‌‍
Compute‌‍‌‍‌ optimized‌‍‍ instances‍ are‌‌‌‌ ideal‍‌ for‌ compute-intensive‍‍‌‍‍ tasks,‌‌ such‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‍‍‌‍‍‍‌‍‌‌‌‌‌‌‌‌‍‌‍‌‌‌‍‍‌‍‍‌‌‍‌‌‌‍‍‍‌‍‌‌‍‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‌‍‌‍‍‌‍‌‌‌‌‍‍‍‌‍‍‌‍‌‌‍‍‌‌‌‍‍‌‍‌ as‌‌ gaming‌‍‍ servers,‌‍ high‌‌‍‍ performance‌‌‍‌ computing‍‌‍ (HPC),‍‌‌‍‍‍‌ machine‍‍‌‌ learning,‍‍‌‌‍‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‍‍‌‍‍‍‌‍‌‌‌‌‌‌‌‌‍‌‍‌‌‌‍‍‌‍‍‌‌‍‌‌‌‍‍‍‌‍‌‌‍‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‌‌‌‌‌‍‍‍‌‍‍‍‌‌‍‌‌‍‌‌‍‍‍‌‍‍‍‍‍‍‌ and‌ scientific‌‌‍‌‌‌ modeling.‌‍‍‌‌‌‍‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‌‌‍‌‍‍‍‌‌‍‌‌‍‌‍‍‌‍‌‍‍‌‍‌‌‌‌‌‍‌‌‍‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‌‌‌‌‍‍‌‍‍‌‌‌‌‌‌‌‍‌‍‌‍‌‍‍‌‍‍‌‌‌‌‌‌‍‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‍‌‌‍‍‌‌‍‍‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌

3.  Memory‍‌‌‍‍ optimized‌‍‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‌‍‍‍‌‌‍‍‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‌‍‌‍‍‌‍‍‌‍‌‍‌‍‌‌‌‌‌‌‍‌‍‌‌‍‍‌‍‍‌‍‍‍‍‍‌‌‌‌‌‌‌‍‍‍‌‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‍‌‍‍‍‍‍‌‍‍‌‌‍‍‌‍‍‍‌‌‌‌‍‌‌‌‍‍‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‌‍‍‍‌‌‍‍‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‌‍‌‍‍‌‍‍‌‍‌‍‌‍‌‌‌‌‌‌‍‌‍‌‌‍‍‌‍‍‌‍‍‍‍‍‌‌‌‌‌‌‌‍‍‍‌‌‍‍‍‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‍‌‌‌‌‍‌‌‌‍‌‌‍‌‌‌‍‌‍‌‍‍‍‌‌‍‌‌‌‌‌‌‌‌‌‌‍‍‍‌‌‍‍‍‍‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‌‍‌‌‍‍‌‌‌‌‌‍‌‌‍‍‌‍‌‍‍‌‍‌‌‌‌‍‍‌‌‌‌‌‍‍‍‌‌‍‍‍‍‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‍‍‌‍‍‍‌‍‍‍‌‌‍‌‌‌‍‍‍‌‌‌‌‌‍‍‍‌‌‍‍‍‍‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‌‌‍‍‍‍‌‌‌‌‌‌‍‌‍‌‍‌‍‌‍‌‌‍‌‌‌‍‌‌‌
Memory‍‌‍‍‍‌‌ optimized‍‍‍‌ instances‍‌‍‍ are‌‍ used‍‌ for‍‍ memory-intensive‌‌ tasks‌‌‍ like‍‍‍‍‌ processing‌‍‍‌‌ large‌‍‌‍ datasets,‌‍ data‌‍‍‍ analytics,‌‌‌‌‌ and‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‌‍‍‍‌‌‌‌‌‍‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‌‌‌‌‍‌‍‌‍‍‌‌‌‌‍‌‌‍‍‍‍‍‌‍‌‌‍‌‍‍‍‌‍‌‌‍‌‌‌‍‌‌‍‍‍‌‌‌‌‌‍‌‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‍‌‌‌‍‌‍‍‍‌‍‍‌‌‌‌‍‍‍‍‌‌‌‍‌‌‍‌‍‌‍ databases.‌‍‍‍‌ They‍‌‍‍‌‍ provide‍‍‌‍ fast‍‌‌ performance‍‍‍ for‌‌ memory-heavy‌‌‌‌ workloads.‌‍‍‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‌‍‍‍‌‌‌‌‌‍‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‌‌‌‌‍‌‍‌‍‍‌‌‌‌‍‌‌‍‍‍‍‍‌‍‌‌‍‌‍‍‍‌‍‌‌‍‌‌‌‍‌‌‍‍‍‌‌‌‌‌‍‌‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‌‌‍‌‍‌‍‌‍‍‍‌‍‌‍‌‌‍‍‍‌‌‌‌‌‍‌‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‌‌‌‌‍‍‍‌‍‍‌‍‍‌‍‌‌‍‌‍‌‍‌‌‍‌‍‍‌‌‍‌‌‍‍‍‌‌‌‌‌‍‌‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‌‌‍‌‌‍‍‌‌‍‌‍‍‌‌‍‌‌‌‌‌‌‍‌‍‌‌‍‌‍‍‌‍‌‌‍‍‍‌‌‌‌‌‍‌‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‌‍‌‌‍‌‌‌‌‍‍‍‌‍‍‌‍‍‍‍‍‌‌‌‌‌‌‌‌‍‍ It focuses on RAM.

4. Accelerated‍‍‍‌‍‍ computing‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‌‌‌‍‌‍‌‍‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‍‍‌‍‌‌‍‌‌‌‍‍‍‌‍‌‌‍‍‍‍‍‌‍‍‍‍‌‌‌‌‍‌‍‌‍‌‍‌‍‍‍‍‌‌‌‍‌‍‌‍‌‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‍‍‍‍‌‌‌‌‍‌‍‌‌‍‍‌‌‌‍‍‌‍‍‍‍‌‌‍‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‌‌‌‍‌‍‌‍‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‍‍‌‍‌‌‍‌‌‌‍‍‍‌‍‌‌‍‍‍‍‍‌‍‍‍‍‌‌‌‌‍‌‍‌‍‌‍‌‍‍‍‍‌‌‌‍‌‍‌‍‌‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‌‍‍‌‌‍‍‌‌‌‌‌‌‍‌‌‍‍‍‍‍‍‌‍‍‍‍‌‍‍‌‍‍‍‍‌‌‌‍‌‍‌‍‌‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‍‍‍‌‍‍‌‍‍‌‍‌‌‌‌‌‍‌‌‍‌‍‌‍‌‌‌‌‍‌‍‍‍‍‌‌‌‍‌‍‌‍‌‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‌‌‌‌‍‌‌‍‌‌‌‌‍‌‍‌‍‌‌‍‌‍‌‍‍‍‌‌‌‍‌‌‍‍‍‍‌‌‌‍‌‍‌‍‌‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‌‌‌‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‍‌‌‍‌‍‍‍‍‍‌‍‌
Accelerated‍‍‌‌‌‌ computing‌‍‍ instances‌‍‍ use‍‌‍ hardware‌‍‍ accelerators,‌‌‍‍‌ like‌‍‌‍‍ graphics‌‌‍ processing‌‍‌‍ units‌‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‍‍‍‌‌‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‍‌‌‍‌‌‍‌‍‌‌‍‍‌‍‌‌‍‍‌‌‍‌‍‌‍‌‍‍‍‍‌‍‌‍‍‍‍‍‌‍‌‌‍‌‍‍‍‍‌‌‌‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‌‍‍‍‍‍‌‍‍‍‍‍‌‍‍‍‌‍‍‍‍‍‍‍‌‌‌‌‌‌‌ (GPUs),‍‌‍ to‍‌‍‍ efficiently‌‍‍ handle‌‌‍ tasks,‍‍ such‍‍‍‌ as‌‌‌‌ floating-point‌‍‍‌‌ calculations,‍‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‍‍‍‌‌‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‍‌‌‍‌‌‍‌‍‌‌‍‍‌‍‌‌‍‍‌‌‍‌‍‌‍‌‍‍‍‍‌‍‌‍‍‍‍‍‌‍‌‌‍‌‍‍‍‍‌‌‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‌‍‍‍‌‌‍‌‍‍‌‌‍‌‍‌‍‌‍‌‌‍‌‍‌‌‌‍‌‌‌ graphics‌‍‌‌ processing,‍‌‍‍‍ and‌‌‌ machine‍‍‌‌‌ learning.‍‍‌‌‌‍‌‍‌‌‍‌‍‍‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‌‌‌‍‍‌‍‌‍‌‍‌‌‍‍‍‍‌‌‌‌‌‌‍‌‍‌‌‌‌‍‌‍‌‌‍‌‍‍‍‍‌‌‌‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‍‍‌‌‍‌‍‍‍‌‍‍‍‌‍‌‍‌‌‍‍‌‌‍‍‍‌‍‍‍‌‍‌‍‌‌‍‌‍‍‍‍‌‌‌‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‌‍‌‍‌‌‌‌‍‌‍‍‌‌‌‌‍‌‌‍‍‍‌‍‍‌‍‍‌‍‍

5. Storage‍‌‍‌‌‍ optimized‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‍‌‍‍‌‍‍‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‍‌‌‌‍‌‌‍‌‍‍‌‍‍‌‍‌‍‍‍‍‍‌‍‍‍‌‌‍‌‌‌‍‍‍‌‌‌‍‍‌‌‍‍‌‍‍‌‍‍‍‌‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‌‌‍‍‌‍‍‌‍‌‍‍‍‍‌‌‌‌‌‍‍‍‍‍‍‍‌‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‍‌‍‍‌‍‍‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‍‌‌‌‍‌‌‍‌‍‍‌‍‍‌‍‌‍‍‍‍‍‌‍‍‍‌‌‍‌‌‌‍‍‍‌‌‌‍‍‌‌‍‍‌‍‍‌‍‍‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‍‌‍‍‌‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‌‍‌‌‍‍‍‌‌‍‍‌‍‍‌‍‍‍‌‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‌‌‍‍‌‍‍‍‌‌‌‌‌‌‌‍‍‌‌‌‌‌‍‍‌‍‌‍‌‍‍‌‌‍‍‌‍‍‌‍‍‍‌‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‌‍‍‌‌‌‍‌‍‌‌‌‌‌‍‌‍‌‌‍‌‍‍‌‍‍‍‍‌‌‌‍‍‌‌‍‍‌‍‍‌‍‍‍‌‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‍‍‍‍‌‍‍‌‍‍‍‌‍‌‌‌‍‍‍‌‍‌‌‍‌‍‍‍‌‌‌
Storage‍‌‌‌‌‌‍ optimized‍‍‌ instances‍‌ are‌‌‌‌ designed‌‌ for workloads‌ that‍‌‍ require‍ high‌‌‌‍ performance‍‍‌ for‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‌‌‌‍‌‍‍‍‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‌‌‌‍‍‌‌‍‌‍‌‌‍‌‌‌‍‍‌‍‌‍‌‌‌‍‍‍‌‍‌‍‍‍‍‌‍‌‌‍‌‌‌‌‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‍‍‌‌‌‌‌‌‌‌‍‌‍‌‌‌‌‍‌‍‌‌‍‌‌‌‍‍‍‌‍ locally‌‍‍ stored‍‍ data,‌‌‍‍‌ such‍‍ as‌‍ large‍‍‍‌‍‌ databases,‌‍‌‍‍ data‌‍‍ warehousing,‍‌‌‌‍‍‌ and‍‌ I/O-intensive‍‌‍‍‌ applications.‍‌‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‌‌‌‍‌‍‍‍‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‌‌‌‍‍‌‌‍‌‍‌‌‍‌‌‌‍‍‌‍‌‍‌‌‌‍‍‍‌‍‌‍‍‍‍‌‍‌‌‍‌‌‌‌‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‍‌‌‍‍‍‍‌‍‌‌‍‌‌‌‌‍‌‍‌‌‍‌‌‍‍‌‌‌‌‌‍‌‌‌‌‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‍‌‍‌‍‌‍‍‍‍‍‍‍‌‍‌‍‌‌‍‌‍‍‌‍‌‌‍‍‌‍‌‌‌‌‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‌‌‍‌‌‌‍‍‍‍‍‍‍‍‍‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‌‍‌‌‌‌‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‍‍‌‌‍‍‌‍‍‍‌‍‍‍‍‌‌‌‍‌‌‌‍‌‌‌‍‌‍‍‍ It focuses on disk I/O.


#### AWS EC2 Pricing

There are 6 different pricing options:
1. On-Demand Instances
- What: Pay as you go, with no commitment and no upfront cost.
- Billing: Per second (60-second minimum) for most instances.
- Interruption: AWS never takes it away while it's running.
- Price: Full standard rate. All other discounts are measured against this.
- Best for: Unpredictable workloads, dev/test, short-term jobs, anything that can't tolerate interruption.

2. Spot Instances
- What: AWS's spare capacity, sold at a big discount (up to ~90% off).
- Interruption: AWS can reclaim it with a 2-minute warning.
- Price: Varies with supply and demand. You pay the current Spot price.
- Best for: Fault-tolerant, stateless, flexible work such as batch jobs, CI/CD runners, data processing, and rendering.

3. Reserved Instances (RIs)
- What: A 1- or 3-year commitment to a specific instance configuration (family, region, OS, tenancy) in exchange for a discount of up to ~72%.
- Types:
    - Standard RI: biggest discount, least flexible.
    - Convertible RI: can change family or OS, with a smaller discount.
- Scope: Regional, or zonal (a single AZ, which also reserves capacity).
- Payment options: All Upfront (biggest discount), Partial Upfront, No Upfront.
- Extra: Standard RIs can be resold on the RI Marketplace.
- Best for: Steady, predictable workloads, or when zonal capacity reservation is needed.

4. Savings Plans
- What: A 1- or 3-year commitment to a dollar amount per hour of usage, not to specific instances.
- Types:
    - Compute Savings Plan: most flexible. Applies to any family, size, region, or OS, and also covers Fargate and Lambda. Discount up to ~66%.
    - EC2 Instance Savings Plan: tied to one family in one region, flexible on size and OS. Discount up to ~72%.
- Overage: Usage above the commitment is billed at On-Demand rates.
- Limits: No capacity reservation and no marketplace resale.

5. Dedicated Instances
- What: Instances on hardware used only by your account (isolated from other customers).
- Control: AWS picks the physical server, and you can't see or control it.
- Billing: Per instance, plus a per-region dedicated tenancy fee.
- Best for: Compliance or regulatory isolation requirements.
- Limits: No visibility into sockets or cores, so limited use for BYOL licensing.

6. Dedicated Hosts
- What: An entire physical server allocated to you.
- Control: You see sockets and cores and choose which instances run where. Instances stay on the same host across stop/start.
- Billing: Per host, whether or not it's full.
- Best for: BYOL software licensed per socket, core, or VM (Windows Server, SQL Server, Oracle), and strict placement control.


#### Scaling‍‍‍‌‍‍ Amazon‍‌‌‌‌ EC2‌‍‍‍‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‍‍‌‌‌‍‍‍‌‌‌‍‍‍‍‌‌‌‍‌‌‌‌‍‌‌‍‍‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‍‍‍‍‍‍‌‌‌‌‌‍‌‍‌‍‍‍‌‌‌‌‌‍‍‌‍‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‍‍‌‌‌‍‍‍‌‌‌‍‍‍‍‌‌‌‍‌‌‌‌‍‌‌‍‍‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‌‍‌‌‍‍‍‌‍‌‌‍‍‌‌‌‍‍‍‍‌‌‍‍‌‍‌‍‍‌‍‍‌‍‍‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‌‍‌‌‌‌‍‌‌‍‍‍‍‍‍‍‌‌‍‌‍‌‍‌‌‍‍‌‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‍‍‍‌‌‌‌‍‌‌‌‍‍‍‌‍‌‌‌‌‌‍‍‍‌‍‌‍‍‍‌‌‍‍‌‍‌‍‍‌‍‍‌‍‍‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‍‍‌‍‍‍‌‍‍‌‌‍‌‌‍‌‍‌‍‍‌‍‌‍‍‍‍‍‍‍‌

Scalability‍‌‍‍‍‌‍ refers‍‌ to‌ the‍ ability‌ of‌‍‌ a‌ system‍ to‌‌‌ handle‍‍‌‍ an‍‌‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‌‌‌‍‍‍‌‌‍‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‌‍‌‌‍‌‌‍‍‍‍‌‌‌‌‍‌‍‌‌‌‍‌‌‌‍‍‌‍‌‍‌‍‌‍‌‌‌‍‌‌‌‍‍‍‌‌‍‌‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‌‍‌‍‌‌‍‍‍‍‍‍‍‍‍‍‍‌‌‌‌‍‌‌‍‌‌‌‌‌‌ increased‌‍‌ load‌‌ by‍‌ adding‌‌‍‍‍ resources. It can be achieved by adding more power to existing machines or by adding more machines. Scalability‌‌‍‍‌ focuses‍ on‍‌‍‍ long-term‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‌‌‌‍‍‍‌‌‍‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‌‍‌‌‍‌‌‍‍‍‍‌‌‌‌‍‌‍‌‌‌‍‌‌‌‍‍‌‍‌‍‌‍‌‍‌‌‌‍‌‌‌‍‍‍‌‌‍‌‍‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‍‌‌‌‌‍‍‌‍‍‌‌‍‌‍‍‌‌‍‌‌‌‌‌‌‍‌‍‍‍‌ capacity‍‍ planning‍‍ to‌‍‌‍ make‌‍‌ sure‍‌‌‍ that‍ the‌ system‍‌ can‍‌ grow‌‍ and‌‌ accommodate‍‍‌‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‌‌‌‍‍‍‌‌‍‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‌‍‌‌‍‌‌‍‍‍‍‌‌‌‌‍‌‍‌‌‌‍‌‌‌‍‍‌‍‌‍‌‍‌‍‌‌‌‍‌‌‌‍‍‍‌‌‍‌‍‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‍‌‌‍‌‌‍‍‌‍‌‍‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‍‌‍ more‍‌‌‍ users‌‌ or‌‍ workloads‌‍‌ as‍‌ needed.‍‍‍‌

Elasticity‌‍‍‍‍‍‌‌ is‌ the‍‍‍ ability‌ to‍‌ automatically‍‍‌ scale‌‍‍‌ resources‌‌‍ up‍‌‌ or‍‌ down‌‌‍ in‍‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‍‌‌‍‍‌‌‌‌‌‌‌‌‌‌‌‌‍‌‌‍‌‍‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‍‍‌‌‌‌‍‍‌‌‍‌‌‍‍‌‍‌‍‌‍‌‌‍‍‍‍‍‌‍‌ response‌ to‌‍ real-time‌ demand.‌‌‌‍ A‍‌‌‍ system‍‍‍‍‌‌‍ can‍‌‍‍ then‌‌‍‌ rapidly‌‌ adjust‌‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‍‌‌‍‍‌‌‌‌‌‌‌‌‌‌‌‌‍‌‌‍‌‍‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‌‌‍‍‌‌‌‍‌‍‌‍‍‌‌‍‌‌‌‍‌‌‍‌‍‌‍‍‍‍‌ its‍‌ resources,‌‍‌‍‍‍ scaling‌‍‌‌ out‍‌‌‍ during‍‌ periods‌‍ of‍ high‌‍‍‌ demand‌‌‍‍ and‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‍‌‌‍‍‌‌‌‌‌‌‌‌‌‌‌‌‍‌‌‍‌‍‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‌‍‌‌‌‌‍‌‌‌‍‌‍‍‌‌‍‍‍‌‍‌‌‌‌‍‍‌ scaling‍‍ in‌‍ when‍‌‌‌‌ the‍‍ demand‌‍‌‌‌‍ decreases.‌‌‍‍‌‍‌ Elasticity‍‍‌‌‍ provides‌‍‌‍ cost‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‍‍‍‍‍‌‌‍‍‌‌‌‌‌‌‌‌‌‌‌‌‍‌‌‍‌‍‍‌‍‍‍‌‍‍‍‍‌‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‌‌‌‌‍‍‌‍‍‍‍‍‌‍‌‍‍‍‌‌‌‍‍‍‌‍‌‍‍‌‌ efficiency‌‍‌‌ and‌‍ optimal‌‌‌‍ resource‍‍‍ usage‌‌ at‌‍ any‍‍‌‌ given‌‍‍‌ moment.‌‍‍‍‌‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‍‌‌‌‍‌‍‍‍‌‌‌‍‌‌‍‍‍‌‍‍‍‍‍‌‍‌‍‍‍‍

Scalability is about capacity: can the system grow? Elasticity is about responsiveness: does it grow and shrink on its own, in near real time?

Amazon‌‌‍‌‍‍ EC2‌‌‌‍‍‍‌‍ Auto‌‌‌ Scaling‍‌‌‍ automatically‍‍‌‍‌ adjusts‍‍ the‌‌ number‍‌ of‍‌‍ EC2‍‌‍‍‍‌‍ instances‍‍‌ based‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‍‌‍‌‌‌‌‍‍‌‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‍‌‍‌‌‌‌‌‌‌‌‌‍‌‌‍‌‌‌‍‌‌‌‍‍‌‌‌‌‍‍‍‍‌‍‌‌‌‌‌‍‌‍‌‌‌‌‍‍‌‍‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‍‌‌‌‌‍‍‍‌‌‍‌‍‌‍‌‍‍‌‌‌‌‌‌‍‌‍‍‍‌‍ on‍ changes‌ in‍‌‌‍ application‌‍ demand,‌‌‌ providing‍‌‍‍‍ better‍‌ availability.‌‍‍‌‌‍‌ It‍‌‍‍ offers‌‌‌ two‍‍‌‌‌ approaches.‌‍‍‍‌ *Dynamic‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‍‌‍‌‌‌‌‍‍‌‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‍‌‍‌‌‌‌‌‌‌‌‌‍‌‌‍‌‌‌‍‌‌‌‍‍‌‌‌‌‍‍‍‍‌‍‌‌‌‌‌‍‌‍‌‌‌‌‍‍‌‍‌‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‍‍‍‌‍‍‌‌‌‍‌‍‌‍‌‍‍‌‍‌‌‍‍‌‍ scaling‍‍‌* adjusts‍‌‍ in‍ real‌‍‌‍ time‌‌‍‌ to‍‌‍ fluctuations‌‌‌‌ in‍‌ demand.‍‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‍‌‍‌‌‌‌‍‍‌‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‍‌‍‌‌‌‌‌‌‌‌‌‍‌‌‍‌‌‌‍‌‌‌‍‍‌‌‌‌‍‍‍‍‌‍‌‌‌‌‌‍‌‍‌‌‌‌‍‍‌‍‌‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‌‌‍‍‍‍‌‌‍‍‍‌‍‍‌‍‍‍‌‌‌‍‌‍‌‌‌‍‌ *Predictive‍‌‌‍‍‌‍‌‍‍ scaling‍‌‌‍* preemptively‌‌‌‍ schedules‌ the‍‌‍ right‍‍ number‌‍‍‍‌ of‌‌‍‌‍ instances‍‌‍‍ based‍‌‍‌ on‌‌‌‌ anticipated‍‍‍‍ demand.‌‌‍‌‌‌‌‌‍‌‍‌‌‌‌‍‍‌‍‌‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‌‌‌‍‍‌‌‍‌‌‌‍‌‌‍‍‌‍‌‌‌‍‍‍‍‍‌‍‍‍‍‌‌‌‍‌‍‌‌‌‌‍‍‌‍‌‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‍‍‍‍‌‍‍‌‌‌‍‍‍‌‌‌‌‍‍‍‍‍‌‌‌‌‌‍‌‌‌

Auto‍‌‌‍ Scaling‍‌‍‍ groups are‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‌‍‌‍‍‌‌‍‌‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‍‍‍‌‍‌‌‍‌‌‌‌‌‍‍‌‌‌‍‍‍‌‌‍‌‌‌‍‍‍‍‍‍‍‍‍‍‍‍‌‌‌‍‌‍‍‌‌‍‌‍‍‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‌‍‍‍‌‌‍‌‌‌‍‍‍‍‍‌‍‍‍‍‌‍‍‌‍‍‌ collections‍‍‍‍‍‌ of‍‍‌‌‌ EC2‌‍‌‌‍‌‌ instances‍‍‌ that‍‍‌ can‍‌ scale‌‌‍ in‌‌ or‍‍‍‌‌ out‌‍ to‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‌‍‌‍‍‌‌‍‌‍‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‍‍‍‌‍‌‌‍‌‌‌‌‌‍‍‌‌‌‍‍‍‌‌‍‌‌‌‍‍‍‍‍‍‍‍‍‍‍‍‌‌‌‍‌‍‍‌‌‍‌‍‍‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‌‌‍‌‍‍‌‌‌‌‌‌‌‍‌‍‌‌‍‍‍‌‍‍‌‌‍‌‍‌‌ meet‌‌‌ the application’s‌‍‌‌ needs.‍‌‍‌‌‍‌‌‌‍‌‍‍‌‌‍‌‍‍‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‍‌‌‍‌‌‌‍‌‍‌‌‌‍‌‌‌‍‌‍‌‍‌‌‍‌‍‍‍‍‌ An‌‌‌‍‍‍‍ Auto‌‌‍‌ Scaling‌ group‍‍‌‌ is‌‍ configured‌‍‍‍ with‍‌ the‍‌ three‍‍‌ key‍‍‌ settings:
- Minimum Capacity: It defines‌‌ the‌‍ least‌‍‍‌ number‍‌ of‍‍ EC2‌‍‌‍‍‌‌‍ instances‍ required‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‍‌‍‌‌‍‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‍‌‌‍‍‌‍‌‌‌‍‍‍‍‌‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‍‍‍‌‌‍‍‍‌‍‌‌‍‌‍ to‌‌ keep‍‌ the‍‌ application‍‍‌ running.‌‍‌ This‌‌‌‌‍ makes‍‍‌‍‌ sure‍‌ that‌‍ the‍‍‍‍ system‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‍‌‍‌‌‍‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‍‌‌‍‍‌‍‌‌‌‍‍‍‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‌‍‌‌‌‍‍‌‍‍‌‌‌‍‍‌‌‍‍‍‌‌‌‌‍‍ never‍‌‌‍ scales‍‍ below‍‍‍ this‍‌‌‍ threshold.‍‍‍‌‌‍‌
- Desired Capacity: It is‍‍‌‍ the‌‍ ideal‌‍‌‍ number‌‌ of‍‌ instances‌‍‍‌ needed‌ to‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‍‌‌‌‍‍‌‍‍‍‌‌‍‌‌‍‍‌‌‍‌‍‍‍‍‍‌‌‌‌‍‍‍‍‍‌‌‌‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‍‌‍‌‌‌‌‌‌‌‌‍‌‍‍‌‍‍‍‌‌‌‍‌‍‍‌‍‍‌ handle‍‌ the‌ current‌ workload,‍‍‌‌ which‍‍‍‌ Auto‍‌‌‍‍ Scaling‌‌‍‌‌‍‌ aims‌‍‍‍ to‌‍‌ maintain.‌‌‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‍‌‌‌‍‍‌‍‍‍‌‌‍‌‌‍‍‌‌‍‌‍‍‍‍‍‌‌‌‌‍‍‍‍‍‌‌‌‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‌‌‌‍‍‌‍‍‍‌‌‍‌‌‍‌‍‌‍‍‍‌‍‍‌‌‌‍‍‌‍ If‍‍‍‌ the‌ desired‌‌ capacity is not specified then it defaults‍‍ to‌‍‍ the minimum‍‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‍‌‌‌‍‍‌‍‍‍‌‌‍‌‌‍‍‌‌‍‌‍‍‍‍‍‌‌‌‌‍‍‍‍‍‌‌‌‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‍‍‍‌‌‍‌‌‌‍‌‌‍‍‍‌‌‌‌‌‌‍‍‍‍‌‌‌‌‍‍ capacity.‍‍‍‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‍‌‌‌‍‍‌‌‌‍‌‍‌‌‍‍‍‌‍‌‌‌‍‌‍‍‍‌‍‍‌
- Maximum Capacity: It sets‌‍ an‍ upper‍‌‌‌ limit‌‌‌ on‍‍‍ the‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‌‍‍‍‍‌‌‌‍‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‌‌‍‌‍‌‍‌‌‍‍‌‍‍‌‍‌‍‌‍‌‌‌‍‍‍‌‍‌‌‌‍‍‍‍‍‌‌‌‍‌‌‍‍‍‍‌‌‌‍‌‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‍‍‍‍‍‌‌‌‍‌‌‌‌‍‌‍‍‌‌‍‌‌‍‍‌‍‌‍‍‌‌ number‌‌‍‍ of‌‍‌‍ instances‍‍‍ that‌ can‌ be‍‍ launched,‌‍‌‍ preventing‍‍‌‌‌ over-scaling‍‌‌‍ and‍‍ controlling‌‌ costs.‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‌‍‍‍‍‌‌‌‍‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‌‌‍‌‍‌‍‌‌‍‍‌‍‍‌‍‌‍‌‍‌‌‌‍‍‍‌‍‌‌‌‍‍‍‍‍‌‌‌‍‌‌‍‍‍‍‌‌‌‍‌‍‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‌‌‍‌‌‌‌‍‍‌‌‍‌‍‌‌‍‌‌‍‍‌‌‍‍‍‍‌‌‌ 


#### Elastic Load Balancing (ELB)

It's basically a load balancer for EC2 instances.
ELB‍‍‍‌‍‍ uses‍‍‍‌ several‌‍ routing‍‌ methods:‌‍‍‌
- Round Robin: Distributes‌‍‌‍‌‌‌ traffic‌‍ evenly‌‍ across‍‌‍‌ all‍‌‍‍ available‌‍ servers‌‌‌ in‌‍ a‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‌‍‌‍‌‍‍‍‍‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‌‌‌‌‌‌‌‌‌‍‌‍‍‌‌‍‌‍‍‍‍‌‍‌‍‌‌‌‌‍‌‍‍‌‌‌‍‌‌‍‍‌‍‌‍‌‍‍‍‍‍‌‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‌‍‍‍‌‌‌‍‌‍‍‍‍‍‍‌‌‌‌‌‍‌‌‍‍‌‌‍‍‍ cyclic‌‌‍‌ manner.‌‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‌‍‌‍‌‍‍‍‍‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‌‌‌‌‌‌‌‌‌‍‌‍‍‌‌‍‌‍‍‍‍‌‍‌‍‌‌‌‌‍‌‍‍‌‌‌‍‌‌‍‍‌‍‌‍‌‍‍‍‍‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‌‍‍‍‌‌‌‍‌‍‍‍‍‌‍‍‌‍‌‍‍‌‍‌‌‌‍‌‍‌‍‌‍‍‌‍‌‍‌‍‍‍‍‍‌‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‍‌‌‌‌‌‌‍‌‌‍‌‌‍‍‍‌‌‍‍‌‍‍‍‍‍‌‍‌‌‍‍‌‍‌‍‌‍‍‍‍‍‌‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‍‍‌‍‌‍‌‌‍‍‌‌‌‌‌‌‌‍‌‌‌‍‌‍‍‍‍‌‌‌‍‌‍‍‌‍‌‍‌‍‍‍‍‍‌‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‌‌‌‌‍‍‍‌‌‍‍‌‍‌‌‍‍‌‌‌‌‍‌‍‌‍‌‍‍‌‌
- Least‍‍‌‌‍‍ Connections‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‍‍‌‍‌‌‍‍‍‌‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‍‌‌‍‍‍‌‌‍‌‍‌‌‍‌‌‍‍‌‌‍‍‌‍‌‍‌‍‍‍‍‍‌‍‌‍‍‍‍‌‍‍‌‍‌‌‍‍‍‌‍‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‍‌‌‌‌‍‌‌‌‍‌‍‌‍‌‌‍‍‌‍‍‍‌‍‌‌‍‍‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‍‍‌‍‌‌‍‍‍‌‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‍‌‌‍‍‍‌‌‍‌‍‌‌‍‌‌‍‍‌‌‍‍‌‍‌‍‌‍‍‍‍‍‌‍‌‍‍‍‍‌‍‍‌‍‌‌‍‍‍‌‍‌‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‌‌‍‌‌‍‌‌‌‍‍‍‌‍‌‌‍‌‌‍‍‍‌‍‌‌‍‍‍‌‌‍‍‌‍‍‌‍‌‌‍‍‍‌‍‌‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‌‍‌‍‍‍‌‌‍‍‍‍‌‍‍‌‌‍‌‌‍‍‌‌‌‍‍‍‍‍‌‍‍‌‍‌‌‍‍‍‌‍‌‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‌‌‍‍‍‍‌‌‌‌‍‌‍‌‍‌‍‌‍‌‌‌‍‌‍‍‍‌‍‌‌‍‍‌‍‍‌‍‌‌‍‍‍‌‍‌‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‌‌‍‍‍‌‍‍‍‍‍‌‍‌‍‌‍‍‍‍‌‌‍‍‍‌‌‌‌‌: Routes‍‌‌‍‌ traffic‌‍‍‍ to‌ the‌ server‌‌‍‌ with‌ the‍‍ fewest‌‍ active‌ connections,‍‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‍‍‌‌‌‌‍‍‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‍‍‍‌‍‌‌‍‌‍‌‍‍‍‍‍‌‌‌‌‌‌‍‌‌‌‌‌‍‍‌‍‍‍‌‌‍‍‍‍‍‍‍‍‍‌‌‌‌‍‍‍‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‍‌‌‌‍‌‍‌‌‍‌‌‍‌‍‍‍‌‌‌‍‌‍‍‌‍‌‍‍.
- IP‍‍‌‌‌‍‌‌ Hash‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‍‌‍‍‌‌‌‌‌‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‍‌‌‍‌‌‍‍‍‍‌‌‍‌‍‌‌‍‌‍‌‌‌‌‍‌‍‍‌‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‌‍‍‌‌‌‌‌‍‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‍‌‍‌‌‍‍‌‍‍‍‌‍‌‍‌‌‍‌‍‍‍‌‍‌‌‍‍‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‍‌‍‍‌‌‌‌‌‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‍‌‌‍‌‌‍‍‍‍‌‌‍‌‍‌‌‍‌‍‌‌‌‌‍‌‍‍‌‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‌‍‍‌‌‌‌‌‍‌‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‌‍‍‌‌‌‍‌‍‌‌‌‍‌‍‌‌‌‍‍‍‍‌‌‍‍‍‍‌‌‌‍‍‍‍‍‌‍‍‌‌‌‌‌‍‌‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‍‍‌‍‌‍‍‍‍‍‍‌‌‌‍‌‍‍‌‍‌‌‌‌‌‍‍‍‌‌‍‍‍‍‍‍‌‍‍‌‌‌‌‌‍‌‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‍‍‌‌‌‍‍‍‌‍‍‌‌‌‌‍‍‌‍‍‍‍‌‍‌‍‌‍‍‌‌‍‍‍‍‍‌‍‍‌‌‌‌‌‍‌‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‍‍‌‌‍‌‍‍‌‍‌‍‌‍‌‍‌‍‌‍‌‌‌‍‌‍‍‍‌‌‍: Uses‌‍‍‌ the‌ client’s‌‍‌‌ IP‍‌‍‌‌ address‌‌ to‍‌ consistently‍‍‌‌ route‍‌ traffic‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‌‍‌‌‍‌‍‍‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‌‍‌‍‌‍‍‌‌‍‌‍‍‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‍‍‍‌‍‍‍‍‍‍‌‍‌‌‍‌‍‍‌‍‍‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‍‌‌‌‍‍‍‌‌‍‍‌‍‌‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‍ to‍ the‌ same‍‌‌ server.‍‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‌‍‌‌‍‌‍‍‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‌‍‌‍‌‍‍‌‌‍‌‍‍‌‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‍‍‍‌‍‍‍‍‍‍‌‍‌‌‍‌‍‍‌‍‍‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‌‌‍‌‍‌‍‌‍‍‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‌‌‌‌‍‍‍‍‌‍‌‌‍‌‍‍‌‍‍‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‍‌‌‌‍‍‌‍‍‍‍‍‍‌‍‍‌‌‌‍‍‌‌‌‌‌‍‍‌‍‍‍‌‍‌‌‍‌‍‍‌‍‍‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‍‌‌‌‌‍‌‌‌‌‌‌‌‍‌‍‌‌‌‌‍‍‌‌‍‌‌‍‌‌‌‍‍‍‌‍‌‌‍‌‍‍‌‍‍‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‌‍‍‍‌‌‌‌‌‍‌‍‍‌‌‌‍‌‍‍‌‌‌‌‌‍‍‌‌‌‌
- Least‌‌‍‍‍‍‍ Response‍‌‍‌ Time‍‌: ‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‍‍‌‍‍‍‌‍‍‍‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‍‍‍‌‌‍‍‍‍‌‍‍‌‌‌‌‌‍‌‌‌‍‌‌‌‍‍‌‍‌‍‌‍‌‌‌‌‍‌‌‍‍‌‍‍‍‌‍‍‍‍‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‍‍‍‍‍‍‍‌‍‍‍‍‍‌‍‍‍‍‍‌‌‌‌‍‍‌‍‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‍‍‌‍‍‍‌‍‍‍‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‍‍‍‌‌‍‍‍‍‌‍‍‌‌‌‌‌‍‌‌‌‍‌‌‌‍‍‌‍‌‍‌‍‌‌‌‌‍‌‌‍‍‌‍‍‍‌‍‍‍‍‌‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‍‌‍‌‌‍‍‌‍‍‌‌‌‍‌‌‌‍‍‍‌‍‌‌‍‍‌‍‍‍‌‍‍‍‍‌‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‍‍‌‍‍‍‍‌‍‌‌‌‍‌‍‍‌‍‍‌‌‍‍‍‌‌‍‍‌‍‌‌‍‍‌‍‍‍‌‍‍‍‍‌‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‍‌‌‍‍‍‍‌‍‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‍‍‌‌‌‍‍‍‌‌‍‍‌‍‍‍‌‍‍‍‍‌‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‍‌‌‌‍‍‌‍‍‍‍‌‌‌‍‍‌‌‍‌‌‌‍‌‍‌‌Directs‍‌‍‍‍ traffic to the‌‌‌ server‌‌‍‍ with the‍‍‌ fastest‌ response‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‍‍‍‌‍‌‍‍‌‍‍‌‍‌‌‍‌‌‌‍‌‌‌‌‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‍‌‌‍‌‍‍‌‍‍‌‍‌‌‍‌‌‍‌‌‌‌‌‌‍‌‍‍‍‍ time,‍‌‍‌‌ minimizing‌‌‍‌ latency.‍‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‍‍‍‌‍‌‍‍‌‍‍‌‍‌‌‍‌‌‌‍‌‌‌‌‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‌‍‍‍‌‍‍‌‌‌‍‍‌‌‍‍‍‌‍‍‍‍‍‌‍‌‍‌‍‌‍‌‍‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‍‍‌‍‍‍‌‍‍‌‌‌‍‌‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‌‍‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‌‌‌‍‌‍‌‍‍‍‍‌‌‍‌‍‌‍‍‌‍‌‌‍‌‍‍‌‍‍‌‌‍‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‍‌‌‍‌‍‌‍‌‌‍‌‌‌‌‍‌‌‍‌‌‌‍‌‍‍‍‌‌‍‌‍


#### Messaging‌‍‍‌‌‌ and‌‍ Queuing‌‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‌‍‍‌‍‌‌‍‍‌‌‍‍‍‌‌‍‌‌‍‍‍‍‍‌‍‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‍‌‌‌‌‍‍‌‍‌‍‍‍‍‌‌‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‍‌‍‍‌‍‌‌‍‍‌‌‍‍‍‌‌‍‌‌‍‍‍‍‍‌‍‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‍‌‌‍‌‍‌‍‍‌‌‍‌‌‌‍‌‍‌‍‌‍‌‍‌‌‌‌‍‌‌‌‍‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‍‍‌‍‌‌‌‌‌‌‌‍‍‍‍‍‍‍‌‌‍‌‍‍‍‍‍‌‍‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‌‌‍‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‌‍‍‌‌‍‍‌‍‌‌‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‌‍‍‌‍‌‍‌‍‌‌‍‍‍‌‍‍‍‍‌‌‍‌‍‌‍‌‌‌‌‌

Amazon‍‌‍‌‍‍‍ EventBridge,‍‌‌‍‌‌‌ Amazon‌‌‌‌‌ SNS,‌‍‍‌ and‌ Amazon‌‌‌ SQS‌‍‌‌ are‌‌ AWS‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‌‌‌‍‌‍‍‌‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‌‌‌‍‍‌‍‌‍‌‍‍‍‍‌‌‍‍‌‍‌‌‍‌‍‌‌‌‌‍‍‍‍‍‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‌‌‍‍‍‌‍‍‌‌‍‌‍‌‍‍‍‍‍‌‌‌‍‍‌‍‌‌‌‍‌‍ services‍‍ that‍ help‌ different‌‍ parts‍‍‌‌‌ of‌‍‌ an‌‌ application‌‍‌‌ communicate‍‍‍‌‍‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‌‌‌‍‌‍‍‌‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‌‌‌‍‍‌‍‌‍‌‍‍‍‍‌‌‍‍‌‍‌‌‍‌‍‌‌‌‌‍‍‍‍‍‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‍‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‍‍‍‍‍‌‍‌‍‌‌‍‌‍‌‌‌‌‍‍‌‍‍‌‌‌‌‌‍‌‍ effectively‌‌‌ in‌‍ the‍‍ cloud.‍‍‍‍ These‌‌‌‌‌ services‌‍‌ support‌‍‍‌‍ building‌‍‌‌‍ event-driven‍‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‌‌‌‍‌‍‍‌‌‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‌‌‌‌‌‌‍‍‌‍‌‍‌‍‍‍‍‌‌‍‍‌‍‌‌‍‌‍‌‌‌‌‍‍‍‍‍‍‍‌‌‌‌‌‌‌‍‌‍‍‌‌‍‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‍‍‍‌‍‌‍‍‍‍‍‍‌‌‍‍‌‌‌‌‍‌‌‍‍‍‍‌‌‌‍‍ and‌ message-based‍‍‌‌ systems.‍‍‍ 

With‌‍‍‍‌‌ EventBridge,‍‌‌‌‌ you‍‌‌ route‌‍‌‍‌ events‍‌‌‌ from‌‍‍‌ sources‍‌‍ like‍‌ custom‌‌ apps,‍‌‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‍‌‍‌‌‍‌‌‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‌‌‍‌‍‌‍‍‍‍‍‍‌‌‌‍‌‌‍‍‍‍‍‌‍‌‍‌‍‌‌‌‌‌‍‍‍‌‍‍‌‌‍‍‌‍‌‌‍‌‌‍‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‍‌‍‌‌‍‌‍‌‍‍‌‍‍‍‍‍‌‍‌‍‌‍‍‌‍‍‌‌ AWS‌‌‌‍‍ services,‍‍‍‍‍‍‍ and‌‍‌‍‌ third-party‍‍‌‍‍‍‍ software‌‍ to‍‍‍‌ other‌‌ applications.‌‍‍‍‌‍ EventBridge‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‍‌‍‌‌‍‌‌‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‌‌‍‌‍‌‍‍‍‍‍‍‌‌‌‍‌‌‍‍‍‍‍‌‍‌‍‌‍‌‌‌‌‌‍‍‍‌‍‍‌‌‍‍‌‍‌‌‍‌‌‍‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‍‍‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‌‌‌‍‌‌‌‌‌‍‌‍‌‍ simplifies‌‍‍‌‌‌‌ the‌ process‌‌ of‍ receiving,‌‍‌‍ filtering,‍‍‍‍‌‌‍ transforming,‍‌‌‍‌ and‌‌ delivering‌‌‍‍ events,‍‍‍‌‍‌ so‍‍‍‌ you‌ can‍‌ quickly‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‌‌‍‍‌‍‌‌‍‌‌‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‍‍‍‌‌‌‌‍‌‍‌‍‍‍‍‍‍‌‌‌‍‌‌‍‍‍‍‍‌‍‌‍‌‍‌‌‌‌‌‍‍‍‌‍‍‌‌‍‍‌‍‌‌‍‌‌‍‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‍‍‍‌‌‍‍‍‌‍‍‌‌‍‌‌‌‍‌‍‍‌‌‌‌‌‌‌‍‍‌ build‌‌ reliable‌‌‍ applications.‌‌‌‍‌‍‌

Amazon‌‌‌‌ SQS‌‍‌‍ is‌‍‍‌ a‍ message‍‌ queuing‍‍ service‌ that‍‌ facilitates‍‌‍‍ reliable‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‍‍‍‌‍‍‍‍‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‍‌‌‍‍‌‍‌‍‍‌‌‌‍‍‌‍‍‌‍‌‍‍‍‌‍‍‍‍‍ communication‍‍ between‌‍ software‍‍ components.‌‍‌‌‌ It‍‍‍ can‍‍ send,‍‌‌‌‍‍‌‌ store,‍‌‍‌ and‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‍‍‍‌‍‍‍‍‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‌‍‍‌‍‌‌‍‍‍‌‍‍‍‍‌‍‌‍‍‍‌‌‌‌‍ receive‍‍‍‍ messages‍‍‍ at‍‌‍‍ any‌‌ scale,‍‍‌‌ making‌‌‍‌ sure‍‌‌ messages‍‌‌‍ are‍‍‍ not‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‍‍‍‌‍‍‍‍‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‍‌‌‍‌‍‍‍‌‍‌‍‍‌‌‍‍‌‍‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‍‍‍‌‍‍‌‍‍‌ lost‍‍‍‍ and‍‍ that‌‍ other‍‍‌‌ services‌‌‍‍‍ don't‌‌‌‍‍‌‌ need‍‍‌ to‌‍ be‍‍‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‍‍‍‌‍‍‍‍‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‍‌‍‌‍‌‌‍‍‌‍‌‍‍‍‍‍‍‌‌‍‍‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‌‍‍‍‍‌‌‌‌‌ available‌ for‌‌‍‍ processing.‍‌‌‍‌ In‍‍‌‍ Amazon‌‍‍‌ SQS,‌‍‍‍‍‍ an‍‍‌‍ application‍‌‌‍ places‌‍‌‌ messages‌‌‌‍ into‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‍‍‍‌‍‍‍‍‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‌‌‍‍‌‍‍‍‍‌‍‍‍‌‌‌‍‌‌‍‍‌‌‍‍‍‍‌‍‌‌‍‍‌‍‌‍‍‌‌‌‌‌‌‍‍ a‍ queue,‌‌‍‌‍ and‌‍ a‍ user‌‍ or‍‌‍ service‍ retrieves‍ the message,‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‍‍‍‌‍‍‍‍‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‍‌‌‍‍‌‍‌‍‍‌‌‌‍‍‌‍‍‌‍‌‍‍‍‌‍‍‍‍‍ processes‌‍‌‌ it,‌‍‌‌ and‍‍ then‌‌‌ removes‌‍ it‌ from‌‌ the‌ queue.‌‌‌‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‌‌‍‍‍‍‌‍‍‍‌‍‍‍‍‍‍‍‍‍‌‍‍‍‍‌‌‍‍‌‌‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‌‍‍‍‌‌‌‍‍‌‍‌‌‍‍‍‌‍‍‍‍‌‍‌‍‍‍‌‌‌‌‍

Amazon‍‌‍ SNS‍‍‍‌‌ is‌‌ a‌ publish-subscribe‍‌ service‌ that‌‌‌ publishers‍‍‍‌‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‌‍‍‌‌‍‌‌‌‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‌‌‌‍‍‌‌‌‍‍‍‌‌‍‍‌‌‌‍‍‍‌‍‌‌‍‌‍‌‍‌‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‌‌‌‌‍‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‌‌‌‍‌‍‌‍‍‌‍‍‍‌‌‍‌‍‍‌‍‍‍‌‍‌‍‌‌‌‌‌‍‌‍ use‌‌ to‍‍ send‍ messages‌ to‍‌ subscribers‍‌‌‍‍ through‍‍ SNS‍‌‍‍ topics.‍‍‍‍‌‍‍ In‌‍‍‌ Amazon‌‍‍‍ SNS,‍‌‌‍‌‍‌‌ subscribers‌‍‌‌‍ can‌‍‍‌ include‍‍‌‌ web‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‍‌‍‍‌‌‍‌‌‌‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‍‌‌‌‌‌‌‌‍‍‌‌‌‍‍‍‌‌‍‍‌‌‌‍‍‍‌‍‌‌‍‌‍‌‍‌‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‌‌‌‌‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‌‍‍‍‍‍‍‍‍‌‌‌‍‍‍‍‍‍‍‌‍‍‌‍‍‌‍‌‌‍‌‍‌‌‌‌‍‌‌‌‍‍‌‌‍ servers,‌‌‍‌‍ email‌‍‌‌‌‌‌ addresses,‌‌‍‌‍‍ Lambda‍‌‌‌‍‍ functions,‍‍‌‍‍‍ and‌‌‍‍‍ various‌‍‍‍‍ other‌‌‌ endpoints.‍‍‌‍‌


#### Launching EC2 Instance

I tried to launch an EC2 instance in my AWS project (which has free credits). 
Firstly I navigated to the EC2 Page, which takes me to the EC2 dashboard. There is a "Launch Instance" button which I pressed. 
Now I have to configure the instance. Here i put the name of the instance, and now comes the part which I don't understand for now, choosing an AMI and architecture, so I just left them default (Amazon Linux AMI and 64-bit architecture).
Next is to choose the instance type which I also don't know yet so i left it as default (t3.micro).
Next is choosing the key pair that will allow me to securely connect to my instance. There is a option to create a new key pair, i created one and named it 'ec2'. It created the key pair and prompted me to download the `ec2.pem` file which is the private key I will require later to connect to the instance.
Next, are the network settings, which I also don't understand yet so I left them default. Here I can create a new security group or use an existing one, i created a new one with the option "Allow SSH Traffic [Anywhere 0.0.0.0/0]" this will make it so that anyone can connect to the instance from anywhere as long they have the private key. 
Next comes the "Configure Storage" tab which I also left as default.

In the right side I can now click the "Launch Instance" button to launch the instance.
In the Instances tab of EC2 i can see the instance running. After selecting the instance's box I can go to Actions->View details to see the instance's details. 

To connect to the instance I used the following command:
```
ssh -i "ec2.pem" ec2-user@ec2-18-201-118-201.eu-west-1.compute.amazonaws.com
```
- `-i "ec2.pem"` : The -i flag indicates the private key file needed to authenticate the connection.
- `ec2-user` – This is the username for logging into the instance. For Amazon Linux instances, the default username is `ec2-user`.
- `ec2-18-201-118-201.eu-west-1.compute.amazonaws.com` – This is the public address of the instance (the public DNS), which includes the public IPv4 address and the AWS Region.

After that I stopped the instance and then terminated it.

### AWS Lambda

Lambda‍‌‍‌‍ is‍‌ a serverless‌‍‍ compute‍‌ service‍ that‍ runs‌‍‌ code‌‌‍ in‍‍ response‍‌ to‌‍‍ events‍‌ without‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‌‌‌‍‌‌‌‌‌‌‌‌‌‌‌‌‍‌‍‌‌‍‍‍‍‌‍‌‍‌‌‌‌‌‌‌‌‍‌‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‍‍‍‌‌‌‍‍‍‍‍‍‌‌‌‌‌‍‌‍‍‍‌‌‍‍‌‌‍‍‍‌‌‌‍‌‍‌‌ the‍‌ need‍ to‍ provision‌‍‍‍‌ or‍‍ manage‍‍ servers.‍‌ It‌‌‍‌ automatically‍‍‍ manages‌‍ the‍ underlying‌‍‍‌‍ infrastructure,‌‍‍‌‌‌‌ scaling‌‍‌‌ resources‌‌‌ based‌‍‌ on‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‌‌‌‍‌‌‌‌‌‌‌‌‌‌‌‌‍‌‍‌‌‍‍‍‍‌‍‌‍‌‌‌‌‌‌‌‌‍‌‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‌‌‌‌‌‍‍‍‌‍‍‌‌‍‌‌‍‌‌‌‍‌‍‌‍‌‍‌‌‍‌‌‍‍‌‌‍‌‍ the‍ volume‍‌‍‌ of‍‌ requests.‌‍‍‍‌‍‌ It only‌ charges for‌‌ the‌ compute‌‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‌‌‌‍‌‌‌‌‌‌‌‌‌‌‌‌‍‌‍‌‌‍‍‍‍‌‍‌‍‌‌‌‌‌‌‌‌‍‌‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‍‌‌‍‍‌‌‌‍‌‍‍‍‍‌‌‌‌‌‌‍‍‍‌‍‍‌‌‌‍‌‍ time‌‍ consumed,‌‍‍‍‍ down‍‍ to‌‍ the‍ millisecond.‌‍‍‍‌ Lambda‌‍‍ handles‌‌‌‌‍ execution,‍‍‍‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‌‌‌‍‌‌‌‌‌‌‌‌‌‌‌‌‍‌‍‌‌‍‍‍‍‌‍‌‍‌‌‌‌‌‌‌‌‍‌‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‍‍‍‌‌‍‌‌‌‍‌‍‍‌‌‌‌‍‌‍‌‍‍‍‍‌‌‍‍‌‌‍‍‌‌‍‌‌‍ scaling,‍‍‌‍‌‌‍ and‌‍‍‌ resource‍‌‍ allocation.‍‌‍‍‌‍‍
