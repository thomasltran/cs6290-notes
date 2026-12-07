# Advanced Caches

Improving the performance of caches is done by improving the hit rate, improving the miss rate, or improving the miss penalty. The methods to implement these improvements in discussed in this lesson.

## Improving Cache Performance

Three methods for improving cache performance can be derived from the AMAT equation:

AMAT = Hit time + Miss Rate * Miss Penalty

Improvement Methods:

- Reduce Hit Time
- Reduce Miss Rate
- Reduce Miss Penalty

## Reduce Hit Time

- reduce cache size
    - bad for miss rate
- reduce cache associativity
    - bad for miss rate

- Overlap cache hit with another hit
- Overlap cache hit with TLB hit
- Optimize Lookup for Common Case
- Maintain Replacement State Quicker

## Pipelined Caches

Pipelining caches = Overlapping a cache hit with another hit

- if multiple cycles to access cache
    - access comes in cycle N (hit)
    - access comes in cycles N + 1 (hit); has to wait

Hit Time = Actual Hit + Wait Time

To pipeline a cache:

Partition the task into 3 stages:

- Stage 1 - Reading the index to find the set
- Stage 2 - Determining the hits and beginning the data read
- Stage 3 - Finishing the data read

<img src="./png/Lesson14Notes-image.png" alt="alt text" width="600" />

## TLB and Cache Hit

Cache Speed-up Method 2: Overlap the cache hit with a TLB hit.

Affected by accessing TLB before cache
- virt addr -> tlb -> frame num + ofs -> phys addr -> access cache

A cache that uses the physical address is called a physically indexed-physically tagged cache (PIPT cache).

Latency of this cache is TLB hit latency and cache hit latency

## Virtually Accessed Cache

If the virtual address is used by the cache, then the TLB and the cache can both complete their tasks at the same time.

Use virt addr to access cache, on miss use to tlb to get physical addr to bring data into cache.
- overall hit time is cache hit time without added latency

but TLB also contains perms for r/w/e on pages, still need to access on hits for perms for that addr
- still need tlb access on cache hit

The downside of the virtually addressed cache is the virtual address is process specific.
- So the cache needs to be flushed with every context switch, leading to cache misses.

A second downside would be aliasing - leading to incorrect execution.

<img src="./png/Lesson14Notes-image-1.png" alt="alt text" width="600" />

## Virtually Indexed - Physically Tagged Cache

Start with the virtual address. Partition into the offset, index, and tag.

- Index is used by the cache to find the set
- Tag is used get the frame number from the TLB

The tag check is used with the translated physical address.

- hit time = cache hit time (like vivt)
- no flush on context switch (like pipt)

Both the cache lookup and the translation are done at the same time.

It can be done without having to flush the cache and without aliasing if the cache is small enough.
- and what we find in cache will be checked against the tag

<img src="./png/Lesson14Notes-image-2.png" alt="alt text" width="600" />

## VIPT Cache Aliasing

- aliasing: multiple virt addrs in same addr space map to same physical addr; addrs might be in diff locations in the cache

- Virtually Accessed caches: allow to overlap tlb with cache latency, but can't use bc of alias problem
    - 16 b block size = 4 bit ofs
    - 64 kb / 16 b = 2^12 bits for indexing cache
    - rest of bits in the addr are tags

    - write A, miss, go to mem, put 16 in the cache entry
    - read B, index into cache, miss, go to mem, fetch 4 into cache
    - since A/B same data, write/read should be the same

<img src="./png/Lesson14Notes-image-3.png" alt="alt text" width="600" />

Virtual Address → Physical Address

- VA Page Number = PA Frame #
- VA Page Offset = LSB of PA

There is no aliasing if all the index bits come from the page offset. The cache has to be small enough to do this.
- virt page num that map to same phys page num has to have same page ofs (same set)

- 12 - 5 = 7 bits

<img src="./png/Lesson14Notes-image-4.png" alt="alt text" width="600" />

- want no aliasing conflicts -> index bits has to come from page ofs
- 8kb page size = 2^13 bits
- 16 b block size = 2^4 bits for block ofs
    - 13 - 4 = 9 bits for index, 2^9 sets
- 2^9 sets * 16 b block size * 4 blocks in set (4 way) = 32 kb
    - num sets * block size has to be equal to page size
        - max size of cache is page size * associativity
    - avoid aliasing while making cache larger is to increase associativity

<img src="./png/Lesson14Notes-image-5.png" alt="alt text" width="600" />

## Real VIPT Caches

Cache size must be less than or equal to the Associativity of the cache * Page Size 

<img src="./png/Lesson14Notes-image-6.png" alt="alt text" width="600" />

## Associativity and Hit Time

With higher associativity:

- Improves the miss rate (fewer conflicts) but makes the hit time longer
    - larger vipt caches

With Direct Mapped:

- Improves the hit time but makes the miss rate worse

- want low miss rate and hit time by cheating associativity

## Way Prediction

- say set associative cache with low miss rate but high miss time

With way prediction, the processor tries to guess which set is most likely to be a hit. 
- If the prediction is correct the hit time goes down.
    - like direct mapped perf
- If the prediction is wrong, then the normal set-associative check is used.

## Way Prediction Performance

Using Way prediction the AMAT is better than with a direct mapped or a 8-way set associative cache.
- effectively with 8 sa, first attempt is with a 4 kb direct mapped cache

without way pred suffers from the hit latency. with way pred
- 70% hit time in the 4 kb subset with 1 cycle latency
- in remaining 20% checking rest of the cache (overall hit rate is 90%)

<img src="./png/Lesson14Notes-image-7.png" alt="alt text" width="600" />

Fully associative, 8-way set associative, and 2-way set associative can all benefit from way prediction.

Direct mapped caches do not benefit from way prediction.
- only 1 block in set, already knows which block to access without guessing

<img src="./png/Lesson14Notes-image-8.png" alt="alt text" width="600" />

## Replacement Policy and Hit Time

Random selection has a good hit time, but poor miss rate.

LRU has a good miss rate, but requires checks and/or updates of all counters on a hit - slowing the hit time and increases power consumption.

## NMRU Replacement Policy

NMRU = Not-Most Recently Used

To get a better replacement policy than LRU or Random use NMRU.

Just track the MRU and replace any other block.

say n way set associative tracking of mru
    - 1 mru ptr per set vs N lru counters

<img src="./png/Lesson14Notes-image-9.png" alt="alt text" width="600" />

## PLRU Replacement Policy

PLRU - Pseudo LRU

- 1 bit per line in set

Every time a bit is accessed, set the LRU bit to 1. Kick out the LRU bit that equals 0.
When all the LRU bits are 1, set the LRU block to 1 and reset all the LRU bits to 0.
- basically true LRU if all but one are set

PLRU is a compromise between LRU and NMLRU. Helps with power and cache hit time

## Reducing the AMAT

AMAT can be reduced by a lower hit time and a lower miss rate.

Reducing the miss rate, first consider causes.

Causes of Misses:

3 Cs:

- Compulsory Miss - when a block is accessed for the first time
    - would miss even in infinite cache
- Capacity Miss - blocks evicted when the cache is full
    - would miss even in fully associative cache of that size, bc block got evicted in cache of finite size
- Conflict Miss - blocks are evicted due to associativity
    - conflicts within a set, not becausae of cache size (i.e. no miss in fully associative cache)

Larger Cache - reduces capacity misses

Larger Associativity - reduces conflict and some capacity misses

## Larger Cache Blocks

Larger cache blocks bring more words in

- The miss rate improves with good spatial locality
- The miss rate degrades with poor spatial locality
    - bring in needed word along with more unneeded, filling cache with more junk (larger cache may be able to handle more)

lines are cache sizes

<img src="./png/Lesson14Notes-image-10.png" alt="alt text" width="600" />

Increased block size can reduce compulsory, capacity, and conflict misses.
- compulsory
    - would've brought into cache the next access if part of the same larger block; fewer blocks you're accessing for the first time bc larger size
- capacity
    - in same size array, small = more blocks, large = fewer blocks; num of misses correlate to num of blocks bc fewer evictions with spatial locality
    - say you're iterating thru the array, loop to beginning
- conflict
    - two blocks evicting each other, larger block might reduce

## Prefetching

Prefetch blocks into the cache to improve the miss rate.
- guess which blocks will be accessed soon, bring into cache

Good guesses eliminate misses, while bad guesses cause cache pollution -> another miss.

<img src="./png/Lesson14Notes-image-11.png" alt="alt text" width="650" />

## Prefetching Instructions

The compiler can be used to determine which blocks to fetch.

The question becomes - how far in advance should the blocks be fetched?
- if too late, access happens before data arrives from mem
- if too early, could be evicted from cache before access

hw could change between generations

This is a difficult question to answer with a compiler.

<img src="./png/Lesson14Notes-image-12.png" alt="alt text" width="600" />

- should be issuing prefetch 20 iters before the access (200 cycle miss / 10 cycle no miss)
- shouldn't prefetch if by the time we access, it's no longer in the cache
    - 1000 8 b elements brought in inner loop, and 1 for a
    - 200 cycle prefetch, 10k cycles in inner loop, in time for when outer loop needs; does it get kicked out when we need to use? no for i + 1
        - 8 b * 1000 = 8000 b < 16 kb

<img src="./png/Lesson14Notes-image-13.png" alt="alt text" width="600" />

## Hardware Prefetching

Hardware prefetching = using hardware to guess what will be accessed soon.
- no change to pgrm

Types of Hardware prefetching:

- Stream buffer - prefetch the next block (sequential)
- Stride prefetch - prefetch the block at distance 'd' (if addrs differ by same amount, we start prefetching at d * ?)
- Correlating prefetcher - if A is fetched, then B should be prefetched, etc. (arbitrary seq like linked list)

## Loop Interchange

Loop interchange = compiler optimizations to change the code to have better locality by swapping the inner and outer loops to sequentially access the matrix in memory.
- compiler has to prove the loops are equivalent

- fetched entire block from cache just to use one element, at the end of the iteration the block might've been evicted; order of loops matches mem access

<img src="./png/Lesson14Notes-image-14.png" alt="alt text" width="650" />

## Overlap Misses

Reducing the Miss Penalty can be accomplished by overlapping the misses.

While the OOO processor is waiting for a cache miss, it continues to execute instructions. Within these instructions, the processor may encounter another cache miss. This is an overlapping miss.
- with blocking cache, ps'er can still overlap the miss with some other non-mem activity

Blocking Cache: Only one load at a time can be performed.
- If a cache gets a load instruction, no other load instruction can be executed until the first load is completed.

Non-blocking Cache: a non-blocking cache will allow:

- Hit-under-miss: if the processor is waiting for a miss, it can execute cache hits.
- Miss-under-miss: if the processor is waiting for a miss, it can execute additional requests to memory (other misses).

The non-blocking cache can reduce the performance penalty for a miss by half, this is memory level parallelism.
- mem accesses processed in parallel

<img src="./png/Lesson14Notes-image-15.png" alt="alt text" width="600" />

## Miss Under Miss Support in Caches

Miss Status Handling Registers (MSHR):

- keep information about misses that are in progress
- check MSHRs to see if the requested cache miss is one that has already been requested.

if the cache miss is a new miss (a true miss):

1. allocate an MSHR register
2. track which instruction is waiting for the miss to wake up

if the cache miss has already been requested (a Half-miss):

1. the instruction is added to the MSHR

When data arrives from memory:

- The MSHR is used to alert the correct instructions that their requested data is ready.
- Release the MSHR register

- instr for access doesn't have to be for the same block, can be diff words in the block

## How many MSHR registers are necessary?

16 - 32 MSHR is a typical number

Applications that can benefit from the MSHR are those that have misses often enough so the next miss can be issued and executed before the processor runs out of resources while "stalling" on the previous miss.

- for 2, miss happens, ps'er runs out of rob entries (fewer than 1000 entries), then the next miss happens
for 3 and 4, miss happens, then we'll find the next miss

<img src="./png/Lesson14Notes-image-16.png" alt="alt text" width="600" />

## Cache Hierarchies

Different level caches are used to reduce the AMAT
- multi level caches (cache hierarchy)

If there is a miss in the first level cache, a second level cache is checked. If this level is a hit, then the time spent going to main memory is saved.
- l1 miss penalty isn't equal to mem latency

L1 miss penalty = L2 hit time + L2 miss rate * L2 miss penalty
- l2 miss penalty can be the mem latency, but can also have l3, l4, etc.

## AMAT with Cache Hierarchies

AMAT = L1 hit time + L1 miss rate*L1 miss penalty
- l1 miss penalty was the mem access time

L1 miss penalty = L2 hit time + L2 miss rate * L2 miss penalty

L2 miss penalty = L3 hit time + L3 miss rate * L3 miss penalty

The equations will continue until the L# miss penalty = the main memory latency. This is called the Last Level Cache (LLC)

- L1 capacity < L2 capacity
    - l2 needs to have hits for things that were l1 misses; otherwise not many things that missed in l1 will be hits in l2
- L1 latency < L2 latency
    - that's why we look first in l1 cache
- all the accesses go through l1 cache first, associativity doesn't have to be the same (i.e. l1 needs low hit latency and doesn't need as much capacity as l2, so can be lower associativity)

<img src="./png/Lesson14Notes-image-17.png" alt="alt text" width="600" />

## Multi-Level Cache Performance

Having a cache is better than no cache, and having a 2 level cache is better than having a one level cache.

- L1 filters the accesses, L2 might see the worst 10% of the accesses at a 75% hit rate
    - 2 (l1 hit) + 10% (miss) * (10 cycles l2 + 25% (miss) * 100 cycles (miss penalty))
        - 35 cycle miss penalty, better than when l1/l2 working alone too
- fewer accesses paying the 100 cycle mem latency

<img src="./png/Lesson14Notes-image-18.png" alt="alt text" width="600" />

## Hit Rate

Local hit = a hit to an individual cache. 
- For example a local hit for the L2 cache is a hit in the L2 cache (75%).
- When L2 cache used after L1, looks like it has a lower hit rate than L1

Global hit = the hits to all the caches.
- if cache was used alone (i.e. the standalone 97.5%)

## Global Vs Local Hit Rate

Global Hit Rate = 1 - Global Miss Rate

Global Miss Rate = # of Misses in this cache / # of all memory accesses
- not just the mem accesses that reaches the cache

Local Hit Rate = # of Hits / # of Access to this cache
- local miss rate can be the # of misses / # of access to this cache

MPKI = Misses per 1000 instructions
- capture behavior of non-L1 caches

- because all accesses go to L1, local/global miss rate is the same
- L2 misses for half of the L1 misses
    - 10% of accesses gets to L2, half are misses for global

<img src="./png/Lesson14Notes-image-19.png" alt="alt text" width="600" />

## Inclusion Property

There are 3 different possibilities for the same block being in L1 and L2:

1. A block in L1 may or may not be in L2
2. A block in L1 must also be in L2 (Inclusion)
3. A block in L1 cannot also be in L2 (Exclusion)

If inclusion or exclusion is not enforced, then the block may or may not be in L2

To enforce inclusion an inclusion bit is required. The bit will track if a block is in the other level caches.
- don't replace a L2 block that's still in L1 for inclusion

Say L1 and L2 fully associative, LRU
- access to A, miss, in both
- access to B, miss, in both
- access A, hit
- access to C, miss, C replaces B in L1
- access to A, hit
- access to D, miss, D replaces C in L1
- access to A
- access to E, miss, E replaces A in L2 and D in L1

<img src="./png/Lesson14Notes-image-20.png" alt="alt text" width="600" />


- L1 block modified (dirty) -> eviction -> write back block to L2
    - if L2 has copy of the block, won't need another block for the write back
- inclusion guarantees block still exists in L2
    - after write back can bring in new block in L1, may replace block in L2 too
    - until write back, block exists in L1 so must be in L2 too
- without inclusion, may or may not be in L2

<img src="./png/Lesson14Notes-image-21.png" alt="alt text" width="600" />

## Aliasing in Virtually Accessed Caches

Aliasing is a big problem in virtually addressed caches.

Aliasing will result in incorrect execution. So every write to the cache must check for aliasing, this will lead to a degradation in performance.
