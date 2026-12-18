Activity 5 - HabalGo Database Maintenance and Monitoring Report

Overall Status: Completed with noted limitations

Testing Date: December 18, 2026

Testing Environment: Linux (Ubuntu 24.04), psql, PostgreSQL 16.16

Project: HabalGo (`https://github.com/jeanaroyo/HabalGo.git`)

Test Database: `grp00_habalgodb`

--Database Maintenance and Monitoring Overview--

The HabalGo system was monitored using the local database `grp00_habalgodb`, which holds the Activity 3 application setup and the Activity 4 access-control configuration. The activity covered a health and activity inspection, a log review, a maintenance routine using `ANALYZE` and `VACUUM`, and a performance review of three application queries using `EXPLAIN (ANALYZE, BUFFERS)`. All work was done in a local test environment.

--Database Health and Activity Inspection--

The database runs on PostgreSQL 16.16 (`x86_64-pc-linux-gnu`) and is `8311 kB` in size. It contains eight tables and 21 indexes in schema `habalgo`.

| Check | Result |
|---|---|
| Sessions (`pg_stat_activity`) | 1 session: the inspection query itself (`habalgo_dba`, `active`) |
| `pg_stat_database` | `numbackends = 1`, `xact_commit = 261`, `xact_rollback = 37`, `deadlocks = 0`, `temp_files = 0` |
| Dead tuples before maintenance | `location` 4, `payment` 1, all other tables 0 |
| Autovacuum | Enabled; no `last_autovacuum` values yet (tables are very small) |
| Index usage | `idx_booking_customer`, `idx_booking_date`, `idx_booking_driver`, `idx_payment_booking`, and `idx_rating_booking` show 0 scans |
| Table sizes | `booking` 120 kB, `rating_feedback` 64 kB, `driver_vehicle` and `payment` 56 kB, `customer`, `vehicle`, and `driver` 40 kB, `location` 24 kB |

There were no idle-in-transaction sessions, no waiting transactions, and no long-running queries. The 37 rollbacks come from the denied-permission tests of Activity 4 and rejected API requests.

--Accounts and Roles--

| Check | Account Used | Application Role Served |
|---|---|---|
| Version, size, sessions, table health, index usage | `habalgo_dba` | Maintenance and monitoring (`habalgo_owner_grp`, `pg_monitor`) |
| Maintenance routine (`ANALYZE` / `VACUUM`) | `habalgo_dba` | Maintenance (table owner through group role) |
| Query performance analysis | `habalgo_readonly_user` | Read-only (`app_readonly_grp`) |
| Limitation test (`VACUUM` attempt) | `habalgo_readonly_user` / `habalgo_app_user` | Read-only / application runtime |

The role inspection confirmed that the Activity 4 roles remain intact: nine expected roles are present, and none have `SUPERUSER`, `CREATEDB`, or `CREATEROLE` except `postgres`.

--Log and Issue Inspection--

PostgreSQL logging configuration was checked: `autovacuum = on`, `log_connections = off`, `log_disconnections = off`, `log_min_duration_statement = -1`, and `logging_collector = off` (log written to `postgresql-16-main.log`).

| Event Type | Evidence | Explanation | Impact | Next Step |
|---|---|---|---|---|
| Permission denied (expected) | `ERROR: permission denied for table customer` / `for schema habalgo` / `to create database` / `to create role` | Negative tests of Activity 4 run as runtime, read-only, backup, and DBA accounts | None; confirms least-privilege restrictions | No action required. |
| Connection refused (expected) | `FATAL: permission denied for database "other_app_db"` | Expected after `PUBLIC CONNECT` was revoked | None | No action required. |
| Script errors | `constraint "ck_payment_method" ... already exists`; `relation "uq_booking_driver_active" already exists` | Scripts `04` and `06` run on a fresh install | Confusing setup for testers | Report to owning group. |
| System catalog warnings | `WARNING: permission denied to analyze "pg_..."` (about 60 lines) | Plain `ANALYZE` run by a non-superuser skips system catalogs | None for application tables | Analyze `habalgo` tables only. |
| Failed logins, deadlocks, long queries | None observed | Not seen in the log; `deadlocks = 0` | None | Enable connection and slow-query logging. |

--Maintenance Routine--

`VACUUM` reclaims space from dead tuples and updates the visibility map, and `ANALYZE` refreshes planner statistics. Before maintenance, `location` had 4 dead tuples and `payment` had 1. The following standalone commands were run as `habalgo_dba`. `VACUUM FULL` was not used because it requires an exclusive lock and extra disk space.

| Command | Execution Context | Result |
|---|---|---|
| `ANALYZE;` | `habalgo_dba` | Completed (`ANALYZE`); all eight `habalgo` tables show `last_analyze`; system catalogs skipped with warnings. |
| `VACUUM (VERBOSE, ANALYZE) habalgo.booking;` | `habalgo_dba` | Completed: 1 of 1 pages scanned, `0` tuples removed, `1` remaining, `0` dead, `15` buffer hits. |
| `VACUUM (ANALYZE) habalgo.payment;` | `habalgo_dba` | Completed; dead tuples `1` -> `0`. |

Limitation test: `VACUUM habalgo.booking` as `habalgo_readonly_user` and as `habalgo_app_user` both returned `WARNING: permission denied to vacuum "booking", skipping it`.

--Query Performance Analysis--

Three safe `SELECT` queries were analyzed with `EXPLAIN (ANALYZE, BUFFERS)` as `habalgo_readonly_user`:

| Query | Planning Time | Execution Time | Scan Types Observed | Interpretation |
|---|---|---|---|---|
| Booking list (5-table join, `ORDER BY booking_id DESC`) | `0.712 ms` | `0.108 ms` | `Seq Scan` on all tables, `Hash Right Join`, nested loops, `Sort` (quicksort, 25kB) | Sequential scans are optimal for 1-10 rows; no change needed. |
| Active bookings of driver 1 | `0.130 ms` | `0.010 ms` | `Seq Scan on booking` (`Rows Removed by Filter: 1`, `shared hit=1`) | The partial index `uq_booking_driver_active` exists for the business rule but is not used at 1 row. |
| `SUM(amount)` of `Paid` payments | `0.123 ms` | `0.030 ms` | `Aggregate` over `Seq Scan on payment` | No index on `status`; not justified at this size. |

Estimated rows matched actual rows on all three plans, and execution ran from cache. No additional indexes are justified at this dataset size, as they would add write and storage overhead.

--Prioritized Recommendations--

| Priority | Recommendation |
|---|---|
| Immediate action | None required. |
| Follow-up action | Add a non-superuser owner and maintenance role to the owner's `03_roles_and_privileges.sql` so `VACUUM` and `ANALYZE` do not need a superuser. |
| Follow-up action | Enable `log_connections`, `log_disconnections`, and `log_min_duration_statement` so failed logins and slow queries are visible. |
| Follow-up action | Re-run the plans with realistic data; review `idx_payment_booking` and `idx_booking_driver`, which overlap the partial unique indexes. |
| No action required | Connection health, deadlocks, dead tuples, and role configuration. |

--Limitations--

- The runtime and read-only roles do not own the tables, so maintenance was done by `habalgo_dba` (created in Activity 4), not by the roles from the owner's script.
- The test tables hold very few rows, so execution plans may change with realistic data volumes.
- Connection logging is off, so failed logins could not be reviewed; the log covers only this test session.

--Conclusion--

The HabalGo database (`grp00_habalgodb`) passed the health and activity inspection, with no stuck or waiting sessions, no deadlocks, and all Activity 4 roles intact. The maintenance routine (`ANALYZE` and `VACUUM`) completed cleanly and cleared the dead tuples. All three analyzed queries ran quickly using sequential scans suited to very small tables.

Overall, the HabalGo maintenance and monitoring checks were successful, with the noted limitations and follow-up recommendations documented.

--AI Usage Declaration--

AI tools (Claude) were used to organize and run the commands in a Linux test environment. All results come from captured command output, and the report contains no real passwords or secrets.
