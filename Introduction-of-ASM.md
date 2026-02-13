## Introduction to ASM

### Definition

Oracle ASM (Automatic Storage Management) is a storage management system used by Oracle databases.

`It works as both:`

* A volume manager
* A file system

`ASM supports:`

* Single-instance Oracle databases
* Oracle RAC (clustered databases)

### What ASM Provides

* Automatic striping
* Automatic mirroring
* Automatic rebalancing
* Simple and efficient disk management

### Why ASM Is Required

`Before ASM`

* DBA managed disks manually
* Operating System file system was used
* No automatic load balancing
* RAID setup was complex
* High risk of errors

`With ASM`

* Automatic striping for performance
* Automatic mirroring for safety
* Easy disk add and remove
* Better performance
* Less DBA effort

## ASM Architecture

`Main Components`

* ASM Instance
* Disk Groups
* Database Instance

### ASM Instance

* A separate instance (not a database)
* Manages storage only
* Does NOT store user data

`Contains`

* Small SGA
* Background processes:
   * RBAL
   * ARBn
   * GMON
   * MARK
   * ASMB

`Disk Groups`

* Logical group of physical disks
* Database files are stored inside disk groups

> Examples

* DATA → Datafiles
* FRA → Flash Recovery Area
* OCR/VOTE → Cluster files (RAC)

## Main Functions of ASM

**1. Disk Group Management**

* Creates and manages disk groups
* Groups multiple disks logically

> Example:
```
CREATE DISKGROUP DATA NORMAL REDUNDANCY;
```

**2. Automatic Striping**

* Data is spread across multiple disks
* Improves performance
* Reduces I/O bottlenecks

**3. Automatic Mirroring**

* Keeps extra copies of data
* Protects against disk failure

`Redundancy Types`

* External → No mirroring
* Normal → 2 copies
* High → 3 copies

**4. Automatic Rebalancing**

* ASM redistributes data automatically when:
   * Disk is added
   * Disk is dropped
   * Disk fails

>  Happens online, no downtime

## How ASM Makes DBA Work Easier

**No Manual File System Work**

`DBA does NOT need to:`

Create mount points
Manage file paths
Configure RAID manually

**No Need to Know File Location**

`Without ASM:`
```
/u01/oradata/prod/system01.dbf
```

`With ASM:`
```
+DATA/PROD/DATAFILE/system.256.xxxxxx
```

>  ASM manages location automatically

`Easy Disk Add / Remove`
```
ALTER DISKGROUP DATA ADD DISK;
```
* Online
* Automatic rebalance
* No downtime

`Reduced Human Errors`

* No manual striping
* No manual mirroring
* No wrong disk usage

`Perfect for RAC`

* Shared storage is mandatory
* ASM provides centralized storage
* Multiple instances access data safely

### Core ASM Background Processes

`RBAL (Rebalance Master)`

* Controls rebalance operations
* Starts ARBn processes
* Manages disk add/drop

`ARBn (Rebalance Workers)`

* Moves data between disks
* Runs during rebalance
   * Examples: ARB0, ARB1, ARB2

`GMON (Group Monitor)`

* Monitors disk groups
* Detects disk failures
* Triggers rebalance
* Maintains disk group health

`MARK`

* Marks allocation units as stale
* Used during disk failure recovery

`ASMB`

* Connects Database instance with ASM instance
* Handles communication

## ASM Striping

Striping means spreading data across disks.

`ASM uses:`

* Coarse striping (1 MB) → Datafiles
* Fine striping (128 KB) → Redo logs

> Better performance and balanced I/O

## ASM Allocation Units (AU)

* Smallest storage unit in ASM
* Default size = 1 MB
* All files are divided into AUs