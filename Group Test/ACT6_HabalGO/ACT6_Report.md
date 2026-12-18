Activity 6 - HabalGo Database Backup, Restoration, and Recovery Report

Overall Status: Completed with noted limitations  
Testing Environment: Linux (Ubuntu 24.04), psql, PostgreSQL 16.16  
Project: HabalGo (`https://github.com/jeanaroyo/HabalGo.git`)  
Source Database: `grp00_habalgodb`  
Restored Test Databases: `habalgo_restore_test`, `habalgo_recovery_test`

--Backup, Restoration, and Recovery Overview--

The HabalGo database was backed up as a logical backup in PostgreSQL custom archive format. The archive was inspected, checked with a SHA-256 checksum, and restored into a separate test database (`habalgo_restore_test`). The restored database was verified for tables, records, constraints, Activity 4 access control, and a representative query. A recovery drill was then run on disposable test records and a second archive restored into `habalgo_recovery_test`. The original database `grp00_habalgodb` was not modified by the recovery drill.

--Backup Plan--

| Item | Plan |
|---|---|
| Database and objects | `grp00_habalgodb` (schema `habalgo`): eight tables, seven sequences, primary keys, unique and check constraints, foreign keys, 21 indexes, three functions, four triggers, ownership, and ACLs. |
| Method | `pg_dump` custom archive format (`-Fc`), restored with `pg_restore`. The format is compressed, supports archive inspection (`--list`), and restores into a database with a different name. |
| Storage and access | A protected local folder (mode 700, owned by `postgres`), not in a web root and not accessible to the application runtime account. The backup file is not committed to Git. |
| Verification | SHA-256 checksum, `pg_restore --list`, a test restore into a separate database, and object, row, and content checks. |
| Schedule and retention | Nightly dumps kept for 7 days, weekly archives for 4 weeks, and an off-server copy; a test restore each month. |
| RPO and RTO | RPO of 15 minutes and RTO of 1 hour for a live ride-hailing service (needs WAL archiving). With nightly dumps only, the RPO is up to 24 hours. |
| Activity 4 role recreation | PostgreSQL roles are cluster-wide and are not stored in a single-database dump. On a new server, the owner's `03_roles_and_privileges.sql` and our `01_access_control.sql` must be run before the restore. Database-level `CONNECT` grants are not in the archive and are re-applied with `restore_access.sql`. |

--Accounts Used--

| Task | Account Used | Application Role Served |
|---|---|---|
| Backup (`pg_dump`) | `habalgo_backup` | Backup (`habalgo_backup_grp`, `pg_read_all_data`) |
| Create and restore `habalgo_restore_test` and `habalgo_recovery_test` | `postgres` (local socket) | Cluster administrator |
| Access-control check after restore | `habalgo_app_user` / `habalgo_readonly_user` | Application runtime / Read-only |
| Simulated incident (insert and delete of test records) | `habalgo_app_user` | Application runtime |

--Backup Creation and Inspection--

| Item | Value |
|---|---|
| Method | `pg_dump`, custom format (`-Fc`) |
| File name | `grp00_habalgodb_activity6_20261218_124430.dump` |
| Location | Protected local backup folder (not committed) |
| Size | 38,980 bytes |
| Date and time | 2026-12-18 12:44:30 UTC |
| SHA-256 | `a82e021c4eb83f3294f8f29e586900a8f46a878bf3c217ec539ecddaba8e859c` |
| Errors | None; exit status 0. |

The exact command used:

```bash
pg_dump -U habalgo_backup -h localhost -p 5432 -Fc -d grp00_habalgodb -f grp00_habalgodb_activity6_20261218_124430.dump
sha256sum grp00_habalgodb_activity6_20261218_124430.dump
pg_restore --list grp00_habalgodb_activity6_20261218_124430.dump
```

The password was supplied through an environment variable, not on the command line. The listing shows 103 TOC entries, including the schema, three functions, eight tables with their ACLs, seven sequences with ownership and `SEQUENCE SET` entries, column defaults, table data, constraints, indexes, and triggers, all owned by `habalgo_owner_grp`. This shows the file is readable and contains the expected objects. A backup file on disk is not proof of recovery by itself, because it could be incomplete or fail to restore because of target state or privilege problems. Only a test restore shows that the data comes back in a working state.

--Restoration to a Separate Test Database--

1. An empty database named `habalgo_restore_test` was created with `createdb`. The original database `grp00_habalgodb` was not restored over.
2. The backup was restored into it with `pg_restore -d habalgo_restore_test <dump>`.
3. The restore finished with exit status 0 and no warnings or errors.

```bash
createdb habalgo_restore_test
pg_restore -d habalgo_restore_test grp00_habalgodb_activity6_20261218_124430.dump
```

--Post-Restore Verification--

| Check | Result |
|---|---|
| Objects | Source and restored database both have 8 tables, 21 indexes, 34 constraints, 4 triggers, and 3 functions. |
| Records | Row counts and content checksums (`md5`) of `driver`, `customer`, `booking`, and `payment` match the source (see table below). |
| Constraints | Primary key, four foreign keys, and `ck_booking_status` present on `booking`. |
| Permitted operation | `habalgo_app_user` `SELECT count(*) FROM habalgo.driver` allowed; `habalgo_readonly_user` `SELECT count(*) FROM habalgo.booking` allowed. |
| Denied operation | `habalgo_app_user` `CREATE TABLE habalgo.rogue` denied (`permission denied for schema habalgo`); `habalgo_readonly_user` `UPDATE habalgo.customer` denied (`permission denied for table customer`). |
| Representative query | Booking, customer, driver, and payment join returned Maria Santos / Juan Bautista / `Completed` / `250.00` / `Paid`. |
| Application connection | Not tested. |

| Table | Row Count (source and restored) | Content `md5` (source and restored) |
|---|---|---|
| `driver` | 10 | `e4472d65af460373a923d661726cabdb` |
| `customer` | 2 | `4aa10bbad3d8b3414e4c660967feb24d` |
| `booking` | 1 | `1b851dc6b582d13c8a304c7f5d6559a9` |
| `payment` | 1 | `34dbd3d5c34387d92225f1c4269c89a3` |

**Access control after restore**

Table privileges were restored from the archive: `habalgo.booking` has `{habalgo_owner_grp=arwdDxt/habalgo_owner_grp, app_runtime_grp=arwd/habalgo_owner_grp, app_readonly_grp=r/habalgo_owner_grp}`. The database-level ACL on the restored database was empty (so `PUBLIC` could connect), confirming that `CONNECT` grants are not included in a single-database dump. After running `restore_access.sql` (revoke from `PUBLIC`, grant `CONNECT` to the group roles), the four checks above behaved as expected. The restore was done on the same cluster where the Activity 4 roles already exist, so they did not need to be recreated.

--Controlled Recovery Simulation--

The recovery check used only the restored test database and a second recovery database. No real application data was deleted.

| Step | Action | Result |
|---|---|---|
| 1. Expected state | Inserted disposable record `A6-DISPOSABLE-TEST` into `habalgo_restore_test`. | `location`: 3 rows, `md5` `68a6a1f93272410e2f9a0673e391e38b`. |
| 2. Backup | Backup #2 of `habalgo_restore_test` (39,111 bytes). | SHA-256 `58cd8b33011ec2e8a31b4a63392af1208baad9a838603801cac5d72fffd26670`; exit 0. |
| 3. Incident | Deleted the record as `habalgo_app_user`. | 2 rows, `md5` `491fd783f0da8904b823a74f15b44249`; record count 0. |
| 4. Recovery | Restored backup #2 into a fresh database `habalgo_recovery_test`. | 3 rows, `md5` `68a6a1f93272410e2f9a0673e391e38b` (same as step 1); record recovered. |
| 5. After-backup incident | Inserted and deleted `A6-AFTER-BACKUP` after backup #2. | Not present in `habalgo_recovery_test`; not recoverable. |
| 6. Original database | Checked `grp00_habalgodb`. | Untouched: 2 `location` rows, 0 disposable rows. |

Outcome: Recovered. Any change made after the latest backup is lost when restoring from it. With periodic logical dumps alone, such changes would not be recovered, which is beyond a 15-minute RPO.

--Evaluation and Recommendations--

Nightly `pg_dump` is enough for a classroom setup but not for a live ride-hailing service, where bookings and payments change continuously. Restore time was not measured because the database is about 8 MB, so the 1-hour RTO should be re-tested with realistic data volumes.

Recommendations for improving recovery readiness:

- **Point-in-time recovery:** Enable WAL archiving so transactions can be recovered up to a chosen moment.
- **Clean restore targets:** Always restore into a fresh empty database.
- **Scheduled dumps:** Run scheduled `pg_dump` jobs with timestamped file names, and keep a second copy off the server.
- **Role backups:** Keep the role scripts current and consider `pg_dumpall --globals-only`.
- **Dedicated backup role:** Use `habalgo_backup` instead of `postgres`; ship it in the owner's role script.

--Limitations and Errors--

- A first run of the restore script hung because of a password prompt on a TCP connection; it was corrected to use the local socket, and the final run completed with exit status 0.
- Application connection to the restored database was not tested.
- Restore time was not measured.

--Conclusion--

The HabalGo database was backed up, checked with a checksum, and restored into a separate test database, where all tables, constraints, record contents, and read-only and runtime access were verified. The controlled recovery simulation recovered the deleted test record, and the limit of periodic dumps was shown with the after-backup record.

Overall, the HabalGo backup, restoration, and recovery were successful, with the noted limitations documented for follow-up.

--AI Usage Declaration--

AI tools (Claude) were used to organize and run the commands in a Linux test environment and to troubleshoot the restore script. The commands were validated by comparing results with the actual database output, and the report contains no passwords.
