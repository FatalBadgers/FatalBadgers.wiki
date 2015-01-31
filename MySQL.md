### Creating the MySQL database
```SQL
$ mysql -u root
> create database ihammer;
```

### If needed, you can reset your root password
Stop the database
```SQL
$ mysql.server stop
```

Start a server instance
```SQL
$ mysqld --skip-grant-tables
```

Then run the following statements
```SQL
$ mysql -u root mysql
```
```SQL
$mysql> UPDATE user SET Password=PASSWORD('your_password') where USER='root';
```
```SQL
$mysql> FLUSH PRIVILEGES;
```

Restart the instance
```SQL
$ /etc/init.d/mysql restart
```

You should be able to connect with your new password.
```SQL
$ mysql -u root -p
```
```
Enter password: your_password
```