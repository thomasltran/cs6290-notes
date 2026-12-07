# Multi-Processing

Multiprocessors can have shared or distributed memory.

With a shared memory the programmer must ensure the processors cannot access the same memory location at the same time. Communication between processors is done through the shared memory.

With distributed memory the processors must communicate through message passing.

## Flynn's Taxonomy of Parallel Machines

classifies how many instr streams and data streams.

- SISD - Single Instruction, Single Data - typical single core processor
- SIMD - Single Instruction, Multiple Data - vector processor
- MISD - Multiple Instruction, Single Data - stream processor, not used very often
- MIMD - Multiple Instruction, Multiple Data - multi-processor

<img src="./png/Lesson18Notes-image.png" alt="alt text" width="650" />

## Why Multi-processors

Uniprocessors are preferable, but are limited by the frequency and instruction width.
- unips'ers already 4 wide
    - diminishing returns from going even wider (more instr/cycle, but pgrm doesn't benefit as much from paralleism)
    - make faster by increase freq, so voltage increases = power grows cubically

- but moore's law continues with 2x transistors every 18 months
    - 2x cores every 18 months -> 2x perf every 18 months, assuming we can use all the cores

- preferable to have 2x fast unips'er over 2 cores, but ran out of returns to do with unips'ers

- in new, core half the size and power
    - can replace with single new core occupying whole area with better ipc and more power
        - if we consume whole power budget of chip (100w), how much can we increase freq and what's the speedup
            - 75w -> 100w; 1.33 increase
                - P proportional to v^2 * f, v proportional to f
                - P_new = k * (f_new)^3, P_old = k * (f_old)^3, divde new by old to find the freq increase
            - speedup from freq (2.2/2), speedup from ipc (1.4), speedup from fewer instr (but bc same code it's 1)
    - or put two new cores on the same chip area
        - operating at same freq, split into 2 pieces, at speed we're doing for one of the pieces

<img src="./png/Lesson18Notes-image-1.png" alt="alt text" width="600" />

## Multiprocessor Needs Parallel Programs

Disadvantages of Multiprocessors:

- Parallel code is much harder to develop and debug.
- Performance Scaling is difficult to achieve
    - as we increase num of cores, perf keeps improving in proportion to num of cores
    - more work for incremental improvements

<img src="./png/Lesson18Notes-image-2.png" alt="alt text" width="454" />

## Centralized Shared Memory

UMA - Uniform Memory Access Time: All cores have caches, but share the main memory.
- Each core can share information by reading/writing to the main memory.
- any core can access the i/o

<img src="./png/Lesson18Notes-image-3.png" alt="alt text" width="600" />

Also called Symmetric Multiprocessor (SMP)

- having more cores mean we'll be running pgrm's that access more data -> larger mem, many acccess

<img src="./png/Lesson18Notes-image-4.png" alt="alt text" width="600" />

## The Problems with Centralized Main Memory

- Memory needs to be large (and is therefore slow)
- Memory get too many accesses/second
    - misses from cores go to mem
- Memory bandwidth contention
    - accesses are getting serialized, adding more cores means they wait even longer

Centralized Main Memory works only for small numbers of cores (<16)

## Distributed Shared Memory

Non-Uniform Memory Access (NUMA): Each core will have its own cache and a slice of the main memory.

Advantages:
- Each core will have fast access to its own slice of main memory.
- The memory bandwidth scales with the number of cores - more cores, more bandwidth.

With NUMA the operating system should put the stack and data pages for core N in the memory slice associated with core N.
- quick access to local mem, nw not used for majority of accesses
- only core N accessing the stack
- one core might initialize the data, put data in its slice, then everyone might access it

<img src="./png/Lesson18Notes-image-5.png" alt="alt text" width="600" />

## Distributed Memory

Multi-computer or Cluster computer: There is no sharing of memory, each core has its own
- cache
- memory
- network interface card.

A network message must be used for communicating between cores.
- core has cache miss -> goes to core's mem
    - if it wants to access from another core's mem, needs to create network msg, and get a response (explicit communiciation)

This structure forces the programmer to think about the communication between computers.
- shared mem pass data using shared mem (r/w)
- this uses msg passing

<img src="./png/Lesson18Notes-image-6.png" alt="alt text" width="600" />

## A Message Passing Program

With an array manipulation program, each core gets a portion of the array.
- The cores each work on their portion and send the result to one processor for compilation.
    - match send/recv

<img src="./png/Lesson18Notes-image-7.png" alt="alt text" width="600" />

Message passing requires that messages be acknowledged between cores.
- can identify local execution vs parts that need to be communicated

## Shared Memory Program

The shared memory must be locked and unlocked so that only one core at a time can access a memory location.
- no need to distribute arr, in shared mem

Barriers are required to make sure all the cores have completed their task before moving on to the next task.
- prevents core 0 from printing out partial sum

<img src="./png/Lesson18Notes-image-8.png" alt="alt text" width="600" />

## Message Passing vs Shared Memory

Message Passing:

- Communication is done by the programmer
- Data Distribution is done manually by the programmer
- HW Support is simple
- Program Correctness is difficult
- Program Performance is difficult

Shared Memory

- Communication between cores is automatically part of the system
- Data Distribution is automatically part of the system
- HW Support is extensive
- Programming Correctness is less difficult than message passing
- Programming Performance is very difficult to achieve

<img src="./png/Lesson18Notes-image-9.png" alt="alt text" width="600" />

For Data distribution the number of lines of code:
- Message Passing > Shared Memory

Synchronization adds
- No lines of code in message passing (send/recv does it)
- Extra code needed for shared memory

<img src="./png/Lesson18Notes-image-10.png" alt="alt text" width="600" />

## Shared Memory Hardware

Shared memory needs extensive hardware support

Types of Shared Memory:
1. Multiple cores share the same physical address space
    - UMA, NUMA
2. Multi-Threading by time sharing a core
    - same core = same phys mem
3. Hardware Multi-threading with 
    - coarse grain threading: chain thread every few cycles, hw support for switching/saving registers
    - fine grain threading: change thread every cycle, even more hw support
    - simultaneous multi-threading: in any given cycle doing instr that belong to diff threads, hyperthreading, extensive hw support

## Multi-Threading Performance

No MT: overhead to switch between threads and determine which thread to run next

CMP: two cores, each executes one thread
- 2x hw cost

Fine-grain: separate regs for threads and more scheduling logic
- benefits from doing work during periods of idleness

Multi-threading: A core switches between threads, this makes it appear that the tasks are completed simultaneously.

In SMT: a core can execute multiple threads at the same time.
- utilizing under issued slots in ooo ps'er
- closer perf to cmt without as much cost

<img src="./png/Lesson18Notes-image-11.png" alt="alt text" width="600" />

- with the fp thread
    - smt gets 4 instr/cycle with each thread managing the fp/int slots
    - 2 cores gets 4 instr/cycle with 1 core doing fp and other doing int
- if we didn't have fp intensive thread and 2 integer only thread
    - 2 core would be most cost effective
        - gets 2 issue perf in each core for cost of 2 cores
            - 4 instr/cycle
        - smt gets 1 issue perf bc both threads sharing the slots for the cost of more than 1 core
            - 2 instr/cycle

<img src="./png/Lesson18Notes-image-12.png" alt="alt text" width="600" />


## SMT Hardware Changes

- pc -> instr cache (superscalar) -> decoder -> renamer to update rat -> rs -> exe -> track commits in rob

SMT is not much more expensive than a UMA or Fine Grained Multi-threaded core.
- don't need to change decoding logic or renaming (oblivious to where instr came from)
- rs shared between threads, exe units use the vals given
- can interleave instrs in rob, but means can't commit instrs from a thread if a diff thread's instr hasn't been done

For an SMT machine:
- Add a program counter
    - with logic to fetch from pc's
- Add a RAT
    - 1 for each thread that we access depending on what we're renaming
- Add architectural registers
    - separate regs for each thread
    - deposit results from ROB to separate ARFs for threads and paths to send it

<img src="./png/Lesson18Notes-image-13.png" alt="alt text" width="600" />

## SMT, Data Cache, and TLB

vivt: virt indexed virt tagged cache
- send virt addr to cache, use data that comes out
- but 2 threads might have diff addr spaces, cache doesn't know which (aliasing between 2 threads, wrong data)
    - could flush cache for course grained, but for fine grained doing it every cycle so can't

<img src="./png/Lesson18Notes-image-14.png" alt="alt text" width="600" />

vipt: virt indexed phys tagged cache
- avoids aliasing, fine bc phys tags compared with tlb
- assumes when we use virt addr to index tlb, doesn't look at just the page num in virt addr (2 threads could have same page num translated to diff things)
    - tlb thread aware: single bit that tells which thread the mapping is for
        - send page num and thread id to tlb, retrieves phys page num and compares with d$ phys tag to check if hit, get data

<img src="./png/Lesson18Notes-image-15.png" alt="alt text" width="600" />

- With a VIVT machine SMT will lead to the wrong data being used
- With a VIPT and a PIPT machine the TLB must know which thread belongs to which processor

## SMT and Cache Performance

The cache is shared by all the SMT threads.
- This is good for fast data sharing
    - i.e. thread 0 stores A, thread loads A = hit; doesn't need to go to shared mem
- This is bad because cache capacity and associativity is shared by all threads, which can lead to cache thrashing.
    - if working set(t0) + working set(t1) - common working set(t0, t0) > d$ size = cache thrashing (data doesn't fit in cache, many misses)
        - if working set(t0) < d$ size, smt worse than doing one at a time (thread would've fit within cache by itself)
            - smt made use of underutilized resources, but assumed we keep similar cache perf

- pgrm A ws doesn't fit in cache, B and C fits individually and together, A B C combined doesn't
    - running A then B then C doesn't fit from SMT

<img src="./png/Lesson18Notes-image-16.png" alt="alt text" width="600" />