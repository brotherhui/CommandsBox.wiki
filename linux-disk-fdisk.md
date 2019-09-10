```
查看可用磁盘
fdisk -lu

fdisk /dev/sdc

在Command (m for help)提示符后面输入n，执行 add a new partition 指令给硬盘增加一个新分区。
 出现Command action时，输入p，）。
 出现Partition number(1-4)时，输入１表示只分一个区。
 后续指定起启柱面（cylinder）号完成分区。
在Command (m for help)提示符后面输入p，显示分区表。

在Command (m for help)提示符后面输入w，保存分区表。
系统提示：The partition table has been altered!

显示出Device的名字 比如/dev/sdd1

格式化磁盘
mkfs.ext4 /dev/sdc1

mkdir /data
挂载分区

mount /dev/sdc1 /data

指定硬盘分区文件系统类型为ext4 ，同时将 /dev/sdc1 分区挂载到目录/data

cat /etc/fstab

/dev/mapper/ubuntu--vg-root /               ext4    errors=remount-ro 0       1
/dev/mapper/ubuntu--vg-swap_1 none            swap    sw              0       0
/dev/sdb1               /media/sdb1             ext4    rw              0      0
/dev/sdc1               /data             ext4    rw              0      0

修改fstab 保持磁盘关系
重启服务器 执行df -h




