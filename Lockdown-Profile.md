## What is a Lockdown Profile?

****A Lockdown Profile is a security feature in Oracle Multitenant architecture.****
****It is used to restrict what users can do inside a PDB, even if they have powerful privileges.****

Why Lockdown Profiles are Needed

In a CDB–PDB environment, not all PDBs should have full freedom.
Some PDBs may be:

Used by applications

Given to different teams

Meant for limited access

Lockdown profiles help:

Improve security

Prevent misuse of powerful privileges

Enforce standard rules across PDBs

Meet compliance requirements

Where Lockdown Profiles are Created

Lockdown profiles are created in the CDB

They are applied to PDBs

Only users with SYSDBA privilege can manage them

What Can Be Restricted Using Lockdown Profile?

Using a lockdown profile, we can restrict:

SQL statements (like ALTER SYSTEM)

Database features

Administrative operations

Network access (UTL_FILE, UTL_HTTP, etc.)

Certain system privileges

Basic Flow of Lockdown Profile

Create a lockdown profile in CDB

Add restrictions to the profile

Assign the profile to a PDB

PDB follows the defined restrictions
Creating and Managing a Lockdown Profile
What is the First Step?

To restrict certain actions inside a PDB, we first create a lockdown profile in the CDB.
This profile will later be attached to one or more PDBs.

Create a Lockdown Profile
CREATE LOCKDOWN PROFILE sha_pvt_profile;

This command only creates the profile.
At this stage, no restrictions are applied yet.

Verify Lockdown Profile Creation

Format the output for clarity:

col profile_name for a20

Check available lockdown profiles:

SELECT profile_name, status
FROM dba_lockdown_profiles;

This query confirms:

Profile name exists

Profile status (ENABLED / DISABLED)

Disabling a Statement Using Lockdown Profile

Now we apply restrictions to the profile.

Example Requirement

Disable ALTER SYSTEM

But allow only one action: KILL SESSION

Command
ALTER LOCKDOWN PROFILE sha_pvt_profile
DISABLE STATEMENT = ('ALTER SYSTEM')
CLAUSE ALL
EXCEPT = ('KILL SESSION');
What This Means (Plain English)

ALTER SYSTEM is blocked inside the PDB

All clauses of ALTER SYSTEM are disabled

Only ALTER SYSTEM KILL SESSION is allowed

This is commonly done to:

Prevent parameter changes

Still allow DBAs to kill problematic sessions

Recheck Lockdown Profile Status
SELECT profile_name, status
FROM dba_lockdown_profiles;

This confirms the profile is active and updated with restrictions.
