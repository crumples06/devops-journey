# Week - 24
*14/12/26 - 20/12/26*

## DSA

### Bit Manipulation

#### Counting Bits

Given an integer `n`, return an array `ans` of length `n + 1` such that for each `i`, `ans[i]` is the number of 1's in the binary representation of `i`.

Right-shifting a number by 1 drops its last bit and leaves every other bit unchanged. Take 13 (`1101` in binary): `13 >> 1` is 6 (`110`). So the bit count of 13 equals the bit count of 6 plus the dropped bit, which was 1.
In general: `popcount(i) = popcount(i >> 1) + (i & 1)`.
Since `i >> 1` is always less than `i`, by the time we compute `ans[i]`, the value `ans[i >> 1]` is already in the array.

#### Hamming Distance

The Hamming distance between two integers is the number of positions at which the corresponding bits are different. Given two integers `x` and `y`, return the Hamming distance between them.

XOR gives a 1 exactly where two bits differ, so `x ^ y` marks every differing position, and the problem becomes counting the set bits in that result.
To count them efficiently, the code uses `n & (n - 1)`. Subtracting 1 flips the lowest set bit to `0` and turns all the zeros below it into `1`s, while the bits above stay the same. ANDing with the original `n` therefore wipes out that lowest `1` and leaves everything else unchanged. Repeating this until n is `0` removes one set bit per iteration, so the number of iterations equals the Hamming distance.

### Matrix

#### Spiral Matrix
Given an m x n matrix, return all elements of the matrix in spiral order.

The spiral is a series of rectangular layers. The outermost layer is the matrix border; after traversing it, a smaller rectangle remains, and we peel layers inward one at a time.

Four boundary variables—top, bottom, left, and right—mark the unvisited region. Each layer is traced with four sweeps: traverse the top row left to right, then move top down; traverse the right column top to bottom, then move right left; traverse the bottom row right to left (if rows remain), then move bottom up; and traverse the left column bottom to top (if columns remain), then move left right.

The "if" checks on steps 3 and 4 are what keep single-row and single-column layers correct. After moving top down, the top and bottom boundaries may have crossed.



