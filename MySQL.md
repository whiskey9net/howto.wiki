#### Common examples
```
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

#### Select last entry
```
SELECT column_name FROM table_name  
ORDER BY column_name DESC  
LIMIT 1;
```

#### mysql ...
```
mysql
   -s     --silent; remove the grid (the vertical and horizontal lines) around the
          results
   -N     --skip-column-names
```