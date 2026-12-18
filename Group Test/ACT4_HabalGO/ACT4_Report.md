Activity 4 - HabalGo Database Access Control Report

Overall Status: Completed  
Testing Date: December 18, 2026  
Testing Environment: Linux (Ubuntu 24.04), psql, PostgreSQL 16.16  
Project: HabalGo (`https://github.com/jeanaroyo/HabalGo.git`)  
Test Database: `grp00_habalgodb`

--Database Access-Control Overview--

The HabalGo system was evaluated using a separate local database named `grp00_habalgodb` (schema `habalgo`). The database contains eight tables (`customer`, `driver`, `vehicle`, `driver_vehicle`, `location`, `booking`, `payment`, `rating_feedback`) and seven sequences. There are no views.

The owner's script (`03_roles_and_privileges.sql`) provides `app_runtime_grp`, `app_readonly_grp`, and the login roles `habalgo_app_user` and `habalgo_readonly_user`. The configuration was extended with the following roles:

- `postgres` - superuser, used for provisioning only.
- `habalgo_app_user` - application runtime login role (member of `app_runtime_grp`).
- `habalgo_readonly_user` - read-only login role (member of `app_readonly_grp`).
- `habalgo_backup` - backup login role (member of `habalgo_backup_grp`, which is a member of `pg_read_all_data`).
- `habalgo_dba` - maintenance login role (member of `habalgo_owner_grp` and `pg_monitor`).
- `habalgo_owner_grp` - non-login group role that owns the schema, tables, sequences, and functions.

No `habalgo` or `app_` role has `SUPERUSER`, `CREATEDB`, or `CREATEROLE`. Default `PUBLIC` privileges on the database and on the `public` schema were revoked. Table and sequence ownership was moved from `postgres` to `habalgo_owner_grp`.

--Privilege Verification--

Role attributes, memberships, database ACLs, and table grants were inspected with catalog queries, and role-based tests were run by logging in as each account.

- `app_runtime_grp` has `SELECT`, `INSERT`, `UPDATE`, and `DELETE` on all eight tables, and `USAGE` and `SELECT` on the sequences.
- `app_readonly_grp` has `SELECT` only on all eight tables and no sequence privileges.
- `habalgo_backup` can read all data but has no write or DDL privileges.
- `habalgo_dba` owns the objects through its group role and can run `VACUUM`, but cannot create databases or roles.
- Default privileges were configured for objects created later by `habalgo_owner_grp`.

--Access-Control Test Results--

All 25 tests passed after one fix (see Issues). Tests were run by logging in as each account with `psql`.

| Test | Expected Result | Actual Result |
|---|---|---|
| Runtime `SELECT` on `habalgo.driver` | Allowed | Passed |
| Runtime `INSERT`, `UPDATE`, `DELETE` on `habalgo.location` | Allowed | Passed (3 tests) |
| Runtime `CREATE TABLE habalgo.rogue` | Denied | Passed (`permission denied for schema habalgo`) |
| Runtime `DROP TABLE habalgo.payment` | Denied | Passed (`must be owner of table payment`) |
| Runtime `TRUNCATE habalgo.customer` | Denied | Passed (`permission denied for table customer`) |
| Runtime `CREATE DATABASE rogue_db` | Denied | Passed (`permission denied to create database`) |
| Runtime `CREATE ROLE rogue LOGIN` | Denied | Passed (`permission denied to create role`) |
| Runtime `CREATE TABLE public.rogue` | Denied | Passed (`permission denied for schema public`) |
| Runtime connect to unrelated `other_app_db` | Denied | Passed after fix |
| Read-only `SELECT` on `habalgo.booking` | Allowed | Passed |
| Read-only `INSERT` on `habalgo.location` | Denied | Passed (`permission denied for table location`) |
| Read-only `UPDATE` on `habalgo.customer` | Denied | Passed (`permission denied for table customer`) |
| Read-only `DELETE` on `habalgo.customer` | Denied | Passed (`permission denied for table customer`) |
| Read-only `nextval` on customer sequence | Denied | Passed (`permission denied for sequence`) |
| Read-only connect to `other_app_db` | Denied | Passed after fix |
| Backup `SELECT` on `habalgo.payment` | Allowed | Passed |
| Backup `UPDATE` on `habalgo.customer` | Denied | Passed |
| Backup `CREATE TABLE habalgo.rogue` | Denied | Passed (`permission denied for schema habalgo`) |
| DBA `VACUUM (ANALYZE) habalgo.booking` | Allowed | Passed |
| DBA `SELECT` on `pg_stat_activity` | Allowed | Passed |
| DBA `CREATE DATABASE` / `CREATE ROLE` | Denied | Passed (2 tests) |
| DBA connect to `other_app_db` | Denied | Passed after fix |

--Issues and Fixes--

1. **Cross-database `PUBLIC CONNECT`:** The first run failed three tests, because `habalgo_app_user`, `habalgo_readonly_user`, and `habalgo_dba` could connect to `other_app_db`. A new database gives `PUBLIC` the `CONNECT` privilege by default, and revoking it on `grp00_habalgodb` does not affect other databases. `other_app_db` was a disposable database created for this test. After `REVOKE CONNECT ON DATABASE other_app_db FROM PUBLIC` (and the same on `postgres`), the tests were re-run and all 25 passed (`FATAL: permission denied for database "other_app_db"`).
2. **Maintenance by a non-superuser:** Tables were owned by `postgres`, and PostgreSQL 16 has no `pg_maintain` role, so a non-superuser could not run `VACUUM`. Ownership was moved to `habalgo_owner_grp`, and `habalgo_dba` was made a member.

--Conclusion--

The HabalGo access-control configuration passed all tested role, schema, table, sequence, runtime, read-only, backup, and maintenance privilege checks. The runtime account was denied DDL, `TRUNCATE`, database creation, and role creation, and the read-only account was denied all writes.

Recommendations for the owning group: add `REVOKE ALL ON DATABASE ... FROM PUBLIC` to `03_roles_and_privileges.sql`, add a non-superuser owner and a backup role, and implement the four application roles listed in their PDF (`app_admin_grp`, `app_operations_grp`, `app_customer_grp`, `app_driver_grp`) or update the PDF.

Overall, the HabalGo access-control tests were successful.

--AI Usage Declaration--

AI tools (Claude) were used to draft the access-control script and test script and to run them in a Linux test environment. The failed tests were investigated, fixed, and re-run until all passed. The report contains no real passwords or secrets.
