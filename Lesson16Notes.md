# Storage

- files, virt mem

Storage is slower with a higher capacity than main memory.

Performance of storage is based on two characteristics:

- throughput (bytes/sec from disk) → which is improving
- latency (time to get back data after req) → which is improving very slowly

- reliability: don't want to lose data
- diversity: magnetic, optical, tape, flash, etc.

## Magnetic Disks

Magnetic disks = Hard drives and floppy disks

Data bits are on both surfaces of the disks.

Sector: smallest readable unit on the surface
Disk capacity = num of platters * 2 * tracks/surface (num cylinders) * sectors/track * bytes/sector

<img src="./png/Lesson16Notes-image.png" alt="alt text" width="600" />

## Access Time for Magnetic Disks

- Seek time - time to move head assembly to the correct cylinder (tracks position among platter)
- Rotational latency - time to move to disk to the correct sector
- Data Read - time required to read the entire sector
- Controller time - time to check data (check sum, etc)
- I/O Bus time - time to load data on the bus and send to processor

Only one disk access can be performed at a time, so there is an additional
- Queuing delay - time to wait for availability of the disk

- can ignore queuing delay here
- 0-999 cylinders, on avg seek 500 cylinders away
    - seek 500 * 10 microsec
- on avg, half a rotation for the correct sector
    - rotational latency 1/2 * 10 ms (from 100 times/sec, 1 time/100 sec * 1000)
- 10 sector/track, read takes 1/10 of rotation
    - 1/10 * 10 ms (from disk rotation)

<img src="./png/Lesson16Notes-image-1.png" alt="alt text" width="600" />

## Trends for Magnetic Disks

- Capacity is improving
- Seek Time has slowly improved
    - disk size
- Rotation Speed has improved
    - disk material, noise
- Controller and Bus Speed have improved

## Optical Disks

Optical disks (such as CDs and DVDs) are similar to magnetic disks.
- shoot laser instead of head assembly

Since they are portable, they need to be standardized, which slows improvement.

## Magnetic Tape

Magnetic tape is used for secondary (backup) storage.

They have a large capacity, but must be read sequentially.

Dying out, cheaper to use disks because tapes have low production volume.

<img src="./png/Lesson16Notes-image-2.png" alt="alt text" width="600" />

## Using RAM for Storage

DRAM is benefitting from Moore's Law.

Disk 100x cheaper/gb than RAM, but DRAM has about 100000x better latency

SSD = Solid State Disk

SSD can be a DRAM and Battery, it is fast, but expensive.
- not good for archiving

Flash Memory uses transistors (benefits from Moore's law) and is low power.
- slower than DRAM, smaller capacity, keeps data without power

## Hybrid Magnetic Flash

A combination of magnetic disk and flash drive. The flash drive is used as a cache for the disk.
- both can also keep data without power, unlike if you use magnetic disk with DRAM

- disk
    - game: 20 sec to read 2 GB at 100 mb/s, 10 sec to write 10 mb at 1 mb/s
    - movie: 10 sec to read 1 gb at 100 mb/s
- flash
    - game: 2 sec to read 2 gb at 1 gb/s, 0.01 sec to write 10 mb at 1 gb/s
    - movie: 1 sec to read 1 gb at 1 gb/s
- disk + flash:
    - the first time we read/write for game/movie it's done with disk access (40 s) and 3.01 s copying data to flash
    - remaining 3 times done with flash access

<img src="./png/Lesson16Notes-image-3.png" alt="alt text" width="600" />

## Connecting IO Devices

IO devices are connected to the system with a bus.

The buses must be standardized to connect to a number of IO devices, so improvement to the bus are slow.
- want to connect diff manufacturers' hw

- mezzanine bus (pci express)
    - fast, short
    - directly connect fact devices (graphics)
    - sata, scsi controller -> sata bus to connect with the same standard
        - slower, less change in standards
    - usb hub -> usb bus to connect with the same standard

<img src="./png/Lesson16Notes-image-4.png" alt="alt text" width="600" />
