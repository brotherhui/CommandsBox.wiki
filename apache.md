```
yum     install      httpd      -y
rpm -qa httpd
service httpd start

/etc/httpd

yum -y install mod_ssl


sudo apt-get install apache2
a2enmod ssl
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_ajp
sudo a2enmod rewrite
sudo a2enmod deflate
sudo a2enmod headers
sudo a2enmod proxy_balancer
sudo a2enmod proxy_connect
sudo a2enmod proxy_html

sudo a2ensite proxy-ssl-host.conf