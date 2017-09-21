
# MySQL

- Install percona
```bash
# yum install -y http://www.percona.com/downloads/percona-release/redhat/0.1-4/percona-release-0.1-4.noarch.rpm
# yum install -y Percona-Server-server-57
# service mysql start
```

The auto-generated password was logged in file `/var/log/mysqld.log`:
```
[Note] ...
[Note] A temporary password is generated for root@localhost: 5Ldy0y-fYomp
[Note] ...
```

More detailed installation information can be found [here][1]

- Change the default password or percona may complain about it:
```
> SET PASSWORD = PASSWORD('xaiTIVP7kB$oHuJecEooq#YsziVvVAzW');
```

- Create database `www_justice_plus`:
```
> CREATE DATABASE www_justice_plus;
```


  [1]: https://www.percona.com/doc/percona-server/LATEST/installation/yum_repo.html "here"