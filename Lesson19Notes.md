# Cache Coherence

This lesson discusses the problems and solutions for coherence. Different coherence protocols are discussed, including: MSI, MOSI, MOESI, and Directory. Each has advantages and disadvantages depending upon the program being executed and the number of cores in the system.

## Cache Coherence Problem

The programmer expects to see shared memory.
- core a writes x = 15, core b reads x sees 15
- a can keep writing x = 15 but not writing to mem so b sees 0

<img src="./png/Lesson19Notes-image.png" alt="alt text" width="600" />

Since each core has its own cache, cache coherence can become a problem because each cache can have its own copy of the same memory location.

Incoherent - each cache copy behaves as an individual copy, instead of as the same memory location.
- same val seen from diff cores have diff vals

- 3: core 0 replaces block for A from its cache before core 1 reads, same for core 1 before core 2 reads
- not possible for 0 or 4 because whatever it reads, it increments and writes; no way for -1 or 3

<img src="./png/Lesson19Notes-image-1.png" alt="alt text" width="600" />

## Coherence Definition

There are 3 requirements for coherence
1. If a core reads a memory location, the data is receives was written by the last valid write.
    - read R from addr X on core C1 returns the val written by the most recent write W to X on C1 if no other core has written to X between W and R.
2. If a core writes to a memory location, when another core reads that same memory location, it should see the same value. Any core should be able to read the last valid write to a memory location.
    - if C1 writes to X and C2 reads after a suifficient time, and there are no other writes in between, C2's read returns teh val from C1's write
3. All cores should agree on the order of the writes to a memory location.
    - writes to same location are serialized; any two writes to X must be seen to occur in the same order on all cores

- core 1 stuck on a = 1 until core 2 does a = 0
- core 2 stuck on a = 0 until core 1 does a = 1
    - who gets to print first (done1 done2 or done2 done 1)
- core 2 a = 0, then a = 1 for core 1, core 2 also sees a = 1 and proceeds to a = 0
    - not possible for core 1 to be stuck on a = 1 if we move a = 0 to the beginning for a = 0
- coherence allowed in incoherent system, incoherent system doesn't guarantee coherence

<img src="./png/Lesson19Notes-image-2.png" alt="alt text" width="600" />

## How to Get Coherence

- Don't do caches.
    -the main memory will be coherent, leads to poor performance
- All cores share the same L1 cache.
    - This leads to poor performance
- Use private write through caches.
    - mem seeing all the writes, incoherent (cache that only does reads sees stale val).

To maintain coherence property 2:
- force read in one cache to see write made in another

- write-update coherence: Broadcast all writes so other cores can update their caches.
- write-invalidate coherence: A write will make any other copies of the data invalid, so other cores will not be able to use old data.

To maintain coherence property 3:
- Snooping: all writes are put on a shared bus and the cores snoop the bus to get the updated information for their caches.
    - order writes appear in bus same for everyone
- Directory based: each block state is maintained by a directory. When a write occurs the directory reflects the state change.
    - each block assigned an ordering point

## Write-Update Snooping Coherence

- say 2 caches, valid bit and tag
    - connected to same bus and mem
- c0: rA miss -> get 0 from mem
- c1: wA 1 miss -> send req to mem which writes 1 to A
    - cache 0 snoops and sees it on bus
    - cache 0 write update 1 to A
- both c0 and c1 wr to A at same time
    - ps'ers have to arbitrate for bus (who gets it next)
        - if c0 first, c1 snoops and gets the 2 to A, then c1 does the 3 to A and c0 snoops to gets the 3 to A

Cores snoop to check for writes by other cores. When a write is detected, any other copies of the block are updated by the new data.

<img src="./png/Lesson19Notes-image-3.png" alt="alt text" width="650" />

- after c0, other cores have valid to 0 bc haven't read yet
- c1 reads sets valid bit and sets data to 6
- c2 writes and broadcasts 17, c0 and c1 updates to 17
- c3 reads and sees 17

<img src="./png/Lesson19Notes-image-4.png" alt="alt text" width="600" />

## Update Vs. Invalidate Coherence

- If an application has a burst of write to one address -- invalidate is the better method.
- If an application writes to different words in the same block -- invalidate is the better method.
- If one core writes and another core reads often -- update is the better method

All modern processors use the invalidate process, because it is better when a thread moves to another core.
- write updates keep updating old core's cache, write invalidate invalidates the old core's blocks

<img src="./png/Lesson19Notes-image-5.png" alt="alt text" width="600" />

## Write Update Optimization

Avoiding memory writes:

Writes need to be broadcast on the bus and update mem, so memory throughput becomes a bottleneck.
    - mem big and slow, can't keep up with writes

To improve the bottleneck, the writes should be delayed to memory.
To maintain coherence a dirty bit is added to the cache for each block.
- When the data is written by a core, all other caches are updated.
    - c1 broadcasts to c0, but don't update mem (could be a lot of writes until we replace in writeback cache)
- Dirty data is updated in memory when the block is replaced in the cache.
    - suppose c0 replaces the block and wants to read it again -> req to read on bus -> but mem still has stale val
        - c1 snoops reads, sees read req for same dirty block
            - instead of mem responding, cache is quicker and responds first
            - c0 gets the block with its block not dirty

<img src="./png/Lesson19Notes-image-6.png" alt="alt text" width="650" />

Bus sees all writes, becomes the bottleneck not the mem now.
- shared bit: if block shared with others or not
- add a line to the bus: when read goes to mem, others snoop the read
    - if cache has same block in cache, pull shared line to 1
- sees shared bit = 1, need to broadcast on write bc need to update the sharer with the same data
    - if not shared, don't need to broadcast on bus on write for B

<img src="./png/Lesson19Notes-image-7.png" alt="alt text" width="650" />


## Dirty Bit Benefits

- Writes to memory are greatly reduced.
    - write to mem only when blocked replaced
- Reads from memory are also greatly reduced.
    - read from mem only if no d = 1 copy

- no optimization
    - c0 wr A: uses bus and writes to mem
    - c1 rd A: uses bus bc miss on first time, subsequent are hits
- dirty bit
    - c0 wr A: 1 mem write when block replaced, bus every write and on replacement for A
    - c1 rd A: bus miss on first
- dirty and shared
    - c0 wr A: A is shared with c1 so it's propagated to bus

<img src="./png/Lesson19Notes-image-8.png" alt="alt text" width="600" />

## Write Invalidate Snooping Coherence

Broadcast writes on bus, instead of other caches updating copies they invalidate them.
- c0 rd A
- c1 wr A
    - broadcast write (don't need to include val)
    - c0 snoops the write, change valid bit to 0
    - non shared bc it's destroyed on a write
- c0 rd A
    - miss, sent to bus and mem hasn't been updated
    - c1 sees read on bus, responds with data
    - c0 and c1 has A to shared

There is a shared bit in write-invalidate snooping.

A write causes other copies to be invalidated, this will cause a miss if a core wants to access the data.
The newly written cache is the only valid copy and it will respond to any requests for the data.
If a read is requested, the shared bit will be set to 1, showing there is more than copy of this data.

Disadvantage: there is a miss on all the readers when a core writes

Advantage: if a core needs to update the same block two or more times, the reads and writes can be done locally after the first write.
- c1 wr A
    - invalidate A in c0

<img src="./png/Lesson19Notes-image-9.png" alt="alt text" width="650" />

- write update
    - sharing for writes for A, first read is a miss
    - producer/consumer
- write invalidate
    - c0 writes miss, c1 reads miss and shared with c0
    - c0 writes, sends invalidation on bus since it's shared, c1 invalidated
        - c1 miss and reads

<img src="./png/Lesson19Notes-image-10.png" alt="alt text" width="600" />

- write update
    - c0: initial read miss, write doesn't go to bus bc it's not shared
    - c1: initial read miss, shared. writes has to broadcast since it's shared
- write invalidate
    - c0: initial read miss, write doesn't go to bus bc it's not shared
    - c1: initial read miss, shared. initial write invalidates bc it's shared, now A private to c1
    - data frequently used on one more, then usage on another core

<img src="./png/Lesson19Notes-image-11.png" alt="alt text" width="600" />

## MSI Coherence

This is an invalidation based protocol.

Block can be in 3 states
- invalid: present in cache with valid bit not set, or not present in cache
    - v = 0
    - write miss -> put on bus -> modified
    - read miss -> put on bus -> shared
    - snoop r/w/i -> still invalid
- shared: can be read, write needs more work
    - observe snoop write on bus -> invalid
    - observe snoop read on bus -> still shared
    - observe write -> put invalidation on bus (doesn't req block like invalid -> modified, we already have) -> modified
- modified: can r/w
    - v = d = 1
    - snoop write on bus, write back dirty block -> invalid
        - if block was invalid -> modified, delay for the modified block to give the invalid block the dirty data
    - snoop read on bus, write back dirty block -> shared
        - can't write without telling others now
        - delay req, do wb, change shared state, then let ps'er read the dirty data similar to snoop write
    - observe writes, but not invalidation
        - if in modified state, everyone else in invalid state for block
            - if they want to write (invalid -> modified), have to put write req on bus can't just invalidate on bus (shared -> modified)

<img src="./png/Lesson19Notes-image-12.png" alt="alt text" width="600" />

## Cache to Cache Transfers

- Cache to cache transfers occur when a cache (C1) owns the data (the block is in the 'M' state)
- and a read request for the data (C2) is detected on the bus.
- C1 must supply the data because it has the only valid copy of the data.

Possible methods to do this:

1. Abort and retry
- c1 cancels c2's req (via abort bus signal) -> c1 does normal wb to mem -> mem up to date data -> c2 retries and gets data from mem
- Downside of this approach - there needs to be two memory latencies to get the data to the requester (c1 wb, c2 get data from mem).
2. Intervention
- c1 sees read req -> tells mem it will supply data (intervention bus signal) -> c1 responds with data -> mem picks up data
    - mem picks up data (needed bc both c1/c2 will think block not dirty)
- The core that owns the data intervenes and tells the memory it will respond.
    - An intervention signal must be added to the bus.
- Disadvantage of this method: hardware is more complex

Modern processors use the Intervention method.
- fancier snooping protocols eliminates problem of mem picking up data + moore's law

- block X in mem, invalid in both caches initially

<img src="./png/Lesson19Notes-image-13.png" alt="alt text" width="600" />

- if block in M state in any cache, other caches have it in I
- if block in S state, other caches have it in I or S

<img src="./png/Lesson19Notes-image-14.png" alt="alt text" width="600" />

## Avoiding Memory Writes on Cache to Cache Transfers

MSI still needs to write to mem for cache -> cache transfer
- c1 has block in M state
- c2 wants to read, c1 has data (mem write) -> c1 S and c2 S
- c2 writes, c1 I and c2 M
- c1 read, c2 has data (mem write) -> c1 S and c2 S
- c3 read, mem provides data (mem read)
    - could've read from c1 or c2 if we knew which

When using the Intervention method, the memory needs to be written when there is a read of modified data.
- mem r/w more expensive and higher latency than cache r/w

It would be better if the memory was only written when the block is kicked out the cache
- the Owner would be a new block state that is responsible for responding to read requests and updating memory.
- need to make a non M version responsibel for
    - giving data to other caches
    - eventually writing block to mem
    - new state O (owned): owner of the block, if others are sharing

## MOSI Coherence

The 'O' state is like the 'S' state except:
1. M -> when a read is detected from snoop - the owner responds
    - provide data, move into O (not S), mem not accessed
2. write-back to memory when the block is replaced

- M = a core has modified the data and has the only valid copy of the data
    - exclusive r/w access, dirty
- S = at least one core has the block in its cache and it is clean
    - shared read access, mem has up to date copy
- O = a core has modified the data, and has shared the modified data with at least one other core
    - shared read access, dirty

## M(O)SI Inefficiency

There is still inefficiencies in MOSI.

thread-private data: data only accessed by single thread
    - all data in single threaded pgrms
    - stack in mt pgrms

inefficiency occurs on data read, then write; and this the only thread accessing this data (no sharing)
- I -> miss from read -> S -> write invalidation -> M for every single block of data
    - want to avoid the invalidation (expensive bus access)
- with unips'er: v = 0 -> miss from read -> v = 1 -> hit -> d = 1

When going from a Shared state to a Modified state, the block must pass through the invalid state.

To eliminate this step a new state is introduced, the Exclusive state.

## The E State

- E: exclusive access (r/w), clean

The exclusive state is used when a core is the only core that has a clean copy of the data. 

When a block is in the 'E' state it can move to the 'M' state directly because no other core has a copy of the data.

- MSI and MOSI
    - read has miss, write has to send invalidation
- MESI
    - read has miss, write doesn't have to tell anyone

<img src="./png/Lesson19Notes-image-15.png" alt="alt text" width="650" />

- initially all caches are I
- c0 reads X, it's the only one and not a write, goes into E (clean)
- c1 reads X, detects it's not the only one with block, goes into S
    - c0 snoops, sees it's not the only one, goes into S
- c2 reads, goes into S shared with c0 and c1
- c1 writes -> puts invalidation on bus -> M
    - c0 and c2 goes into I

<img src="./png/Lesson19Notes-image-16.png" alt="alt text" width="600" />

1. all 3 mem reads and bus reqs
    - E in mesi and moesi c1
2. mosi needs bus req for write invalidation
    - mesi and moesi c1 E -> M
    - mosi c1 S -> M
3. all 3 bus reqs for read and assume intervention from c1 supplying to c2 no mem read
    - c2 in S
    - mosi and moesi c1 M -> O
    - mesi c1 M -> S
4. all 3 bus reqs for write invalidation
    - c1 in I
    - c2 in S
5. all 3 bus reqs for read and assume intervention from c2 to c3 no mem read
    - c3 in S
    - mosi and moesi c2 M -> O
    - mesi c2 M -> S
6. if c2 in S for c1 read -> mem read, c1 was I so bus req for all
    - mosi and moesi c2 in O, intervention supplies to c1
7. no bus req or mem read since c2 has the block

<img src="./png/Lesson19Notes-image-17.png" alt="alt text" width="600" />

## Directory Based Coherence

Snooping downside: every request must be broadcast (for others to see and establish ordering), which means there must be one bus.
- This leads to a bottleneck and snooping doesn't scale to more than 16 processors.

To eliminate the need to broadcast over a network, while still observing the coherence requirements, a directory can be used.
- need to observe reqs we need and order reqs to same block

## Directory

A directory is:

- Distributed across all cores, each core has its own 'slice'
    - Each slice serves a set of blocks.
        - one entry for each block it serves
            - entry tracks which caches have block in non I state
        - order of accesses determined by home slice

- The directory keeps track of which caches have the block, for valid states only.

- caches still have same states

## The Directory Entry

The directory entry has:
- 1 Dirty bit
    - dirty in some cache in system
- for every cache in system, 1 bit/Cache Present/Not Present
- 0 = block is not present in a valid state in the cache

For example:
- for an 8 core system there are 8 bits for signifying present/not present
- initially all 0 for all entries in the directory
- c0 rd B -> req sent to home slice of block (look at addr of block)
    - look at dir entry -> block not anywhere -> get data from mem -> send data to cache -> tell info bus would normally give (E state, data)
        - directory changes present bit for that cache to 1 and dirty bit to 1 (since E, could be modified without telling dir)
- if c1 wr B at same time as c0, directory needs to choose which one -> c0 first then c1 here
    - sees block present and dirty in c0 -> dir forwards write req for B to c0 -> c0 invalidates B -> acks to dir -> directory sets present bit to 0; if data didn't arrive (not M) dirty bit to 0
    - read block from mem, send data to c1 -> set dirty bit and present bit

The directory communication requires an acknowledgement from the cores after a request.

Saves bandwidth instead of broadcasting to all caches on bus.

<img src="./png/Lesson19Notes-image-18.png" alt="alt text" width="600" />

- 4 cores each with own cache, next to each core has slice of dir keeping track of 1 block
1. c0 wr x, c1 rd y, c2 rd y all about same time

<img src="./png/Lesson19Notes-image-19.png" alt="alt text" width="650" />

2. c2 now does rd y, c1 wr x
    - c2: dir fwds rd to c1 -> c1 to S -> response to dir -> know block wasn't dirty -> dir fwds data to c2
    - c1: dir fwds wr to c0 -> c0 to I -> response to dir with data -> block remains dirty -> dir fwds data to c1
        - doesn't have to go to mem

<img src="./png/Lesson19Notes-image-20.png" alt="alt text" width="650" />

3. c3 wr y
    - dir sees c1 and c2 has data, not dirty -> invalidate c1 and c2 -> block from mem sent to c3 and dir sets dirty bit

<img src="./png/Lesson19Notes-image-21.png" alt="alt text" width="650" />

1. req sent to dir, dir sends resp
    - c0 in E
2. none
    - c0 writes in E
3. req sent to dir, dir fwds msg to c0, c0 responds with data to dir, dir sends resp to c1
    - c1 in S, c0 in M -> O
4. c2 req sent to dir, resp sent to c2
    - dir reads data from mem, c2 in S
    - doesn't benefit from O state bc dir doesn't know to provide it with data
5. same as 4
6. req sent to dir (can't write without notifying dir), send invalidations to c1-3 so dir fwds 3 msgs, dir gets 3 resp, dir sends resp to c0
    - c1-3 invalidated
    - c0 in O -> M

<img src="./png/Lesson19Notes-image-22.png" alt="alt text" width="600" />

## Cache Misses with Coherence

The three 'C's' are now four:
- Compulsory, Conflict, Capacity
- Coherence Miss - a miss caused by coherence.

For example: A core (C1) reads a memory location, then another core (C2) writes to that location. When C1 attempts to read the memory location again, the data is invalid. This is a miss due to coherence.

Two types of coherence misses:
- True Sharing - different cores access the same data
- False Sharing - different cores are accessing different memory locations, but these memory locations are in the same block.
    - From the standpoint of coherence, data in the same block are the same data.

1. all compulsory miss
2. all compulsory miss
3. c0 rd x, c1 wr x and invalidates c0 x, c2 wr w and invalidates c1 x, c0 rd x and misses bc c1 invalidated it accessing the same word (true sharing)
    - 1-3 compulsory followed by coherence (true sharing) miss

<img src="./png/Lesson19Notes-image-23.png" alt="alt text" width="600" />