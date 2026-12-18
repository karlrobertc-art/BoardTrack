Activity 4 – BrewPOS Database Access Control Report

Overall Status: Completed with one environment limitation  
Testing Date: December 18, 2026  
Testing Environment: Windows, SQL Shell (psql) / pgAdmin 4, PostgreSQL 18.6  
Project: BrewPOS (`https://github.com/Nycri/brewpos.git`)  
Test Database: `grp_brewposdb`

--Database Access-Control Overview--

The BrewPOS system was evaluated using a separate local database named `grp_brewposdb` (`public` schema). The database contains five tables (`menu_category`, `menu_item`, `order_line_item`, `order_ticket`, and `staff`), four sequences (`menu_category_category_id_seq`, `menu_item_item_id_seq`, `order_ticket_order_id_seq`, and `staff_staff_id_seq`), and no views, all owned by `postgres`.

The database access-control configuration was reviewed and updated to follow the principle of least privilege using the following roles:

- `postgres` – database owner and administrative role (used for provisioning, not normal application runtime).
- `brewpos_app_user` – application runtime login role.
- `brewpos_audit_user` – read-only audit/reporting login role.
- `brewpos_runtime_grp` – non-login group role containing application runtime privileges.
- `brewpos_readonly_grp` – non-login group role containing read-only reporting/audit privileges.

The application and audit login roles do not have `SUPERUSER`, `CREATEDB`, or `CREATEROLE` privileges. Role memberships assign `brewpos_app_user` to `brewpos_runtime_grp` and `brewpos_audit_user` to `brewpos_readonly_grp`. Default `PUBLIC` privileges on both the database and the `public` schema were revoked, and both group roles were granted `USAGE` on `public` without schema creation privileges.

--Privilege Verification--

Privilege inspection (`\dp public.*`) and role-switched SQL tests (`SET ROLE`) were executed inside `grp_brewposdb` to verify effective permissions.

The results confirmed the following:

- `brewpos_runtime_grp` has `SELECT`, `INSERT`, `UPDATE`, and `DELETE` (`arwd`) on all five tables in `public`.
- `brewpos_runtime_grp` has `USAGE`, `SELECT`, and `UPDATE` (`rwU`) on all four sequences in `public`.
- `brewpos_readonly_grp` has `SELECT` (`r`) only on all five tables in `public` and no sequence write privileges.
- Default privileges were configured for future tables and sequences created by `postgres` in the `public` schema.
- Neither `brewpos_app_user` nor `brewpos_audit_user` has `CREATE DATABASE` or other elevated cluster-level privileges.

--Access-Control Test Results--

The following tests were performed against `grp_brewposdb` (with cross-database privilege inspection run from `postgres`):

| Test | Expected Result | Actual Result |
|---|---|---|
| Runtime read on `public.menu_category` (`count = 3`) | Allowed | Passed |
| Runtime read on `public.order_line_item` (`count = 9`) | Allowed | Passed |
| Runtime `CREATE DATABASE illegal_db_test` | Denied | Passed (`permission denied to create database`) |
| Audit/read-only read on `public.order_ticket` (`count = 5`) | Allowed | Passed |
| Audit/read-only `UPDATE` on `public.menu_category` | Denied | Passed (`permission denied for table menu_category`) |
| Audit/read-only `DELETE` on `public.staff` | Denied | Passed (`permission denied for table staff`) |
| Runtime `CONNECT` on `grp_brewposdb` | Allowed (`t`) | Passed (`t`) |
| Runtime `CONNECT` on unrelated `boardtrack_db` | Denied (`f`) | Limitation (`t`) |

--Issues and Environment Limitation--

1. **Cross-database `PUBLIC CONNECT` limitation:** The privilege check `has_database_privilege('brewpos_app_user', 'boardtrack_db', 'CONNECT')` returned `t`, indicating that `brewpos_app_user` can still connect to the unrelated `boardtrack_db` database. This occurs because the cluster retains default `PUBLIC CONNECT` privileges on databases outside BrewPOS's scope. Cluster-wide revocations were not applied to other groups' databases during this evaluation to avoid disrupting unrelated projects.
2. **Initial authentication fallback during testing:** Early `\c` attempts to switch directly to `brewpos_app_user` and `brewpos_audit_user` failed password authentication and kept the `postgres` session active, causing initial `CREATE DATABASE`, `UPDATE`, and `DELETE` checks to execute as `postgres`. The accidental test databases (`illegal_db` and `illegal_db_test`) were dropped, and all verification tests were re-run cleanly using `SET ROLE` inside `grp_brewposdb` with `current_user` confirmed.

--Conclusion--

The BrewPOS database access-control configuration passed all tested role, schema, table, sequence, runtime, and read-only privilege checks inside `grp_brewposdb`.

`brewpos_app_user` demonstrated the expected application read access while being denied database creation, and `brewpos_audit_user` demonstrated read-only access while being denied `UPDATE` and `DELETE` operations.

One environment limitation remains regarding the default `PUBLIC CONNECT` privilege on the unrelated `boardtrack_db` database. This should be reviewed under an approved cluster-wide security plan or in a dedicated PostgreSQL test instance.

Overall, the BrewPOS access-control tests were successful, with the noted limitation documented for follow-up and feedback to the owning group.