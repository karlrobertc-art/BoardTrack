# **ACTIVITY 5 TECHNICAL EVIDENCE DOSSIER** 

## **Group 02 – Park-It: Parking Management System** 

**Activity:** Database Monitoring, Maintenance, and Performance Optimization **Database Management System:** PostgreSQL 18.6 **Database Schema:** public **Evidence Count:** 4 

## **1. Introduction** 

This activity focuses on monitoring, maintaining, and evaluating the performance of the Park-It Smart Parking System database using PostgreSQL. 

The activity covers database health monitoring, PostgreSQL logging configuration, routine maintenance operations, and query execution plan analysis. 

The primary objective is to understand how PostgreSQL manages database activity, records operational events, maintains table statistics, and executes SQL queries. These procedures are important in identifying possible database performance concerns and maintaining an efficient database environment. 

## **2. Evidence Documentation** 

### **Evidence 5.1 – Database Health and Activity** 

**Screenshot Filename:** A5-01_Database_Health_and_Activity.png 

#### **Description of Evidence:** 

This evidence presents the general condition and current activity of the PostgreSQL database used by the Park-It Smart Parking System. 

The inspection includes the active database name, PostgreSQL server version, database size, available project tables, and active database sessions. 

The pg_stat_activity system view is also examined to identify database connections, connected users, session states, and available query activity information. 

#### **Purpose:** 

This evidence establishes an overview of the database environment and demonstrates the use of PostgreSQL monitoring tools. 

By examining database sessions and storage information, administrators can monitor connection activity, understand current database usage, and identify sessions that may require further investigation. 

### **Evidence 5.2 – PostgreSQL Log Inspection** 

**Screenshot Filename:** A5-02_PostgreSQL_Log_Inspection.png 

#### **Description of Evidence:** 

This evidence documents the PostgreSQL logging configuration used by the database server. 

The inspection covers the following configuration parameters: 

- logging_collector 

- log_destination 

- log_directory 

- log_filename 

These parameters provide information about how PostgreSQL collects log messages, determines their destination, and organizes generated log files. 

#### **Purpose:** 

This evidence demonstrates the importance of database logging in monitoring and troubleshooting. 

PostgreSQL logs can help administrators investigate database errors, connection issues, warnings, and other operational events. Reviewing the logging configuration also helps identify where the corresponding log records can be accessed. 

#### **Verification Note:** 

Configuration inspection and actual log inspection are separate procedures. If actual log entries are required, they should be captured from the configured log directory. No errors or incidents should be reported without supporting log records. 

### **Evidence 5.3 – ANALYZE and VACUUM Maintenance** 

**Screenshot Filename:** A5-03_Analyze_and_Vacuum_Maintenance.png 

#### **Description of Evidence:** 

This evidence documents PostgreSQL maintenance operations using the ANALYZE VERBOSE and VACUUM VERBOSE commands. 

The ANALYZE operation collects statistical information about table contents. PostgreSQL uses these statistics to help its query planner determine suitable execution plans. 

The VACUUM operation performs routine maintenance by making storage occupied by dead tuples available for reuse. 

The VERBOSE option provides additional information about the operations performed on the database tables. 

#### **Purpose:** 

This evidence demonstrates how PostgreSQL maintains table statistics and manages reusable storage. 

These maintenance operations are relevant to the Park-It database because vehicle records, parking transactions, and payment information may continuously increase as the application is used. 

Regular maintenance helps support efficient query planning and proper database housekeeping. 

### **Evidence 5.4 – Query Execution Plan** 

**Screenshot Filename:** A5-04_Query_Execution_Plan.png 

#### **Description of Evidence:** 

This evidence presents the execution plan of a SELECT query performed against the vehicle table. 

The PostgreSQL EXPLAIN command is used to examine how the database plans to retrieve the requested records. 

When EXPLAIN ANALYZE is executed, PostgreSQL also runs the SELECT query and provides actual execution information. 

The execution plan may include: 

- Scan type 

- Estimated rows 

- Actual rows 

- Estimated execution cost 

- Actual execution time 

These details provide information about how PostgreSQL processes the query and accesses the required table records. 

#### **Purpose:** 

This evidence demonstrates how execution plans can be used to evaluate query performance. 

By examining the execution plan, administrators can identify possible performance concerns and determine whether improvements, such as appropriate indexing or query restructuring, may be necessary. 

A sequential scan is not automatically considered inefficient, particularly when working with small tables or queries that retrieve most of the available records. 

## **3. Technical Assessment** 

The four evidence items cover important database administration practices: 

|**Evidenc**<br>**Technical Focus**|**Objective**|
|---|---|



|**e**|||
|---|---|---|
|5.1|Database Monitoring|Inspect database health and active sessions.|
|5.2|Log Management|Review PostgreSQL logging configuration and<br>records.|
|5.3|Database<br>Maintenance|Perform VACUUM and ANALYZE operations.|
|5.4|Query Performance|Examine SQL execution plans.|



These procedures provide a foundation for understanding the operational condition of the Park-It database and identifying areas that may require further attention. 

## **4. Conclusion** 

Activity 5 demonstrates important PostgreSQL database administration procedures involving monitoring, logging, maintenance, and query performance analysis. 

Through the inspection of database activity, review of logging parameters, execution of maintenance commands, and examination of SQL execution plans, the activity provides a practical understanding of how PostgreSQL supports database reliability and efficiency. 

The procedures can help administrators monitor database connections, investigate operational events, maintain table statistics, manage reusable storage, and evaluate query execution behavior. 

Overall, this activity establishes a foundation for maintaining the Park-It Smart Parking System database as its stored records and application usage increase. 

**Final Assessment:** Database monitoring, maintenance, and performance analysis documented through four technical evidence items. Actual execution results and performance measurements must be supported by the corresponding screenshots. 

