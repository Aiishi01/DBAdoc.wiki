FRA (Fast Recovery Area) – Utilization Concept
What is FRA?

FRA (Fast Recovery Area) is a special storage location used by Oracle to store recovery-related files.

It helps in:

Backup

Recovery

Flashback operations

What Files Are Stored in FRA?

FRA can contain:

Archived redo logs

Flashback logs

RMAN backups

Control file autobackups

Online redo log multiplexed copies

FRA Location

FRA can be:

On file system

On ASM disk group (recommended)

Example (ASM):

+FRA

FRA Size Configuration

Two important parameters control FRA:

DB_RECOVERY_FILE_DEST
DB_RECOVERY_FILE_DEST_SIZE