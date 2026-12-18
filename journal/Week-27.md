# Week - 24
*14/12/26 - 20/12/26*

## DSA

### Leetcode

#### Longest Non-Decreasing subarray after replacing at most one element

You are given an integer array nums. You may replace at most one element with any integer. Return the length of the longest non-decreasing subarray possible after at most one replacement.

At first I thought this is a simple traversal problem where I have to traverse the array and check for the longest increasing subarray with one mistake i.e. one decreasing element which I can do using a flag, but it did not work since it does not consider all the possibilities.
The actual solution is making 2 arrays `prefix` and `suffix` which store the max length of non decreasing subarray ending and starting at an index `i`. `prefix` can be made using a single traversal in forward direction and `suffix` can be made using a single backward traversal. 
The left run ends at `i-1` and the right run starts at `i+1`. The `nums[i]` can bridge them only if `nums[i-1] <= nums[i+1]`. Then the combined length is `prefix[i-1] + 1 + suffix[i+1]`. This also will require a single forward traversal comparing `nums[i-1] <= nums[i+1]`.

### Longest arithmetic sequence after changing at most one element

Given an integer array nums, find the length of the longest arithmetic subarray you can obtain by replacing at most one element with any value. An arithmetic subarray has a constant difference between consecutive elements.

First, precompute two arrays in O(n): prefix[i] is the length of the longest arithmetic run ending at index i, and suffix[i] is the length of the longest arithmetic run starting at index i. Each is built with a single pass by extending the previous value whenever three consecutive elements have equal differences.

Then loop over every index i, treating it as the element we replace. First, we consider simply extending an existing run into i, giving prefix[i-1] + 1 or suffix[i+1] + 1. Next, we try an actual replacement: nums[i-1] and nums[i+1] must connect through a new value, so the gap nums[i+1] - nums[i-1] must be even, and the new common difference is d = gap / 2. If the run ending at i-1 already has difference d, we extend it by prefix[i-1] - 1; if the run starting at i+1 has difference d, we extend it by suffix[i+1] - 1. We start with length 3 (the bridged triple) and take the maximum over all i. For n ≤ 2, just return n.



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


### AWS Containers‍‍‍‍‍‍‌‍ and‌‍ Orchestration‌‌‌‍

Container orchestration services manage the lifecycle of containers including starting, stopping, and running them across a cluster. These orchestration services automatically scale containers out and in. They also handle recovery from failures, updates, and monitoring. 

On AWS there are 2 main orchestration options namely, Amazon ECS and Amazon EKS. 
ECS stands for Elastic Container Service. It's ideal if I want something streamlined and integrated, but I can still define my container's images and resources, such as EC2 instance types and load balancers. ECS automatically manages the containers and their infrastructure. 
EKS stands for Elastic Kubernetes Service. It makes it convenient to run Kubernetes clusters on AWS. 

Amazon ECR (Elastic Container Registry) is a registry that stores container images. From there a container orchestration tool can pull the container image and deploy it. 

To run the containers there are 2 options Amazon EC2 and AWS Fargate. 
EC2 provides me full control but i'll need to manage the underlying infrastructure.
Fargate is serverless, AWS manages the servers and I only need to worry about my containers. 

Steps:
1. Uploading container image to ECR
2. Pick an orchestration service, either ECS or EKS
3. Choosing compute option, either EC2 or Fargate


### AWS Elastic‌‍‍‌‍ Beanstalk‍‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‍‌‍‍‍‍‍‌‌‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‍‌‍‍‍‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‍‌‌‌‌‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‍‍‍‍‌‌‍‌‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‍‍‍‌‌‌‍‌‌‌‍‍‌‌‍‌‍‌‍‌‌‌‌‌‍‌‌‍‍‍‍‌‌‌‌‌‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‍‌‍‍‍‍‍‌‌‍‌‌‌‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‍‌‍‍‍‌‍‍‍‍‌‍‌‍‌‌‌‍‌‌‌‍‍‌‌‌‌‌‍‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‍‍‍‍‌‌‍‌‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‌‌‌‌‌‍‍‍‍‌‌‍‍‌‍‌‍‌‍‌‍‌‌‌‌‍‌‌‌‌‍‌‍‌‌‍‌‍‍‍‌‍‍‌‍‍‍‍‍‌‌‍‌‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‌‌‍‌‌‍‍‌‌‌‍‍‍‍‍‍‌‍‌‍‌‌‍‍‍‌‍‍‌‍‍‌‍‍‌‍‍‍‍‍‌‌‍‌‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‍‍‍‌‌‍‌‍‍‌‌‌‌‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‌‌‌‌‌‌‌‍‍‍‍‌‍‍‌‍‍‍‍‍‌‌‍‌‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‍‍‌‍‍‌‍‍‍‍‍‌‌‌‍‍‍‌‍‍‌‍‌‌‌‍‌‌‌‌‍‌‌‌‍‌‌‌‌‍‌‍‍‍‌‌

I can upload my code, and‌‍ Elastic‌‍‌‍ Beanstalk‍‍‌‌ automatically‍‌‌‌ handles‍‌ the‌‌‍ provisioning‍‍‍‌ of‌‌‌‍‍ infrastructure,‍‌‍‌‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‍‌‍‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‌‌‌‌‌‌‍‌‌‌‍‍‌‌‌‍‍‌‍‍‍‌‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‍‌‍‌‌‍‍‍‍‍‍‌‍‍‌‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‍‍‍‌‍‍‌‌‌‍‌‍‍‍‍‍‍‌‌‌‌‍‍‌‍‌‌‌‌‌ scaling,‍‌‌‍ load‌‌ balancing,‌‌‍‍‍‍‌ and‌‌‍‍ application‌‌‌‌ health‍‍‍‍‍ monitoring.‍‌‌‍‍ It‌‌‌‍ provides‍‌‌‍ full‌‌‍‌ control‍‌‌‌ over‍‌ the‌‌‍‌ underlying‍‌‌‍‍ AWS‌‌‍‍ resources‍‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‍‍‍‌‍‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‌‌‌‌‌‌‍‌‌‌‍‍‌‌‌‍‍‌‍‍‍‌‍‍‍‍‌‌‌‍‌‍‍‍‌‌‍‌‍‌‍‌‌‍‍‍‍‍‍‌‍‍‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‍‍‍‌‌‌‍‍‍‍‍‌‌‌‌‍‍‍‌‍‍‍‌‍‍‍‌‍‌‍‌‍‌‌‍‌‍‍‌ while‍‍‍‍ automating‌‌‌‌‍‍ many‌‌‍ operational‍‌‌‍ tasks.‌‍‌‍‌‍‌
It is good for deploying‍‍ and‍ managing‌‌‍ web‌‌ applications,‍‌‌‌‌ RESTful‍‌‌ APIs,‍‍‌‍‍‌‌ mobile‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‌‍‍‍‌‍‌‌‌‍‍‍‌‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‍‍‍‌‍‌‍‍‍‌‍‍‌‍‍‍‍‍‌‍‍‍‍‌‍‍‌‌‍‌‍‍‍‍‌‍‌‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‍‌‍‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‍‍‍‌‌‌‍‍‍‍‌‍‌‌‍‌‌‌‍‍‍‌‌‍‌‌‌‌‍‍‍‌‍‍‌‍‍‌‍ backend‌‍ services,‍‍‌‍ and‌ microservices‌‌‌‍‍ architectures.


### AWS‌‍‍‍‌ Batch‌‌‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‍‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‍‍‍‌‍‍‌‌‍‌‌‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‍‌‌‌‌‌‌‌‍‌‍‌‍‌‌‌‍‍‌‍‌‍‍‍‌‍‍‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‍‍‍‌‌‌‍‍‌‍‌‌‌‌‍‌‍‍‍‍‌‌‌‌‍‍‌‌‌‌‍‌‍‍‌‍‍‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‍‌‍‍‍‌‍‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‍‍‍‌‍‍‌‌‍‌‌‌‌‍‌‍‍‍‌‍‌‍‍‌‍‌‍‌‌‌‌‌‌‌‍‌‍‌‍‌‌‌‍‍‌‍‌‍‍‍‌‍‍‍‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‌‌‌‌‌‍‍‌‍‌‌‍‌‌‍‍‍‌‌‍‌‌‍‍‌‍‌‌‌‍‌‌‍‌‌‍‍‍‍‌‌‍‍‌‍‌‍‍‍‌‍‍‍‌‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‍‌‌‍‍‌‍‌‍‌‍‌‍‌‌‌‍‌‌‍‍‌‍‌‍‍‍‍‍‌‌‍‌‌‍‍‌‍‌‍‍‍‌‍‍‍‌‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‍‍‍‌‌‍‌‌‌‌‌‌‍‌‌‌‍‌‌‍‍‌‌‌‌‌‌‌‌‌‍‍‌‍‌‌‌‌‌‌‌‍‍‌‍‌‍‍‍‌‍‍‍‌‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‍‍‌‍‍‌‍‍‍‍‍‌‌‌‍‌‍‌‌‍‌‌‌‌‍‌‌‌‌‌‌‌‌‍‌‌‌‌‍‍‍‌‌‌‌‍

It is used to run batch computing workloads on AWS. It‍‍‌‍ automatically‌‌‍‌‌ schedules,‍‍‍‍‍‌‌ manages,‍‌‌ and‍‌‌‍ scales‍‍‌ compute‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‌‍‍‍‍‍‍‌‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‍‍‍‍‌‌‌‍‌‍‌‌‌‍‍‌‍‌‌‍‌‌‍‌‍‌‌‍‌‌‍‍‌‍‍‌‌‍‍‍‍‌‍‍‍‍‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‌‌‌‌‌‍‍‍‌‍‌‌‌‌‍‌‍‍‌‍‍‌‌‌‌‍‌‌‍‍‍‌‍‌‍‍‍‌‍ resources‌‌ for‍‌ batch‌‍‍‍ jobs,‍‌‌‍‍‌‌ optimizing‌‍‌‍‌‌‌ resource‌‍‍ allocation‍‌‍‍ based‍‌‍‍‌‌ on‌‍‌‍‍ job‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‍‍‌‍‍‍‍‍‍‌‌‍‍‍‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‍‍‍‍‌‌‌‍‌‍‌‌‌‍‍‌‍‌‌‍‌‌‍‌‍‌‌‍‌‌‍‍‌‍‍‌‌‍‍‍‍‌‍‍‍‍‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‍‌‍‍‌‍‍‌‍‍‌‌‍‍‌‍‌‍‍‍‍‌‌‍‍‍‌‍‍‍‍‍ requirements.‌‍‍‌‍‍‍‍‌‍‍‍‍‍‍‌‌‍‍‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‍‍‍‌‌‍‌‌‌‍‍‌‌‍‌‍‌‌‍‌‍‌‍‌‍‌‌‌‍‌‍‌‌‌‌‍‌‍‍‍‍‍‌‍‍‍‍‍‍‌‌‍‍‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‍‍‌‍‍‌‍‍‍‍‍‌‌‌‌‍‍‌‌‍‌‌‍‍‌‍‍‌‌‍‌‌‌‍‍‍‍‍‌‍‍‌‍‍‍‍
It is good‍‌‌‌‌‍‍ for processing‌‌‌‍‍‌ large-scale,‍‌‍‍‍‍‍ parallel‍‍‍ workloads‌‌ in‍‍ areas‍‌‌‌ like‍‌ scientific‍‌‌‍ computing,‌‍‌‍ financial‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‍‌‍‌‍‌‌‍‌‍‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‍‍‌‌‍‍‍‍‍‌‌‌‌‌‍‍‍‍‌‌‍‌‍‌‌‌‌‍‍‌‍‌‍‌‌‌‍‌‍‌‍‍‌‍‌‍‌‌‍‌‍‌‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‍‍‍‌‌‌‍‍‌‌‌‍‍‌‍‍‍‌‍‌‍‌‌‍‌‍‌‍‌‌‍‌‌‍‍‍‍‍‌ risk‌‌‍‍ analysis,‍‌‌‌ big‌‍ data‌‍‌‍‌ processing,‌‌‍‌ machine‌‍‍‍ learning‌‍‌‌ training,‌‌‍ etc.


### Amazon‍‍‍‍ Lightsail‍‍‌‍

It offers virtual‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‍‌‌‌‌‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‍‍‌‌‌‌‌‍‌‌‌‌‍‌‌‌‌‌‌‍‍‍‍‍‍‍‌‌‍‍‍‍‍‍‌‍‌‍‍‌‌‍‌‍‌‌‌‌‌‍‍‍‍‍‌‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‍‍‍‌‌‌‍‍‍‌‌‌‌‌‌‍‍‌‍‍‌‌‍‌‌‍‌‍‍‌‍‍‌‌‍‍‌‌‍ private‌‍‌‌ servers‌‌‌‍ (VPSs),‌‌‍‌‍ storage,‍‌‍‌ databases,‌‍‌‍‍ and‍ networking‌‌‌‌ at‌‍‌ a‌‌‍‌‌ predictable‍‍‍‍‍ monthly‌‍‍‍ price.‌‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‍‌‍‌‌‌‌‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‍‍‌‌‌‌‌‍‌‌‌‌‍‌‌‌‌‌‌‍‍‍‍‍‍‍‌‌‍‍‍‍‍‍‌‍‌‍‍‌‌‍‌‍‌‌‌‌‌‍‍‍‍‍‌‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‌‌‌‌‌‍‍‌‍‌‌‍‌‌‌‌‌‍‍‌‍‌‌‌‍‍‍‌‌‍‌‍‌‌‍‍‌‌‌ 
It is good‌‌‍‍‍‍ for basic‍‌‌‍ web‍‌‍ applications,‌‌‌‍ low-traffic‍‍‍‌‌ websites,‍‌‌‌ development‌‍‌‍‌‍ and‍‌ testing‌‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‍‌‌‍‌‌‍‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‌‍‌‌‌‌‌‍‍‍‍‌‍‍‍‍‍‌‍‍‌‍‍‌‌‌‍‍‍‌‍‌‌‍‌‌‍‌‌‌‍‍‌‍‌‌‍‌‌‍‌‌‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‌‍‍‍‍‍‌‌‌‍‍‌‍‍‌‌‌‌‌‌‌‍‍‌‌‍‌‍‌‍‌‍‌‌‌‍‌‌‍‍‍‍ environments,‌‍‌‍‍‌ small‍‌‌‌ business‌‍ websites,‍‍‍‌ blogs,‍‌‍‌ and‌‍‌‌ learning‍‍‍‍ cloud‍‌‌‍‍ services‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‌‌‍‍‌‍‌‌‍‌‌‍‌‌‍‌‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‌‌‌‍‌‌‌‌‌‍‍‍‍‌‍‍‍‍‍‌‍‍‌‍‍‌‌‌‍‍‍‌‍‌‌‍‌‌‍‌‌‌‍‍‌‍‌‌‍‌‌‍‌‌‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‌‌‌‌‌‍‍‍‍‍‍‍‍‍‍‍‍‍‌‌‌‌‌‍‍‍‌‍‌‌‌‌‍‌‍‍‍‌‍‌‌‍‍‌‍‌‌‍‌‌‍‌‌‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‍‌‍‍‌‍‍‍‍‍‌‌‍‌‌‍‌‍‍‌‍‍‍‍‌‍‍‍‌‌‌‌‍‍‌‍‌‌‍‌‌‍‌‌‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‍‍‍‌‌‍‌‍‌‌‍‍‍‌‍‍‍‍‍‍‌‍‍‌‌‌‌‌‍‍‌‍‍‌‍‌‌‌‌‌‌‍‍‌‍‌‌‍‌‌‍‌‌‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‍‍‌‍‍‌‍‍‍‍‍‌‌‌‌‍‌‌‌‌‌‌‌‌‍‌‌‌‍‌‌‍‍‌‍‍‌‌‌‍‌‌‌‌‌‍.


### AWS‌‌‌‌ Outposts‍‌

It extends‌‍‌ AWS‌‌‌‍ infrastructure‌‌‍‍ and‌‌ services‍‌ to‍‌‌‌ on-premises‌‍‍‌‌‍‍‌ data‌‌‍‌ centers.‌‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‍‍‌‌‍‌‌‍‌‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‍‌‍‍‍‌‌‍‍‌‌‌‌‌‍‌‌‍‌‌‌‌‍‌‍‌‌‍‌‍‌‍‌‌‌‍‌‌‍‍‍‌‍‍‍‌‌‍‌‌‍‌‌‌‍‍‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‌‌‌‌‌‍‍‌‌‌‍‍‌‍‍‍‌‌‍‍‍‌‍‌‌‍‌‍‌‌‌‍‌‍‍‍‌‌‍ It‍‍‍‌‌ provides‌‌‍‍‌ a‌‍‍ consistent‍‍‍‌‍‌‌ experience‍‌‍‍ between‌‍ on‍ premises‍‍‍ and‍‌ the‌‌ AWS‌‍‌‌ Cloud,‍‍‌‌‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‍‍‌‌‍‌‌‍‌‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‌‍‍‍‌‌‍‌‍‍‌‌‍‍‌‍‍‍‌‌‍‍‌‌‌‌‌‍‌‌‍‌‌‌‌‍‌‍‌‌‍‌‍‌‍‌‌‌‍‌‌‍‍‍‌‍‍‍‌‌‍‌‌‍‌‌‌‍‍‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‍‍‍‍‌‍‍‌‌‌‍‍‌‍‌‌‍‍‌‍‌‍‌‍‍‌‌‌‍‍‌‍‍‌‍‍‍‌‌‌‍‌‌‌‍‍ offering‍‌‌‍‍ compute,‍‍‌‌ storage,‌‍‍‌‌‍‍‌ and‌‍‌‍ networking‍‌‍‌‍ components.‍‌‌‍‍‍‍‍‌‍‍‍‌‌‍‌‌‍‌‌‌‍‍‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‍‍‍‌‌‍‌‍‌‌‌‌‌‍‌‍‌‍‌‍‌‍‍‍‍‍‌‌‌‍‌‍‌‌‍‍‍‌‍‍‌‍‍‍‌‌‍‌‌‍‌‌‌‍‍‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‍‍‌‍‍‌‍‍‍‍‍‌‌‌‌‌‍‍‌‌‌‍‌‌‍‍‍‌‍‍‌‍‌‌‌‌‍‌‌‌‌‌‍‍‍‌


### CloudFormation

CloudFormation‍‍‍‍‌‍‌‍‍ helps‌‌ model‍‍‌‌ and‍‌‍‍ set‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‌‍‌‍‌‍‍‍‍‌‌‌‌‌‌‍‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‍‌‍‍‍‌‌‍‌‌‌‍‍‍‍‌‍‍‌‍‌‍‍‌‌‌‍‍‍‍‍‌‍‍‍‌‍‌‌‍‌‍‍‍‍‍‌‍‌‍‌‌‌‍‌‍‍‌‌‌‌‍ up‌‍‌‌ AWS‌‌‍‌‍ resources‍‌‍ so‌‍‍ that‍‌ I can‍‌‍‌‌‌‌ spend‍‍‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‌‍‌‍‌‍‍‍‍‌‌‌‌‌‌‍‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‍‌‍‍‍‍‌‍‌‌‌‍‍‍‍‍‌‍‍‍‌‌‍‍‍‍‌‌‌‍‍‍‌‌‍‍‍‍‍‍‍‍‍‌‌‌‌‍‌‌‌‍‌‌‌‌‌‌‍‌‌‌ less‍‌ time‌‍‍ managing‍‌ those‍‌‌‌ resources‌‌‍‍‌ and‍‍‌ more‌‍‌ time‌‌ focusing‌‌ on‌‍ applications‍‍‍‌ that‌‌‍‌ run‌ in‌‍‍‌ AWS.‍‌‌‌‌‌‍‌ With‌‌‍ CloudFormation,‍‍‍‍‌‍‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‌‍‌‍‌‍‍‍‍‌‌‌‌‌‌‍‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‍‌‍‍‌‌‌‍‌‌‌‍‍‍‍‌‌‌‌‌‍‍‍‍‌‍‌‍‍‍‌‌‌‌‌‌‌‌‍‍‌‍‍‌‍‌‌‌‌‌‌‌‍‌‌‌‍‍‍‍‍‍ I can‍‌‍ define‍‌‍‌‌ infrastructure‌‌‌‌‌‌‌ as‌‍‌ code.‍‍‍‌‍ I create‍‌‌ a‌‍‍‍ template‍ that‌‌ describes‍‌‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‌‍‌‍‌‍‍‍‍‌‌‌‌‌‌‍‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‍‌‍‍‌‍‌‍‌‌‌‍‍‍‍‌‌‌‍‌‌‌‍‍‌‍‌‌‌‌‍‍‌‍‌‍‌‍‍‍‌‍‍‍‌‍‍‍‌‌‍‍‌‍‌‌‌‍‍‌‍‌ all‍‌ the‍‌‍‍‍ AWS‍‍‌‌‍ resources‍‌‌ that‌‍ I want‌‌ (like‌‍‍‍ Amazon‍‍‌‍ Elastic‍‍‍ Compute‌‌‍ Cloud‌‌‍ (Amazon‌‍‌‍‌‍‍‌‍‍‌‍‍‌‌‍‌‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‍‍‌‌‍‍‍‍‌‌‍‌‍‍‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‌‌‍‍‍‍‌‌‍‍‍‍‌‍‌‍‌‍‌‍‍‍‍‌‌‌‌‌‌‍‍‍‌‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‌‍‌‍‌‍‌‌‍‌‌‌‍‍‍‍‌‍‌‍‌‌‍‍‌‌‌‍‍‌‍‍‌‌‍‍‍‍‍‍‌‍‍‍‌‍‌‌‌‌‌‌‍‍‌‌‌‍‍‍‍‍‍ EC2)‍‍‌‍‌‍‍‍‍‍ instances),‍‍‍‌‌ and‌‌‍ CloudFormation‍‍‍‌‌‍ takes‌‍‌‌ care‍‌‌‍‌ of‍ provisioning‍‍‌‌ and‌‌‍ configuring‍‍‍‍ those‌‍‌‌ resources‌‍.
