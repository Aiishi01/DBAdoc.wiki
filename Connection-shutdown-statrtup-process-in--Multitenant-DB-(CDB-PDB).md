## Startup & Shutdown in Multitenant Database (CDB / PDB)

### The Multitenant Setup

In Oracle 12c and above, databases follow the multitenant architecture, which consists of:

* CDB (Container Database) – the main database
* PDB (Pluggable Database) – individual databases inside the CDB

> Because of this structure, startup and shutdown behavior changes compared to older (non-multitenant) databases.

***

Traditional Startup and Shutdown (Pre-12c Concept)

Before multitenant architecture, there was only one database, so startup and shutdown commands affected the entire database.

`Shutdown Commands`

* SHUTDOWN NORMAL
* SHUTDOWN IMMEDIATE
* SHUTDOWN ABORT

`Startup Commands`

* STARTUP
* STARTUP NOMOUNT
* STARTUP MOUNT

> In multitenant databases, these commands behave differently depending on where they are executed.

***

### What Happens When You Shutdown at CDB Level?

When you run a shutdown command at the CDB level, the impact is global.

`Example Flow`

Check instance name:
```
select instance_name from v$instance;
```
Check current container:
```
show con_name;
```
Shutdown from CDB:
```
shutdown immediate;
```

**Result**

* CDB shuts down
* All PDBs under that CDB are also shut down
* No PDB remains open

>  This is why DBAs are careful while running shutdown commands in CDB$ROOT.

***

`Switching Between Containers`

To manage a specific PDB, you must switch from root to that PDB.
```
alter session set container=PDB;
```
> After switching, commands affect only that PDB.

`How to Check PDB Status`

Before shutting down or starting a PDB, DBAs usually check its state.
```
select name, open_mode from v$pdbs;
```

This shows whether each PDB is:

* OPEN
* MOUNTED
* CLOSED

***

## How to Shutdown a Single PDB

`Method 1:` Shutdown from Inside the PDB

Switch to the required PDB:
```
alter session set container=PROD_PDB;
```

Verify:
```
show pdbs;
```
Shutdown the PDB:
```
shutdown immediate;
```
Check status again:
```
select name, open_mode from v$pdbs;
```
Only that PDB is closed. Other PDBs remain unaffected.

***

`Method 2:` Shutdown Using ALTER PLUGGABLE DATABASE

This method is commonly used from CDB$ROOT.
```
alter pluggable database PROD_PDB close;
```
To force immediate closure:
```
alter pluggable database PROD_PDB close immediate;
```
This closes only the specified PDB.

***

### How to Start (Open) a Single PDB

`Check Current Status`
```
select con_id, name, open_mode from v$pdbs;
```
Open a PDB Normally
```
alter pluggable database ORCL_PDB open;
```
Confirm:
```
select con_id, name, open_mode from v$pdbs;
```

***

**Special Modes to Open a PDB**

Open PDB in Restricted Mode

Used during maintenance so only privileged users can connect.
```
alter pluggable database ORCL_PDB open restricted;
```
Check:
```
select name, open_mode, restricted from v$pdbs;
```

***

**Open PDB Using FORCE Option**

Used when the PDB does not open normally.
```
alter pluggable database PROD_PDB open force;
```

> This forces the PDB to open, even if sessions exist.

***

**Open PDB in Upgrade Mode**

Used during database upgrade or patching.
```
alter pluggable database PROD_PDB open upgrade;
```

***
