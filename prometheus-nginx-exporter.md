```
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
./configure --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --modules-path=/usr/lib64/nginx/modules --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --pid-path=/var/run/nginx.pid --lock-path=/var/run/nginx.lock --http-client-body-temp-path=/var/cache/nginx/client_temp --http-proxy-temp-path=/var/cache/nginx/proxy_temp --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp --http-scgi-temp-path=/var/cache/nginx/scgi_temp --user=nginx --group=nginx --with-compat --with-file-aio --with-threads --with-http_addition_module --with-http_auth_request_module --with-http_dav_module --with-http_flv_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_mp4_module --with-http_random_index_module --with-http_realip_module --with-http_secure_link_module --with-http_slice_module --with-http_ssl_module --with-http_stub_status_module --with-http_sub_module --with-http_v2_module --with-mail --with-mail_ssl_module --with-stream --with-stream_realip_module --with-stream_ssl_module --with-stream_ssl_preread_module --with-cc-opt='-O2 -g -pipe -Wall -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector-strong --param=ssp-buffer-size=4 -grecord-gcc-switches -m64 -mtune=generic -fPIC' --with-ld-opt='-Wl,-z,relro -Wl,-z,now -pie' --add-module=/root/nginx-vts-module/nginx-module-vts

make -j2
objs/nginx -t 
objs/nginx -V
cp -f objs/nginx /usr/sbin/ 
nginx -s reload

#### 在nginx 中配置
http {
    vhost_traffic_status_zone;

    ...

    server {

        ...

        location /status {
            vhost_traffic_status_display;
            vhost_traffic_status_display_format html;
        }
    }
}

#### 安装promethues vts exporter
https://github.com/hnlq715/nginx-vts-exporter

1 go get github.com/hnlq715/nginx-vts-exporter
2 /root/go/src/github.com/hnlq715/nginx-vts-exporter
3 make
4 make docker
5 docker images
6 docker run  -ti --rm --env NGINX_STATUS="https://localhost/status/format/json" nginx-vts-exporter:master
7   nginx-vts-exporter -nginx.scrape_uri=https://localhost/status/format/json
8 access http://192.168.135.111:9913/metrics