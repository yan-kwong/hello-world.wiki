# The number of sessions the database was configured to allow

SELECT name, value 
  FROM v$parameter
 WHERE name = 'sessions'

Or login as DBA ,
   sqlplus / as sysdba
 
show  parameter sessions;

# unlock the user : it will ask to insert sysdba password
$ sqlplus  /nolog
SQL > conn sys as sysdba
SQL > ALTER USER USER_NAME ACCOUNT UNLOCK;

#Change user password
SQL > sqlplus / as sysdba
connected
SQL > conn username/password  //which username u gave before unlock