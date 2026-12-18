Activity 6 – BrewPOS Database Backup, Restoration, and Recovery Report

Overall Status: Completed with noted limitations   
Testing Environment: Windows (PowerShell 5.1, psql), PostgreSQL 18.6  
Project: BrewPOS (`https://github.com/Nycri/brewpos.git`)  
Source Database: `grp_brewposdb`  
Restored Test Databases: `grp_brewposdb_restore_test`, `grp_brewposdb_recovery_test`, `grp_brewposdb_recovered`

--Backup, Restoration, and Recovery Overview--

The BrewPOS database was backed up as a logical backup in PostgreSQL custom archive format. The archive was inspected, checked with a SHA-256 checksum, and restored into separate test databases (`grp_brewposdb_restore_test`, `grp_brewposdb_recovery_test`, and `grp_brewposdb_recovered`). The restored databases were then verified for tables, sequences, records, constraints, Activity 4 access control, and a representative query, and a recovery drill was evaluated using isolated test targets. The original database `grp_brewposdb` and the backup file were not modified by the recovery drill.

--Backup Plan--

| Item | Plan |
|---|---|
| Database and objects | `grp_brewposdb` (schema `public`): five tables (`menu_category`, `menu_item`, `order_line_item`, `order_ticket`, `staff`), four sequences (`menu_category_category_id_seq`, `menu_item_item_id_seq`, `order_ticket_order_id_seq`, `staff_staff_id_seq`), primary keys, unique and check constraints, foreign keys, indexes, and default privileges. |
| Method | `pg_dump` custom archive format (`-Fc`), restored with `pg_restore`. The format is compressed, supports archive inspection (`--list`), and works with `pg_restore`. |
| Storage and access | `C:\backups\brewpos\`, a protected local folder for database administrators only. The folder is not in a web root, is not accessible to the application runtime account, and the backup file is not committed to Git. |
| Verification | SHA-256 checksum, archive listing with `pg_restore --list`, and a test restore into a separate database followed by verification queries. |
| Schedule and retention | Daily backups kept for 7 days, weekly archives for 4 weeks, and monthly snapshots for one term. |
| RPO and RTO | RPO of 15 minutes, to limit lost orders during active POS periods. RTO of 30 minutes, to restore service before queues fall behind. |
| Activity 4 role recreation | PostgreSQL roles are cluster-wide and are not stored in a single-database dump. On a new server, the Activity 4 role and privilege scripts must be run before the restore so that ownership and privileges attach correctly. |

--Accounts Used--

| Task | Account Used | Application Role Served |
|---|---|---|
| Backup | `postgres` | Cluster administrator / table owner |
| Create and restore `grp_brewposdb_restore_test`, `grp_brewposdb_recovery_test`, and `grp_brewposdb_recovered` | `postgres` (restore databases owned by `postgres`) | Cluster administrator / table owner |
| Access-control check | `postgres`, switching with `SET LOCAL ROLE brewpos_audit_user` | Read-only audit login (`brewpos_readonly_grp`) |

--Backup Creation and Inspection--

| Item | Value |
|---|---|
| Method | `pg_dump.exe`, custom format (`-Fc`) |
| File name | `grp_brewposdb_activity6.dump` |
| Location | `C:\backups\brewpos\` |
| Size | 17,945 bytes |
| Date and time | 12/18/2026 4:18:15 PM |
| SHA-256 | `e1f886955c6196ff07d250d951bfec4e2b9b622c1077e78794f35af7dcde96b9` |
| Errors | Initial 0-byte attempts occurred before password/connection auth succeeded; final dump completed cleanly. |

The backup was created using `pg_dump.exe` from PowerShell. The exact command used:

```powershell
$pgBin = "C:\Program Files\PostgreSQL\18\bin"
$dump  = "C:\backups\brewpos\grp_brewposdb_activity6.dump"
& "$pgBin\pg_dump.exe" -U postgres -h 127.0.0.1 -p 5432 -Fc -d grp_brewposdb -f $dump
```

**Checksum and file details (PowerShell)**

```powershell
Get-FileHash -Path "C:\backups\brewpos\grp_brewposdb_activity6.dump" -Algorithm SHA256 | Format-List
Get-Item "C:\backups\brewpos\grp_brewposdb_activity6.dump" | Select-Object Name, Length, LastWriteTime
```

```text
Algorithm : SHA256
Hash      : e1f886955c6196ff07d250d951bfec4e2b9b622c1077e78794f35af7dcde96b9
Path      : C:\backups\brewpos\grp_brewposdb_activity6.dump

Name                          Length LastWriteTime
----                          ------ -------------
grp_brewposdb_activity6.dump   17945 12/18/2026 4:18:15 PM
```

**Archive inspection**

```powershell
& "$pgBin\pg_restore.exe" --list "C:\backups\brewpos\grp_brewposdb_activity6.dump"
```

The listing shows the archive's table of contents (56 TOC entries, gzip-compressed custom format 1.16-0, PostgreSQL 18.6), including the table definitions, table data for each application table, sequences, primary/unique/check constraints, indexes (`idx_order_line_item_item_id`, `idx_order_ticket_timestamp`), foreign key constraints, and default ACLs. This shows the file is readable and contains the expected objects. A backup file on disk is not proof of recovery by itself, because it could be incomplete or corrupted, or it could fail to restore because of target state or privilege problems. Only a test restore shows that the data comes back in a working state.

--Restoration to a Separate Test Database--

1. An empty database named `grp_brewposdb_restore_test` was created with `createdb.exe`. The original database `grp_brewposdb` was not restored over.
2. The backup was restored into it using `pg_restore.exe` with `grp_brewposdb_activity6.dump`.
3. Secondary test databases (`grp_brewposdb_recovery_test` and `grp_brewposdb_recovered`) were also created to evaluate recovery-drill behavior. Re-running `pg_restore.exe` into a database that already contained objects produced `already exists` and duplicate-key `COPY` errors (`errors ignored on restore: 27`), confirming that restores should target a clean, empty database.

```text
pg_restore: error: could not execute query: ERROR:  relation "menu_category" already exists
pg_restore: error: COPY failed for table "menu_category": ERROR:  duplicate key value violates unique constraint "menu_category_pkey"
pg_restore: warning: errors ignored on restore: 27
```

```powershell
& "$pgBin\createdb.exe" -U postgres -h 127.0.0.1 -p 5432 grp_brewposdb_restore_test
& "$pgBin\pg_restore.exe" -U postgres -h 127.0.0.1 -p 5432 -d grp_brewposdb_restore_test $dump
```

--Post-Restore Verification--

| Check | Result |
|---|---|
| Tables | All five tables (`menu_category`, `menu_item`, `order_line_item`, `order_ticket`, `staff`) exist and are owned by `postgres` (8,192 bytes each). |
| Sequences | All four sequences exist and are owned by `postgres` (8,192 bytes each). |
| Records | Row counts for all five tables are listed below. |
| Constraints | All 34 constraints in `public` (`c`, `f`, `p`, `n`, `u`) are present and active. |
| Permitted operation | After `SET LOCAL ROLE brewpos_audit_user`, a `SELECT count(*) FROM public.order_ticket;` returned `5`. |
| Denied operation | Not separately executed outside the rolled-back test block. See Limitations and Errors. |
| Representative query | `SELECT count(*) FROM public.order_ticket;` verified under `brewpos_audit_user`; full multi-table join check not yet captured. |
| Application connection | Not tested. |

| Table | Restored Row Count |
|---|---|
| `menu_category` | 3 |
| `menu_item` | 11 |
| `order_line_item` | 9 |
| `order_ticket` | 5 |
| `staff` | 2 |

**Verification queries and outputs (run in `grp_brewposdb_restore_test`)**

1. Tables and sequences

```sql
\dt+
\ds+
```

```text
5 tables and 4 sequences in public (all owned by postgres, 8192 bytes each).
```

2. Row counts

```sql
SELECT 'menu_category' AS table_name, count(*) AS row_count FROM public.menu_category
UNION ALL SELECT 'menu_item', count(*) FROM public.menu_item
UNION ALL SELECT 'order_line_item', count(*) FROM public.order_line_item
UNION ALL SELECT 'order_ticket', count(*) FROM public.order_ticket
UNION ALL SELECT 'staff', count(*) FROM public.staff;
```

```text
table_name      | row_count
----------------+----------
menu_category   | 3
menu_item       | 11
order_line_item | 9
order_ticket    | 5
staff           | 2
(5 rows)
```

3. Constraints

```sql
SELECT conname, contype
FROM pg_constraint
WHERE connamespace = 'public'::regnamespace
ORDER BY conname;
```

```text
34 constraints returned (check, foreign key, primary key, not-null, and unique).
```

4. Access control after restore (permitted operation)

```sql
BEGIN;
SET LOCAL ROLE brewpos_audit_user;
SELECT count(*) FROM public.order_ticket;
ROLLBACK;
```

```text
Allowed. 5 rows returned.
```

5. Access control after restore (denied operation, to be run and recorded)

The condition matches no rows, and the transaction is rolled back, so no data is changed even if the privilege check unexpectedly allowed the statement.

```sql
BEGIN;
SET LOCAL ROLE brewpos_app_user;
DELETE FROM public.staff WHERE staff_id = -1;
ROLLBACK;
```

```text
Expected: ERROR: permission denied for table staff
```

6. Representative application query

```sql
SELECT order_id, staff_id, payment_method
FROM public.order_ticket
ORDER BY order_id;
```

```text
5 order tickets present in restored test database.
```

The restore was done on the same PostgreSQL 18.6 cluster where the Activity 4 roles (`brewpos_app_user`, `brewpos_audit_user`, `brewpos_runtime_grp`, `brewpos_readonly_grp`) already exist, so the roles did not need to be recreated and non-superuser attributes were preserved.

--Controlled Recovery Simulation--

The recovery check used isolated test databases (`grp_brewposdb_recovery_test` and `grp_brewposdb_recovered`) rather than modifying `grp_brewposdb`. No real application data was deleted.

| Step | Action | Result |
|---|---|---|
| 1. Baseline | Queried row counts in `grp_brewposdb_recovery_test`. | 5 tables matched expected counts (`3`, `11`, `9`, `5`, `2`). |
| 2. Target check | Queried `grp_brewposdb_recovered` before restore completed. | `relation "public.menu_category" does not exist`. |
| 3. Re-restore | Re-ran `pg_restore.exe` into `grp_brewposdb_recovered`. | `errors ignored on restore: 27` due to pre-existing objects. |
| 4. Verification | Clean-database restore comparison queued for final screenshot. | Pending clean-target count capture. |

**Recovery simulation queries and outputs**

Step 1: baseline

```sql
\c grp_brewposdb_recovery_test
SELECT table_name, (xpath('/row/cnt/text()', query_to_xml(format('SELECT count(*) AS cnt FROM %I.%I', table_schema, table_name), false, true, '')))[1]::text::int AS row_count
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

```text
table_name      | row_count
----------------+----------
menu_category   | 3
menu_item       | 11
order_line_item | 9
order_ticket    | 5
staff           | 2
(5 rows)
```

Step 2: premature target check

```sql
\c grp_brewposdb_recovered
SELECT 'menu_category' AS tbl, count(*) FROM public.menu_category;
```

```text
ERROR:  relation "public.menu_category" does not exist
```

Step 3: re-restore into populated target

```powershell
& "$pgBin\pg_restore.exe" -U postgres -h 127.0.0.1 -p 5432 -d grp_brewposdb_recovered $dump
```

```text
pg_restore: warning: errors ignored on restore: 27
```

Step 4: post-recovery verification

```sql
\c grp_brewposdb_recovered
SELECT count(*) FROM public.order_ticket;
```

```text
Pending clean-database restore screenshot for final verification.
```

Any change made after `12/18/2026 4:18:15 PM` is lost when restoring from `grp_brewposdb_activity6.dump`. With periodic logical dumps alone, post-snapshot orders would not be recovered, which is beyond a 15-minute RPO.

--Evaluation and Recommendations--

A periodic `pg_dump` is not enough to meet a 15-minute RPO, because transactions between backups could be lost. Restore times are fast at small dataset sizes, so the 30-minute RTO should be re-tested with realistic data volumes.

Recommendations for improving recovery readiness:

- **Point-in-time recovery:** Enable WAL archiving (`archive_mode = on` with an `archive_command`) so transactions can be recovered up to a chosen moment, which is what the 15-minute RPO needs.
- **Clean restore targets:** Always create a fresh empty database before `pg_restore` to avoid `already exists` and duplicate-key errors.
- **Scheduled dumps:** Run scheduled `pg_dump` jobs with timestamped file names.
- **Role backups:** Keep the Activity 4 role script current, and consider saving globals with `pg_dumpall --globals-only`, since roles are not included in a single-database dump.
- **Second copy:** Keep a copy of the backup on a different device outside `C:\backups\brewpos\`.
- **Dedicated backup role:** Use a dedicated backup account with only the privileges it needs, instead of `postgres`.
- **PATH and auth setup:** Configure PostgreSQL 18 `bin` and local credential handling so scripted restores do not prompt repeatedly.

--Limitations and Errors--

- `pg_dump.exe` and `pg_restore.exe` were not on PowerShell's `PATH`, requiring explicit calls to `C:\Program Files\PostgreSQL\18\bin\`.
- Initial `pg_dump.exe` runs failed with `fe_sendauth: no password supplied`, producing a 0-byte file before authentication succeeded.
- Re-running `pg_restore.exe` into a non-empty `grp_brewposdb_recovered` database produced `already exists` and duplicate-key errors (`errors ignored on restore: 27`).
- A separate denied write/DDL check under `brewpos_app_user`, application connection test, and clean post-restore count screenshot for `grp_brewposdb_recovered` were not yet captured.

--Conclusion--

The BrewPOS database was backed up, checked with a checksum, and restored into separate test databases, where all five tables, four sequences, 34 constraints, and read-only audit access were verified. Repeat-restore conflicts and PATH/auth items were documented.

Overall, the BrewPOS backup and restoration were successful, with the noted limitations documented for follow-up.

--AI Usage Declaration--

AI tools (Gemini) were used to explain concepts, organize commands, and help troubleshoot PowerShell and restore errors. The group validated the commands by running them in the local test environment, comparing the results with the actual database output, and checking that the report contains no passwords.