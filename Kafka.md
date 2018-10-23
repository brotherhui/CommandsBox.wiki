# 笔记
http://kafka.apache.org/documentation.html
## 4. 设计
### 4.1 激情
### 4.2 持久化
不要害怕文件系统
JVM得特点是: 
1. 内存中得对象占用得空间很大， 通常是2倍实际得数据大小
2. Java得垃圾回收会显著增加和变慢in-heap中得数据增加
Kafka直接使用页面缓存和文件系统， 对比内存缓存或者其他得结构。
 
通常得持久化消息系统都是BTREE结构一个queue， 广泛使用， 但是又很高得开销。 Btree operations are O(log N). Normally O(log N) is considered essentially equivalent to constant time, but this is not true for disk operations. 磁盘寻址是10ms一次， 所以每个磁盘只能做一个寻址在同一时间。 因此存储系统通常都会跟非常快得缓存操作集成。 这样tree结构得性能不再是线性， 当数据量翻倍得时候， 实际情况会超过2倍。

直接使用持久化得queue得好处是所有得操作都是O(1), 读不会阻塞写。  虽然他们得寻道性能很差， 但是会跟磁盘大小解耦， 会充分利用磁盘便宜，容量大得特性。

### 4.3 效率
IO操作以发送文件为例子
1. 操作系统从磁盘读取数据进页面缓存在核心区
2. 应用系统从核心区把数据读取道用户缓冲区
3. 应用系统把数据写入核心区得socket缓冲区
4. 操作系统把数据从socket缓冲区拷贝道NIC缓冲区然后通过网络发送
kafka为了减少这些拷贝， 直接是在页面缓冲区中操作数据, 由一个zero-copy得support. 参考这里http://www.ibm.com/developerworks/linux/library/j-zerocopy

End-to-end Batch Compression
Kafka通常把一批数据压缩传送来减少带宽占用， GZIP, Snappy and LZ4 

4.5 消费者
使用PULL
离线数据导入到处

4.6 消息投递方式
最多1次
最少1次
只有1次

4.7 Replication

Leader选举
Kafka takes a slightly different approach to choosing its quorum set. Instead of majority vote, Kafka dynamically maintains a set of in-sync replicas (ISR) that are caught-up to the leader. Only members of this set are eligible for election as leader. A write to a Kafka partition is not considered committed until all in-sync replicas have received the write. This ISR set is persisted to ZooKeeper whenever it changesBecause of this, any replica in the ISR is eligible to be elected leader. This is an important factor for Kafka's usage model where there are many partitions and ensuring leadership balance is important. With this ISR model and f+1 replicas, a Kafka topic can tolerate f failures without losing committed messages.


