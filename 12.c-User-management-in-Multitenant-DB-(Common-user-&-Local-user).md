**In a multitenant database, Oracle separates users based on where they exist and operate.**
**Some users work across the entire database, while others are limited to a single PDB.**

Because of this, Oracle defines two types of users:

* Common Users
* Local Users

## Common User

### What is a Common User?

**A common user is a database user that exists in the CDB and all PDBs.**

Once created, the user is automatically visible everywhere inside the multitenant database.

> Think of a common user as a global user.

***

### Key Characteristics of Common Users

* Created only in CDB$ROOT
* Automatically available in all PDBs
* Also appears in future PDBs
* Username must begin with C##
* Usually created for administration purposes
* Not recommended to store application objects
* Privileges may differ between CDB and PDBs

## Creating a Common User

Make sure you are in the root container:
```
show con_name;
```
Create the user:
```
CREATE USER C##xyz IDENTIFIED BY password;
```

***

## Granting Privileges to a Common User

To allow login across all containers:
```
GRANT CREATE SESSION TO C##xyz CONTAINER = ALL;
```

This ensures the user can connect to:

* CDB$ROOT
* All PDBs

***

**Checking Whether a User Is Common**
```
SELECT username, common FROM dba_users;
```

Result meaning:

* COMMON = YES → Common user
* COMMON = NO → Local user

***

## Local User

### What is a Local User?

**A local user is a database user that belongs to only one PDB.**

It cannot be seen or used outside that PDB.

> Local users are typically used for applications and developers.

***

### Key Characteristics of Local Users

* Created inside a PDB
* Exists only in that PDB
* Not visible in other PDBs
* Not visible in CDB$ROOT
* Does not require `C##` prefix
* Can access common-user objects if permissions are granted

***

## Creating a Local User

`Step 1:` Switch to the Required PDB
```
ALTER SESSION SET CONTAINER = pdb1;
```
`Step 2:` Ensure PDB Is Open
```
ALTER PLUGGABLE DATABASE PROD_PDB OPEN;
```
`Step 3:` Create the User
```
CREATE USER app_user IDENTIFIED BY password;
```
`Step 4:` Grant Login Privilege
```
GRANT CREATE SESSION TO app_user;
```
`Verifying Local User`
```
SELECT username, common FROM dba_users;
```

> If COMMON = NO, the user is a local user.

***
