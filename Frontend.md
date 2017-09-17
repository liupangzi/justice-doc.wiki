## 0. MySQL 

```bash
$ wget https://repo.percona.com/apt/percona-release_0.1-4.$(lsb_release -sc)_all.deb
$ sudo dpkg -i percona-release_0.1-4.$(lsb_release -sc)_all.deb
$ sudo apt-get update
$ sudo apt-get install percona-server-server-5.7
```

See [Here](https://www.percona.com/doc/percona-server/LATEST/installation/apt_repo.html) for more details.

## 1. Redis

Install redis with yum:

```bash
yum install redis
```

Start redis:

```bash
systemctl start redis.service
```

## 2. RabbitMQ

Install RabbitMQ with yum:

```bash
# yum install -y rabbitmq-server
```

Enable `rabbitmq_management` plugin:

```bash
rabbitmq-plugins enable rabbitmq_management
```

Add user `justice` for justice-oj:

```bash
rabbitmqctl add_user justice <PASSWORD>
rabbitmqctl set_user_tags justice administrator
rabbitmqctl set_permissions -p / justice ".*" ".*" ".*"
```

Update config file `/etc/rabbitmq/rabbitmq.config`:

```
[
  {rabbit, [
    {tcp_listeners, [{"<IP_ADDR>", 5672}]}
  ]},
  {rabbitmq_management, [
    {listener, [{port, 15672}, {ip, "<IP_ADDR>"}]}
  ]}
].
```

Start RabbitMQ Server:

```bash
systemctl start rabbitmq-server
```

## 3.Sentry

```bash
#!/bin/bash

# redis for sentry
docker run -d --name sentry-redis redis

# db for sentry
docker run -d --name sentry-postgres -e POSTGRES_PASSWORD=sentry -e POSTGRES_USER=sentry postgres

# generate secret-key
docker run --rm sentry config generate-secret-key

# run sentry
docker run -d --name sentry-web -e SENTRY_SECRET_KEY='<key>' --link sentry-redis:redis --link sentry-postgres:postgres -p 12000:9000 sentry
docker run -d --name sentry-cron -e SENTRY_SECRET_KEY='<key>' --link sentry-postgres:postgres --link sentry-redis:redis sentry run cron
docker run -d --name sentry-worker -e SENTRY_SECRET_KEY='<key>' --link sentry-postgres:postgres --link sentry-redis:redis sentry run worker
```

## 4. PHP 7.1

```bash
sudo apt-get install -y python-software-properties
```

  [1]: https://www.percona.com/doc/percona-server/LATEST/installation/yum_repo.html