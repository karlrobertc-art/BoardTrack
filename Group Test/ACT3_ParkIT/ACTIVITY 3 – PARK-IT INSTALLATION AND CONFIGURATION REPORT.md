# **ACTIVITY 3 – PARK-IT INSTALLATION AND CONFIGURATION REPORT** 

**Status:** PASS / SUCCESS **Date:** November 5, 2026 **Operating System:** Windows **Environment:** Node.js, npm, PostgreSQL 18.6 **Source File:** park-it-database-main.zip 

## **1. Introduction** 

This activity focused on installing and testing the Park-It application in a separate Windows environment. The purpose was to verify whether the project could be properly extracted, configured, connected to PostgreSQL, and executed without affecting existing databases or other group projects. 

## **2. Installation Environment** 

The following tools and components were used 

|**Component**|**Description**|
|---|---|
|Operating System|Windows|
|Run time environment|Node.js|
|Package Manager|npm|
|Database Management System|PostgreSQL 18.6|
|Project Source|park-it-database-main.zip|
|Testing Environment|Temporary local workspace|



## **3. Installation and Configuration Procedure** 

### **Step 1 – Project Extraction** 

The provided park-it-database-main.zip archive was extracted into a temporary local directory. This provided a separate working copy for installation and testing. 

### **Step 2 – Dependency Installation** 

The project dependencies were installed using npm. This prepared the required packages for running the application. 

### **Step 3 – Database Preparation** 

A disposable PostgreSQL database was created for testing. The supplied database schema and seed data were loaded to prepare the required database structure and initial records. 

### **Step 4 – Application Execution** 

After preparing the project and database, the Park-It application was started locally to verify that it could execute successfully in the testing environment. 

### **Step 5 – Validation and Cleanup** 

The application underwent five validation checks. All checks passed, with no recorded failures. After testing, the temporary project workspace was removed. 

## **4. Validation Results** 

|**Validation Area**|**Resul**<br>**t**|
|---|---|
|Project archive extraction|PASS|
|Dependency installation|PASS|
|Database schema and seed-data<br>loading|PASS|
|Application startup|PASS|
|Overall installation validation|PASS|



### **Total Validation Results: 5 Passed / 0 Failed** 

## **5. Database and Environment Safety** 

The installation was performed using a temporary project copy and a disposable PostgreSQL database. The existing PostgreSQL service and other groups' databases were not modified during the activity. 

The testing did not use production credentials and did not establish a permanent installation. This approach allowed the group to verify the application's basic installation and execution while keeping the existing development environment separate. 

## **6. Conclusion** 

The Park-It installation and configuration test was completed successfully. The project dependencies were installed, the supplied database schema and seed data were loaded, and the application was successfully started in a separate Windows environment. 

All five validation checks passed with zero failures. The activity demonstrated that the Park-It application could be installed and executed using the provided project archive and a disposable PostgreSQL database. The temporary testing workspace was also removed after validation. 

**Final Result: PASS / SUCCESS** 

