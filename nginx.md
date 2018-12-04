```
sudo rpm -Uvh http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm
sudo yum install -y nginx
sudo systemctl start nginx.service
sudo systemctl enable nginx.service

/etc/nginx/conf.d/
nginx -c nginx.conf

nginx -t


#### 重新添加模块, nginx vts
https://github.com/vozlt/nginx-module-vts

nginx -V
mv /usr/sbin/nginx /usr/sbin/nginx.20181114
cp -r /etc/nginx /etc/nginx.20181114

mkdir /root/nginx-vts-module
cd /root/nginx-vts-module
git clone git://github.com/vozlt/nginx-module-vts.git

mkdir /root/nginxsrc
cd /root/nginxsrc
wget http://nginx.org/download/nginx-1.14.0.tar.gz 
tar zxvf nginx-1.14.0.tar.gz
cd /root/nginxsrc/nginx-1.14.0

yum -y install pcre-devel
yum -y install openssl openssl-devel 
yum -y install libxslt-devel

./configure --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --modules-path=/usr/lib64/nginx/modules --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --pid-path=/var/run/nginx.pid --lock-path=/var/run/nginx.lock --http-client-body-temp-path=/var/cache/nginx/client_temp --http-proxy-temp-path=/var/cache/nginx/proxy_temp --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp --http-scgi-temp-path=/var/cache/nginx/scgi_temp --user=nginx --group=nginx --with-compat --with-file-aio --with-threads --with-http_addition_module --with-http_auth_request_module --with-http_dav_module --with-http_flv_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_mp4_module --with-http_random_index_module --with-http_realip_module --with-http_secure_link_module --with-http_slice_module --with-http_ssl_module --with-http_stub_status_module --with-http_sub_module --with-http_v2_module --with-mail --with-mail_ssl_module --with-stream --with-stream_realip_module --with-stream_ssl_module --with-stream_ssl_preread_module --with-cc-opt='-O2 -g -pipe -Wall -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector-strong --param=ssp-buffer-size=4 -grecord-gcc-switches -m64 -mtune=generic -fPIC' --with-ld-opt='-Wl,-z,relro -Wl,-z,now -pie' --add-module=/root/nginx-vts-module/nginx-module-vts

make -j2
objs/nginx -t 
objs/nginx -V
cp -f objs/nginx /usr/sbin/ 
nginx -s reload

# NTP服务器时间
for n in {1..7};do /usr/sbin/ntpdate ntp$n.aliyun.com;sleep 1;done


# 安装超时请求日志模块
mkdir /root/ngx_http_var_request_speed
cd /root/ngx_http_var_request_speed
git clone git://github.com/nginx-modules/ngx_http_var_request_speed.git

mkdir /root/nginxsrc
cd /root/nginxsrc
wget http://nginx.org/download/nginx-1.10.3.tar.gz 
tar zxvf nginx-1.10.3.tar.gz
cd /root/nginxsrc/nginx-1.10.3


也可用apt直接安装：
apt-cache search pcre 查找pcre
下面只安装pcrecpp
apt-get install libpcre++-dev   安装pcrecpp开发文件
apt-get install openssl
apt-get install libssl-dev

apt-get install libxml-libxslt-perl
apt-get install libxml2-dev libxslt-dev python-dev
apt-get install libgd2-xpm-dev
apt-get install libgeoip-dev

./configure --prefix=/etc/nginx --with-cc-opt='-g -O2 -fPIE -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2' --with-ld-opt='-Wl,-Bsymbolic-functions -fPIE -pie -Wl,-z,relro -Wl,-z,now' --prefix=/usr/share/nginx --conf-path=/etc/nginx/nginx.conf --http-log-path=/var/log/nginx/access.log --error-log-path=/var/log/nginx/error.log --lock-path=/var/lock/nginx.lock --pid-path=/run/nginx.pid --http-client-body-temp-path=/var/lib/nginx/body --http-fastcgi-temp-path=/var/lib/nginx/fastcgi --http-proxy-temp-path=/var/lib/nginx/proxy --http-scgi-temp-path=/var/lib/nginx/scgi --http-uwsgi-temp-path=/var/lib/nginx/uwsgi --with-debug --with-pcre-jit --with-ipv6 --with-http_ssl_module --with-http_stub_status_module --with-http_realip_module --with-http_auth_request_module --with-http_addition_module --with-http_dav_module --with-http_geoip_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_image_filter_module --with-http_v2_module --with-http_sub_module --with-http_xslt_module --with-stream --with-stream_ssl_module --with-mail --with-mail_ssl_module --with-threads --add-module=/root/ngx_http_var_request_speed/ngx_http_var_request_speed --add-module=/root/nginx-vts-module/nginx-module-vts
make -j2
objs/nginx -t 
objs/nginx -V
cp -f objs/nginx /usr/sbin/ 
nginx -s reload


# nginx jdomain
mkdir /root/ngx_upstream_jdomain
cd /root/ngx_upstream_jdomain
git clone git://github.com/wdaike/ngx_upstream_jdomain.git
cd /root/nginxsrc/nginx-1.10.3
./configure --prefix=/etc/nginx --with-cc-opt='-g -O2 -fPIE -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2' --with-ld-opt='-Wl,-Bsymbolic-functions -fPIE -pie -Wl,-z,relro -Wl,-z,now' --prefix=/usr/share/nginx --conf-path=/etc/nginx/nginx.conf --http-log-path=/var/log/nginx/access.log --error-log-path=/var/log/nginx/error.log --lock-path=/var/lock/nginx.lock --pid-path=/run/nginx.pid --http-client-body-temp-path=/var/lib/nginx/body --http-fastcgi-temp-path=/var/lib/nginx/fastcgi --http-proxy-temp-path=/var/lib/nginx/proxy --http-scgi-temp-path=/var/lib/nginx/scgi --http-uwsgi-temp-path=/var/lib/nginx/uwsgi --with-debug --with-pcre-jit --with-ipv6 --with-http_ssl_module --with-http_stub_status_module --with-http_realip_module --with-http_auth_request_module --with-http_addition_module --with-http_dav_module --with-http_geoip_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_image_filter_module --with-http_v2_module --with-http_sub_module --with-http_xslt_module --with-stream --with-stream_ssl_module --with-mail --with-mail_ssl_module --with-threads --add-module=/root/ngx_http_var_request_speed/ngx_http_var_request_speed --add-module=/root/nginx-vts-module/nginx-module-vts --add-module=/root/ngx_upstream_jdomain/ngx_upstream_jdomain
make -j2
objs/nginx -t 
objs/nginx -V
cp -f objs/nginx /usr/sbin/ 
nginx -s reload
