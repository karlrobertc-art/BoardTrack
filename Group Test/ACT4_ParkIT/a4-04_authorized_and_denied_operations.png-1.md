grp_parkitdb=# SELECT current_user AS connected_user, current_database() AS database_name;  
connected_user | database_name  
---------------+----------------  
postgres       | grp_parkitdb  

(1 row)

grp_parkitdb=# SELECT COUNT(*) AS vehicle_record_count FROM public.vehicle;  
vehicle_record_count  
-------------------  
0  

(1 row)

grp_parkitdb=# SELECT COUNT(*) AS parking_zone_record_count FROM public.parking_zone;  
parking_zone_record_count  
--------------------------  
1  

(1 row)