Activity 3 - HabalGo Installation and Testing Report

Overall Status: Pending Local Testing\
Testing Date: December 18, 2026\
Testing Environment: Windows (PowerShell 5.1, PostgreSQL 18.x, <runtime_and_version>)\
Project Source: `https://github.com/jeanaroyo/HabalGo.git`

Installation and Environment Verification

The HabalGo application was obtained from the group's GitHub repository and prepared for testing in a separate local environment. The installation and execution process uses an isolated PostgreSQL database (`habalgo_db`) to verify database initialization and backend connectivity without affecting the other databases on the computer.

The system is evaluated based on PostgreSQL role and schema setup, sample data initialization, backend execution, API or UI response, and role-based access testing. Fill in the exact setup result, launch command, and local port once the repository is cloned and run locally.

Setup Notes and Technical Observations

During testing, evaluate the application using its documented accounts (for example, Admin, Dispatcher/Staff, and Rider/Passenger accounts). Confirm in the role-based access tests that users can access permitted routes, while requests to restricted routes and requests made without authentication are denied.

Record any authorization observations (such as HTTP `401 Unauthorized` vs. `403 Forbidden` responses for authenticated users accessing restricted routes), missing README instructions, or database schema/seed issues encountered during setup.

Also document one functional state-change test (for example, creating, updating, or deactivating a disposable test record and verifying that the public or application listing updates as expected before restoring the original state).

Conclusion

The HabalGo local installation and testing report structure is ready and matches the `ACT3_Report.md` format. Update the status, testing environment versions, observed behaviors, and final recommendation once you complete the local run on your machine.