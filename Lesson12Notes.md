# Cache Review

This lesson is a review of caches. Beginning with the structure of the cache itself, including set associative and direct mapped caches. Then the lesson discusses replacement policies, specifically the LRU policy. The final portion of the lesson covers write policies; write back, write through, write allocate, and no-write allocate.

## Locality Principle

Things that happened recently are likely to happen again.

Some things won't have much locality.

## Memory References

Temporal Locality: If an address has been accessed recently, it will likely be accessed again.

Spatial Locality: If an address has been accessed, it is likely addresses close to it will be accessed.

<img src="./png/Lesson12Notes-image.png" alt="alt text" width="600" />

- each element of arr only accessed once, not temporal


<img src="./png/Lesson12Notes-image-1.png" alt="alt text" width="600" />

- in next iters for arr, likely to access nearby addrs for spatial
- j and sum might be allocated nearby on stack by compiler, accessing sum/j might be spatal

Locality and Data Accesses video is wrong one - notes when video is correct
- rather have smaller amount that we're interested in, than large amount that's more expensive
- instead of going to mem for every single mem location, bring content of mem locations close to us but not too many to minimize slow accesses and cost
- caches exploit spatial/temporal locality, overcome problem of accessing main mem slowly

<img src="./png/Lesson12Notes-image-2.png" alt="alt text" width="600" />

## Cache Lookups

A cache is a small memory for fast data lookup, to save the time that would be spent going to main memory.

Cache needs to be Fast, so it must be small.

Since it is small, not all the data will fit, so when memory access is required one of two things will happen:

- a Cache hit - the data from the memory location is in the cache
- a Cache miss - the data from the memory location is not in the cache
    - copy this location to cache, hopefully can make use of locality next time

More locality = more cache hits = fewer cache hits

Cache hits return the data fast, cache misses are slow because they have to go to memory. So caches should be designed to have as few misses as possible.

## Cache Performance

The properties of a good cache are:

1. A short AMAT
- access time to mem as seen by ps'er

AMAT = Hit Time + Miss Rate * Miss Penalty
- hit time: how quickly data returned on cache hit
- miss rate: how often we miss
- miss penalty: main mem access time

To achieve a low AMAT:

- A low hit time is required - which means the cache must be small and fast.
- A low miss rate is required - which means the cache must be large (fit in more, miss less often) or smart (know what to keep inside).

miss time (overall time it takes to have a cache miss)
- miss time = hit time (try to find in cache, fail) + miss penalty (have to pay)
- or amat when miss rate is 1

amat = (1 - miss rate) * hit time + miss rate * miss time
    - how often we have hits times hit time
    - how often we have misses times miss time

The miss penalty is usually tens or hundreds of processor cycle times.

In a well designed cache:

- hit time < miss time
    - miss time includes hit time and miss penalty, true for every cache
- miss time > miss penalty
    - miss time includes hit time and miss penalty, true for every cache
    - can be similar bc hit time should be small
- hit rate > miss rate
- hit rate is almost 1

<img src="./png/Lesson12Notes-image-3.png" alt="alt text" width="600" />

- might as well go to main mem if hit time slow

<img src="./png/Lesson12Notes-image-4.png" alt="alt text" width="600" />

## Cache Size in Real Processors

Modern processors have several caches

L1 (level 1): directly service r/w reqs from the ps'er

- size = 16k - 64k bytes (kb)
- large enough for hit rate = 90%
- small enough for hit time = 1 - 3 cycles

## Cache Organization

Two basic criteria for a cache are:

Determining a hit and a miss -

- hit = the data at the requested memory location is stored in the cache
- miss = the data at the requested memory location is NOT stored in the cache


Determining what to kick out of the cache

- the cache is not large enough to hold all the data required by the program, so it must throw out data to make room for new data.

use table and index with bits of the addr for the cache

<img src="./png/Lesson12Notes-image-5.png" alt="alt text" width="600" />

Block Size = the amount of data stored for each memory address. 
The block size should at least be as large as the single largest access that can be done in the cache. 
    - if we only have 1 byte for each entry (block size 1), every byte addr will have diff entry
        - for lw/sw, a single access would look up 4 lines in the cache -> slow
Usually 32 - 128 bytes work well for a block size.
    - spatial locality: for misses, will bring in entire block of the cache
        - if block size 1 kb, would consume more space in cache with data we wouldn't use

N is num of the vars
- when accessing x1, x2, etc. will bring in entire 64b block with no spatial locality
    - want each var to fit in its own cache block = how many blocks fit in the cache (although var prob only 4 bytes in size)
- if we have more than 512 vars, even if there's space left in the cache (512 * 4 = 2kb taken), will not have good hit rate bc fetching entire block when we miss

## Cache Block Start Address

Where should blocks begin in memory?
- anywhere?
    - 64b block: 0 -> 63, 1 -> 64, 2 -> 65...
        - addr X could be part of diff block depending on beginning addr, overlap

- Blocks should not overlap - otherwise more than one copy of data will be stored in the cache.
- Blocks should start at consistent locations - this reduces cache complexity.

Therefore: blocks should be aligned to match the cache size; contains the data and is aligned
    - 0 -> 63, 64 -> 127...

## Blocks in Cache and Memory

Memory has blocks of data and caches have lines of data. The line size equals the block size.
- mem: arr of mem locations, say each location 4b wide
    - say block size 16b
- cache: num of slots where a block can fit, say 2 block cache
    - lines (slots) where block from mem can be fetched and stored
    - space = line, data = block; same size

<img src="./png/Lesson12Notes-image-6.png" alt="alt text" width="550" />

In 2k byte cache the following block sizes are NOT good:

- 1 byte -- does not exploit spatial locality and word accesses will need to access multiple lines
- 48 byte -- this is not a power of 2, which makes the cache more complicated (lowest X bits tell where within the block we are, upper is block num)
- 1k byte - this is too big, only 2 lines will fit in the cache
- 32b/64b: exploits spatial locality, not too large

<img src="./png/Lesson12Notes-image-7.png" alt="alt text" width="600" />

Choose a block size that:

- is a Power of 2
- exploits spatial locality
- is small enough to have a significant number fit in the cache.

## Block Offset and Block Number

- say ps'er producers 32 bit addr
    - 0 -> 3: once we find block in cache, which part of block to read
        - block offset
    - 4 -> 31: which block to find
        - block num
- say 16b block size
    - 2^4 = 16, so 4 bits to tell where in block we are

<img src="./png/Lesson12Notes-image-8.png" alt="alt text" width="550" />

The address is divided into

- block offset
- block number

<img src="./png/Lesson12Notes-image-9.png" alt="alt text" width="600" />

## Cache Tags

Tags determine which block is to be accessed/have in the cache.
The tag is the most significant bits of the address.

Say 4 line cache, 64b of data in each one. Given addr:
- LSB gives where in the line we are, after we find it
    - but each line could contain any block num from mem
    - how to find if access hit/miss?
- In addition to data, cache also keeps track of tag
    - tag contains block num that cache has in each of the lines
- take block num from addr, compare to tags in cache (won't always be the same)
    - if tag matches block num = hit
        - then, use block ofs to find where in line the data is
    - if miss, bring data into cache and put block num in corresponding tag

<img src="./png/Lesson12Notes-image-10.png" alt="alt text" width="600" />

The tag always:

- contains at least one bit from the block number
- need only bits that tell us which block num we have

<img src="./png/Lesson12Notes-image-11.png" alt="alt text" width="600" />

## Valid Bit

The valid bit is stored in the cache, one bit for each cache line.
The valid bit stores information about the validity of the data. On addr -> tag match
    - If valid = 0, the data is not valid and is considered not a hit.
    - If valid = 1, the data is valid and is considered a hit.

- i.e. if tag initialized to 0, could be garbage matching so need to track validity

<img src="./png/Lesson12Notes-image-12.png" alt="alt text" width="650" />

## Types of Caches

- Fully Associative - any block can be placed in any line in the cache
    - 16 line cache -> search up to 16 tags to see if block in cache
- Direct Mapped - a block can only go to a specific line in the cache
    - only check 1 line in cache
- Set-Associative Cache - A block can be placed in N number of lines in the cache

## Direct Mapped Cache

Block X if it's in the cache will have to be in Y

More than one memory location will map to the same cache line.

- block index: The least significant bits of the block number are used to determine the cache line.
    - These index bits do not need to be stored with the cache line - a cache line whose index is K can only store blocks whose index is K.
    - But we do need to store the remaining bits of the block number - the tag bits.

- Why doesn't tag also include full block num (include index bits)?
    - use block index to find cache line already; all possible tags that would go in the cache line have the same index bits

<img src="./png/Lesson12Notes-image-13.png" alt="alt text" width="600" />

## Upside and Downside of Direct Mapped Caches

Upsides:

- Only one line is checked for a hit or miss, so it is fast.
- It is also cheaper because only one line is checked.
- It is energy efficient (1 tag comparison and 1 valid bit check per access).

Downsides:

- The block must go in only one line.
    - This can lead to conflicts in the cache, which increases the miss rate.

- 2^8 = 256; 8 bits for ofs
- 16kb/256b = 64; 64 blocks -> 2^6 bits for index
- have to be different block num that maps to same index

<img src="./png/Lesson12Notes-image-14.png" alt="alt text" width="600" />

- 2^5 = 32; 5 bits for ofs
- 2^3 = 8; 3 bits for index (slots in cache)
- 2/3 in same block, so cache line shared
- 1/4 in diff block, 4 replaces

<img src="./png/Lesson12Notes-image-15.png" alt="alt text" width="650" />

## Set Associative Caches

N-way set associative = the cache is divided into sets of N lines each.

2 Way set associative has sets of 2 lines, N= 2.

<img src="./png/Lesson12Notes-image-16.png" alt="alt text" width="600" />

## Offset, Index, Tag for Set-Associative

The address is divided into:

- Offset: which portion of the block is to be accessed, the number of bits used for this are determined by the block size.
- Index: which set is to be accessed, determined by the number of sets in the cache
    - 2^2 = 4 sets
- Tag: the unique portion of the address, used to identify the correct address to be accessed.
    - same deal with direct, using index the entries for a set all have the same index bits

<img src="./png/Lesson12Notes-image-17.png" alt="alt text" width="600" />

- 2^5 = 32; 5 bits for ofs (cache line size)
- 2^2 = 4; 2 bits for index (num of sets)
- 1/2 and 3/4 map to same set, can put in diff lines same set without conflicts
    - now have N (2) places to search

<img src="./png/Lesson12Notes-image-18.png" alt="alt text" width="600" />

## Fully Associative Cache

Any block can map to any line.

No index bits, can be anywhere in the cache

The address is divided into:

- Offset: bits used to determine which part of the line is being accessed.
- Tag: Used to identify the line to be accessed.

<img src="./png/Lesson12Notes-image-19.png" alt="alt text" width="600" />

## Direct Mapped and Fully Associative

Direct Mapped = 1-way Set associative

Fully Associative = N-way Set Associative
    - where N = num of lines

for idx, it's log(num of blocks) for direct and log(1) for fully associative

<img src="./png/Lesson12Notes-image-20.png" alt="alt text" width="650" />

## Cache Replacement

When the set is full and there is a miss, a block needs to be kicked out of the cache to make room for the new one.

Methods for choosing which block to kick out of the cache:

- Random - pick one at random to replace
- FIFO - kick out oldest block
- LRU - least recently used, the block that has not been accessed the longest is the one to replace.
    - NMRU - not most recently used. Only track the most recently used block, then randomly kick out one of the other blocks.

## Implementing LRU

LRU exploits locality.
- most recently used, likely to be used again afterwards
- least recently used, less reason for locality to cause it to be accessed again

The cache now has the data, tag, valid bit, and LRU bits.

The LRU bits are valued from 0 to N. The LRU block = 0, and the MRU block = N.
- counters correspond to size of the set (have to be unique)

When replacing a block, the least recently used block (LRU = 0) is replaced and the LRU is changed to equal the highest value (N).
    - access block A -> put in place with 0 LRU counter, when ps'er accesses -> 3 LRU counter
All other LRU bits are decremented by one.
    - only decrement the counters greater than the original counter val
This will designate a new LRU block.

- example: size of counter 2 bits (0-3), 4 counters for 4 way per set
    - 32 way sa, 5 bit counters with 32 per set

<img src="./png/Lesson12Notes-image-21.png" alt="alt text" width="600" />

Implementing LRU's methods are hardware intensive.

1. A LRU, no change
2. B -> 7, decrement counters above 3
3. A -> 7, decrement counters above 6
4. D -> 7, decrement counters above 5
5. K miss, H is 0 so it gets replaced

<img src="./png/Lesson12Notes-image-22.png" alt="alt text" width="600" />

- K becomes 7 at the end for LRU?

## Write Policy

allocate policy: do we insert into the cache (allocate) for blocks we write, on a miss?
    - Write allocate - the block is written to the cache
        - most caches, if we write to something we'll read from it locality
    - No-write allocate - the block is not written to the cache.
        - block allocated on read miss but not on write

do we write just to cache or also to mem on write?
    - Write-through - the memory is updated when the cache is updated.
        - This is an unpopular method.
    - Write-back - only write to the memory when the block is replaced in the cache.
        - update mem when block no longer in cache

Usually write-allocate is paired with write-back.

## Write-Back Cache

If a block is modified, it needs to be written to memory at replacement

If not modified, then the block does not need to be written.
- write everytime block replaced?
    - unnecessary writes for read only 

A dirty bit is used to track if when the block is written since it was brought from mem in the cache.

- Dirty = 0 : the block was not modified
- Dirty = 1: the block was modified and needs to be written to memory when replaced.

- example 4 entry cache, direct mapped (don't need LRU for direct, know what to replace)
- say A B C map to diff sets in the cache
1. write A: valid bit 1, tag A, data A, dirty bit 1
2. read A: matches, use A
3. read B: no match + valid bit 0 -> miss, bring B into cache, dirty bit 0 since read
4. read C: miss, bring C into cache
5. write C: hit, write only to cache and change dirty bit to 1
6. read E (E maps to A): miss, replace A but first since dirty bit 1 write block to mem, then bring E into cache
7. read F (F maps to B): miss, dirty bit 0 so just bring F into cache

<img src="./png/Lesson12Notes-image-23.png" alt="alt text" width="600" />

1. rd A, valid bit 0 (doesn't matter if dirty bit 1 bc invalid), so miss -> v 1 d 0 tag A
2. rd B, miss, kick out A no wb since d 0
3. wr B, hit (check v and tag), set d 1
4. rd C, miss, write B to mem since d 1 then bring C in
...

<img src="./png/Lesson12Notes-image-24.png" alt="alt text" width="600" />

## cache summary
- 4 kb, 4 way sa, 64b line, wb, write alloc
- 64 bit addr
- lru

- 64b line = 6 bits ofs
- how many sets?
    - 4kb cache size / 64b cache line = 2^6 blocks
    - 4 way sa, every set has 4 blocks -> 2^6 / 4 = 16 sets
    - 4 bits for idx
- 54 bit tag

- each block has
    - valid bit
    - dirty bit (wb)
    - tag (54 bits)
    - 2 bit lru counter for each block (4 way sa)
    - 64 bytes of data, 58 bits in addition to data for overhead

<img src="./png/Lesson12Notes-image-25.png" alt="alt text" width="600" />

1. idx bits -> which set
2. read tag and valid bits for all blocks in the set
    - compare tag bits to tag and valid bit needs to be 1 for hit
3. if hit, read out 64 bytes of data for block
    - use ofs to find where actual data to return to ps'er is
        - set dirty bit to 1 if write
    - if miss, check LRU counters for 0
        - check dirty bit
            - if 1 write to mem, then bring in new block from mem
            - if 0, bring in new block from mem
        - update tag, set LRU counters, supply data to ps'er

<img src="./png/Lesson12Notes-image-26.png" alt="alt text" width="600" />

- 32b cache line = 2^5, 5 bits for ofs
- idx bits = how many sets
    - 256b / 32b = 8 lines
    - 2 sa -> 8 / 2 = 4 sets, 2 bits for idx
- tag remainder

<img src="./png/Lesson12Notes-image-27.png" alt="alt text" width="600" />

- all have same idx bits, maps to same set
1. lw: miss, cache empty

<img src="./png/Lesson12Notes-image-28.png" alt="alt text" width="418" />

2. lw: miss, other entry empty

<img src="./png/Lesson12Notes-image-29.png" alt="alt text" width="469" />

3. sw: hit, first entry dirty

<img src="./png/Lesson12Notes-image-30.png" alt="alt text" width="441" />

4. sw: hit, second entry dirty

<img src="./png/Lesson12Notes-image-31.png" alt="alt text" width="457" />

5. sw: hit, again dirty bit to 1

<img src="./png/Lesson12Notes-image-32.png" alt="alt text" width="600" />