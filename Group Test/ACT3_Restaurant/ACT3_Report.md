# Testing Log --- Activity 4

## Project Information

  ------------------------------------------------------------------------------------------------------------------------------------
  Testing Log Column                  Details
  ----------------------------------- ------------------------------------------------------------------------------------------------
  **Project tested**                  Group 10 --- Restaurant Online Ordering & Table Reservation System (Mesa / Binary Sisters)

  **Testing group**                   Group 10

  **Repository cloned**               https://github.com/kathlenmaecallos11-arch/Restaurant-Online-Ordering-Table-Reservation-System
                                      --- Branch: `main`

  **Setup result**                    **Success with issues.** The project database was restored and verified using PostgreSQL 18.6.
                                      The access-control roles and privileges were configured, and the role-permission tests were
                                      completed successfully. Issues encountered during setup were addressed.

  **Application roles checked**       **`rors_app` --- Application Runtime:** SELECT, INSERT, and UPDATE permissions were tested;
                                      allowed DELETE on `menu_item` was verified; DELETE on `orders` and `payment`, and table
                                      alteration, were denied as intended. **`rors_report` --- Read-Only / Auditor:** reporting-view
                                      access was verified; access to customer password data and the staff table, as well as INSERT,
                                      UPDATE, and DELETE operations, was denied as intended. **Cross-database checks:** attempts to
                                      create a database and connect to unrelated or maintenance databases were denied after the
                                      required permission fix.

  **Issues found**                    1\. The default `PUBLIC` CONNECT privilege allowed the runtime account to connect to the
                                      PostgreSQL maintenance databases `postgres` and `template1`; this was fixed by revoking CONNECT
                                      from `PUBLIC` on both databases. 2. The repository setup script referenced a missing
                                      `database/roles/03_set_passwords.psql` file; passwords were set directly with
                                      `ALTER ROLE ... WITH PASSWORD` for the test setup. 3. The local `.env` credentials needed to be
                                      synchronized with the database runtime account; it was configured to use `rors_app`.

  **Feedback sent**                   Feedback to Group 10 recommended adding the missing `03_set_passwords.psql` script or updating
                                      `setup.ps1`, and replacing predictable seed passwords with dynamically generated strong secrets
                                      in production. The Activity 4 report records the feedback date as **05/11/2026**.

  **Last updated**                    2026-11-05
  ------------------------------------------------------------------------------------------------------------------------------------

## Testing Summary

-   **Runtime role (`rors_app`):** Read, insert, update, and permitted
    menu-item deletion tests passed. Restricted deletion of orders and
    payments, and DDL access, were correctly denied.
-   **Auditor role (`rors_report`):** Access to approved reporting views
    passed. Direct access to protected customer and staff tables and all
    tested write operations were correctly denied.
-   **Administrative boundaries:** Database creation and connections to
    unrelated or maintenance databases were denied after remediation.
-   **Overall result:** The Activity 4 access-control checks passed,
    with setup issues documented and fixes applied.

*Source: Group 10, COMP 018 Activity 4 --- Database Users, Roles,
Privileges, and Access Control.*
