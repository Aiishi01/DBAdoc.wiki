# 🧠 Oracle Database Fundamentals

---

## 1️⃣ User Connection Flow 🔗

| Step | Process | Description |
| ---- | -------- | ------------ |
| 1 | **User Process** | Runs `sqlplus username/password@TNS`. Sends login request with DB details (IP, port, service name). |
| 2 | **Listener** | Listens on port **1521**. Checks request, verifies TNS, and creates a **Server Process**. |
| 3 | **Server Process** | **Dedicated**: 1 user → 1 process<br>**Shared**: Many users → 1 process. Executes SQL and returns results to user. |
| 4 | **PMON (Process Monitor)** | Registers instance with listener & cleans failed/idle sessions. |

👉 **Note:** If the Listener fails, existing users continue, but new users **cannot connect** until it restarts.

---

## 2️⃣ Oracle Memory Structures (SGA Components) 💾

| Component | Description | Key Points |
| ---------- | ------------ | ----------- |
| **Shared Pool** | Stores SQL statements, execution plans, and metadata. | - **Library Cache:** SQL & execution plans.<br>Soft Parse = Reuse plan (found in cache).<br>Hard Parse = Create new plan.<br>Optimizer chooses best execution plan.<br><br>**Data Dictionary Cache:** Stores metadata such as users, tables, objects, and privileges (`DBA_USERS`, `DBA_OBJECTS`, etc.). |
| **Database Buffer Cache** | Holds data blocks in memory. | Cache Hit = Fast (block in memory).<br>Cache Miss = Slow (read from disk).<br>Modified blocks = **Dirty Buffers** (written later by DBWR). |
| **Redo Buffer Cache** | Stores redo entries (change information). | Used for recovery of all DDL, DML, DCL changes.<br>Written to **Redo Log Files** by **LGWR**. |
| **Large Pool** | Used for shared servers, RMAN backup, and parallel I/O. | Helps reduce load on Shared Pool. |
| **Java Pool** | For Java code execution within DB. | Optional, used by Java stored procedures. |
| **Stream Pool** | Used for Oracle Streams and replication. | Handles data capture and propagation. |

---

## 3️⃣ Data & Redo Management (Transaction Flow) 🔁

| Component | Purpose | Who Writes/Uses It |
| ---------- | -------- | ------------------ |
| **Data Buffer Cache** | Stores modified (dirty) data blocks. | Written to **Datafiles** by **DBWn** later. |
| **Redo Buffer Cache** | Keeps record of all changes (before writing to disk). | Written to **Redo Log Files** by **LGWR**. |
| **LGWR (Log Writer)** | Writes redo when: user commits, buffer 1/3 full, 1MB full, or every 3 sec. | Ensures committed data can be recovered. |
| **Log Switch** | Moves redo writing from one log group to the next. | Keeps redo continuous. |
| **ARCn (Archiver)** | Copies filled redo logs to archive logs (in ARCHIVELOG mode). | Used for media recovery. |

---

## 4️⃣ Checkpoint Process (CKPT) 🚦

| Type | Description | Action |
| ----- | ------------ | ------- |
| **Purpose** | Syncs memory data with disk; marks up-to-date status. | Updates Control File + Datafile Headers. |
| **Full Checkpoint** | On shutdown/manual command. | Updates Control File + Datafile headers. |
| **Incremental Checkpoint** | Happens every 3 seconds automatically. | Updates only Control File. |
| **Trigger for DBWn** | Tells DBWn to write dirty blocks to disk. | Ensures recovery consistency. |

---

## 5️⃣ Database Startup Stages 🚀

| Stage | Command | Reads | Action | Accessible? |
| ------ | -------- | ------ | ------- | ----------- |
| **NOMOUNT** | `STARTUP NOMOUNT;` | PFILE/SPFILE | Allocates SGA, starts background processes. | ❌ |
| **MOUNT** | `ALTER DATABASE MOUNT;` | Control File | Locates datafiles & redo logs. | ❌ (DBA only) |
| **OPEN** | `ALTER DATABASE OPEN;` | Datafiles | Checks consistency & opens DB. | ✅ Yes |

---

## 6️⃣ Parameter Files ⚙️

| File | Type | Description | Location |
| ----- | ---- | ------------ | ---------- |
| **SPFILE** | Binary | Default startup file; stores persistent parameters. | `$ORACLE_HOME/dbs/spfile<SID>.ora` |
| **PFILE** | Text | Editable manually. | `$ORACLE_HOME/dbs/init<SID>.ora` |
| **Control File** | Binary | Stores DB name, file paths, checkpoint info. | Multiple locations for redundancy. |

🟢 **SPFILE** = Default startup file if both exist.

---

## 7️⃣ Changing Parameters 📝

| Scope | Effect | When Applied | Example |
| ------ | ------- | ------------- | -------- |
| **SPFILE** | Saved permanently but applied after restart. | On next startup. | `ALTER SYSTEM SET sga_target=1G SCOPE=SPFILE;` |
| **MEMORY** | Temporary (for current instance). | Immediate. | `ALTER SYSTEM SET ... SCOPE=MEMORY;` |
| **BOTH** | Changes in memory & stored in SPFILE. | Immediate & permanent. | `ALTER SYSTEM SET ... SCOPE=BOTH;` |

🟣 Some parameters are **static** (need restart), others **dynamic** (apply instantly).

---

## 8️⃣ Logical vs Physical Storage 📦

| Logical | Physical | Example |
| -------- | -------- | -------- |
| **Tablespace** | **Datafile (.dbf)** | USERS → users01.dbf |
| **Segment** | **Extent (group of blocks)** | EMP Table → 8 blocks |
| **Block** | **Smallest I/O unit** | Default 8KB |

📏 **Sizes**
- Smallfile Tablespace → Up to 200 datafiles, each ≈ 32GB
- Bigfile Tablespace → One massive datafile (TBs)
- DB_BLOCK_SIZE → Default 8KB (fixed at DB creation)

✅ **Quick Summary**

| Concept | Key Idea |
| -------- | ---------- |
| **Connection** | User → Listener → Server Process → PMON |
| **Data Handling** | Buffer Cache + Redo Logs ensure recovery |
| **Checkpoint** | Keeps DB consistent between memory & disk |
| **Startup** | NOMOUNT → MOUNT → OPEN |
| **Parameters** | Control DB behavior (SPFILE/PFILE) |
| **Storage** | Logical (tablespace) vs Physical (datafile) |

---

## 9️⃣ Oracle Commit & Background Process Flow 🔄

| Step | Action |
| ----- | ------- |
| **1. UPDATE issued by User** | Change recorded in Redo Buffer Cache (with SCN). |
| **2. COMMIT** | LGWR writes redo entries from Redo Buffer Cache → Redo Log Files. |
| **3. DBWR (Database Writer)** | Writes dirty blocks from Buffer Cache → Datafiles. |
| **4. SMON (System Monitor)** | Performs instance recovery if needed. |
| **5. PMON (Process Monitor)** | Cleans up failed user sessions. |

---

## 🔟 Database Storage Management 🧱

**Logical → Physical Hierarchy:**
```
Database → Tablespace → Segment → Extent → Data Block
```

### File Types

| Type | Purpose | Example |
| ----- | -------- | -------- |
| **Datafiles** | Store actual user/system data. | system01.dbf |
| **Control Files** | Keep DB structure info. | control01.ctl |
| **Redo Log Files** | Record all changes. | redo01.log |
| **Archive Logs** | Copy of redo logs. | archive_001.arc |
| **Parameter Files** | Store startup parameters. | spfileprod.ora |
| **Password File** | Authenticate admin users. | orapwprod |

---

## 1️⃣1️⃣ Tablespace Management Commands 🧩

| Operation | Description | Example Command |
| ----------- | ------------- | ---------------- |
| **Create Tablespace** | Make new tablespace. | `CREATE TABLESPACE users DATAFILE 'users01.dbf' SIZE 100M;` |
| **Drop Tablespace** | Remove completely. | `DROP TABLESPACE users INCLUDING CONTENTS AND DATAFILES;` |
| **Offline Tablespace** | Disable temporarily. | `ALTER TABLESPACE users OFFLINE;` |
| **Online Tablespace** | Bring back online. | `ALTER TABLESPACE users ONLINE;` |
| **Add Datafile** | Expand storage. | `ALTER TABLESPACE users ADD DATAFILE 'users02.dbf' SIZE 500M;` |
| **Resize Datafile** | Adjust size. | `ALTER DATABASE DATAFILE 'users01.dbf' RESIZE 1G;` |
| **Drop Datafile** | Remove file. | `ALTER TABLESPACE users DROP DATAFILE 'users01.dbf';` |

---

## 1️⃣2️⃣ Common Initialization Parameters ⚙️

| Parameter | Meaning | Example |
| ---------- | -------- | -------- |
| `DB_NAME` | Database name | `db_name='PROD'` |
| `DB_BLOCK_SIZE` | Block size (bytes) | `db_block_size=8192` |
| `CONTROL_FILES` | Control file paths | `control_files=('C:\ctl1.ctl','C:\ctl2.ctl')` |
| `UNDO_TABLESPACE` | Undo tablespace name | `undo_tablespace='UNDOTBS1'` |
| `SGA_TARGET` | Size of SGA | `sga_target=1024M` |
| `PGA_AGGREGATE_TARGET` | Size of PGA | `pga_aggregate_target=512M` |
| `PROCESSES` | Max concurrent sessions | `processes=300` |
