## System resource_limit
````
SELECT * FROM gV$RESOURCE_LIMIT;
SELECT * from gv$lock;
SELECT * FROM gv$process;
SELECT * from gv$session;
````
## The number of sessions the database was configured to allow

`SELECT name, value   FROM v$parameter WHERE name = 'sessions'`

>Or login as DBA with CLI ,
````
sqlplus / as sysdba
show  parameter sessions;
````


## unlock the user : it will ask to insert sysdba password
````
$ sqlplus  /nolog
SQL > conn sys as sysdba
SQL > ALTER USER USER_NAME ACCOUNT UNLOCK;
````

## Change user password
````
SQL > sqlplus / as sysdba
connected
SQL > conn username/password  //which username u gave before unlock
````

##Sqlplus level command
````
 select COLUMN_NAME from ALL_TAB_COLUMNS where TABLE_NAME='SERVICE_USER';  #show table column
 SELECT owner, table_name FROM all_tables;  #show tables
````