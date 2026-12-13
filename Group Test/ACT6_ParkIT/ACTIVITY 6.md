# **ACTIVITY 6** 

## **Group 02 – Park-It: Parking Management System** 

**Activity:** Database Backup, Restoration, and Recovery Implementation **Database Management System:** PostgreSQL 18.6 **Source Database:** grp_parkitdb **Restoration Database:** grp_parkit_restore_test 

## **1. Objective** 

The objective of this revision is to implement a reliable PostgreSQL database backup and recovery procedure for the Park-It Smart Parking System. 

The implementation includes logical backup creation, SHA-256 checksum generation, backup archive inspection, restoration into a separate testing database, and verification of restored database objects and records. 

The original project database must remain unchanged throughout the recovery testing process. 

## **2. Backup Creation and Integrity Verification** 

### **2.1 Create a PostgreSQL Custom-Format Backup** 

Use the pg_dump utility to create a logical backup of the Park-It database. 

#### **Command:** 

**** pg_dump -U postgres -h localhost -p 5432 -F c -b -v -f "parkit_backup.dump" "grp_parkitdb" 

####  **Explanation:** 

- -U postgres – Specifies the PostgreSQL account. 

- -h localhost – Connects to the local database server. 

- -p 5432 – Specifies the PostgreSQL port. 

- -F c – Uses the custom archive format. 

- -b – Includes large objects. 

- -v – Displays detailed operation messages. 

- -f – Specifies the backup output filename. 

The generated file is parkit_backup.dump . 

### **2.2 Verify Backup File Information** 

Check whether the backup file exists and review its file size. 

 Get-Item .\parkit_backup.dump 

###  **2.3 Generate SHA-256 Checksum** 

Calculate the SHA-256 hash of the backup file. 

- Get-FileHash .\parkit_backup.dump -Algorithm SHA256 

Save the resulting hash for future comparison. 

To verify the file again: 

- Get-FileHash .\parkit_backup.dump -Algorithm SHA256 

The two hash values should match if the file has remained unchanged. 

## **3. Backup Archive Inspection** 

### **3.1 Inspect Archive Contents** 

Use pg_restore to display the database objects included in the custom-format backup. 

- pg_restore -l .\parkit_backup.dump 

###  **3.2 Review Database Objects** 

Check whether the archive contains the expected Park-It database objects, including: 

- parking_zone 

- vehicle 

- transaction 

- payment 

- staff_user 

- Associated sequences and constraints 

- Available indexes and other database objects 

The archive listing should be reviewed before proceeding with restoration. 

## **4. Database Restoration** 

### **4.1 Check the Restoration Database** 

Before creating the testing database, verify whether the target database already exists. 

- SELECT datname 

- FROM pg_database 

WHERE datname = 'grp_parkit_restore_test'; 

If the database does not exist, proceed with its creation. If it already exists, use a different unused testing database name or verify that it is safe to reuse. 

### **4.2 Create a Separate Testing Database** 

Execute the following command in PowerShell: 

 createdb -U postgres -h localhost -p 5432 -T template0 grp_parkit_restore_test 

This creates a separate database for restoration testing. 

### **4.3 Restore the Backup Archive** 

Execute: 

 pg_restore -U postgres -h localhost -p 5432 -v --no-owner --noprivileges -d grp_parkit_restore_test .\parkit_backup.dump 

The --no-owner and --no-privileges options prevent the restoration from depending on the original database owners and grants being available on the testing server. 

The restored database objects will be owned according to the restoring account and the applicable PostgreSQL configuration. 

If preserving the original ownership and grants is specifically required, the appropriate roles and privileges must be prepared before restoration. 

## **5. Restored Database Verification** 

### **5.1 Confirm the Active Database** 

Connect to the restored database: 

 psql -U postgres -h localhost -p 5432 -d grp_parkit_restore_test 

Execute: 

 SELECT current_database() AS database_name, current_user AS connected_user, version() AS postgresql_version; 

The result should identify grp_parkit_restore_test as the active database. 

### **5.2 Verify Restored Tables** 

Execute: 

 SELECT 

table_schema, table_name FROM information_schema.tables WHERE table_schema = 'public' AND table_type = 'BASE TABLE' ORDER BY table_name; 

Confirm that the five expected Park-It tables are present. 

### **5.3 Verify Restored Record Counts** 

Execute: 

 SELECT 'vehicle' AS table_name, COUNT(*) AS total_records FROM vehicle 

UNION ALL SELECT 'parking_zone', COUNT(*) FROM parking_zone UNION ALL SELECT 'staff_user', COUNT(*) FROM staff_user 

UNION ALL SELECT 'payment', COUNT(*) FROM payment 

UNION ALL SELECT 'transaction', COUNT(*) FROM "transaction"; 

Record the results for comparison with the original database. 

### **5.4 Verify Foreign Key Constraints** 

Execute: 

 SELECT conrelid::regclass AS table_name, conname AS constraint_name, 

confrelid::regclass AS referenced_table FROM pg_constraint WHERE contype = 'f' ORDER BY conrelid::regclass::text, conname; 

This identifies the foreign key relationships present in the restored database. 

## **6. Recovery Verification and Validation** 

After restoration, perform the following checks: 

|**Validation Item**|**Expected Result**|
|---|---|
|Backup file creation|Backup file exists|
|SHA-256 verification|Recalculated checksum matches|
|Archive inspection|Archive can be listed|
|Database restoration|Restore completes without errors|
|Active database|Testing database is identified|
|Table verification|Expected tables are available|
|Record verification|Record counts are retrievable|
|Foreign key inspection|Restored relationships are<br>identifiable|
|Original database<br>protection|Original database remains<br>unchanged|



All results must be based on actual command execution. 

## **7. Database Safety Measures** 

The recovery procedure uses a separate testing database to avoid modifying the original Park-It database. 

The following precautions are applied: 

1. The original database is used only as the backup source. 

2. The generated backup file is stored separately. 

3. The checksum is recorded to support file integrity verification. 

4. Archive contents are inspected before restoration. 

5. Restoration is performed in a separate testing database. 

6. The restored records and relationships are inspected independently. 

The testing database should only be reused or removed after confirming that it contains no other required data. 

## **8. Expected Implementation Outcome** 

After successfully completing the procedure, the Park-It database should have: 

- A generated PostgreSQL custom-format backup. 

- A recorded SHA-256 checksum. 

- An inspectable backup archive. 

- A separate restored testing database. 

- Verified database tables and record counts. 

- Identifiable foreign key relationships. 

- An unchanged original project database. 

## **9. Conclusion** 

The Activity 6 revision implements a structured PostgreSQL backup and recovery procedure for the Park-It Smart Parking System. 

By using pg_dump , pg_restore , and PostgreSQL verification queries, the implementation provides a practical method for creating backup copies, inspecting archive contents, restoring database information, and checking the recovered database structure. 

The use of a separate restoration database also protects the original project data during recovery testing. 

This implementation demonstrates how database backup and restoration procedures can support data protection and recovery readiness in a PostgreSQL-based application. 

**Implementation Completion:** Pending actual execution and verification of all procedures. 

