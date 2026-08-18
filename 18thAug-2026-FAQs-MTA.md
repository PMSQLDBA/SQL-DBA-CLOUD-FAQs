Based on the **MTA Senior SQL Server Database Administrator JD**, below are **100 scenario-based interview FAQs with practical 4–5 point answers**.

I’m keeping them centered on what this JD is likely to test: **SQL Server administration, Azure Managed Instance, Always On, HA/DR, backup/recovery, performance tuning, migrations/upgrades, security, patching, troubleshooting, automation, infrastructure collaboration, documentation, and senior DBA decision-making**.

Your resume already supports many of these areas, including SQL Server 2000–2025, Azure MI, Always On AG, FCI, backup/recovery, performance tuning, security, PowerShell, and production support. 

# Total 300 Real-Time Scenario-Based SQL Server DBA Interview Questions & Answers

## 1. A production SQL Server suddenly becomes very slow. What will you do?

* First, I check whether the issue is **database-specific or server-wide** by reviewing CPU, memory, disk latency, connections, and SQL Server waits.
* I check active sessions using DMVs and tools such as `sp_whoisactive` to identify blocking, long-running queries, or abnormal workloads.
* I review execution plans, wait statistics, missing/inefficient indexes, statistics, and recent application or database changes.
* I avoid making an immediate configuration change without identifying the root cause because that can create another production issue.
* After stabilization, I document the root cause, corrective action, and preventive measures.

## 2. CPU utilization is 100% on SQL Server. How do you troubleshoot?

* I verify whether `sqlservr.exe` is actually consuming the CPU rather than another Windows process.
* I identify high-CPU queries using DMVs, Query Store where available, monitoring tools, and execution plans.
* I check for expensive scans, bad joins, excessive parallelism, stale statistics, parameter-sensitive plans, and inefficient indexes.
* I compare the current workload with the normal baseline and check whether a deployment or batch process recently started.
* I tune the responsible workload rather than simply adding CPU or restarting SQL Server.

## 3. SQL Server memory usage is very high. Is that automatically a problem?

* No. SQL Server is designed to use available memory for buffer cache and other internal components.
* I first check `max server memory` and confirm sufficient memory remains available for Windows and other applications.
* I examine memory pressure indicators rather than judging only by Task Manager.
* I review Page Life Expectancy, memory grants, RESOURCE_SEMAPHORE waits, buffer usage, and OS memory availability.
* I change memory configuration only when the evidence shows real memory pressure or incorrect configuration.

## 4. A user says the application is hanging. How would you check for blocking?

* I identify the blocked session and blocking session using DMVs, Extended Events, or `sp_whoisactive`.
* I examine the SQL statement, transaction state, lock type, wait resource, and how long the blocker has been running.
* I determine whether it is a normal long transaction, application issue, missing index, or improperly committed transaction.
* I do not kill the blocking session blindly because rollback could cause additional impact.
* For recurring blocking, I work with developers on transaction design, indexing, query optimization, and appropriate isolation levels.

## 5. How would you handle a production deadlock?

* I capture the **deadlock graph**, preferably using Extended Events.
* I identify the participating statements, objects, indexes, lock order, and selected deadlock victim.
* I determine why the sessions are acquiring incompatible resources in different sequences.
* Solutions can include indexing, shortening transactions, changing object access order, query changes, or application retry logic.
* I validate the fix under realistic concurrency and continue monitoring for recurrence.

## 6. A query that normally runs in 5 seconds suddenly takes 5 minutes. What do you check?

* I compare the current and previous execution plans.
* I check statistics changes, parameter values, blocking, index changes, data growth, and recent deployments.
* I investigate parameter sniffing or parameter-sensitive plan behavior when execution varies significantly by input.
* I review waits and actual execution statistics instead of assuming the query itself changed.
* I apply the least risky fix and verify that performance improves for different parameter values.

## 7. How do you troubleshoot parameter sniffing?

* I first confirm that different parameter values produce significantly different data distributions and optimal plans.
* I inspect cached and actual execution plans and compare estimated versus actual row counts.
* Depending on the situation, solutions can include query changes, `OPTION (RECOMPILE)`, `OPTIMIZE FOR`, stored procedure redesign, or Query Store plan management.
* I avoid clearing the entire plan cache because that impacts unrelated workloads.
* I test the solution against representative parameter values before production implementation.

## 8. An index is highly fragmented. Would you immediately rebuild it?

* No. Fragmentation percentage alone is not enough to justify a rebuild.
* I consider index size, page count, workload, scan patterns, storage performance, and maintenance window.
* Small indexes may not benefit significantly from rebuilding.
* Depending on fragmentation and workload, I may reorganize or rebuild the index.
* I also update or evaluate statistics and monitor whether the maintenance actually improves performance.

## 9. SQL Server transaction log suddenly becomes full. What do you do?

* I check the database recovery model and `log_reuse_wait_desc`.
* I determine whether the cause is an active transaction, missing log backups, replication/AG delay, or another log reuse issue.
* In FULL recovery, I verify that transaction log backups are running successfully.
* I resolve the underlying problem before increasing the log file.
* I avoid shrinking the transaction log as a routine solution because repeated shrink/growth creates unnecessary overhead.

## 10. A database data file is almost full. What is your approach?

* I check current file size, free space, autogrowth configuration, disk capacity, and historical growth.
* I identify whether growth is expected or caused by unusual activity.
* If necessary, I proactively increase the file to an appropriate size rather than relying on many small autogrowth events.
* I verify that storage has enough capacity for expected future growth.
* I establish monitoring and capacity-planning thresholds.

# Backup & Recovery

## 11. A user accidentally deleted critical production data. How would you recover it?

* First, I determine the exact database, tables, deletion time, and business recovery requirement.
* If point-in-time recovery is available, I restore the latest full backup, differential backup where applicable, and transaction logs to an alternate database.
* I recover to a point immediately before the deletion.
* I validate the required records with the application/business team and selectively recover them when appropriate.
* I document the incident and review controls to reduce future accidental deletion risk.

## 12. Production database is corrupted. What do you do?

* I first assess the scope using SQL Server error logs and `DBCC CHECKDB`.
* I protect existing evidence and determine whether the corruption affects allocated pages, indexes, or critical system structures.
* My preferred recovery method is restoring from a known-good backup when possible.
* Repair options are considered only after understanding potential data loss and obtaining appropriate approval.
* After recovery, I investigate storage, hardware, I/O, or environmental causes.

## 13. How do you design a backup strategy?

* I start with business-defined **RPO and RTO** rather than selecting backup frequency arbitrarily.
* For important production databases, I typically combine full, differential, and transaction log backups as appropriate.
* Backups are stored separately from the production database storage and protected according to security/retention requirements.
* I perform regular restore testing because a successful backup job does not guarantee recoverability.
* I monitor backup age, failures, duration, storage consumption, and restore readiness.

## 14. Backup job shows success. Does that guarantee recovery?

* No. A successful backup means SQL Server created the backup, not that the complete recovery process has been proven.
* I validate backup integrity and monitor backup job results.
* More importantly, I perform periodic restore testing.
* I validate database consistency after restore and confirm recovery procedures.
* For critical databases, restore testing should be part of the documented DR process.

## 15. Transaction log backups stopped overnight. What is your response?

* I identify the last successful backup and determine how much RPO exposure exists.
* I check SQL Agent job history, backup destination, permissions, disk capacity, and related errors.
* I resolve the underlying failure and restart the log backup chain correctly.
* I verify that the new log backups complete and that log space can be reused.
* I document the gap and escalate based on the application's recovery requirements.

## 16. A 5 TB database must be restored quickly. How would you reduce recovery time?

* I make sure backup architecture is designed around the required RTO before an outage occurs.
* I use appropriate backup compression, fast storage, and optimized backup/restore configuration.
* Depending on architecture, multiple backup files can improve throughput.
* HA/DR technologies may provide faster service recovery than waiting for a complete multi-terabyte restore.
* I regularly test restore duration so the business has realistic RTO expectations.

## 17. Someone asks you to shrink a production database every night. What would you say?

* I would first explain that routine shrinking is generally not good database maintenance.
* Shrinking creates file-system churn and can cause significant index fragmentation.
* If the database needs the space again, it will simply grow back.
* I would identify why the database grew and determine its correct steady-state size.
* Shrinking would normally be considered only after an unusual one-time removal of data where space genuinely needs to be returned.

## 18. How do you validate a disaster recovery backup?

* Restore it to a controlled environment.
* Run appropriate database consistency validation.
* Verify application-critical objects and data where required.
* Measure restore and recovery duration against RTO.
* Document the test results, issues, recovery sequence, and corrective actions.

## 19. A backup is taking twice as long as normal. What do you investigate?

* I compare database size and change rate with previous backup runs.
* I examine disk throughput, storage latency, CPU, compression overhead, and concurrent workload.
* I check whether another maintenance process is competing for I/O.
* I review backup destination performance and network throughput if backups go to remote storage.
* I establish the root cause before changing backup configuration.

## 20. How do you handle backup retention?

* I align retention with business, legal, regulatory, and DR requirements.
* Different backup types may require different retention periods.
* I automate cleanup carefully so required recovery chains are not accidentally removed.
* I monitor storage capacity and archive requirements.
* Retention policies and restore procedures should be documented and periodically reviewed.

# Always On / High Availability

## 21. Always On Availability Group shows NOT SYNCHRONIZING. What do you do?

* I check the AG dashboard and SQL Server error logs on both replicas.
* I verify endpoint connectivity, SQL Server service accounts, network communication, and replica health.
* I examine send and redo queues to understand whether data movement stopped or is simply delayed.
* I check for suspended databases, disk issues, resource pressure, or network problems.
* I resume data movement only after identifying why synchronization stopped.

## 22. Secondary replica has a very large redo queue. What does that indicate?

* It means log records have reached the secondary but are not being redone fast enough.
* I check disk latency and CPU/resource pressure on the secondary.
* I investigate heavy readable-secondary workloads if reads are enabled.
* I monitor redo rate against redo queue size to estimate catch-up time.
* I fix the underlying bottleneck before considering failover.

## 23. AG log send queue keeps growing. What do you investigate?

* A growing send queue means log records are accumulating before reaching the secondary.
* I investigate network latency/throughput and replica connectivity.
* I check resource pressure on both primary and secondary.
* I review whether the secondary is suspended or experiencing storage problems.
* I compare log generation rate with send rate to isolate the bottleneck.

## 24. Automatic AG failover did not happen. Why?

* I confirm that the replicas were configured for synchronous commit and automatic failover.
* I verify that the secondary was synchronized at the time of failure.
* I check WSFC quorum and cluster health.
* I review SQL Server and cluster logs for the exact failover decision.
* I fix configuration or infrastructure problems before relying on automatic failover again.

## 25. How would you perform a planned AG failover?

* Verify both replicas and databases are healthy and synchronized.
* Confirm application owners and change window.
* Check listener and connection configuration.
* Perform the planned failover and validate database state on the new primary.
* Test application connectivity and monitor queues/errors after failover.

## 26. How do you perform DR testing without impacting production?

* I start with an approved DR test plan and clearly defined scope.
* I validate secondary/DR readiness before the test.
* Depending on architecture, I use isolated restore testing or an approved failover exercise.
* I validate connectivity, data availability, jobs, security, and application dependencies.
* I document actual RTO/RPO results and any gaps discovered.

## 27. What is your approach when an AG secondary database becomes suspended?

* Determine why data movement was suspended.
* Review SQL Server error logs and AG health.
* Check storage, network, corruption, and resource conditions.
* Correct the underlying issue before resuming synchronization.
* Monitor send/redo queues after resuming to ensure recovery.

## 28. Synchronous AG is causing transaction latency. What would you investigate?

* I check network latency between replicas.
* I examine `HADR_SYNC_COMMIT` and related waits.
* I verify storage performance on the synchronous secondary.
* I determine whether the architecture meets the latency requirements necessary for synchronous commit.
* Any switch to asynchronous commit should be based on business RPO requirements and approved operational procedures.

## 29. What happens if the AG listener is unreachable but databases are healthy?

* I check listener DNS resolution and IP configuration.
* I verify cluster resources and listener state.
* I test network connectivity and port access.
* I confirm the application connection string uses the correct listener.
* I coordinate with Windows/network teams if the database layer itself is healthy.

## 30. How do you decide between synchronous and asynchronous AG?

* Synchronous commit is appropriate when low data loss is more important and network latency permits it.
* Asynchronous commit is normally better suited to geographically distant DR replicas.
* I use business RPO/RTO to drive the decision.
* I consider network latency, transaction performance, infrastructure, and failover requirements.
* I document the trade-off between performance and data protection.

# Azure / Azure Managed Instance

## 31. How would you approach migrating SQL Server to Azure Managed Instance?

* I first assess database compatibility, size, dependencies, SQL Agent jobs, logins, linked servers, and application connectivity.
* I identify the migration approach that meets the downtime requirement.
* I prepare Azure networking, security, storage, and Managed Instance configuration.
* I perform test migrations and validate performance, security, and application functionality.
* Production cutover includes rollback planning and post-migration monitoring.

## 32. Application cannot connect to Azure SQL Managed Instance. What do you check?

* I validate the connection string, DNS resolution, and authentication method.
* I check VNet/subnet connectivity, NSGs, routing, and relevant network rules.
* I verify login/user configuration and permissions.
* I confirm Managed Instance availability and review errors/monitoring.
* I isolate whether the failure is network, authentication, configuration, or application related.

## 33. Azure MI performance suddenly degrades. How would you troubleshoot?

* I determine whether the issue affects one query, one database, or the entire instance.
* I check CPU, I/O, waits, blocking, query execution plans, and resource utilization.
* I review recent deployments, configuration changes, and workload increases.
* I identify inefficient queries/indexes before assuming additional compute is required.
* I monitor after remediation to confirm performance has returned to baseline.

## 34. What should be checked before moving an on-prem database to Azure?

* Database and feature compatibility.
* Application dependencies and connectivity requirements.
* Security, identity, networking, and encryption requirements.
* Database size, performance baseline, RPO/RTO, and migration downtime.
* Backup, rollback, validation, and post-migration monitoring plans.

## 35. How would you secure an Azure-hosted SQL environment?

* Apply least-privilege access and role-based security.
* Protect data in transit and at rest using supported encryption capabilities.
* Restrict network access through properly designed Azure networking/security controls.
* Enable auditing and monitoring appropriate to organizational requirements.
* Regularly review privileged access, security findings, and configuration changes.

## 36. Azure migration works technically, but application response time is poor. What next?

* Compare post-migration metrics with the on-prem baseline.
* Check application-to-database network latency.
* Analyze query plans, waits, storage behavior, and resource consumption.
* Determine whether the new environment exposes previously hidden query/index problems.
* Tune the workload and platform based on evidence instead of immediately scaling resources.

## 37. What is your rollback strategy for a cloud migration?

* Define rollback criteria before starting the migration.
* Preserve the original production environment until cutover validation is complete.
* Maintain synchronization or a recoverable data path appropriate to the migration method.
* Document who makes the rollback decision and how applications will reconnect.
* Test rollback procedures before the actual production migration where possible.

## 38. How would you monitor Azure SQL Managed Instance?

* Monitor resource utilization and database performance trends.
* Track blocking, waits, long-running queries, and query regressions.
* Monitor storage consumption and growth.
* Configure alerts for conditions requiring operational action.
* Maintain baselines so abnormal behavior can be identified quickly.

## 39. How would you manage Azure storage used for database backups?

* Define secure storage accounts/containers and access controls.
* Use encryption and least-privilege permissions.
* Establish retention and lifecycle policies.
* Monitor capacity, access, and backup failures.
* Periodically test restoration from stored backups.

## 40. How do you approach Azure security fundamentals as a DBA?

* Protect identity first using least privilege.
* Restrict network access to required systems.
* Encrypt sensitive data and connections.
* Enable auditing, monitoring, and security logging.
* Regularly review access and configuration against organizational security standards.

# Installation, Upgrade, Migration & Patching

## 41. How do you plan a SQL Server installation?

* Gather application, capacity, HA/DR, security, and performance requirements.
* Validate Windows, storage, service accounts, networking, and prerequisites.
* Design instance configuration, file locations, TempDB, memory, and security settings.
* Install required SQL Server components and apply approved updates.
* Validate connectivity, backups, monitoring, jobs, security, and documentation.

## 42. How would you perform a SQL Server version upgrade?

* Run compatibility and dependency assessments.
* Review deprecated/discontinued features and application compatibility.
* Take validated backups and prepare a rollback plan.
* Test the upgrade in a lower environment before production.
* After upgrade, validate databases, jobs, applications, performance, and compatibility settings.

## 43. In-place upgrade or side-by-side migration—which do you prefer?

* I decide based on downtime, rollback, server architecture, and business requirements.
* Side-by-side migration generally provides cleaner rollback and testing options.
* In-place upgrades may be appropriate in some controlled environments but provide less rollback flexibility.
* I test application compatibility regardless of method.
* The final decision should be documented as part of the change plan.

## 44. How do you patch a critical production SQL Server?

* Review the patch, known issues, prerequisites, and organizational approval requirements.
* Confirm backups and HA/DR readiness before maintenance.
* Coordinate with application and infrastructure teams.
* Patch according to the architecture—for HA systems, this can involve secondary nodes/replicas first where appropriate.
* Validate SQL Server services, databases, jobs, HA state, and application connectivity afterward.

## 45. A SQL Server service fails to start after patching. What do you check?

* SQL Server error log and Windows Event Viewer.
* Service account status and permissions.
* Startup parameters and database file accessibility.
* Storage, cluster, and dependent service status.
* Recent patch/configuration changes and approved rollback options.

## 46. How do you migrate SQL Agent jobs and logins?

* Inventory jobs, schedules, operators, alerts, proxies, credentials, and dependencies.
* Script or migrate required SQL Agent objects.
* Preserve login SIDs where necessary to prevent orphaned users.
* Validate permissions and job ownership on the destination.
* Test each critical job after migration.

## 47. Database compatibility level wasn't changed after an upgrade. Why?

* Engine upgrade and database compatibility level are separate decisions.
* Keeping the previous compatibility level can reduce immediate application behavior changes.
* I first test the application and query workload on the newer compatibility level.
* I monitor execution plans and regressions during testing.
* I change compatibility level only through a controlled and validated process.

## 48. How do you minimize downtime during a database migration?

* Select a migration method based on database size and allowable downtime.
* Pre-stage data and synchronize changes where supported.
* Perform multiple test migrations to establish realistic timing.
* Keep final cutover steps short and clearly documented.
* Prepare and test rollback procedures.

## 49. What validations do you perform after migration?

* Validate database status and consistency.
* Confirm users, logins, permissions, jobs, and dependencies.
* Test application connectivity and critical transactions.
* Compare performance and row/object validation where required.
* Monitor errors, blocking, jobs, storage, and resource utilization closely after cutover.

## 50. How would you migrate a database with very limited downtime?

* Establish the permitted RPO/RTO and outage window first.
* Select a technology that allows the destination to remain close to synchronized before cutover.
* Test synchronization and cutover repeatedly before production.
* During cutover, stop or control writes, complete final synchronization, and redirect applications.
* Keep a clear rollback path until business validation is complete.

# Security & Compliance

## 51. A developer asks for sysadmin access in production. What do you do?

* I do not grant sysadmin simply for convenience.
* I ask what specific activities the developer needs to perform.
* I provide the minimum permissions required for those tasks.
* Elevated access should follow the organization's approval/PAM process.
* Access should be auditable and periodically reviewed.

## 52. How do you implement least privilege?

* Identify what each account actually needs.
* Prefer role-based permissions rather than individual broad grants.
* Separate administrative, application, and service identities.
* Review permissions periodically and remove unnecessary privileges.
* Audit privileged activities according to security requirements.

## 53. How would you audit database access?

* Enable appropriate SQL Server auditing capabilities.
* Capture important login, permission, schema, and privileged activities.
* Protect audit records against unauthorized modification.
* Establish retention based on compliance requirements.
* Review alerts/reports and provide evidence for audits when required.

## 54. What would you do if you discovered an unknown sysadmin login?

* Verify whether the login is authorized before changing anything.
* Review creation/modification history and recent activity.
* Escalate through the security/incident process if it is suspicious.
* Disable or remove access only through approved incident procedures where appropriate.
* Review other privileged accounts to determine whether the issue is isolated.

## 55. How do you secure SQL Server backups?

* Restrict access to backup locations.
* Use encryption where required.
* Protect service accounts and credentials.
* Secure backup copies stored off-server/cloud.
* Test recovery while maintaining the same security controls.

## 56. What is your approach to database encryption?

* Determine the data classification and regulatory requirements.
* Select appropriate encryption for data at rest and in transit.
* Protect encryption keys and certificates.
* Understand operational effects on backups, restore, HA, and disaster recovery.
* Document key recovery procedures so encrypted databases remain recoverable.

## 57. How do you manage service accounts?

* Use dedicated approved service identities.
* Apply minimum required privileges.
* Avoid unnecessary interactive use.
* Coordinate password/credential rotation with service dependencies.
* Audit service account privileges and usage periodically.

## 58. How do you handle an audit request for database evidence?

* Understand exactly what control and period the auditor is requesting.
* Collect evidence from approved systems and database audit sources.
* Maintain traceability so evidence can be independently understood.
* Avoid altering raw evidence.
* Document remediation for identified gaps and track them through completion.

## 59. How do you secure sensitive production data in lower environments?

* Avoid copying sensitive production data without controls.
* Use masking or approved de-identification where required.
* Restrict access to non-production databases.
* Apply appropriate security even when the environment is not production.
* Ensure refresh processes follow organizational data-protection policies.

## 60. How do you respond to repeated failed login attempts?

* Identify the login name, source, timing, and affected server.
* Determine whether it is a misconfigured application/service or potentially malicious activity.
* Coordinate with application/security teams.
* Avoid disabling an account blindly if doing so could cause a production outage.
* Correct the cause and monitor for further attempts.

# Performance Tuning

## 61. What is your process for tuning a slow query?

* Capture the query and actual execution plan.
* Review waits and runtime statistics.
* Check indexes, statistics, predicates, joins, estimates, and scans.
* Test improvements in a non-production environment where possible.
* Compare before-and-after execution time, reads, CPU, and plan behavior.

## 62. Estimated rows and actual rows are very different. What does that tell you?

* It indicates a cardinality estimation problem may exist.
* I check statistics freshness and data distribution.
* I examine predicates, parameter values, implicit conversions, and query structure.
* Bad estimates can lead to poor join strategies and memory grants.
* I fix the underlying estimation problem rather than forcing a plan without understanding it.

## 63. How do you troubleshoot high PAGEIOLATCH waits?

* Confirm that PAGEIOLATCH is a significant workload wait rather than just looking at a single snapshot.
* Check storage read latency.
* Identify queries generating large physical reads.
* Review buffer cache pressure, indexing, and scan-heavy execution plans.
* Determine whether the root cause is query design, memory pressure, storage, or a combination.

## 64. What do high WRITELOG waits indicate?

* Transactions are waiting for transaction log flushes.
* I check transaction log disk latency.
* I examine transaction size and frequency.
* I look for excessive commits or unusually heavy log generation.
* I coordinate storage or application changes based on the identified bottleneck.

## 65. How do you troubleshoot TempDB contention?

* Confirm the relevant TempDB waits and workload.
* Check TempDB file configuration and growth.
* Identify workloads heavily using temporary objects, sorts, spills, or version store.
* Review query execution plans for excessive spills.
* Correct both infrastructure/configuration issues and workload causes.

## 66. SQL Server is generating excessive I/O. What do you do?

* Identify databases and queries responsible for the reads/writes.
* Review execution plans for large scans and inefficient access paths.
* Check index design and query predicates.
* Examine memory pressure that may be increasing physical reads.
* Work with storage teams if SQL workload is healthy but storage latency remains unacceptable.

## 67. How do you handle stale statistics?

* Identify whether stale or inaccurate statistics are affecting execution plans.
* Update targeted statistics when appropriate.
* Review automatic statistics settings.
* Avoid unnecessary blanket updates on very large environments without considering maintenance impact.
* Monitor query plans after the update.

## 68. A query performs well in SSMS but slowly from the application. Why?

* Compare connection/session settings.
* Compare actual parameter values and cached plans.
* Check application transaction behavior and blocking.
* Review network/application latency separately from SQL execution time.
* Capture the actual application workload rather than relying only on manual SSMS testing.

## 69. What do you look for in an execution plan?

* Expensive scans and joins.
* Estimated versus actual row differences.
* Key lookups and index usage.
* Sort/hash spills, warnings, and memory behavior.
* Join strategy, predicates, implicit conversions, and opportunities for better indexing/query design.

## 70. How do you establish a database performance baseline?

* Capture normal CPU, memory, I/O, and SQL waits.
* Track transaction/query throughput.
* Record important query execution statistics.
* Track database/file growth and job duration.
* Compare incidents against the baseline rather than guessing what "normal" should be.

# Troubleshooting & Production Support

## 71. SQL Server is completely unavailable. What is your first response?

* Confirm the scope and business impact.
* Check host/VM availability and SQL Server services.
* Review SQL Server and Windows logs.
* Check storage, network, cluster/AG, and recent changes.
* Restore service using the safest available recovery/failover path while communicating incident status.

## 72. Database is in SUSPECT state. What do you do?

* Do not immediately run repair commands.
* Review SQL Server error logs to identify the underlying reason.
* Check storage availability and database file accessibility.
* Assess backup/recovery options and database consistency.
* Prefer recovery from known-good backups over potentially destructive repair options when possible.

## 73. Database is stuck in RECOVERY PENDING. What do you check?

* Review the SQL Server error log.
* Verify data/log file paths and permissions.
* Check disk capacity and storage availability.
* Determine whether SQL Server can access required database resources.
* Correct the infrastructure issue and then validate database recovery.

## 74. A database remains in RESTORING state. Is that an error?

* Not necessarily.
* It may have been intentionally restored using `NORECOVERY` because additional backups must be applied.
* I check restore history and the recovery plan.
* If no additional backups are needed, the database can be recovered appropriately.
* I confirm the recovery sequence before taking action.

## 75. SQL Agent jobs suddenly stop running. What do you check?

* SQL Server Agent service status.
* Job history and error messages.
* Job owner, proxy, credential, and permissions.
* Schedule status and recent changes.
* Dependencies such as storage, network paths, external systems, and database availability.

## 76. Disk space is critically low at 2 AM. What do you do?

* Identify which files are consuming the space.
* Check database/log growth, backups, dumps, traces, and temporary files.
* Determine whether safe cleanup or additional capacity is the correct immediate response.
* Avoid deleting database-related files manually.
* Stabilize the server, then perform root-cause analysis and improve monitoring/capacity planning.

## 77. SQL Server error log is growing excessively. What do you investigate?

* Identify repeated errors or informational messages causing growth.
* Fix the source rather than only recycling the log.
* Review SQL Agent and Windows logs for related symptoms.
* Configure reasonable error-log cycling/retention.
* Implement alerting if the repeated message indicates an operational problem.

## 78. Application reports intermittent connection failures. What do you check?

* Correlate application failure timestamps with SQL Server logs.
* Check listener/DNS/network connectivity and authentication.
* Review connection pool behavior and timeout settings with the application team.
* Check failovers, resource saturation, and connection limits.
* Use monitoring evidence to determine which layer is responsible.

## 79. Database goes offline unexpectedly. What would you investigate?

* SQL Server error log and Windows events.
* Administrative actions/change history.
* Storage or file-access issues.
* HA/cluster events.
* Security/audit records to determine who or what initiated the state change.

## 80. You receive multiple production alerts simultaneously. How do you prioritize?

* Start with business impact and service criticality.
* Identify whether multiple alerts originate from one common failure.
* Address availability/data-protection risks before lower-priority warnings.
* Communicate ownership and status to incident stakeholders.
* After stabilization, perform RCA rather than treating every alert as an unrelated event.

# Automation, Scripting & Operations

## 81. What DBA tasks would you automate?

* Database health checks.
* Backup and job monitoring.
* Disk-space and database-growth monitoring.
* Routine maintenance and reporting.
* Repetitive operational tasks where automation reduces manual errors.

Your resume specifically shows PowerShell automation for BCP/ETL and operational DBA work. 

## 82. How would you automate SQL Server health checks?

* Collect key instance/database health metrics.
* Check database status, backups, jobs, disk space, and HA status.
* Capture blocking and critical performance conditions.
* Generate actionable alerts rather than excessive noise.
* Store historical information where trend analysis is useful.

## 83. How do you avoid automation becoming dangerous?

* Validate inputs and scope before executing changes.
* Include logging and clear error handling.
* Test scripts outside production.
* Use least-privilege service identities.
* For destructive/high-risk operations, include approval or safety controls.

## 84. A PowerShell automation script suddenly fails. How do you troubleshoot?

* Review the exact error and script logs.
* Check credentials, permissions, modules, and environmental changes.
* Validate SQL/network connectivity.
* Reproduce the failing step manually when safe.
* Fix the root cause and improve error handling if the failure mode was not previously captured.

## 85. How do you automate patching safely?

* Inventory servers and approved patch levels.
* Coordinate maintenance windows and dependencies.
* Validate backups and HA before patching.
* Patch in the correct sequence for clustered/HA environments.
* Automate post-patch validation and produce an audit trail.

# Infrastructure & Collaboration

## 86. Storage team says SQL Server is causing high disk latency. How do you respond?

* I collect SQL-side I/O metrics rather than immediately disputing the conclusion.
* Identify databases/files and queries generating the workload.
* Compare SQL file latency with storage metrics.
* Determine whether workload tuning can reduce unnecessary I/O.
* Work jointly with storage engineers on evidence from both layers.

## 87. Network team says the database is the issue; DBA says network. How do you resolve it?

* Establish timestamps for the actual failures.
* Collect database wait/connectivity information.
* Collect network latency, packet loss, and connection evidence from the network team.
* Reproduce the issue where possible.
* Use correlated evidence to isolate the failing layer rather than assigning blame.

## 88. Application team deploys a change and database performance drops. What do you do?

* Correlate degradation with deployment timing.
* Identify changed queries, procedures, schema, or workload patterns.
* Compare execution plans and performance before/after deployment.
* If impact is severe, use the approved rollback/remediation process.
* Work with developers on a permanent optimized solution.

## 89. How do you support developers without giving excessive production access?

* Provide controlled lower environments for development/testing.
* Use least-privilege production permissions.
* Assist with execution plans and query tuning.
* Use approved deployment/change processes.
* Provide required diagnostics without unnecessarily exposing sensitive production access.

## 90. How do you provide technical direction to junior DBAs?

* Explain both the procedure and the reason behind it.
* Use documented runbooks and standards.
* Review high-risk changes before implementation.
* Let junior DBAs handle appropriate tasks while providing oversight.
* Review incidents afterward to turn operational issues into learning opportunities.

# Documentation, Architecture & Senior DBA Scenarios

## 91. What documentation should a senior DBA maintain?

* Installation/configuration standards.
* Backup/recovery and DR procedures.
* HA/failover procedures.
* Security/access standards.
* Troubleshooting, maintenance, migration, and operational runbooks.

## 92. How do you design database standards for a large organization like MTA?

* Start with availability, security, performance, and compliance requirements.
* Define standard SQL versions/configurations and supported architectures.
* Establish naming, backup, security, monitoring, and maintenance standards.
* Include HA/DR and capacity-planning requirements.
* Review standards periodically as Microsoft SQL Server and Azure technologies evolve.

## 93. Management asks whether a new database technology should be adopted. How do you evaluate it?

* Identify the business problem the technology is intended to solve.
* Evaluate compatibility with current infrastructure/applications.
* Review security, supportability, HA/DR, monitoring, and operational requirements.
* Perform a proof of concept using representative workloads.
* Document benefits, risks, costs, migration effort, and operational impact.

## 94. How do you handle a production change as a senior DBA?

* Prepare implementation, validation, and rollback plans.
* Assess dependencies and risks.
* Obtain required change/CAB approvals.
* Execute within the approved window while monitoring the system.
* Complete post-change validation and documentation.

## 95. How do you approach root cause analysis after an outage?

* Build an accurate incident timeline.
* Gather logs, alerts, metrics, and change records.
* Identify the technical root cause rather than only the visible symptom.
* Document corrective and preventive actions with owners.
* Improve monitoring, automation, architecture, or procedures to prevent recurrence.

## 96. Business wants zero downtime. How would you respond?

* First, I translate "zero downtime" into measurable availability, RPO, and RTO requirements.
* I explain that availability depends on the entire architecture, not only SQL Server.
* I design appropriate HA using technologies such as Always On/FCI where requirements justify them.
* I address application connectivity, networking, storage, backups, and DR as part of the design.
* I regularly test failover because an HA architecture that has never been tested cannot be safely assumed to work.

## 97. How would you take ownership of an unfamiliar SQL Server environment?

* Inventory servers, instances, databases, versions, and dependencies.
* Review backups, HA/DR, security, monitoring, jobs, and maintenance.
* Identify unsupported versions and critical risks.
* Establish performance and capacity baselines.
* Prioritize remediation based on business impact instead of changing everything immediately.

## 98. How would you prepare SQL Server infrastructure for future growth?

* Analyze historical database and transaction growth.
* Review CPU, memory, storage, and I/O trends.
* Forecast capacity using expected business/application growth.
* Review architecture for scaling and HA requirements.
* Create capacity thresholds so upgrades happen proactively rather than during an incident.

## 99. How do you handle an issue you cannot solve immediately?

* Protect production stability and data first.
* Gather complete diagnostic evidence before making risky changes.
* Engage the appropriate Microsoft, infrastructure, network, storage, or application specialists.
* Keep stakeholders informed about impact, investigation, and workaround status.
* After resolution, document the solution so the same issue can be handled faster next time.

## 100. Why are you a strong fit for this MTA Senior SQL Server DBA role?

A strong answer based on your resume would be:

* I bring **15 years of SQL Server DBA experience**, supporting highly available and mission-critical enterprise environments. 
* My core experience includes **SQL Server installation and administration, Always On Availability Groups, FCI, backup/recovery, migrations, security, troubleshooting, and performance tuning**, which aligns closely with this position. 
* I have hands-on cloud experience with **Azure SQL Database, Azure Managed Instance, Azure VMs, and hybrid environments**, along with AWS database platforms. 
* I have worked on production troubleshooting, upgrades, patching, HA/DR, automation, documentation, security, and collaboration with application and infrastructure teams across enterprise environments. Your recent experience also includes security auditing, performance tuning, backup/recovery testing, and application-team support. 
* I also hold **Microsoft Azure Fundamentals (AZ-900)** and **Azure Database Administrator Associate (DP-300)** certifications, which align well with the JD's preference for Microsoft technology certifications. 

For the actual interview, keep this answer to roughly **60–90 seconds** and then allow the interviewer to drill into individual projects.


Absolutely. Below are **100 additional real-time scenario-based FAQs focused specifically on Azure SQL Managed Instance (Azure MI)**, written in the same interview style.

These go beyond the exact wording of the JD and are intended as **technical interview preparation** for the MTA role, especially because the JD explicitly calls for **expert knowledge of Azure, SQL Managed Instance, Azure Storage Account, Azure security fundamentals, migrations, performance tuning, HA, backup/recovery, troubleshooting, and database administration**.

# Azure SQL Managed Instance — 100 Scenario-Based FAQs

## 101. What is Azure SQL Managed Instance, and why would an organization choose it?

* Azure SQL Managed Instance is a fully managed SQL Server-compatible database service in Azure.
* It provides high SQL Server feature compatibility, making it useful for migrating traditional SQL Server workloads.
* Microsoft manages infrastructure-level operations such as platform patching, backups, and service availability.
* It supports features such as SQL Agent, cross-database queries, native SQL Server capabilities, and private networking.
* It is commonly chosen when an organization wants SQL Server compatibility without managing Windows and SQL Server infrastructure directly.

---

## 102. You need to migrate an on-prem SQL Server to Azure MI. What is your first step?

* First, I inventory databases, SQL Agent jobs, linked servers, logins, CLR objects, and external dependencies.
* I assess database compatibility and unsupported or partially supported features.
* I capture current CPU, memory, storage, IOPS, workload, and performance baselines.
* I review application connectivity, authentication, networking, RPO, RTO, and acceptable downtime.
* Based on these findings, I select the migration approach and appropriate Azure MI configuration.

---

## 103. How would you assess whether a database is suitable for Azure MI?

* Review SQL Server version and database compatibility.
* Identify dependencies such as linked servers, SQL Agent jobs, Service Broker, CLR, SSIS, and external file access.
* Analyze database size, growth, workload, CPU, and I/O patterns.
* Validate application connection requirements and authentication.
* Run migration assessment tools and resolve blocking issues before production migration.

---

## 104. The application cannot connect to Azure MI after migration. What do you check?

* Verify the Azure MI endpoint and application connection string.
* Check DNS resolution and network connectivity from the application server.
* Validate VNet, subnet, NSG, routing, firewall, and private connectivity.
* Verify SQL login or Entra-based authentication configuration.
* Check SQL error logs and application-side error messages to isolate authentication versus networking.

---

## 105. How is Azure MI networking different from traditional SQL Server?

* Azure MI is deployed inside a dedicated Azure virtual network subnet.
* Connectivity is normally private rather than exposing the database directly to the public internet.
* Routing, DNS, NSGs, peering, VPN, or ExpressRoute can affect connectivity.
* Applications must have network reachability to the managed instance subnet.
* As a DBA, I collaborate closely with Azure network teams because many connection issues are infrastructure-related.

---

## 106. Azure MI is reachable from one server but not another. How do you troubleshoot?

* Compare DNS resolution from both systems.
* Test network paths, routing, and port connectivity.
* Review NSG rules and subnet restrictions.
* Compare VNet peering, VPN, or ExpressRoute routes.
* If authentication is reached successfully from one system, I focus on network differences between the two source machines.

---

## 107. How would you troubleshoot high CPU on Azure MI?

* Identify whether the CPU increase is caused by one database or the whole instance workload.
* Find CPU-intensive queries using DMVs, Query Store, and performance monitoring.
* Review execution plans, indexing, statistics, parameter issues, and workload changes.
* Compare current utilization with normal baselines.
* Tune inefficient workload before considering increasing compute resources.

---

## 108. Azure MI CPU is constantly above 90%. Would you scale immediately?

* Not immediately.
* I first identify whether the usage is legitimate workload growth or inefficient SQL.
* I check high CPU queries, blocking, parallelism, statistics, indexes, and recent releases.
* If SQL is already optimized and business workload has genuinely grown, scaling may be appropriate.
* I validate performance after scaling and continue capacity monitoring.

---

## 109. How do you troubleshoot memory pressure on Azure MI?

* Review SQL Server memory-related waits and memory grants.
* Identify queries requesting excessive memory.
* Look for sorts, hashes, spills, and poor cardinality estimates.
* Check whether workload growth has exceeded the configured service capacity.
* Tune queries first, then consider scaling if sustained demand justifies it.

---

## 110. A query performs well on-premises but poorly after moving to Azure MI. What do you check?

* Compare execution plans between source and Azure MI.
* Check database compatibility level and optimizer behavior.
* Review statistics and index state after migration.
* Compare resource capacity and storage latency.
* Check application-to-database network latency because cloud migration can expose network-sensitive workloads.

---

# Azure MI Performance

## 111. How do you establish a performance baseline before an Azure MI migration?

* Capture CPU and workload utilization over representative business periods.
* Record database I/O, storage growth, and peak throughput.
* Identify top queries by CPU, duration, reads, and execution count.
* Capture SQL wait statistics and blocking patterns.
* Use this data to size Azure MI and compare performance after migration.

---

## 112. What would you monitor after an Azure MI cutover?

* CPU and resource utilization.
* Query duration and execution-plan regressions.
* Blocking and deadlocks.
* Storage usage and database growth.
* Application connectivity, job failures, and business transaction performance.

---

## 113. How do you troubleshoot slow queries in Azure MI?

* Capture the query and actual execution plan.
* Review Query Store and relevant DMVs.
* Check indexes, statistics, cardinality estimates, and predicates.
* Review blocking, waits, and memory grant issues.
* Compare performance against the pre-migration baseline when available.

---

## 114. What role does Query Store play in Azure MI?

* Query Store keeps historical query execution and plan information.
* It helps identify regressions after migrations, deployments, or compatibility changes.
* I can compare previous and current execution plans.
* It helps identify top resource-consuming queries.
* Where appropriate, plan forcing can provide short-term stabilization while the underlying issue is addressed.

---

## 115. A query suddenly changed execution plans on Azure MI. How do you respond?

* Check Query Store for the previous and new plans.
* Compare execution statistics and resource usage.
* Determine whether statistics, parameter values, data growth, or schema changes triggered the new plan.
* Temporarily stabilize the query if business impact is high.
* Implement a permanent query/index/statistics solution after root cause analysis.

---

## 116. How do you handle parameter-sensitive query behavior in Azure MI?

* Confirm that performance varies significantly with parameter values.
* Compare execution plans and cardinality estimates.
* Review Query Store history.
* Consider application/query changes or optimizer-supported mechanisms depending on the database version and compatibility level.
* Avoid clearing the entire plan cache as a routine fix.

---

## 117. How do you troubleshoot excessive I/O in Azure MI?

* Identify high-read and high-write databases and queries.
* Review execution plans for scans and inefficient indexing.
* Check tempdb-intensive operations.
* Review large maintenance or ETL operations.
* Optimize workload before assuming that additional service capacity is required.

---

## 118. Azure MI performance is slow only during nightly ETL. What do you do?

* Identify which ETL processes overlap.
* Measure CPU, I/O, transaction log activity, blocking, and waits.
* Check whether ETL queries are causing large scans, sorts, or index maintenance contention.
* Stagger workloads where practical.
* Tune ETL queries and batch sizes to reduce peak resource consumption.

---

## 119. How would you investigate blocking on Azure MI?

* Identify blocking chains using DMVs or `sp_whoisactive`.
* Find the head blocker and its open transaction.
* Determine the objects, queries, and lock types involved.
* Work with application teams on transaction duration, indexing, and query behavior.
* Kill a session only when necessary and after understanding rollback impact.

---

## 120. What would you do about frequent deadlocks on Azure MI?

* Capture deadlock graphs.
* Identify involved queries and resource access order.
* Review indexes and transaction design.
* Reduce transaction duration and ensure consistent object-access patterns.
* Implement appropriate application retry logic for deadlock victims.

---

# Migration Scenarios

## 121. What migration methods would you consider for Azure MI?

* I choose based on database size and acceptable downtime.
* Online or near-online migration is preferred when downtime must be minimized.
* Backup/restore-based approaches may suit workloads with acceptable maintenance windows.
* I validate feature compatibility before selecting the method.
* Every migration plan includes testing and rollback.

---

## 122. How do you plan a low-downtime migration to Azure MI?

* Perform an initial migration or seed.
* Keep source and destination synchronized using a supported migration method.
* Validate Azure MI before final cutover.
* Stop or control source-side writes during the final sync.
* Redirect applications and monitor closely after cutover.

---

## 123. What should a migration rollback plan include?

* Clear rollback criteria.
* Original SQL Server environment kept available until validation completes.
* A method to address data generated after cutover.
* Application connection rollback steps.
* Named owners and decision points for executing rollback.

---

## 124. You discover a migration blocker one day before cutover. What do you do?

* Determine whether it affects production functionality.
* Avoid forcing the migration just to meet the planned date.
* Evaluate whether the feature can be redesigned safely.
* Communicate the risk to stakeholders.
* Reschedule cutover if the blocker cannot be safely resolved.

---

## 125. How do you migrate SQL logins to Azure MI?

* Inventory all required SQL logins.
* Script logins with their original SIDs where appropriate.
* Recreate required permissions and server/database roles.
* Validate database user mapping.
* Test application authentication before cutover.

---

## 126. Why is preserving SQL login SID important during migration?

* Database users are associated with login SIDs.
* Recreating a login with a different SID can create orphaned database users.
* Preserving the SID maintains login-to-user mapping.
* This reduces post-migration authentication problems.
* I still validate permissions after migration.

---

## 127. How do you handle SQL Agent jobs during Azure MI migration?

* Inventory jobs, schedules, operators, credentials, and dependencies.
* Identify jobs that reference local paths or external resources.
* Script and recreate supported jobs on Azure MI.
* Modify jobs requiring architecture changes.
* Test critical jobs before and after cutover.

---

## 128. A SQL Agent job uses a local Windows file path. What happens during Azure MI migration?

* I identify this as an external dependency during assessment.
* Azure MI does not behave like a traditional Windows SQL Server host with unrestricted local file-system access.
* I redesign the workflow using supported Azure storage or application mechanisms.
* I test the modified job before production migration.
* I document the architectural change for operations teams.

---

## 129. How would you handle linked servers during migration?

* Inventory all linked servers and their dependencies.
* Verify whether each configuration is supported from Azure MI.
* Test connectivity, DNS, routing, authentication, and permissions.
* Redesign unsupported external integrations where necessary.
* Validate dependent jobs and procedures before production cutover.

---

## 130. How do you validate data after Azure MI migration?

* Validate database objects and expected database state.
* Compare critical row counts/checks where business requirements demand it.
* Test stored procedures and application transactions.
* Confirm login, permission, and SQL Agent functionality.
* Obtain application/business validation before declaring migration complete.

---

# Backup & Restore

## 131. Who manages backups for Azure MI?

* Azure provides automated managed backups for the platform.
* As DBA, I still understand backup retention and recovery requirements.
* I ensure business RPO/RTO aligns with service capabilities.
* I validate recovery procedures.
* Application-specific export or long-term retention requirements may need additional design.

---

## 132. Do managed backups remove the DBA's recovery responsibilities?

* No.
* Microsoft manages backup infrastructure, but the DBA still owns business recovery planning.
* I must understand restore options and recovery timing.
* I coordinate RPO/RTO requirements with application owners.
* Recovery testing and documentation remain critical operational responsibilities.

---

## 133. How would you respond to accidental data deletion in Azure MI?

* Identify the exact time and scope of deletion.
* Determine available point-in-time recovery options.
* Restore to an alternate database or managed instance when required.
* Validate and recover the required data.
* Review security or application controls to prevent recurrence.

---

## 134. What is point-in-time restore?

* It allows restoring a database to a previous point within the supported backup retention period.
* It is useful for logical problems such as accidental deletes or bad deployments.
* I identify a recovery time immediately before the unwanted change.
* I restore and validate the database.
* Application teams confirm recovered data before business use.

---

## 135. How do you design recovery strategy for critical Azure MI databases?

* Define RPO and RTO with business owners.
* Understand Azure MI backup and restore capabilities.
* Design DR for regional failures where required.
* Document application reconnection procedures.
* Test recovery scenarios periodically.

---

## 136. A database was dropped accidentally. What would you do?

* Confirm when the database was dropped.
* Check available restore capabilities.
* Restore the database to an appropriate point.
* Validate security and application connectivity.
* Document the incident and implement controls to reduce accidental drops.

---

## 137. How do you ensure backups meet compliance requirements?

* Map retention to business/regulatory requirements.
* Confirm encryption and access protection.
* Restrict who can initiate restores or access recovered data.
* Maintain audit trails.
* Validate that retention and restore processes match documented policy.

---

## 138. Why is restore testing important in a managed service?

* Managed backups do not validate application-level recovery requirements.
* Restore testing provides realistic recovery duration.
* It confirms operational procedures.
* It identifies application dependencies.
* It provides evidence that RTO expectations are achievable.

---

## 139. What would you do if restore time exceeds business RTO?

* Document the measured restore duration.
* Identify whether database size or architecture is the limiting factor.
* Evaluate DR or alternative availability designs.
* Discuss revised architecture with stakeholders.
* Do not claim an RTO that has not been demonstrated.

---

## 140. How would you recover only a small amount of accidentally changed data?

* Restore the database to an alternate recovery location.
* Identify the required records.
* Compare them with production.
* Selectively copy back validated data using a controlled process.
* Avoid replacing the entire production database unless necessary.

---

# Security

## 141. How would you secure Azure MI?

* Use least-privilege database and server permissions.
* Restrict network access.
* Protect authentication credentials.
* Enable auditing and security monitoring.
* Use encryption and periodically review privileged access.

---

## 142. How does network isolation help Azure MI security?

* It reduces direct exposure to untrusted networks.
* Applications connect through authorized network paths.
* VNet/subnet controls restrict communication.
* Network rules can limit which systems reach the instance.
* It adds an infrastructure security layer beyond SQL permissions.

---

## 143. What is your approach to privileged access on Azure MI?

* Avoid granting broad administrative permissions unnecessarily.
* Use role-based access based on job responsibility.
* Use dedicated administrative accounts.
* Audit privileged activity.
* Periodically certify and remove unused access.

---

## 144. A developer requests full control on production Azure MI. What do you do?

* Ask what tasks they actually need to perform.
* Grant only the required database-level permissions.
* Use formal elevated-access approval for exceptional cases.
* Keep production administrative access separate from development access.
* Make sure privileged activity is auditable.

---

## 145. How would you audit Azure MI activity?

* Configure SQL auditing appropriate to security requirements.
* Capture important login, permission, schema, and administrative activity.
* Store audit evidence securely.
* Define retention requirements.
* Review audit results and investigate abnormal behavior.

---

## 146. How do you protect sensitive data on Azure MI?

* Classify sensitive data.
* Apply least-privilege permissions.
* Use supported encryption capabilities.
* Audit sensitive access.
* Mask or protect sensitive data when used in non-production environments.

---

## 147. How do you manage encryption keys and certificates?

* Document key ownership and dependencies.
* Restrict key access.
* Protect required certificates and recovery materials.
* Include keys in DR procedures.
* Test recovery so encryption does not become a barrier during an outage.

---

## 148. Application credentials are hardcoded. What recommendation would you make?

* Remove hardcoded credentials where architecture allows.
* Use secure credential or identity-management mechanisms.
* Rotate exposed credentials.
* Apply least privilege.
* Coordinate implementation with application and security teams.

---

## 149. How would you respond to unusual login activity?

* Capture the source and affected identities.
* Determine whether it is application misconfiguration or suspicious behavior.
* Review audit and authentication history.
* Involve security teams when necessary.
* Restrict compromised access through approved incident procedures.

---

## 150. What would you include in an Azure MI security review?

* Login and role memberships.
* Privileged access.
* Network connectivity.
* Auditing and encryption configuration.
* Security exceptions and stale/unnecessary accounts.

---

# Azure MI High Availability & Disaster Recovery

## 151. Does Azure MI still require HA planning?

* Yes.
* The platform provides built-in service availability, but business continuity requirements still need design.
* Regional disaster scenarios may require additional architecture.
* Application reconnect behavior must also be considered.
* HA and DR should be tested, not just configured.

---

## 152. How do you explain HA versus DR for Azure MI?

* HA addresses service interruptions within the primary environment.
* DR addresses larger failures such as regional outages.
* HA usually targets rapid recovery.
* DR architecture is driven by RPO and RTO.
* Both must include application connectivity and operational procedures.

---

## 153. What is a failover group conceptually used for?

* It supports business continuity between managed database environments across regions.
* It provides an application-facing method to redirect connectivity after failover.
* It helps simplify DR design.
* Replication lag and recovery expectations must still be understood.
* Planned DR testing is important.

---

## 154. How would you perform a planned Azure MI DR test?

* Validate primary and secondary health.
* Confirm business approval and test scope.
* Execute controlled failover.
* Validate applications, jobs, security, and critical transactions.
* Record actual RTO/RPO and fail back according to the plan.

---

## 155. Application fails after DR failover even though database is healthy. What do you check?

* DNS or failover endpoint configuration.
* Connection strings.
* Authentication and database users.
* Application-side connection caching.
* Network reachability to the new primary region.

---

## 156. How would you choose an Azure DR region?

* Business continuity requirements.
* Geographic and regulatory requirements.
* Network latency.
* Azure service availability and architecture constraints.
* Application and infrastructure dependencies.

---

## 157. What is your biggest concern during an unplanned DR failover?

* Data protection and possible recovery-point exposure.
* Application connectivity.
* Correct primary/secondary state.
* Business transaction consistency.
* Preventing uncontrolled split operation or accidental writes to the wrong environment.

---

## 158. How do you validate an Azure MI secondary is DR-ready?

* Verify replication/DR health.
* Monitor synchronization lag.
* Test network/application access.
* Validate critical security and configuration dependencies.
* Perform scheduled DR exercises.

---

## 159. Business asks for zero data loss across regions. What would you say?

* I first confirm whether they literally require zero RPO.
* Cross-region architecture introduces network and platform considerations.
* I explain what the chosen Azure architecture can actually guarantee.
* Business expectations must align with tested service capabilities.
* I document realistic RPO/RTO instead of promising an unverified target.

---

## 160. Why should applications be tested during database DR exercises?

* Database availability alone does not prove application availability.
* Connection strings and DNS can fail.
* Authentication may differ.
* External dependencies may remain in the original region.
* End-to-end testing validates actual business recovery.

---

# Azure Storage & Integration

## 161. How would Azure Storage Account relate to DBA work?

* It can be used for supported backup/export/integration workflows.
* It may be involved in migration or data movement.
* Access must be secured using least privilege.
* Storage encryption and retention policies should be reviewed.
* DBA procedures should document how storage resources are used.

---

## 162. Azure Storage access suddenly fails. What do you check?

* Authentication/authorization.
* Storage firewall/network settings.
* Private endpoint or network connectivity.
* Credential/token expiration where applicable.
* Azure-side service and diagnostic logs.

---

## 163. How would you secure Azure Storage used by database processes?

* Restrict network access.
* Apply least-privilege permissions.
* Avoid uncontrolled shared credentials.
* Enable logging/monitoring.
* Apply appropriate retention and encryption controls.

---

## 164. A database process needs to exchange files with Azure Storage. What do you consider?

* File size and transfer frequency.
* Authentication approach.
* Network route.
* Security requirements.
* Retry, failure handling, and operational monitoring.

---

## 165. Storage usage is rapidly increasing. How do you investigate?

* Identify which databases are growing.
* Separate expected data growth from abnormal growth.
* Review transaction, ETL, index, and retention behavior.
* Forecast future capacity.
* Tune retention or architecture only after confirming business requirements.

---

# SQL Agent & Automation

## 166. Does Azure MI support SQL Agent?

* Yes, SQL Agent capability is one reason organizations choose Managed Instance for SQL Server migrations.
* Existing jobs still need compatibility review.
* Jobs that depend on local Windows resources may need redesign.
* Job credentials and external connectivity must be validated.
* I test each critical job before production cutover.

---

## 167. SQL Agent job works on-prem but fails on Azure MI. What do you investigate?

* Job step type and command.
* File-system dependencies.
* Authentication and credential usage.
* Network access to external systems.
* Any feature or environment assumption that changed during migration.

---

## 168. How would you automate Azure MI health monitoring?

* Collect database health and performance metrics.
* Check long-running queries and blocking.
* Monitor job failures.
* Monitor storage and resource utilization.
* Alert only on actionable threshold breaches.

---

## 169. How would you automate database maintenance on Azure MI?

* Identify which maintenance tasks still require DBA ownership.
* Use controlled SQL Agent jobs or automation.
* Apply workload-aware schedules.
* Log job execution and failures.
* Review whether maintenance provides measurable benefit.

---

## 170. A maintenance job causes production slowdown. What would you change?

* Identify which operation creates resource pressure.
* Review schedule overlap.
* Reduce unnecessary maintenance.
* Adjust batch size, frequency, or timing.
* Monitor performance after changes.

---

# Capacity & Cost

## 171. How would you size Azure MI?

* Use current production CPU and workload baselines.
* Analyze memory-intensive workloads.
* Review database size and growth.
* Understand peak rather than only average usage.
* Include expected future business growth.

---

## 172. Why is over-sizing Azure MI not always a good solution?

* It increases ongoing cloud cost.
* It can hide inefficient queries.
* It does not solve poor SQL design.
* Capacity should be tied to measured workload.
* Tuning and right-sizing should be performed together.

---

## 173. How do you know when Azure MI needs scaling?

* Sustained CPU/resource saturation.
* Increasing workload with validated efficient queries.
* Business growth exceeding existing baseline capacity.
* Performance degradation that cannot be resolved through workload tuning.
* Capacity trend analysis showing insufficient headroom.

---

## 174. What would you do if Azure MI is expensive but underutilized?

* Analyze peak and average resource usage.
* Identify business workload windows.
* Review whether the current service configuration is oversized.
* Evaluate right-sizing with performance and availability requirements.
* Make changes through controlled testing rather than based only on cost.

---

## 175. Why is database growth monitoring important in Azure?

* Storage still has limits and cost impact.
* Unexpected growth may indicate application or maintenance problems.
* Long-term growth influences service sizing.
* Growth affects backup/recovery times.
* Capacity planning prevents emergency changes.

---

# Administration

## 176. What SQL Server DBA responsibilities remain after moving to Azure MI?

* Query and performance tuning.
* Database security and access management.
* Schema and database administration.
* Monitoring, troubleshooting, and business recovery planning.
* Application and infrastructure collaboration.

---

## 177. What DBA responsibilities are reduced with Azure MI?

* Operating-system management is significantly reduced.
* SQL Server infrastructure installation is managed by the platform.
* Underlying hardware management is handled by Azure.
* Platform-level patching is managed.
* DBAs can focus more heavily on database reliability and application performance.

---

## 178. How do you handle database growth settings in Azure MI?

* Monitor actual growth patterns.
* Avoid uncontrolled growth caused by application defects.
* Size databases with appropriate operational headroom.
* Review large growth events.
* Maintain capacity forecasts.

---

## 179. How would you manage tempdb-related performance issues on Azure MI?

* Identify queries using large tempdb resources.
* Check spills, sorts, hashes, and temporary table usage.
* Review workload concurrency.
* Tune queries and indexing where possible.
* Use available platform monitoring to determine whether scaling is needed.

---

## 180. How do you troubleshoot login failures?

* Capture the exact SQL error.
* Determine whether authentication is SQL-based or identity-based.
* Check login existence and status.
* Verify database user mapping and permissions.
* Separate credential problems from network connectivity failures.

---

# Troubleshooting Production Azure MI

## 181. Production Azure MI becomes unreachable. What is your response?

* Confirm the scope of the outage.
* Check Azure service/instance health.
* Test DNS and network connectivity.
* Determine whether DR/failover procedures need to be activated.
* Keep application and infrastructure teams informed throughout the incident.

---

## 182. Users can connect but queries timeout. What do you investigate?

* Blocking.
* CPU/resource saturation.
* Slow execution plans.
* Network/application timeout settings.
* Recent changes or workload spikes.

---

## 183. Only one database is slow on a shared Azure MI. What does that tell you?

* It suggests a database/workload-specific issue may be more likely than an entire instance issue.
* I identify top queries for that database.
* Review blocking and indexing.
* Compare recent schema/data changes.
* Still check instance-wide contention because one database can affect others.

---

## 184. Every database on the instance becomes slow simultaneously. What do you check?

* Instance-level CPU/resource utilization.
* Storage performance.
* Common blocking or maintenance workloads.
* Network/service events.
* Recent instance-wide configuration or deployment changes.

---

## 185. Performance degradation starts exactly after deployment. What do you do?

* Identify SQL objects changed by the release.
* Compare Query Store before and after deployment.
* Review new execution plans.
* Roll back high-impact changes if approved.
* Work with development teams on permanent tuning.

---

## 186. A database starts growing several hundred GB unexpectedly. How do you respond?

* Identify which files and objects are growing.
* Review recent application loads and ETL.
* Check large transactions and retention processes.
* Confirm whether the growth is legitimate business activity.
* Prevent storage exhaustion while investigating root cause.

---

## 187. An Azure MI database has severe blocking during month-end. What do you recommend?

* Capture the blocking chain during the actual month-end workload.
* Identify the head blocker.
* Tune query/index design.
* Reduce transaction duration and batch size.
* Consider workload scheduling changes if processes unnecessarily overlap.

---

## 188. SQL Agent jobs fail after a network change. What is your process?

* Identify affected jobs and external endpoints.
* Test DNS and network connectivity.
* Review firewall/NSG/routing changes.
* Validate authentication.
* Coordinate rollback or correction with network teams.

---

## 189. Users complain of random 30-second delays. What do you investigate?

* Correlate complaint timestamps with database metrics.
* Check blocking and query duration.
* Review application connection behavior.
* Check network latency.
* Look for recurring scheduled jobs or resource spikes.

---

## 190. How do you handle an Azure MI incident where root cause is unclear?

* Preserve evidence before making unnecessary changes.
* Capture SQL metrics, logs, Query Store, and network information.
* Build an incident timeline.
* Engage Azure/infrastructure/application teams as required.
* After recovery, perform formal root cause analysis and document preventive actions.

---

# Architecture & Senior-Level Scenarios

## 191. How would you design an enterprise Azure MI environment?

* Separate environments based on security and business requirements.
* Design private networking and controlled connectivity.
* Define backup, DR, monitoring, and security standards.
* Establish capacity and performance baselines.
* Document operational procedures and ownership.

---

## 192. How would you decide between SQL Server on Azure VM and Azure MI?

* Evaluate SQL Server feature and OS-level dependencies.
* Determine whether application requires direct server/Windows control.
* Consider administration overhead.
* Compare migration effort and compatibility.
* Base the decision on workload requirements rather than choosing a service only because it is more managed.

---

## 193. When might SQL Server on Azure VM be better than Azure MI?

* When full Windows/server control is required.
* When unsupported application dependencies require traditional SQL Server architecture.
* When third-party agents depend on host access.
* When very specific SQL Server infrastructure configurations are required.
* The choice should come from assessment, not preference.

---

## 194. How would you explain Azure MI to application developers?

* It provides SQL Server compatibility through a managed cloud platform.
* Applications still connect using normal database concepts.
* Infrastructure is more managed than traditional SQL Server.
* Some server-level assumptions may need redesign.
* Developers should validate connectivity and application dependencies during migration.

---

## 195. How would you standardize Azure MI across an enterprise?

* Define approved service configurations.
* Establish naming and tagging standards.
* Standardize networking and security.
* Define monitoring, backup/DR, and database administration practices.
* Create reusable migration and operational runbooks.

---

## 196. What would you document after an Azure MI migration?

* Source and destination architecture.
* Database migration details.
* Login/security changes.
* Application connection information and dependencies.
* Support, monitoring, recovery, and troubleshooting procedures.

---

## 197. What are common migration mistakes you would try to prevent?

* Migrating without dependency discovery.
* Under-sizing the target environment.
* Ignoring network latency.
* Not testing SQL Agent jobs and linked dependencies.
* Migrating without a tested rollback plan.

---

## 198. MTA wants to migrate many SQL Server databases to Azure MI. How would you approach the program?

* Discover and inventory all SQL Server workloads.
* Group databases based on application dependency, compatibility, and business criticality.
* Start with lower-risk pilot migrations.
* Use lessons from pilots to standardize future migration waves.
* Track security, performance, rollback, and business validation for each wave.

---

## 199. What would you focus on during your first month managing an existing Azure MI environment?

* Inventory managed instances, databases, applications, and dependencies.
* Review security and privileged access.
* Validate monitoring, backup, DR, and recovery readiness.
* Identify high-risk performance and capacity issues.
* Build prioritized remediation and documentation plans.

---

# 200. Tell me about your Azure Managed Instance experience for this MTA role.

A strong interview answer based on your resume could be:

* I have worked with **Azure SQL Database, Azure Managed Instance, Azure VMs, and hybrid cloud configurations**, in addition to traditional enterprise SQL Server environments. 
* My broader SQL Server experience includes **HA/DR, Always On Availability Groups, migrations, backup/recovery, security, performance tuning, production troubleshooting, and automation**, which directly transfers to managing Azure MI workloads. 
* I approach Azure MI migrations by first understanding compatibility, dependencies, connectivity, security, performance baseline, downtime, and rollback requirements rather than treating the migration as only a database-copy exercise.
* After migration, my main focus is **performance, Query Store, access/security, SQL Agent workloads, storage/capacity, application connectivity, monitoring, and DR readiness**.
* I also hold **Microsoft Azure Fundamentals AZ-900** and **Azure Database Administrator Associate DP-300**, which strengthen my understanding of Azure database administration and Azure platform concepts. 

A good spoken version is:

> “My core background is enterprise SQL Server administration, and I have hands-on exposure to Azure SQL Database, Azure Managed Instance, Azure VMs, and hybrid environments. My SQL Server experience covers Always On, HA/DR, backup and recovery, migrations, security, performance tuning, troubleshooting, and automation. When working with Azure MI, I focus not just on database migration but also networking, application connectivity, security, performance baselines, SQL Agent dependencies, DR, monitoring, and post-migration optimization. I also hold AZ-900 and DP-300 certifications, which are directly relevant to Azure database administration.”

### Highest-priority Azure MI topics for this MTA interview

For this JD, I would prepare especially deeply on **Azure MI migration, Azure networking/VNet connectivity, Azure Storage Account, SQL Agent on MI, Query Store, performance troubleshooting, security/RBAC, backup and point-in-time restore, HA/DR/failover, SQL Server-to-MI compatibility, linked servers, login migration, capacity sizing, production incident troubleshooting, and rollback strategy**.

=================================================================================================================================

More on: 
Azure MI migration, Azure networking/VNet connectivity, Azure Storage Account, SQL Agent on MI, Query Store, performance troubleshooting, security/RBAC, backup and point-in-time restore, HA/DR/failover, SQL Server-to-MI compatibility, linked servers, login migration, capacity sizing, production incident troubleshooting, and rollback strategy.

Below is the next set: **Questions 201–300**, focused much more deeply on the areas most likely to come up for an Azure SQL Managed Instance–heavy Senior DBA interview.

Current Microsoft documentation confirms that Azure SQL Managed Instance runs inside a dedicated VNet subnet, supports SQL Agent, supports linked-server scenarios, provides Query Store/DMV-based performance troubleshooting, provides point-in-time restore, and supports failover groups for cross-region business continuity. ([Microsoft Learn][1])

# Azure SQL Managed Instance — Deep-Dive Scenarios 201–300

## Azure MI Migration — Deep Dive

### 201. You are asked to migrate a 4 TB production SQL Server database to Azure MI with only 30 minutes of downtime. How would you approach it?

* First, I establish the exact **RPO, RTO, database size, change rate, network bandwidth, and permitted outage**.
* I prefer an online or near-online migration approach that keeps Azure MI synchronized with the source before final cutover; the Managed Instance link is one Microsoft-supported option for near-real-time replication in supported scenarios. ([Microsoft Learn][2])
* I perform at least one full rehearsal to measure synchronization time, application validation, and cutover duration.
* During final cutover, I stop application writes, complete synchronization, switch connectivity to Azure MI, and validate critical transactions.
* I keep a documented rollback path until application and business owners formally accept the new environment.

---

### 202. What information would you collect before an Azure MI migration?

* Inventory SQL Server versions, databases, compatibility levels, sizes, growth rates, logins, SQL Agent jobs, linked servers, and application dependencies.
* Capture workload baselines including CPU, memory pressure, I/O, waits, top queries, and peak transaction rates.
* Review networking requirements including VNet, subnet, DNS, NSG, VPN/ExpressRoute, application connectivity, and dependent endpoints.
* Identify security dependencies such as service accounts, SQL authentication, Microsoft Entra authentication, certificates, and encryption.
* Document RPO, RTO, maintenance window, business validation, rollback criteria, and support ownership.

---

### 203. How would you determine whether Azure MI is the right migration target?

* I first check whether the application needs high SQL Server instance-level compatibility and capabilities.
* I compare required features with current Azure SQL Managed Instance support rather than assuming every SQL Server feature behaves identically. Microsoft's feature-comparison documentation should be part of the assessment. ([Microsoft Learn][3])
* I evaluate operating-system dependencies, local file dependencies, third-party software, external drivers, and network architecture.
* I evaluate workload sizing, security, HA/DR requirements, and operational responsibilities.
* If the workload requires capabilities better suited to a full SQL Server host, I also evaluate SQL Server on Azure VM.

---

### 204. What would make you stop an Azure MI migration before cutover?

* An unresolved compatibility blocker affecting critical business functions.
* Failed application validation or unacceptable performance compared with the agreed baseline.
* Network or DNS instability that could prevent applications reaching Azure MI reliably.
* Missing security, backup, recovery, DR, or monitoring controls.
* No tested rollback plan or unclear decision authority during the migration.

---

### 205. How would you migrate hundreds of databases to Azure MI?

* I would not treat hundreds of databases as one large cutover.
* I categorize applications by business criticality, compatibility, dependency, size, and migration complexity.
* I start with a pilot workload and use lessons learned to build a repeatable migration template.
* I move workloads in controlled waves, validating performance, security, jobs, networking, and application behavior for every wave.
* I maintain migration dashboards covering readiness, blockers, cutover status, rollback status, and business sign-off.

---

### 206. How would you handle cross-database dependencies during migration?

* Identify stored procedures, synonyms, cross-database queries, three-part names, SQL Agent jobs, and applications referencing multiple databases.
* Group tightly coupled databases into the same migration wave whenever possible.
* Validate database owners, permissions, and compatibility on the destination.
* Test all cross-database workflows before production cutover.
* Avoid migrating one database independently when doing so would break a larger application dependency chain.

---

### 207. A migration assessment shows unsupported functionality. What do you do?

* Determine whether the feature is actually used in production or is simply present.
* Identify business processes depending on it.
* Find an Azure MI-supported alternative or redesign that preserves required functionality.
* Test the replacement thoroughly before changing the migration date.
* If no safe alternative exists, reconsider the target architecture instead of forcing the workload onto Azure MI.

---

### 208. How do you establish a migration performance baseline?

* Capture peak and average CPU/resource consumption from the existing platform.
* Capture top queries by CPU, duration, logical reads, execution count, and waits.
* Record critical application transaction response times.
* Capture database growth, log-generation rate, batch durations, and ETL windows.
* Use these numbers for objective post-migration comparison instead of relying only on user perception.

Microsoft recommends monitoring workload behavior using features such as Query Store, DMVs, and Azure monitoring capabilities. ([Microsoft Learn][4])

---

### 209. How do you perform post-migration validation?

* Confirm all required databases are online and accessible.
* Validate logins, users, permissions, jobs, linked servers, and application dependencies.
* Run critical business transactions through the application.
* Compare query performance and resource utilization against the source baseline.
* Monitor failures, latency, blocking, job status, and resource consumption closely during the hypercare period.

---

### 210. What is your biggest concern during an Azure MI migration?

* My biggest concern is not copying the database—it is preserving the **entire application dependency chain**.
* Networking, DNS, authentication, linked servers, SQL Agent jobs, application connection strings, and external dependencies often create more risk than the database copy.
* I therefore treat the migration as an application/infrastructure migration, not just a DBA restore task.
* Every dependency needs an owner and a test case.
* Production cutover occurs only when all critical dependencies are validated.

---

# Azure Networking / VNet Connectivity

Azure SQL Managed Instance is deployed within a dedicated subnet in an Azure virtual network. Microsoft currently documents a minimum `/27` subnet size for MI deployment planning, though practical capacity planning may require more address space depending on expected deployment and scaling needs. ([Microsoft Learn][5])

### 211. Why does Azure MI require careful subnet planning?

* Azure MI is deployed into a subnet dedicated to managed instances.
* Subnet size affects the ability to deploy, scale, and perform platform operations.
* I consider current instances plus expected future growth rather than sizing only for today's requirement.
* I coordinate subnet design with cloud/network architects before provisioning.
* I document IP consumption assumptions so future deployments do not unexpectedly run out of address space. ([Microsoft Learn][5])

---

### 212. Application servers cannot connect to Azure MI after deployment. What do you troubleshoot?

* First test DNS resolution for the MI endpoint.
* Verify route tables, VNet peering, NSG rules, VPN/ExpressRoute connectivity, and application-subnet routing.
* Test whether TCP connectivity reaches the destination before investigating SQL authentication.
* Once networking works, validate login credentials and database permissions.
* Separate network failure from SQL authentication failure using the exact connection error.

---

### 213. DNS resolves Azure MI to the wrong address. What do you do?

* Determine which DNS server the client is actually using.
* Validate corporate/custom DNS configuration and Azure DNS forwarding.
* Check whether stale DNS records exist.
* Compare resolution from working and non-working machines.
* Correct the DNS path rather than hardcoding IP addresses into applications.

---

### 214. Azure VM can connect to MI, but the on-prem application cannot. What does that suggest?

* Azure MI itself is probably accessible within Azure.
* I focus on hybrid connectivity such as VPN, ExpressRoute, routing, firewall, DNS, and on-prem network rules.
* I compare the path from the Azure VM with the path from the on-prem server.
* I test DNS and network connectivity from the actual application server.
* I involve network engineers with evidence showing exactly where connectivity stops.

---

### 215. What would you verify after modifying an MI subnet NSG?

* Confirm required inbound and outbound communication remains available.
* Test MI connectivity from applications and administration endpoints.
* Verify dependent services such as storage or external systems still work.
* Check Azure/MI health for configuration problems.
* Closely monitor SQL Agent jobs, linked servers, backups/integrations, and application errors after the network change.

---

### 216. A network engineer asks whether they can apply a restrictive NSG without involving the DBA. What would you say?

* Azure MI networking rules can directly affect database availability and service operations.
* Changes should follow the organization's change-management process.
* DBA, Azure platform, and networking teams should review the effect together.
* Connectivity requirements should be tested in non-production where possible.
* A rollback plan should exist before production network-policy changes.

---

### 217. How would you troubleshoot intermittent network timeouts to Azure MI?

* Correlate the exact failure timestamps with SQL, application, and network monitoring.
* Check whether MI CPU/resource pressure coincides with the timeout.
* Review packet loss, DNS behavior, routing, firewall sessions, and hybrid-network health.
* Examine application connection pooling and timeout configuration.
* Avoid calling it a "network issue" or "database issue" until correlated evidence identifies the layer.

---

### 218. Applications in another Azure VNet need MI access. What do you consider?

* Ensure the VNets have an appropriate connectivity design such as peering or another supported network path.
* Validate routing in both directions.
* Verify DNS resolution.
* Review NSG/firewall controls.
* Test application-level authentication after basic connectivity succeeds.

---

### 219. Azure MI connectivity works by IP-related testing but fails by hostname. What does that indicate?

* The problem is likely DNS-related rather than SQL Server itself.
* I check hostname resolution from the affected machine.
* I verify custom DNS forwarding and Azure DNS integration.
* I check cached/stale DNS information.
* I resolve DNS correctly instead of changing the application to an unsupported shortcut.

---

### 220. How would you design networking for an enterprise MI environment?

* Use clearly defined network segmentation and dedicated MI subnets.
* Plan sufficient IP capacity for current and future managed instances.
* Standardize DNS, NSGs, routing, private connectivity, and hybrid network patterns.
* Restrict connectivity according to least privilege.
* Document network dependencies as part of DBA operational runbooks.

---

# Azure Storage Account

### 221. How would you use Azure Storage securely in a database migration?

* Create dedicated storage resources appropriate to the migration workflow.
* Restrict access to approved identities and network paths.
* Avoid broad or long-lived credentials where stronger identity-based controls are available.
* Encrypt data and apply appropriate retention/lifecycle controls.
* Remove temporary migration access when the migration is complete.

---

### 222. Azure MI cannot access a required Storage Account. What do you check?

* Confirm the storage endpoint/name is correct.
* Validate the authentication mechanism and permissions.
* Review network restrictions on the Storage Account.
* Check private endpoint, firewall, DNS, and routing configuration where applicable.
* Correlate storage-side diagnostics with the database operation that failed.

---

### 223. How do you troubleshoot a credential-related Storage Account failure?

* Verify that the credential or identity still exists and is valid.
* Confirm required permissions have not changed.
* Check whether secrets, SAS tokens, or keys expired or were rotated.
* Review recent IAM/RBAC changes.
* Fix the credential-management process rather than repeatedly inserting static credentials manually.

---

### 224. A security team wants Storage Accounts completely isolated. What should the DBA discuss with them?

* Determine exactly which database or migration operations require storage access.
* Identify source and destination network paths.
* Use controlled private/network-restricted connectivity where architecture supports it.
* Grant only the required data permissions.
* Test recovery and migration workflows after security restrictions are implemented.

---

### 225. How would you protect database backup files stored in Azure Storage?

* Restrict storage access through identity and network controls.
* Use encryption appropriate to organizational policy.
* Separate administrative access from application access.
* Enable auditing/monitoring for sensitive storage operations.
* Validate restore procedures so security restrictions do not make backups unusable during an emergency.

---

### 226. A Storage Account key was exposed. What would you do?

* Treat it as a security incident.
* Rotate or revoke the exposed credential according to organizational procedure.
* Identify applications, jobs, or migrations using the key before rotation.
* Review access logs for suspicious activity.
* Move toward managed identity/RBAC-style access where appropriate to reduce shared-key dependency.

---

### 227. What Storage Account information belongs in a migration runbook?

* Storage Account/container purpose.
* Authentication method.
* Network access requirements.
* Data retention and cleanup process.
* Ownership, security controls, and troubleshooting steps.

---

# SQL Agent on Azure MI

SQL Server Agent is available on Azure SQL Managed Instance and can be used to schedule T-SQL jobs and maintenance/automation tasks. ([Microsoft Learn][6])

### 228. An SQL Agent job migrates successfully but fails on Azure MI. What do you check?

* Examine the exact failing job step.
* Identify dependencies on local Windows file paths or server-specific resources.
* Check credentials, permissions, and external network access.
* Verify database names, server references, proxies, and linked-server dependencies.
* Redesign the step if it relies on infrastructure that no longer exists on a managed platform.

---

### 229. How would you migrate hundreds of SQL Agent jobs?

* Inventory jobs and classify them by criticality.
* Identify owners, schedules, credentials, proxies, linked servers, and external dependencies.
* Remove obsolete jobs instead of blindly migrating everything.
* Script and migrate approved jobs in groups.
* Test every business-critical job and monitor the first production executions.

---

### 230. SQL Agent job runs successfully but the expected data was not loaded. What do you investigate?

* Confirm whether every job step actually completed.
* Review output/logging rather than relying only on overall job status.
* Validate row counts or business outcomes.
* Check upstream/downstream dependencies.
* Improve the job so functional validation failures generate actionable alerts.

---

### 231. A SQL Agent job is taking three times longer after Azure MI migration. What do you check?

* Compare SQL execution plans and query duration with the source environment.
* Check database resource utilization and waits during job execution.
* Investigate external network/file dependencies.
* Review concurrent workloads.
* Tune the slow component rather than simply increasing the job timeout.

---

### 232. Multiple SQL Agent jobs start at midnight and overwhelm MI. How do you fix it?

* Identify resource consumption of each job.
* Find unnecessary scheduling overlap.
* Stagger heavy jobs.
* Tune high-cost SQL operations and batch sizes.
* Create scheduling standards to prevent future workload collisions.

---

### 233. SQL Agent job owner left the company. Why is that important?

* Jobs depending on individual accounts can create operational risk.
* I identify ownership and security dependencies.
* I change jobs to approved service/administrative ownership according to policy.
* I validate permissions afterward.
* Job ownership becomes part of periodic operational review.

---

### 234. How would you monitor SQL Agent jobs?

* Alert on failures and abnormal duration.
* Compare current runtime with historical baseline.
* Capture meaningful error messages.
* Track business-critical jobs separately.
* Avoid creating alerts so noisy that operations teams ignore them.

---

# Query Store — Deep Dive

Query Store captures query, execution-plan, and runtime information and is a key tool for diagnosing regressions and comparing plan behavior. Microsoft recommends Query Store as an important performance-monitoring capability. ([Microsoft Learn][7])

### 235. Performance became slow immediately after application deployment. How do you use Query Store?

* Identify queries whose runtime or resource consumption changed after deployment.
* Compare execution plans before and after the release.
* Look for plan regressions or newly expensive SQL.
* Stabilize the workload if necessary while developers correct the underlying issue.
* Validate that performance returns to normal after remediation.

---

### 236. When would you force a plan using Query Store?

* When I have clear evidence that a newer plan is causing a severe regression.
* I compare the old and new plans and runtime metrics first.
* Plan forcing can provide temporary operational stabilization.
* I still investigate why the optimizer selected the poor plan.
* I monitor the forced plan and remove the workaround when a permanent solution is validated.

---

### 237. Why should you not immediately force every previously fast plan?

* Data distribution and workload can change over time.
* A previously good plan may not remain optimal.
* Forcing plans can hide statistics, indexing, or query-design issues.
* It reduces the optimizer's ability to adapt.
* Plan forcing should therefore be evidence-based and monitored.

---

### 238. Query Store is consuming significant database space. What do you do?

* Review Query Store retention and capture settings.
* Check how much historical data is actually operationally useful.
* Remove unnecessary old information through supported configuration.
* Ensure Query Store is still collecting enough data for troubleshooting.
* Monitor size afterward so it does not repeatedly become a capacity issue.

---

### 239. How do you identify a query regression?

* Compare query runtime statistics over different time windows.
* Compare current versus historical execution plans.
* Check CPU, duration, reads, and execution frequency.
* Correlate changes with deployments, statistics updates, compatibility changes, or data growth.
* Validate whether the plan difference actually explains the business slowdown.

---

### 240. Query Store shows several plans for the same query. What does that tell you?

* Different plans may have been compiled over time.
* Parameters, statistics, optimizer changes, or data patterns may influence plan selection.
* I compare performance of each plan.
* I investigate why plan variation is occurring.
* I address the root cause rather than assuming multiple plans are automatically a problem.

---

### 241. How do you use Query Store during migration validation?

* Capture/source baseline performance.
* Run representative workload against Azure MI.
* Compare query duration and resource usage.
* Identify plan changes.
* Tune or remediate regressions before final acceptance.

---

# Performance Troubleshooting

### 242. Azure MI CPU is 95% but no single query appears extremely expensive. What do you investigate?

* Look at workload volume and cumulative CPU across many queries.
* Check whether execution frequency increased.
* Review parallel workload and concurrency.
* Compare current workload with historical baseline.
* Identify whether capacity growth or broad SQL inefficiency is responsible.

---

### 243. CPU is low, but application performance is poor. What do you check next?

* Wait statistics.
* Blocking.
* Storage/I/O-related waits.
* Network/application latency.
* Memory grant or concurrency problems.

DMVs are specifically useful for identifying blocked/long-running queries, resource bottlenecks, and suboptimal execution behavior on Azure SQL Managed Instance. ([Microsoft Learn][8])

---

### 244. How do you distinguish an MI resource problem from a bad query?

* Identify whether degradation affects one query or many workloads.
* Compare resource metrics with query-level statistics.
* Review execution plan quality and logical reads.
* Compare performance during periods of lower load.
* Scale only after determining that capacity—not SQL inefficiency—is the dominant constraint.

---

### 245. One database causes problems for all other databases on the MI. What do you do?

* Identify the workload generating the resource pressure.
* Determine whether it is CPU, I/O, blocking, or transaction-log intensive.
* Tune or reschedule the workload.
* Coordinate with application owners if workload isolation needs architectural consideration.
* Capacity-plan the instance based on combined workloads.

---

### 246. Database performance drops at exactly 2 AM every day. What is your approach?

* Check scheduled SQL Agent jobs and maintenance.
* Review ETL, reporting, backups/integrations, and external processes.
* Compare resource metrics around 2 AM.
* Identify overlapping workloads.
* Change scheduling or tune the responsible process.

---

### 247. How do you troubleshoot excessive logical reads?

* Identify high-read statements.
* Review execution plans for scans.
* Check predicates and indexing.
* Review statistics/cardinality estimates.
* Compare reads before and after tuning.

---

### 248. A query uses a huge memory grant. What do you investigate?

* Check estimated versus actual row counts.
* Review sorts, hashes, joins, and spills.
* Look for stale statistics or inaccurate cardinality estimates.
* Check whether concurrent memory grants are causing waits.
* Fix query/plan estimation problems before considering larger capacity.

---

### 249. How do you troubleshoot intermittent slow stored procedures?

* Capture different parameter values.
* Compare Query Store plans.
* Look for parameter-sensitive behavior.
* Check blocking during slow executions.
* Compare actual row counts and runtime metrics between fast and slow executions.

---

### 250. Users blame Azure because performance degraded after migration. How do you respond?

* Avoid assuming the cloud platform is either guilty or innocent.
* Compare against objective pre-migration baselines.
* Separate application latency, database execution time, and network latency.
* Use Query Store, DMVs, and Azure monitoring to identify the actual bottleneck.
* Present evidence and remediation options.

---

# Security / RBAC / Identity

Microsoft Entra authentication and managed identities are supported across Azure SQL, including Azure SQL Managed Instance. ([Microsoft Learn][9])

### 251. Explain the difference between Azure RBAC and SQL database permissions.

* Azure RBAC controls management-plane access to Azure resources.
* SQL permissions control what identities can do inside the database/SQL engine.
* Being able to manage an Azure resource does not automatically mean unlimited database permissions.
* I design both layers according to least privilege.
* Operational runbooks should clearly identify Azure-level versus SQL-level authority.

---

### 252. A user is Contributor on the Azure MI resource but cannot query a database. Why?

* Azure resource permissions and database-engine permissions are different layers.
* The user still needs appropriate SQL authentication/Entra configuration and database permissions.
* I check how the user is authenticating.
* I verify database user mapping and role memberships.
* I grant only the SQL permissions necessary for the user's job.

---

### 253. How would you implement least privilege on MI?

* Separate administrators, developers, applications, and reporting users.
* Use approved groups/roles rather than individual broad permissions where practical.
* Grant minimum database permissions.
* Audit privileged activity.
* Regularly review and remove stale access.

---

### 254. How would you handle emergency elevated DBA access?

* Use the organization's approved privileged-access process.
* Make elevated access time-bound where supported by the organization's identity architecture.
* Record who received access and why.
* Audit actions during the emergency.
* Remove elevated access when the incident is complete.

---

### 255. A service account has excessive database permissions. How do you reduce them safely?

* Determine exactly what operations the application performs.
* Capture required database access.
* Create a least-privilege role/permission model.
* Test using the reduced privileges outside production.
* Remove excessive rights after application validation.

---

### 256. How do managed identities improve security?

* They reduce dependence on manually managed credentials in supported Azure scenarios.
* Passwords/secrets do not need to be embedded in application configuration in the same way.
* Azure identity and RBAC controls can govern access.
* Credential-rotation burden can be reduced.
* I still apply least privilege and monitor identity usage. ([Microsoft Learn][9])

---

### 257. What would you review during a quarterly MI access certification?

* Server-level administrative accounts.
* Database role memberships.
* Application/service identities.
* Dormant or unnecessary users.
* Exceptions to normal least-privilege standards.

---

# Backup, PITR & Recovery

Microsoft documents point-in-time restore for Azure SQL Managed Instance, with restore availability determined by the configured backup-retention capabilities. The current documentation describes PITR availability up to 35 days. ([Microsoft Learn][10])

### 258. A developer deleted a table two hours ago. How would you recover it using PITR?

* Determine the exact time immediately before the table was dropped.
* Restore the database to that point as a separate recovery database.
* Validate the missing table/data.
* Copy only the required recovered objects/data back through a controlled process.
* Obtain application/business validation before closing the incident.

---

### 259. Why would you restore to another database instead of overwriting production?

* It protects the current production state.
* It allows DBAs to compare current and historical data.
* Only the missing or damaged data needs to be recovered.
* Application impact is minimized.
* Business teams can validate the recovery before any production change.

---

### 260. An executive asks for data from 60 days ago, but standard PITR retention is shorter. What do you do?

* First check whether long-term retention or another approved archive mechanism exists.
* Do not assume PITR alone covers every regulatory retention requirement.
* Determine the business/compliance requirement.
* Restore from the appropriate retained recovery source if available.
* Adjust retention architecture if future 60-day recovery is a documented requirement.

---

### 261. How do you test PITR?

* Select a representative non-critical database or approved test scenario.
* Restore to a known historical time.
* Measure restore duration.
* Validate database consistency and required application data.
* Document actual recovery performance against RTO.

---

### 262. What can make an encrypted database restore more complicated?

* Customer-managed TDE keys introduce key dependencies.
* The target environment must have access to the required encryption key when applicable.
* Key availability should therefore be included in DR planning.
* I test encrypted-database restores before a real incident.
* Key Vault/security teams should participate in recovery design. Microsoft specifically documents key-access requirements for restoring databases protected by customer-managed TDE keys. ([Microsoft Learn][10])

---

### 263. A deleted database must be recovered. What is your approach?

* Confirm deletion time.
* Locate available recovery backups.
* Restore the deleted database through supported Azure MI recovery mechanisms.
* Validate users, applications, and data.
* Investigate why deletion occurred and strengthen operational controls.

---

### 264. Why does a Senior DBA still need backup knowledge when Azure manages backups?

* Azure manages platform backup execution, but business recovery remains the DBA's responsibility.
* The DBA must understand retention and recovery options.
* The DBA translates technical capability into RPO/RTO.
* Restore testing remains necessary.
* Application recovery and data validation still require DBA involvement.

---

# HA / DR / Failover

Failover groups for SQL Managed Instance provide cross-region replication and failover capabilities. Microsoft also notes important PITR behavior: point-in-time restore must be performed from the instance that was primary at the desired restore point. ([Microsoft Learn][11])

### 265. How would you design MI disaster recovery across regions?

* Start with business-defined RPO/RTO.
* Select primary and secondary regions according to business, compliance, latency, and service requirements.
* Configure the supported MI DR/failover architecture.
* Design application connectivity so clients can reconnect after failover.
* Test the entire process regularly.

---

### 266. What do you check before planned failover?

* Replication/failover-group health.
* Application readiness.
* Current business workload and transactions.
* Network/DNS connectivity to the destination.
* Change approval and rollback/failback plan.

---

### 267. Database failover succeeds, but application is still down. Why?

* The application may have incorrect or hardcoded connection information.
* DNS/failover endpoint resolution may be wrong.
* Application connection pools may retain stale connections.
* Authentication or network paths may differ in the DR region.
* I test business connectivity end-to-end, not just database status.

---

### 268. What is the difference between planned and forced failover?

* Planned failover is performed when both sides are available and replication state can be validated.
* Forced failover is an emergency recovery action used when the primary is unavailable.
* Forced failover can carry data-loss considerations depending on replication state and architecture.
* Business owners should understand these risks.
* I document clear criteria for when emergency failover is authorized.

---

### 269. How would you validate DR after failover?

* Confirm the expected MI is now serving as primary.
* Test critical application connections.
* Validate critical database transactions.
* Check SQL Agent jobs and external integrations.
* Measure actual RTO/RPO and document problems.

---

### 270. Why must SQL Agent jobs be considered in DR?

* Some jobs should execute only on the active production side.
* Duplicate execution could cause data corruption or duplicate business processing.
* External endpoints may differ by region.
* Credentials and dependencies must be available after failover.
* DR testing must include job behavior, not just database connectivity.

---

### 271. What does a good DR runbook contain?

* Trigger and authorization criteria.
* Database/failover steps.
* Application and network validation steps.
* Business validation and communication process.
* Failback and rollback procedures.

---

# SQL Server-to-MI Compatibility

### 272. What SQL Server components do you review before MI migration?

* Database-engine features.
* SQL Agent jobs.
* Linked servers.
* Authentication, logins, and server roles.
* External dependencies and file-system assumptions.

---

### 273. Why shouldn't you assume that "Managed Instance is SQL Server" means zero migration work?

* Azure MI provides high SQL Server compatibility, but it is still a managed Azure service.
* Operating-system access and infrastructure behavior differ.
* External integrations may require changes.
* Network/security architecture changes substantially.
* I validate every dependency rather than relying on product similarity. ([Microsoft Learn][3])

---

### 274. A stored procedure calls an executable on the SQL Server host. What would you do?

* Identify why the procedure depends on host-level execution.
* Determine whether that mechanism is appropriate/supported in MI.
* Move the external processing to an Azure/application automation component when needed.
* Redesign the procedure integration.
* Test functional and security behavior before migration.

---

### 275. How would you handle SSIS dependencies when moving databases to MI?

* Inventory packages and where they currently execute.
* Identify package connections and external dependencies.
* Do not assume that moving a database automatically moves the SSIS execution environment.
* Design an appropriate Azure/SQL integration architecture.
* Test complete ETL workflows before cutover.

---

### 276. What do you do with server-level configuration differences?

* Inventory current SQL Server configuration.
* Determine which settings are supported/configurable on MI.
* Identify application assumptions tied to server settings.
* Test behavior on the target.
* Document any configuration changes and expected impacts.

---

# Linked Servers

Linked servers can be used by SQL Server and Azure SQL Managed Instance to access remote data sources, subject to provider, authentication, and network requirements. ([Microsoft Learn][12])

### 277. An on-prem linked server must continue working after MI migration. What do you check?

* Verify that MI can resolve the destination hostname.
* Validate network routing through VPN/ExpressRoute or the applicable connectivity path.
* Check outbound security restrictions.
* Verify authentication and remote-login mappings.
* Test representative distributed queries before production cutover.

---

### 278. Linked server works on-prem but times out from MI. What is your troubleshooting path?

* Test DNS resolution.
* Test network reachability.
* Check NSGs, firewalls, routes, and on-prem access rules.
* Verify linked-server provider/configuration and authentication.
* Compare SQL errors with network traces/diagnostics to identify the failure layer.

---

### 279. How would you assess linked servers during migration?

* Inventory every linked server.
* Determine whether it is still used.
* Identify destination technology and network location.
* Test support, provider compatibility, authentication, DNS, and networking.
* Remove obsolete dependencies instead of migrating them automatically.

---

### 280. Would you encourage extensive linked-server usage after cloud migration?

* Not automatically.
* Linked servers can create tight runtime dependencies between systems.
* Network latency and remote-system availability can directly affect query performance.
* I evaluate whether APIs, ETL, replication, or other integration approaches provide better isolation.
* Existing linked servers remain only when they are operationally justified.

---

# Login Migration

### 281. Why can SQL users become orphaned during migration?

* Database users are associated with server login identities/SIDs.
* Recreating the same login name with a different SID can break the mapping.
* Authentication may therefore fail even though the user exists.
* I preserve required login identity information during migration.
* I validate mappings after cutover.

---

### 282. How do you migrate SQL logins securely?

* Inventory only required logins.
* Preserve SID information where needed.
* Avoid exposing plaintext passwords in scripts/logs.
* Recreate appropriate server permissions.
* Validate application authentication before production cutover.

---

### 283. Should every legacy login be migrated?

* No.
* I identify owners and current usage.
* Remove stale or unnecessary accounts.
* Convert broad individual access to approved roles/groups where appropriate.
* Migrations are an opportunity to reduce accumulated security debt.

---

### 284. Login works but user gets permission denied after migration. What do you check?

* Database user mapping.
* Role memberships.
* Explicit GRANT/DENY permissions.
* Ownership or execution-context dependencies.
* Differences between source and destination security configuration.

---

### 285. How do you migrate service accounts?

* Identify applications/services using each account.
* Document required database permissions.
* Determine the future authentication design.
* Test the account against Azure MI before cutover.
* Remove old credentials/access after migration is formally complete.

---

# Capacity Sizing

### 286. How would you size MI for a large SQL Server workload?

* Use historical CPU and workload data, especially peak periods.
* Measure database/storage footprint and growth.
* Assess I/O and transaction-log workload.
* Review concurrency and expensive queries.
* Include growth headroom without dramatically overprovisioning.

---

### 287. Why is average CPU a poor sizing metric?

* Averages hide business peaks.
* A system averaging 30% could still reach 95% during critical processing windows.
* User experience is normally affected during those peaks.
* I therefore analyze percentile/peak patterns and business cycles.
* Capacity must support critical workload windows, not merely the daily average.

---

### 288. How do you know whether to scale up MI or tune SQL?

* Identify resource bottlenecks.
* Determine whether a few inefficient queries dominate consumption.
* Compare resource utilization after query/index tuning.
* If optimized workload still consistently needs more capacity, scaling becomes justified.
* I use measured evidence rather than automatically scaling every slow system.

---

### 289. MI is heavily underutilized. What do you do?

* Review workload across business cycles.
* Determine whether peak periods justify the current configuration.
* Confirm HA/performance headroom requirements.
* Evaluate right-sizing.
* Implement resource changes through controlled change management and monitor afterward.

---

# Production Incident Troubleshooting

### 290. Azure MI suddenly becomes unreachable during business hours. What is your incident flow?

* Confirm impact and determine whether all applications/users are affected.
* Check Azure/MI service health and connectivity.
* Validate DNS and network reachability.
* Determine whether a DR/failover action is required.
* Communicate status while preserving diagnostic evidence for RCA.

---

### 291. MI is reachable but every application request times out. What do you do?

* Check CPU and resource pressure.
* Look for massive blocking.
* Check long-running or runaway workloads.
* Review database and platform waits.
* Stabilize the highest-impact issue first and perform deeper RCA afterward.

---

### 292. A deployment caused severe blocking. Would you immediately roll it back?

* Assess production impact first.
* Identify whether the new SQL/change is actually causing the blocking.
* Determine rollback safety and transaction implications.
* If evidence is clear and the approved rollback is safer than continued impact, execute it.
* Preserve diagnostics for permanent correction.

---

### 293. MI performance is poor but Azure metrics look normal. What next?

* Check query-level metrics rather than only resource-level metrics.
* Investigate blocking and deadlocks.
* Review Query Store for plan regressions.
* Check application/network latency.
* Validate whether only a subset of databases or business functions is affected.

---

### 294. A critical job has failed and management asks for an immediate rerun. What do you do?

* Determine why it failed before rerunning.
* Check whether partial processing occurred.
* Verify whether rerunning could duplicate transactions.
* Correct the root cause or establish a safe restart point.
* Obtain business/application validation if duplicate-processing risk exists.

---

### 295. Database response time is poor only from one office location. What do you suspect?

* Since the same database performs normally elsewhere, I investigate the location-specific network path.
* Compare latency, routing, VPN/ExpressRoute path, and DNS.
* Test from the affected network.
* Correlate SQL execution time against end-user response time.
* Engage networking teams with objective measurements.

---

# Rollback Strategy

### 296. What should trigger rollback during an Azure MI migration?

* Critical application functionality fails.
* Performance is significantly outside accepted thresholds.
* Security or connectivity requirements cannot be met.
* Data validation fails.
* The issue cannot be corrected safely within the approved cutover window.

---

### 297. How do you prevent rollback from becoming impossible?

* Define rollback before migration starts.
* Keep the source environment protected and available during the acceptance window.
* Control application writes during cutover.
* Define how post-cutover data will be reconciled if rollback becomes necessary.
* Establish a hard decision point before too much new production activity accumulates on Azure MI.

---

### 298. What is the hardest part of migration rollback?

* Database restoration itself is often not the hardest part.
* The hardest issue is **data divergence after users begin writing to the new environment**.
* I therefore minimize the time between cutover and acceptance.
* Rollback procedures must explain how new transactions will be handled.
* Business owners must understand that rollback becomes more complicated as the destination accumulates unique production data.

---

### 299. How would you conduct a rollback rehearsal?

* Perform a full test migration.
* Redirect test applications to Azure MI.
* Simulate the rollback trigger.
* Redirect applications back and reconcile data according to the planned process.
* Record actual timings, gaps, manual steps, and areas needing automation.

---

# 300. Give me a senior-level answer explaining how you would lead an MTA SQL Server-to-Azure MI migration.

A strong interview answer would be:

* **“I would begin with discovery rather than migration.** I would inventory databases, SQL Server versions, SQL Agent jobs, logins, linked servers, application dependencies, security requirements, database sizes, and current performance. I would also capture RPO, RTO, downtime limits, network requirements, and business-critical transactions.”
* **“Next I would assess Azure MI compatibility and design the target architecture.** That includes MI sizing, dedicated VNet/subnet planning, DNS, NSGs, hybrid connectivity, Azure Storage dependencies, identity/RBAC, monitoring, backup/recovery, and cross-region DR.” Azure MI operates inside a dedicated VNet subnet, and Microsoft's current documentation provides specific subnet-sizing and connectivity guidance. ([Microsoft Learn][5])
* **“For migration, I would choose the method based on database size and allowed downtime.** For very low downtime requirements, I would evaluate a near-real-time synchronization approach such as the Managed Instance link where it fits the supported architecture. I would conduct multiple rehearsals before production cutover.” ([Microsoft Learn][2])
* **“Before cutover, I would validate the entire application ecosystem—not just databases.** I would test logins, permissions, Query Store/performance, SQL Agent jobs, linked servers, network connectivity, application transactions, backups, PITR, monitoring, and DR. SQL Agent, Query Store/performance DMVs, PITR, and linked servers are all relevant capabilities in Azure SQL Managed Instance. ([Microsoft Learn][6])
* **“Most importantly, I would have a tested rollback plan.”** I would define rollback criteria before starting, keep the source protected through the acceptance period, minimize data divergence, establish a rollback decision point, and obtain application/business approval before considering the migration complete.

For your **MTA interview**, this last answer is especially important. They are hiring a **Senior DBA**, so they are likely to look beyond “how do you run the migration command?” and evaluate whether you think about **architecture → dependencies → security → networking → performance → validation → DR → rollback → documentation** as one complete production change.

[1]: https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/connectivity-architecture-overview?view=azuresql&utm_source=chatgpt.com "Connectivity Architecture - Azure SQL Managed Instance"
[2]: https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/managed-instance-link-feature-overview?view=azuresql&utm_source=chatgpt.com "Overview of the Managed Instance link - Azure SQL"
[3]: https://learn.microsoft.com/en-us/azure/azure-sql/database/features-comparison?view=azuresql&utm_source=chatgpt.com "Compare SQL Database Engine Features - Azure"
[4]: https://learn.microsoft.com/en-us/azure/azure-sql/database/monitor-tune-overview?view=azuresql&utm_source=chatgpt.com "Monitoring and performance tuning - Azure SQL Database ..."
[5]: https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/vnet-subnet-determine-size?view=azuresql&utm_source=chatgpt.com "Determine Required Subnet Size and Range - Azure SQL ..."
[6]: https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/job-automation-managed-instance?view=azuresql&utm_source=chatgpt.com "Job Automation with SQL Agent Jobs - Azure"
[7]: https://learn.microsoft.com/en-us/sql/relational-databases/performance/best-practice-with-the-query-store?view=sql-server-ver17&utm_source=chatgpt.com "Best Practices for Monitoring Workloads with Query Store"
[8]: https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/monitoring-with-dmvs?view=azuresql&utm_source=chatgpt.com "Monitor Azure SQL Managed Instance performance using ..."
[9]: https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-azure-ad-user-assigned-managed-identity?view=azuresql&utm_source=chatgpt.com "Managed Identity in Microsoft Entra for Azure SQL"
[10]: https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/recovery-using-backups?view=azuresql&utm_source=chatgpt.com "Restore a Database from a Backup - Azure SQL Managed ..."
[11]: https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/failover-group-sql-mi?view=azuresql&utm_source=chatgpt.com "Failover Groups Overview & Best Practices - Azure SQL ..."
[12]: https://learn.microsoft.com/en-us/sql/relational-databases/linked-servers/linked-servers-database-engine?view=sql-server-ver17&utm_source=chatgpt.com "Linked Servers (Database Engine) - SQL"

They are hiring a Senior DBA, so they are likely to look beyond “how do you run the migration command?” and evaluate whether you think about architecture → dependencies → security → networking → performance → validation → DR → rollback → documentation as one complete production change.

