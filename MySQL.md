## Create the database


## If needed, you can reset your root password
1. Stop the database
```SQL
$ mysql.server stop
```

1. Start a server instance
```SQL
$ mysqld --skip-grant-tables
```

1. Then run the following statements
```$ mysql -u root mysql```
```$mysql> UPDATE user SET Password=PASSWORD('your_password') where USER='root';```
```$mysql> FLUSH PRIVILEGES;```

1. Restart the instance
```$ /etc/init.d/mysql restart```

1. You should be able to connect with your new password.
```$ mysql -u root -p```
```Enter password: your_password```