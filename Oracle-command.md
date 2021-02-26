# The number of sessions the database was configured to allow

SELECT name, value 
  FROM v$parameter
 WHERE name = 'sessions'

Or login as DBA ,
   sqlplus / as sysdba
 
show  parameter sessions;