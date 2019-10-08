#### General info
```
mysqld_safe - is the recommended way to start a mysqld server on Unix.
  mysqld_safe adds some safety features such as restarting the server when an
  error occurs and logging runtime information to an error log.

  mysqld_safe reads all options from the [mysqld], [server], and [mysqld_safe]
  sections in option files.
```

#### Common examples
```
***** Users **********************************************************************

SELECT User, Host FROM mysql.user;

CREATE USER 'username'@'%'         IDENTIFIED BY 'passwrod';
CREATE USER 'username'@'localhost' IDENTIFIED BY 'passwrod';
 
ALTER USER 'username'@'localhost' IDENTIFIED BY 'passwrod';
  -- or
SET PASSWORD FOR 'username'@'localhost' ='passwrod'

SELECT User, Host FROM mysql.user;
 
GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';
  -- The asterisks in this command refer to the database and table (respectively).
 
FLUSH PRIVILEGES;

**********************************************************************************

GRANT ALL PRIVILEGES ON *.* TO 'username'@'localhost' IDENTIFIED BY 'password';
CREATE DATABASE dbname;
USE dbname;
CREATE TABLE example ( id smallint unsigned not null auto_increment, name
varchar(20) not null, constraint pk_example primary key (id) );
INSERT INTO example ( id, name ) VALUES ( null, 'Sample data' );

mysql -u username -p < example.sql

DROP TABLE tablename;
DROP DATABASE dbname;
```
```
SHOW VARIABLES LIKE "secure_file_priv";
```

#### Select last entry
```
SELECT name FROM cities ORDER BY name DESC LIMIT 1;
```

#### Counting all of the rows in a table 
```
SELECT COUNT(*) FROM cities;
```

#### Get size of MySQL databases
```
SELECT table_schema "mydb",
        ROUND(SUM(data_length + index_length) / 1024 / 1024, 1) "DB Size in MB"
FROM information_schema.tables
GROUP BY table_schema;
```

#### Get the size of the specific table in MySQL
```
SELECT
    table_name AS `Table`,
    round(((data_length + index_length) / 1024 / 1024), 2) `Size in MB`
FROM information_schema.TABLES
WHERE table_schema = ‘db_name’
    AND table_name = ‘table_name’;
```

#### Get the size of all tables, descending order
```
SELECT
     table_schema as `Database`,
     table_name AS `Table`,
     round(((data_length + index_length) / 1024 / 1024), 2) `Size in MB`
FROM information_schema.TABLES
ORDER BY (data_length + index_length) DESC;
```
#### Drop multiple databases
```
#!/bin/bash

DB_TO_DROP=`mysql -s -e "show databases;" |grep "somedb_"`
for db in $DB_TO_DROP; do
    echo "DROPPING: $db"
    #mysql -s -e "DROP DATABASE $db;"
done
```

#### mysql ...
```
mysql
   -s     --silent; remove the grid (the vertical and horizontal lines) around the
          results
   -N     --skip-column-names
```

#### my.cnf ...
```
[mysqld]

#--- LOGS --------------------------------------------
log_error            =   /var/log/mysql/error.log

general_log_file     =   /var/log/mysql/mysql.log
general_log          =   1

log_slow_queries     =   /var/log/mysql/mysql-slow.log
long_query_time      =   2
log-queries-not-using-indexes
#-----------------------------------------------------

#--- INCLUDES ----------------------------------------
!include             /data/mysql/my.cnf
!includedir          /data/mysql/my.d
#-----------------------------------------------------
```

#### Bckups
```
innobackupex  --stream=tar ./| lz4 | ssh upload@backup1  \
  "cat - > /ssd0/upload/sql/mysql_backup.tar.lz4"
```