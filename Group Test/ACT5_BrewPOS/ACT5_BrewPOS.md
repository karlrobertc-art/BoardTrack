Activity 5 – BrewPOS Database Maintenance and Monitoring Report

Overall Status: Completed with noted limitations

Testing Date: December 18, 2026

Testing Environment: Windows, SQL Shell (psql) / pgAdmin 4, PostgreSQL 18.6

Project: BrewPOS (`https://github.com/Nycri/brewpos.git`)

Test Database: `grp_brewposdb`

\--Database Maintenance and Monitoring Overview--

The BrewPOS system was monitored using the local database `grp_brewposdb`, which holds the Activity 3 application setup and the Activity 4 access-control configuration. The activity covered a health and activity inspection, verification of the PostgreSQL logging configuration and session errors, a maintenance routine using `ANALYZE` and `VACUUM`, and a performance review of two application queries using `EXPLAIN` and `EXPLAIN (ANALYZE, BUFFERS)`. All work was done in a local test environment.

\--Database Health and Activity Inspection--

The database runs on PostgreSQL 18.6 (`x86_64-windows`, 64-bit) and is `8366 kB` in size. It contains five application tables (`menu_category`, `menu_item`, `order_line_item`, `order_ticket`, and `staff`), four sequences (`menu_category_category_id_seq`, `menu_item_item_id_seq`, `order_ticket_order_id_seq`, and `staff_staff_id_seq`), and no views.

| Table | Verified Live Rows | Total Size / Notes | 
| ----- | ----- | ----- | 
| `menu_category` | 3 | Small table (`8192 bytes` heap page) | 
| `menu_item` | — | Small table (`8192 bytes` heap page) | 
| `order_line_item` | 9 | Small table (`8192 bytes` heap page) | 
| `order_ticket` | 5 | Small table (`8192 bytes` heap page; 1 page scanned) | 
| `staff` | — | Small table (`8192 bytes` heap page) | 

Each table fits within a single 8,192-byte page, so no storage concerns were found.

The session check (`pg_stat_database` and `pg_stat_activity`) showed `numbackends = 3` on `grp_brewposdb`:

* PID `8980` (`postgres`, `idle`, `Client / ClientRead`) — pgAdmin metadata query.

* PID `15612` (`postgres`, `idle`, `Client / ClientRead`) — pgAdmin dashboard statistics query (`/*pga4dash*/`).

* PID `17104` (`postgres`, `active`) — the current `pg_stat_activity` inspection query.

There were no idle-in-transaction sessions, no waiting transactions, and no long-running or stuck queries.

\--Accounts and Roles--

| Check | Account Used | Application Role Served | 
| ----- | ----- | ----- | 
| Version, size, connections, activity, and role listing | `postgres` | Cluster administrator | 
| Logging configuration check | `postgres` | Cluster administrator | 
| Maintenance routine (`ANALYZE` / `VACUUM`) | `postgres` | Administrative table owner | 
| Query performance analysis (`EXPLAIN` / `EXPLAIN ANALYZE`) | `postgres` | Cluster administrator | 
| Activity 4 runtime & audit verification (prior checks) | `brewpos_app_user` / `brewpos_audit_user` | Application runtime / Read-only audit | 

The role inspection confirmed that the Activity 4 roles remain intact:

* `brewpos_app_user` can log in and is a member of the non-login group role `brewpos_runtime_grp`.

* `brewpos_audit_user` can log in and is a member of the non-login group role `brewpos_readonly_grp`.

* None of the BrewPOS roles have `SUPERUSER`, `CREATEDB`, or `CREATEROLE` privileges; all have `INHERIT` enabled. Only `postgres` has administrative privileges.

\--Log and Issue Inspection--

PostgreSQL logging configuration was verified in `grp_brewposdb`:

* `logging_collector`: `on`

* `log_directory`: `log`

* `log_filename`: `postgresql-%Y-%m-%d_%H%M%S.log`

| Event Type | Evidence | Explanation | Impact | Next Step | 
| ----- | ----- | ----- | ----- | ----- | 
| Authentication failure (Activity 4 session) | `FATAL: password authentication failed for user "brewpos_app_user"` / `"brewpos_audit_user"` | Initial `\c` attempts failed password authentication in `psql`, keeping the `postgres` session active. | Initial negative tests ran as `postgres`; accidental test databases were later dropped and tests were re-run via `SET ROLE`. | Set and store local passwords securely outside the repository when testing direct logins. | 
| Permission denied (expected) | `ERROR: permission denied to create database` / `ERROR: permission denied for table ...` | Negative access-control checks executed as `brewpos_app_user` and `brewpos_audit_user`. | None — confirms Activity 4 least-privilege restrictions are enforced. | No action required. | 
| Unexpected SQL errors / crashes | None observed | No unexpected errors or lock waits were observed during the inspected sessions. | None. | Continue periodic log review. | 

\--Maintenance Routine--

`VACUUM` reclaims space from dead tuples and updates the visibility map, and `ANALYZE` refreshes planner statistics used to choose query plans. Before maintenance, `pg_stat_user_tables` reported `0` recorded live/dead tuples and empty `last_vacuum` / `last_analyze` timestamps across all five tables.

The following standalone maintenance commands were executed outside a transaction block as the table owner (`postgres`). `VACUUM FULL` was not used because it requires an exclusive lock and extra disk space.

| Command | Execution Context | Result | 
| ----- | ----- | ----- | 
| `ANALYZE;` | `postgres` (owner) | Completed successfully (`ANALYZE`) across all tables in `grp_brewposdb`. | 
| `VACUUM (VERBOSE, ANALYZE) public.order_ticket;` | `postgres` (owner) | Completed successfully (`VACUUM`): scanned 1 of 1 pages (`100.00%`), `0` dead tuples removed, `5` live rows remaining, 1 page marked all-visible, `0.00 s` elapsed time; statistics refreshed with `5` live rows sampled and `5` estimated total rows. | 

\--Query Performance Analysis--

Two safe `SELECT` queries were analyzed on `grp_brewposdb`:

| Query | Planning Time | Execution Time | Scan Types Observed | Interpretation | 
| ----- | ----- | ----- | ----- | ----- | 
| `SELECT * FROM public.order_line_item;` (`EXPLAIN`) | — | — | `Seq Scan on order_line_item` (`cost=0.00..1.09 rows=9 width=17`) | Sequential scan is optimal for reading all 9 rows from a single 8 kB page. | 
| `SELECT * FROM public.order_ticket WHERE order_id = 1;` (`EXPLAIN (ANALYZE, BUFFERS)`) | `0.133 ms` | `0.025 ms` | `Seq Scan on order_ticket` (`Filter: (order_id = 1)`, `Rows Removed by Filter: 4`, `shared hit=1`) | PostgreSQL chose a sequential scan because `order_ticket` fits in one 8 kB page (5 rows). Estimated rows (`1`) matched actual rows (`1.00`) exactly, and execution ran entirely from cache. | 

No additional indexes are justified at this dataset size, as extra indexes would add write and storage overhead without improving single-page read performance.

\--Prioritized Recommendations--

| Priority | Recommendation | 
| ----- | ----- | 
| Immediate action | None required. | 
| Follow-up action | Create a dedicated least-privilege maintenance/monitoring role (e.g., using `pg_monitor` and scoped maintenance grants) so routine checks do not depend on `postgres`. | 
| Follow-up action | Review the raw `.log` files in PostgreSQL's `log` directory periodically for repeated failed logins. | 
| Follow-up action | Re-evaluate indexing on `order_ticket` and `order_line_item` only when table sizes grow significantly beyond a single page. | 
| No action required | Connection health, dead tuples, and planner statistics. | 

\--Limitations--

* Monitoring and maintenance commands (`VACUUM`, `ANALYZE`, and full `pg_stat_activity` inspection) were executed as `postgres` because the Activity 4 application and read-only roles do not own the tables.

* The test tables hold very few rows, so query execution plans may change once realistic data volumes are loaded.

* Raw log file inspection focused on session errors observed during Activities 4 and 5 and the verified `log_directory` / `log_filename` configuration; no logs were modified or cleared.

\--Conclusion--

The BrewPOS database (`grp_brewposdb`) passed the health and activity inspection, with `3` normal administrative/dashboard connections, no stuck or waiting sessions, and all Activity 4 least-privilege roles intact. The maintenance routine (`ANALYZE` and `VACUUM (VERBOSE, ANALYZE) public.order_ticket`) completed cleanly with `0` dead tuples and refreshed planner statistics. Both analyzed queries executed quickly from cache using optimal sequential scans for single-page tables.

Overall, the BrewPOS maintenance and monitoring checks were successful, with the noted limitations and follow-up recommendations documented.

\--AI Usage Declaration--

AI tools (Gemini) were used to organize commands. All commands were executed and validated against the local `grp_brewposdb` PostgreSQL 18.6 environment, and the report contains no real passwords or secrets.