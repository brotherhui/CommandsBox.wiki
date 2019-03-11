#Centos环境中的安装
1. 安装nginx
2. 建立drupal的路径
mkdir drupal8.6.10
3. 安装PHP-http://php.net/manual/en/install.unix.nginx.php
从这里找一个最新的镜像 http://php.net/get/php-7.3.3.tar.gz/from/a/mirror
wget http://au1.php.net/get/php-7.3.3.tar.gz/from/this/mirror
mv mirror php-7.3.3.tar.gz
cd php-7.3.3

yum -y install libjpeg libjpeg-devel libpng libpng-devel freetype freetype-devel libxml2 libxml2-devel MySQL pcre-devel
yum -y install curl-devel
yum -y install libxslt-devel

./configure --enable-fpm --with-mysqli

make
sudo make install

cp php.ini-development /usr/local/php/php.ini
cp /usr/local/etc/php-fpm.d/www.conf.default /usr/local/etc/php-fpm.d/www.conf
cp sapi/fpm/php-fpm.conf /usr/local/etc/php-fpm.conf
cp sapi/fpm/php-fpm /usr/local/bin
Locate cgi.fix_pathinfo= and modify it as follows:
cgi.fix_pathinfo=0

php-fpm.conf must be modified to specify that php-fpm must run as the user www-data and the group www-data before we can start the service:

vim /usr/local/etc/php-fpm.d/www.conf
Find and modify the following:

; Unix user/group of processes
; Note: The user is mandatory. If the group is not set, the default user's group
;       will be used.
user = www-data
group = www-data


Edit /usr/local/etc/php-fpm.conf document introduced * .conf part, change to the correct path include = / usr / local / etc / php-fpm.d / *. Conf
vim /usr/local/etc/php-fpm.conf set path to 
include = /usr/local/etc/php-fpm.d/*. Conf

If there is no /usr/local/etc/php-fpm.d directory, create the directory.


The php-fpm service can now be started:

/usr/local/bin/php-fpm
This guide will not configure php-fpm any further, if you are interested in further configuring php-fpm then please consult the documentation.

Nginx must now be configured to support the processing of PHP applications:

vim /usr/local/nginx/conf/nginx.conf
Modify the default location block to be aware it must attempt to serve .php files:

location / {
    root   html;
    index  index.php index.html index.htm;
}
The next step is to ensure that .php files are passed to the PHP-FPM backend. Below the commented default PHP location block, enter the following:

location ~* \.php$ {
    fastcgi_index   index.php;
    fastcgi_pass    127.0.0.1:9000;
    include         fastcgi_params;
    fastcgi_param   SCRIPT_FILENAME    $document_root$fastcgi_script_name;
    fastcgi_param   SCRIPT_NAME        $fastcgi_script_name;
}
Restart Nginx.

sudo /usr/local/nginx/sbin/nginx -s stop
sudo /usr/local/nginx/sbin/nginx
Create a test file

rm /usr/local/nginx/html/index.html
echo "<?php phpinfo(); ?>" >> /usr/local/nginx/html/index.php


