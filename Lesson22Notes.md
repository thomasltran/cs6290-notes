# Many Cores

A discussion of the challenges encountered in implementing a multi-core system.

## Many Core Challenges

- As the number of cores increases, coherence traffic increases
    - writes to shared mem locations -> invalidations and misses on shared bus
- As the number of cores increases, the bus traffic increases to the point of bottleneck
    - more writes/sec -> bus throughput increases
    - bus does one req at a time (for write ordering)

- need scalable on chip nw that allows traffic to grow as num of cores grows, and directory coherence so bus isn't needed for serialization

## Network on Chip

Twice demand from traffic from eight cores, quickly saturates bus.

Instead of a bus, use a mesh connection. This will increase the throughput of the entire network.
- core tiles individually connected, short link = larger throughput

With a mesh, each additional core increases the number of connections to the network.
- all increases; num of cores, num of links, num of available throughput

Torus Networks are a wrapped mesh network.
- black is the torus

<img src="./png/Lesson22Notes-image.png" alt="alt text" width="600" />

- bus: can't sustain 40m, bottlenecked by 20m
    - each core is 20M / 4 cores = 5M/sec
- mesh: each core 10m + rr -> 1/3 to each other cores
    - 1/3 to nearest neighbors, 1/6 through the 2 links on the opposing corner; add 1/6 to the 2 1/3 since traffic flows there
    - each core can send the full 10M/sec and more

<img src="./png/Lesson22Notes-image-1.png" alt="alt text" width="600" />

- mesh allows cores to proceed at full speed at have leftover too

## Many Core Challenges 2

More cores means increased coherence traffic, requiring:
1. A scalable on-chip network
2. Directory Coherence

More cores -> increased off chip traffic = increase num of on chip caches
- misses/core the same, so more cores -> mem reqs increases (from misses)
- num of pins increases, but not proportional to num of cores
- off chip available throughput the bottleneck, so
    - reduce num of mem reqs/core for perf
        - llc (l3) shares, the size proportional to num of cores
            - but, one big llc -> slow, one entry point from l2 misses and could be bottleneck

Off chip traffic increases while the number of pins on the chip (for handling the traffic, bandwidth) increases but not at the same rate. To solve this problem:
- The last level cache is shared and distributed among all the cores and its size increases with each core.

## Distributed LLC

Logically one cache (block not replicated).

The distributed last level cache (LLC) is sliced up, so each tile gets part of it and controlled by each core.
- each slice has its own entrypoint

How to slice the cache?
- Round robin - this method is not good for locality
- Round robin with page numbers - this method is better for locality
    - all blocks in same page in same l3 slice
    - os maps pages to make accesses more local 

<img src="./png/Lesson22Notes-image-2.png" alt="alt text" width="650" />

- 256b block -> 8 bits ofs
- 8mb l3 -> 2^23 bytes
- 16 way -> 2^4
- 16 tiles -> 2^4
- num of sets -> 8 mb / (256b * 16) = 2^11 (11 index bits)
    - 16 tiles so take lowest 4 bits of index for tile
        - remainder 7 bits for set in the tile, each 2^7 = 128 set has 16 slots

<img src="./png/Lesson22Notes-image-3.png" alt="alt text" width="650" />

## Many Core Challenges

The Coherence Directory becomes too large when there are many cores.
- traditional dir has entry for each mem block  
    - mem many gb -> billions of entries -> can't fit

## On-Chip Directory

Home node?
- same as llc slice for the block (on miss would go here)
Entry for every mem block?
- entries that aren't in llc (or any cache on chip) aren't shared, don't need to maintain

So the on-chip directory is sliced and distributed to each core.

The directory is sliced the same as the LLC.

Partial Directory - a limited number of entries reserved for blocks that are in at least one cache.
- at least 1 presence bit at 1 for the block (l1/l2)
    - if only in llc/mem, don't need an entry

## On-Chip Directory 2

When a directory becomes full, use an LRU protocol to replace an entry. This type of miss is caused by invalidation due to a replacement.
- unrelated to coherence miss, diff type
    - miss in l1/l2 due to replacement of that block's dir entry on chip

<img src="./png/Lesson22Notes-image-4.png" alt="alt text" width="600" />

- pick entry to replace with lru, entry E
    - might have some presence bits set
- invalidation to all tiles with P = 1
- put new entry there

## Many Core Challenges 3

The power budget available for a chip must be split between cores, so the frequency and voltage must be reduced.
- num of cores increases -> power per core decrease -> freq/volt decreases -> single threaded pgrm slower with more cores

## Multi-Core Power and Performance

The more cores, the slower each core can operate. To combat this, the cores that are operating get a boost of power and frequency.

- say 1 core, 100w when v/f set to 3.8ghz
    - p1 = c * v^2 * f
- say 2 cores, 50w/core
    - p2 = 1/2p1 -> reduce v and f for 1/2p; v proportional to f

<img src="./png/Lesson22Notes-image-5.png" alt="alt text" width="550" />

<img src="./png/Lesson22Notes-image-6.png" alt="alt text" width="650" />

- 2 cores:
    - cubic root (1/2)
    - 20% of the time parallelism of 1, for remaining 80% get speedup of 2 (60s of original time ignoring freq, but there is a change)
        - 60s * 5 ghz = x * 4 ghz = 75s

<img src="./png/Lesson22Notes-image-7.png" alt="alt text" width="600" />

- 4 cores:
    - cubic root (1/4)
    - 20% of the time 1, for 30% speedup of 2, for 40% speedup of 3, 10% speedup of 4
        - 50.8s * 5 = x * 3.2 ghz = 79.4s

- 4 exploits more parallelism but can't make up for perf loss in freq change

<img src="./png/Lesson22Notes-image-8.png" alt="alt text" width="600" />

If there's no parallelism, boost freq
- turbo mode with single core, assume power increases cubically from f2/f1 -> 3x power
    - why not 4x if only using 1 core?
        - single core chip portion similar temps to 2.2 ghz
- can only spend so much more power in one core before cooling issues
    - cores for lower power -> more room to shift limits

<img src="./png/Lesson22Notes-image-9.png" alt="alt text" width="600" />

## Multi-Core Challenges 4

The final challenge for Multi-cores is Operating system confusion caused by multi-threading and cache sharing between cores.
- to maximize resources, os needs to know what's going on

All combined:
- dual socket motherboard (2 chips)
- 4 cores on each chip
- each core 2 way smt

- 16 threads can run
    - say 3 threads running, os maps to the same core in same chip even
        - smarter policy to put on diff chips and cores so they don't compete
- distribute among chips -> maximize cache capacity
    - then map to each core
        - then second thread to each core

<img src="./png/Lesson22Notes-image-10.png" alt="alt text" width="600" />

## SMT, Cores, Chips

The operating system needs to know on which core to run the thread to obtain the best performance.

<img src="./png/Lesson22Notes-image-11.png" alt="alt text" width="550" />
