```
openssl x509 -in ca.crt -inform der -outform pem -out cert.pem

# 查看CPU核数
cat /proc/cpuinfo | grep ^processor /proc/cpuinfo | wc -l

# 矫正时间
Debian系统安装NTP校时包：
1    apt-get install ntpdate
CentOS系统安装NTP校时包：
1    yum install ntp
校时命令：
1    ntpdate cn.pool.ntp.org


dos2unix entrypoint.sh
sed -i 's/^M//g' entrypoint.sh

查看mount的日志
grep -e mount -e ext4 -lR /var/log 2> /dev/null


tree -d -L 3

查看磁盘io
apt install sysstat
iostat -x l

磁盘占用情况
 df -lh
du --max-depth=1 -h 
du --max-depth=1 -h /usr/
du -sh /usr/

root@botzero-dev-api:/var/lib/jenkins/workspace/BotZero# du --max-depth=1 -h
11G     ./Test
11G     ./Dev
