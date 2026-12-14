# **ACTIVITY 4 TECHNICAL EVIDENCE DOSSIER**

**Group 07 – CampusSafe: Campus Hazard & Safety Reporting System  
Activity:** Database Users, Roles, Privileges, and Access Control  
**Database Management System:** PostgreSQL 18.6  
**Database Name:** grp07_campussafedb  
**Database Schema:** public  
**Evidence Count:** 8

## **1\. Introduction**

This activity focuses on examining the database users, group roles, privileges, and access-control configuration of the CampusSafe system using PostgreSQL 18.6.

The main objective is to understand how database access is organized and how permissions are assigned to different accounts based on their responsibilities within the system.

The activity covers PostgreSQL role properties, role memberships, database tables, table-level privileges, schema permissions, sequence privileges, login account configuration, and permission verification.

These procedures are important because database access control helps protect application data from unauthorized access and unnecessary modifications. By separating database responsibilities, the system can follow the Principle of Least Privilege, where each account receives only the permissions required for its intended operations.

## **2\. Evidence Documentation**

### **Evidence 4.1 – PostgreSQL Role Properties**

**Screenshot Filename:** A4-01_Role_Properties.png.png

**Description of Evidence:**

This evidence documents the inspection of PostgreSQL role properties using the pg_roles system catalog.

The query retrieves information about the six CampusSafe database roles:

- app_runtime_grp
- app_readonly_grp
- app_backup_grp
- campussafe_app
- campussafe_report
- campussafe_backup

The inspection includes the following role properties:

- rolcanlogin – Determines whether a role can log in to PostgreSQL.
- rolsuper – Identifies whether a role has superuser privileges.
- rolcreatedb – Determines whether a role can create databases.
- rolcreaterole – Determines whether a role can create or manage other roles.
- rolvaliduntil – Displays the expiration date of a role's password, if configured.

The results identified six database roles registered in the CampusSafe PostgreSQL environment.

**Purpose:**

This evidence demonstrates how PostgreSQL role properties can be inspected to understand the capabilities and restrictions of database accounts.

Examining these properties helps determine whether database roles have appropriate login and administrative permissions. It also provides an initial basis for evaluating whether unnecessary administrative privileges have been assigned.

### **Evidence 4.2 – Database Role Memberships**

**Screenshot Filename:** A4-02_Role_Memberships.png.png

**Description of Evidence:**

This evidence documents the inspection of role memberships using the PostgreSQL system catalogs pg_auth_members and pg_roles.

The query uses JOIN operations to identify the relationship between login accounts and their assigned group roles.

The inspection identified the following membership assignments:

| **Login Account**   | **Assigned Group Role** |
| ------------------- | ----------------------- |
| `campussafe_app`    | `app_runtime_grp`       |
| ---                 | ---                     |
| `campussafe_report` | `app_readonly_grp`      |
| ---                 | ---                     |
| `campussafe_backup` | `app_backup_grp`        |
| ---                 | ---                     |

These memberships show how individual login accounts receive their database permissions through the corresponding group roles.

Instead of assigning all permissions directly to individual accounts, PostgreSQL allows privileges to be organized through group-role membership.

**Purpose:**

This evidence demonstrates the role membership structure implemented in the CampusSafe database.

It helps verify whether each login account is associated with the correct group role and provides a clearer understanding of how database permissions are distributed.

This approach also simplifies database administration because privileges can be maintained at the group-role level.

### **Evidence 4.3 – Database Schema and Tables**

**Screenshot Filename:** A4-03_Schema_and_Tables.png.png

**Description of Evidence:**

This evidence documents the inspection of the database tables under the public schema using the PostgreSQL information_schema.tables view.

The query retrieves the schema name, table name, and table type of the available database tables.

The inspection returned nine base tables:

| **No.** | **Table Name**          |
| ------- | ----------------------- |
| 1       | `app_user`              |
| ---     | ---                     |
| 2       | `assignment`            |
| ---     | ---                     |
| 3       | `attachment`            |
| ---     | ---                     |
| 4       | `campus_location`       |
| ---     | ---                     |
| 5       | `hazard_category`       |
| ---     | ---                     |
| 6       | `hazard_report`         |
| ---     | ---                     |
| 7       | `maintenance_action`    |
| ---     | ---                     |
| 8       | `report_status_history` |
| ---     | ---                     |
| 9       | `role`                  |
| ---     | ---                     |

All nine records were identified as BASE TABLE objects under the public schema.

The inspection provides an overview of the database structure and identifies the tables involved in the CampusSafe application's operations.

**Purpose:**

This evidence demonstrates that the CampusSafe database contains the expected application tables within its public schema.

Identifying these tables is important before examining table-level permissions because database administrators need to understand which objects are included in the access-control configuration.

### **Evidence 4.4 – Table-Level Privileges**

**Screenshot Filename:** A4-04_Table_Privileges.png.png

**Description of Evidence:**

This evidence documents the inspection of table-level privileges assigned to the CampusSafe group roles.

The displayed results identify the grantees, corresponding table names, and privilege types assigned to the database objects.

The inspection covers the following PostgreSQL privileges:

- SELECT – Allows retrieving records from a table.
- INSERT – Allows adding new records.
- UPDATE – Allows modifying existing records.
- DELETE – Allows removing records.

The visible results show that the backup and read-only roles have SELECT privileges on multiple application tables.

The runtime role has a different permission structure, with visible SELECT, INSERT, UPDATE, and selected DELETE privileges across different tables.

For example, the displayed results include DELETE privileges on the assignment and attachment tables. The runtime role also has SELECT and INSERT privileges on several operational tables.

This demonstrates that the permissions are distributed according to the intended responsibilities of each group role rather than applying identical privileges to every account.

**Purpose:**

This evidence demonstrates how PostgreSQL table-level privileges can be inspected to evaluate database access restrictions.

It helps identify which group roles can retrieve, add, modify, or delete records from application tables.

The inspection also provides a basis for evaluating whether the runtime, read-only, and backup roles follow the intended access-control structure.

### **Evidence 4.5 – Schema-Level Privileges**

**Screenshot Filename:** A4-05_Schema_Privileges.png.png

**Description of Evidence:**

This evidence documents the inspection of schema-level permissions using PostgreSQL's has_schema_privilege() function.

The query evaluates the permissions of the following group roles on the public schema:

- app_runtime_grp
- app_readonly_grp
- app_backup_grp

Two permission types were examined:

- USAGE – Determines whether a role can access objects within the schema, subject to the required object-level privileges.
- CREATE – Determines whether a role can create new objects within the schema.

The query returns the role name, schema name, and Boolean results for the USAGE and CREATE permission checks.

The inspection produced three records, corresponding to the three group roles.

**Purpose:**

This evidence demonstrates how PostgreSQL schema-level privileges can be checked independently of table-level permissions.

It helps determine whether the group roles have the necessary access to the public schema and whether they are allowed to create database objects.

This is important because schema permissions and table permissions serve different purposes in PostgreSQL access control.

### **Evidence 4.6 – Sequence Privileges**

**Screenshot Filename:** A4-06_Sequence_Privileges.png.png

**Description of Evidence:**

This evidence documents the inspection of PostgreSQL sequence privileges associated with the CampusSafe database tables.

The results identify the sequence names and the corresponding group roles included in the privilege inspection.

The inspected sequences include:

- app_user_user_id_seq
- assignment_assignment_id_seq
- attachment_attachment_id_seq
- campus_location_location_id_seq
- hazard_category_category_id_seq
- hazard_report_report_id_seq
- maintenance_action_action_id_seq
- report_status_history_history_id_seq
- role_role_id_seq

The inspection covered the three group roles:

- app_runtime_grp
- app_readonly_grp
- app_backup_grp

A total of 27 role-and-sequence combinations were returned.

The displayed privilege categories included SELECT, USAGE, and UPDATE.

These permissions are relevant because PostgreSQL sequences are commonly used to generate unique identifiers for newly inserted database records.

**Purpose:**

This evidence demonstrates the inspection of sequence-level access