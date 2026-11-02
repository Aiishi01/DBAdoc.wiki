## Performance Tuning

### What is Performance Tuning

Performance tuning means improving database performance when the system becomes slow or inefficient.

`Common symptoms:`

* Application slowness
* Slow queries
* High CPU or memory usage
* Sessions waiting or locking

### Areas of Performance Tuning

* Server
* Bad SQL / Queries
* Database Performance
* Wait Events
* Maintenance
* I/O Issues
* Memory
* CPU
* Locks
* Issue Identification
* FRA (Fast Recovery Area)

### Who Performs Tuning

Different teams work together.

* DBA Admin
* Application Team
* System Admin
* Storage Admin
* Network Admin
* DBA mainly focuses on database and SQL tuning.

### When Performance Issues Occur

Performance problems can come from:

`Client side`

* WiFi / network
* Application

`Server side`

* Database
* CPU / Memory / Disk

### Performance Tuning Layers

`1. Server Level Tuning (Operating System Level)`

This is tuning done at the OS / hardware level.

Focus areas:

* CPU usage
* Memory availability
* Disk I/O
* Swap usage
* Disk space
* Network performance

Common tools:
```
top
free -g
iostat
vmstat
```
Goal: Ensure the server resources are healthy before blaming the database.

`2. Instance Level Tuning`

This tuning focuses on the Oracle instance memory structures and processes.

`Main components:`

* SGA (System Global Area)
* PGA (Program Global Area)
* Shared Pool
* Large Pool
* Java Pool
* Buffer Cache
* Redo Log Buffer

`Also includes:`

* Background processes
* Database files
* Memory allocation

Goal: Optimize how Oracle uses memory and processes.

`3. Database Object Level Tuning`

This focuses on the structure of database objects.

Objects tuned:

* Tables
* Indexes
* Tablespaces
* FRA
* ASM

Maintenance activities:

* Partitioning tables
* Purging old data
* Capacity planning
* Handling fragmentation
* Gathering statistics
* Rebuilding indexes

Goal: Make data storage and access efficient.

`4. SQL Level Tuning`

This is the most important tuning level.

`Focus:`

* Optimizing SQL queries

`Common problems:`

* Inefficient queries
* Missing indexes
* Full table scans
* Bad execution plans

Goal: Make queries run faster and use fewer resources.

### How to Diagnose Performance Problems

Use diagnostic reports.

`Main tools:`

* AWR (Automatic Workload Repository)
* ADDM (Automatic Database Diagnostic Monitor)
* ASH (Active Session History)
* Statspack
* SQL Tuning

DBA analyzes these reports to find the root cause.

