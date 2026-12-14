# **ACTIVITY 5 TECHNICAL EVIDENCE DOSSIER**

**Group 07 – CampusSafe System  
Activity:** Database Monitoring, Inspection, and Maintenance  
**DBMS:** PostgreSQL 18.6  
**Database:** grp07_campussafedb  
**Schema:** public  
**Number of Technical Evidence:** 6

## **1\. Introduction**

This document presents the technical evidence collected during the inspection of the CampusSafe PostgreSQL database. The activity used SQL queries to examine the database baseline, active sessions, table statistics, indexes, constraints, and database objects.

Each evidence item contains the screenshot filename, the SQL operation shown, the actual output visible in the screenshot, and its purpose.

## **2\. Evidence Documentation**

### **Evidence 5.1 – Database Baseline**

**Screenshot Filename:** A5-01_Database_Baseline.png.webp

**Description of Evidence:**

This screenshot shows the execution of a PostgreSQL query that retrieves the current database name, PostgreSQL version, database size, and number of base tables in the public schema.

The query uses current_database(), version(), pg_database_size(), and a subquery from information_schema.tables.

The displayed output contains the following results:

- Database Name: grp07_campussafedb
- PostgreSQL Version: PostgreSQL 18.6 on x86_64-windows, 64-bit
- Database Size: 8974 kB
- Public Table Count: 9

**Purpose:**

To establish the database baseline by recording its name, PostgreSQL version, current size, and total number of public base tables.

### **Evidence 5.2 – Active Database Sessions**

**Screenshot Filename:** A5-02_Active_Database_Sessions.png.webp

**Description of Evidence:**

This screenshot shows the execution of a query that retrieves database session information. The displayed columns include process ID, username, database name, application name, client address, connection state, wait event type, wait event, query start time, and query preview.

The visible output contains two session records:

- PID 16164 – User postgres, database grp07_campussafedb, application psql, client address ::1, and state active.
- PID 26704 – User postgres, database grp07_campussafedb, application psql, client address ::1, and state idle. The displayed wait event type is Client, and the wait event is ClientRead.

The screenshot also shows query previews and their corresponding start times.

**Purpose:**

To inspect the database sessions and document the connection details and session states returned by PostgreSQL during the inspection.

### **Evidence 5.3 – Table Size Statistics**

**Screenshot Filename:** A5-03_Table_Size_Statistics.png.webp

**Description of Evidence:**

This screenshot shows a query using PostgreSQL's pg_stat_user_tables view. It retrieves the schema name, table name, estimated live rows, estimated dead rows, and total table size using pg_total_relation_size() and pg_size_pretty().

The query output lists nine tables under the public schema:

| **Table Name**        | **Estimated Rows** | **Estimated Dead Rows** | **Total Size** |
| --------------------- | ------------------ | ----------------------- | -------------- |
| hazard_report         | 16                 | 0                       | 112 kB         |
| ---                   | ---                | ---                     | ---            |
| assignment            | 12                 | 0                       | 72 kB          |
| ---                   | ---                | ---                     | ---            |
| app_user              | 6                  | 0                       | 64 kB          |
| ---                   | ---                | ---                     | ---            |
| hazard_category       | 6                  | 0                       | 48 kB          |
| ---                   | ---                | ---                     | ---            |
| maintenance_action    | 9                  | 0                       | 48 kB          |
| ---                   | ---                | ---                     | ---            |
| report_status_history | 60                 | 0                       | 48 kB          |
| ---                   | ---                | ---                     | ---            |
| attachment            | 5                  | 0                       | 48 kB          |
| ---                   | ---                | ---                     | ---            |
| role                  | 5                  | 0                       | 48 kB          |
| ---                   | ---                | ---                     | ---            |
| campus_location       | 10                 | 0                       | 32 kB          |
| ---                   | ---                | ---                     | ---            |

The output shows zero estimated dead rows for all nine listed tables.

**Purpose:**

To record the estimated row counts and storage sizes of the database tables and document the table statistics returned during the inspection.

### **Evidence 5.4 – Index Inventory**

**Screenshot Filename:** A5-04_Index_Inventory.png.webp

**Description of Evidence:**

This screenshot shows the inspection of indexes under the public schema. The displayed query output contains the schema name, table name, index name, and index definition.

The visible index records include:

- app_user: app_user_email_key, app_user_pkey, and app_user_username_key
- assignment: assignment_pkey, assignment_report_id_maintenance_user_id_key, idx_assign_maint, and idx_assign_report
- attachment: attachment_pkey and idx_attach_report
- campus_location: campus_location_pkey
- hazard_category: hazard_category_category_name_key and hazard_category_pkey
- hazard_report: hazard_report_pkey, idx_report_category, idx_report_location, idx_report_reporter, idx_report_status, and idx_report_submitted

The screenshot shows part of the index inventory, with additional output available beyond the displayed portion.

**Purpose:**

To inspect and document the existing index names, associated tables, and index definitions in the public schema.

### **Evidence 5.5 – Constraint Inventory**

**Screenshot Filename:** A5-05_Constraint_Inventory.png.png

**Description of Evidence:**

This screenshot shows the inspection of database constraints. The displayed query output includes the table name, constraint name, constraint type, column name, referenced table, and referenced column.

The visible records include the following constraint types:

- CHECK
- FOREIGN KEY
- PRIMARY KEY
- UNIQUE

Examples shown in the screenshot include:

- app_user_pkey – PRIMARY KEY on user_id.
- app_user_role_id_fkey – FOREIGN KEY connecting app_user.role_id to role.role_id.
- app_user_email_key – UNIQUE constraint on email.
- app_user_username_key – UNIQUE constraint on username.
- assignment_pkey – PRIMARY KEY on assignment_id.
- assignment_assigned_by_user_id_fkey – FOREIGN KEY connecting assigned_by_user_id to app_user.user_id.
- assignment_maintenance_user_id_fkey – FOREIGN KEY connecting maintenance_user_id to app_user.user_id.
- assignment_report_id_fkey – FOREIGN KEY connecting report_id to hazard_report.report_id.

The screenshot also displays several CHECK constraints on the app_user and assignment tables, along with the beginning of the attachment table constraints. The output is partially displayed and does not show the complete inventory.

**Purpose:**

To document the visible database constraints and show how primary keys, foreign keys, unique constraints, and check constraints are defined in the inspected tables.

### **Evidence 5.6 – Database Object Summary**

**Screenshot Filename:** A5-06_Database_Object_Summary.png.webp

**Description of Evidence:**

This screenshot shows a SQL query that counts four types of database objects under the public schema. The query uses UNION ALL to combine the counts from information_schema.tables, information_schema.views, pg_indexes, and information_schema.sequences.

The displayed output contains the following results:

| **Object Type** | **Object Count** |
| --------------- | ---------------- |
| Tables          | 9                |
| ---             | ---              |
| Views           | 0                |
| ---             | ---              |
| Indexes         | 24               |
| ---             | ---              |
| Sequences       | 9                |
| ---             | ---              |

The query returns four rows, showing the total count for each database object type.

**Purpose:**

To summarize the number of tables, views, indexes, and sequences recorded in the public schema during the database inspection.

## **3\. Technical Assessment**

| **Evidence** | **Actual Inspection**       | **Recorded Result**                                              |
| ------------ | --------------------------- | ---------------------------------------------------------------- |
| Evidence 5.1 | Database baseline query     | PostgreSQL 18.6, 8974 kB database size, and 9 public tables.     |
| ---          | ---                         | ---                                                              |
| Evidence 5.2 | Active session query        | 2 session records: one active and one idle.                      |
| ---          | ---                         | ---                                                              |
| Evidence 5.3 | Table statistics query      | 9 tables with estimated rows, dead rows, and total sizes.        |
| ---          | ---                         | ---                                                              |
| Evidence 5.4 | Index inventory query       | Visible index names and definitions from the public schema.      |
| ---          | ---                         | ---                                                              |
| Evidence 5.5 | Constraint inventory query  | Visible CHECK, FOREIGN KEY, PRIMARY KEY, and UNIQUE constraints. |
| ---          | ---                         | ---                                                              |
| Evidence 5.6 | Database object count query | 9 tables, 0 views, 24 indexes, and 9 sequences.                  |
| ---          | ---                         | ---                                                              |

## **4\. Database Monitoring and Maintenance Considerations**

The collected results provide a record of the CampusSafe database during the inspection. The baseline query documented its version and size, while the session query showed the two session records returned at that time.

The table statistics showed nine tables with zero estimated dead rows in the displayed output. The index inventory documented existing indexes, while the constraint inventory showed the visible primary key, foreign key, unique, and check constraints.

The database object summary confirmed the counts of tables, views, indexes, and sequences. These results serve as inspection records and can be used as references for future database monitoring and maintenance.

## **5\. Conclusion**

The Activity 5 inspection documented the CampusSafe database using six sets of PostgreSQL query results. The evidence covered its baseline information, active sessions, table statistics, index definitions, constraints, and database object counts.

The collected outputs provide a record of the database structure and activity at the time of inspection. They can support future monitoring and maintenance by providing information about the existing database objects and table statistics.