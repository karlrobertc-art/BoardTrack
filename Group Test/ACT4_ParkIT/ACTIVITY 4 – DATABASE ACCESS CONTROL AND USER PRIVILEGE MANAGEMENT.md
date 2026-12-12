# **ACTIVITY 4 – DATABASE ACCESS CONTROL AND USER PRIVILEGE MANAGEMENT** 

**Project:** Park-It Smart Parking System **Database Management System:** PostgreSQL 18.6 **Database Schema:** public **Status:** Documentation and evidence-based assessment 

## **1. Introduction** 

This activity focuses on examining and managing database access permissions in the Park-It Smart Parking System using PostgreSQL. It aims to understand how database roles, memberships, and privileges control access to stored information. 

The activity also evaluates the existing database security configuration using the principle of least privilege. This principle ensures that database users receive only the permissions necessary to perform their assigned responsibilities. 

The inspection covers the five main database tables: parking_zone , vehicle , transaction , payment , and staff_user . 

## **2. Database and Schema Inspection** 

### **Evidence 4.1 – Database and Schema Inspection** 

**Screenshot Filename:** A4-01_Database_and_Schema_Inspection.png 

**Description:** 

The initial database inspection was performed using PostgreSQL to identify the active database, connected user, PostgreSQL server version, and existing database objects. 

The inspection covered the public schema, which contains the five primary tables of the Park-It Smart Parking System: 

|**Table Name**|**General Purpose**|
|---|---|
|parking_zon|Stores information about available parking|
|e|zones.|
|vehicle|Stores vehicle-related records.|
|transaction|Stores parking transaction information.|
|payment|Stores payment-related records.|
|staff_user|Stores staff account information.|



The table structures were also examined to identify their columns and corresponding data types. This information provides an overview of how the application's data is organized. 

#### **Purpose:** 

The purpose of this inspection is to establish the existing database structure before evaluating access permissions. Identifying the database objects helps determine which tables require protection and which users or roles should be allowed to access them. 

## **3. PostgreSQL Role and Membership Inspection** 

### **Evidence 4.2 – Role and Membership Configuration** 

**Screenshot Filename:** A4-02_Role_and_Membership_Configuration.png 

#### **Description:** 

The PostgreSQL role configuration was inspected to identify the accounts and group roles available within the database server. 

The inspection focused on the following role attributes: 

- SUPERUSER – Determines whether a role has unrestricted administrative privileges. 

- CREATEDB – Determines whether a role can create databases. 

- CREATEROLE – Determines whether a role can create or manage other roles. 

- LOGIN – Determines whether a role can authenticate and connect to PostgreSQL. 

Role memberships were also examined to identify relationships between individual member roles and the group roles to which they belong. 

#### **Purpose:** 

This inspection helps identify accounts with administrative privileges and evaluate whether role assignments follow appropriate security practices. 

It also provides a basis for planning role separation between database administrators, application users, and users with limited database access. 

#### **Administrative Consideration:** 

Existing PostgreSQL roles and memberships must be distinguished from proposed roles. Any recommended role configuration should only be considered implemented after successful execution and verification of the corresponding SQL statements. 

## **4. Table Privilege Inspection and Least-Privilege Evaluation** 

### **Evidence 4.3 – Privilege and Least-Privilege Verification** 

**Screenshot Filename:** A4-03_Privilege_and_Least_Privilege_Verification.png 

#### **Description:** 

The table-level privileges of the existing database objects were inspected to determine which roles or users have permission to access the tables under the public schema. 

The inspection identifies the following information: 

- Grantee – The user or role receiving the privilege. 

- Table Schema – The schema containing the database object. 

- Table Name – The specific table being accessed. 

- Privilege Type – The operation permitted on the table. 

The privilege inspection covers permissions such as: 

|**Privilege**|**Description**|
|---|---|
|SELECT|Allows retrieving records from a table.|
|INSERT|Allows adding new records.|
|UPDATE|Allows modifying existing records.|
|DELETE|Allows removing records.|
|TRUNCATE|Allows removing all records from a table.|
|REFERENCE<br>S|Allows creating foreign key references.|
|TRIGGER|Allows creating triggers on a table.|



#### **Purpose:** 

The purpose of this inspection is to evaluate whether database permissions are properly assigned and whether unnecessary privileges exist. 

The results can help identify accounts with excessive access and determine which permissions should be restricted based on their responsibilities. 

#### **Security Principle:** 

The principle of least privilege should be applied when designing database permissions. For example, an application account that only needs to retrieve parking information should not automatically receive permission to modify or delete database records. 

## **5. Authorized and Unauthorized Database Operation Testing** 

### **Evidence 4.4 – Authorized and Denied Operations** 

**Screenshot Filename:** A4-04_Authorized_and_Denied_Operations.png 

#### **Description:** 

Database access testing is intended to verify how PostgreSQL enforces the permissions assigned to different database accounts. 

Authorized operations include SELECT queries against the vehicle and parking_zone tables. These queries demonstrate whether an account has sufficient permission to retrieve the required information. 

Additional tests should be performed using restricted database accounts to verify whether operations outside their assigned permissions are rejected. 

Examples include: 

|**Operation**|**Expected**<br>**Result**|
|---|---|
|SELECT on an authorized table|Allowed|
|UPDATE without UPDATE privilege|Denied|
|CREATE DATABASE without CREATEDB privilege|Denied|



Actual query execution and PostgreSQL responses must be captured to establish the results. 

#### **Purpose:** 

This testing demonstrates the practical application of PostgreSQL access control. It helps verify that authorized users can perform their assigned database operations while restricted accounts cannot execute operations beyond their granted permissions. 

#### **Verification Note:** 

A successful SELECT query only confirms that the account can retrieve records. It does not establish that UPDATE, DELETE, or database creation operations are restricted. Separate tests using appropriate restricted accounts are necessary to verify denied operations. 

## **6. Security Assessment** 

The activity provides a structured method for evaluating the database security configuration of the Park-It Smart Parking System. 

The following areas are considered during the assessment: 

1. Database Structure – Identifying the tables and objects that contain application information. 2. Role Management – Examining existing PostgreSQL accounts and their administrative attributes. 

3. Role Membership – Understanding how privileges may be inherited through group role assignments. 

4. Table Privileges – Identifying which accounts can read or modify database records. 

5. Access Verification – Testing whether PostgreSQL allows or rejects operations according to assigned permissions. 

These inspections provide the necessary information for improving database security and maintaining controlled access to the application's records. 

## **7. Conclusion** 

Activity 4 focuses on examining the database access control and user privilege configuration of the Park-It Smart Parking System using PostgreSQL 18.6. 

Through database inspection, role and membership analysis, privilege evaluation, and authorized or restricted operation testing, the activity establishes a structured approach to understanding how PostgreSQL manages database security. 

The results of these procedures can serve as a basis for applying the principle of least privilege, separating administrative and application responsibilities, and preventing unnecessary database access. 

**Final Assessment:** Database access control inspection and privilege verification documentation prepared. Actual implementation changes and denied-operation results must be supported by their corresponding SQL execution evidence. 

