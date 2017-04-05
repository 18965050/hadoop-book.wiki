## I/O

### Data Integrity
Hadoop HDFS使用 CRC-32C(注意: 不是CRC-32)来检测数据的完整性. 

无论在数据读或写的情况下, HDFS都通过CheckSum来校验数据的完整性. 一旦校验失败, 则抛出IOException的子类异常. 同时, HDFS的DataNode内部有个BataBlockScanner后台线程周期性的确认存储在block上的数据完整性.

数据完整性校验对于client来说是"隐藏"的, 因为一旦出险校验失败, namenode就会得到通知, 并标记崩溃的block和重新分配新的datanode进行数据复制. 

可以通过在调用FileSystem.open()方法前调用FileSystem.setVerifyCheckSum(false)来关闭checksum.

#### LocalFileSystem
Hadoop LocalFileSystem是客户端校验的类。在使用LocalFileSystem写文件时，会透明的创建一个.filename.crc的文件。校验文件大小的字节数由io.bytes.per.checksum属性设置，默认是512bytes,即每512字节就生成一个CRC-32校验和。

.filename.crc文件会存 io.bytes.per.checksum的信息。在读取的时候，会根据此文件进行校验。

事实上LocalFileSystem是通过继承ChecksumFileSystem实现校验的工作。

### Compression
![压缩格式](attachment/img/5/compression-format.png)

注意Splittable选项. 当一个压缩算法不支持Splittable时, 在做Map任务时不会多个Mapper并发操作, 只会有一个Mapper操作. 

压缩是在存储空间和CPU使用上做平衡. 

压缩算法使用Codec来表示. 在Hadoop内部, 压缩算法都实现了CompressionCodec接口

![压缩算法](attachment/img/5/compression-codec.png)

hadoop中关于compression的一些配置属性:
![压缩配置](attachment/img/5/compression-config-prop.png)

### Serialization
一般, 我们对于序列化的要求有:
- compact: 能存放更多
- fast: 最小化数据读写的附加信息
- extensible: 兼容原有的数据格式
- interoperable: 能使用更多的语言


#### Writable
![Writable类结构](attachment/img/5/writable-class-hierarchy.png)

#### Text
Hadoop中的Text使用UTF-8的编码方式, 但Java String采用的是Unicode的编码方式(注意不要混淆Unicode和UTF-16编码方式的区别). 对于下面的例子:
![Text Vs String](attachment/img/5/text-vs-string.png)
展示了它们编码的不同

### File Based Data Structure

#### SequenceFile
SequenceFile类似于Log文件中的记录. 所不同的在于Log文件记录是文本, 而SequenceFile为二进制数据.

SequenceFile是一个由二进制序列化过的key/value的字节流组成的文本存储文件，它可以在map/reduce过程中的input/output 的format时被使用。在map/reduce过程中，map处理文件的临时输出就是使用SequenceFile处理过的。 所以一般的SequenceFile均是在FileSystem中生成，供map调用的原始文件

SequenceFile是 Hadoop 的一个重要数据文件类型，它提供key-value的存储，但与传统key-value存储（比如hash表，btree）不同的是，它是append only的，于是你不能对已存在的key进行写操作。 SequenceFile可以作为小文件的容器，可以通过它将小文件包装起来传递给MapReduce进行处理。

SequenceFile提供了两种定位文件位置的方法
- seek(long poisitiuion):poisition必须是记录的边界，否则调用next()方法时会报错
- sync(long poisition):Poisition可以不是记录的边界，如果不是边界，会定位到下一个同步点，如果Poisition之后没有同步点了，会跳转到文件的结尾位置

 SequenceFile 有三种压缩态：

- Uncompressed – 未进行压缩的状
- record compressed - 对每一条记录的value值进行了压缩（文件头中包含上使用哪种压缩算法的信息）
- block compressed – 当数据量达到一定大小后，将停止写入进行整体压缩，整体压缩的方法是把所有的keylength,key,vlength,value 分别合在一起进行整体压缩，块的压缩效率要比记录的压缩效率高

每一个SequenceFile都包含一个“头”（header)。Header包含了以下几部分。
1. SEQ三个魔术字母的byte数组
2. Version number的byte，目前为数字3的byte(?)
3. Key和Value的类名
4. 压缩相关的信息
5. 其他用户定义的元数据
6. 同步标记，sync marker

![SequenceFile Header](attachment/img/5/sequence-file-header.png)

对于每一条记录（K-V），其内部格式根据是否压缩而不同。SequenceFile的压缩方式有两种，“记录压缩”（record compression）和“块压缩”（block compression）。如果是记录压缩，则只压缩Value的值。如果是块压缩，则将多条记录一并压缩，包括Key和Value。具体格式如下面两图所示：

![不压缩或记录压缩](attachment/img/5/sequence-file-no-compression-or-record-compression.png)

![块压缩](attachment/img/5/sequence-file-block-compression.png)

#### MapFile
MapFile是排序后的SequenceFile,通过观察其目录结构可以看到MapFile由两部分组成，分别是data和index。

index作为文件的数据索引，主要记录了每个Record的key值，以及该Record在文件中的偏移位置。在MapFile被访问的时候,索引文件会被加载到内存，通过索引映射关系可迅速定位到指定Record所在文件位置，因此，相对SequenceFile而言，MapFile的检索效率是高效的，缺点是会消耗一部分内存来存储index数据。

需注意的是，MapFile并不会把所有Record都记录到index中去，默认情况下每隔128条记录存储一个索引映射。当然，记录间隔可人为修改，通过MapFIle.Writer的setIndexInterval()方法，或修改io.map.index.interval属性；

另外，与SequenceFile不同的是，MapFile的KeyClass一定要实现WritableComparable接口,即Key值是可比较的。

![MapFile 结构](attachment/img/5/map-file-structure.png)
