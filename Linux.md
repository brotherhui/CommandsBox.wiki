openssl x509 -in ca.crt -inform der -outform pem -out cert.pem

# 查看CPU核数
cat /proc/cpuinfo | grep ^processor /proc/cpuinfo | wc -l