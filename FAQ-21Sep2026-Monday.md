# Senior SQL Server DBA Interview Questions & Answers

**Complete Interview Preparation README — Questions 1–244**

This README contains the complete set of SQL Server DBA interview questions and
the corresponding interview-ready answers from the supplied source material.

- **Total Questions:** 244
- **Order:** 1 → 244
- **Format:** Question followed by its supplied answer
- **Source content:** Preserved from the provided interview Q&A material
- **Reordering:** Only the question sequence has been normalized

---

## Question Index

1–25: Performance, memory, NUMA, Always On, compression, partitioning, blocking  
26–50: Advanced Always On / Distributed AG and related DBA scenarios  
51–100: Advanced SQL Server DBA topics  
101–150: Advanced performance, HA/DR, security and administration  
151–200: Senior/Lead DBA, migration and production scenarios  
201–244: Final advanced SQL Server DBA scenarios

---

### 1. SQL CPU suddenly goes to 95–100%. What will you check first?

**Interview answer:**

* First, I want to determine whether the CPU is being consumed **inside SQL Server or outside SQL Server**.
* At SQL Server level, I check:

  * `sys.dm_exec_requests`
  * `sys.dm_exec_sessions`
  * `sys.dm_exec_query_stats`
  * `sys.dm_os_waiting_tasks`
  * `sys.dm_os_wait_stats`
* I identify:

  * Top CPU-consuming queries
  * Currently running requests
  * Parallel queries
  * Blocking
  * Compilation/recompilation activity
* Then I check the execution plan:

  * Table/index scans
  * Bad joins
  * Implicit conversions
  * Excessive parallelism
  * Incorrect cardinality estimates
* I also check whether CPU increased because of:

  * New workload
  * Statistics changes
  * Parameter-sensitive behavior
  * Plan regression
  * Index maintenance
  * DBCC/check operations
* Outside SQL Server, I check Windows:

  * Other processes consuming CPU
  * Antivirus
  * Backup software
  * Monitoring agents
  * VM host contention
* **I don't immediately change MAXDOP.** First I identify who is consuming the CPU and why.

---

---

### 2. CXPACKET is high. What does it mean? Will you directly change MAXDOP?

**Answer:**

* `CXPACKET` generally indicates synchronization activity between parallel worker threads.
* It does **not automatically mean MAXDOP is wrong**.
* I first check:

  * Which queries are generating parallel plans
  * CPU consumption
  * `CXCONSUMER`
  * Execution plans
  * Query duration
  * Estimated vs actual rows
  * Wait distribution
* I look for:

  * Bad cardinality estimates
  * Missing/inefficient indexes
  * Large scans
  * Excessive parallelism
  * Poor query design
* Only after understanding the workload would I consider MAXDOP.
* I also consider **cost threshold for parallelism**, database compatibility level, workload characteristics and NUMA topology.
* Modern SQL Server also has **DOP Feedback**, which can reduce inefficient parallelism for eligible repeating queries rather than requiring blanket manual changes. ([Microsoft Learn][2])
* So my answer is: **I don't treat CXPACKET as a MAXDOP alarm by itself.**

---

---

### 3. Difference between PAGEIOLATCH_SH, PAGEIOLATCH_EX and PAGELATCH_EX?

### PAGEIOLATCH_SH

* SQL Server is waiting for a **data/index page to be read from disk into memory**.
* `SH` = Shared.
* Typical scenario:

  * Query needs a page
  * Page isn't in buffer pool
  * SQL Server requests physical I/O
  * Worker waits for it

### PAGEIOLATCH_EX

* Similar I/O-related latch, but associated with an **exclusive latch**.
* Typically encountered when SQL Server needs an exclusive latch while an I/O operation is involved.

### PAGELATCH_EX

* This is **not disk I/O**.
* It indicates contention on a page already in memory.
* Common examples:

  * TempDB allocation contention
  * PFS/GAM/SGAM contention
  * Hot data pages

A simple way I remember it:

> **PAGEIOLATCH = disk/I/O path**
> **PAGELATCH = memory/page contention**

Microsoft specifically distinguishes buffer-latch `PAGELATCH_*` waits from I/O-latch `PAGEIOLATCH_*` waits. ([Microsoft Learn][3])

---

---

### 4. Stored procedure normally takes seconds but suddenly takes 3–4 minutes. No deployment. How troubleshoot?

**Answer:**

I would follow a structured approach:

1. Check whether it is happening **right now**.
2. Check blocking.
3. Check current wait type.
4. Compare current execution plan with the previously good plan.
5. Check Query Store for:

   * Plan changes
   * Duration regression
   * CPU regression
   * Logical reads
6. Check parameter values used during the slow execution.
7. Check statistics:

   * Last updated
   * Modification count
   * Data distribution
8. Check memory grants and spills.
9. Check TempDB.
10. Check underlying storage latency.
11. Check whether another workload is consuming resources.

Possible causes include:

* Parameter sniffing
* Statistics changes
* Plan regression
* Blocking
* Memory pressure
* TempDB pressure
* I/O latency
* CPU pressure
* Parameter-sensitive workload
* External infrastructure issue

**Key interview point:**
"No deployment" does **not** mean "no query-plan change."

---

---

### 5. What DMVs do you normally use?

I normally group them by problem.

| Problem         | DMVs                                               |
| --------------- | -------------------------------------------------- |
| CPU             | `sys.dm_exec_query_stats`, `sys.dm_exec_requests`  |
| Active queries  | `sys.dm_exec_requests`                             |
| Sessions        | `sys.dm_exec_sessions`                             |
| SQL text        | `sys.dm_exec_sql_text()`                           |
| Plans           | `sys.dm_exec_query_plan()`                         |
| Blocking        | `sys.dm_exec_requests`, `sys.dm_os_waiting_tasks`  |
| Waits           | `sys.dm_os_wait_stats`                             |
| File I/O        | `sys.dm_io_virtual_file_stats()`                   |
| Index usage     | `sys.dm_db_index_usage_stats`                      |
| Missing indexes | `sys.dm_db_missing_index_*`                        |
| Memory grants   | `sys.dm_exec_query_memory_grants`                  |
| Memory          | `sys.dm_os_process_memory`, `sys.dm_os_sys_memory` |
| Cached queries  | `sys.dm_exec_cached_plans`                         |
| AG              | `sys.dm_hadr_*` DMVs                               |

And for historical performance, I strongly prefer **Query Store** when available.

---

# Memory / Query Processing

---

### 6. How does SQL Server decide memory grant?

Before executing a query, SQL Server estimates how much workspace memory operators need.

The optimizer considers things such as:

* Estimated number of rows
* Estimated row size
* Sort operations
* Hash joins
* Hash aggregates
* Other memory-consuming operators
* Available query workspace memory
* Concurrency

Then SQL Server requests a memory grant.

The important interview distinction is:

> **Memory grant is based primarily on estimates, not simply on how much memory the server has.**

If the grant is too large:

* Other queries may have to wait for memory.

If it is too small:

* Sort/hash operations may spill to TempDB.

SQL Server also has Memory Grant Feedback that can adjust subsequent grants for eligible workloads. ([Microsoft Learn][4])

---

---

### 7. Query is spilling to TempDB. How identify and reasons?

I check the **actual execution plan**.

I look for:

* Sort warnings
* Hash warnings
* Spill indicators
* Actual vs estimated rows
* Memory Grant Info

I also check:

```sql
sys.dm_exec_query_memory_grants
```

And Extended Events can capture spill-related information.

Common reasons:

* Underestimated cardinality
* Outdated statistics
* Parameter-sensitive behavior
* Incorrect data distribution assumptions
* Insufficient memory grant
* Concurrent memory pressure
* Large sort/hash operation

I don't automatically increase server memory. I first ask:

> **Why did SQL Server underestimate the amount of data?**

---

---

### 8. What is parameter sniffing? How confirm it?

Parameter sniffing happens when SQL Server compiles a parameterized query and uses the **initial parameter values** to build the execution plan.

That plan may work very well for one parameter but badly for another.

Example:

```text
Customer A → 5 rows
Customer B → 5 million rows
```

A plan optimized for Customer A may be terrible for Customer B.

### How I confirm it:

* Compare fast and slow parameter values.
* Compare execution plans.
* Check Query Store for multiple plans/regression.
* Compare estimated vs actual rows.
* Test with:

```sql
OPTION (RECOMPILE)
```

If the query suddenly performs well with `RECOMPILE`, that is a strong diagnostic clue—but **not by itself proof**.

I then determine the appropriate fix:

* Query rewrite
* Better statistics/index
* `RECOMPILE`
* `OPTIMIZE FOR`
* Query Store hint
* Parameter Sensitive Plan optimization where applicable
* Other workload-specific solution

---

---

### 9. Huge table scan. Will you directly create an index?

**No.**

First I ask:

> **Is the scan actually a problem?**

A scan can be completely correct.

I check:

* Actual execution plan
* Predicate
* Selectivity
* Estimated vs actual rows
* Number of columns returned
* Query frequency
* Logical reads
* Existing indexes
* Key lookups
* Statistics
* Query pattern

If the query returns 80% of a table, an index seek may not be better than a scan.

Then I determine whether the real issue is:

* Missing index
* Wrong index
* Poor statistics
* Non-SARGable predicate
* Implicit conversion
* Bad join
* Excessive data retrieval

---

# SQL Server Memory / OS

---

### 10. What is Lock Pages in Memory?

**LPIM** allows SQL Server to lock physical memory pages so Windows cannot page that memory to disk.

It is particularly relevant for SQL Server memory stability on appropriately configured servers.

I enable it through the Windows user right:

> **Lock pages in memory**

and grant it to the SQL Server service account.

I don't enable it blindly. I also make sure:

* `max server memory` is correctly configured.
* OS has sufficient memory.
* Other applications have sufficient memory.
* VM/host configuration is understood.

---

---

### 11. LPIM enabled + max server memory too high. What can happen?

This is dangerous.

If SQL Server is allowed to consume almost all physical RAM and LPIM protects its locked memory:

* Windows can experience memory pressure.
* OS services may struggle.
* File cache can be affected.
* Other applications can become starved.
* Monitoring/backup/AV agents can have problems.
* The server can become unstable.

So:

> **LPIM does not replace correct max-server-memory configuration.**

---

---

### 12. If LPIM is enabled, can Windows still take memory from SQL Server?

The important nuance is:

**LPIM protects locked pages from being paged out by Windows.**

It doesn't mean SQL Server owns every byte of RAM forever.

SQL Server has different memory allocations, and not all memory should be interpreted as "LPIM-protected buffer pool memory."

So I still configure:

```text
max server memory
```

with enough memory reserved for:

* Windows
* SQL Server non-buffer-pool allocations
* Agents
* Backup software
* Monitoring
* Antivirus
* Other applications

---

# NUMA / MAXDOP

---

### 13. What is NUMA? Hardware NUMA vs soft-NUMA?

**NUMA = Non-Uniform Memory Access.**

In a NUMA system:

* CPUs are grouped into NUMA nodes.
* Each node has memory that is relatively local to its CPUs.
* Accessing local memory is generally more efficient than remote memory.

### Hardware NUMA

Created by the physical hardware architecture.

### Soft-NUMA

SQL Server logically divides CPUs into additional NUMA nodes.

Modern SQL Server versions can automatically create soft-NUMA nodes when appropriate. Microsoft uses soft-NUMA/hardware NUMA topology as part of MAXDOP guidance. ([Microsoft Learn][1])

---

---

### 14. Server has 64 CPUs and multiple NUMA nodes. How determine MAXDOP?

I don't say:

> "64 CPUs, therefore MAXDOP 64."

That's exactly what I would avoid.

First I check:

```sql
SELECT *
FROM sys.dm_os_nodes
WHERE node_state_desc = 'ONLINE';
```

and:

```sql
SELECT *
FROM sys.dm_os_sys_info;
```

I determine:

* Number of NUMA nodes
* Logical CPUs per NUMA node
* Whether soft-NUMA exists
* Workload characteristics

For SQL Server 2016+ Microsoft guidance generally keeps parallel worker activity within NUMA boundaries; for multiple NUMA nodes with more than 16 logical processors per node, the guidance is half the logical processors per node, capped at 16. ([Microsoft Learn][1])

Example:

```text
64 logical CPUs
4 NUMA nodes
16 CPUs/node
```

A reasonable starting point under the Microsoft guideline would be:

```text
MAXDOP = 16
```

But I validate workload behavior rather than treating the number as universal.

---

# Always On AG

---

### 15. AG secondary database shows NOT SYNCHRONIZING. What check?

I **don't remove/rejoin immediately**.

I check:

1. Replica state
2. Database synchronization state
3. Database synchronization health
4. SQL Server error log
5. AG endpoint connectivity
6. Network connectivity
7. Log send queue
8. Redo queue
9. Secondary SQL Server service
10. Disk space
11. Secondary database state
12. Whether the database was suspended
13. Whether the secondary database was removed/restored incorrectly
14. WSFC health

Useful DMVs include:

```sql
sys.dm_hadr_database_replica_states
sys.dm_hadr_availability_replica_states
sys.availability_replicas
sys.availability_databases_cluster
```

I first determine **why synchronization stopped**.

---

---

### 16. User needs read-only access on secondary but not primary. How configure?

This is an important AG interview question.

I configure the application/user to connect through the **secondary replica**, typically using:

* AG listener
* `ApplicationIntent=ReadOnly`

and configure readable secondary routing.

However, I must distinguish:

> **Read-only routing controls where the connection goes; it does not magically create database permissions.**

The login/user must have appropriate permissions on the secondary.

Also, the login/user configuration needs to exist appropriately on the replicas.

---

---

### 17. After AG failover database is online but users cannot connect. Possible issues?

I check from the outside in:

### Listener

* DNS resolution
* Listener IP
* Listener port
* Network connectivity

### SQL Server

* SQL Server service
* TCP/IP
* Port listening
* Firewall

### Authentication

* Login exists
* Password/authentication issue
* Login SID mismatch
* User mapping

### Application

* Connection string
* Old server name
* Wrong database
* Connection pooling
* Read-only routing
* `ApplicationIntent`

### AG

* Listener role
* Routing configuration
* Replica role

Very often:

> **Database being ONLINE does not mean application connectivity is healthy.**

---

---

### 18. Synchronous vs asynchronous commit?

### Synchronous commit

Primary waits for the secondary to harden the log before transaction commit completes.

Advantages:

* Stronger data protection
* Supports zero-data-loss failover when conditions are satisfied

Disadvantage:

* Network/storage latency can affect transaction performance.

### Asynchronous commit

Primary doesn't wait for secondary hardening before committing.

Advantages:

* Better suited for geographically distant DR.

Disadvantage:

* Secondary can lag.
* Failover can involve data loss.

---

---

### 19. Conditions for automatic AG failover?

The important conditions include:

* Availability group configured for automatic failover.
* Target secondary configured for automatic failover.
* Replica is synchronized/healthy as required.
* WSFC is healthy.
* Both replicas are participating correctly.
* Database is synchronized.
* The AG and replicas satisfy the failover configuration requirements.

Automatic failover is intended to be **without data loss** when the required synchronized state exists. Microsoft distinguishes automatic, planned manual, and forced manual failover modes. ([Microsoft Learn][5])

---

# Compression

---

### 20. Row compression vs page compression?

### Row compression

Reduces storage at the row level.

It changes how fixed-length data is physically stored.

### Page compression

Includes:

1. Row compression
2. Prefix compression
3. Dictionary compression

So page compression generally provides **more compression** than row compression.

But it can introduce additional CPU overhead.

---

---

### 21. Someone says "enable compression at database level." What clarify?

I would immediately ask:

> "Which tables/indexes and what workload?"

Compression is not simply a single database-wide switch that I turn on and forget.

I check:

* Table size
* Index size
* Read/write ratio
* CPU utilization
* Storage savings
* Query workload
* Maintenance workload
* Existing compression
* Partition-level requirements

Then I test compression on representative objects.

---

---

### 22. Large OLTP table with heavy inserts/updates. Would you use page compression?

Not automatically.

I evaluate:

* CPU overhead
* Insert/update frequency
* Page splits
* Storage savings
* Query performance
* Index maintenance
* Logging
* Buffer pool efficiency

For a heavily modified OLTP table, page compression can introduce CPU overhead.

If the workload is read-heavy, compression may be more attractive.

So I benchmark:

```text
Before compression
        ↓
CPU
I/O
logical reads
duration
storage
write throughput
        ↓
After compression
        ↓
Compare
```

---

# Partitioning

---

### 23. Does partitioning automatically make queries faster?

**No.**

Partitioning is primarily a **data-management and scalability technique**, not an automatic performance switch.

Queries can benefit when SQL Server performs **partition elimination**.

Example:

```sql
WHERE OrderDate >= '2026-01-01'
AND OrderDate <  '2026-02-01'
```

If the predicate aligns appropriately with the partitioning strategy, SQL Server may access only relevant partitions.

If the query doesn't filter on the partitioning key, SQL Server may still need to touch many/all partitions.

---

# Ghost Records / Blocking

---

### 24. What are ghost records?

When rows are deleted, SQL Server doesn't necessarily physically remove them immediately.

Instead, rows can be marked as **ghost records**.

A background ghost cleanup process eventually removes them.

This improves concurrency because physical cleanup doesn't necessarily have to occur synchronously with the delete transaction.

I investigate:

* Large delete activity
* Index fragmentation
* Ghost cleanup behavior
* Transaction activity
* Blocking
* Storage pressure

---

---

### 25. How troubleshoot blocking caused by long-running or "ghost" SPID?

First, I identify the **blocking chain**.

I check:

```sql
sys.dm_exec_requests
sys.dm_exec_sessions
sys.dm_os_waiting_tasks
```

I identify:

```text
Blocking SPID
      ↓
Blocked SPID
      ↓
Object
      ↓
Lock type
      ↓
Transaction
      ↓
Application
```

Then I check:

* Open transaction
* Transaction start time
* SQL text
* Isolation level
* Application name
* Host
* Login
* Current wait

I don't kill a SPID just because it has been running a long time.

I first understand:

> **What is it doing, what transaction does it own, and what will happen if I terminate it?**

---

# Round 2 — Advanced Always On / Distributed AG

---

### 26. What is Distributed Availability Group?

A Distributed Availability Group, or **Distributed AG**, connects **two separate Availability Groups**.

Think:

```text
PRIMARY DATA CENTER

AG1
 ├── SQL01
 └── SQL02
       |
       | Distributed AG
       ↓
AG2
 ├── SQL03
 └── SQL04

DR DATA CENTER
```

It is useful for:

* Cross-datacenter DR
* Cross-region architectures
* Migration
* Large-scale SQL Server migrations
* Keeping independent AG architectures connected

Microsoft describes a Distributed AG as a special AG spanning two separate AGs. ([Microsoft Learn][6])

---

---

### 27. Normal AG vs Distributed AG?

### Normal AG

```text
One Availability Group
Primary
  ↓
Secondaries
```

### Distributed AG

```text
AG1
Primary
  ↓
Forwarder

AG2
Primary
  ↓
Secondaries
```

So a Distributed AG essentially connects **two independent AG topologies**.

---

---

### 28. What are Global Primary and Forwarder?

### Global Primary

The primary replica of the first AG.

It is the source of transaction-log changes for the Distributed AG.

### Forwarder

The primary replica of the second AG.

It receives changes from the Global Primary and then distributes those changes to its own AG secondaries.

Think:

```text
Global Primary
      ↓
   Forwarder
      ↓
AG2 Secondaries
```

---

---

### 29. AG1 primary DC goes down. How fail over Distributed AG to DR?

This is where Distributed AG differs significantly from normal AG.

I first determine:

* Whether AG2 has received all required data
* Synchronization state
* Send/redo queues
* Whether data loss is acceptable
* Whether the primary site is permanently unavailable

Then I perform the Distributed AG failover procedure.

A key Microsoft point:

> Distributed AG supports manual user-initiated forced failover; unlike normal AG, you should not assume the usual automatic failover behavior. ([Microsoft Learn][7])

For SQL Server 2022+, `REQUIRED_SYNCHRONIZED_SECONDARIES_TO_COMMIT` can be used in Distributed AG configurations to help guarantee no data loss under the documented conditions. ([Microsoft Learn][7])

---

---

### 30. Is Distributed AG failover the same as normal AG failover?

**No.**

Normal AG:

```text
Primary Replica
       ↓
Secondary Replica
```

Distributed AG:

```text
Global Primary
       ↓
Forwarder
       ↓
Secondary replicas
```

The DR AG must become the new source of data.

Therefore the procedure involves **changing the role of the Distributed AG and underlying AGs**, not simply doing a standard AG failover.

---

---

### 31. Distributed AG asynchronous and primary site lost. Business wants immediate failover. What consider?

I would tell the business:

> "Immediate failover and zero data loss are two different requirements."

Because asynchronous replication can mean:

```text
Primary:
Transaction 1
Transaction 2
Transaction 3
Transaction 4

DR:
Transaction 1
Transaction 2
Transaction 3
```

Transaction 4 may not exist in DR.

Before forcing failover I determine:

* Send queue
* Synchronization state
* Last hardened LSN
* Last received LSN
* Last redone LSN
* Business RPO
* Whether data loss is acceptable

If the primary is permanently lost and DR is behind, forcing failover can result in **data loss**. Microsoft explicitly documents this risk for Distributed AG forced failover. ([Microsoft Learn][7])

---

---

### 32. How monitor Distributed AG synchronization?

I monitor both levels:

### Local AG

* Replica synchronization state
* Database synchronization state
* Send queue
* Redo queue

### Distributed AG

* Global primary → forwarder
* Forwarder → secondary replicas
* Synchronization health
* Log movement

I correlate:

```text
Send Queue
+
Redo Queue
+
Network latency
+
Disk latency
+
SQL waits
```

A queue increasing continuously means the receiving side isn't keeping up.

---

---

### 33. What DMVs troubleshoot Distributed AG?

Commonly:

```sql
sys.dm_hadr_database_replica_states
sys.dm_hadr_availability_replica_states
sys.availability_replicas
sys.availability_groups
sys.availability_databases_cluster
```

And I inspect:

* AG catalog views
* SQL Server error log
* HADR endpoints
* Windows networking
* Performance counters

For actual diagnosis, I correlate the DMV results instead of relying on one DMV.

---

---

### 34. What happens to data that hasn't reached DR?

If the DR copy hasn't received/hardened the transaction and the primary site is permanently lost:

> **That transaction may be lost.**

That's the fundamental trade-off with asynchronous replication.

Example:

```text
Primary committed: 1000 transactions

DR hardened: 995 transactions

Primary permanently lost

Potential data loss:
~5 transactions
```

The actual amount depends on replication state at the failure point.

---

---

### 35. Risks of forcing Distributed AG failover?

Main risk:

### Data loss

Other risks:

* Application inconsistency
* Old primary coming back later
* Split-brain risk if old primary is not isolated
* DNS/listener issues
* Application connection failures
* Operational complexity
* Need to re-establish replication

Therefore:

> **Fence/isolate the failed primary before promoting DR.**

---

# Listener / Application Connectivity

---

### 36. Role of listener in Always On?

The AG listener provides a stable network name/IP for applications.

Instead of:

```text
SQLSERVER01
```

application connects to:

```text
AGListener
```

After failover:

```text
Before:
Listener → SQL01

After:
Listener → SQL02
```

The application doesn't need to know which replica currently owns the primary role.

---

---

### 37. Listener reachable but application cannot connect after failover?

I break it into layers:

```text
DNS
 ↓
Network
 ↓
Listener IP
 ↓
TCP port
 ↓
SQL Server
 ↓
AG role
 ↓
Database
 ↓
Login
 ↓
User
 ↓
Application connection string
```

I check:

* DNS
* Port
* Firewall
* SQL Browser if relevant
* TCP/IP
* Listener configuration
* SQL authentication/Windows authentication
* Login
* Database user
* Connection string
* `ApplicationIntent`
* Read-only routing

---

# AG Synchronization

---

### 38. AG database stuck in SYNCHRONIZING / NOT SYNCHRONIZING?

First I distinguish:

```text
SYNCHRONIZING
```

from

```text
NOT SYNCHRONIZING
```

Then check:

* Replica state
* Database state
* Synchronization health
* Send queue
* Redo queue
* Endpoint
* Network
* SQL error log
* Disk space
* Secondary SQL Server
* Database suspension

I don't immediately remove/reseed the database.

If the database is genuinely broken or the secondary copy is unusable, then I consider:

```text
Remove secondary database
        ↓
Restore WITH NORECOVERY
        ↓
Join database to AG
```

or another supported reseeding method.

---

---

### 39. High AG send queue and redo queue?

This is one of the most important distinctions.

### High send queue

Primary is generating log faster than secondary is receiving/hardening it.

I check:

* Network latency
* Secondary disk latency
* Secondary SQL Server
* Log generation rate
* Network bandwidth

### High redo queue

Secondary has received the log but cannot apply it fast enough.

I check:

* Secondary CPU
* Secondary I/O
* Large transactions
* Index maintenance
* Parallel redo behavior
* Blocking/resource pressure
* Read workload on secondary

---

---

### 40. Difference between log send queue and redo queue?

Simple interview explanation:

### Log Send Queue

```text
PRIMARY
   ↓
LOG SEND
   ↓
SECONDARY
```

Amount of log generated on primary that hasn't yet been sent/hardened on secondary.

### Redo Queue

```text
SECONDARY
Received/Hardened
       ↓
     REDO
       ↓
Database pages updated
```

Amount of log that has reached the secondary but hasn't yet been redone/applied.

Therefore:

> **Send queue = transport problem**
> **Redo queue = apply/recovery problem**

---

---

### 41. What happens if secondary falls significantly behind?

Potential consequences:

* RPO violation
* Longer failover time
* Possible data loss for asynchronous replica
* Larger log send queue
* More redo work
* DR not being current
* Secondary read workload may see stale data

If it becomes severely behind, I investigate the bottleneck rather than simply increasing timeouts.

---

# HADR Waits

---

### 42. How troubleshoot high HADR-related waits?

I start with:

```sql
sys.dm_os_wait_stats
```

Then correlate with:

```sql
sys.dm_hadr_database_replica_states
```

I check:

* Send queue
* Redo queue
* Network latency
* Log generation rate
* Secondary I/O
* Secondary CPU
* Synchronization mode
* Replica health

Then I determine whether the bottleneck is:

```text
Primary CPU
Primary log disk
Network
Secondary log disk
Secondary data disk
Secondary CPU
Redo processing
```

I don't troubleshoot HADR waits in isolation.

---

# AG Pre-Failover

---

### 43. Important SQL Server and Windows checks before AG failover?

### SQL Server

* Primary role
* Secondary role
* Synchronization state
* Synchronization health
* No significant send queue
* Databases synchronized
* Listener healthy
* Endpoints healthy
* SQL Server error log clean
* No unexpected blocking
* Application impact understood

### Windows

* WSFC healthy
* Cluster quorum healthy
* Nodes online
* Network healthy
* DNS healthy
* No pending OS reboot
* Storage healthy
* Firewall rules
* SQL Server service healthy

### Application

* Listener resolves correctly
* Connection string uses listener
* Authentication works
* Read-only routing works if applicable
* Application connection pool behavior understood

And I would perform a **controlled planned failover** only after confirming the target is synchronized and healthy.

---

---

### 44. Planned vs Forced vs Automatic Failover

### Automatic failover

SQL Server/WSFC performs the failover automatically when configured conditions are satisfied.

Typical goal:

```text
Failure
  ↓
Automatic failover
  ↓
No data loss
```

### Planned manual failover

DBA deliberately moves the primary role to a synchronized secondary.

Typical scenario:

```text
Maintenance
   ↓
Verify synchronized
   ↓
Planned failover
   ↓
No data loss
```

### Forced manual failover

Used when the primary is unavailable and the secondary cannot be guaranteed synchronized.

```text
Primary lost
     ↓
DR available
     ↓
Force failover
     ↓
Possible data loss
```

Microsoft explicitly categorizes these as **automatic**, **planned manual without data loss**, and **forced manual with possible data loss**. ([Microsoft Learn][5])

For Distributed AG, the distinction becomes even more important because Microsoft documents the supported Distributed AG failover mechanism as manual user-initiated forced failover, with additional synchronization steps required when the goal is to avoid data loss. ([Microsoft Learn][7])

---

# ⭐ Senior DBA Interview Pattern

For almost every question above, use this structure in the interview:

> **"First I identify the symptom, then I collect evidence from DMVs/Query Store/Extended Events, then I correlate it with the execution plan and OS-level metrics. I don't immediately change a configuration. Once I identify the root cause, I make the smallest controlled change and validate the result."**

That style makes the answer sound like **real production DBA troubleshooting**, rather than memorized definitions.

### A few phrases worth using naturally

* **"I don't jump directly to the fix."**
* **"First I establish whether the bottleneck is CPU, memory, I/O, locking, or network."**
* **"I compare the current behavior with the known-good baseline."**
* **"I validate the execution plan before creating an index."**
* **"I correlate DMV data with Query Store and the actual execution plan."**
* **"For AG, I always distinguish synchronization state, send queue, and redo queue."**
* **"Before forced failover, I establish the RPO and understand the potential data loss."**
* **"Database ONLINE doesn't necessarily mean application connectivity is healthy."**

These are particularly useful because they demonstrate **production incident reasoning**, not just SQL Server terminology.

[1]: https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option?view=sql-server-2017&utm_source=chatgpt.com "Server Configuration: max degree of parallelism - SQL Server | Microsoft Learn"
[2]: https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-degree-parallelism-feedback?view=sql-server-ver17&utm_source=chatgpt.com "Degree of parallelism (DOP) feedback - SQL Server | Microsoft Learn"
[3]: https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention?view=sql-server-ver17&utm_source=chatgpt.com "Whitepaper: Diagnose and Resolve Latch Contention - SQL Server | Microsoft Learn"
[4]: https://learn.microsoft.com/en-us/sql/relational-databases/performance/intelligent-query-processing-feedback?utm_source=chatgpt.com "Memory Grant Feedback - SQL Server | Microsoft Learn"
[5]: https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/failover-and-failover-modes-always-on-availability-groups?view=sql-server-ver17&utm_source=chatgpt.com "Failover modes for availability groups - SQL Server Always On | Microsoft Learn"
[6]: https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/distributed-availability-groups?view=sql-server-ver17&utm_source=chatgpt.com "What is a distributed availability group - SQL Server Always On | Microsoft Learn"
[7]: https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/configure-distributed-availability-groups?tabs=automatic&view=sql-server-ver16&utm_source=chatgpt.com "Configure a Distributed Availability Group - SQL Server Always On | Microsoft Learn"



# Final Set — 50 Fresh Senior SQL Server DBA Interview Questions & Humanized Answers

Continuing from **194**, this final set covers **195–244**. I’ve intentionally focused on scenario-based questions that are useful for **Senior SQL Server DBA / Lead DBA / Production DBA interviews**, especially questions where the interviewer expects you to explain your **thought process**, not just a definition.

---

# 1. SQL Server Performance & Troubleshooting

---

### 45. A query suddenly becomes slow, but CPU is normal. What do you check?

I don't assume it is a CPU problem.

I check the current wait:

* Blocking → `LCK_M_*`
* Disk I/O → `PAGEIOLATCH_*`
* Memory → `RESOURCE_SEMAPHORE`
* Parallelism → `CXPACKET` / `CXCONSUMER`
* Network/client → `ASYNC_NETWORK_IO`

Then I compare:

* Current execution plan
* Previous good plan
* Logical reads
* Physical reads
* Duration
* Row estimates

My first question is:

> **"What is the query waiting on?"**

---

---

### 46. Query has high logical reads. What does that tell you?

High logical reads mean SQL Server is reading many 8-KB pages from the buffer pool.

It doesn't necessarily mean physical disk I/O.

I investigate:

* Table/index scan
* Poor index
* Missing index
* Non-SARGable predicate
* Bad join
* Incorrect cardinality estimates
* Returning too many rows

I use:

```sql
SET STATISTICS IO ON;
```

Then compare logical reads before and after the change.

---

---

### 47. Query has high physical reads. What does that mean?

Physical reads mean pages had to be obtained from storage rather than already being available in memory.

I check:

* Storage latency
* Buffer pool pressure
* Query access pattern
* Database size
* Memory pressure
* Large scans

I correlate `STATISTICS IO` with:

```sql
sys.dm_io_virtual_file_stats()
```

because I want to know whether the problem is actually storage latency or simply a workload causing lots of reads.

---

---

### 48. What is SARGability?

A SARGable predicate allows SQL Server to efficiently use an index.

For example, instead of:

```sql
WHERE YEAR(OrderDate) = 2026
```

I would normally prefer:

```sql
WHERE OrderDate >= '20260101'
AND OrderDate <  '20270101'
```

Applying functions to indexed columns can prevent efficient index access.

I check SARGability before creating an index.

---

---

### 49. What is an implicit conversion and why is it dangerous?

An implicit conversion occurs when SQL Server has to convert one data type to another because the compared expressions have different types.

Example:

```text
VARCHAR column
        +
NVARCHAR parameter
        ↓
Implicit conversion
```

Depending on which side SQL Server converts, it can cause:

* Index scans
* Poor cardinality estimates
* Increased CPU
* Slower queries

I look for `CONVERT_IMPLICIT` in the execution plan.

---

---

### 50. What is a Key Lookup?

A Key Lookup occurs when SQL Server uses a nonclustered index to find qualifying rows but then needs to go back to the clustered index/heap to retrieve additional columns.

Example:

```text
Nonclustered Index Seek
        ↓
Key Lookup
        ↓
Clustered Index
```

If the query performs thousands or millions of lookups, it can become expensive.

I evaluate whether a **covering index** is appropriate rather than blindly adding one.

---

---

### 51. What is a covering index?

An index that contains all columns required by the query.

For example:

```sql
CREATE INDEX IX_Orders_Customer
ON dbo.Orders(CustomerID)
INCLUDE
(
    OrderDate,
    OrderAmount,
    Status
);
```

The important point is:

> I don't create covering indexes for every query.

I evaluate:

* Query frequency
* Read benefit
* Write overhead
* Storage
* Existing indexes
* Index overlap

---

---

### 52. How do you identify missing indexes?

I use:

```sql
sys.dm_db_missing_index_details
sys.dm_db_missing_index_groups
sys.dm_db_missing_index_group_stats
```

But I treat missing-index DMVs as **recommendations, not commands**.

I validate:

* Existing indexes
* Query workload
* Query Store
* Actual execution plan
* Write overhead
* Duplicate/overlapping indexes

---

---

### 53. What is index fragmentation?

Fragmentation occurs when the logical ordering of index pages doesn't efficiently correspond to their physical/page structure.

I check:

```sql
sys.dm_db_index_physical_stats
```

But I don't automatically rebuild every fragmented index.

I consider:

* Fragmentation level
* Page count
* Workload
* Scan behavior
* Maintenance window

For small indexes, fragmentation may not matter much.

---

---

### 54. Rebuild vs reorganize?

### Reorganize

* Online operation
* Generally less resource intensive
* Incremental

### Rebuild

* Recreates the index
* Usually more resource intensive
* Can update statistics as part of the rebuild
* Offers stronger defragmentation

I choose based on:

* Index size
* Fragmentation
* Edition/version
* Availability requirements
* Maintenance window
* Workload

I don't use a simplistic:

> "30% means rebuild."

---

---

### 55. Statistics are outdated. What impact can they have?

Statistics help the optimizer estimate:

* Number of rows
* Data distribution
* Selectivity

Bad statistics can lead to:

* Wrong join type
* Wrong access method
* Poor memory grant
* Excessive parallelism
* Bad execution plan

So if a query suddenly regresses, I check statistics before changing server-level settings.

---

## TempDB

---

### 56. How do you troubleshoot TempDB contention?

First I identify the type of contention.

For example:

```text
PAGELATCH_EX
PAGELATCH_UP
```

on TempDB allocation structures can indicate allocation contention.

I check:

* TempDB files
* File sizes
* Autogrowth
* Number of files
* File placement
* Version store
* Temporary object usage
* Memory spills

For modern SQL Server versions, I also consider **Memory-Optimized TempDB Metadata** where applicable.

---

---

### 57. How many TempDB files should you create?

I don't say:

> "Always create 8 files."

I look at:

* Number of logical CPUs
* Existing allocation contention
* Workload
* SQL Server version
* Existing file configuration

I start with an appropriate number of equally sized data files and increase only when evidence indicates contention.

All data files should generally have:

* Same initial size
* Same growth configuration

---

---

### 58. Why should TempDB files be equally sized?

SQL Server uses proportional fill when allocating space among files.

If files are different sizes, allocations can become unbalanced.

So I normally configure TempDB data files with:

```text
Equal size
Equal growth
Same storage characteristics
```

---

---

### 59. What is TempDB version store?

The version store contains row versions required by features such as:

* Snapshot isolation
* Read committed snapshot
* Online operations
* Other row-versioning mechanisms

I check version-store usage when TempDB keeps growing unexpectedly.

Long-running transactions can prevent old row versions from being cleaned up.

---

---

### 60. TempDB is growing continuously. What will you check?

I identify **who is consuming it**.

I check:

* Version store
* Internal objects
* User objects
* Long-running transactions
* Large sorts
* Hash spills
* Temporary tables
* Index operations

I also check:

```sql
sys.dm_db_file_space_usage
```

and transaction information.

I don't simply shrink TempDB.

---

# Blocking / Locking / Transactions

---

### 61. What is blocking?

Blocking occurs when one session holds a lock/resource and another session needs an incompatible lock.

Example:

```text
SPID 51
  ↓
Holds X lock
  ↓
SPID 62 waits
```

I identify:

* Blocker
* Blocked sessions
* Resource
* Lock mode
* SQL statement
* Transaction duration

---

---

### 62. Blocking vs deadlock?

### Blocking

One transaction waits for another.

It can be normal if brief.

### Deadlock

Two or more sessions wait for each other in a cycle.

Example:

```text
Transaction A → waits for B

Transaction B → waits for A
```

SQL Server detects the deadlock and chooses one transaction as the victim.

---

---

### 63. How do you troubleshoot a deadlock?

I capture the **deadlock graph** using Extended Events.

I identify:

* Victim
* Processes
* Resources
* Lock modes
* SQL statements
* Transaction sequence

Then determine why the transactions accessed resources in conflicting orders.

Typical solutions:

* Consistent access order
* Better indexes
* Smaller transactions
* Reduced transaction duration
* Appropriate isolation level
* Query/application changes

I don't simply increase lock timeout.

---

---

### 64. What is an open transaction?

A transaction that has started but hasn't completed with:

```sql
COMMIT
```

or:

```sql
ROLLBACK
```

Long-running open transactions can cause:

* Blocking
* Log growth
* Version-store growth
* Delayed log truncation

I investigate them carefully before killing the session.

---

---

### 65. Transaction log is 100% full. What do you check?

First:

```sql
SELECT name, log_reuse_wait_desc
FROM sys.databases;
```

The `log_reuse_wait_desc` is extremely useful.

Possible causes:

* `LOG_BACKUP`
* `ACTIVE_TRANSACTION`
* `AVAILABILITY_REPLICA`
* `REPLICATION`
* `DATABASE_MIRRORING`
* Other conditions

Then I resolve the actual cause.

I don't immediately shrink the log.

---

---

### 66. Why shouldn't you routinely shrink a transaction log?

Shrinking doesn't solve the underlying cause.

Then the log grows again.

Repeated:

```text
Grow → Shrink → Grow → Shrink
```

causes unnecessary overhead and can create VLF problems.

I first determine:

> **Why did the log grow?**

Then size it appropriately for the workload.

---

---

### 67. What are VLFs?

VLF = **Virtual Log Files**.

SQL Server divides the transaction log into internal VLF structures.

Too many VLFs can contribute to:

* Longer recovery
* Log management overhead
* Performance/operational issues in extreme cases

Modern SQL Server versions have improved VLF creation behavior, but I still consider VLF configuration when dealing with very large or historically fragmented transaction logs.

---

# Backup / Restore / Recovery

---

### 68. Full vs differential vs log backup?

### Full

Backs up the database data required to restore the database to the backup point.

### Differential

Contains changes since the most recent full backup.

### Transaction log

Captures log records needed for point-in-time recovery in the Full/Bulk-Logged recovery models.

Typical restore:

```text
FULL
 ↓
DIFFERENTIAL
 ↓
LOG
 ↓
LOG
 ↓
STOPAT
```

---

---

### 69. Can you take a transaction log backup in SIMPLE recovery?

No.

In SIMPLE recovery, transaction log backups aren't supported.

If point-in-time recovery is required, I would use an appropriate recovery model such as FULL and establish a valid backup chain.

---

---

### 70. What is a copy-only backup?

A copy-only backup doesn't affect the normal backup sequence.

It is useful when someone needs an independent backup without disturbing:

* Differential base
* Normal backup strategy

For example, a developer asks:

> "Can you give me a full backup for testing?"

I can use copy-only if I don't want that backup to interfere with the existing backup strategy.

---

---

### 71. What is tail-log backup?

A tail-log backup captures the portion of the transaction log that hasn't yet been backed up, usually before restoring a database after a failure.

The objective is:

> **Preserve as much recent transaction history as possible before restore.**

It is particularly important in disaster recovery situations where the original database/log is still accessible.

---

---

### 72. Database is corrupted. Do you immediately run DBCC CHECKDB repair?

**No.**

First:

1. Confirm corruption.
2. Review `ERRORLOG`.
3. Run appropriate `DBCC CHECKDB`.
4. Determine affected objects/pages.
5. Check backups.
6. Determine whether a clean restore is possible.

Preferred recovery is generally:

> **Restore from a known-good backup.**

Repair options are a last resort because some repair operations can involve data loss.

---

---

### 73. How do you validate backups?

A backup job showing:

```text
SUCCESS
```

is not the same as proving recoverability.

I use:

```sql
RESTORE VERIFYONLY
```

where appropriate, but the stronger validation is a **test restore**.

For critical databases I validate:

* Backup completion
* Backup chain
* Restore sequence
* Recovery
* Database consistency
* Application connectivity

---

---

### 74. Business says RPO = 5 minutes. What does that mean?

RPO = **Recovery Point Objective**.

If RPO is 5 minutes:

> The business is saying that, under the agreed recovery design, they can tolerate up to approximately 5 minutes of data loss.

That directly influences:

* Log backup frequency
* AG architecture
* Replication
* DR design

---

---

### 75. Business says RTO = 30 minutes. What does that mean?

RTO = **Recovery Time Objective**.

It means the business expects the service to be restored within approximately 30 minutes after a qualifying outage.

RTO affects:

* Restore strategy
* HA architecture
* DR architecture
* Automation
* Infrastructure
* Runbook quality

---

# Always On — Advanced

---

### 76. What is an AG endpoint?

The Database Mirroring endpoint is used by SQL Server instances for communication related to database mirroring and Always On AG data movement.

I verify:

* Endpoint exists
* Endpoint is started
* Correct port
* Firewall allows communication
* Endpoint permissions
* Connectivity between replicas

---

---

### 77. How do you check whether an AG endpoint is running?

For example:

```sql
SELECT
    name,
    state_desc,
    type_desc
FROM sys.endpoints
WHERE type_desc = 'DATABASE_MIRRORING';
```

I also check the SQL Server error log and network connectivity.

---

---

### 78. What is a suspended AG database?

Data movement can be suspended.

I check:

* Suspend reason
* Who/what suspended it
* Error log
* Replica health
* Disk/network conditions

I don't simply run resume without understanding why it was suspended.

---

---

### 79. What is automatic seeding?

Automatic seeding allows SQL Server to initialize secondary databases through the AG mechanism rather than manually restoring full/log backups.

It can simplify deployment.

But for very large databases, I evaluate:

* Network bandwidth
* Disk capacity
* Impact on primary
* Seeding duration
* Operational requirements

Manual seeding may still be preferable for large production databases.

---

---

### 80. What is read-only routing?

Read-only routing allows eligible read-intent connections to be directed to a readable secondary.

Application typically specifies:

```text
ApplicationIntent=ReadOnly
```

and SQL Server uses the configured routing list.

I validate:

* Secondary is readable
* Routing URL
* Routing list
* Listener
* Connection string

---

---

### 81. What happens if the readable secondary is unavailable?

The application behavior depends on the routing configuration and connection logic.

I don't assume SQL Server will magically send every connection to the primary.

I verify:

* Routing configuration
* Replica role
* Connection string
* Application retry behavior

---

---

### 82. What is seeding mode vs synchronization state?

These are different concepts.

**Seeding** is the process of initializing a secondary database.

**Synchronization** describes ongoing data movement between replicas.

So a database can successfully seed and later experience:

```text
NOT SYNCHRONIZING
```

because of network, endpoint, disk, or SQL Server issues.

---

# Security

---

### 83. Login vs database user?

A **login** is server-level.

A **user** is database-level.

Typical relationship:

```text
Login
 ↓
Database User
 ↓
Database Roles / Permissions
```

A login can exist without a user in a particular database.

---

---

### 84. What is orphaned user?

An orphaned user occurs when a database user doesn't correctly map to a server login, often after database movement/restoration.

I check:

```sql
sys.database_principals
```

against:

```sql
sys.server_principals
```

and correct the mapping appropriately.

---

---

### 85. What is least privilege?

Give users only the permissions they actually need.

Instead of:

```text
db_owner
```

I prefer:

```text
Specific database role
       ↓
Required permissions only
```

This reduces security exposure and makes auditing easier.

---

---

### 86. What is TDE?

**Transparent Data Encryption** encrypts database data at rest.

It primarily protects:

* Data files
* Log files
* Database backups when configured appropriately through backup encryption

The important distinction is:

> TDE protects data **at rest**; it does not replace transport encryption or application-level protection.

---

---

### 87. TDE enabled. Are backups automatically protected?

TDE encrypts the database and its associated log, and backups of a TDE-enabled database are encrypted.

But I still manage:

* Certificate
* Private key
* Password/protection
* Backup of the certificate/key

If I lose the encryption protector, restoring the encrypted database can become impossible.

---

---

### 88. What is Always Encrypted?

Always Encrypted protects sensitive column data from being exposed to the database engine in plaintext under supported configurations.

The key concept is:

```text
Application
    ↓
Encryption/decryption
    ↓
SQL Server stores encrypted data
```

It is fundamentally different from TDE.

---

# SQL Agent / Operations

---

### 89. SQL Agent job failed. What do you check?

I check:

1. Job history
2. Failed step
3. Error message
4. Job owner
5. Proxy/credential
6. SQL Agent service
7. Permissions
8. Database connectivity
9. Disk space
10. Dependency jobs

I don't rerun the job blindly.

I first understand whether rerunning it could duplicate data or perform an unsafe operation.

---

---

### 90. SQL Agent job says successful but task didn't complete. Why?

Possible reasons:

* Script doesn't properly validate errors.
* `TRY/CATCH` logic suppresses failure.
* Command returned success despite business failure.
* External command failed but SQL Agent didn't receive the failure.
* Job step doesn't validate expected row counts/status.

For production jobs, I prefer explicit validation.

For example:

```text
Expected:
10,000 rows processed

Actual:
2,000 rows

→ Job should fail or alert.
```

---

# Migration / Production DBA

---

### 91. How would you migrate a multi-TB database with minimal downtime?

I first establish:

* Source/version
* Target/version
* Compatibility
* RPO/RTO
* Network bandwidth
* Database size
* Log generation rate
* Downtime requirement

Then select the migration mechanism.

Options can include:

* Backup/restore
* Log shipping
* AG
* Distributed AG
* Database migration tooling
* Storage-level mechanisms where appropriate

For near-zero/minimal downtime, I normally keep the target synchronized continuously and schedule a short cutover.

---

---

### 92. SQL Server migration completed but application is slow. What check?

I compare source vs target:

* CPU
* Memory
* Storage latency
* Execution plans
* Compatibility level
* Cardinality estimator
* Statistics
* Indexes
* MAXDOP
* Cost threshold
* TempDB
* Query Store

A migration can change performance even when the database and queries are identical because the **underlying environment and optimizer conditions changed**.

---

---

### 93. Why can a query perform differently after SQL Server upgrade?

Potential reasons:

* New optimizer behavior
* Compatibility level
* Cardinality estimator
* New execution-plan choices
* Statistics
* Memory
* CPU
* MAXDOP
* Storage
* Parameter-sensitive behavior

I use Query Store heavily during upgrades to identify regressions.

---

---

### 94. What is Query Store and why is it important?

Query Store captures historical query performance information.

It helps me answer:

> "What changed?"

I can compare:

```text
Old plan
vs
New plan
```

and:

```text
Old duration
vs
New duration
```

It's extremely useful for:

* Plan regressions
* CPU regressions
* Duration regressions
* Query troubleshooting
* Upgrade validation

---

# ⭐ Final 50-Question Senior DBA Interview Framework

If you're answering these questions in a real interview, don't answer only with definitions.

Use this pattern:

```text
1. Identify the symptom
        ↓
2. Check current state
        ↓
3. Collect evidence
        ↓
4. Identify bottleneck
        ↓
5. Validate root cause
        ↓
6. Apply smallest safe fix
        ↓
7. Monitor
        ↓
8. Prevent recurrence
```

For example, instead of saying:

> "I would rebuild the index."

say:

> **"First I would validate whether fragmentation is actually contributing to the problem. I'll check index size, fragmentation, access pattern and Query Store/plan behavior. If the index is genuinely contributing, I'll select rebuild or reorganize based on the workload and maintenance window, then validate logical reads and query duration after the change."**

That distinction is what separates a **SQL Server command-oriented DBA** from someone answering like a **production Senior/Lead DBA**.

---

### 95. What happens internally when SQL Server receives a SELECT query?

I explain it as:

1. Client sends the request.
2. SQL Server parses the T-SQL.
3. Binding/algebrization resolves objects and data types.
4. Optimizer generates possible execution plans.
5. SQL Server chooses an estimated-cost plan.
6. Execution engine executes the plan.
7. Storage engine accesses required pages.
8. Results are returned to the client.

The important point is that **optimization happens before execution**, and the quality of the estimates strongly influences the selected plan.

---

---

### 96. What is the difference between the logical and physical query processing phases?

The **logical processing order** describes how SQL is conceptually evaluated:

```text
FROM
JOIN
WHERE
GROUP BY
HAVING
SELECT
DISTINCT
ORDER BY
TOP
```

The **physical execution plan** is completely different.

SQL Server may decide to:

* Seek an index
* Scan an index
* Hash join
* Nested-loop join
* Merge join
* Parallelize the query

So I never assume the written SQL order represents the actual execution order.

---

---

### 97. What is the SQL Server Buffer Pool?

The Buffer Pool is the primary memory area SQL Server uses to cache database pages.

Instead of reading the same page repeatedly from disk:

```text
Disk
 ↓
Buffer Pool
 ↓
Query
```

Once the page is cached, subsequent requests may read it from memory.

That's why memory pressure can dramatically increase physical I/O.

---

---

### 98. What is a checkpoint?

A checkpoint writes dirty pages from memory to disk.

It helps reduce the amount of recovery work SQL Server needs to perform after a restart.

A checkpoint does **not** mean:

> "All transactions are committed."

It is about writing dirty pages, not committing transactions.

---

---

### 99. What is lazy writer?

Lazy writer manages buffer pool pressure.

When SQL Server needs memory, it can identify buffers that can be reused and make memory available.

I would distinguish:

```text
Checkpoint → writes dirty pages
Lazy Writer → helps manage buffer availability
```

They are different mechanisms.

---

---

### 100. What is the difference between data pages and index pages?

A data page contains table data when the table is stored as a heap or clustered index structure.

An index page contains index entries.

For a clustered index:

> The leaf level contains the actual table data.

For a nonclustered index:

> The index contains index keys plus row locators and potentially included columns.

---

# Execution Plans

---

### 101. Estimated execution plan vs actual execution plan?

**Estimated plan:**

SQL Server shows what it expects to happen without actually executing the query.

**Actual plan:**

The query executes and SQL Server records actual runtime information.

I particularly compare:

```text
Estimated Rows
vs
Actual Rows
```

Large differences are a major troubleshooting clue.

---

---

### 102. What is cardinality estimation?

Cardinality estimation is SQL Server's process of estimating how many rows an operation will return.

For example:

```text
Estimated = 100 rows
Actual    = 1,000,000 rows
```

That is a major estimation problem.

It can lead to:

* Wrong join strategy
* Wrong memory grant
* Poor parallelism
* Spills
* Inefficient access methods

---

---

### 103. Nested Loops vs Hash Join vs Merge Join?

### Nested Loops

Good when one input is relatively small and the other has an efficient lookup.

### Hash Join

Often useful for larger unsorted inputs and equality joins.

### Merge Join

Works well when both inputs are appropriately sorted.

I don't say:

> "Hash join is bad."

The correct question is:

> **"Was the selected join appropriate for the estimated and actual data?"**

---

---

### 104. Why would SQL Server choose a table scan even when an index exists?

Possible reasons:

* Query returns a large percentage of the table.
* Index isn't selective.
* Lookup cost is too high.
* Statistics indicate a scan is cheaper.
* Predicate isn't SARGable.
* Implicit conversion exists.
* Required columns aren't covered.
* Table is small.

An existing index doesn't guarantee SQL Server should use it.

---

---

### 105. What is a residual predicate?

A residual predicate is an additional predicate SQL Server evaluates after retrieving rows through an access method.

For example, an index may help locate candidate rows, but another condition still needs to be evaluated.

I inspect the execution plan rather than assuming:

> "Index Seek = efficient."

A seek can still process a very large number of rows.

---

---

### 106. What is a bookmark/key lookup tipping point?

As the number of qualifying rows increases, repeated lookups can become more expensive than scanning the underlying table/index.

Eventually SQL Server may choose:

```text
Index Seek + Lookup
```

for a selective query, but:

```text
Scan
```

for a less selective query.

This is one reason the same query can produce different plans for different data distributions.

---

---

### 107. What is plan cache?

SQL Server stores compiled execution plans in memory so they can potentially be reused.

This avoids unnecessary compilation.

I investigate plan cache when troubleshooting:

* Compilation pressure
* Plan reuse
* Parameter-sensitive behavior
* Excessive ad hoc SQL
* Memory consumption

But I don't routinely clear the plan cache as a performance fix.

---

---

### 108. What happens if someone runs DBCC FREEPROCCACHE in production?

It removes cached execution plans, depending on how it is invoked.

That can cause:

* Recompilation
* CPU spike
* Temporary performance degradation
* New plans being generated

I would only use it deliberately and preferably target a specific problematic plan/query rather than flushing everything.

---

# Query Compilation

---

### 109. What is compilation vs recompilation?

### Compilation

SQL Server generates an execution plan for a query.

### Recompilation

SQL Server generates a new plan because the existing plan is no longer being reused or recompilation was requested/triggered.

Excessive compilation can cause CPU overhead.

I investigate:

* Ad hoc workload
* Dynamic SQL
* Statistics changes
* Schema changes
* Temporary tables
* `OPTION(RECOMPILE)`
* Plan invalidation

---

---

### 110. Why can excessive ad hoc queries cause memory problems?

Suppose applications send:

```text
SELECT ... WHERE ID = 1
SELECT ... WHERE ID = 2
SELECT ... WHERE ID = 3
```

as separate literal statements.

SQL Server may cache many different plans.

This can consume plan-cache memory.

I investigate:

```text
objtype = 'Adhoc'
```

in `sys.dm_exec_cached_plans`.

Potential solutions include:

* Parameterization
* Application changes
* Appropriate database configuration
* Query design improvements

---

# Storage / I/O

---

### 111. SQL Server disk latency suddenly increases. What do you check?

I first determine whether latency is:

* Data file
* Log file
* TempDB

Then I check:

```sql
sys.dm_io_virtual_file_stats
```

I correlate it with Windows/storage metrics.

Possible causes:

* Storage array problem
* SAN issue
* VM datastore contention
* Backup activity
* Antivirus
* Large scans
* Index maintenance
* Autogrowth
* Other workloads

I don't immediately blame SQL Server.

---

---

### 112. Why is transaction log I/O different from data-file I/O?

Transaction log writes are highly dependent on sequential log flushing and transaction commit requirements.

A transaction may need its log records hardened before the commit can complete.

Therefore log latency can directly affect transaction performance.

For OLTP systems, I pay particular attention to:

```text
Log file latency
+
Write throughput
+
WRITELOG waits
```

---

---

### 113. What does WRITELOG wait mean?

`WRITELOG` generally means a session is waiting for transaction log records to be flushed to stable storage.

I investigate:

* Log disk latency
* Transaction volume
* Large transactions
* Storage throughput
* Virtualization/storage layer

I don't simply increase the log file size expecting WRITELOG to disappear.

---

---

### 114. What is instant file initialization?

Instant File Initialization allows SQL Server to initialize data files without zeroing the entire file first in many growth/create scenarios.

It can significantly reduce time for:

* Data-file growth
* Database creation
* Data-file restore operations

However, it does **not** apply to transaction log files.

SQL Server still needs to initialize/zero log space appropriately.

---

---

### 115. Why is autogrowth important?

Autogrowth is a safety mechanism, not a capacity-planning strategy.

Poor growth settings can result in:

* Frequent growth
* Application pauses
* Fragmented allocation
* Long growth operations

I prefer:

```text
Pre-size appropriately
+
Reasonable fixed growth
+
Monitoring
```

rather than relying on tiny percentage growth.

---

# SQL Server Maintenance

---

### 116. What should a production SQL Server maintenance plan include?

At minimum:

* Full backups
* Differential backups where appropriate
* Transaction-log backups
* Integrity checks
* Statistics maintenance strategy
* Index maintenance strategy
* Job monitoring
* Alerting
* Capacity monitoring
* Backup validation
* Cleanup/retention

I customize the schedule according to workload rather than applying the same schedule to every database.

---

---

### 117. Should you update statistics every night?

Not necessarily.

I look at:

* Modification rate
* Table size
* Query sensitivity
* Statistics age
* Query Store regressions
* Auto-update statistics behavior

For high-change tables, statistics may need more frequent attention.

For static tables, daily updates may provide little value.

---

---

### 118. What is auto update statistics?

SQL Server can automatically update statistics when sufficient data changes occur.

However, "auto update statistics ON" doesn't mean statistics are always perfectly current.

For large tables and highly volatile workloads, I monitor statistics behavior and query performance.

---

---

### 119. What is `AUTO_UPDATE_STATISTICS_ASYNC`?

With asynchronous statistics updates, SQL Server can compile a query using existing statistics while the statistics update happens asynchronously.

This can reduce query waiting for statistics updates in some workloads.

But it can also mean the first query continues using older statistics.

I evaluate it based on workload rather than enabling it universally.

---

---

### 120. What is database compatibility level?

Compatibility level controls various database behaviors, including optimizer and query-processing behavior.

A database can run on a newer SQL Server version while retaining an older compatibility level.

During upgrades I commonly validate:

```text
Engine upgrade
        ↓
Compatibility level
        ↓
Query Store
        ↓
Performance comparison
```

---

# SQL Agent / Monitoring

---

### 121. How do you monitor failed SQL Agent jobs across hundreds of servers?

I don't manually check each server.

I centralize monitoring using:

* Monitoring platform
* SQL Agent alerts
* Central Management concepts
* PowerShell
* Database Mail
* Monitoring repository

I capture:

* Server
* Job
* Step
* Failure time
* Error message
* Duration
* Owner

Then generate alerts based on severity.

---

---

### 122. How would you monitor a SQL Server 24x7 environment?

I monitor five major categories:

### Availability

* SQL service
* Database state
* AG health

### Performance

* CPU
* Memory
* I/O
* Waits
* Query performance

### Capacity

* Disk
* Database growth
* Log growth
* TempDB

### SQL Agent

* Failed jobs
* Long-running jobs
* Missed schedules

### Backup/DR

* Backup failures
* Backup age
* AG synchronization
* DR lag

---

---

### 123. What alerts would you configure on a critical SQL Server?

Examples:

* SQL Server service stopped
* Severity 17–25 errors
* Backup failure
* AG replica failure
* Database inaccessible
* Disk space low
* Log space critical
* Blocking threshold
* Long-running query
* SQL Agent job failure
* TempDB pressure
* Replication failure if used

I avoid creating hundreds of noisy alerts.

The goal is:

> **Actionable alerting, not alert volume.**

---

# Security / Auditing

---

### 124. How do you audit privileged activity?

Depending on requirements, I can use:

* SQL Server Audit
* Extended Events
* Server/database logs
* Centralized SIEM
* Windows auditing

I focus on:

* Login activity
* Permission changes
* Role membership
* DDL
* Sensitive operations

For regulated environments, I also ensure retention and centralized protection of audit records.

---

---

### 125. What is SQL Server Audit vs Extended Events?

### SQL Server Audit

Designed primarily for security/compliance auditing.

### Extended Events

Designed for detailed event tracing and troubleshooting.

For example:

```text
Security/compliance
→ SQL Server Audit

Performance/deadlock/troubleshooting
→ Extended Events
```

They can complement each other.

---

---

### 126. What is a contained database user?

A contained database user can authenticate within the database without requiring a traditional server-level login in the same way.

This can simplify database movement because authentication metadata can travel with the database.

I still evaluate the organization's security model before using contained users.

---

---

### 127. What is SQL Server service account best practice?

I avoid using:

```text
Local Administrator
```

or unnecessary highly privileged accounts.

I use an appropriately managed service identity/account with:

* Minimum required privileges
* Proper password/credential management
* SPN configuration where required
* Controlled access
* Auditing

---

# HA / DR

---

### 128. What is quorum in WSFC?

Quorum determines whether the Windows Server Failover Cluster has enough votes to remain operational.

It's designed to prevent split-brain scenarios.

For AG environments, I always consider:

```text
SQL Server HA
+
WSFC quorum
+
Network
```

because SQL Server AG depends on the underlying cluster infrastructure.

---

---

### 129. What happens if WSFC loses quorum?

The cluster may stop clustered resources to prevent split-brain.

That can affect AG availability and automatic failover behavior.

So when troubleshooting AG problems, I don't only look at SQL Server.

I check:

> **WSFC + quorum + networking + SQL Server.**

---

---

### 130. What is split-brain?

Split-brain occurs when two sides of a distributed/clustered system independently believe they are authoritative.

In database HA this is extremely dangerous because two locations could potentially accept writes independently.

HA designs use mechanisms such as quorum and controlled failover to prevent this.

---

---

### 131. What is RPO vs RTO in an AG design?

Example:

```text
RPO = 0
```

means the architecture is designed for zero data loss under the stated failure conditions.

```text
RTO = 5 minutes
```

means the business expects service restoration within five minutes.

AG architecture must be designed against these business requirements rather than simply:

> "We need Always On."

---

---

### 132. Can Always On AG replace backups?

**Absolutely not.**

AG provides high availability/data redundancy.

Backups provide:

* Point-in-time recovery
* Protection from logical corruption
* Accidental deletion recovery
* Long-term retention
* Disaster recovery capability

If someone runs:

```sql
DROP TABLE Customer;
```

the change can replicate to every AG replica.

Backups are still required.

---

# Production Incident Handling

---

### 133. Production database is suddenly inaccessible. What is your first 10-minute approach?

I don't immediately restart SQL Server.

I follow:

```text
1. Confirm impact
2. Check SQL service
3. Check database state
4. Check connectivity
5. Check error log
6. Check storage
7. Check CPU/memory
8. Check blocking
9. Check AG/cluster
10. Establish recovery path
```

At the same time, I communicate the incident status to stakeholders.

---

---

### 134. A developer asks you to kill a blocking SPID. What do you do?

I first identify:

* What is the SPID doing?
* How long has it been running?
* Is it in a transaction?
* What objects does it hold?
* How many sessions are blocked?
* What happens if I kill it?
* Will rollback take a long time?

Then, if killing it is justified, I communicate the impact and monitor rollback.

---

---

### 135. SQL Server service won't start after reboot. What do you check?

I check:

1. Windows Event Viewer
2. SQL Server ERRORLOG
3. Service account
4. Permissions
5. Startup parameters
6. Data/log file paths
7. Disk availability
8. Certificate/TLS configuration if relevant
9. Port conflicts
10. Recent OS/SQL changes

I don't repeatedly restart the service without checking the error log.

---

---

### 136. Database is in RECOVERY_PENDING. What does that mean?

It generally means SQL Server knows recovery needs to occur but cannot begin it due to a required resource/problem.

I investigate:

* Disk availability
* File access
* File paths
* Permissions
* Storage
* ERRORLOG

I do **not** immediately change the database to EMERGENCY or run repair commands.

---

---

### 137. Database is SUSPECT. What do you do?

First:

* Check ERRORLOG.
* Check storage/files.
* Determine whether corruption exists.
* Check transaction log.
* Identify the recovery failure.

Then I determine whether a valid backup restore is available.

Preferred approach:

```text
Known-good backup
       ↓
Restore
       ↓
Validate
```

Repair is considered only when appropriate and with a clear understanding of potential data loss.

---

# Senior DBA Design Questions

---

### 138. You have one database server with CPU, memory and I/O all high. Where do you start?

I don't troubleshoot all three independently.

I establish the primary bottleneck.

For example:

```text
CPU high
   ↓
Top CPU queries
   ↓
Large scans
   ↓
More I/O
   ↓
Memory pressure
```

The visible symptoms can be connected.

So I use:

* Wait statistics
* Query Store
* Execution plans
* DMVs
* Windows metrics

to identify the root cause.

---

---

### 139. Management asks, "Can we increase RAM?"

My response is:

> "Possibly, but I want to establish whether memory is actually the bottleneck."

I check:

* Memory grants
* PLE trends
* Memory clerk usage
* `RESOURCE_SEMAPHORE`
* Query Store
* OS available memory
* SQL Server memory configuration

If the real problem is bad indexing or a poor query plan, adding RAM may only hide the problem.

---

---

### 140. Management asks, "Can we add more CPUs?"

Same principle.

I first determine:

* CPU utilization
* Top CPU consumers
* Parallelism
* Query plans
* Compilation
* NUMA topology
* VM CPU ready/steal time if virtualized

If one inefficient query is consuming the CPU, adding CPUs may not be the correct first solution.

---

---

### 141. How do you perform root cause analysis after a production incident?

I document:

```text
Incident
   ↓
Impact
   ↓
Timeline
   ↓
Detection
   ↓
Symptoms
   ↓
Evidence
   ↓
Root Cause
   ↓
Resolution
   ↓
Why existing controls failed
   ↓
Preventive actions
```

I separate:

**Root cause**

from

**Contributing factors**

and

**Symptoms**.

That's important in a proper RCA.

---

---

### 142. How do you handle a recurring performance issue?

I don't keep applying the same temporary fix.

For example:

```text
Every Monday
↓
CPU 100%
↓
DBA clears cache
↓
CPU normal
↓
Next Monday
↓
Same issue
```

That's not a resolution.

I look for the underlying trigger:

* Job
* Query
* Statistics
* Data growth
* Index maintenance
* Reporting workload
* ETL
* Backup
* Application behavior

Then implement a preventive fix.

---

---

### 143. How would you safely change a production SQL Server configuration?

My process is:

```text
Current configuration
       ↓
Business/technical requirement
       ↓
Risk assessment
       ↓
Baseline
       ↓
Change plan
       ↓
Rollback plan
       ↓
Change window
       ↓
Implementation
       ↓
Validation
       ↓
Monitoring
```

Examples include:

* MAXDOP
* Cost threshold
* Max server memory
* Database compatibility level
* TempDB
* Trace/configuration settings

I don't make production configuration changes simply because a blog recommends them.

---

---

### 144. What makes someone a Senior SQL Server DBA rather than just a DBA who knows commands?

My answer would be:

> **"A senior DBA doesn't start with a command; they start with evidence."**

A senior DBA should be able to:

* Diagnose rather than guess
* Understand SQL Server internals
* Correlate SQL + Windows + storage + network
* Protect data before fixing performance
* Understand HA/DR trade-offs
* Understand RPO/RTO
* Automate repetitive work
* Perform safe production changes
* Communicate during incidents
* Produce a proper RCA
* Prevent recurrence

The most important mindset is:

```text
Symptom ≠ Root Cause
```

For example:

```text
CPU 100%
     ↓
Not automatically MAXDOP

CXPACKET
     ↓
Not automatically parallelism problem

Disk latency
     ↓
Not automatically storage failure

Slow query
     ↓
Not automatically missing index

AG not synchronizing
     ↓
Not automatically reseed

Log 100% full
     ↓
Not automatically shrink
```

**That reasoning pattern is what I would emphasize throughout a Senior/Lead SQL Server DBA interview.**


Absolutely. Below are **50 additional Senior SQL Server DBA interview questions with realtime, humanized answers**, continuing from the previous 44. I’ve deliberately focused on **production troubleshooting, performance, HA/DR, security, TempDB, backup/recovery, SQL Agent, and migrations** rather than repeating the earlier questions.

# Round 3 — Advanced SQL Server DBA: 50 More Interview Questions & Answers

---

## Performance Troubleshooting

---

### 145. What is the difference between a shared lock and an exclusive lock?

**Answer:**

* **Shared (S) lock** is generally acquired when reading data.
* Multiple sessions can normally hold compatible shared locks.
* **Exclusive (X) lock** is acquired for modifications such as `INSERT`, `UPDATE`, and `DELETE`.
* An exclusive lock is incompatible with shared/exclusive locks that conflict with the operation.

In production, I don't just look at "there are locks." I check **which lock, on which resource, held by which transaction, and for how long**.

---

---

### 146. What is lock escalation?

Lock escalation occurs when SQL Server converts many lower-level locks into a larger lock, commonly a table lock.

For example:

```text
Thousands of row locks
        ↓
Lock escalation
        ↓
Table-level lock
```

This can reduce lock-management overhead but potentially increase blocking.

If I see unexpected blocking, I check whether lock escalation is involved before changing isolation levels or killing sessions.

---

---

### 147. What is READ COMMITTED SNAPSHOT?

RCSI allows readers to use row versions rather than waiting for writers in many read-committed scenarios.

Conceptually:

```text
Writer → modifies row
              ↓
        Row version
              ↓
Reader → reads appropriate version
```

This can reduce reader/writer blocking.

But it increases reliance on the version store in TempDB, so I monitor TempDB and long-running transactions.

---

---

### 148. Snapshot isolation vs READ COMMITTED SNAPSHOT?

**RCSI:**

* Changes the behavior of the `READ COMMITTED` isolation level.
* Queries generally use row versions automatically.

**Snapshot isolation:**

* Must be explicitly requested by the transaction/application.

Example:

```sql id="m6qf1w"
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
```

Both use row versioning, but their semantics are different.

---

---

### 149. What is dirty read?

A dirty read occurs when a transaction reads data that another transaction has modified but not yet committed.

For example:

```text
Transaction A
UPDATE Account
SET Balance = 0

Transaction B
reads Balance = 0

Transaction A
ROLLBACK
```

Transaction B read a value that never actually committed.

This is why I don't recommend `NOLOCK` simply to "avoid blocking."

---

---

### 150. What are the risks of NOLOCK?

`NOLOCK` effectively requests read-uncommitted behavior.

It can allow:

* Dirty reads
* Non-repeatable reads
* Missing rows
* Duplicate rows
* Reading uncommitted data

It can also encounter unusual storage-level behaviors.

So if a developer says:

> "The query is slow because of blocking. Add NOLOCK."

I first investigate the blocking and application consistency requirement.

---

## Query Store / Performance

---

### 151. Query Store shows a query suddenly became slower. What do you investigate?

I compare:

* Previous execution plan
* Current execution plan
* Duration
* CPU
* Logical reads
* Execution count
* Parameter behavior

Then I ask:

> **"Did the plan change, or did the environment/data change?"**

Possible causes:

* Plan regression
* Statistics changes
* Data distribution
* Parameter sensitivity
* Resource pressure
* Index changes
* Compatibility-level changes

---

---

### 152. What is a plan regression?

A plan regression occurs when a query previously performed well but later uses a plan that performs significantly worse.

Example:

```text
Plan A
Duration = 2 seconds

Plan B
Duration = 90 seconds
```

I use Query Store to identify when the plan changed and correlate it with the performance change.

---

---

### 153. Would you force a plan immediately after finding a regression?

Not automatically.

First I understand:

* Why the new plan was selected.
* Whether the old plan is still valid.
* Whether statistics/data changed.
* Whether the query has different parameter behavior.

If plan forcing is appropriate, I treat it as a **controlled mitigation**, while investigating the underlying cause.

---

---

### 154. What is Query Store plan forcing?

Plan forcing tells SQL Server to use a previously captured plan for a query where supported.

It's useful as a tactical response to a confirmed plan regression.

But I don't consider:

```text
FORCE PLAN
```

the same as fixing the root cause.

I document:

* Why the plan was forced
* Expected benefit
* Validation
* Review/removal criteria

---

---

### 155. What is Query Store Hint?

Query Store hints allow DBAs to apply certain query-level behavior without changing application source code.

This can be useful when:

* Application deployment isn't immediately possible.
* A specific query needs controlled mitigation.
* A query has a known optimizer-related issue.

Again, I validate the workload before applying it.

---

## Extended Events

---

### 156. Why use Extended Events?

Extended Events are lightweight, flexible event-tracing capabilities for SQL Server.

I use them for issues such as:

* Deadlocks
* Long-running queries
* Errors
* Blocking
* Query performance
* Login failures
* Execution events

For a production incident, I prefer capturing **targeted events** rather than creating an extremely broad session.

---

---

### 157. How do you capture deadlocks?

I can use an Extended Events session capturing:

```text
xml_deadlock_report
```

The deadlock graph shows:

* Victim
* Processes
* Resources
* Locks
* SQL statements
* Transaction information

Then I determine how to break the recurring deadlock pattern.

---

---

### 158. How would you capture a query that occasionally takes 30 seconds?

I first define the threshold.

Then I can use Extended Events to capture appropriate execution events and filter based on duration where supported.

I capture enough information to correlate:

```text
Time
+
Session
+
Database
+
SQL text
+
Duration
+
Plan/context
```

I avoid capturing everything on a busy production system without considering overhead and storage.

---

---

### 159. Profiler or Extended Events?

For modern SQL Server troubleshooting, I prefer **Extended Events**.

Profiler/SQL Trace is legacy technology.

My production approach is generally:

> **Extended Events for targeted tracing and diagnostics.**

---

## Database Design

---

### 160. Heap vs clustered table?

A heap is a table without a clustered index.

A clustered index determines the physical organization of table data around its clustered key.

I don't automatically say:

> "Every table must have a clustered index."

I evaluate:

* Access patterns
* Insert pattern
* Key characteristics
* Range queries
* Update behavior
* Table size

---

---

### 161. What makes a good clustered index key?

I generally look for a key that is:

* Narrow
* Stable
* Appropriate for common access patterns
* As unique as practical
* Suitable for the workload

But there is no universal clustered-index key.

For example, a monotonically increasing key can reduce random insert behavior, but the workload may still require a different design.

---

---

### 162. What is a filtered index?

A filtered index contains only rows satisfying a filter predicate.

Example:

```sql id="2z6k9g"
CREATE INDEX IX_Orders_Open
ON dbo.Orders(CustomerID)
WHERE Status = 'OPEN';
```

It can be very useful when:

* The filtered subset is small.
* Queries frequently target that subset.

I verify that the application query predicates align with the filter.

---

---

### 163. What is a computed-column index?

A computed column can sometimes be indexed when the required SQL Server conditions are satisfied.

This can be useful when a query repeatedly performs a deterministic calculation.

Instead of forcing every query to calculate the expression at runtime, the indexed computed column can provide an access path.

I validate:

* Determinism
* Precision
* SET options
* Data types
* Query usage

---

---

### 164. Why can too many indexes hurt performance?

Indexes improve reads but add costs to writes.

For:

```text
INSERT
UPDATE
DELETE
```

SQL Server may need to maintain multiple indexes.

Too many indexes can cause:

* More storage
* More logging
* More I/O
* Slower writes
* Longer maintenance
* More complex optimizer choices

Therefore I periodically review index usage and overlap.

---

# Database Recovery / Emergency Troubleshooting

---

### 165. What is recovery model and why is it important?

The main recovery models are:

* SIMPLE
* FULL
* BULK_LOGGED

They influence transaction-log management and recovery capabilities.

For databases requiring point-in-time recovery, I generally use FULL recovery together with a valid log-backup strategy.

Changing recovery model without understanding the backup implications can cause operational problems.

---

---

### 166. What happens when you switch SIMPLE → FULL?

I don't assume point-in-time recovery is immediately available simply because the database is now FULL.

After switching to FULL, I establish a **new log backup chain** by taking an appropriate full or differential backup as required before relying on log backups for the new recovery sequence.

---

---

### 167. What is database recovery after a crash?

SQL Server performs recovery using transaction log information.

Conceptually:

```text
Analysis
   ↓
Redo
   ↓
Undo
```

Committed work needs to be preserved, while incomplete transactions need to be rolled back.

This is why transaction log integrity is fundamental to SQL Server recovery.

---

---

### 168. Why can database startup recovery take a long time?

Possible causes include:

* Large amount of uncommitted work
* Large transactions
* Slow storage
* Large database activity before failure
* Recovery workload

I check the SQL Server ERRORLOG and database recovery status rather than assuming the database is corrupted.

---

---

### 169. What is Accelerated Database Recovery?

ADR changes the recovery and rollback architecture to provide faster transaction rollback and recovery in many scenarios.

It uses a persistent version store and a different approach to undo processing.

This is particularly relevant for:

* Long-running transactions
* Large rollbacks
* Faster recovery scenarios

I evaluate its behavior based on SQL Server version and workload.

---

# Replication / Data Movement

---

### 170. What are the main SQL Server replication types?

Common types include:

* Snapshot replication
* Transactional replication
* Merge replication

Transactional replication is frequently used when changes need to be delivered from a publisher toward subscribers with relatively low latency.

I choose replication based on the business requirement rather than treating it as an HA replacement.

---

---

### 171. Replication vs Always On AG?

They solve different problems.

**Always On AG:**

* HA/DR
* Database-level redundancy
* Failover
* Synchronous/asynchronous replicas

**Replication:**

* Data distribution
* Selective object/data movement
* Reporting/integration scenarios

Replication is not simply:

> "Another type of Always On."

---

---

### 172. Transactional replication latency suddenly increases. What do you check?

I check:

```text
Publisher
   ↓
Log Reader
   ↓
Distribution
   ↓
Subscriber
```

I determine where the backlog exists.

Then check:

* Log Reader status
* Distribution database
* Agent history
* Network
* Subscriber performance
* Blocking
* Disk latency
* Large transactions

I identify the bottleneck before restarting replication agents.

---

# SQL Server Security / Encryption

---

### 173. What is TLS encryption vs TDE?

**TLS:**

Protects data **in transit** between client and SQL Server.

```text
Application
    ⇅ encrypted connection
SQL Server
```

**TDE:**

Protects database data **at rest**.

```text
Database files
Backup files
   ↓
Encryption
```

For a sensitive production environment, these can be complementary.

---

---

### 174. What is Dynamic Data Masking?

Dynamic Data Masking obscures sensitive values from users who don't have permission to view the unmasked data.

Example:

```text
Actual:
123456789

Masked:
XXXXXXX89
```

It is primarily a data-presentation/access-control feature.

It is **not equivalent to encryption**.

---

---

### 175. What is SQL Server Credential?

A credential stores authentication information that can be used by SQL Server components, often in conjunction with SQL Agent proxies or other supported features.

I distinguish:

```text
Login
Credential
Proxy
Service Account
```

because they solve different security/use-case requirements.

---

---

### 176. Why shouldn't applications use `sa`?

Because `sa`:

* Has unrestricted privileges.
* Creates a large security blast radius.
* Makes auditing attribution harder.
* Violates least-privilege principles.

I create a dedicated login/service identity with only required permissions.

---

# SQL Server Upgrade

---

### 177. How would you plan SQL Server 2019 → 2022 upgrade?

I start with:

1. Inventory.
2. Compatibility assessment.
3. Application dependency assessment.
4. Backup validation.
5. Performance baseline.
6. HA/DR assessment.
7. Security assessment.
8. Test upgrade.
9. Query Store baseline.
10. Rollback plan.
11. Production cutover.
12. Post-upgrade validation.

I don't treat an engine upgrade as simply:

> "Run setup.exe."

---

---

### 178. What would you test after a SQL Server upgrade?

I validate:

### SQL

* Databases online
* SQL Agent
* Logins
* Linked servers
* Encryption
* Jobs

### Performance

* CPU
* Memory
* I/O
* Query Store
* Top queries

### HA

* AG synchronization
* Listener
* Failover

### Application

* Connectivity
* Transactions
* Reports
* ETL

---

---

### 179. How do you minimize risk during a major SQL Server upgrade?

I use:

```text
Build
 ↓
Test
 ↓
Baseline
 ↓
Pilot
 ↓
Production
 ↓
Validation
 ↓
Rollback readiness
```

I also document:

* Exact change steps
* Owners
* Start/end time
* Validation queries
* Backout procedure
* Business contacts

---

# Automation / PowerShell

---

### 180. Why should a DBA learn PowerShell?

Because many DBA operations are repetitive.

Examples:

* Server inventory
* Database inventory
* Backup checks
* Disk checks
* SQL Agent validation
* Service checks
* Configuration reporting
* Deployment
* Health reports

For dozens or hundreds of servers, automation improves consistency and reduces manual error.

---

---

### 181. How would you check 100 SQL Servers for failed backups?

I would not manually connect to 100 servers.

I would build an automated process:

```text
Server list
    ↓
PowerShell
    ↓
Connect to each instance
    ↓
Query backup metadata
    ↓
Central repository
    ↓
Report
    ↓
Alert
```

Then I can identify:

```text
Server
Database
Last full backup
Last diff
Last log
Backup age
Status
```

---

---

### 182. How do you make DBA scripts production-safe?

I use:

* Parameters
* Validation
* Logging
* Error handling
* `TRY/CATCH`
* Transactions where appropriate
* `-WhatIf`/dry-run concepts where applicable
* Permission checks
* Rollback strategy
* Audit trail

And I avoid scripts that assume:

```text
Server = X
Database = Y
```

unless the environment specifically requires it.

---

# Cloud / Hybrid DBA

---

### 183. What changes when SQL Server moves from physical server to VM?

I evaluate:

* CPU allocation
* NUMA exposure
* Memory
* Storage
* IOPS
* Network
* Hypervisor contention
* Backup architecture
* Licensing
* HA/DR

A VM can look powerful on paper while suffering from underlying host/storage contention.

---

---

### 184. SQL Server VM has 16 CPUs but CPU is always low and queries are slow. What do you investigate?

I don't conclude:

> "We need more CPU."

I check:

* Wait statistics
* Storage latency
* Memory grants
* Blocking
* Network
* Hypervisor CPU ready time
* Execution plans

If the query spends 90% of its time waiting on storage, additional CPUs won't solve the problem.

---

---

### 185. How do you design SQL Server storage?

I consider workload separately for:

```text
Data
Log
TempDB
Backups
```

For critical OLTP systems I pay particular attention to:

* IOPS
* Latency
* Throughput
* Capacity
* Growth
* Redundancy

Transaction log storage deserves special attention because log flush latency directly affects transaction performance.

---

# Production Scenarios

---

### 186. A 5-TB database backup suddenly takes twice as long. What do you check?

I compare with the previous baseline.

I check:

* Backup throughput
* Storage latency
* CPU
* Compression
* Backup destination
* Network
* Concurrent workloads
* Backup software
* Database change rate

I also verify whether the backup itself is the bottleneck or whether the destination/storage has changed.

---

---

### 187. Database growth suddenly increases 500 GB overnight. What do you investigate?

I don't immediately shrink it.

I determine:

* Which file grew
* When it grew
* Growth event
* Transaction log vs data
* Largest tables
* Bulk load
* ETL
* Index rebuild
* Application change
* Temporary workload

Then I determine whether the growth is expected.

---

---

### 188. SQL Server has thousands of connections. Is that automatically a problem?

No.

Connection count alone doesn't indicate a performance problem.

I check:

* Active vs sleeping connections
* Connection pooling
* Requests
* Worker threads
* Memory
* Blocking
* CPU
* Application behavior

Thousands of pooled sleeping connections may be less concerning than a few hundred actively blocked sessions.

---

---

### 189. SQL Server is consuming a lot of memory. Is that automatically a problem?

No.

SQL Server is designed to use available memory.

I check:

* `max server memory`
* OS available memory
* Memory clerks
* Memory grants
* External memory pressure
* Other applications
* NUMA behavior

The important question is:

> **Is the server experiencing memory pressure?**

Not simply:

> "Is SQL using a lot of RAM?"

---

---

### 190. A DBA says "Page Life Expectancy dropped, so memory is bad." Do you agree?

Not automatically.

PLE is a **signal**, not a standalone diagnosis.

I correlate it with:

* Memory grants
* Buffer pool behavior
* Physical reads
* Query workload
* Memory pressure
* Storage

A sudden workload increase can reduce PLE without meaning the server needs more RAM.

---

# Architecture / Lead DBA

---

### 191. How would you design HA/DR for a critical SQL Server application?

I start with business requirements:

```text
RPO?
RTO?
Geographic DR?
Automatic failover?
Read scaling?
Budget?
```

Then select architecture.

Potential design:

```text
Primary DC
   |
   | Synchronous AG
   ↓
HA Secondary

Primary DC
   |
   | Asynchronous replication
   ↓
DR DC
```

For larger environments, Distributed AG may be appropriate.

The architecture should come **after** RPO/RTO requirements.

---

---

### 192. How do you decide between AG, log shipping and backup/restore for DR?

I compare:

| Requirement            | Backup/Restore   | Log Shipping              | AG                    |
| ---------------------- | ---------------- | ------------------------- | --------------------- |
| Low cost               | High suitability | High suitability          | More infrastructure   |
| Automatic failover     | No               | No                        | Yes, where configured |
| Near-real-time         | No               | Yes                       | Yes                   |
| Readable secondary     | No               | Limited/restore dependent | Yes                   |
| HA                     | No               | Primarily DR              | Yes                   |
| Operational complexity | Lower            | Medium                    | Higher                |

I select based on:

* RPO
* RTO
* Budget
* Infrastructure
* Operational skills
* Application requirements

---

---

### 193. How do you handle a database with 24x7 workload and no maintenance window?

I don't assume "no maintenance window" means "no maintenance."

I redesign maintenance around availability:

* Online operations where supported
* Partition-level maintenance
* Incremental maintenance
* Intelligent statistics updates
* Appropriate index strategy
* HA-aware operations
* Rolling maintenance

I also communicate which operations still require downtime or blocking.

---

---

### 194. What would you do differently as a Lead DBA during a major production incident?

My priorities are:

```text
1. Protect data
2. Establish impact
3. Stabilize service
4. Identify root cause
5. Communicate clearly
6. Execute controlled remediation
7. Validate recovery
8. Document RCA
9. Implement prevention
```

I don't let multiple people make uncontrolled changes simultaneously.

I establish:

* Incident owner
* Technical workstream
* Communication channel
* Change log
* Decision points

And after recovery, I make sure the incident produces a **preventive action**, not just a temporary workaround.

---

# Senior DBA Interview Mindset

At this level, interviewers are often testing whether you can distinguish these pairs:

| Don't jump to                  | Investigate first                         |
| ------------------------------ | ----------------------------------------- |
| CPU → MAXDOP                   | CPU consumer + waits + plan               |
| Blocking → KILL                | Blocking chain + transaction              |
| Scan → Index                   | Selectivity + plan + statistics           |
| Log full → SHRINK              | `log_reuse_wait_desc`                     |
| TempDB full → Add files        | Version store/internal/user objects       |
| CXPACKET → MAXDOP              | Parallel query + estimates + workload     |
| PLE low → Add RAM              | Actual memory pressure                    |
| AG unhealthy → Reseed          | State + queues + endpoint + error log     |
| Slow query → Recompile         | Plan/parameter/statistics analysis        |
| Fragmentation → Rebuild        | Size + workload + actual impact           |
| Backup slow → Increase threads | I/O + destination + throughput            |
| Upgrade issue → Roll back      | Query Store + plan/compatibility analysis |

**The strongest Senior DBA answer usually follows this sequence:**

> **Observe → Collect evidence → Correlate → Identify root cause → Make the smallest safe change → Validate → Prevent recurrence.**

That pattern can be applied to almost every production SQL Server scenario.


# Round 4 — Fresh 50 SQL Server DBA Interview Questions & Humanized Answers

Continuing from the previous **94 questions**, here are **50 completely new questions (95–144)**. I’ve focused more on **real production incidents, internals, troubleshooting, security, maintenance, HA/DR, monitoring, and senior-level decision making**.

---

## SQL Server Internals & Architecture

---

### 195. A query is fast in SSMS but slow from the application. What do you check?

I first determine whether the SQL actually receives the same request in both cases.

I compare:

* Parameters
* SET options
* Execution plan
* Connection/session settings
* Database context
* Application-generated SQL
* Network/client processing

One important possibility is **different SET options causing different cached plans**.

I also check whether the application is spending time receiving or processing the result.

So I don't immediately blame SQL Server.

---

---

### 196. A query is fast when run manually but slow inside a stored procedure. Why?

Possible causes include:

* Parameter sniffing
* Different SET options
* Different parameter values
* Different execution plan
* Local variable behavior
* Recompilation differences
* Temporary table/statistics behavior

I compare the actual execution plans and runtime parameters.

Then I determine whether the procedure is actually suffering from a plan-selection problem.

---

---

### 197. Query takes 1 second in the morning and 30 seconds in the afternoon. What do you investigate?

I compare the workload at both times.

I check:

* Blocking
* CPU
* Memory
* I/O
* Wait statistics
* Concurrent queries
* Execution plan
* Statistics
* Data volume
* Scheduled jobs
* ETL/reporting activity

If the execution plan is identical but afternoon performance is worse, I strongly investigate **resource contention and concurrency**.

---

---

### 198. Query duration is high, but CPU time is low. What does that tell you?

It tells me the query is probably spending a significant amount of time **waiting rather than actively using CPU**.

For example:

```text
Duration = 60 seconds
CPU     = 2 seconds
```

That makes me investigate:

* Blocking
* I/O
* Network
* Memory waits
* Other resource waits

The difference between **elapsed time and CPU time** is very useful diagnostically.

---

---

### 199. CPU time and duration are both very high. What does that suggest?

The query is actively consuming CPU for much of its execution.

I investigate:

* Execution plan
* Large scans
* Expensive joins
* Sorts
* Aggregations
* Scalar functions
* Parallelism
* Cardinality estimates
* Compilation/recompilation

Then I compare the current plan against a known-good plan.

---

---

### 200. What is SOS_SCHEDULER_YIELD?

It indicates that a worker voluntarily yielded the scheduler because it consumed its scheduler quantum and needs to continue later.

If I see significant `SOS_SCHEDULER_YIELD`, I investigate CPU-intensive workload.

But I don't say:

> "SOS_SCHEDULER_YIELD means CPU is definitely the problem."

I correlate it with:

* CPU utilization
* Top CPU queries
* Execution plans
* Runnable tasks
* Overall workload

---

# 2. SQL Server Workers & Concurrency

---

### 201. What is THREADPOOL wait?

`THREADPOOL` generally means SQL Server doesn't have an available worker thread to service a request.

Possible causes include:

* Excessive concurrent requests
* Blocking
* Poorly designed queries
* Long-running requests
* Worker exhaustion

I investigate:

* Number of workers
* Active requests
* Blocking
* CPU
* Long-running queries

I don't simply increase worker-related configuration without identifying why workers are exhausted.

---

---

### 202. SQL Server has many sleeping sessions. Should you kill them?

Not automatically.

A sleeping session may simply be an application connection waiting in a connection pool.

I distinguish:

```text
Sleeping connection
vs
Active request
vs
Open transaction
```

A sleeping session with an open transaction is much more interesting than an ordinary pooled connection.

---

---

### 203. How do you identify a session with an open transaction?

I correlate:

* Session
* Request
* Transaction
* Transaction start time

Useful sources include:

```text
sys.dm_exec_sessions
sys.dm_exec_requests
sys.dm_tran_session_transactions
sys.dm_tran_active_transactions
```

Then I determine what the transaction is doing before taking action.

---

---

### 204. What is a worker thread?

A worker is a SQL Server execution context used to execute requests.

If the server receives a very large number of concurrent requests, worker availability becomes important.

This is why I investigate `THREADPOOL` together with:

* Blocking
* CPU
* Concurrent sessions
* Long-running queries

rather than treating worker exhaustion as an isolated problem.

---

---

### 205. What is a runnable task?

A runnable task is ready to execute but waiting for CPU scheduler access.

If runnable queues remain consistently high across schedulers, that can indicate CPU pressure.

I correlate this with:

* CPU utilization
* Scheduler information
* `SOS_SCHEDULER_YIELD`
* Top CPU queries

---

# 3. Query Optimization

---

### 206. Why can a query with an index seek still be slow?

Because **Index Seek doesn't automatically mean efficient**.

The seek could still return millions of rows.

For example:

```text
Index Seek
     ↓
5 million rows
     ↓
Key Lookup
     ↓
5 million lookups
```

That can be much more expensive than expected.

I check actual rows, logical reads, lookups and overall plan cost.

---

---

### 207. What is a residual predicate and why does it matter?

A predicate may be used partially to navigate an index, while another predicate is evaluated after rows are retrieved.

If many rows are retrieved and then filtered, the query may still perform poorly.

I inspect the execution plan to understand:

* Seek predicates
* Residual predicates
* Actual rows
* Estimated rows

---

---

### 208. Why can adding an index make performance worse?

Because indexes have costs.

Every:

```text
INSERT
UPDATE
DELETE
```

may need additional index maintenance.

An index can also:

* Increase storage
* Increase backup size
* Increase maintenance time
* Increase logging
* Complicate optimizer choices

Therefore I always evaluate **net workload benefit**, not simply whether an index improves one query.

---

---

### 209. What is an index intersection?

SQL Server can sometimes use multiple indexes to satisfy different portions of a query and combine their results.

However, this doesn't mean:

> "More indexes are always better."

I compare the resulting plan against a better single index or covering index.

---

---

### 210. What is a statistics histogram?

A statistics histogram describes the distribution of values for the leading statistics column.

The optimizer uses it to estimate predicate selectivity.

If data distribution is highly skewed, estimates can become difficult, especially with different parameter values.

That is one reason statistics and parameter sensitivity are closely related.

---

# 4. Advanced Query Problems

---

### 211. A scalar UDF is making a query slow. What do you investigate?

I check whether the function is being executed repeatedly per row.

For example:

```text
1 million rows
     ×
UDF execution
     ↓
Huge CPU overhead
```

I evaluate:

* Actual execution plan
* Function definition
* Number of executions
* CPU
* SQL Server version
* Scalar UDF inlining eligibility

Modern SQL Server versions can optimize eligible scalar UDFs through **scalar UDF inlining**, but I verify whether the particular function/workload qualifies rather than assuming it will be inlined.

---

---

### 212. Why can a cursor be slow?

A cursor often processes rows iteratively:

```text
Row 1
Row 2
Row 3
...
Row 1,000,000
```

Set-based operations can often process the workload more efficiently.

But I don't say:

> "Cursors are always bad."

Sometimes procedural processing is justified.

I evaluate whether the cursor is actually the bottleneck and whether the operation can safely be redesigned.

---

---

### 213. What is RBAR?

RBAR means:

> **Row By Agonizing Row**

It's an informal term describing inefficient row-by-row processing.

Typical examples:

* Cursors
* Loops
* Repeated individual statements

I look for opportunities to replace unnecessary iterative processing with set-based operations.

---

---

### 214. Why can `SELECT *` be problematic?

It can:

* Return unnecessary columns
* Increase network traffic
* Increase memory requirements
* Prevent efficient covering-index designs
* Create application dependency on schema changes

For production applications, I prefer explicitly selecting required columns.

---

---

### 215. Why can `LIKE '%ABC%'` cause performance problems?

A leading wildcard prevents normal B-tree index navigation from efficiently locating the beginning of the string.

For example:

```sql id="1mnd2r"
WHERE CustomerName LIKE '%ABC%'
```

may require scanning many rows.

If substring searching is a business requirement, I evaluate appropriate search/indexing technologies rather than simply adding another normal index.

---

# 5. TempDB / Database Files

---

### 216. What is filegroup and why is it useful?

A filegroup is a logical collection of database files.

It can help with:

* Storage organization
* Partitioning
* Backup/restore strategies in appropriate scenarios
* Placement of database objects

For very large databases, I may design multiple filegroups based on workload and operational requirements.

---

---

### 217. What is a piecemeal restore?

A piecemeal restore allows supported databases to be restored in stages, potentially bringing some filegroups online before the entire database has been restored.

It's useful primarily for very large databases where restoring everything at once may not meet operational requirements.

I evaluate whether the complexity is justified by the recovery requirements.

---

---

### 218. What is a partial backup?

A partial backup is designed primarily for databases containing read-only filegroups, allowing backup of the primary filegroup and read/write filegroups while excluding certain read-only filegroups.

It can be useful in large databases with appropriate filegroup design.

---

---

### 219. What is a filegroup backup?

A filegroup backup backs up database files belonging to a particular filegroup.

It can support specialized backup/recovery strategies for large databases.

However, I make sure the entire recovery strategy—including required log backups and other filegroups—is understood before relying on it.

---

---

### 220. Database data file is 99% full. Should you immediately add another file?

Not automatically.

I first determine:

* Why is the database growing?
* Is there free space inside existing files?
* Is growth expected?
* Is the storage volume available?
* What is the file growth configuration?
* Is another file actually needed?

If additional capacity is required, I design the file placement and growth strategy carefully.

---

# 6. Backup & DR Scenarios

---

### 221. Full backup succeeded but log backup is failing. What do you investigate?

I check:

* Recovery model
* SQL Agent job
* Backup destination
* Permissions
* Disk space
* Backup software
* Error message
* Previous successful log backup

I also check whether the transaction log is growing.

A successful full backup does **not** replace the requirement for regular log backups in a FULL recovery model.

---

---

### 222. Can you restore a differential backup without restoring the full backup?

No.

A differential backup depends on its corresponding full backup.

Typical sequence:

```text
FULL
 ↓
DIFF
 ↓
LOG
```

The differential cannot independently reconstruct the database.

---

---

### 223. How do you determine which differential backup to restore?

I identify the appropriate full backup and then select the **latest differential backup based on that full backup** that fits the desired recovery point.

Then I restore subsequent log backups as necessary.

---

---

### 224. How would you recover a database to 10:35 AM?

I need:

* Valid full backup
* Appropriate differential if available
* All required transaction-log backups
* Target recovery time

Then:

```text
FULL
WITH NORECOVERY

DIFF
WITH NORECOVERY

LOG
WITH STOPAT = '10:35'
WITH RECOVERY
```

I verify the backup chain first.

---

---

### 225. Backup file was accidentally deleted. What do you do?

First I determine:

* Which backup is missing
* Whether alternative copies exist
* Backup retention
* Secondary backup repository
* Cloud/object storage copy
* Previous backup
* Whether the recovery chain is affected

Then I determine whether the required recovery point remains achievable.

This is why production backup architecture should not depend on a single storage location.

---

# 7. Always On / HA Advanced

---

### 226. Can an AG secondary be used for backups?

Yes, depending on the backup configuration and supported workload.

Backup preferences can direct eligible backups toward preferred replicas.

I verify:

* Backup preference
* Replica availability
* Database synchronization
* Backup job configuration
* Application/DR requirements

---

---

### 227. What happens if the primary and secondary have different SQL Server versions?

This depends on the supported upgrade/migration scenario and SQL Server versions involved.

For rolling upgrades, temporary mixed-version configurations can be used under Microsoft's supported procedures.

I never assume arbitrary version combinations are supported.

I validate:

* Exact SQL Server versions
* Edition
* Upgrade path
* AG support matrix
* Compatibility
* Planned failover sequence

---

---

### 228. How do you perform a rolling SQL Server upgrade in an AG?

Conceptually:

```text
Primary
  ↓
Synchronized Secondary
  ↓
Upgrade Secondary
  ↓
Validate
  ↓
Fail over
  ↓
Upgrade former Primary
```

Before each stage I verify:

* Synchronization
* Backups
* Connectivity
* Application readiness
* Version compatibility
* Rollback strategy

The exact procedure depends on the SQL Server versions and upgrade scenario.

---

---

### 229. What happens if an AG replica has insufficient disk space?

Data movement can eventually fail or become unhealthy.

I immediately determine:

* Which database/file is consuming space
* Growth rate
* Send/redo queues
* Disk capacity
* Autogrowth
* Whether TempDB or other databases are competing

I resolve the capacity problem before considering reseeding.

---

---

### 230. Can you have different storage sizes on AG replicas?

Yes, but capacity planning becomes critical.

Every replica must have sufficient storage for:

* Database files
* Transaction logs
* TempDB
* Growth
* Maintenance operations
* Recovery requirements

A secondary with insufficient capacity can become a DR risk even though synchronization initially works.

---

# 8. SQL Server Security & Administration

---

### 231. What is `EXECUTE AS`?

`EXECUTE AS` allows code to execute under a specified security context.

It can be useful for controlled permission boundaries.

I use it carefully because execution context changes can affect:

* Object access
* Cross-database access
* Security auditing
* Ownership chaining

---

---

### 232. What is ownership chaining?

Ownership chaining can allow SQL Server to avoid checking certain underlying object permissions when objects share the same owner.

Example:

```text
User
 ↓
Stored Procedure
 ↓
Table
```

If ownership chaining applies, the user may not need direct permission on the underlying table.

This can be useful for controlled application security.

---

---

### 233. Why should applications access tables through stored procedures/views in some designs?

It can provide:

* Controlled access
* Abstraction
* Centralized business logic
* Reduced direct table permissions
* Easier auditing

But I don't enforce stored procedures everywhere without considering application architecture and performance.

---

---

### 234. How do you investigate repeated login failures?

I determine:

* Login name
* Source host
* Application
* Authentication type
* Failure reason
* Timestamp

I use appropriate SQL Server auditing/error information and, where necessary, Extended Events or centralized security monitoring.

If repeated failures are suspicious, I coordinate with the security team rather than treating it as only a DBA problem.

---

---

### 235. What is a SQL Server contained database?

A contained database reduces dependencies on instance-level metadata for certain authentication/configuration scenarios.

It can be useful when moving databases between SQL Server instances.

I evaluate:

* Authentication requirements
* Application compatibility
* Security model
* Operational procedures

before adopting it.

---

# 9. SQL Agent / Automation

---

### 236. A SQL Agent job sometimes succeeds and sometimes fails. How do you troubleshoot?

I look for patterns:

* Time of day
* Server load
* Blocking
* Data volume
* Network
* External dependencies
* Job duration
* Parameters
* Previous job overlap

I compare successful and failed executions.

Intermittent failures usually require **correlation**, not simply rerunning the job.

---

---

### 237. Two SQL Agent jobs are running simultaneously and causing performance problems. What would you do?

I map their schedules and resource consumption.

Then I determine:

* Which job is CPU-heavy
* Which is I/O-heavy
* Which requires exclusive resources
* Whether they can be staggered
* Whether one can be optimized

Often the solution is:

```text
Job A
 ↓
Finish
 ↓
Job B
```

rather than:

```text
Job A + Job B + Job C
       ↓
Resource contention
```

---

---

### 238. How would you automate SQL Server health checks?

I would collect:

* SQL service state
* Database status
* AG health
* Backup status
* Disk space
* CPU
* Memory
* I/O
* Blocking
* Failed jobs
* Log usage
* TempDB
* Error severity

Then generate a centralized HTML/reporting output.

For a large environment, I would use PowerShell plus a central repository/monitoring platform rather than manually checking servers.

---

# 10. Senior / Lead DBA Situational Questions

---

### 239. A developer says, "The database is slow." What questions do you ask?

I ask:

1. Which database?
2. Which application?
3. Which query/API?
4. When did it start?
5. Is it always slow or intermittent?
6. How slow is it?
7. What was the normal baseline?
8. Which users are affected?
9. Was there a recent application/data change?
10. Is it production only?

"Database is slow" is a symptom, not a diagnosis.

---

---

### 240. A manager asks you to make a production change immediately. What do you do?

I first understand:

* Business impact
* Technical requirement
* Risk
* Current state
* Expected result
* Rollback

If it is an emergency, I follow the organization's emergency-change process.

Even under pressure, I want:

```text
Change
+
Risk
+
Rollback
+
Validation
```

---

---

### 241. You made a change and performance became worse. What do you do?

First, I don't try multiple random changes.

I:

1. Confirm the regression.
2. Compare before/after metrics.
3. Check Query Store/plans.
4. Determine whether my change caused it.
5. Roll back if appropriate.
6. Validate service recovery.
7. Document the incident.

A good DBA should be comfortable saying:

> **"The change caused the regression, so I am reverting it."**

---

---

### 242. How do you prioritize multiple production incidents?

I prioritize based on:

1. Data loss/security risk
2. Complete application outage
3. Business-critical functionality
4. Performance degradation
5. Individual/noncritical issues

I also consider:

* Number of users affected
* Revenue/business impact
* RPO/RTO
* SLA
* Regulatory impact

The important thing is that prioritization should be **business-impact driven**, not simply based on which ticket arrived first.

---

---

### 243. What should a good DBA handover document contain?

I include:

### Environment

* Servers
* Instances
* Versions
* Editions

### Databases

* Size
* Recovery model
* Criticality

### HA/DR

* AG topology
* Listeners
* Failover procedures
* DR

### Backups

* Full
* Differential
* Log
* Retention
* Restore procedure

### Monitoring

* Alerts
* Dashboards
* Important jobs

### Security

* Service accounts
* Encryption
* Important permissions

### Operations

* Maintenance
* Known issues
* Escalation contacts
* Common troubleshooting procedures

The document should allow another DBA to operate the environment without depending entirely on tribal knowledge.

---

---

### 244. You join a new company as Senior SQL Server DBA. What do you assess during your first 30 days?

I would perform an environment assessment.

### Week 1 — Inventory

* SQL instances
* Versions
* Databases
* Critical applications
* HA/DR
* Backup infrastructure

### Week 2 — Risk

I identify:

* Backup failures
* Missing backups
* AG issues
* Security gaps
* Capacity risks
* Unsupported versions
* Disk problems

### Week 3 — Performance

I review:

* CPU
* Memory
* I/O
* Wait statistics
* Query Store
* Top queries
* Blocking
* TempDB

### Week 4 — Operational maturity

I review:

* Monitoring
* Alerting
* Automation
* DR testing
* Documentation
* Patch strategy
* Maintenance
* Incident/RCA process

Then I produce something like:

```text
Current State
      ↓
Critical Risks
      ↓
Quick Wins
      ↓
Medium-Term Improvements
      ↓
Long-Term DBA Roadmap
```

I would not make large architectural changes during the first few days without understanding the existing environment.

---

# Final Senior DBA Interview Rule

Across all **244 questions**, there is one recurring principle I would keep in mind during the interview:

> **Don't answer with the fix first. Answer with your investigation first.**

For example:

**Interviewer:** "CPU is 100%. What will you do?"

Weak answer:

> "I'll change MAXDOP."

Senior DBA answer:

> "First I'll establish whether SQL Server is actually consuming the CPU and identify the top CPU-consuming requests. I'll check waits, Query Store, execution plans, parallelism, compilation and concurrent workload. I'll also validate the Windows/VM layer. Once I identify the workload responsible, I'll determine whether the root cause is the query, plan, statistics, parallelism or infrastructure before making a controlled change."

That same reasoning applies to almost everything:

```text
Slow query
   ↓
Don't immediately add index

CPU 100%
   ↓
Don't immediately change MAXDOP

Log full
   ↓
Don't immediately shrink

Blocking
   ↓
Don't immediately KILL

AG unhealthy
   ↓
Don't immediately reseed

TempDB full
   ↓
Don't immediately add files

Fragmentation
   ↓
Don't immediately rebuild

Memory pressure
   ↓
Don't immediately add RAM

DR failure
   ↓
Don't immediately force failover
```

**The strongest Senior/Lead DBA interview answers consistently demonstrate:**

**Evidence → Diagnosis → Risk assessment → Controlled action → Validation → Prevention.**


# Round 5 — 50 Fresh Senior SQL Server DBA Interview Questions & Humanized Answers

Continuing from **144**, here are **Questions 145–194**. This set deliberately moves into areas that commonly distinguish a **Senior/Lead SQL Server DBA**: internals, isolation levels, Query Store, Extended Events, security, replication, Service Broker, encryption, upgrades, automation, and production architecture.

---

## SQL Server Internals & Concurrency

---

