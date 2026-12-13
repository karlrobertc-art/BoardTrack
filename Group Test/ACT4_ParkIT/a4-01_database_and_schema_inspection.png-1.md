johnrobert@Johbert MINGW64 /c/xampp/htdocs/park-it  
$ SELECT current_database() AS database_name, current_user AS connected_user, version() AS postgresql_version;  
SELECT  
table_name  
FROM information_schema.tables  
WHERE table_schema = 'public'  
AND table_type = 'BASE TABLE'  
ORDER BY table_name;  

SELECT  
table_name, column_name, data_type  
FROM information_schema.columns  
WHERE table_schema = 'public'  
ORDER BY table_name, ordinal_position;  

bash: command not found  
bash: syntax error near unexpected token `AS'  
bash: current_user: command not found  
bash: syntax error near unexpected token `AS'  
bash: table_name: command not found  
bash: FROM: command not found  
bash: AND: command not found  
bash: ORDER: command not found  
bash: SELECT: command not found  
bash: table_name: command not found  
bash: column_name: command not found  
bash: data_type: command not found  
bash: FROM: command not found  
bash: ORDER: command not found  
INFO: Could not find files for the given pattern(s).  
bash: ORDER: command not found