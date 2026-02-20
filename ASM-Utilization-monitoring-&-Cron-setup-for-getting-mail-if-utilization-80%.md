## Why We Monitor ASM Space

**ASM diskgroups hold critical database files. If they start filling up silently, the database can slow down or even stop.**
**That’s why DBAs continuously track ASM space usage and configure alerts when usage crosses a safe limit, usually 80%.**

> This gives enough time to add disks or clean up space before users are impacted.

***

### Finding ASM Diskgroups

`Basic Diskgroup List`
```
select group_number, name from v$asm_diskgroup;
```
> This gives a quick view of how many diskgroups exist and their names.

***

### Diskgroup Health and Redundancy
```
select group_number, name, state, type from v$asm_diskgroup;
```

* From this output, we understand:
   * Whether the diskgroup is mounted or not
   * The redundancy level (EXTERNAL, NORMAL, HIGH)
   * Overall ASM layout

***

### Checking ASM Diskgroup Size and Usage
```
SELECT
  name,
  state,
  type,
  round(total_mb/1024,2) as total_gb,
  round(free_mb/1024,2) as free_gb,
  round((total_mb-free_mb)/total_mb*100,2) as used_pct
FROM v$asm_diskgroup;
```

* This query is commonly used in production to:
   * Identify space pressure
   * Decide when to extend ASM storage
   * Validate alerts from monitoring tools

***

### Diskgroup Status from OS Side
```
crsctl status resource -t
```

* This command is useful in RAC environments to:
   * Confirm ASM and diskgroup resources are online
   * Check cluster-level health
   * Troubleshoot ASM startup issues

***

### Verifying Which Diskgroup Stores What

`Datafiles Location`
```
select distinct regexp_substr(name,'+.*\/') from v$datafile;
```

`Redo Logs Location`
```
select distinct regexp_substr(member,'+.*\/') from v$logfile;
```
`Tempfiles Location`
```
select distinct regexp_substr(name,'+.*\/') from v$tempfile;
```

* These queries help confirm:
   * Which ASM diskgroup is used for DATA, REDO, TEMP
   * Whether files are placed as per design standards

***

### ASM Compatibility Check
```
select
  name as dg_name,
  compatibility as asm_compat,
  database_compatibility as db_compat
from v$asm_diskgroup;
```

* This is usually verified:
   * Before database upgrades
   * Before ASM upgrades
   * Prior to enabling new ASM features

***

### Updating ASM Compatibility (Example)
```
select
'alter diskgroup '||name||
' set attribute ''compatible.asm''=''18.0.0.0.0'';'
from v$asm_diskgroup
where compatibility not like '18.%'
and compatibility not like '19.%';
```

>  Once ASM compatibility is increased, it cannot be rolled back, so DBAs confirm version support before execution.

***

### ASM Space Alert Using Cron (80%)

**What We Want to Achieve**

* Automatically check ASM diskgroup usage
* Trigger an email when usage reaches 80%
* Avoid manual daily checks

**How It Works**

* A shell script queries ASM views
* Calculates space usage
* Sends an email if threshold is breached
* Cron runs the script at fixed intervals

***

### Scheduling the Check with Cron

`Edit crontab:`
```
crontab -e
```

`Run the script every hour:`
```
0 * * * * /path/asm_space_monitor.sh
```
> This ensures ASM space is monitored 24/7 without DBA intervention.

***
