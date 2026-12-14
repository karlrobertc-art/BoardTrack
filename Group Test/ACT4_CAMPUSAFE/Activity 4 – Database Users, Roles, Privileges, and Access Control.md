# **Activity 4 – Database Users, Roles, Privileges, and Access Control**

**Project:** CampusSafe – Campus Hazard & Safety Reporting System  
**Database:** grp07_campussafedb  
**DBMS:** PostgreSQL  
**Activity:** Database Administration – Access Control

## **1\. Introduction**

This activity focused on examining and evaluating the database access-control configuration of the CampusSafe system using PostgreSQL. The main objective was to understand how database users, group roles, and privileges are organized to protect application data and prevent unauthorized database operations.

The inspection covered the existing PostgreSQL roles, login accounts, role memberships, and permissions assigned to the database, schema, tables, and sequences. Particular attention was given to the runtime, read-only, and backup accounts because each account serves a different purpose within the system.

The activity also evaluated the implementation of the Principle of Least Privilege (PoLP), which ensures that each database account receives only the permissions necessary for its assigned responsibilities.

## **2\. Database Role and Account Structure**

CampusSafe uses a role-based access-control structure in PostgreSQL. Instead of assigning individual privileges separately to every login account, the system uses group roles to organize permissions.

The database contains three primary group roles:

| **Group Role**     | **Login Account**   | **Purpose**                                                  |
| ------------------ | ------------------- | ------------------------------------------------------------ |
| `app_runtime_grp`  | `campussafe_app`    | Used by the PHP application for regular database operations. |
| ---                | ---                 | ---                                                          |
| `app_readonly_grp` | `campussafe_report` | Used for read-only reporting and database inspection.        |
| ---                | ---                 | ---                                                          |
| `app_backup_grp`   | `campussafe_backup` | Used for logical database backup operations.                 |
| ---                | ---                 | ---                                                          |

The group roles are configured with NOLOGIN, meaning they are not intended to connect directly to the database. Instead, the individual login accounts inherit their assigned permissions through role membership.

This structure makes database administration easier because permissions can be managed at the group-role level rather than repeatedly assigned to individual accounts.

## **3\. Role Privileges and Access Permissions**

The three primary accounts have different access levels based on their responsibilities.

### **3.1 Runtime Account – campussafe_app**

The runtime account is used by the CampusSafe PHP application to communicate with PostgreSQL through PDO.

Its assigned permissions include:

- CONNECT to the CampusSafe database.
- USAGE on the public schema.
- SELECT, INSERT, and UPDATE on application tables.
- DELETE on selected attachment and assignment tables.
- USAGE and SELECT on database sequences.

The runtime account is intentionally restricted from deleting hazard reports and user records. It also does not receive administrative privileges for creating or dropping database objects.

This arrangement allows the application to perform its normal operations without giving its database connection unnecessary administrative access.

### **3.2 Read-Only Account – campussafe_report**

The read-only account is intended for reporting, auditing, and database inspection.

Its assigned permissions include:

- CONNECT to the CampusSafe database.
- USAGE on the public schema.
- SELECT on authorized operational tables.
- Read access to hazard reports, categories, campus locations, assignments, maintenance actions, attachments, and report history.

The account does not have INSERT, UPDATE, or DELETE privileges.

It is also restricted from accessing the app_user table, which contains sensitive user information such as password hashes.

This restriction helps protect authentication-related data while still allowing authorized inspection of operational records.

### **3.3 Backup Account – campussafe_backup**

The backup account is intended for logical database backup operations, particularly those performed using PostgreSQL's pg_dump utility.

Its assigned permissions include:

- CONNECT to the CampusSafe database.
- USAGE on the public schema.
- SELECT on database tables.
- SELECT on database sequences.

The account does not have permission to insert, update, or delete application records. It is also restricted from modifying the database structure.

Separating backup access from the regular application account helps prevent unnecessary modification privileges during backup operations.

## **4\. Database Privilege Inspection**

The database access-control configuration was examined at different permission levels to understand how PostgreSQL manages database security.

The following areas were included in the inspection:

**4.1 Database-Level Privileges**

Database connection permissions were reviewed to determine which accounts were authorized to connect to grp07_campussafedb.

The CONNECT privilege controls whether a role can establish a connection to a particular database.

**4.2 Schema-Level Privileges**

The public schema was examined to determine whether the assigned roles had the required USAGE permission.

The USAGE privilege allows a role to access objects within the schema when the necessary object-level permissions are also granted.

**4.3 Table-Level Privileges**

Table permissions were inspected to identify which accounts could perform SELECT, INSERT, UPDATE, and DELETE operations.

The inspection confirmed that the runtime, read-only, and backup roles follow different permission assignments according to their intended functions.

**4.4 Sequence-Level Privileges**

Sequence permissions were also included because CampusSafe uses PostgreSQL-generated identifiers for records.

The USAGE and SELECT privileges allow authorized accounts to work with the required sequences when performing permitted database operations.

## **5\. Application-Level and Database-Level Access Control**

Another important part of the inspection was understanding the difference between application roles and PostgreSQL database roles.

CampusSafe implements application-level role checking through its authentication component, src/auth/Auth.php.

The application identifies authenticated users and checks their assigned roles before allowing access to protected pages and operations.

Examples include:

- Students and faculty members submitting hazard reports.
- Maintenance personnel handling assigned work orders.
- Administrators managing reports, users, and system information.
- Auditors reviewing records and system information.

These application roles are different from PostgreSQL login accounts.

Human users access the system through the application, while the PHP runtime account communicates with the database. This separation prevents the need to create a separate PostgreSQL login for every application user.

## **6\. Principle of Least Privilege Evaluation**

Based on the examined configuration, CampusSafe follows the Principle of Least Privilege by separating database permissions according to account responsibilities.

The following observations were identified:

1. **Restricted Runtime Access:** The application account can perform its required database operations but cannot directly delete important hazard reports or user records.
2. **Read-Only Protection:** The reporting account is restricted from modifying database records and accessing the user credentials table.
3. **Separate Backup Access:** The backup account has read access needed for backup operations without receiving regular data modification privileges.
4. **Role-Based Permission Management:** Group roles simplify the administration of privileges and reduce the need for individual permission assignments.
5. **Separation of Responsibilities:** Application authentication and PostgreSQL database permissions operate at different levels, providing additional control over system access.

These configurations help reduce the possibility of accidental data modification and unauthorized database operations.

## **7\. Conclusion**

The Activity 4 inspection provided a clearer understanding of how CampusSafe manages database users, group roles, and access privileges through PostgreSQL. The examination covered the runtime, read-only, and backup accounts, including their memberships and permissions on the database, schema, tables, and sequences.

The existing configuration demonstrates a structured approach to database access control. Each account has a defined purpose, and its assigned permissions are limited according to the operations it needs to perform.

Overall, the CampusSafe database access-control design follows the Principle of Least Privilege through role separation, restricted table permissions, and protection of sensitive user information. These configurations help maintain database security while allowing the application and its supporting operations to function properly.

**Overall Assessment:** The inspected access-control configuration demonstrates the intended separation of database responsibilities and least-privilege permissions.