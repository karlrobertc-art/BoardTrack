SELECT current_database() AS database_name,
       version() AS postgresql_version;
SELECT pg_size_pretty(pg_database_size(current_database())) AS database_size;
| schemaname | tablename |
|------------|-----------|
| public     | parking_zone |
| public     | payment    |
| public     | staff_user  |
| public     | transaction |
| public     | vehicle    |

SELECT pid, 
       usename, 
       state, 
       query 
FROM pg_stat_activity 
WHERE datname = current_database();