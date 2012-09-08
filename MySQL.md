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

#### Delete duplicate rows
```sql

DELETE x 
FROM user_reviews x
 JOIN user_reviews z ON x.user_id = z.user_id AND x.movie_id = z.movie_id
WHERE x.id < z.id
```
***
Backup mysql 
```sql
mysqldump --add-drop-database --create-options --extended-insert -p --databases stats > stats.sql
```

****
#### Log queries to a file (until server restart)
1. SET GLOBAL log_output = "FILE"; which may be set by default, I think.
2. SET GLOBAL general_log_file = "/path/to/your/logfile.log"
3. SET GLOBAL general_log = 'ON';