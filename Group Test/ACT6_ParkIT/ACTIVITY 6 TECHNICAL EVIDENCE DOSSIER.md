# **ACTIVITY 6 TECHNICAL EVIDENCE DOSSIER** 

## **Group 02 – Park-It: Parking Management System** 

**Activity:** Database Backup, Restoration, and Recovery Verification **Database Management System:** PostgreSQL 18.6 **Database Schema:** public **Evidence Count:** 4 

## **1. Introduction** 

This activity focuses on database backup, restoration, and recovery verification for the Park-It Smart Parking System using PostgreSQL 18.6. 

The main objective is to demonstrate how database information can be protected through logical backups and restored into a separate testing environment. 

The activity covers backup creation using pg_dump , archive inspection using pg_restore , database restoration, and verification of the restored database structure and records. 

These procedures are important because database backups provide a recovery copy that can be used when the original database becomes unavailable, damaged, or affected by unexpected data loss. 

## **2. Evidence Documentation** 

### **Evidence 6.1 – Backup Creation and Checksum** 

**Screenshot Filename:** A6-01_Backup_Creation_and_Checksum.png 

#### **Description of Evidence:** 

This evidence documents the creation of a PostgreSQL logical backup using the pg_dump utility with the custom archive format. 

The generated backup file is named parkit_backup.dump . The file information and SHA-256 checksum are also recorded to provide additional information about the backup file. 

The custom archive format allows database objects to be inspected and selected during restoration using PostgreSQL's pg_restore utility. 

The SHA-256 checksum serves as a file integrity reference. By calculating the checksum again later, the administrator can determine whether the backup file has changed since the original checksum was generated. 

#### **Purpose:** 

This evidence demonstrates the database backup process and the importance of maintaining a separate recovery copy of project data. 

The backup provides a means of recovering database information if the original database becomes unavailable or experiences data loss. 

The checksum provides an additional integrity check, although it does not independently prove that the backup can be restored successfully. 

### **Evidence 6.2 – Backup Archive Inspection** 

**Screenshot Filename:** A6-02_Backup_Archive_Inspection.png 

#### **Description of Evidence:** 

This evidence documents the inspection of the PostgreSQL custom-format backup archive using the pg_restore -l command. 

The archive listing provides information about the database objects included in the backup, which may include: 

- Tables 

- Table data 

- Sequences 

- Primary key constraints 

- Foreign key constraints 

- Indexes 

- Other available database objects 

The inspection helps determine whether the backup archive can be opened and whether its database contents can be examined before restoration. 

#### **Purpose:** 

The purpose of this evidence is to verify that the generated backup archive is readable and that its contents can be inspected. 

Archive inspection is an important preparation step because it provides an overview of the database objects available for recovery. 

It also helps administrators identify whether the backup contains the expected database structure before proceeding with restoration. 

### **Evidence 6.3 – Restore and Database Verification** 

**Screenshot Filename:** A6-03_Restore_and_Database_Verification.png 

#### **Description of Evidence:** 

This evidence documents the restoration of the PostgreSQL backup into a separate testing database named grp_parkit_restore_test . 

The restored database is examined to determine whether the expected database tables and records are available after the restoration process. 

The verification covers the following tables: 

|**Table Name**|**Verification Purpose**|
|---|---|
|vehicle|Checks the availability of vehicle records.|
|parking_zon<br>e|Checks the availability of parking zone information.|
|staff_user|Checks the availability of staff account records.|
|payment|Checks the availability of payment records.|
|transaction|Checks the availability of parking transaction<br>records.|



Record counts are also examined to provide an initial comparison of the restored database contents against the expected backup data. 

#### **Purpose:** 

This evidence demonstrates the database restoration process and provides an initial verification of the recovered database. 

Using a separate testing database prevents the restoration procedure from overwriting or modifying the original Park-It database. 

It also provides a safe environment for examining the recovered records and database structure. 

### **Evidence 6.4 – Controlled Recovery Simulation** 

**Screenshot Filename:** A6-04_Controlled_Recovery_Simulation.png 

#### **Description of Evidence:** 

This evidence documents the final verification of the restored PostgreSQL testing database. 

The recovery verification focuses on identifying the active database, checking the availability of restored tables, reviewing record counts, and inspecting foreign key constraints. 

The inspection covers the relationships between important database tables and helps determine whether the restored database contains the expected structural components. 

The foreign key inspection is particularly important because relationships between tables help maintain data consistency within the Park-It system. 

#### **Purpose:** 

The purpose of this evidence is to demonstrate the basic recovery validation process after database restoration. 

It provides supporting information that the restored database can be accessed and that its important tables, records, and relational constraints are present. 

Performing these checks within a separate testing database protects the original project database while allowing the administrator to evaluate the recovery copy. 

#### **Verification Consideration:** 

The presence of tables and foreign key constraints provides structural verification, while record counts provide an initial data verification. These checks do not independently prove that every original record or database behavior has been perfectly recovered. 

A complete recovery assessment should also consider data consistency and application-level functionality where required. 

## **3. Technical Assessment** 

The four evidence items demonstrate the major stages of a PostgreSQL backup and recovery workflow. 

|**Evidenc**<br>**e**|**Technical Operation**|**Objective**|
|---|---|---|
|6.1|pg_dump and<br>SHA-256|Create and identify a logical backup.|
|6.2|pg_restore -l|Inspect the contents of the backup archive.|
|6.3|Database Restoration|<sup>Recover database objects and records into a separate</sup><br>database.|
|6.4|Recovery Verification|Examine restored tables, records, and relationships.|



These procedures provide a structured approach to protecting project data and evaluating whether a backup can be used for database recovery. 

## **4. Database Safety and Recovery Considerations** 

The restoration process uses a separate database named grp_parkit_restore_test instead of directly replacing the original project database. 

This approach provides several benefits: 

1. **Data Protection** – The original Park-It database remains separate from the restoration process. 

2. **Backup Verification** – The generated archive can be inspected before restoration. 3. **Recovery Testing** – Restored tables and records can be examined independently. 

4. **Database Integrity** – Foreign key relationships and record availability can be checked. 

5. **Controlled Testing** – Recovery procedures can be evaluated without intentionally damaging the original database. 

Maintaining separate backup files and periodically testing restoration are important practices in database administration. 

## **5. Conclusion** 

Activity 6 demonstrates important PostgreSQL database backup, restoration, and recovery verification procedures for the Park-It Smart Parking System. 

Through the creation of a logical backup, archive inspection, restoration into a separate testing database, and verification of restored records and relationships, the activity provides a practical understanding of database recovery operations. 

The use of a separate restoration database also helps protect the original project data while allowing the administrator to evaluate the backup independently. 

Overall, these procedures demonstrate the importance of maintaining reliable database backups and verifying their usability before relying on them for actual recovery situations. 

**Final Assessment:** Database backup, archive inspection, restoration, and recovery verification documented through four technical evidence items. Successful recovery claims must be supported by actual command outputs and verification results. 

