## HDFS

### 设计原则
HDFS被设计适用如下原则:
- 大文件存储
- 流数据访问: 一次写入, 多次读出
- 常规硬件配置

不适用于:
- 及时数据访问
- 大量小文件存储
- 多个写入, 任意修改: HDFS中只有一个writer, 并且是以append的方式写入文件的.


### 概念
#### Block
块是HDFS文件系统中的最小单位. 但和Unix文件系统中块的大小相比, 它要大很多. Unix系统块一般是512字节, 而HDFS block默认大小为128M. 另外, 和unix系统block存储小文件,即便不足一个块也会占用这个块不同, HDFS中的block对于小文件存储, 不会被此文件占用.(比如block大小为128M, 文件大小为1M, 则此文件只占用1M, 而不是128M)

HDFS中block之所以设置这么大, 是为了最小化数据寻址时间. 

HDFS中抽象出块(Block)的概念有如下的好处:
- 一个文件不需要存储在单一磁盘中, 可以分开存储
- 使得数据存储得到简化. 可以很容易计算存储一个文件需要几个块. 另外, 数据元信息(权限等)不需要和块一起存储,可以放在单独的系统中. 
- 提升了容错和扩展功能. 因为可做集群处理.  

### NameNode和DataNode
NameNode管理文件系统的名称空间, 其存放文件系统的树形结构,已经树形结构中文件和目录的元信息, 这些信息会被存放在两种文件中: image file和edit log. namenode也会从datanode获知一个文件对应block的存放位置, 但namenode并不保存block的位置信息, 因为这些信息是在HDFS启动时由datanode构建的

DataNode在HDFS中是实际干活的. 它会存储或检索block, 并周期性的告诉namenode其上面的块列表信息

一旦NameNode崩溃, HDFS也就崩溃了.因此需要对NameNode做特殊处理. Hadoop中提供了两种方式:
- 备份NameNode到多个磁盘中
- 使用Second NameNode. 它会周期性的将edit log合并到image中(防止edit log过大). image是namenode启动加载文件. 通常情况下, second namenode运行在CPU核数比较多, 内存比较大的机器上. second namenode并不是用于在namenode崩溃时替代namenode, 只是用于缩短namenode启动重演edit log花费太长的时间.

### Block Caching
block可通过cache指令被缓存到datanode的cache pool中.

### HDFS联盟
Hadoop 2.x版本中,允许多个namenode存在. 每个namenode对应不同的目录. namenode之间相互独立, 互不影响. 

### HDFS HA
根据上面所说, NameNode是Hadoop集群中唯一存在单点故障的地方. 目前Hadoop通过NameNode复制HA(主从)来解决这个问题

### CLI
```
hadoop fs -help		#查看所有命令

hadoop fs -copyFromLocal input/docs/quangle.txt hdfs://localhost/user/tom/quangle.txt		#拷贝本地文件到HDFS

hadoop fs -mkdir books
hadoop fs -ls .
```

### Hadoop FileSystem
![Hadoop文件系统](attachment/img/3/hadoop-filesystems.png)

### 访问HDFS的Client API
- 通过java.net.URL和FsUrlStreamHandlerFactory的方式(参考URLCat.java)
- 通过org.apache.hadoop.fs.FileSystem的方式(参考FileSystemCat)

FSDataOutputStream的flush()方法并不保证数据被刷新到所有复制节点中. 因此会有一致性问题. 可通过hflush()方法, 这个方法会把一致性的刷新到内存中而不是磁盘中. close()方法隐式的调用了hflush()方法. 

后面有很多关于操作HDFS的例子, 这里不一一举例了, 直接看文档

### 数据流处理
#### 读
![读流程](attachment/img/3/hdfs-read-data-flow.png)

客户端(client)用FileSystem的open()函数打开文件

DistributedFileSystem用RPC调用元数据节点，得到文件的数据块信息。

对于每一个数据块，元数据节点返回保存数据块的数据节点的地址。

DistributedFileSystem返回FSDataInputStream给客户端，用来读取数据。

客户端调用stream的read()函数开始读取数据。

DFSInputStream连接保存此文件第一个数据块的最近的数据节点。

Data从数据节点读到客户端(client)

当此数据块读取完毕时，DFSInputStream关闭和此数据节点的连接，然后连接此文件下一个数据块的最近的数据节点。

当客户端读取完毕数据的时候，调用FSDataInputStream的close函数。

在读取数据的过程中，如果客户端在与数据节点通信出现错误，则尝试连接包含此数据块的下一个数据节点。

失败的数据节点将被记录，以后不再连接。

Hadoop中对于网络拓扑距离的计算:
- 同一个节点上距离为0
- 同一个机架内距离为2
- 不同机架但同一个数据中心距离为4
- 不同数据中心距离为6

```
distance(/d1/r1/n1, /d1/r1/n1) = 0 (processes on the same node)
distance(/d1/r1/n1, /d1/r1/n2) = 2 (different nodes on the same rack)
distance(/d1/r1/n1, /d1/r2/n3) = 4 (nodes on different racks in the same data center)
distance(/d1/r1/n1, /d2/r3/n4) = 6 (nodes in different data centers)
```

### 写
![写流程](attachment/img/3/hdfs-write-data-flow.png)

客户端调用create()来创建文件

DistributedFileSystem用RPC调用元数据节点，在文件系统的命名空间中创建一个新的文件。

元数据节点首先确定文件原来不存在，并且客户端有创建文件的权限，然后创建新文件。

DistributedFileSystem返回DFSOutputStream，客户端用于写数据。

客户端开始写入数据，DFSOutputStream将数据分成块，写入data queue。

Data queue由Data Streamer读取，并通知元数据节点分配数据节点，用来存储数据块(每块默认复制3块)。分配的数据节点放在一个pipeline里。

Data Streamer将数据块写入pipeline中的第一个数据节点。第一个数据节点将数据块发送给第二个数据节点。第二个数据节点将数据发送给第三个数据节点。

DFSOutputStream为发出去的数据块保存了ack queue，等待pipeline中的数据节点告知数据已经写入成功。

如果数据节点在写入的过程中失败：

关闭pipeline，将ack queue中的数据块放入data queue的开始。

当前的数据块在已经写入的数据节点中被元数据节点赋予新的标示，则错误节点重启后能够察觉其数据块是过时的，会被删除。

失败的数据节点从pipeline中移除，另外的数据块则写入pipeline中的另外两个数据节点。

元数据节点则被通知此数据块是复制块数不足，将来会再创建第三份备份。

当客户端结束写入数据，则调用stream的close函数。此操作将所有的数据块写入pipeline中的数据节点，并等待ack queue返回成功。最后通知元数据节点写入完毕。

在写入失败过程中, 可能不止一个DataNode失败. 只要写入数满足dfs.namenode.replication.min的配置值(默认为1), 就表示写入成功. 后续会异步数据复制, 直到满足dfs.replication的配置值(默认为3)

Hadoop对于数据块复制采取的策略是:
- 第一个数据块复制放在client请求的节点上
- 第二个数据块复制放在同一个rack上
- 第三个数据块复制放在同一个rack上的另外节点

![HDFS复制策略](attachment/img/3/hdfs-replica-policy.png)

