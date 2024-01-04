# MariaDB
* Monty Widenius 2009/01/22
* MySQL과 동일한 API
* https://www.mariadb.org
* install MariaDB
  * mac : `brew install mariadb` or `brew install mariadb@10.5`
  * Amazon Linux 2023
```
sudo dnf install mariadb105-server
sudo systemctl start mariadb
```

```
sudo yum install MariaDB-server
sudo systemctl start mariadb
sudo mariadb-secure-installation
```

## Create Database Schema And DB User
* login
  * `mysql -uroot -p`

```sql
create database devdb;
GRANT ALL PRIVILEGES ON devdb.* TO devuser@localhost IDENTIFIED BY 'devpass' WITH GRANT OPTION;
```

* MySQL 8+

```sql
create user 'devuser'@'localhost' identified by 'devpass';
grant all on devdb.* to 'devuser'@'localhost';
```

* Read only account

```sql
GRANT SELECT, SHOW VIEW ON devdb.* TO devuser@localhost IDENTIFIED BY 'devpass';
```

* Role account

```sql
GRANT TRIGGER, SELECT, SHOW VIEW ON devdb.* TO devuser@localhost IDENTIFIED BY 'devpass';
```

## DB backup
```
mysqldump -h localhost -u devuser -p devpass devdb > okdevdb-20180724.sql
# low CPU
mysqldump -h localhost -u devuser -p devpass --single-transaction --quick --lock-tables=false $DBNAME > okdevdb-20180724.sql
```

## Timezone
```
sudo cp /usr/share/zoneinfo/Asia/Seoul /etc/localtime
sudo service mysql restart
```

## all process
```
show processlist;
```

## Table stats
```sql
select TABLE_NAME, TABLE_ROWS
from information_schema.tables
order by 2 desc;
```

## Timestamp
* oracle `SYSDATE`
* default `CURRENT_TIMESTAMP`
* mariadb, mysql `NOW()`

