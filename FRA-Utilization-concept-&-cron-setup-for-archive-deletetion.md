## FRA (Fast Recovery Area) – Utilization Concept

### What is FRA?

FRA (Fast Recovery Area) is a special storage location used by Oracle to store recovery-related files.

`It helps in:`

* Backup
* Recovery
* Flashback operations

### What Files Are Stored in FRA?

`FRA can contain:`

* Archived redo logs
* Flashback logs
* RMAN backups
* Control file autobackups
* Online redo log multiplexed copies

### FRA Location

`FRA can be:`

**On file system**
**On A**SM disk group (recommended)

> Example
```
+FRA
```

### FRA Size Configuration

`Two important parameters control FRA:`
```
show parameter DB_RECOVERY_FILE_DEST;
show parameter DB_RECOVERY_FILE_DEST_SIZE;
```
<img width="722" height="222" alt="image" src="https://github.com/user-attachments/assets/35207b86-174d-4c5b-a0f5-df14488ec31f" />

### What Is FRA Utilization?

`FRA Utilization means:`

>  How much of the allocated FRA space is currently being used by recovery files.

`Example`

* FRA Size = 100 GB
* Used Space = 65 GB

>  FRA Utilization = 65%

### How to Set FRA Size and Location

`Set FRA Size`
```
ALTER SYSTEM SET db_recovery_file_dest_size = 100G;
```

`Set FRA Location`
```
ALTER SYSTEM SET db_recovery_file_dest = '/u01/app/oracle/FRA';
```

### How to Check FRA Utilization (DBA Approach)

`Step 1:` Check the Alert Log 

> As a DBA, the first place to check is the alert log.

`Why?`

* To identify which process failed
* To confirm whether FRA space is exhausted

`Typical messages you may see:`

* Archive process stopped
* Recovery file destination full
* Space-related ORA errors

>  This confirms the issue is FRA-related, not application-related.

`Step 2:` Check FRA Usage 

Now check how much FRA space is used and what is consuming it.

`FRA Overall Usage`
```
SELECT name,
       space_limit/1024/1024/1024 AS total_gb,
       space_used/1024/1024/1024 AS used_gb,
       space_reclaimable/1024/1024/1024 AS reclaimable_gb,
       number_of_files
FROM v$recovery_file_dest;
```

* This shows:
   * Total FRA size
   * Used space
   * Reclaimable space
   * Number of files in FRA

`FRA Usage by File Type`
```
SELECT file_type,
       percent_space_used,
       percent_space_reclaimable,
       number_of_files
FROM v$flash_recovery_area_usage;
```

`This tells you:`

Which file type uses the most space
How much space can be reclaimed
Number of files per type

`Step 3:` Free FRA Space Using RMAN 

If archive logs are consuming space, clean them safely using RMAN.
```
rman target /
DELETE ARCHIVELOG UNTIL TIME 'SYSDATE - 7';
```

`What this does:`

* Deletes archive logs older than 7 days
* Ensures recovery safety
* Frees FRA space properly

>  Never delete FRA files from OS level.

`Step 4:` Re-check FRA Usage 

**After cleanup, run the same queries again:**

* `v$recovery_file_dest`
* `v$flash_recovery_area_usage`

**Confirm:**

* Used space reduced
* Reclaimable space increased
* FRA utilization is back to safe level

**Other Possible DBA Actions**

`If cleanup is not enough, DBA may:`

Increase FRA Size
```
ALTER SYSTEM SET db_recovery_file_dest_size = 150G;
```

**Add Disk to ASM Disk Group**

* Coordinate with storage team
* Add new disk to +FRA
* ASM automatically rebalances space
