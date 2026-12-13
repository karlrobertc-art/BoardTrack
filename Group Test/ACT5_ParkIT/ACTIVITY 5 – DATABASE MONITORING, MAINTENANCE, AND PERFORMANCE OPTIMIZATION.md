# **ACTIVITY 5 – DATABASE MONITORING, MAINTENANCE, AND PERFORMANCE OPTIMIZATION** 

**Project:** Park-It Smart Parking System **Database Management System:** PostgreSQL 18.6 **Database Schema:** public 

**Status:** Documentation and evidence-based assessment 

## **1. Introduction** 

This activity focuses on monitoring and maintaining the PostgreSQL database used by the Park-It Smart Parking System. It covers database health inspection, PostgreSQL logging configuration, routine maintenance operations, and query execution plan analysis. 

The main objective is to understand how PostgreSQL monitors database activity, records operational events, maintains table statistics, and evaluates query execution. 

These procedures are important in maintaining database reliability and identifying possible performance issues as the amount of stored information increases. 

## **2. Database Health and Activity Monitoring** 

### **Evidence 5.1 – Database Health and Activity** 

**Screenshot Filename:** A5-01_Database_Health_and_Activity.png 

#### **Description of Evidence:** 

The PostgreSQL database environment was inspected to obtain an overview of its current condition and activity. 

The inspection includes the following information: 

- Active database name and PostgreSQL server version. 

- Current database size. 

- Existing project tables under the public schema. 

- Active database connections and sessions. 

- Current session states using the pg_stat_activity system view. 

The pg_stat_activity view provides information about server processes and database connections. It can be used to examine connected users, database names, connection states, and current query activity, subject to the privileges of the inspecting account. 

#### **Purpose:** 

The purpose of this inspection is to establish a baseline view of the database environment. Monitoring database sessions helps administrators understand current connection activity and identify sessions that may require further investigation. 

Database size information also provides a reference for monitoring storage usage as the application accumulates additional parking records and transactions. 

## **3. PostgreSQL Logging Configuration and Inspection** 

### **Evidence 5.2 – PostgreSQL Log Inspection** 

**Screenshot Filename:** A5-02_PostgreSQL_Log_Inspection.png 

#### **Description of Evidence:** 

The PostgreSQL logging configuration was inspected to determine how the database server records operational events and manages its log files. 

The inspection covers the following configuration settings: 

|**Configuration**|**Description**|
|---|---|
|logging_collector|<sup>Determines whether PostgreSQL collects log output through its logging</sup><br>collector process.|
|log_destination|Defines where PostgreSQL sends its log messages.|
|log_directory|Specifies the directory used for log file storage when applicable.|
|log_filename|Defines the naming pattern for generated log files.|



These settings provide information about how database events are recorded and where administrators can locate the corresponding log files. 

#### **Purpose:** 

The purpose of this inspection is to understand how PostgreSQL logging supports database monitoring and troubleshooting. 

Database logs can help administrators investigate connection failures, SQL errors, warnings, and other operational events. Proper logging also provides useful information when reviewing unexpected application behavior. 

#### **Verification Note:** 

Inspecting logging configuration does not automatically confirm that specific events have been recorded. Actual log entries should be examined separately when available. No database errors or incidents should be reported unless they are supported by the recorded logs. 

## **4. Database Maintenance Using ANALYZE and VACUUM** 

### **Evidence 5.3 – ANALYZE and VACUUM Maintenance** 

**Screenshot Filename:** A5-03_Analyze_and_Vacuum_Maintenance.png 

#### **Description of Evidence:** 

Routine PostgreSQL maintenance operations were examined using the ANALYZE VERBOSE and VACUUM VERBOSE commands. 

The two operations perform different but complementary database maintenance functions. 

#### **ANALYZE VERBOSE** 

The ANALYZE command collects statistical information about the contents of database tables. PostgreSQL uses these statistics to estimate the number of rows that may be returned by queries and determine suitable execution plans. 

The VERBOSE option provides additional information about the maintenance operation. 

#### **VACUUM VERBOSE** 

The VACUUM command performs routine table maintenance by making storage occupied by dead tuples available for reuse. 

The VERBOSE option provides additional details about the operation, including information about the tables being processed. 

#### **Purpose:** 

The purpose of this maintenance procedure is to demonstrate how PostgreSQL maintains table statistics and manages reusable storage. 

For the Park-It system, regular maintenance can help keep database tables efficient as vehicle information, parking transactions, and payment records accumulate. 

#### **Maintenance Consideration:** 

VACUUM and ANALYZE serve different purposes. VACUUM does not automatically shrink the physical database file, while ANALYZE updates statistics used by the query planner. 

For normal database maintenance, PostgreSQL's autovacuum feature should also be considered. Manual maintenance can supplement automatic maintenance when appropriate. 

## **5. Query Execution Plan and Performance Analysis** 

### **Evidence 5.4 – Query Execution Plan** 

**Screenshot Filename:** A5-04_Query_Execution_Plan.png 

#### **Description of Evidence:** 

A SELECT query against the vehicle table was examined using PostgreSQL's EXPLAIN functionality. 

The EXPLAIN command displays the execution plan selected by PostgreSQL's query planner. This plan describes how the database intends to retrieve the requested records. 

When EXPLAIN ANALYZE is used, PostgreSQL executes the SELECT query and reports actual execution statistics alongside the estimated plan information. 

The execution plan may contain the following details: 

|**Plan**<br>**Information**|**Description**|
|---|---|
|Scan Type|Identifies how PostgreSQL accesses the table, such as a sequential<br>scan or index scan.|
|Estimated Rows|The number of rows PostgreSQL expects the operation to return.|
|Actual Rows|The number of rows actually processed during execution.|
|Cost|The planner's estimated cost for the operation.|
|Execution Time|The actual time taken to execute the query when EXPLAIN ANALYZE is<br>used.|



#### **Purpose:** 

The purpose of this analysis is to understand how PostgreSQL processes SELECT queries and identify possible performance concerns. 

Examining execution plans helps administrators determine whether a query uses an appropriate access method and whether additional optimization may be necessary. 

For example, an index may be useful when frequently searching or filtering records using specific columns. However, adding indexes should be based on actual query requirements and performance measurements. 

#### **Performance Consideration:** 

A sequential scan is not automatically a sign of poor performance. For small tables or queries that retrieve a large portion of the records, a sequential scan may be the most efficient execution method. 

Performance improvements should only be claimed after comparing actual execution results under comparable testing conditions. 

## **6. Database Monitoring and Maintenance Assessment** 

The procedures in this activity cover four important areas of PostgreSQL database administration: 

1. **Health Monitoring** – Provides information about database size, available tables, and active sessions. 

2. **Log Management** – Helps administrators understand how PostgreSQL records operational events. 

3. **Routine Maintenance** – Uses VACUUM and ANALYZE to maintain reusable storage and update database statistics. 

4. **Query Performance Analysis** – Uses EXPLAIN and EXPLAIN ANALYZE to understand query execution behavior. 

These procedures provide a foundation for monitoring the Park-It database and identifying areas that may require additional maintenance or optimization. 

## **7. Conclusion** 

Activity 5 focuses on database monitoring, maintenance, and performance analysis using PostgreSQL 18.6. 

Through database health inspection, logging configuration review, VACUUM and ANALYZE maintenance, and query execution plan analysis, the activity demonstrates important procedures used in managing a PostgreSQL database. 

These practices help administrators understand database activity, monitor operational events, maintain table statistics, manage reusable storage, and evaluate query execution. 

Overall, the activity provides a practical foundation for maintaining the reliability and efficiency of the Park-It Smart Parking System database. 

**Final Assessment:** Database monitoring, maintenance, and performance analysis procedures documented. Actual maintenance results, log entries, and query performance measurements should be supported by their respective execution evidence. 

