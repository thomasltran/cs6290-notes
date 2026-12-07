# Memory

This lesson discusses the basic 1 bit DRAM and SRAM. Then expands to discuss the organization of a large scale memory system, including row and column reads and writes. Memory controllers and their role in DRAM is also explained.

<img src="./png/Lesson15Notes-image.png" alt="alt text" width="650" />

## Memory Technology: SRAM and DRAM

Random access: access any mem location by addr without needing to go thru all mem locations

SRAM = static random access memory.
- Static = retains data when power is on.

DRAM = dynamic random access memory.
- Dynamic = loses data unless refreshed.

Both lose data when power not supplied.

SRAM requires more transistors per bit than DRAM which needs one per bit, but is faster.

## One Memory Bit SRAM/DRAM

- matrix of bitline and wordline
    - wordline: controls transistor to open/close cell to bitline
    - bitline: detect what cell has, look at diff between bitlines
- sram: 2 inverters, 2 transistors
    - 2 bitlines
- dram: 1 transistor, cell made up of capacitor (stores bit); capacitor buried by transistor
    - loses bit over time because leaky, periodically read/store the bit
    - destructive read: dram cell loses val after it's read
    - 1 bitline

<img src="./png/Lesson15Notes-image-1.png" alt="alt text" width="600" />

- trench cell has smaller area (chip size proportional to chip cost)

<img src="./png/Lesson15Notes-image-2.png" alt="alt text" width="600" />

## Memory Chip Organization


Wordlines activate cells.
Bitline: memory cell exists at intersection between wordline and bitline.
Sense amplifier: bitlines connected to this, sense changes on bitline and amplify them to raise/lower voltage for 1 or 0
Row buffer: latch signals produced by sense amplifier (1 or 0), stores correct vals read from whole row of cells.
Column Decoder: fed from row buffer, selects correct bit among row, uses column addr to output a single bit
    - if we wanted more output bits replicate the setup

Memory is organized and accessed using Row Decoders and Column Decoders.
- row decoder: activates 1 word line at a time, give bits of addr to determine which line (row addr)

<img src="./png/Lesson15Notes-image-3.png" alt="alt text" width="550" />

1. Say it's a dram read, so reads are destructive after the output
2. After sense amplifier determines correct bit, reverse direction and raise bit lines to make cells have correct vals again
- read then write for dram
3. make sure each of rows read every once in awhile so we can recover it
4. refresh row counter: refreshs each row
    - say refresh period T, N row, every T / N secs have to refresh 1 row which only lasts for T
        - while refresh going on, can't do real read

- timing for read to select, sense amp, and get vals back
    - 4 + 10 + 11, takes 25 ns/read -> take reciprocal for read/ns
- 500 microsec refresh period -> 1 sec / 500 microsec = 2000 refresh / sec
    - 2000 refresh * 4096 rows; same timing for refresh as reads, don't need to * 25 ns/read
- don't need the 11 ns write back for SRAM

<img src="./png/Lesson15Notes-image-4.png" alt="alt text" width="600" />

For write, use row addr, select row, read out the bits, sense amplifier, latches to row buff, write the modified bit to the row buff (cells lost vals for read anyways), then send it back
- also read then write for dram

<img src="./png/Lesson15Notes-image-5.png" alt="alt text" width="600" />

After the whole read process, can keep what we have in the row buff, change what we have in col addr, and read bits out of buff without a new DRAM access.
- So a row can be written and read at the same time, this is called fast page mode.
    1. open a page
        - provide row addr
        - select row
        - sense amp of what cells output
        - latch into row buf
    2. r/w to bits in row buf, multiple ops to the page before closing it
    3. want to do something to another row in mem, close the page
        - use sense amplifier to wb to row from row buff

<img src="./png/Lesson15Notes-image-6.png" alt="alt text" width="600" />

- Using the fast page mode, memory can be read in a more efficient order.

- 16 mb array, 12 bit row and 12 bit col addr (3 hex digits each)
- 10 ns open, 2 ns read, 5 ns close = 17 ns, then next addr is on diff page (row addr diff)
    - 7 accesses each to diff page * 17 ns
- reorganize: open page, access everything in the page (row) before moving on
    - F00: 10 ns open, 3 * 2 ns read, 5 ns close
    - E00: 10 ns open, 2 * 2 ns read, 5 ns close
    - E04 and 123, 2 * 17 ns

<img src="./png/Lesson15Notes-image-7.png" alt="alt text" width="600" />

## Connecting DRAM to the Processor

Misses and wbs from L3 cache -> front side bus -> mem controller chip (to connect to multiple mem) -> memory channel to diff drams
- mem latency seen from L3 cache not only mem access time in DRAM, but the req trip

Trip can be big part of latency, integrate mem controller on same chip as ps'er and caches
- no longer need front side bus, send reqs directly to DRAM

DRAM is accessed to the processor through the front-side bus using a memory controller.

The downside of this is the DRAM must be much more standardized and inflexible to work with the on-chip memory controller.
- design ps'er chip to talk to specific type of DRAM, need uniform protocols

<img src="./png/Lesson15Notes-image-8.png" alt="alt text" width="600" />