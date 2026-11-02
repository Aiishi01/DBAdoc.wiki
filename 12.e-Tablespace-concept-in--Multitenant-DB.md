In Oracle Multitenant Architecture (introduced in Oracle 12c), a single Oracle instance can host multiple databases.

**This architecture consists of:**

* CDB$ROOT – Root container
* PDB$SEED – Template database for new PDBs
* User-created PDBs – Actual working databases

Each container has its own set of tablespaces, which ensures logical separation of metadata and user data, even though resources are shared.

***

### What Is a Tablespace?

A tablespace is a logical storage unit used to organize database objects such as:

* Tables
* Indexes
* Segments
* LOBs

Physically, tablespaces are made up of datafiles, but users interact only with the logical tablespace.

***

### Tablespaces and Containers

- In a multitenant database, tablespaces are container-specific.
- This means a tablespace belongs to the container in which it is created.

***

### Tablespaces in Root Container (CDB$ROOT)

The root container stores system-level tablespaces that support the entire database.

Common tablespaces in CDB$ROOT:

* SYSTEM
* SYSAUX
* UNDO
* TEMP

`These tablespaces store:`

* Oracle data dictionary
* CDB metadata
* Internal components

>  Application data should not be stored in root tablespaces.

***

**Useful Commands**

`Check current container:`
```
show con_name;
```
`Switch to root:`
```
alter session set container = CDB$ROOT;
```
`View root tablespaces:`
```
select tablespace_name from dba_tablespaces;
```
`View tablespaces across all containers:`
```
select con_id, tablespace_name from cdb_tablespaces;
```

***

### Tablespaces in Pluggable Databases (PDBs)

Each PDB works like an independent database and maintains its own tablespaces:

* SYSTEM
* SYSAUX
* TEMP
* UNDO (if local undo enabled)
* User-defined tablespaces

Tablespaces created in one PDB:

* Are not visible in other PDBs
* Do not affect other PDBs

`Switch to a PDB`
```
alter session set container = pdb1;
```

`View tablespaces inside a PDB:`
```
select tablespace_name from dba_tablespaces;
```

***

### Creating Tablespaces in Multitenant DB

Important Rule

A tablespace always belongs to the container where it is created.

`Create Tablespace in Root`
```
alter session set container = CDB$ROOT;

create tablespace cdb_ts datafile '+DATA' size 500m;
```

> This tablespace exists only in CDB$ROOT.

`Create Tablespace in a PDB`
```
alter session set container = pdb1;

create tablespace app_ts datafile '+DATA' size 1g autoextend on;
```

> This tablespace belongs only to that PDB.

***

### SYSTEM and SYSAUX Tablespaces

Every container (root and each PDB) has its own SYSTEM and SYSAUX tablespaces.

`They store:`

* Data dictionary
* Internal metadata
* Performance and management components

Check SYSTEM files:
```
select name from v$datafile where name like '%SYSTEM%';
```
Check SYSAUX files:
```
select name from v$datafile where name like '%SYSAUX%';
```

***

### UNDO Tablespace in Multitenant

Oracle supports two undo models:

**1. Shared UNDO (Older Model)**

* One UNDO tablespace at CDB level
* Shared by all PDBs

`Check undo tablespace:`
```
show parameter undo_tablespace;
```
**2. Local UNDO (Recommended)**

Each PDB has its own UNDO tablespace

* Better isolation and recovery
* Preferred in modern environments

`Verify undo mode:`
```
show parameter local_undo_enabled;
```

`Create UNDO in a PDB:`
```
create undo tablespace pdb1_undo datafile '+DATA';
```

***

### TEMP Tablespace in Multitenant

Each container can have a separate TEMP tablespace.

`Check default TEMP tablespace:`
```
select property_value from database_properties where property_name = 'DEFAULT_TEMP_TABLESPACE';
```
`Create TEMP tablespace in PDB:`
```
create temporary tablespace temp_pdb1 tempfile '+DATA' size 500m;
```
`Set default TEMP:`
```
alter database default temporary tablespace temp_pdb1;
```

***

### Default Permanent Tablespace in PDB

`Check default tablespace:`
```
select property_value from database_properties where property_name = 'DEFAULT_PERMANENT_TABLESPACE';
```

`Set default tablespace for a user:`
```
alter user app_user default tablespace app_ts;
```

***

### Monitoring Tablespace Usage

`Check tablespace usage in PDB:`
```
select tablespace_name, used_space, tablespace_size from dba_tablespace_usage_metrics;
```

Check free space:
```
select tablespace_name, sum(bytes)/1024/1024 free_mb from dba_free_space group by tablespace_name;
```
`Check tablespaces across all containers:`
```
select con_id, tablespace_name from cdb_tablespaces;
```

***

### Dropping Tablespace in a PDB
```
drop tablespace app_ts including contents and datafiles;
```

`This action:`

* Removes the tablespace only from that PDB
* Does not impact other PDBs or root

***
