# Fault Tolerance

Dependability and failures are real life concerns. Understanding how to detect and recover from failures is the topic of this lesson. RAID 0 - RAID 6 are discussed.

## Dependability

Dependability = quality of a delivered service that justifies relying on the system to provide the service.

Specified Service = the expected system behavior

Delivered Service = the actual system behavior

System Modules have an ideal expected behavior. When the behavior deviates from the ideal the system to no longer provides the expected service.

## Faults, Errors, Failures

- Fault = module deviates from specified behavior
- Error = actual behavior differs from expected behavior
- Failure = system deviates from specified behavior

## Faults, Errors, and Failures Example

Example: An ADD function works in all cases, except the case 5 + 3 = 7.

Fault = pgrmming mistake

Latent Error = an error that occurs only when a specific task is performed.

(Effective) Error = a latent error that has occurred, an activated fault.

Failure = when the system deviates from the expected behavior.
- time we were computing was for meeting, not when it was supposed to be

A fault is needed to produce an error, but not every fault becomes an error.

For example: if the ADD function is never asked to produce the answer to 5 + 3, this is a fault that is never activated, so there is no error.

There can be an error in a system, and never have a failure.

For example: The ADD function produces the answer 5 + 3 = 7, but the answer is never used in the failure mode. This is an error that is not a failure.

<img src="./png/Lesson17Notes-image.png" alt="alt text" width="600" />

## Reliability and Availability

Reliability can be measured.

To measure reliability consider the system to be in one of two states

- Service accomplishment - normal state, providing the service expected
- Service interruption - the service not being provided

Reliability = a measure of the continuous service accomplishment

Mean Time To Failure (MTTF) = how long will the system provide service (service accomplishment) on avg before the next service interruption.

Availability measures service accomplishment as a fraction of overall time.

For example: if a system provides service for one year and has service interruption for one year.

- The availability for the system is: 50%
- The reliability for the system is 1 year.

If the system provides one month of service, then one month of service interruption for two years.

- The availability is 50%
- the reliability is 1 month

Mean Time to Repair (MTTR) when a service interruption occurs, how long until service is restored.

Availability = MTTF / (MTTF + MTTR)

- mttf
    - (12 + 4 + 14) / 3
- mttr
    - (1 + 2 + 3) / 3
- availability
    - 10 / (10 + 2) or add up all months in service divided by sum of all months (30 / (30 + 6))

<img src="./png/Lesson17Notes-image-1.png" alt="alt text" width="600" />

## Kinds of Faults

Faults Classified by Cause:

- Hardware Fault - hardware components fail to perform as designed
- Design Faults - software bugs, hardware design
- Operation Fault - operator and user mistakes
- Environmental Fault - fire, power failure, etc

Some faults may not result in errors.

Fault Classified by Duration

- Permanent Fault - cannot not be corrected once we have
- Intermittent Fault - recurring fault
- Transient Fault - fault occurs and does not occur again

<img src="./png/Lesson17Notes-image-2.png" alt="alt text" width="600" />

- not error or failure from permanent fault until phone gets wet

## Improving Reliability and Availability

Fault Avoidance
- Prevent faults from occurring
    - prevent liquids near electronics

Fault Tolerance
- Prevent faults from becoming failures.
    - redundancy, e.g. use ECC (error correction code)

Speed Up Repair (availability is improved)
- spare hard drive

## Fault Tolerance Techniques

Checkpointing (recover) - used for transient and intermittent faults
- The state of the system is periodically saved
- When an error is detected the system is restored to the correct state
- good for transient and intermittent faults
- If checkpointing and system restore takes too long, then this considered a service interruption.

2-Way Redundancy (detect)
- Two modules do the same work
- outcomes are compared
- Roll back if the outcomes are different
- This method requires a system recovery technique

3-way Redundancy (detect and recover)
- 3 or more modules do the same work
- if the outcomes are different, the majority wins
- This method is expensive, but it can tolerate a fault in one module.
    - if 2 modules fail can't tolerate

## N-Module Redundancy

N = number of modules

- N=2 Dual Module Redundancy - detects but does not correct 1 faulty module
- N=3 Triple Module Redundancy - corrects 1 faulty module
- N=5 Five Module Redundancy - detects and corrects up to 2 modules
    - abort at 2 wrong results bc risk having 3 failures

<img src="./png/Lesson17Notes-image-3.png" alt="alt text" width="600" />

- N module redundancy doesn't guard against other faults unless computers in other places or ps'ers have diff design

## Fault Tolerance for Memory and Storage

- dual/triple module redundancy: overkill, typically for hw that does computation

Error Detection and Error Correction Codes
- Parity: add one extra bit (the XOR of the data bits). 
    - If a bit is in error, the parity bit will detect it
- ECC: this code can detect and correct a single bit. It can also detect two bit errors, but it cannot fix them.
    - secded (single error correction, double error detection)
- RAID: Redundant Array of Independent Disks

## RAID

Redundant Array of Independent Disks
- several disks are used in place of one disk
- each disks detects errors using ECC
    - know which disk has error

Goal of RAID
- better performance
- Read/Write accomplishment even when there is a bad sector or when a disk fails.

## RAID 0

With 1 disk, can't get more perf than reading more than 1 track at a time.

Uses striping to improve performance.
- each track called a stripe

RAID 0 takes 2 disks and makes it look like 1 disk.

The advantages of this are:

- Twice the data throughput of a single disk
    - if all desired data on a single stripe, only single disc throughput
- Less queuing delay

Disadvantage

- Reliability is worse

<img src="./png/Lesson17Notes-image-4.png" alt="alt text" width="650" />

## RAID 0 Reliability

f = failure rate for a single disk
- failures for single disc per second (failures/disk/second)

For a single disk MTTF = 1/f
- or mean time to data loss (MTTDL) = mttf of 1 disc

N Disks in RAID 0
- fN = N * f1
- MTTFn = MTTDLn = MTTF1 / N
- say 2 disks -> MTTF2 = MTTF1 / 2

- striping data across disk with no redundancy
    - 800 gb capacity with 4 disks
- spread r/w load evenly across disks
    - 40 mb/s throughput
- 100000 hr / 4
    - 25000 hr for N = 4

<img src="./png/Lesson17Notes-image-5.png" alt="alt text" width="600" />

## RAID 1 Mirroring

A second disk is a copy of the first disk.

The write performance is the same as for 1 disk.

The read performance is twice the performance of one disk.

Tolerates any faults that affects 1 disk.
- ecc on each sector of each disk for error detection, can read correct copy on other disk

## RAID 1 Reliability

Same data on both disk
- write: write to each disk
    - same perf as 1 disk alone
- read: read any one disk
    - 2x throughput of one disk alone

2 Disks in RAID 1

MTTDL = (MTTF / 2) + MTTF

## RAID 1 Reliability if Disks are Replaced

With mirroring, both disks need to fail before MTTDL (data loss).
- both disks ok for MTTF1 / 2, one fails, remaining disk lives on for MTTF1
    - failure rate is constant, not affected by time

For Raid 1 with 2 disks, assumes no disk replaces:
- MTTDLraid1-2 = MTTF1 / 2 + MTTF1

How many times can we have MTTF1 / 2, when 1 disk fails, and during the time to replace it the other fails too
- when MTTR1 << MTTF1, probability of second disk failing during MTTR is MTTR1 / MTTF1, then get reciprocal (how many times we repair before second disk fails)
- MTTDL = (MTTF1/ 2) * (MTTF1/ MTTR1)
    - MTTDL way higher than for single disk, dramatically improving reliability

- data capacity same as 1 disk (both disk storing same data)
- read throughput twice as much, write is the same bc writing to one disk
    - writes take twice as long, 1/3 of a second doing reads and 2/3 doing writes

<img src="./png/Lesson17Notes-image-6.png" alt="alt text" width="600" />

- MTTF when both disks fail, same as MTTDL formula

## RAID4

The disks are block interleaved.

For N disks in RAID4

- N-1 disks contain striped data like RAID0
- 1 disk has parity blocks

xor stripes on each disk for parity for those 3 stripes

A damaged disk that cannot be corrected with ECC can be reconstructed by using the parity bit and the data values in the other disks.

RAID4 is a more general technique that mirroring.

A write to a RAID4 must write to the required disk and to the parity disk

A read just reads the required disk

<img src="./png/Lesson17Notes-image-7.png" alt="alt text" width="650" />

## RAID4 Performance and Reliability

Read Performance - the same throughput as N-1 disks
- don't use parity disk

Write Performance - ½ throughput of 1 disk. This is the primary reason why RAID5 is used.
- every write reqs we read the parity then write (2 accesses per write)

MTTF -
- if all the disks are operational: (MTTF of a single disk) / N
    - how long we have for first of N disks to fail
- if a disk fails, and NO repair is done: (MTTF of a single disk) / N + ((MTTF of a single disk) / (N-1))
    - not going to be better than MTTF of single disk, bad idea
- if the repair is done: (MTTF of a single disk) / N * (MTTF of a single disk) / (N-1) / (MTTR of 1 disk)

The MTTF of RAID4: (MTTF of 1 disk * MTTF of 1 disk) / (N * (N-1)*(MTTR of 1 disk))

<img src="./png/Lesson17Notes-image-8.png" alt="alt text" width="600" />

## RAID4 Write

When doing a write, the data and parity bit must both be written.

To update the parity bit without reading all the data bits:

- XOR the old data with the new data (read from data disk)
- XOR this result with the parity bit (read from parity disk)
- The final result of this XOR is the new parity bit (write to data disk and parity disk)

The parity disk will be a bottleneck because every read and write must access the parity bit.

<img src="./png/Lesson17Notes-image-9.png" alt="alt text" width="600" />

- data capacity, don't include the parity disk
- read throughput of the 4 data disks, write throughput half of the data disk
    - read throughput 8x write, in every second, 1/9 on read and 8/9 on writes
- mttf worst than raid 1, but better cost per gb (1/5 sacrificed vs 1/2 disk)

<img src="./png/Lesson17Notes-image-10.png" alt="alt text" width="600" />

- adding parity to mem which consists of 8 arrays
    - adding extra modules preferable over changing modules
        - can design for protected and unprotected memories
        - can protect against large failures in any single component (i.e. geographically located)
            - issue in row decoder can cause rows to be read wrong in every array, but can still detect since parity check not contained within the array

<img src="./png/Lesson17Notes-image-11.png" alt="alt text" width="600" />

## RAID 5

Distributed block-interleaved parity

The parity is spread throughout all the disks, there is no dedicated parity disk.

Read Performance = N * Throughput of one disk
- all 4 disks can be used to read data

Write Performance = N/4 * Throughput of 1 disk
- still have to read/write (4 accesses/write), but distributed across all disks
    - N/4 * throughput of 1 disk

Same reliability as RAID4, if we lose more than one disk is problem

<img src="./png/Lesson17Notes-image-12.png" alt="alt text" width="600" />

- data capacity: effective sacrifice 1 disk worth for parity
- throughput:
    - read: all disk have equal amounts of data, can use all 5
    - write: all disks support writes, need 4 accesses (read data, parity; update data, parity)
        - 1/4 the base
- MTTF: same as RAID4
    - how long until 1 disk fails * how many times we attempt repair before failure of one of remaining 4 disks

<img src="./png/Lesson17Notes-image-13.png" alt="alt text" width="600" />

## RAID 6

Two Parity Blocks/Group - similar to RAID 5 but with two parity bits per group

RAID 6 can still work with two failed stripes/group

The two parity blocks are different -
- one is a parity block
- second is a check block

If one disk fails - use the parity block

If two disks fail - use equations to reconstruct the data

- The overhead is much higher than for RAID 5 (2x)
- more write overhead (r/w parity/data block too now; 6 r/w)
- the probability of a second disk failing before the first failed disk is repaired is very small.
    - for independent failure, raid 5 is fine
    - for dependent failure included, raid 6 is safer