# MySQL

- Follow [this instruction](https://www.percona.com/doc/percona-server/LATEST/installation/apt_repo.html#installing-percona-server-on-debian-and-ubuntu) to install Percona Server.

- Create database for our app:
```
> CREATE DATABASE www_justice_plus;
```

- Update `/etc/mysql/percona-server.conf.d/mysqld.cnf`:
```
+ bind-address = 192.168.216.128
```

- Restart Percona Server:
```
# /etc/init.d/mysql restart
```

# RabbitMQ

- Install RabbitMQ:
```bash
# apt install -y rabbitmq-server
```

- Enable `rabbitmq_management` plugin for **development environment**, and replace ${PASSWORD} with your own password:
```bash
# rabbitmq-plugins enable rabbitmq_management
# rabbitmqctl add_user justice ${PASSWORD}
# rabbitmqctl set_user_tags justice administrator
# rabbitmqctl set_permissions -p / justice ".*" ".*" ".*"
```

- Update `/etc/rabbitmq/rabbitmq-env.conf`:
```
NODENAME=justice
NODE_IP_ADDRESS=192.168.216.128
NODE_PORT=5672
```

- Restart RabbitMQ:
```bash
# /etc/init.d/rabbitmq-server restart
```

# Redis

- Install Redis
```bash
# apt install software-properties-common
# add-apt-repository ppa:chris-lea/redis-server
# apt update -y
# apt install -y redis-server
```

- Change binding IP:
```
- bind 127.0.0.1
+ bind 192.168.216.128
```

- Restart Redis:
```bash
# /etc/init.d/redis-server restart
```

# Sentry

- Install Docker:
```bash
# apt install -y docker.io
```

- Init Redis and PostgreSQL for Sentry:
```bash
# docker run -d --name sentry-redis redis
# docker run -d --name sentry-postgres -e POSTGRES_PASSWORD=sentry -e POSTGRES_USER=sentry postgres
# docker run --rm sentry config generate-secret-key
```
The last command outputs ${key} for sentry.

```bash
# docker run -d --name sentry-web -e SENTRY_SECRET_KEY='${key}' --link sentry-redis:redis --link sentry-postgres:postgres -p 12000:9000 sentry
# docker run -d --name sentry-cron -e SENTRY_SECRET_KEY='${key}' --link sentry-postgres:postgres --link sentry-redis:redis sentry run cron
# docker run -d --name sentry-worker -e SENTRY_SECRET_KEY='${key}' --link sentry-postgres:postgres --link sentry-redis:redis sentry run worker
```

  [1]: https://www.percona.com/doc/percona-server/LATEST/installation/yum_repo.html "here"