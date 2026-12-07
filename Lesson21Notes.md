# Memory Consistency

Memory consistency determines the order of accesses by different cores. Memory consistency and sequential consistency go hand-in-hand in ensuring programs execute properly. Without sequential consistency a program execution cannot be guaranteed to have the same outcome with time.

## Memory Consistency

Coherence defines the order of accesses of threads to the same address. 
- need this to share data
- It does not say anything about accesses to different addresses.

Memory Consistency defines the order of accesses to different addresses.

## Consistency Matters

Consistency ensures the program order is the same as the execution order. especially in OOO processors.

- c1 stores 1 in D, 1 in F
- c2 loads F to r1, D to r2
- suppose c2 reorders loads in actual execution order, ok in unips'er/multips'er most of the time
- can r1 be 1 and r2 be 0 in pgrm order? no. execution order? yes
    - doesn't violate coherence, do we care?

<img src="./png/Lesson21Notes-image.png" alt="alt text" width="600" />

- c2 computes data and sets flag (pgrm order), c1 prints (reordered)
    - 15 pgrm order
    - c1 can exit before checking the flag by predicting
        - can read the data, 0 at that point, see prediction correct, print
            - similar for 10, if data read after prediction
- writes in same core happens in pgrm order, not possible for 5 or other

<img src="./png/Lesson21Notes-image-1.png" alt="alt text" width="600" />

## Why We Need Consistency

Additional ordering restrictions are needed to prevent the incorrect outcomes that can occur in Data Ready Flag synchronization and Thread termination.
    - thread A creates thread B
        - thread B works, updates data
            - thread A waits until B exits (via syscall)
                - thread B done, os marks B done
                - check for B exiting might be branch predicted + confirmed, even when B isn't done yet

## Sequential Consistency

The result of any execution should be:
- As if the accesses were executed in-order by each processor
- As if the accesses among different processors were arbitrarily interleaved

Simplest Implementation of Sequential Consistency:
- A core performs the next access only when all previous accesses are complete.

In the example, can't read the data until the flag set
- can still predict, but have to delay reading data until flag read

<img src="./png/Lesson21Notes-image-2.png" alt="alt text" width="430" />

Unfortunately this leads to poor performance.

- mem level parallelism = 1
    - load miss -> sent to mem -> ps'er continues finding independent instr to find another load miss and sending to mem while first miss ongoing
        - cost of full miss not paid every time
        - without mlp: do some execution -> wait for mem to respond...

<img src="./png/Lesson21Notes-image-3.png" alt="alt text" width="600" />

## Better Implementation of Sequential Consistency

- A core can reorder loads
- Detect when sequential consistency may be violated and fix it.

rob keeps instr in pgrm order
- knows lw A comes before lw B
- potential sc violation comes if lw B before lw A
    - only if sw B affects what B would've been if in pgrm order; reading ahead of pgrm order if there's a write
    - anything we load ooo, monitor coherence traffic until lw B becomes in order
- rob's commit ptr still at A, can replay it

<img src="./png/Lesson21Notes-image-4.png" alt="alt text" width="600" />

To detect and fix a SC violation:
- monitor the coherence traffic produced by other processors
    -Coherence traffic refers to the load and store commands, especially ooo commands

## Relax Consistency

Tell the programmers that they cannot expect sequential consistency for all instances.

Four types of ordering
- wr A -> wr B
- wr A -> rd B
- rd A -> wr B
- rd A -> rd B

sc all types must be obeyed, otherwise have to fix reorder situation that results in diff outcome than pgrm order execution

relaxed, some not obeyed
- Usually RD A → RD B must be programmed in correct order
- allow reordering of normal accesses
- add special non reorderable accesses
    - must use these when ordering matters
    - x86 msync instr
        - normally all accesses may be reordered, but no reordering across msync
            - all the lw, sw.. done before msync, and msync done before the next set of instrs
        - wait for flag set, make that happen, then use data
            - can't reorder data read before flag in msync

<img src="./png/Lesson21Notes-image-5.png" alt="alt text" width="650" />


- all possible reorderings, but only to diff locations
    - cache coherence and unips'er behavior: access to same var inorder
        - lock in pgrm order

- lw var: could load someone else's data, need lock first
- sw var: could release lock then write to var
- lock is an acquire -> msync -> access/modify data -> msync -> release lock

<img src="./png/Lesson21Notes-image-6.png" alt="alt text" width="600" />

- barrier: both acquire and release; need msync before/after

## Data Races and Consistency

Data race: accesses to the same address by different cores that are not ordered by synchronization.
- when rd -> wr, wr -> rd, or wr -> wr to same var

A data-race-free program cannot create data races.
- A key property is the program will behave the same in any consistency model
- So the program can be debugged in a sequential consistency model, then run on a relaxed consistency model

In a non-data-race-free program anything can happen.

<img src="./png/Lesson21Notes-image-7.png" alt="alt text" width="650" />

## Consistency Models

- Sequential Consistency
- Relaxed Consistency Models
    - weak, ps'er, release, lazy release, scope...
- The key to these: all of them support synchronization operations that ensure the correct order occurs.
