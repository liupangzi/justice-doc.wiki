# Install PHP

- PHP 7.1:
```bash
# apt install -y python-software-properties
# add-apt-repository -y ppa:ondrej/php
# apt update -y
# apt install -y php7.1-xml php7.1-mbstring php7.1-zip php7.1-mysql php7.1 php7.1-opcache php7.1-json php7.1-xmlrpc php7.1-curl php7.1-bz2 php7.1-cgi php7.1-cli php7.1-fpm php7.1-gmp php7.1-common php7.1-bcmath php7.1-mcrypt php7.1-gd
```

- Install Composer
```
# curl -o /usr/local/bin/composer https://getcomposer.org/composer.phar && chmod +x /usr/local/bin/composer
```

# Init project

```bash
# mkdir -p /var/www
# git clone https://github.com/liupangzi/justice-frontend.git /var/www/justice.plus

# cd /var/www/justice.plus
# composer global require "fxp/composer-asset-plugin:^1.2.0"
# composer install
```


### Development environment

- Update config `justice.plus/environments/dev/common/config/main-local.php` for MySQL / Redis and RabbitMQ:
<pre>
[
    'components' => [
        'db' => [
            'class' => 'yii\db\Connection',
            'dsn' => 'mysql:host=<b><i>192.168.216.128</i></b>;dbname=www_justice_plus',
            'username' => '<b><i>root</i></b>',
            'password' => '<b><i>xaiTIVP7kB$oHuJecEooq#YsziVvVAzW</i></b>',
            'charset' => 'utf8',
        ],
        'redis' => [
            'class' => 'yii\redis\Connection',
            'hostname' => '<b><i>192.168.216.128</i></b>',
            'port' => 6379,
            'database' => 15,
        ],
        'rabbitMQ' => [
            'class' => \common\components\queue\BasicRabbitMQProducer::class,
            'host' => '<b><i>192.168.216.128</i></b>',
            'port' => 5672,
            'user' => 'justice',
            'password' => '<b><i>justice</i></b>',
            'queueName' => 'justice',
            'exchangeName' => 'justice',
            'exchangeType' => 'topic',
        ],
    ],
];
</pre>

- Update config `justice.plus/environments/dev/common/config/params-local.php` for sentry:
<pre>
[
    'sentryDSN' => '<b><i>http://f3ed86b6e6bd4c6a8c7f1ebf77d65dff:b616b38dc3cd438fbc4ffd789bed18d4@192.168.216.128:12000/2</i></b>',
];
</pre>

- Init
```bash
# cd /var/www/justice.plus
# php init --env=Development --overwrite=All
# php yii migrate
# php yii fixture "*"
# chown -R www-data:www-data /var/www/justice.plus
# php yii serve --docroot="www/web" localhost:8888
# php yii serve --docroot="admin/web" localhost:9999
```

### Production environment

- Update config `justice.plus/environments/prod/common/config/main-local.php` for MySQL / Redis and RabbitMQ:
<pre>
[
    'components' => [
        'db' => [
            'class' => 'yii\db\Connection',
            'dsn' => 'mysql:host=<b><i>127.0.0.1</i></b>;dbname=www_justice_plus',
            'username' => '<b><i>root</i></b>',
            'password' => '<b><i>xaiTIVP7kB$oHuJecEooq#YsziVvVAzW</i></b>',
            'charset' => 'utf8',
        ],
        'redis' => [
            'class' => 'yii\redis\Connection',
            'hostname' => '<b><i>127.0.0.1</i></b>',
            'port' => 6379,
            'database' => 15,
        ],
        'rabbitMQ' => [
            'class' => \common\components\queue\BasicRabbitMQProducer::class,
            'host' => '<b><i>127.0.0.1</i></b>',
            'port' => 5672,
            'user' => 'justice',
            'password' => '<b><i>justice</i></b>',
            'queueName' => 'justice',
            'exchangeName' => 'justice',
            'exchangeType' => 'topic',
        ],
    ],
];
</pre>

- Update config `justice.plus/environments/prod/common/config/params-local.php` for sentry:
<pre>
[
    'sentryDSN' => '<b><i>http://c310ce509417482a98ecf42aaa2fce3d:056872ff2da64d93b121fa615899406e@127.0.0.1:12000/2</i></b>',
];
</pre>

- Init
```bash
# cd /var/www/justice.plus
# php init --env=Production --overwrite=All
# php yii migrate
# chown -R www-data:www-data /var/www/justice.plus
```

- Install Openresty
```bash
# wget -qO - https://openresty.org/package/pubkey.gpg | apt-key add -
# apt -y install software-properties-common
# add-apt-repository -y "deb http://openresty.org/package/ubuntu $(lsb_release -sc) main"
# apt update -y
# apt install -y openresty
```

- Edit `/etc/php/7.1/fpm/pool.d/www.conf` to change PHP-FPM from listening on unix socket to listening on TCP/IP port:
```bash
- listen = /run/php/php7.1-fpm.sock
+ listen = 127.0.0.1:9000
``` 

- Sample server block of `/usr/local/openresty/nginx/conf/nginx.conf`
```
server {
    listen 80;
    server_name admin.justice.plus;

    access_log logs/admin_justice_plus.access.log main;
    error_log logs/admin_justice_plus.error.log warn;

    root /var/www/justice.plus/admin/web;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php$is_args$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}

server {
    listen 80;
    server_name www.justice.plus;

    access_log logs/www_justice_plus.access.log main;
    error_log logs/www_justice_plus.error.log warn;

    root /var/www/justice.plus/www/web;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php$is_args$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

- Start nginx && PHP-fpm
```bash
# /etc/init.d/openresty start
# /etc/init.d/php7.1-fpm start
```