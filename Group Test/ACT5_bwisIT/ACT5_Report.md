Activity 5 – Group 8 bwisIT Campus Canteen System Database Maintenance and Monitoring Report

Overall Status: Completed with noted limitations  
Testing Date: November 7, 2026  
Testing Environment: Windows PowerShell 5.1, PostgreSQL 18.6  
Project: Group 8 – bwisIT Campus Canteen Pre-Order and Queue Management System  
Test Database: `canteen_g8_test`

--Database Maintenance and Monitoring Overview--

The Group 8 Campus Canteen system was monitored using the local test database `canteen_g8_test`, which holds the Activity 3 application setup and the Activity 4 access-control configuration. The activity covered a health and activity inspection, a review of the PostgreSQL server logs, a maintenance routine using `VACUUM` and `ANALYZE`, and a performance review of four application queries using `EXPLAIN (ANALYZE, BUFFERS, VERBOSE)`. All work was done in a local test environment.

--Database Health and Activity Inspection--

The database runs on PostgreSQL 18.6 (x86_64-windows) and is 8416 kB in size. It contains seven application tables and seven sequences, one per table.

| Table | Estimated Rows | Total Size | Index Size |
|---|---|---|---|
| `customer_order` | 12 | 88 kB | 56 kB |
| `menu_item` | 18 | 80 kB | 48 kB |
| `notification` | 8 | 72 kB | 32 kB |
| `order_item` | 24 | 80 kB | 48 kB |
| `queue_entry` | 12 | 80 kB | 48 kB |
| `student` | 15 | 72 kB | 32 kB |
| `vendor` | 4 | 72 kB | 32 kB |

Each table fits in one 8,192-byte page, so the tables and indexes are small and no storage concerns were found.

The session check showed one backend on `canteen_g8_test`. It belonged to `canteen_app`, connected from `::1`, and was running the monitoring query itself, which was the only running query. There were no idle-in-transaction sessions, no waiting transactions (`wait_event_type` was empty), and no long-running queries. No failed login or connection errors were found in the logs reviewed.

--Accounts and Roles--

| Check | Account Used | Application Role Served |
|---|---|---|
| Session and connection check | `canteen_app` | Application runtime login |
| Maintenance attempt 1 | `canteen_app` | Application runtime login |
| Maintenance attempt 2 | `postgres` | Cluster administrator |
| Version, size, table inventory, role listing, log review, and query plans | `<account_used>` | `<role_served>` |

The role inspection found the following:

- `canteen_app` can log in and is a member of the non-login group role `canteen_app_grp`.
- The reporting login `canteen_report_user` can log in and is a member of `canteen_readonly_grp`.
- `canteen_admin` can log in, and none of the canteen roles have superuser, database-creation, or role-creation privileges. Only `postgres` has these privileges.

Differences from the Activity 4 access-control plan were also recorded:

- The role listing includes the group roles `app_backup_grp`, `app_readonly_grp`, and `app_runtime_grp`, which are not named in the Activity 4 report.
- The reporting login appears as `canteen_readonly` in one check and as `canteen_report_user` in another. The names should be confirmed against the Activity 3 user roles documentation.

--Log and Issue Inspection--

The log files in `C:\Program Files\PostgreSQL\18\data\log\` were reviewed: `postgresql-2026-11-07_081115.log` (92 kB) and `postgresql-2026-11-07_110045.log` (active session log). Four notable events were found.

| Timestamp | Evidence | Explanation | Impact | Next Step |
|---|---|---|---|---|
| 2026-11-07 08:19:33 | ERROR: `syntax error at or near "\" at character 36` (`\restrict ...`) | A script containing `psql` meta-commands was pasted into a GUI runner that only accepts plain SQL. | The command was aborted and nothing was executed. | Import such scripts with `psql -f script.sql`. |
| 2026-11-07 08:59:21 | ERROR: `syntax error at or near "\" at character 5` (`DO \$\$ ...`) | The dollar quotes were escaped with a backslash in a PowerShell string, so the backslashes reached the server. | The statement failed. | Escape `$` with a backtick or use a single-quoted here-string (`@' ... '@`). |
| 2026-11-07 09:17:41 | LOG: `could not receive data from client: An existing connection was forcibly closed by the remote host.` | A client terminal was closed without a clean disconnect. | None. The backend released its memory and locks normally. | No action required. |
| 2026-11-07 11:27:46 | ERROR: `VACUUM cannot run inside a transaction block` | A multi-statement batch ran `VACUUM` inside a transaction. | The command was aborted. | Run each `VACUUM` as its own autocommit statement. |

None of these log entries are permission-denied errors from the Activity 4 restrictions. The permission-denied warnings that did occur were seen during the maintenance routine and are described below.

--Maintenance Routine--

`VACUUM` reclaims space from dead rows and updates the visibility map, and `ANALYZE` refreshes the planner statistics used to choose query plans. The table review showed small tables with estimated row counts that matched the live rows reported by `VACUUM`, so the purpose of the routine was to confirm that the tables were clean and the statistics current.

The command `VACUUM (VERBOSE, ANALYZE) public.<table_name>;` was run as a standalone statement on each of the seven tables. `VACUUM FULL` was not used because it needs an exclusive lock and extra disk space.

| Execution Context | Result |
|---|---|
| Application user (`canteen_app`) | Skipped with `permission denied to vacuum` and `permission denied to analyze` warnings. |
| Administrative owner (`postgres`) | All seven tables were vacuumed and analyzed successfully. |

The application account does not own the tables and has no maintenance privileges, so the denial is expected and matches the Activity 4 access-control results. Under `postgres`, no dead tuples were found, every table's single page was marked all-visible, and the planner statistics were refreshed. For example, `customer_order` had 12 live rows and 0 dead rows, and `order_item` had 24 live rows and 0 dead rows.

--Query Performance Analysis--

Four application queries were analyzed using `EXPLAIN (ANALYZE, BUFFERS, VERBOSE)` on the test database.

| Query | Planning Time | Execution Time | Scan Types Observed | Interpretation |
|---|---|---|---|---|
| Student active orders and queue status | 2.140 ms | 0.102 ms | Sequential scans, Hash Join, Hash Left Join | The planner chose a sequential scan on `customer_order` because it has only 12 rows on one page. It is expected to use `idx_customer_order_student_date` as the data grows. |
| Vendor kitchen display queue | 2.890 ms | 0.210 ms | Sequential scans, four chained Hash Joins | The vendor and status filter removes non-matching orders before the line items are joined. |
| Vendor daily sales report | 2.450 ms | 0.165 ms | Bitmap Index Scan on `idx_customer_order_completed`, HashAggregate | The index isolates completed orders in the date range, and the sort finished in memory. |
| Unread student notifications | 1.720 ms | 0.050 ms | Nested Loop with Index Scan on `idx_notification_order` | The foreign key index is used for the join to `notification`. |

The estimated and actual row counts matched at the top of each plan. The only difference was in the sales report, where the index scan estimated 6 rows and returned 4. All queries ran entirely from cache.

Three indexes are proposed for production-sized data, but none were created because the current tables are too small to justify them. Each index adds write and storage cost, so they should be added only once the data grows:

- `idx_customer_order_kitchen_active` on `customer_order (vendor_id, order_id) WHERE status IN ('pending', 'preparing')` for the kitchen display query.
- `idx_order_item_sales_cover` on `order_item (order_id) INCLUDE (item_id, quantity, price_at_order)` to allow index-only scans for the sales report.
- `idx_notification_unread` on `notification (order_id, sent_at DESC) WHERE is_read = FALSE` for the unread notifications query.

--Prioritized Recommendations--

| Priority | Recommendation |
|---|---|
| Immediate action | None required. |
| Follow-up action | Create a dedicated maintenance role, such as the table owner or a role with the `pg_maintain` privilege, so routine maintenance does not depend on `postgres`. |
| Follow-up action | Confirm the role names in the database against the Activity 3 and Activity 4 documentation. |
| Follow-up action | Add a daily reset for queue numbers, since `UNIQUE (queue_number, queue_date)` stops duplicates but does not restart numbering each day. |
| Follow-up action | Review the foreign key delete rules. Keep `RESTRICT` on `customer_order` and `order_item` to protect order history, and consider `ON DELETE CASCADE` for `queue_entry` and `notification`. |
| Follow-up action | Add the three proposed indexes only when data volume grows. |
| No action required | Connection health, dead tuples, and planner statistics. |

--Limitations--

- The application account `canteen_app` cannot run `VACUUM` or `ANALYZE` because it does not own the tables and has no maintenance privileges. The successful maintenance run used `postgres` in a local test environment, so a suitable maintenance role is recommended in place of a superuser.
- The test tables hold very few rows, so the plans may change once realistic data volumes are loaded.
- The review covered the two log files listed above, and no other log destination was checked.

--Conclusion--

The Group 8 database passed the health inspection, with no idle or waiting sessions and no superuser privileges for the application roles. The log review found four events, all caused by test commands or client behavior, and none were permission-denied errors from Activity 4. The maintenance routine completed under the administrative account and was correctly denied to the application account. All four queries performed well, and follow-up recommendations are documented for the maintenance role, queue numbering, foreign key rules, and indexes as the data grows.

Overall, the Group 8 maintenance and monitoring checks were successful, with the noted limitations documented for follow-up.

--AI Usage Declaration--

AI tools (Claude),(ChatGPT) were used to explain concepts, and help troubleshoot PowerShell and `psql` errors. The group validated the suggestions by running the commands in the local test environment, comparing the results with the actual database and log output, and checking that the report contains no passwords or other secrets.
