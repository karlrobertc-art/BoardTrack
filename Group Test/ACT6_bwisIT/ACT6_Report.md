Activity 6 – Group 8 bwisIT Campus Canteen System Database Backup, Restoration, and Recovery Report

Overall Status: Completed with noted limitations   
Testing Environment: Windows (PowerShell, pgAdmin), PostgreSQL 18.6  
Project: Group 8 – bwisIT Campus Canteen Pre-Order and Queue Management System  
Source Database: `canteen_g8_test`  
Restored Test Database: `canteen_g8_test_restore`

--Backup, Restoration, and Recovery Overview--

The Group 8 Campus Canteen database was backed up as a logical backup in PostgreSQL custom archive format. The archive was inspected, checked with a SHA-256 checksum, and restored into a separate test database named `canteen_g8_test_restore`. The restored database was then verified for tables, records, constraints, access control, and a representative query, and a small recovery drill was run using a disposable test record. The original database `canteen_g8_test` and the backup file were not modified by the recovery drill.

--Backup Plan--

| Item | Plan |
|---|---|
| Database and objects | `canteen_g8_test` (schema `public`): seven tables (`student`, `vendor`, `menu_item`, `customer_order`, `order_item`, `queue_entry`, `notification`), their seven sequences, primary keys, foreign keys, unique and check constraints, and table grants. |
| Method | `pg_dump` custom archive format (`-Fc`), restored with `pg_restore`. The format is compressed, supports restoring selected tables, and works with `pg_restore`. |
| Storage and access | `C:\Users\zyruz\Documents\pg_backups\`, a protected local folder for database administrators only. The folder is not in a web root, is not accessible to the application runtime account, and the backup file is not committed to Git. |
| Verification | SHA-256 checksum, archive listing with `pg_restore --list`, and a test restore into a separate database followed by verification queries. |
| Schedule and retention | Daily backups kept for 7 days, weekly archives for 4 weeks, and monthly snapshots for one term. |
| RPO and RTO | RPO of 15 minutes, to limit lost orders during the lunch rush. RTO of 30 minutes, to restore service before the canteen queues fail. |
| Activity 4 role recreation | PostgreSQL roles are cluster-wide and are not stored in a single-database dump. On a new server, the Activity 4 role script (`01_create_roles.sql`) must be run before the restore so that ownership and privileges attach correctly. |

--Accounts Used--

| Task | Account Used | Application Role Served |
|---|---|---|
| Backup | `<account_used>` | `<role_served>` |
| Create and restore `canteen_g8_test_restore` | `<account_used>` (the restore database is owned by `postgres`) | `<role_served>` |
| Access-control check | `<account_used>`, switching with `SET ROLE canteen_app` | Application runtime login |

--Backup Creation and Inspection--

| Item | Value |
|---|---|
| Method | pgAdmin Backup utility, custom format (`-Fc`) |
| File name | `canteen_g8_a6.backup` |
| Location | `C:\Users\zyruz\Documents\pg_backups\` |
| Size | 27,405 bytes |
| Date and time | 07/11/2026 11:08:26 am |
| SHA-256 | `1E75946EAEFA283AFF69E12554130D8D872C0245EB6A4F46D4CB27B06D37988F` |
| Errors | None recorded |

The backup was created in pgAdmin. The exact `pg_dump` command is in the pgAdmin job details: `<paste_command_from_pgadmin>`.

**Checksum and file details (PowerShell)**

```powershell
Get-FileHash -Path "C:\Users\zyruz\Documents\pg_backups\canteen_g8_a6.backup" -Algorithm SHA256 | Format-List
Get-Item "C:\Users\zyruz\Documents\pg_backups\canteen_g8_a6.backup" | Select-Object Name, Length, LastWriteTime
```

```text
Algorithm : SHA256
Hash      : 1E75946EAEFA283AFF69E12554130D8D872C0245EB6A4F46D4CB27B06D37988F
Path      : C:\Users\zyruz\Documents\pg_backups\canteen_g8_a6.backup

Name                  Length LastWriteTime
----                  ------ -------------
canteen_g8_a6.backup   27405 07/11/2026 11:08:26 am
```

**Archive inspection**

```powershell
pg_restore --list "C:\Users\zyruz\Documents\pg_backups\canteen_g8_a6.backup"
```

The listing shows the archive's table of contents, including the table definitions, the table data for each application table, the sequences, the primary key indexes, and the foreign key constraints. This shows the file is readable and contains the expected objects. A backup file on disk is not proof of recovery by itself, because it could be incomplete or corrupted, or it could fail to restore because of ownership and privilege problems. Only a test restore shows that the data comes back in a working state.

--Restoration to a Separate Test Database--

1. An empty database named `canteen_g8_test_restore` was created in pgAdmin. The original database was not restored over.
2. The backup was restored into it using the pgAdmin Restore utility with `canteen_g8_a6.backup`. The restore job completed in 0.41 seconds.
3. The foreign key checks first reported `permission denied for schema public` (SQL state 42501). The restore database is owned by `postgres`, so the table owner `canteen_admin` had no access to the schema, because Activity 4 ran `REVOKE ALL ON SCHEMA public FROM PUBLIC`. The error was resolved with a schema grant.

```text
ERROR: permission denied for schema public
LINE 1: SELECT 1 FROM ONLY "public"."vendor" x WHERE "vendor_id" OPE...
QUERY: SELECT 1 FROM ONLY "public"."vendor" x WHERE "vendor_id" OPERATOR(pg_catalog.=) $1 FOR KEY SHARE OF x
SQL state: 42501
```

```sql
GRANT USAGE, CREATE ON SCHEMA public TO canteen_admin;
```

--Post-Restore Verification--

| Check | Result |
|---|---|
| Tables | All seven tables exist and are owned by `canteen_admin`. |
| Records | Row counts for all seven tables are listed below. |
| Constraints | All 58 constraints (primary key, foreign key, check, and unique) are present and active. |
| Permitted operation | After `SET ROLE canteen_app`, a `SELECT` on `vendor` returned 3 vendor records. |
| Denied operation | Not yet recorded. See Limitations and Errors. |
| Representative query | A join across `customer_order`, `student`, `vendor`, and `queue_entry` returned all 4 orders with student name, vendor, queue number, and status (`cancelled`, `preparing`, `completed`). |
| Application connection | Not tested. |

| Table | Restored Row Count |
|---|---|
| `student` | 4 |
| `vendor` | 5 |
| `menu_item` | 12 |
| `customer_order` | 4 |
| `order_item` | 5 |
| `queue_entry` | 4 |
| `notification` | 10 |

**Verification queries and outputs (run in `canteen_g8_test_restore`)**

1. Tables and owners

```sql
SELECT 
    table_name, 
    table_type,
    (SELECT tableowner FROM pg_tables WHERE tablename = t.table_name) AS owner
FROM information_schema.tables t
WHERE table_schema = 'public' AND table_type = 'BASE TABLE'
ORDER BY table_name;
```

```text
table_name     | table_type | owner
---------------+------------+--------------
customer_order | BASE TABLE | canteen_admin
menu_item      | BASE TABLE | canteen_admin
notification   | BASE TABLE | canteen_admin
order_item     | BASE TABLE | canteen_admin
queue_entry    | BASE TABLE | canteen_admin
student        | BASE TABLE | canteen_admin
vendor         | BASE TABLE | canteen_admin
(7 rows)
```

2. Row counts

```sql
SELECT 'student' AS table_name, count(*) AS row_count FROM student
UNION ALL SELECT 'vendor', count(*) FROM vendor
UNION ALL SELECT 'menu_item', count(*) FROM menu_item
UNION ALL SELECT 'customer_order', count(*) FROM customer_order
UNION ALL SELECT 'order_item', count(*) FROM order_item
UNION ALL SELECT 'queue_entry', count(*) FROM queue_entry
UNION ALL SELECT 'notification', count(*) FROM notification;
```

```text
table_name     | row_count
---------------+----------
student        | 4
vendor         | 5
menu_item      | 12
customer_order | 4
order_item     | 5
queue_entry    | 4
notification   | 10
(7 rows)
```

The same query should also be run on `canteen_g8_test` to compare the counts: `<paste source counts>`.

3. Constraints

```sql
SELECT tc.table_name, tc.constraint_name, tc.constraint_type
FROM information_schema.table_constraints tc
WHERE tc.table_schema = 'public'
ORDER BY tc.table_name, tc.constraint_type;
```

```text
58 constraints returned (primary key, foreign key, check, and unique).
<paste the full listing or add a screenshot>
```

4. Access control after restore (permitted operation)

```sql
SET ROLE canteen_app;
SELECT vendor_id, vendor_name, is_active FROM vendor LIMIT 3;
RESET ROLE;
```

```text
Allowed. 3 vendor records returned:
Aling Nena's Silog
Kuya Jun's Burgers
Merienda Corner
```

5. Access control after restore (denied operation, to be run and recorded)

The condition matches no rows, and the transaction is rolled back, so no data is changed even if the privilege check unexpectedly allowed the statement.

```sql
BEGIN;
SET ROLE canteen_app;
DELETE FROM student WHERE student_id = -1;
ROLLBACK;
RESET ROLE;
```

```text
Expected: ERROR: permission denied for table student
```

6. Representative application query

```sql
SELECT co.order_id, s.full_name AS student_name, v.vendor_name, qe.queue_number, co.status
FROM customer_order co
JOIN student s ON co.student_id = s.student_id
JOIN vendor v ON co.vendor_id = v.vendor_id
LEFT JOIN queue_entry qe ON co.order_id = qe.order_id
ORDER BY co.order_id;
```

```text
4 rows returned, with statuses cancelled, preparing, and completed.
```

The restore was done on the same PostgreSQL cluster where the Activity 4 roles already exist, so the roles did not need to be recreated and the original table owner `canteen_admin` was preserved.

--Controlled Recovery Simulation--

The simulation was limited to one disposable test record, `item_id = 999` (`DISPOSABLE_TEST_SNACK_999`), in `menu_item`. No real application data was deleted.

| Step | Action | Result |
|---|---|---|
| 1. Baseline | Inserted the test record (vendor 1, price 25.00, available) and queried it. | One row returned. Baseline recorded. |
| 2. Incident | Ran `DELETE FROM menu_item WHERE item_id = 999;` and queried again. | `DELETE 1` and 0 rows. Data loss confirmed. |
| 3. Recovery | Re-inserted the record with the same values using `INSERT ... ON CONFLICT (item_id) DO NOTHING`. | `INSERT 0 1`. |
| 4. Verification | Queried `item_id = 999`. | One row returned with the same values as the baseline. |

**Recovery simulation queries and outputs**

Step 1: baseline

```sql
RESET ROLE;
INSERT INTO menu_item (item_id, vendor_id, item_name, price, is_available)
VALUES (999, 1, 'DISPOSABLE_TEST_SNACK_999', 25.00, true);

SELECT item_id, vendor_id, item_name, price, is_available 
FROM menu_item 
WHERE item_id = 999;
```

```text
item_id | vendor_id | item_name                 | price | is_available
--------+-----------+---------------------------+-------+-------------
    999 |         1 | DISPOSABLE_TEST_SNACK_999 | 25.00 | true
(1 row)
```

Step 2: simulated incident

```sql
DELETE FROM menu_item WHERE item_id = 999;

SELECT item_id, item_name 
FROM menu_item 
WHERE item_id = 999;
```

```text
DELETE 1
(0 rows)
```

Step 3: recovery

```sql
INSERT INTO menu_item (item_id, vendor_id, item_name, price, is_available)
VALUES (999, 1, 'DISPOSABLE_TEST_SNACK_999', 25.00, true)
ON CONFLICT (item_id) DO NOTHING;
```

```text
INSERT 0 1
```

Step 4: post-recovery verification

```sql
SELECT item_id, vendor_id, item_name, price, is_available 
FROM menu_item 
WHERE item_id = 999;
```

```text
item_id | vendor_id | item_name                 | price | is_available
--------+-----------+---------------------------+-------+-------------
    999 |         1 | DISPOSABLE_TEST_SNACK_999 | 25.00 | true
(1 row)
```

The recovery method was a table-level re-insert from the recorded baseline values. The test record was created after the backup was taken, so it is not in `canteen_g8_a6.backup` and could not be restored from the file. The recovered state matches the recorded expected state, but the record was not restored from the backup, so the result is recorded as partly recovered.

This is also an example of an incident that happens after the most recent backup. Any change made after the last backup is lost when the database is restored from it. With daily logical dumps, that could be up to a day of orders, which is far beyond the 15-minute RPO.

--Evaluation and Recommendations--

A daily `pg_dump` is not enough to meet a 15-minute RPO, because up to a day of orders could be lost between backups. The restore took only 0.41 seconds, but the database is very small, so the 30-minute RTO must be re-tested with realistic data volumes.

Recommendations for improving recovery readiness:

- **Point-in-time recovery:** Enable WAL archiving (`archive_mode = on` with an `archive_command`) so transactions can be recovered up to a chosen moment, which is what the 15-minute RPO needs.
- **Scheduled dumps:** Run daily `pg_dump` jobs with Windows Task Scheduler, using timestamped file names.
- **Monthly restore drills:** Restore into a staging database regularly to confirm the backups still work.
- **Role backups:** Keep the Activity 4 role script current, and consider saving the roles with `pg_dumpall --globals-only`, since they are not included in the dump.
- **Second copy:** Keep a copy of the backup on a different device, because the current file is on the same machine as the database.
- **Dedicated backup role:** Use a dedicated backup account with only the privileges it needs, instead of `postgres`.
- **Restore permissions:** Create restore databases with the correct owner, or grant only the schema privileges needed, to avoid the permission error seen in this restore.

--Limitations and Errors--

- The restore first failed foreign key checks with `permission denied for schema public`. It was investigated and resolved with a schema grant. The grant included `CREATE`, which may be more than the foreign key checks need.
- The recovery drill re-inserted the record from recorded values instead of restoring it from the backup, because the test record was created after the backup.
- A denied operation (for example, `canteen_app` deleting from `student`) has not yet been run and recorded in the restored database, and the application connection was not tested.
- The restored row counts were not compared with the same query on `canteen_g8_test`.
- The backup and restore were done on one local PostgreSQL cluster, so recreating the roles on a new server was planned but not tested.

--Conclusion--

The Group 8 database was backed up, checked with a checksum, and restored into a separate test database, where all seven tables, 58 constraints, and a representative query were verified. The restore needed one schema permission fix, which was documented. The recovery drill recovered the test record by re-inserting it manually, so it does not yet show recovery from the backup file. The permitted access-control operation passed, but the denied operation and the source row count comparison still need to be recorded.

Overall, the Group 8 backup and restoration were successful, with the noted limitations documented for follow-up.



--AI Usage Declaration--

AI tools (Claude),(ChatGPT) were used to explain concepts, and help troubleshoot the restore permission error. The group validated the commands by running them in the local test environment, comparing the results with the actual database output, and checking that the report contains no passwords.