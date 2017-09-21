



# MySQL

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

# RabbitMQ

- Update the system
```bash
# yum install -y epel-release
# yum update -y
```

- Install Erlang
```bash
# yum install -y http://packages.erlang-solutions.com/erlang-solutions-1.0-1.noarch.rpm
# yum install -y erlang
```

- Install RabbitMQ
```bash
# yum install -y rabbitmq-server
# systemctl start rabbitmq-server
```

- Enable `rabbitmq_management` plugin, and replace ${PASSWORD} with your own password.
```bash
# rabbitmq-plugins enable rabbitmq_management
# rabbitmqctl add_user justice ${PASSWORD}
# rabbitmqctl set_user_tags justice administrator
# rabbitmqctl set_permissions -p / justice ".*" ".*" ".*"
```

- Sample config for `/etc/rabbitmq/rabbitmq.config`
```
[
  {kernel, [
    {inet_default_connect_options, [{nodelay, true}]},
    {inet_default_listen_options,  [{nodelay, true}]},
    {inet_dist_use_interface,{127,0,0,1}}
  ]},
  {rabbit, [
    {loopback_users, []},
    {tcp_listeners, [{"127.0.0.1", 5672}]},
    {tcp_listen_options, [{backlog, 4096}, {nodelay, true}, {sndbuf, 196608}, {recbuf, 196608}]},
    {num_tcp_acceptors, 50},
    {vm_memory_high_watermark, 0.8},
    {vm_memory_high_watermark_paging_ratio, 0.75}
  ]}
].
```

- Restart RabbitMQ to take effect
```bash
# systemctl restart rabbitmq-server
```

# Redis

```bash
# yum install -y redis
# service redis start
```

  [1]: https://www.percona.com/doc/percona-server/LATEST/installation/yum_repo.html "here"