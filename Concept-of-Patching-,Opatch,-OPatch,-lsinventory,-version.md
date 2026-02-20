# Introduction to Patching

## What is Patching?

**Patching is the process of updating software to fix problems.**

These problems are commonly known as `bugs` and can include:
* Software errors (bugs)
* Security vulnerabilities
* Performance issues
* Stability problems

> In Oracle Database environments, patching ensures the database stays secure, stable, and up-to-date.

***

**Real-Time Example**

_* When a mobile phone has an issue, the company releases an update to fix it._
_* Users download and install that update, and the problem gets resolved._
_* That update is called a patch._

> Oracle works the same way. When Oracle identifies bugs or security issues in the database, it releases patches to fix them.

***

**Oracle Patch Release Cycle**

Oracle releases patches quarterly, usually in this order:

`January → April → July → October`

> These quarterly patches are called Release Updates (RU).

***

## Types of Oracle Patches

1. `Release Update (RU)`- Quarterly patch that includes security fixes and functional improvements.
2. `Release Update Revision (RUR)`- A smaller update released on top of an RU with limited fixes.
3. `One-off Patch`- A patch created to fix a specific bug only.
4. `OJVM Patch`- Patch related to Oracle Java Virtual Machine.
5. `Grid Infrastructure Patch`- Patch for Oracle Grid Infrastructure.
6. `Bundle Patch (BP)`- A collection of patches, mostly used in older versions like Oracle 11g.

***

## OPatch Utility

**What is OPatch?**

> OPatch is a `command-line utility` provided by Oracle to apply and manage patches.

`Location of OPatch`
```
$ORACLE_HOME/OPatch
```

**Purpose of OPatch**

* OPatch is used to:
   * Apply patches
   * Roll back patches
   * Check patch conflicts
   * View installed patches
   * Verify patch inventory

***

## To Know Patch and OPatch Details

`Move to Oracle Home`
```
cd $ORACLE_HOME
```

`List Files in Oracle Home`
```
ls -ltrh
```

`Verify OPatch Utility Exists`
```
ls -ltrh | grep OPatch
```

> This confirms that the OPatch utility is present in the Oracle Home.

***

### Important OPatch Commands

`Check OPatch Version`
```
./opatch version
```

`Check Patch Inventory`
```
./opatch lsinventory
```

***

### What is lsinventory?

lsinventory shows all patches applied to the Oracle Home.

* It displays:
   * Patch ID
   * Patch description
   * Installation date
   * Oracle Home location
   * Bugs fixed
   * Patch log file details

> This command is usually run before and after patching to confirm patch status.

***

**Patching Definition**

> The process of applying a patch to the Oracle database using the OPatch utility is called patching.

***

### Checking Database Version

`Login as SYSDBA`
```
sqlplus / as sysdba
```

> If the version shows something like 19.3.0.0.0, that indicates the database version.

`Using SQL`
```
select * from v$version;
```

* This shows:
   * Oracle Database version
   * PL/SQL version
   * TNS version

`Using OS Command`
```
sqlplus -v
```
> This shows the SQL*Plus version.

`Checking Patch Status at OS and DB Level`

**OS Level**
```
./opatch lsinventory
```

**Database Level**

Query:
```
DBA_REGISTRY_SQLPATCH
```

> This confirms whether the patch is applied at the database layer.

***

`Applying Patch to Database Registry`

```
./datapatch -verbose
```

***

### Importance of Patching

* Patching is important because it:
   * Improves database security
   * Fixes critical bugs
   * Enhances performance
   * Maintains system stability
   * Prevents production failures
   * Helps meet compliance standards
> In real environments, patches are first applied in UAT, tested properly, and then moved to Production.

***

***
