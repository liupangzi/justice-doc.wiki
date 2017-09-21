# Install PHP

- PHP 7.1
```bash
# rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
# rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
# yum install -y php71w-bcmath php71w-cli php71w-common php71w-fpm php71w-gd php71w-mbstring php71w-mcrypt php71w-mysqlnd php71w-opcache php71w-pdo php71w-process php71w-xml php71w-xmlrpc
```

- Sample /etc/php-fpm.d/www.conf
```
[www]
user = nobody
group = nobody

listen = 127.0.0.1:9000

pm = dynamic
pm.max_children = 50
pm.start_servers = 5
pm.min_spare_servers = 5
pm.max_spare_servers = 35
pm.process_idle_timeout = 10s;
pm.max_requests = 500

slowlog = /var/log/php-fpm/www-slow.log
request_slowlog_timeout = 10s
```

- Composer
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

### for development environment
```bash
# cd /var/www/justice.plus
# php init --env=Development --overwrite=All
// Here, replcae `192.168.216.128` in `/var/www/justice.plus/common/config/main-local.php` with your own IP(including MySQL / RabbitMQ / Redis)
# php yii migrate
# php yii fixture "*"
# chown -R nobody:nobody /var/www/justice.plus
# php yii serve --docroot="www/web" localhost:8888
# php yii serve --docroot="admin/web" localhost:9999
```

### for production environment
```bash
# cd /var/www/justice.plus
# php init --env=Production --overwrite=All
// Here, replcae `127.0.0.1` in `/var/www/justice.plus/common/config/main-local.php` with your own IP(including MySQL / RabbitMQ / Redis)
# php yii migrate
# chown -R nobody:nobody /var/www/justice.plus
```

# Nginx

- Install Openresty
```bash
# yum install -y yum-utils
# yum-config-manager --add-repo https://openresty.org/package/centos/openresty.repo
# yum install -y openresty
```

- Sample server block of nginx.conf
```
server {
    listen 80;
    server_name admin.justice.plus;

    access_log /var/log/nginx/admin_justice_plus.access.log main;
    error_log /var/log/nginx/admin_justice_plus.error.log warn;

    root /var/www/justice.plus/admin/web;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php$is_args$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9001;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}

server {
    listen 80;
    server_name www.justice.plus;

    access_log /var/log/nginx/www_justice_plus.access.log main;
    error_log /var/log/nginx/www_justice_plus.error.log warn;

    root /var/www/justice.plus/www/web;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php$is_args$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass 127.0.0.1:9001;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

- Start nginx
```bash
# service openresty start
```