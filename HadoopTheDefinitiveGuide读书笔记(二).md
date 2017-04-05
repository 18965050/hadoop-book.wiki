## MapReduce 介绍

### 安装Hadoop
- 确保JDK安装
```
[root@server26 sbin]# java -version
java version "1.6.0_38-ea"
Java(TM) SE Runtime Environment (build 1.6.0_38-ea-b04)
Java HotSpot(TM) 64-Bit Server VM (build 20.13-b02, mixed mode)
```
- 确保主机名(hostname 或uname -n)在hosts文件中有配置.

- 下载并解压相应的Hadoop 安装包(这里使用的是hadoop-2.5.2.tar.gz)

- 设置环境变量JAVA_HOME, HADOOP_HOME, 并将bin路径设置到PATH中
```
export JAVA_HOME=/opt/soft/jdk1.6.0_38
export HADOOP_HOME=/opt/software/hadoop-2.5.2
export PATH=$JAVA_HOME/bin:$HADOOP_HOME/bin:$HADOOP_HOME/sbin:
```

- Hadoop配置分为三种方式: StandAlone(Local)模式, 伪集群(Pseudodistributed)模式和集群(Distributed)模式. 配置区别如下:
	![3中模式配置区别](attachment/img/2/three-modes-config-diff.png)

下面说明以伪集群(Pseudo)方式安装Hadoop
- 新建HDFS的namenode和datanode目录
```
mkdir -p /home/hadoop/data/hdfs/namenode
mkdir -p /home/hadoop/data/hdfs/datanode
```

- 在$HADOOP_HOME/etc/hadoop目录下, 拷贝core-site.xml为core-site.xml.ori, 并修改core-site.xml文件内容:
```
<configuration>
        <property>
                <name>fs.defaultFS</name>
                <value>hdfs://localhost/</value>
        </property>
</configuration>
```

- 拷贝hdfs-site.xml为hdfs-site.xml.ori, 并修改hdfs-site.xml文件内容:
```
<configuration>
        <property>
                <name>dfs.replication</name>
                <value>1</value>
        </property>
        <property>
                <name>dfs.namenode.name.dir</name>
                <value>/home/hadoop/data/hdfs/namenode</value>
        </property>

        <property>
                <name>dfs.datanode.data.dir</name>
                <value>/home/hadoop/data/hdfs/datanode</value>
        </property>
</configuration>
``` 

- 拷贝yarn-site.xml为yarn-site.xml.ori, 并修改yarn-site.xml文件内容:
```
<configuration>
        <property>
                <name>yarn.resourcemanager.hostname</name>
                <value>localhost</value>
        </property>

        <property>
                <name>yarn.nodemanager.aux-services</name>
                <value>mapreduce_shuffle</value>
        </property>
</configuration>
```

- 新生成mapred-site.xml文件, 内容:
```
<configuration>
        <property>
                <name>mapreduce.framework.name</name>
                <value>yarn</value>
        </property>
</configuration>
```

- 由于伪集群安装slave会通过ssh连接master节点, 因此需要安装ssh. 简单起见, 我们生成一个无秘钥的秘钥对, 并添加到授信库中.
```
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```

- 格式化namenode:
```
hdfs namenode -format
```

- 分别启动hdfs, yarn和mapred:
```
start-dfs.sh
start-yarn.sh
mr-jobhistory-daemon.sh start historyserver
```

- 启动完成, 可以通过jps命令查看
![jps启动结果查看](attachment/img/2/start-hadoop-jps.png)

上图中, 蓝色为hdfs的进程, 红色为yarn进程, 绿色为mapred进程

- 我们也可以通过浏览器访问 http://localhost:50070/ (namenode), http://localhost:8088/ (ResourceManager), http://localhost:19888/ (mapred) 来确定使用成功

- 停止hdfs, yarn和mapred命令如下:
```
mr-jobhistory-daemon.sh stop historyserver
stop-yarn.sh
stop-dfs.sh
```


### 运行MapReduce应用
- mvn编译打包.

- 上传至服务器, 确保服务器hdfs, yarn, mapred三个应用已经启动

- 将输入文件从本地文件系统拷贝值HDFS文件系统
```
hadoop fs -mkdir -p /input/ncdc
hadoop fs copyFromLocal input/ncdc/sample.txt /input/ncdc
```

- 运行如下命令, 执行MapRed操作
```
export HADOOP_CLASSPATH=hadoop-examples.jar		
hadoop MaxTemperature input/ncdc/sample.txt output
#hadoop jar ch02-mr-intro-4.0.jar MaxTemperature input/ncdc/sample.txt output		#也可以一条命令执行
```

### 处理流程
一个MapRed任务(Job)会被分成两种task: 一个或多个Map Task和一个或有多个(shuffle)Reduce Task(也可能没有reduce task). 数据也会被以块(block)的大小来切割. 默认情况下, 一个block为128M(当然, 可以手动修改). Map Task从HDFS获取数据遵循"数据本地最优化"(Data Local Optimization)原则: 即数据从机架内(Rack)->机框内(Inner Shelf)-> 机框外(Outer Shelf)顺序获取. 

### Map中的Combine
为了尽可能减少Job中的网络传输, Map过程中可对中间结果进行combine操作. 
```
job.setCombinerClass(MaxTemperatureReducer.class);
```
这个数据处理流程类似于:
```
max(0, 20, 10, 25, 15) = max(max(0, 20, 10) /*combine*/, max(25, 15) /*combine*/) = max(20, 25) = 25
```
注意: 并不是所有的map结果都可以combine, 比如对于求平均值:
```
mean(0, 20, 10, 25, 15) = 14
mean(mean(0, 20, 10), mean(25, 15)) = mean(10, 20) = 15
```


