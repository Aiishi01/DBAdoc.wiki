## What Is Rebalancing?

**Rebalancing is the way ASM automatically spreads data evenly across all available disks.**

> Think of it as ASM keeping storage “fair and balanced” without manual effort.

`Example`

**Assume we have:**

* Disk1 with 15 GB capacity
* Disk1 is almost full (around 90%)

**Now we add:**

* Disk2 with 15 GB capacity

**ASM immediately starts redistributing data:**

* Disk1 drops to about 45% usage
* Disk2 also reaches about 45% usage

> This automatic redistribution process is known as rebalancing.


**Important difference:**

* In traditional tablespaces, adding a new datafile does not move existing data.
* ASM, however, redistributes old and new data automatically.

***

### Best Practice for Removing Disks

Never remove a heavily used disk directly.

`Recommended steps:`

* Add a new disk to the disk group
* Allow ASM to complete rebalancing
* Remove the old disk

> Following this order ensures data remains safe and available.

***

### ASM Redundancy Levels

ASM protects data using different redundancy options.

`External Redundancy`

* No mirroring done by ASM
* Only one copy of data exists
* Depends on storage hardware for protection
* Least safe option

`Normal Redundancy`

* Two copies of data are maintained
* One primary and one mirror
* Commonly used and reliable

`High Redundancy`

* Three copies of data
* Maximum protection
* Requires more storage space

`Flex Redundancy`

* Available in newer ASM versions
* ASM decides mirroring based on file importance
* Critical files get higher protection

### How ASM Distributes Data

**Suppose we have:**

* Disk1 → 15 GB
* Disk2 → 15 GB
* Disk3 → 15 GB

> ASM spreads data evenly across all disks using striping.

`If Disk1 fails:`

* With Normal redundancy, data is still available from Disk2
* With High redundancy, two additional copies remain available

> The database continues running without interruption.

***

### Adding a Disk to ASM

`Step 1:` Verify Disk Availability
```
lsblk
```

`Step 2:` Create ASM Disk
```
oracleasm createdisk DATA2 /dev/vdb1
```

`Step 3:` Add Disk to Disk Group
```
ALTER DISKGROUP DATA ADD DISK 'ORCL:DATA2';
```

> ASM automatically begins rebalancing in the background.

***

### Dropping a Disk

`Normal disk removal:`
```
ALTER DISKGROUP DATA DROP DISK DATA1;
```

Force disk removal (used only when disk is unavailable):
```
ALTER DISKGROUP DATA DROP DISK DATA1 FORCE;
```

***

### Mounting and Dismounting Disk Groups

`Mount a disk group:`
```
ALTER DISKGROUP DATA MOUNT;
```

`Dismount a disk group:`
```
ALTER DISKGROUP DATA DISMOUNT;
```

Mount all disk groups:
```
ALTER DISKGROUP ALL MOUNT;
```

***

### Shutdown Best Practices

**For Standalone Servers (Oracle Restart)**

`Stop the ASM instance:`
```
shutdown immediate;
```

`Stop Oracle High Availability Services:`
```
crsctl stop has
```

`Disable automatic startup if required:`
```
crsctl disable has
```

***
