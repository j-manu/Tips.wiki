Innodb by default stores all tables in one big file and continues to grow. To better handle growth
store tables in separate files. This setting will be applied only to databases *created* after the 
setting has been applied. So backup the database, drop database, add the setting, restart mysql server 
and import backup to apply it to existing database

```mysql
[mysqld]
innodb_file_per_table
```

Also to reclaim space from unwanted tables do
_truncate table table_name; optimize table table_name_
***
