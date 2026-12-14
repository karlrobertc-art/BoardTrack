# **ACTIVITY 6 TECHNICAL EVIDENCE DOSSIER**

**Group 07 – CampusSafe System  
Activity:** Database Backup and Restoration  
**DBMS:** PostgreSQL 18.6  
**Source Database:** grp07_campussafedb  
**Restoration Database:** grp07_campussafe_restore_test  
**Backup Format:** Custom  
**Number of Technical Evidence:** 4

## **1\. Introduction**

This document presents the technical evidence collected during the backup and restoration of the CampusSafe PostgreSQL database. The activity used PostgreSQL command-line utilities to create a custom-format backup, inspect the generated archive, restore the database into a separate testing environment, and verify the restored database tables.

Each evidence item contains the screenshot filename, the PostgreSQL operation shown, the actual output visible in the screenshot, and its purpose. The collected evidence documents the backup archive and the restoration process performed without directly modifying the original database.

## **2\. Evidence Documentation**

### **Evidence 6.1 – Database Backup Creation**

**Screenshot Filename:** A6-01_Backup_Created.png.webp

**Description of Evidence:**

This screenshot shows the verification of the generated CampusSafe database backup file using the Windows Command Prompt dir command.

The backup file was stored in the project directory:

```
C:\Users\johnrobert\grp07-campussafe
```

The displayed output confirms the presence of the following file:

```
grp07_campussafe_backup.dump
```

The visible file information contains the following results:

- File Name: grp07_campussafe_backup.dump
- File Size: 47,654 bytes
- File Count: 1
- Directory: C:\\Users\\johnrobert\\grp07-campussafe

The screenshot confirms that the generated backup archive was present in the project directory and that its file size was successfully displayed.

**Purpose:**

To document the creation and availability of the CampusSafe database backup file before proceeding with archive inspection and restoration.

### **Evidence 6.2 – Backup Archive Contents**

**Screenshot Filename:** A6-02_Backup_Contents.png.webp

**Description of Evidence:**

This screenshot shows the execution of PostgreSQL's pg_restore --list command to inspect the contents of the generated custom-format backup archive.

The command displayed the archive metadata and selected Table of Contents (TOC) entries. The visible archive information contains the following results:

| **Archive Information** | **Displayed Value**  |
| ----------------------- | -------------------- |
| Source Database         | `grp07_campussafedb` |
| ---                     | ---                  |
| Archive Creation Date   | November 6, 2026     |
| ---                     | ---                  |
| Archive Creation Time   | 15:56:20             |
| ---                     | ---                  |
| TOC Entries             | 118                  |
| ---                     | ---                  |
| Compression             | gzip                 |
| ---                     | ---                  |
| Dump Version            | 1.16-0               |
| ---                     | ---                  |
| Format                  | CUSTOM               |
| ---                     | ---                  |
| Integer Size            | 4 bytes              |
| ---                     | ---                  |
| Offset Size             | 8 bytes              |
| ---                     | ---                  |
| Source Database Version | 18.6                 |
| ---                     | ---                  |
| pg_dump Version         | 18.6                 |
| ---                     | ---                  |

The selected TOC entries displayed in the screenshot include:

- Database schema entry for public.
- Table entries such as app_user, assignment, attachment, campus_location, and hazard_category.
- Associated sequence entries.
- Sequence ownership entries.
- Access-control entries (ACLs).

The screenshot shows part of the archive listing, including the database objects and their corresponding entries.

**Purpose:**

To inspect the generated custom-format backup archive and document its metadata, compression format, database version, and stored database objects before restoration.

### **Evidence 6.3 – Database Restoration into Test Database**

**Screenshot Filename:** A6-03_Restore_Test_Database.png.webp

**Description of Evidence:**

This screenshot shows the execution of PostgreSQL's pg_restore utility to restore the CampusSafe backup archive into a separate test database named grp07_campussafe_restore_test.

The restoration command uses the following options:

- \--verbose – Displays detailed information about the restoration operations.
- \--no-owner – Prevents the restoration of the original object ownership settings.
- \--no-privileges – Excludes the original access privileges from the restoration.
- \-d – Specifies the destination database for the restoration.

The source backup file used in the operation was:

```
grp07_campussafe_backup.dump
```

The visible command output shows PostgreSQL executing restoration operations and creating database objects, including:

**Tables:**

- app_user
- assignment
- attachment
- campus_location
- hazard_category
- hazard_report
- maintenance_action
- report_status_history
- role

**Sequences:**

- app_user_user_id_seq
- assignment_assignment_id_seq
- attachment_attachment_id_seq
- campus_location_location_id_seq
- hazard_category_category_id_seq
- hazard_report_report_id_seq
- maintenance_action_action_id_seq
- report_status_history_history_id_seq
- role_role_id_seq

The displayed output also shows sequence ownership assignments and default values being created for the corresponding table columns.

**Purpose:**

To document the execution of the database restoration process and show the recreation of the CampusSafe tables, sequences, ownership assignments, and default values in a separate testing database.

### **Evidence 6.4 – Restored Database Table Verification**

**Screenshot Filename:** A6-04_Restore_Verification.png.webp

**Description of Evidence:**

This screenshot shows the execution of a PostgreSQL query against the information_schema.tables view to verify the tables present in the restored CampusSafe database.

The query retrieves the table names from the public schema of grp07_campussafe_restore_test. It filters the results using the BASE TABLE table type and arranges the returned table names alphabetically.

The displayed output contains the following nine tables:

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

The query returned a total of nine rows, confirming that the expected public-schema base tables were present in the restored database.

**Purpose:**

To verify the presence of the expected CampusSafe database tables after restoration and document the resulting database structure in the separate testing environment.

## **3\. Technical Assessment**

| **Evidence** | **Actual Inspection**          | **Recorded Result**                                                                                                |
| ------------ | ------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Evidence 6.1 | Backup file verification       | grp07_campussafe_backup.dump was present with a file size of 47,654 bytes.                                         |
| ---          | ---                            | ---                                                                                                                |
| Evidence 6.2 | Backup archive inspection      | Custom-format archive with gzip compression, 118 TOC entries, and PostgreSQL version 18.6.                         |
| ---          | ---                            | ---                                                                                                                |
| Evidence 6.3 | Database restoration           | PostgreSQL displayed the creation of nine tables, associated sequences, ownership assignments, and default values. |
| ---          | ---                            | ---                                                                                                                |
| Evidence 6.4 | Restored database verification | Nine expected public-schema base tables were returned by the verification query.                                   |
| ---          | ---                            | ---                                                                                                                |

The collected evidence documents the major stages of the CampusSafe database backup and restoration process. The backup file verification established the availability of the generated archive, while the archive inspection provided information about its format, compression, and stored database objects.

The restoration evidence showed PostgreSQL processing the archived objects in the separate testing database. The final verification query returned nine public-schema tables, confirming that the expected table structures were present after restoration.

## **4\. Database Backup and Recovery Considerations**

The collected results demonstrate the importance of maintaining database backups and testing their restoration in a separate environment.

The custom-format backup provided an archive that could be inspected before restoration. The use of pg_restore --list also allowed the database objects included in the archive to be reviewed before performing the recovery operation.

The separate restoration database helped prevent accidental modifications to the original CampusSafe database during testing. Furthermore, the use of the --no-owner and --no-privileges options allowed the restoration to be performed without applying the original ownership and access-privilege settings.

The verification of the nine expected tables provided evidence that the database structure was restored. However, additional checks involving actual table records, constraints, relationships, indexes, sequences, and access privileges would provide a more complete assessment of the recovery process.

These procedures can serve as a reference for future database maintenance, backup management, and recovery testing of the CampusSafe system.

## **5\. Conclusion**

The Activity 6 procedures documented the CampusSafe database backup and restoration process through four sets of technical evidence. The evidence covered backup file verification, archive inspection, database restoration, and verification of the restored tables.

The collected outputs confirmed the availability of the custom-format backup archive, showed its database object entries, documented the restoration operations, and verified the presence of nine expected tables in the separate testing database.

The activity demonstrated the importance of maintaining database backups and validating their restoration in an isolated environment. The results provide a technical record of the recovery procedure and can serve as a reference for future database backup and maintenance activities.

**Final Result: PASSED**