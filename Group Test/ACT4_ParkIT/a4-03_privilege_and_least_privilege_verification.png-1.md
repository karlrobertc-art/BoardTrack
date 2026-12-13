johnrobert@johbert MINGW64 /c/xampp/htdocs/park-it  
$ /c/Program Files/PostgreSQL/18/bin/psql.exe "-U postgres -h localhost -p 5432 -d grp_parkitdb -W"  

Password:  
psql (18.6)  
WARNING: Console code page (437) differs from Windows code page (1252); 8-bit characters may not work correctly. See psql reference page "Notes for Windows users" for details.  
Type "help" for help.

grp_parkitdb=# SELECT grantee, table_schema, table_name, privilege_type FROM information_schema.role_table_grants WHERE table_schema = 'public' ORDER BY grantee, table_name, privilege_type;  
| grantee | table_schema | table_name   | privilege_type |
|---------|---------------|--------------|----------------|
| postgres| public        | parking_zone | DELETE         |
| postgres| public        | parking_zone | INSERT         |
| postgres| public        | parking_zone | REFERENCES     |
| postgres| public        | parking_zone | SELECT         |
| postgres| public        | parking_zone | TRUNCATE       |
| postgres| public        | parking_zone | UPDATE         |
| postgres| public        | payment      | DELETE         |
| postgres| public        | payment      | INSERT         |
| postgres| public        | payment      | REFERENCES     |
| postgres| public        | payment      | SELECT         |
| postgres| public        | payment      | TRUNCATE       |
| postgres| public        | payment      | UPDATE         |
| postgres| public        | staff_user   | DELETE         |
| postgres| public        | staff_user   | INSERT         |
| postgres| public        | staff_user   | REFERENCES     |
| postgres| public        | staff_user   | SELECT         |
| postgres| public        | staff_user   | TRUNCATE       |
| postgres| public        | staff_user   | UPDATE         |
| postgres| public        | transaction  | DELETE         |
| postgres| public        | transaction  | INSERT         |
| postgres| public        | transaction  | REFERENCES     |
| postgres| public        | transaction  | SELECT         |
| postgres| public        | transaction  | TRUNCATE       |
| postgres| public        | transaction  | UPDATE         |
| postgres| public        | vehicle      | DELETE         |
| postgres| public        | vehicle      | INSERT         |
| postgres| public        | vehicle      | REFERENCES     |
| postgres| public        | vehicle      | SELECT         |
| postgres| public        | vehicle      | TRUNCATE       |
| postgres| public        | vehicle      | UPDATE         |

(35 rows)