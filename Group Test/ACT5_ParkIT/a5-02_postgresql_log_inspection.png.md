johnrobert@Robert MINGW64 /c/xampp/htdocs/park-it  
$ /c/Program Files/PostgreSQL/18/bin/psql.exe" -U postgres -h localhost -p 5432 -d grp_parkitdb -w  
password:

psql (18.6)  
WARNING: Console code page (437) differs from Windows code page (1252); 8-bit characters may not work correctly. See psql reference page "Notes for Windows users" for details.

Type "help" for help.

grp_parkitdb=# SHOW logging_collector;  
logging_collector  
----------------  
on  

(1 row)

grp_parkitdb=# SHOW log_destination;  
log_destination  
------------------  
stderr  

(1 row)

grp_parkitdb=# SHOW log_directory;  
log_directory  
------------  
log  

(1 row)

grp_parkitdb=# SHOW log_filename;