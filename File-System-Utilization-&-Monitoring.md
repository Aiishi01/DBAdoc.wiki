### Overview

File system utilization refers to monitoring how storage space is being used on a server. It helps system administrators track disk consumption and ensure that enough space is available for applications, databases, and system operations.

Proper monitoring prevents storage-related failures that could interrupt services or database activity.

***
## Understanding Disk Usage

A file system stores data on disk partitions. Monitoring disk usage allows us to determine:

* Total storage capacity
* Space currently being used
* Remaining available space

In Linux systems, the disk usage of all mounted file systems can be checked using the following command:
```
df -h
```
The -h option displays the output in a human-readable format such as KB, MB, or GB.

***
## Risks of a Full File System

**If disk storage reaches 100% capacity, the system may encounter several operational problems.**

Common issues include:

* The database may fail to create new datafiles or redo logs.
* Archive logging may stop, resulting in the error ORA-00257.
* Backup jobs may not complete successfully.
* Applications running on the server may freeze or become slow.
* The database itself may become unresponsive.

Because of these risks, disk space monitoring is an essential part of system and database administration.

***
## Methods to Resolve Disk Space Issues

When disk space becomes critically low, two main approaches can be used.

`1. Expanding Disk Capacity`

The storage capacity of the server can be increased by requesting additional space from the storage or infrastructure team.
This process usually requires approvals and planning, so it may take some time to implement.

`2. Removing Unnecessary Files`

A quicker solution is to remove files that are no longer required. This helps free up space immediately.

Examples of removable files include:

* Obsolete backup files
* Old trace or diagnostic files
* Audit logs
* Unused system logs
* Installation packages that were already extracted

***
## Example Scenario: `Removing Installation ZIP Files`

After completing software installation on the server, the installation ZIP files remained in the system. These files were no longer needed because the software had already been extracted and installed successfully.

To reclaim disk space, these ZIP files were removed after confirming that the installation process had completed correctly.

***
## Step-by-Step Cleanup Process

`Step 1: Verify Current Disk Space`

Before performing any cleanup, check the available disk space.
```
df -h
```

<img width="687" height="291" alt="image" src="https://github.com/user-attachments/assets/7b36dde4-d6f4-49d6-bf49-4de703e79752" />


`Step 2: Locate the Installation ZIP Files`

Search the system to find the location of installation ZIP files.
```
find /u01 -name LINUX*
```
This command searches within the /u01 directory for files beginning with the name LINUX.

`Step 3: Check File Sizes`

Before deleting any file, verify how much disk space it occupies.
```
cd /u01/app/oracle/product/19.0.0/dbhome_1/
du -sh LINUX*.zip
```
```
cd /u01/app/grid/product/19.0.0/grid_home/
du -sh LINUX*.zip
```
The du -sh command shows the total size of the ZIP files in human-readable format.

`Step 4: Delete the Unnecessary Files`

After confirming that the files are no longer required, remove them using the following command:
```
rm -f LINUX*.zip
```
This command forcefully deletes the ZIP files.

Step 5: Confirm Disk Space Recovery

Finally, check the disk usage again to verify that space has been reclaimed.
```
df -h
```
