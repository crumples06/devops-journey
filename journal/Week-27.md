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



## Cloud Computing

### AWS SQS

There are 2 types of queues, standard and FIFO. 
Standard queues support a nearly unlimited number of transactions per second per API request. Occasionally more than one copy may be delivered of a message, and sometimes the messages may appear a bit out of order. It happens very little and increases in chance as the throughput increases. Standard queues are useful when very high throughput is important.
FIFO queues support up to 3000 messages per second, each message is delivered exactly once, and message order is preserved. The name of a FIFO queue must end with the .fifo suffix.

In FIFO queues, there is a feature called deduplication id. It stops the same message from being delivered more than once when a producer retries a send. There are 2 types:
- User-supplied ID: User sets `MessageDeduplicationId` on each send. It's required unless the queue has content-based deduplication enabled.
- AWS-generated ID: Creator enables `ContentBasedDeduplication` on the queue, and SQS builds the ID from a SHA-256 hash of the message body.

There is also encryption option when setting up SQS. I can also define access policy for the queue for who can send messages to the queue and who can receive messages from the queue, by default both are set to "Only the queue owner".

After creating I can send messages in it, when sending a message I have to enter 2 compulsory fields namely "Message Body" and "Message group id" (latter is only for FIFO). The message group ID specifies that a message belongs to a specific FIFO message group. Messages that belong to the same message group are always processed in a strict order relative to the message group. 
Optionally I can also add "Message attributes" which are structured metadata (such as timestamps, geospatial data, signatures, and identifiers) that are sent with the message. Each message can have up to 10 attributes. They have an Attribute name, Data type, Custom Type, and Value. 
