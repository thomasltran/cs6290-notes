# Virtual Memory

This lesson discusses the difference between virtual and physical memory.
Virtual memory is used by programs and must be translated to physical memory.
Since the translation can be slow, a Translation Look-Aside Buffer (TLB) is used.

## Why Virtual Memory

Hardware view of memory - the memory is a block of memory with a specific address allocated to each location.

Programmer's View of memory - memory is large arrays with many more addresses than the actual memory. Each program has its own view of the memory.
- pgrm'er wants to malloc/push up stack without running out of mem (i.e. 2^64)
- actual mem they're using might be less or more than machine mem
- want multiple pgrm's running, as if it's the only pgrm in the system

Virtual memory reconciles the programmer's view of memory with the hardware memory.

<img src="./png/Lesson13Notes-image.png" alt="alt text" width="600" />

- what app thinks it has vs what system has can be decoupled by virt mem

<img src="./png/Lesson13Notes-image-1.png" alt="alt text" width="600" />

## Processor's View of Memory

The processor sees the physical memory (actual memory).

- The actual amount of memory is sometimes < 4 GB
    - almost never 4 gb/ps
- Although the address is 64 bits, there is never this much memory (16 Exabytes/process, 2^64 mem locations)
- Addresses have 1:1 mapping of bytes to words

Usually less than what pgrms can access

## Program's View of Memory

Programs sees the stack and the heap, with a large gap between the two.
- The gap is never fully used.
The programs see much more memory than the actual memory, so virtual memory is used.

- how to reconcile mapping for virt addr to phys addr

<img src="./png/Lesson13Notes-image-2.png" alt="alt text" width="550" />

## Mapping Virtual → Physical Memory

can't arbitrarily map virt addr to phys addr, too much to track

Physical memory is divided into 4k Byte frames, the virtual memory is divided into 4k Byte pages.

The operating system uses page tables to map the pages to frames.
If programs use the same physical memories, then the pages are mapped to the same frame.

<img src="./png/Lesson13Notes-image-3.png" alt="alt text" width="600" />

- need 1 entry in pt for each page in virt mem, need 1 pt per ps
- page frames is the phys mem / page size

<img src="./png/Lesson13Notes-image-4.png" alt="alt text" width="600" />

## Where is the Missing Memory

Some of the virtual memory pages are actually stored on a hard disk, rather than in memory.
- these pages can't be directly accessed by ps'er, need to be brought in from disk
- vm of apps can exceed phys mem, so some mem apps think they have are on disk

<img src="./png/Lesson13Notes-image-5.png" alt="alt text" width="550" />

## Virtual to Physical Translation

The virtual address is separated into the virtual page number (the MSB) and the page offset (LSB).
- ofs where in page, vpn which page


The virtual page is translated (using a page table) to the physical frame number.
This physical frame number is combined with the page offset (phys addr) to determine the physical memory.

<img src="./png/Lesson13Notes-image-6.png" alt="alt text" width="600" />

- 16 bit virt addr, 4 entry pt
    - msb 2 bits are the vpn, remaining 14 bits are the ofs
- take the pt entry for phys frame num and concatenate with the ofs bits

<img src="./png/Lesson13Notes-image-7.png" alt="alt text" width="600" />

## Size of Flat Page Table

Flat page tables = one entry per page in virt addr space.
- even for pages pgrm never uses, unnecessarily large
- entry contains frame num + bits that tell us if page is accessible (entry size similar to phys addr)

Page table size = (Virtual Memory / Page Size) * Size of Entry

- say if virt mem 64 bit space, page table can't fit in mem

<img src="./png/Lesson13Notes-image-8.png" alt="alt text" width="650" />

- 2 ps, 32 bit virt addr, 2^12 or 4 kb page size, 8 b per entry
    - doesn't matter how much phys mem we have or what each ps using
- flat pt size proportional to addr space (how much mem it addresses, not using)

<img src="./png/Lesson13Notes-image-9.png" alt="alt text" width="600" />

## Multi-Level Page Tables

Multi-level page tables are used for large virtual memories.
- use bits from va to index tables

Multi-level page tables avoid having page entries for the unused virtual memory addresses.

<img src="./png/Lesson13Notes-image-10.png" alt="alt text" width="650" />

## Multi-Level Page Table Structure

The page number is partitioned into inner and outer page numbers, leading to a hierarchical page table.
- outer: take outer page num and index outer pt
    - each entry in outer pt -> which inner pt
- inner: take inner page num and index into inner pt -> frame num

- for every possible page num have frame num in one of the inner pt
    - total size of inner pt is size of original flat pt, and we've added the outer pt

<img src="./png/Lesson13Notes-image-11.png" alt="alt text" width="600" />

- with the flat, we get 2^4 = 16 pt entries
- with 2 level
    - 2 bit = 4 outer pt entries
    - 2 bit = 4 inner pt entries

- if there's large unused part of the addr space, can mark the entry unused in outer pt and eliminate the corresponding inner pt
- 1 outer pt that can fit into mem + small num of inner pt

<img src="./png/Lesson13Notes-image-12.png" alt="alt text" width="600" />

## Choosing the Page Size

- flat pt
    - 32 bit addr space, 2^12 or 4 kb page size, 8 b entry
- 2 level
    - figure out how many inner pts used
    - 12 bit ofs to index into 4 kb page, 2^10 or 1024 entries for inner/outer pt
    - outer pt: 2^10 entries * 8 b
        - which entries point to inner pt, which we can save
    - first usage:
        - all addrs within the range have same outer page num (entry 0)
    - second usage:
        - all addrs within the range have same outer page num (entry 1023)
    - 1022 entries not used in the outer pt
        - 2 inner pt * 1024 entries * 8 b
        - + 8 kb outer pt size

<img src="./png/Lesson13Notes-image-13.png" alt="alt text" width="600" />

- 2^48 pages, split the 48 bits among the 4 levels
- 4 gb usage, 2^32 b = 2^16 pages of 64 kb page size
- 1 innermost pt covers 2^12 pages/entries 
    - to cover 2^16 pages, need 2^16 / 2^12 = 2^4 or 16 innermost pt
    - next pt up has 2^12 entries, only use 16 innermost pt so 1 is enough for 16 entries
- 19 pt, each of which is 2^12 * 8 b = 32 kb

<img src="./png/Lesson13Notes-image-14.png" alt="alt text" width="600" />

Larger Pages:

- mean smaller page tables - which is good
- mean internal fragmentation - which is bad
    - wasted space within a used page

Smaller Pages

- large page tables - bad

A compromise between the large and small pages means a page size that is a few KBytes to a few MBytes.

## Memory Access Time with V→ P Translation

Additional time must be allowed for the virtual to physical address translation.

for load/store:
- compute virt addr (quick)
- compute page num (quick)

The extra steps required for translation are:
- Computer the physical address of the page table entries (fast)
    - add page num to beginning addr of pt
- read the page table entry
    - where is pt? in mem
- compute the physical address (fast)
    - combine the frame num + ofs

- access cache (sometimes mem) (slower)

The translation can be longer than the memory access time.
- for each load/store would need mem access for the pt
    - for multi-level (4), need to do this process multiple times

<img src="./png/Lesson13Notes-image-15.png" alt="alt text" width="600" />

- 10 cycles for outermost pt, 10 for next, 10 for innermost
- 1 (compute addr) + 3 * 10 + 1 (cache hit) + 10% (miss rate) * 10 (penalty)
    - 30 cycles for virt -> phys translation

<img src="./png/Lesson13Notes-image-16.png" alt="alt text" width="600" />

- 1 + 3 (1 (cache hit) + 10% (miss) * 10) + 1 + 10% * 10
    - 6 cycles for virt -> phys translation even if cached

<img src="./png/Lesson13Notes-image-17.png" alt="alt text" width="650" />

## Translation Look-Aside Buffer (TLB)

To speed up the translation, a special, small cache is used, called the TLB.

why not use cache itself?
- cache is big, mostly for data
    - instead of 16 kb cache, if pages are 4 kb, only need 4 entries in tlb
- cache accessed for each level of pt
    - tlb stores only final translation
    - 4 level = 4 accesses to only 1 access

- perform translation using page tables, put translation in tlb

For a TLB miss the operating system (Software TLB Miss Handling)
- os can use any pt it wants
or the processor updates the TLB (Hardware TLB Miss Handling).
- pt needs to be accessible by hw
- more hw cost but faster

<img src="./png/Lesson13Notes-image-18.png" alt="alt text" width="600" />

- if ps'er accessing up to 32 kb of mem
    - tlb covers same amount of mem as cache (8 pages)
- if ps'er not accessing all the data in the mem, need more pages to cover same amount of mem
    - 512 blocks in the cache spread across diff pages

<img src="./png/Lesson13Notes-image-19.png" alt="alt text" width="550" />


## TLB Organization

A TLB is similar to a cache.

- TLB tends to be Fully or Highly Associative
    - want small and fast
- TLB Size = 64 to 512 entries (if more entries are needed, use a two level TLB)
    - L1 small and fast (single cycle hit)
    - L2 several cycle hit, larger

- 1 mb, 2^20
- 4 kb page
    - 256 pages in the array
- first access is L1 miss with tlb entries created
    - after first byte misses, hits for remainder of 4 kb page (4095 * 256)
    - after 128 entries filled, remainder 128 evicts (and miss too) for the 256 pages
- only access l2 tlb if l1 miss
    - l1 misses - l2 misses
        - 10 l1 misses and l2 misses initially on the 256 pages
    - 256 pages fits into 1024 entry l2

<img src="./png/Lesson13Notes-image-20.png" alt="alt text" width="600" />