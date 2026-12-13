johnrobert@Robert MINGW64 ~/xamp/htdocs/park-it
$ /c/Program Files/PostgreSQL/18/bin/psql.exe" -U postgres -h localhost -p 5432 -d grp_parkitdb -W
Password:
psql (18.6)
WARNING: Console code page (437) differs from Windows code page (1252);
8-bit characters might not work correctly. See psql reference
page "Notes for Windows users" for details.

Type "help" for help.
grp_parkitdb=# SELECT rolname AS role_name,
grp_parkitdb-#   rolsuper AS is_superuser,
grp_parkitdb-#   rolcreatestb AS can_create_database,
grp_parkitdb-#   rolcreaterole AS can_create_roles,
grp_parkitdb-#   rolcanlogin AS can_login
grp_parkitdb-# FROM pg_roles
grp_parkitdb-# ORDER BY rolname;
| role_name       | is_superuser | can_create_database | can_create_roles | can_login |
|-----------------|--------------|--------------------|------------------|-----------|
| app_backup_grp  | f            | f                  | f                | f         |
| app_readonly_grp| f            | f                  | f                | f         |
| app_runtime_grp | f            | f                  | f                | t         |
| campusafe_app   | f            | f                  | f                | f         |
| campusafe_backup| f            | f                  | f                | t         |
| campusafe_report| f            | f                  | f                | f         |
| pg_checkpoint   | f            | f                  | f                | f         |
| pg_create_subscription| f            | f                  | f                | f         |
| pg_database_owner| f            | f                  | f                | f         |
| pg_execute_server_program| f            | f                  | f                | f         |
| pg_maintain     | f            | f                  | f                | f         |
| pg_monitor      | f            | f                  | f                | f         |
| pg_read_all_data| f            | f                  | f                | f         |
| pg_read_all_settings| f            | f                  | f                | f         |
| pg_read_all_stats| f            | f                  | f                | f         |
| pg_read_server_files| f            | f                  | f                | f         |
| pg_signal_autovacuum_worker| f            | f                  | f                | f         |
| pg_stat_scan_tables| f            | f                  | f                | f         |
| pg_use_reserved_connections| f            | f                  | f                | f         |
| pg_write_all_data| f            | f                  | f                | f         |
| pg_write_server_files| f            | f                  | f                | f         |
| postgres        | t            | t                  | t                | t         |

(23 rows)

grp_parkitdb=# SELECT member.rolname AS member_role,
grp_parkitdb-# granted.rolname AS granted_role,
grp_parkitdb-# FROM pg_auth_members AS m
grp_parkitdb-# JOIN pg_roles AS member ON member.oid = m.member
grp_parkitdb-# JOIN pg_roles AS granted ON m.roleid = m.roleid
grp_parkitdb-# ORDER BY member.rolname, granted.rolname;