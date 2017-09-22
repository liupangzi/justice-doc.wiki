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

- Replace `192.168.216.128` in `/var/www/justice.plus/common/config/main-local.php` with your own IP(including MySQL / RabbitMQ / Redis) before `# php yii migrate`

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

- Replace `127.0.0.1` in `/var/www/justice.plus/common/config/main-local.php` with your own IP(including MySQL / RabbitMQ / Redis) before `# php yii migrate`
```bash
# cd /var/www/justice.plus
# php init --env=Production --overwrite=All
# php yii migrate
# chown -R www-data:www-data /var/www/justice.plus
```

- Install Openresty
```bash
# wget -qO - https://openresty.org/package/pubkey.gpg | sudo apt-key add -
# apt -y install software-properties-common
# add-apt-repository -y "deb http://openresty.org/package/ubuntu $(lsb_release -sc) main"
# apt update -y
# apt install -y openresty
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
# /etc/init.d/openresty start
```