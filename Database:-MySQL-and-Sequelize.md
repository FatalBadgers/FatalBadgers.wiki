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

## Sequelize

We interact with the database using Sequelize as the library provide a convenient Mongoose-like environment.

### Setting up a database with Sequelize

```Javascript
var sequelize = new Sequelize('database', 'username'[, 'password'])
var Project = sequelize.define('Project', {
  title:       Sequelize.STRING,
  description: Sequelize.TEXT
});
var Task = sequelize.define('Task', {
  title:       Sequelize.STRING,
  description: Sequelize.TEXT,
  deadline:    Sequelize.DATE
});
Project.hasMany(Task);
```


### Resources
Please note the Sequelize documentation isn't complete
* [Sequelize](http://sequelizejs.com/articles/getting-started#introduction)
* [Sequelize in Practice](http://architects.dzone.com/articles/sequelize-javascript-orm)