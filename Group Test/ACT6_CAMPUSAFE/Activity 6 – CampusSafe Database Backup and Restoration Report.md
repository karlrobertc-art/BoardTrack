# **Activity 6 – CampusSafe Database Backup and Restoration Report**

**Overall Status:** Passed  
**Testing Date:** December 2026  
**Testing Environment:** Windows / PostgreSQL  
**Database System:** PostgreSQL  
**Backup Method:** Custom-Format Backup using pg_dump

## **1\. Introduction**

This activity covers the database backup and restoration process performed for the CampusSafe system using PostgreSQL utilities. The primary objective was to create a reliable backup of the CampusSafe database and verify whether the generated backup could be restored successfully in a separate testing environment.

The backup was created using PostgreSQL's pg_dump utility with the custom-format option. The resulting archive was inspected using pg_restore --list to examine the database objects included in the backup. A separate test database was then prepared to perform the restoration without modifying or affecting the original CampusSafe database.

The evaluation focused on backup creation, archive inspection, database restoration, and verification of the restored database structure.

## **2\. Database Backup Preparation**

Before performing the backup operation, the CampusSafe database environment was prepared to ensure that the backup could be generated using PostgreSQL command-line utilities.

PostgreSQL's pg_dump utility was used to create a custom-format backup archive. This format stores the database backup in an archive that can later be inspected and restored using pg_restore.

The backup preparation involved the following procedures:

- Identifying the CampusSafe database to be backed up.
- Preparing the PostgreSQL environment.
- Executing the pg_dump utility.
- Generating a custom-format database backup archive.
- Confirming the availability of the generated backup file.

The custom-format backup was selected because it supports selective restoration and provides an archive structure that can be examined before performing the recovery process.

## **3\. Backup Archive Inspection**

After the backup was generated, the archive was inspected using PostgreSQL's pg_restore --list command.

This command displayed the table of contents of the backup archive, allowing the database objects included in the backup to be reviewed before restoration.

The inspection was performed to determine whether the archive contained the expected database components and whether it could be recognized by PostgreSQL's restoration utility.

The following areas were considered during the inspection:

- Availability of the generated backup archive.
- Recognition of the custom-format archive by PostgreSQL.
- Presence of expected database objects in the archive.
- Availability of the archive contents for the restoration process.

This procedure provided an initial verification of the backup archive before proceeding with database restoration.

## **4\. Database Restoration and Testing**

To evaluate the recovery process, the backup archive was restored into a separate test database.

A separate database was used to prevent the restoration procedure from modifying the original CampusSafe database. This provided an isolated environment where the recovery process could be performed without affecting the existing development database.

PostgreSQL's pg_restore utility was used to restore the contents of the custom-format backup into the prepared test database.

The restoration process involved the following procedures:

1. Preparing a separate PostgreSQL test database.
2. Selecting the generated CampusSafe backup archive.
3. Executing the restoration process using pg_restore.
4. Allowing PostgreSQL to recreate the database objects included in the archive.
5. Inspecting the restored database after the operation.

After restoration, the database was checked to confirm whether the expected tables were present in the test database.

## **5\. Backup and Restoration Results**

The backup and restoration procedures were evaluated based on the following areas:

| **Testing Area**             | **Result** | **Observation**                                                  |
| ---------------------------- | ---------- | ---------------------------------------------------------------- |
| Database Backup Creation     | Passed     | Custom-format backup was generated using pg_dump.                |
| ---                          | ---        | ---                                                              |
| Backup Archive Inspection    | Passed     | Archive contents were inspected using pg_restore --list.         |
| ---                          | ---        | ---                                                              |
| Test Database Preparation    | Passed     | A separate database was prepared for restoration.                |
| ---                          | ---        | ---                                                              |
| Database Restoration         | Passed     | Backup archive was restored into the separate test database.     |
| ---                          | ---        | ---                                                              |
| Table Verification           | Passed     | Expected database tables were checked after restoration.         |
| ---                          | ---        | ---                                                              |
| Original Database Protection | Passed     | Restoration was performed separately from the original database. |
| ---                          | ---        | ---                                                              |

**Overall Assessment:** The database backup and restoration procedures were completed successfully based on the documented operations and table verification.

## **6\. Technical Assessment**

Based on the performed procedures, the CampusSafe database demonstrated a basic backup and recovery workflow using PostgreSQL database utilities.

The successful generation of the custom-format archive demonstrated that the database could be backed up using pg_dump. The subsequent archive inspection using pg_restore --list also provided a way to review the database objects stored in the backup before restoration.

Restoring the archive into a separate test database demonstrated the importance of using an isolated environment when evaluating database recovery procedures. This approach reduced the risk of accidentally modifying the original database during testing.

The verification of the expected tables also provided an initial indication that the database structure had been recovered. However, additional validation of restored records, constraints, relationships, indexes, sequences, and database access privileges would provide a more comprehensive assessment of the recovery process.

For improved database reliability, CampusSafe could benefit from maintaining regular backup copies, storing backup archives in a separate location, and periodically performing restoration tests. These practices would help ensure that database backups remain available and usable when recovery becomes necessary.

## **7\. Conclusion**

The CampusSafe database successfully completed the documented backup and restoration procedures using PostgreSQL utilities. A custom-format backup archive was generated through pg_dump, inspected using pg_restore --list, and restored into a separate test database without directly affecting the original database.

The verification of the expected tables confirmed that the restored database contained the anticipated table structures. This activity demonstrated the importance of maintaining database backups and testing their restoration in an isolated environment rather than relying solely on the successful creation of backup files.

Although the basic restoration process was completed successfully, further verification of database records, constraints, relationships, and access privileges would provide stronger assurance of backup completeness and recovery reliability.

**Final Result: PASSED**