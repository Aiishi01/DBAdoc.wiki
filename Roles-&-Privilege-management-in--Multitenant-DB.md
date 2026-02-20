## What is a Privilege?

**A privilege is a permission given to a user or a role that allows them to perform a specific action in the database.**

`Example actions:`

* Connecting to the database
* Creating objects
* Modifying database structures

***

## Types of Privileges

1. `System Privileges`

> System privileges allow users to perform database-level operations.

Examples:

* CREATE SESSION
* CREATE TABLE
* CREATE USER

2. `Object Privileges`

> Object privileges control access to specific database objects.

Examples:

* SELECT, INSERT, UPDATE on tables
* CREATE VIEW
* CREATE INDEX
* CREATE SYNONYM

***

## Privilege Management in Multitenant Architecture

In Oracle Multitenant (CDB + PDBs), privilege behavior depends on where the grant is applied.

`Oracle classifies grants into two categories:`

1. Common Grants
2. Local Grants

***

**Common Grants (CDB-Level Privileges)**

### What is a Common Grant?

A common grant is a privilege given to a common user from the root container (CDB$ROOT) that automatically applies to:

* CDB$ROOT
* All existing PDBs
* Any PDB created in the future

> This means one grant works everywhere.

***

**How Common Grants Are Given**

Common grants are issued using:
```
CONTAINER = ALL
```

> This ensures the privilege is available across the entire multitenant database.

***

### Prerequisites Before Creating a Common Grant

Before granting a common privilege, ensure:

* You are connected to CDB$ROOT
* The user is a common user (usually starts with C##)
* You have SYSDBA or equivalent privilege

`Step 1:` Connect to Root Container
```
SHOW CON_NAME;
```
Output should be:
```
CDB$ROOT
```
If not, switch to root:
```
ALTER SESSION SET CONTAINER = CDB$ROOT;
```

`Step 2:` Grant CREATE SESSION as Common Grant
```
GRANT CREATE SESSION TO C##xyz CONTAINER = ALL;
```

* This allows the user to log in to:
   * Root container
   * All PDBs
   * Future PDBs

`Step 3:` Verify the Common Grant
```
SELECT
  grantee,
  privilege,
  common
FROM cdb_sys_privs
WHERE grantee = 'C##xyz';
```

> If COMMON = YES, the grant is a common grant.

REVOKE CREATE SESSION
```
REVOKE CREATE SESSION FROM C##xyz CONTAINER = ALL;
```
> this removes the privilege from all containers.

***

### What is a Local Grant?

A local grant is a privilege given inside one specific PDB.

> The privilege works only in that PDB and has no effect on other PDBs, even if the user is a common user.

Local grants are mostly used for:

* Application users
* Team-specific access
* Security isolation between PDBs

***

### Prerequisites for Local Grant

Before creating a local grant, make sure:

* You are connected to the target PDB
* You have required admin privileges
* The user exists in that PDB (local or common user)

`Step 1:` Connect to the Required PDB

Check current container:
```
SHOW CON_NAME;
```
 If needed, switch to the PDB:
```
ALTER SESSION SET CONTAINER = pdb1;
```

`Step 2:` Grant Privilege Locally

```
GRANT CREATE SESSION TO app_user;
```

This allows the user to:

* Log in to only this PDB
* Not access other PDBs

`Step 3:` Verify Local Grant
```
SELECT
  grantee,
  privilege,
  common
FROM dba_sys_privs
WHERE grantee = 'app_user';
```

> If COMMON = NO, the privilege is a local grant.

`Revoking a Local Grant`
```
REVOKE CREATE SESSION FROM app_user;
```
This revokes the privilege only in the current PDB.

***
