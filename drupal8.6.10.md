#Centos环境中的安装
https://www.drupal.org/docs/8/install
```
1. 建立drupal的路径
mkdir drupal8.6.10
cd drupal8.6.10

##################################
####### install postgresql #######
##################################

安装postgresql
1、添加RPM
yum install https://download.postgresql.org/pub/repos/yum/9.5/redhat/rhel-7-x86_64/pgdg-centos95-9.5-2.noarch.rpm
2、安装PostgreSQL 9.5
yum install postgresql95-server postgresql95-contrib
3、初始化数据库
/usr/pgsql-9.5/bin/postgresql95-setup initdb
4、设置开机自启动
systemctl enable postgresql-9.5.service
5、启动服务
systemctl start postgresql-9.5.service
6、查看版本
psql --version
7、修改密码
su - postgres
psql -U postgres
ALTER USER postgres WITH PASSWORD '123456';
\q 退出
exit

8、开启远程访问
vi /var/lib/pgsql/9.5/data/postgresql.conf
修改#listen_addresses = 'localhost'  为  listen_addresses='*'

9、信任远程连接
vi /var/lib/pgsql/9.5/data/pg_hba.conf

修改如下内容，信任指定服务器连接
# IPv4 local connections:
#host    all            all      127.0.0.1/32      ident
#host    all            all      192.168.137.1/32（需要连接的服务器IP）  trust
host    all            all      0.0.0.0/0（用密码登陆）  md5
10、重启
systemctl restart postgresql-9.5.service

11. 创建一个drupal数据库
su - postgres
psql -U postgres
//createdb --encoding=UNICODE --owner=postgres drupal;
create database drupal OWNER postgres;
\q
exit

##################################
#######    install nginx   #######
##################################
1. 安装nginx
please follow this https://github.com/brotherhui/CommandsBox/wiki/nginx

##################################
#######     install php    #######
##################################
3. 安装PHP -http://php.net/manual/en/install.unix.nginx.php
从这里找一个最新的镜像 http://php.net/get/php-7.3.3.tar.gz/from/a/mirror
wget http://au1.php.net/get/php-7.3.3.tar.gz/from/this/mirror
mv mirror php-7.3.3.tar.gz
tar zxf php-7.3.3.tar.gz
cd php-7.3.3


PHP OPCODE CACHING
Not enabled
PHP OPcode caching can improve your site's performance considerably. It is highly recommended to have OPcache installed on your server.



https://blog.csdn.net/u011608531/article/details/50756112
yum -y install libjpeg libjpeg-devel libpng libpng-devel freetype freetype-devel libxml2 libxml2-devel MySQL pcre-devel
yum -y install curl-devel
yum -y install libxslt-devel
yum -y install postgresql-devel
make clean
./configure --with-mysqli \
--with-gd \
--enable-mysqlnd \
--enable-opcache \
--enable-mbstring \
--with-pdo-mysql \
--enable-fpm \
--with-fpm-user=www-data \
--with-fpm-group=www-data \
--with-curl \
--with-zlib \
--with-mhash \
--with-pgsql=/usr/pgsql-9.5/ \
--with-pdo-pgsql \
--with-openssl
make
sudo make install

cp php.ini-development /usr/local/php/php.ini
cp /usr/local/etc/php-fpm.d/www.conf.default /usr/local/etc/php-fpm.d/www.conf
cp sapi/fpm/php-fpm.conf /usr/local/etc/php-fpm.conf
cp sapi/fpm/php-fpm /usr/local/bin
vim /usr/local/php/php.ini
Locate cgi.fix_pathinfo= and modify it as follows:
cgi.fix_pathinfo=0

php-fpm.conf must be modified to specify that php-fpm must run as the user www-data and the group www-data before we can start the service:
vim /usr/local/etc/php-fpm.d/www.conf
Find and modify the following:
user = www-data
group = www-data

# add user and group
groupadd -g 33 www-data
useradd -g www-data www-data -u 1000
usermod -g root www-data

vim /usr/local/etc/php-fpm.conf
Set path to 
include = /usr/local/etc/php-fpm.d/*.conf

Start php-fpm:

/usr/local/bin/php-fpm
ps aux | grep php

###################################
#######    nginx and php    #######
###################################
配置nginx和php的关联

vim /etc/nginx/conf/nginx.conf
make sure the nginx.conf is looks like this:

user  www-data;
worker_processes  auto;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;

events {
    worker_connections  1024;
    use epoll;
    multi_accept on;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;
    #access_log off;
    sendfile    on;
    tcp_nopush  on;
    tcp_nodelay on;
    keepalive_timeout  120s 120s;
    keepalive_requests 10000;
    gzip off;
    #gzip on;
    #gzip_min_length 10240;
    #gzip_proxied expired no-cache no-store private auth;
    #gzip_types text/plain text/css text/xml text/javascript application/x-javas
cript application/json application/xml;
    #gzip_disable msie6;
    #proxy_buffering on;

    open_file_cache max=200000 inactive=20s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;
    include /etc/nginx/conf.d/*.conf;

    client_body_buffer_size  128k;
    client_header_buffer_size 3m;
    client_body_timeout   5s;
    client_header_timeout 5s;

    sendfile_max_chunk 0;
    vhost_traffic_status_zone;
}

The next step is to ensure that .php files are passed to the PHP-FPM backend. Below the commented default PHP location block, enter the following:

Then added a new conf into conf.d
server {
    listen      9090;

    #charset koi8-r;
    #access_log  /var/log/nginx/host.access.log  main;

    location / {
        root   html;
        index  index.php index.html index.htm;
    }

    location ~ \.php$ {
         fastcgi_index   index.php;
         fastcgi_pass    127.0.0.1:9000;
         include         fastcgi_params;
         fastcgi_param   SCRIPT_FILENAME    $document_root$fastcgi_script_name;
         fastcgi_param   SCRIPT_NAME        $fastcgi_script_name;

    }

}


Restart Nginx.

service nginx restart

Create a test file
rm /etc/nginx/html/index.html
echo "<?php phpinfo(); ?>" >> /etc/nginx/html/index.php
curl http://localhost:9090
到这一步以后php的环境就配好了



6. 安装drupal
cd /root/drupal8.6.10/
wget https://ftp.drupal.org/files/projects/drupal-8.6.10.tar.gz
tar zxf drupal-8.6.10.tar.gz

根据这个https://www.drupal.org/docs/user_guide/en/install-manual.html
cd /root/drupal8.6.10/drupal-8.6.10
cp -R * /etc/nginx/html

cd /root/drupal8.6.10/drupal-8.6.10/sites/default
cp default.settings.php settings.php
chmod 777 settings.php



然后确保drupal.conf像这样
server {
        listen 9090;

        root /root/drupal8.6.10/drupal-8.6.10;
        index index.php index.html index.htm;

        location / {
                try_files $uri @rewrite;
        }

        location @rewrite {
                rewrite ^/(.*)$ /index.php?q=$1;
        }

        location ~ \.php$ {
                fastcgi_split_path_info ^(.+\.php)(/.+)$;
                fastcgi_pass 127.0.0.1:9000;
                fastcgi_index index.php;
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name
;
        }

}


##################################
####### install composer#######
##################################

安装composer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '48e3236262b34d30969dca3c37281b3b4bbe3221bda826ac6a9a62d6444cdb0dcd0615698a5cbe587c3f0fe57a54d8f5') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
mv composer.phar /usr/local/bin/composer


