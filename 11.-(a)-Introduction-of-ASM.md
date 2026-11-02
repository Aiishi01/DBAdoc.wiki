# ASM Basics

## Understanding Oracle ASM

**Oracle ASM (Automatic Storage Management) is Oracle’s recommended method for handling database storage.**

`Earlier,` Oracle database files were placed on `regular operating system file systems`'

**for example:**
```
/u01/app/oracle/oradata/PROD
```

Storage usage was usually checked with commands such as `df -h`.

When the `/u01` file system ran out of space, several problems occurred:

* Database activity could stop
* Archive logs could no longer be written
* Backup jobs failed
* In some cases, the database became unresponsive

To resolve these issues, DBAs had to either:

* Increase the size of the filesystem
* Or manually remove outdated or unnecessary files

This method depended heavily on manual monitoring and intervention and is referred to as **traditional storage management**.


***


## Purpose of ASM

ASM eliminates the need to store Oracle database files on operating system file systems.

Instead of directory paths like:
```
/u01/app/oracle/oradata
```

ASM stores database files inside Disk Groups, such as:
```
+DATA
+FRA
```

`Key characteristics of ASM:`

* Storage is fully controlled by Oracle
* Officially supported and recommended
* Designed for high performance
* Ideal for shared storage setups such as RAC

`ASM automatically handles:`

* Even distribution of data across disks
* I/O load balancing
* Data mirroring when configured
* Online data redistribution when disks are added or removed

***

## What Is an Instance?

An Oracle instance is made up of:

* System Global Area (SGA)
* Oracle background processes

**Single-Instance Database**

* One instance
* One database
* One set of control files
* One set of redo logs

**RAC Setup**

* Multiple instances
* A single shared database
* Common storage
* Shared datafiles
* Separate redo threads per instance

**Typical RAC instance names:**

* SID1
* SID2
* SID3

All instances access the same ASM-managed storage.

***

### ASM Instance Explained

ASM itself runs **as a standalone instance**, separate from the database instance.

`The ASM instance has:`

* A unique SID: `+ASM`
* Its own SGA
* ASM-specific background processes
* A separate SPFILE
* An independent alert log

**To confirm ASM is running:**
```
ps -ef | grep pmon
```

`Expected output includes:`
```
asm_pmon_+ASM
```

`To log in to ASM:`
```
su - grid
. oraenv
+ASM
sqlplus / as sysasm
```

`Check ASM configuration:`
```
show parameter spfile;
```

`Example ASM alert log location:`
```
/u01/app/grid/diag/asm/+asm/+ASM/trace/alert_+ASM.log
```

The ASM instance and database instance operate independently of each other.

***

## What Is a Disk in ASM?

A disk refers to any physical or logical storage device presented to ASM.

On Oracle Linux systems, disks are commonly named:

* vda
* vdb
* vdc

`To view disks:`
```
lsblk
```

`To partition a disk:`
```
fdisk /dev/vdb
```

***

## Disk Groups in ASM

**A Disk Group is a logical container made up of one or more disks.**

`Common examples include:`
```
 +DATA
 +FRA
```

`Simple comparison:`

* Disk Group → Tablespace
* Disk → Datafile

`Disk Groups may contain:`

* Datafiles
* Control files
* Redo logs
* Temporary files
* SPFILE
* Backup data

***

### Monitoring Disk Group Usage

Run the following query `as the grid user`:
```
SELECT name, state, type,
       ROUND(total_mb/1024,2) AS size_gb,
       ROUND(free_mb/1024,2) AS free_gb,
       ROUND((total_mb-free_mb)/total_mb*100,2) AS used_percent
FROM v$asm_diskgroup;
```

`This provides information about:`

* Total disk group capacity
* Free space
* Percentage of space used

### Monitoring the Fast Recovery Area (FRA)

`To check FRA utilization:`
```
SELECT name,
       space_limit/1024/1024/1024 AS total_gb,
       space_used/1024/1024/1024 AS used_gb,
       space_reclaimable/1024/1024/1024 AS reclaimable_gb
FROM v$recovery_file_dest;
```

`If the FRA becomes full:`

* Archive log generation stops
* The database may stall
* Backup operations fail

Old archive logs can be removed using RMAN:
```
rman target /
DELETE ARCHIVELOG UNTIL TIME 'SYSDATE-1';
```

***

### ASM Power Limit

The ASM power limit defines how aggressively ASM rebalances data during disk changes.

* Higher values result in faster rebalancing
* Increased power also means higher CPU consumption

Recommended practice:

* Keep the power limit less than or equal to the number of CPU cores
* ASM disk operations are performed online and do not require database downtime.

***
