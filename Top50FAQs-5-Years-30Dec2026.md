# **Top 50 SQL Server DBA Interview FAQs with Answers – 5 Years Experience**

These 50 questions cover the core responsibilities expected from a **SQL Server Database Administrator with 5 years of hands-on experience**.

The questions are organized around real-world DBA responsibilities, troubleshooting scenarios, production support, performance tuning, High Availability, Disaster Recovery, backups, security, and automation.

## **Section 1: SQL Server Architecture and Administration**

### **1. What are the different components of SQL Server architecture?**

**Answer:**

SQL Server architecture consists of the following major components:

- **Database Engine:** Manages data storage, processing, and transactions.
- **Relational Engine:** Parses SQL queries, creates execution plans, and optimizes queries.
- **Storage Engine:** Handles data access, reads, writes, and storage management.
- **Buffer Pool:** Caches data and index pages in memory.
- **Transaction Log:** Records database modifications for recovery.
- **SQLOS:** Manages resources such as memory, scheduling, and I/O.
- **SQL Server Agent:** Executes scheduled jobs and maintenance activities.

### **2. What are the different types of SQL Server databases?**

**Answer:**

- **System Databases:**
  - master – Stores instance-level configuration and metadata.
  - model – Template used when creating new databases.
  - msdb – Stores SQL Agent jobs, backup history, and maintenance information.
  - tempdb – Stores temporary objects and intermediate query operations.
- **User Databases:** Created by users or applications to store business data.
- **Resource Database:** Read-only database containing SQL Server system objects.

### **3. What is the difference between MDF, NDF, and LDF files?**

**Answer:**

- **MDF:** Primary data file containing database objects and data.
- **NDF:** Secondary data file used to distribute database storage.
- **LDF:** Transaction log file used to record database modifications.
- A database must have one primary data file and can have multiple secondary data files.
- A database can have one or multiple transaction log files, although multiple log files generally do not improve performance.

### **4. What is the difference between SQL Server instance and database?**

**Answer:**

- An instance is an installation of SQL Server Database Engine.
- A database is a logical collection of database objects.
- One SQL Server instance can host multiple databases.
- Each instance has its own security configuration, memory settings, and SQL Server services.
- Multiple instances can run on the same Windows server.

### **5. What is the difference between Windows Authentication and SQL Server Authentication?**

**Answer:**

- **Windows Authentication:**
  - Uses Windows or Active Directory credentials.
  - Supports integrated authentication.
  - Preferred for enterprise environments.
  - Supports Windows security groups.
- **SQL Server Authentication:**
  - Uses SQL Server-specific usernames and passwords.
  - Requires Mixed Mode authentication.
  - Useful for applications that cannot use Windows Authentication.
  - Requires proper password and login security management.

### **6. What are the different SQL Server recovery models?**

**Answer:**

SQL Server supports three recovery models:

- **Simple:**
  - Transaction log space can be reused after checkpoints.
  - Transaction log backups are not supported.
  - Point-in-time recovery is not available.
- **Full:**
  - Requires transaction log backups to manage log truncation.
  - Supports point-in-time recovery.
  - Commonly used for production databases.
- **Bulk-Logged:**
  - Minimally logs certain bulk operations.
  - Supports transaction log backups.
  - Point-in-time recovery has limitations when minimally logged operations are included in a log backup.

### **7. What is the difference between CHECKPOINT and DBCC CHECKDB?**

**Answer:**

- **CHECKPOINT:**
  - Writes dirty pages from memory to data files.
  - Helps reduce database recovery time.
  - Does not perform database consistency checks.
- **DBCC CHECKDB:**
  - Checks logical and physical integrity of database objects.
  - Identifies allocation and consistency errors.
  - Recommended to run regularly on production databases.

### **8. What are SQL Server system databases, and why are they important?**

**Answer:**

- master: Stores server-level configuration, logins, and database information.
- msdb: Stores SQL Agent jobs, schedules, operators, and backup history.
- model: Provides the template for newly created databases.
- tempdb: Supports temporary tables, sorting, version stores, and internal operations.
- System databases should be included in the backup and recovery strategy.

### **9. What is the difference between clustered and nonclustered indexes?**

**Answer:**

- **Clustered Index:**
  - Determines the logical ordering of rows at the leaf level.
  - Leaf level contains the actual data pages.
  - Only one clustered index per table.
- **Nonclustered Index:**
  - Maintains a separate index structure.
  - Contains indexed key columns and row locators.
  - Multiple nonclustered indexes can exist on a table.

### **10. What is the difference between DELETE, TRUNCATE, and DROP?**

**Answer:**

| Feature         | DELETE                      | TRUNCATE                       | DROP                                 |
| --------------- | --------------------------- | ------------------------------ | ------------------------------------ |
| Removes data    | Yes                         | Yes                            | Removes object                       |
| WHERE clause    | Yes                         | No                             | No                                   |
| Logging         | Row-level operations logged | Deallocation operations logged | Metadata and deallocation operations |
| Identity reset  | No                          | Yes                            | Object removed                       |
| Table structure | Retained                    | Retained                       | Removed                              |

- DELETE supports selective row removal.
- TRUNCATE removes all rows efficiently.
- DROP removes the database object itself.

## **Section 2: Backup and Recovery**

### **11. What are the different types of SQL Server backups?**

**Answer:**

- **Full Backup:** Backs up the entire database and relevant transaction log information.
- **Differential Backup:** Backs up changes since the last full database backup.
- **Transaction Log Backup:** Backs up transaction log records since the previous log backup.
- **Copy-Only Backup:** Creates a backup without affecting the normal backup sequence.
- **File/Filegroup Backup:** Backs up individual database files or filegroups.

### **12. What is the difference between Full and Differential backups?**

**Answer:**

- Full backup captures the entire database.
- Differential backup captures changes since the latest conventional full backup.
- Differential backups generally require less storage and time.
- Differential backups grow as more database changes occur after the full backup.
- Differential backups simplify restoration compared with applying multiple transaction log backups.

### **13. What is the difference between Full and Transaction Log backups?**

**Answer:**

- Full backup contains database data and sufficient log records for a consistent backup.
- Transaction log backup captures log records required for recovery.
- Full backup does not truncate the transaction log.
- Transaction log backups help manage log reuse in Full and Bulk-Logged recovery models.
- Log backups enable point-in-time recovery under the appropriate conditions.

### **14. How do you restore a database using Full, Differential, and Log backups?**

**Answer:**

Follow these steps:

1. Restore the Full backup using `WITH NORECOVERY`.
2. Restore the latest applicable Differential backup using `WITH NORECOVERY`.
3. Restore transaction log backups in sequence.
4. Use `WITH NORECOVERY` for intermediate log restores.
5. Restore the final log backup using `WITH RECOVERY`.
6. Validate database accessibility and application connectivity.

Example:

```sql
RESTORE DATABASE AdventureWorks
FROM DISK = 'D:\Backup\Full.bak'
WITH NORECOVERY;

RESTORE DATABASE AdventureWorks
FROM DISK = 'D:\Backup\Diff.bak'
WITH NORECOVERY;

RESTORE LOG AdventureWorks
FROM DISK = 'D:\Backup\Log.trn'
WITH RECOVERY;
```

### **15. What is Point-in-Time Recovery?**

**Answer:**

Point-in-Time Recovery allows a DBA to restore a database to a specific date and time.

Steps:

- Restore the latest Full backup using NORECOVERY.
- Restore the latest applicable Differential backup, if available.
- Restore transaction log backups in sequence.
- Specify the required recovery time using `STOPAT`.
- Restore the final log backup with RECOVERY.

Example:

```sql
RESTORE LOG AdventureWorks
FROM DISK = 'D:\Backup\Log.trn'
WITH
STOPAT = '2026-12-30T09:30:00',
RECOVERY;
```

### **16. How do you identify the last successful database backup?**

**Answer:**

Use the msdb backup history tables.

```sql
SELECT
    database_name,
    MAX(CASE
        WHEN type = 'D' THEN backup_finish_date
    END) AS LastFullBackup,
    MAX(CASE
        WHEN type = 'I' THEN backup_finish_date
    END) AS LastDiffBackup,
    MAX(CASE
        WHEN type = 'L' THEN backup_finish_date
    END) AS LastLogBackup
FROM msdb.dbo.backupset
GROUP BY database_name
ORDER BY database_name;
```

Backup types:

- D – Full backup.
- I – Differential backup.
- L – Transaction log backup.

### **17. What is a Tail-Log backup?**

**Answer:**

- Captures transaction log records that have not yet been backed up.
- Used before restoring a damaged database when the transaction log is accessible.
- Helps minimize data loss.
- Usually taken with `NORECOVERY` when preparing for a restore sequence.

Example:

```sql
BACKUP LOG AdventureWorks
TO DISK = 'D:\Backup\AdventureWorks_Tail.trn'
WITH NORECOVERY;
```

### **18. What is the difference between WITH RECOVERY and WITH NORECOVERY?**

**Answer:**

- **WITH NORECOVERY:**
  - Leaves the database in the restoring state.
  - Allows additional backups to be restored.
  - Used during multi-step recovery.
- **WITH RECOVERY:**
  - Completes the recovery process.
  - Makes the database available.
  - Prevents additional log backups from being applied to that restore sequence.

### **19. How do you verify SQL Server database backups?**

**Answer:**

- Use `RESTORE VERIFYONLY` to check whether a backup is readable and structurally valid.
- Enable CHECKSUM during backup operations.
- Use checksum verification during restore.
- Perform regular test restores.
- Validate restored databases using DBCC CHECKDB.

Example:

```sql
RESTORE VERIFYONLY
FROM DISK = 'D:\Backup\AdventureWorks.bak'
WITH CHECKSUM;
```

### **20. What will you do if a production database becomes suspect or corrupted?**

**Answer:**

1. Identify the SQL Server error messages.
2. Check SQL Server error logs and Windows event logs.
3. Check storage availability and disk health.
4. Identify whether the issue is physical corruption or another failure.
5. Run DBCC CHECKDB when appropriate.
6. Prefer restoring from a known-good backup.
7. If backups are unavailable, evaluate repair options as a last resort.
8. Document the incident and identify the root cause.

## **Section 3: Performance Tuning and Troubleshooting**

### **21. How do you troubleshoot a slow SQL Server database?**

**Answer:**

I follow a systematic troubleshooting approach:

1. Check CPU, memory, disk I/O, and network utilization.
2. Identify expensive queries using Query Store and DMVs.
3. Review execution plans.
4. Check blocking and deadlocks.
5. Identify missing or inefficient indexes.
6. Check statistics updates.
7. Review wait statistics.
8. Check database file growth and storage latency.
9. Implement changes after testing and validating performance.

### **22. What are DMVs in SQL Server?**

**Answer:**

DMVs stand for Dynamic Management Views.

They provide information about SQL Server internal operations and performance.

Common DMVs:

- `sys.dm_exec_requests`
- `sys.dm_exec_sessions`
- `sys.dm_exec_query_stats`
- `sys.dm_os_wait_stats`
- `sys.dm_db_index_usage_stats`
- `sys.dm_io_virtual_file_stats`
- `sys.dm_exec_query_memory_grants`

### **23. What is an execution plan?**

**Answer:**

- An execution plan shows how SQL Server executes a query.
- It identifies operators such as Index Seek, Index Scan, Table Scan, and Hash Match.
- Helps identify performance bottlenecks.
- Includes estimated and actual execution plans.
- Actual execution plans provide runtime information such as actual row counts.

### **24. What is the difference between Index Seek and Index Scan?**

**Answer:**

- **Index Seek:**
  - Locates specific rows using index keys.
  - Generally efficient for selective queries.
  - Reads the relevant index range.
- **Index Scan:**
  - Reads multiple or all pages of an index.
  - Can be efficient when a large percentage of rows is required.
  - Is not necessarily a performance problem.

### **25. What is index fragmentation?**

**Answer:**

Index fragmentation occurs when the logical order of index pages does not match their physical page arrangement or when pages contain significant unused space.

Types:

- Internal fragmentation.
- External fragmentation.

Maintenance:

- REORGANIZE: Performs online, incremental index defragmentation.
- REBUILD: Recreates the index and updates its structure.

The decision should consider page density, workload, index size, and actual performance impact rather than fragmentation percentage alone.

### **26. What is the difference between Index Rebuild and Reorganize?**

**Answer:**

| Index Rebuild                                               | Index Reorganize                  |
| ----------------------------------------------------------- | --------------------------------- |
| Recreates the index                                         | Defragments the existing index    |
| More resource-intensive                                     | Generally less resource-intensive |
| Can update index statistics                                 | Does not update statistics        |
| Can be online or offline depending on edition and operation | Online operation                  |
| Can require significant additional space                    | Usually lower space requirements  |

### **27. What are SQL Server wait statistics?**

**Answer:**

Wait statistics indicate where SQL Server sessions spend time waiting for resources.

Common waits:

- PAGEIOLATCH – Waiting for data page I/O.
- WRITELOG – Waiting for transaction log writes.
- CXPACKET – Parallel query coordination.
- CXCONSUMER – Parallel query consumer coordination.
- LCK_M\_\* – Lock-related waits.
- RESOURCE_SEMAPHORE – Waiting for query memory grants.
- SOS_SCHEDULER_YIELD – CPU scheduling pressure.

A DBA should analyze waits in context, not simply treat every wait as a problem.

### **28. What is blocking in SQL Server?**

**Answer:**

- Blocking occurs when one session holds a lock that another session needs.
- The waiting session cannot proceed until the blocking lock is released.
- Long-running transactions are a common cause.
- Identify blocking sessions using DMVs.
- Review the blocking query and transaction.
- Resolve the root cause instead of immediately killing sessions.

### **29. What is a deadlock, and how do you troubleshoot it?**

**Answer:**

A deadlock occurs when two or more sessions wait for resources held by each other, creating a cycle.

Troubleshooting:

1. Capture the deadlock graph using Extended Events.
2. Identify the participating sessions.
3. Identify the resources and objects involved.
4. Review the queries and transaction order.
5. Optimize queries and indexes.
6. Access objects in a consistent order.
7. Keep transactions short.
8. Implement application-level retry handling where appropriate.

### **30. What is the difference between Parameter Sniffing and Parameterization?**

**Answer:**

- Parameter sniffing occurs when SQL Server compiles a parameterized query using parameter values available during compilation.
- The resulting execution plan may perform poorly for different parameter values.
- Parameterization allows SQL Server to reuse query plans for similar statements.
- Troubleshooting options include Query Store, execution-plan analysis, and appropriate query rewrites.
- `OPTION (RECOMPILE)` can help in selected cases but introduces compilation overhead.

## **Section 4: High Availability and Disaster Recovery**

### **31. What is Always On Availability Groups?**

**Answer:**

Always On Availability Groups provide database-level High Availability and Disaster Recovery.

Features:

- Supports multiple availability replicas.
- Supports synchronous and asynchronous commit modes.
- Supports automatic and manual failover depending on configuration.
- Secondary replicas can support read-only workloads and backups, subject to configuration.
- Requires WSFC for traditional Windows-based SQL Server Availability Groups.

### **32. What is the difference between Synchronous and Asynchronous commit?**

**Answer:**

**Synchronous Commit:**

- Primary waits for the secondary to harden the transaction log before acknowledging the commit.
- Supports automatic failover when configured with the required conditions.
- Helps minimize data loss.
- Can increase transaction latency.

**Asynchronous Commit:**

- Primary does not wait for the secondary to harden log records.
- Suitable for geographically distant DR sites.
- Better transaction response time in many scenarios.
- Failover can result in data loss.

### **33. What is the difference between Always On AG and Failover Cluster Instance?**

**Answer:**

| Feature                     | Availability Group              | Failover Cluster Instance      |
| --------------------------- | ------------------------------- | ------------------------------ |
| Protection                  | Database level                  | Instance level                 |
| Shared storage              | Not required                    | Required                       |
| Database copies             | Multiple replicas               | One shared database copy       |
| Failover                    | Replica-based                   | Instance-based                 |
| Supports multiple databases | Yes                             | Yes                            |
| Secondary readable          | Yes, depending on configuration | No separate readable secondary |

### **34. What is SQL Server Log Shipping?**

**Answer:**

Log Shipping is a Disaster Recovery solution that transfers transaction log backups from a primary server to one or more secondary servers.

Components:

- Backup job on the primary.
- Copy job on the secondary.
- Restore job on the secondary.
- Monitor server for monitoring and alerts.

Advantages:

- Simple DR implementation.
- Supports multiple secondary servers.
- Can maintain a delayed restore configuration.
- Failover is generally manual.

### **35. What is Database Mirroring?**

**Answer:**

Database Mirroring is an older SQL Server High Availability technology.

Operating modes:

- High Safety with automatic failover using a witness.
- High Safety without automatic failover.
- High Performance with asynchronous operation.

Important:

- Database Mirroring is deprecated.
- Always On Availability Groups are the preferred replacement for most new HA/DR implementations.

### **36. What is Windows Server Failover Clustering?**

**Answer:**

WSFC is a Windows Server feature used to provide High Availability for applications and services.

SQL Server uses WSFC for:

- Failover Cluster Instances.
- Traditional Always On Availability Groups.
- Cluster membership and health monitoring.
- Coordinating failover between cluster nodes.

### **37. What is the difference between RPO and RTO?**

**Answer:**

- **RPO – Recovery Point Objective:**
  - Maximum acceptable amount of data loss measured in time.
  - Example: RPO of 15 minutes means the recovery strategy should limit data loss to 15 minutes.
- **RTO – Recovery Time Objective:**
  - Maximum acceptable time to restore business operations.
  - Example: RTO of 30 minutes means service should be restored within 30 minutes.

### **38. How do you troubleshoot Always On Availability Group synchronization issues?**

**Answer:**

1. Check replica connectivity.
2. Check SQL Server and cluster services.
3. Review Availability Group dashboard.
4. Check synchronization health.
5. Review SQL Server error logs.
6. Check network latency and packet loss.
7. Check transaction log generation and send queues.
8. Check redo queues and secondary I/O performance.
9. Verify endpoint connectivity and permissions.
10. Resolve the root cause and monitor synchronization.

## **Section 5: Security and Maintenance**

### **39. What is the difference between Login and User in SQL Server?**

**Answer:**

- Login is created at the SQL Server instance level.
- User is created inside an individual database.
- A login provides authentication.
- A database user provides database-level authorization.
- A login can map to users in multiple databases.

### **40. What are SQL Server roles?**

**Answer:**

SQL Server roles group permissions for easier administration.

**Server-level roles:**

- sysadmin
- serveradmin
- securityadmin
- processadmin
- setupadmin
- bulkadmin
- diskadmin
- dbcreator

**Database-level roles:**

- db_owner
- db_datareader
- db_datawriter
- db_ddladmin
- db_securityadmin
- db_accessadmin

Use least-privilege access instead of granting excessive permissions.

### **41. What is Transparent Data Encryption (TDE)?**

**Answer:**

TDE protects database files at rest by encrypting data and log files.

Features:

- Protects database files and backups.
- Uses a Database Encryption Key.
- DEK is protected by a certificate or supported key-management mechanism.
- Does not require application code changes.
- Does not replace network encryption or column-level protection.

### **42. What is SQL Server Agent?**

**Answer:**

SQL Server Agent is used to automate database administration tasks.

It supports:

- Jobs.
- Schedules.
- Alerts.
- Operators.
- Notifications.
- Job history.

Common DBA jobs include:

- Database backups.
- Integrity checks.
- Index maintenance.
- Statistics updates.
- Database monitoring.
- Log cleanup.

### **43. What is DBCC CHECKDB?**

**Answer:**

DBCC CHECKDB validates database consistency.

It checks:

- Allocation consistency.
- Table and index consistency.
- Logical consistency.
- Physical page consistency.

Example:

```sql
DBCC CHECKDB ('AdventureWorks')
WITH NO_INFOMSGS;
```

Run it periodically and investigate any reported corruption immediately.

### **44. What is the difference between Statistics and Indexes?**

**Answer:**

- Indexes improve data access and retrieval.
- Statistics provide information about data distribution.
- SQL Server uses statistics to estimate the number of rows returned by queries.
- The Query Optimizer uses these estimates when selecting execution plans.
- Outdated statistics can contribute to poor execution plans.

### **45. What is tempdb, and how do you troubleshoot tempdb issues?**

**Answer:**

tempdb is a system database used for temporary and internal SQL Server operations.

It stores:

- Temporary tables.
- Temporary stored procedures.
- Table variables.
- Sort and hash worktables.
- Row-versioning data.
- Internal work objects.

Troubleshooting:

1. Check tempdb file sizes.
2. Check available disk space.
3. Identify sessions consuming tempdb.
4. Review version-store usage.
5. Check spills to tempdb.
6. Review allocation contention.
7. Configure appropriate data-file sizing and growth settings.

## **Section 6: Production DBA Scenarios and Advanced Administration**

### **46. A SQL Server database transaction log is full. How do you troubleshoot it?**

**Answer:**

First, identify why the transaction log cannot reuse space.

Step-by-step:

1. Check the recovery model.
2. Check log file utilization.
3. Identify the log reuse wait reason.
4. Check the last successful transaction log backup.
5. Check for long-running transactions.
6. Check Availability Group or replication-related log retention.
7. Take transaction log backups if appropriate.
8. Increase log-file size or storage capacity if required.
9. Investigate the root cause.

Useful query:

```sql
SELECT
    name,
    recovery_model_desc,
    log_reuse_wait_desc
FROM sys.databases;
```

### **47. A SQL Server database is growing rapidly. How do you identify the reason?**

**Answer:**

I investigate the following:

- Identify which database files are growing.
- Check data-file and log-file sizes.
- Review database growth history.
- Identify large tables and indexes.
- Check transaction log backup schedules.
- Review application data-loading activities.
- Check temporary staging tables and audit tables.
- Review retention and archival policies.

Useful query:

```sql
USE AdventureWorks;

SELECT
    t.name AS TableName,
    SUM(p.rows) AS TotalRows,
    SUM(a.total_pages) * 8 / 1024 AS TotalSizeMB
FROM sys.tables t
JOIN sys.indexes i
    ON t.object_id = i.object_id
JOIN sys.partitions p
    ON i.object_id = p.object_id
   AND i.index_id = p.index_id
JOIN sys.allocation_units a
    ON p.partition_id = a.container_id
GROUP BY t.name
ORDER BY TotalSizeMB DESC;
```

### **48. A SQL Server database is showing high CPU utilization. What will you do?**

**Answer:**

1. Identify SQL Server process CPU consumption.
2. Identify expensive queries using Query Store and DMVs.
3. Review execution plans.
4. Identify missing or inefficient indexes.
5. Check for parameter sniffing.
6. Review parallelism-related waits.
7. Check recent application or deployment changes.
8. Optimize problematic queries.
9. Monitor CPU after implementing changes.

Useful query:

```sql
SELECT TOP 10
    qs.total_worker_time / 1000 AS TotalCPU_ms,
    qs.execution_count,
    qs.total_worker_time /
        NULLIF(qs.execution_count, 0) / 1000 AS AvgCPU_ms,
    SUBSTRING(
        st.text,
        (qs.statement_start_offset / 2) + 1,
        (
            (
                CASE
                    WHEN qs.statement_end_offset = -1
                    THEN DATALENGTH(st.text)
                    ELSE qs.statement_end_offset
                END - qs.statement_start_offset
            ) / 2
        ) + 1
    ) AS QueryText
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
ORDER BY qs.total_worker_time DESC;
```

### **49. How do you perform SQL Server patching in a production environment?**

**Answer:**

I follow a controlled patching procedure:

**Pre-patching:**

1. Identify SQL Server version and current build.
2. Review Microsoft cumulative update or security update documentation.
3. Check application compatibility.
4. Validate backups.
5. Check HA/DR configuration.
6. Review available disk space.
7. Obtain change approval.

**Patching:**

1. Inform application and infrastructure teams.
2. Follow the approved maintenance window.
3. Patch the appropriate SQL Server nodes.
4. Follow the supported sequence for clustered or Availability Group environments.
5. Restart services when required.
6. Verify SQL Server build version.

**Post-patching:**

1. Validate SQL Server services.
2. Check databases and SQL Agent jobs.
3. Verify HA/DR synchronization.
4. Test application connectivity.
5. Review error logs.
6. Document patching results.

### **50. How do you perform daily SQL Server DBA health checks?**

**Answer:**

A production DBA should perform the following checks:

| No. | Health Check         | Purpose                                  |
| --- | -------------------- | ---------------------------------------- |
| 1   | SQL Server services  | Verify service availability              |
| 2   | Database status      | Identify offline or suspect databases    |
| 3   | Backup status        | Verify successful backups                |
| 4   | SQL Agent jobs       | Identify failed jobs                     |
| 5   | Disk space           | Prevent storage-related outages          |
| 6   | CPU utilization      | Identify resource pressure               |
| 7   | Memory utilization   | Identify memory pressure                 |
| 8   | Blocking sessions    | Identify query blocking                  |
| 9   | Deadlocks            | Identify transaction conflicts           |
| 10  | Always On status     | Verify replica synchronization           |
| 11  | Log file utilization | Identify transaction log pressure        |
| 12  | Error logs           | Identify SQL Server errors               |
| 13  | Database corruption  | Review integrity-check results           |
| 14  | Index fragmentation  | Identify maintenance requirements        |
| 15  | Replication status   | Verify replication health, if configured |

# **Additional: Important SQL Server DBA Commands to Remember**

These commands are frequently useful during technical interviews and production troubleshooting.

| Purpose                      | Command                                                |
| ---------------------------- | ------------------------------------------------------ |
| Check SQL Server version     | `SELECT @@VERSION;`                                    |
| Check database status        | `SELECT name, state_desc FROM sys.databases;`          |
| Check active sessions        | `EXEC sp_who2;`                                        |
| Check database size          | `EXEC sp_spaceused;`                                   |
| Check database integrity     | `DBCC CHECKDB;`                                        |
| Check database log space     | `DBCC SQLPERF(LOGSPACE);`                              |
| Check SQL Server error log   | `EXEC xp_readerrorlog;`                                |
| Check database files         | `SELECT * FROM sys.database_files;`                    |
| Check active requests        | `SELECT * FROM sys.dm_exec_requests;`                  |
| Check database compatibility | `SELECT name, compatibility_level FROM sys.databases;` |

# **Recommended Interview Preparation Priority**

For a 5-year SQL Server DBA position, I would prioritize these subjects in the following order:

**High-priority topics**

**Backup and Recovery**

Very high

Full, Differential, Log, PITR, Tail-Log and restore scenarios.

**Performance Tuning**

Very high

Execution plans, indexing, blocking, deadlocks, DMVs and wait statistics.

**Always On and DR**

Very high

AG, FCI, Log Shipping, failover and synchronization troubleshooting.

**Production Troubleshooting**

Very high

Database offline, log full, disk full, CPU high and service failures.

**Security and Maintenance**

High

Logins, permissions, TDE, SQL Agent, CHECKDB and index maintenance.

## **My recommendation**

Don't just memorize these 50 answers. For a 5-year DBA interview, you should be able to explain:

1. What the issue was.
2. How you identified the root cause.
3. Which DMV, command, or tool you used.
4. What corrective action you implemented.
5. How you verified the resolution.

**Real production troubleshooting experience is more valuable than memorizing definitions.**

I can also prepare a second set of **50 real-time SQL Server DBA scenario-based interview questions with detailed answers and troubleshooting SQL scripts**, which is particularly useful for 5-year experience interviews.
