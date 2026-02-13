## Disk Redundancy 

`Disk redundancy means:`

>  How many copies of data ASM keeps so your database doesn’t stop if a disk fails.


### Why Disk Redundancy Is Needed

* Hard disks can fail anytime
* If data exists on only one disk:
   * Data loss
   * Database goes down

ASM avoids this problem by:

* Keeping extra copies of data (mirroring)
* Automatically using the healthy disk


## Types of ASM Disk Redundancy

`1. External Redundancy`

* ASM does not create any mirror copies
* Data is stored as single copy only
* Protection is handled by storage layer like:
   * SAN
   * RAID
* ASM trusts the hardware for safety

Command:
```
CREATE DISKGROUP DATA EXTERNAL REDUNDANCY;
```

`2. Normal Redundancy (Most Commonly Used)`

**ASM keeps two copies of data:**
* One original
* One mirror

**Data and mirror are stored on different disks**

Command:
```
CREATE DISKGROUP DATA NORMAL REDUNDANCY;
```

`What happens if a disk fails:`

* Database continues running
* ASM reads data from mirror copy
* No manual intervention required

`Storage usage:`

* Only 50% of total disk space is usable
* Example:
   * 10 TB raw disk → 5 TB usable

`Why DBAs prefer it:`

* Good balance of safety and storage
* Works well for most production databases
* Reliable and simple

`3. High Redundancy`

* ASM keeps three copies of data
* Maximum protection provided by ASM

Command:
```
CREATE DISKGROUP DATA HIGH REDUNDANCY;
```

`Fault tolerance:`

* Database can survive two disk failures

`Storage usage:`

* Only 33% of disk space is usable
* Example:
   * 9 TB raw disk → 3 TB usable

`Where it is used:`

* Banking systems
* Critical production databases
* 24×7 applications

