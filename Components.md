# MySQL

- Follow [this instruction](https://www.percona.com/doc/percona-server/LATEST/installation/apt_repo.html#installing-percona-server-on-debian-and-ubuntu) to install Percona Server.

- Create database for our app:
```
> CREATE DATABASE www_justice_plus;
```

- Update `/etc/mysql/percona-server.conf.d/mysqld.cnf`:
<pre>
+ bind-address = <b><i>192.168.216.128</i></b>
</pre>

- Restart Percona Server:
```
# /etc/init.d/mysql restart
```

# RabbitMQ

- Install RabbitMQ:
```bash
# apt install -y rabbitmq-server
```

- Enable `rabbitmq_management` plugin, and replace ${PASSWORD} with your own password:
```bash
# rabbitmq-plugins enable rabbitmq_management
# rabbitmqctl add_user justice ${PASSWORD}
# rabbitmqctl set_user_tags justice administrator
# rabbitmqctl set_permissions -p / justice ".*" ".*" ".*"
```

- Update `/etc/rabbitmq/rabbitmq-env.conf`:
<pre>
NODENAME=justice
NODE_IP_ADDRESS=<b><i>192.168.216.128</i></b>
NODE_PORT=5672
</pre>

- Restart RabbitMQ:
```bash
# /etc/init.d/rabbitmq-server restart
```

# Redis

- Install Redis
```bash
# apt install -y software-properties-common
# add-apt-repository ppa:chris-lea/redis-server
# apt update -y
# apt install -y redis-server
```

- Update `/etc/redis/redis.conf`:
<pre>
bind <b><i>192.168.216.128</i></b>
</pre>

- Restart Redis:
```bash
# /etc/init.d/redis-server restart
```

# Sentry

```bash
# apt install -y make docker.io
```

- Follow [this instruction](https://docs.sentry.io/server/installation/docker/) to install Sentry.