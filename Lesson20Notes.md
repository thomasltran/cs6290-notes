# Synchronization

Synchronization requires the use of locks and barriers. This lesson discusses synchronization as well as various locks and barriers.

## Synchronization

Thread A and Thread B are executing programs.
If the threads both modify the same memory location, the order of the modifications is important.
Thus the need for synchronization.
- 2 threads A and B counting separate halfs of document for letter freqs; if executions happen in interleaved fashion could get wrong result
    - load letter from mem, load count for letter from mem, add 1 to count, store new count in mem

<img src="./png/Lesson20Notes-image.png" alt="alt text" width="650" />

Atomic Code Sections - these are sections of code that must be executed completely, one at a time.

Mutual Exclusion - a type of synchronization used for atomic sections of code. Also called a lock.

Before entering a critical section, a lock must be implemented.
- If the lock is held by a core, other cores that want to use the lock have to wait (or spin) until the lock is free.
- The lock is freed at the end of the critical section.

<img src="./png/Lesson20Notes-image-1.png" alt="alt text" width="650" />

<img src="./png/Lesson20Notes-image-2.png" alt="alt text" width="600" />

Locks force mutual exclusion.
Locks are just locations in shared memory.

## Lock Synchronization

Mutex = mutual exclusive variable

- Say int as lock, initialize lock to unlocked value.
- Lock: spin while lock is held, then once free take it
- Unlock: free the lock

Checking and acquiring a lock must be atomic, otherwise two or cores could hold the lock at the same time, defeating synchronization.

<img src="./png/Lesson20Notes-image-3.png" alt="alt text" width="600" />

## Implementing Lock()

1. The lock is checked.
    - need to protect the check and set
2. If the lock is free, acquire it.
3. If the lock is not free, spin until the lock is free.
4. If the lock is held by the core, unlock it.

<img src="./png/Lesson20Notes-image-4.png" alt="alt text" width="514" />

Lamport's bakery alg: normal loads/stores to replace the lock magic, but expensive
or
An instruction that both reads and writes to memory is required to implement lock().

<img src="./png/Lesson20Notes-image-5.png" alt="alt text" width="600" />

## Atomic Instructions

3 Main Types of Atomic Instructions:

1. Atomic Exchange - the contents of a register and memory location are swapped.
    - The drawback of this is it continues to swap while waiting to acquire the lock
      - mem writes all the time, even if lock busy
    - reg gets what was in mem location, mem location gets what was in reg
    - atomically set lockvar
2. Test and Write - test the lock before trying to acquire it. 
    - If the lock is free, it can be acquired.
    - If the lock is not free, don't try to write to it.
    - This method corrects the drawback of the Atomic Exchange.
      - But this is a strange instruction, it is neither a store or load (not ideal for ps'er design)
    - read mem location (lock) -> if 0, store r1 into the mem location and r1 = 1
      - if not 0, don't store into mem location and set r1 = 0
    - only does write if unlocked

<img src="./png/Lesson20Notes-image-6.png" alt="alt text" width="600" />

<img src="./png/Lesson20Notes-image-7.png" alt="alt text" width="650" />

- as long as lock occupied for tstsw, only reading the lockvar not writing
  - coherence: writing keeps invalidating copies -> generates bus traffic
    - for read, everyone reading from cached copy in S state
    - for write, invalidates and everyone sees new val and tries to grab the lock
  

<img src="./png/Lesson20Notes-image-8.png" alt="alt text" width="600" />

Atomic read/write in the same instruction is bad for pipelining.
- swap/ts can't do r/w in same cycle in same mem location in mem stage (load and store separate)
  - would need to add mem2, mem3, but then stages added for all instrs
- separate atomic r/w into 2 instrs

<img src="./png/Lesson20Notes-image-9.png" alt="alt text" width="424" />

1. Load Linked / Store Conditional (LL/SC):
    - Linked Load (read) - behaves like normal load (reads from mem location) but also saves the address from which it loaded to a link register.
    - Store Conditional (write) - checks first if the computed address == the one in link register. 
      - If the two addresses are the same, the instruction is completed (normal store, rets 1).
      - If the two addresses are not the same, the store is not completed (ret 0).

## How is LL and SC Atomic?

LL/SC needs to behave like single atomic instr, so writes from other ps'ers can't come inbetween without us knowing.
- if LL finds lock available, SC should only succeed if lock still available
  - snoop write on bus for the link reg, put 0 in link reg if it gets invalidated
    - if LL sees free -> try SC, if link reg doesn't match addr of lockvar will fail (link reg 0)
    - relies on coherence

<img src="./png/Lesson20Notes-image-10.png" alt="alt text" width="650" />

LL/SC atomic by itself
- if R1 == 0, failed, so try again

The store conditional fails if another core has already done LL/SC. If the code is simple, locks are not needed, the LL/SC can be used directly.

<img src="./png/Lesson20Notes-image-11.png" alt="alt text" width="650" />

- putting 1 in R1, load curr val of lockvar into R2, trying to put 1 into lockvar
  - what conds to retry the trylock?
    - did we read lock that was free (proceed if R2 == 0)
    - did the write succeed (if R1 == 1)
      - if we found lockvar available, did we successfully store 1 (if R1 after SC == 1 proceed)
        - bc if R1 == 0, another SC succeeded so R1 == 0 for that
    - 3 and 5 checking link reg (hidden, accessed implictly through LL/SC), no instr can read it

<img src="./png/Lesson20Notes-image-12.png" alt="alt text" width="600" />

## Locks and Performance

If cores are waiting on a lock, the energy spent spinning is quite high and it overloads the bus.

When the bus is overloaded with cores checking lock availability even the core that has acquired the lock is slowed down.

- atomic exchange
  - c0 grabs lock, lockvar in M
  - c1 tries to grab lock, writes to lockvar, lockvar in M
    - c0 lockvar in I
  - c2 tries to grab lock, writes to lockvar, lockvar in M
    - c0 c1 lockvar in I
  - as long as lock held, c1 and c2 spins causing activity on bus, power hungry
    - c0 that's doing useful work (holding lock) will be slower, say if there's a cache miss, bc has to wait for busy bus
    - say lockvar 0 M by c0 writing, then c1 grabs lock, lockvar in M

<img src="./png/Lesson20Notes-image-13.png" alt="alt text" width="600" />

## Test and Atomic Op Lock

The drawback of LL/SC can be mitigated by using a Test-and-Atomic Operation Lock.

Test - wait for lockvar to become free using a normal read, when it becomes free, do an Exchange.
    - This will reduce the bus traffic, only the cache is checked.

- use normal loads (reads) to wait lockvar  
  - if free, grab using atomic exchange
    - no point in doing exchange unless the lock is free, only here for atomicity of grabbing
  - c0 grabs lock, lockvar M
  - c1 tries to grab lock, lockvar S
    - c0 lockvar O
    - c1 keeps getting cache hits, no longer generating bus traffic so long as c0 busy with lock

<img src="./png/Lesson20Notes-image-14.png" alt="alt text" width="600" />

- before trying to write (store), check if lock free
  - B: if we load busy val (1), repeat the LL
  - A: see lockvar free, try to get it
  - C: see if we successfully got lockvar (1)

<img src="./png/Lesson20Notes-image-15.png" alt="alt text" width="600" />

- unlock done by thread that has the lock
  

<img src="./png/Lesson20Notes-image-16.png" alt="alt text" width="600" />

## Barrier Synchronization

A barrier makes sure all the threads wait for the completion of a task before allowing any to go past the barrier.

Two variables are required for a barrier:
1. A counter to count the number of threads as they arrive at the barrier.
2. A flag that is set when the number of threads at the barrier equals the number of threads required.

<img src="./png/Lesson20Notes-image-17.png" alt="alt text" width="650" />

## Simple Barrier Implementation

- The first thread will set the release to 0
- Count each thread
- When the last thread arrives, unlock the barrier.
- Set the release to 1 (one or more threads can do this)
- Spin while waiting for the release to be 1

<img src="./png/Lesson20Notes-image-18.png" alt="alt text" width="600" />

## Simple Barrier Implementation Doesn't Work

- If core 0 arrives first, it spins and waits for core 1 to set the release to 1. 
- If core 0 is delayed from checking the release, core 0 will wait at the barrier.
- If core 1 returns to the barrier, it will now also wait. 
  - core 1 should set release to 1, but when it happens core 0 could be suspended (i.e. interrupt) -> core 1 sets release to 0 on next iter and core 0 stuck, core 1 will be stuck too
- The two threads will wait indefinitely for the other to set the release, this is called Deadlock.

<img src="./png/Lesson20Notes-image-19.png" alt="alt text" width="650" />

- barrier only executes 1 time, will work
  - release works guaranteed to be updated from cache coherence, or both reads count == total

<img src="./png/Lesson20Notes-image-20.png" alt="alt text" width="550" />

## Reusable Barrier

To solve the deadlock problem, a reusable barrier must be used.
- value for releasing the barrier won't be same for all instances of the barrier

Instead of setting the release to 0 and waiting for the release to equal 1, the threads look for the release to be flipped.
- localSense: local to threads, what release should be to get out
  - instead of thread 1 flipping the flag again causing thread 0 to spin indefinitely, it'll wait for the flipped localSense val in its next iter
    - eventually thread 0 checks, sees release is 1, then flips it

<img src="./png/Lesson20Notes-image-21.png" alt="alt text" width="600" />