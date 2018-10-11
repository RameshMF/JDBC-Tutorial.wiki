Technologies used:   JDK 1.8.0_121 | MySQL 5.7.12 | Eclipse Mars.2 (4.5.2)

In our previous post, we have learned how to call a stored procedure from a java program using the JDBC API.

In this article, we will show you how to get single ResultSet and multiple ResultSet from a CallableStatement object.

The interface used to execute SQL stored procedures. The JDBC API provides a stored procedure SQL escape syntax that allows stored procedures to be called in a standard way for all RDBMSs. 
## CallableStatement with Single ResultSet Example
Consider the following MySQL stored procedure.
```sql
DELIMITER $$
USE `mysql_database`$$
CREATE PROCEDURE `retreive_users` ()
BEGIN
	select * from users;
END$$
DELIMITER ;
```
