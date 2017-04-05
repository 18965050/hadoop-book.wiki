## YARN(Yet Another Resource Negotiator)
YARN用于Hadoop2.x中的资源管理

![YARN在Hadoop中的位置](attachment/img/4/yarn-position.png)

YARN包括两种类型的后台进程:　
－ ResourceManager: 每个集群一个. 用于集群资源的管理
- NodeManager: 集群中每个节点一个. 用于启动和监控容器(Unix进程或Linux cgroup)

![YARN工作流程](attachment/img/4/yarn-work-flow.png)

YARN应用的生命周期可分为:
- 短期的: 一个用户任务(Job)一个应用, 比如MapReduce
- 中期的: 一个工作流程或用户会话任务一个应用, 比如Spark
- 长期的: 不同用户可相互共享应用. 比如Slide或Impala

### YARN Vs MapReduce-1
MapReduce-1中, 对于任务的管理有两种类型的后台进程:
- JobTracker: (1) 协调任务在(Task)TaskTracker上的运行,(2)给任务分配资源, (3)监控任务的运行情况, (4)存储已完成任务的历史记录. 这些工作在YARN中被分割为ResourceManager, ApplicationMaster,Timeline Server等
- TaskTracker: 类似于YARN中的NodeManager

![YARN vs MapReducer-1](attachment/img/4/yarn-vs-mapreduce-1.png)


YARN这样分割的优势在于:
- 扩展性: 原先MapReduce-1中的JobTracker干的事太多了. 经测试, 其扩展瓶颈在管理4000个节点. 现采用YARN的ResourceManager/ApplicationMaster架构, 可支撑到10,000个节点
- 可用性: 原先对JobTracker做HA比较复杂. 现拆分为ResourceManager/ApplictionMaster 做HA相对简单
- 使用性: MapReduce-1中, 资源被分为若干个Slot, 供Map Task或Reduce Task使用. 在YARN中, 资源由资源池统一管理,不在被切分成Slot. 且切分的粒度更细. 
- 多租户性: 在YARN中, 管理的任务并不仅限于MapReduce任务

**注: 关于YARN和MapReduce-1更详细的对比可参考: http://www.ibm.com/developerworks/cn/opensource/os-cn-hadoop-yarn/**

### YARN调度
YARN提供了三种调度策略, 分别为:

#### FIFO
一个调度队列. 串行任务调度

![YARN FIFO Scheduler](attachment/img/4/yarn-fifo-scheduler.png)

#### Capacity
将调度队列分成多个, 这个可以并发调度

![YARN Capacity Scheduler](attachment/img/4/yarn-capacity-scheduler.png)

```
<?xml version="1.0"?>
<configuration>
  <property>
    <name>yarn.scheduler.capacity.root.queues</name>
    <value>prod,dev</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.queues</name>
    <value>eng,science</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.prod.capacity</name>
    <value>40</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.capacity</name>
    <value>60</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.maximum-capacity</name>
    <value>75</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.eng.capacity</name>
    <value>50</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.science.capacity</name>
    <value>50</value>
  </property>
</configuration>
```

#### Fair
在分配全部资源给第一个启动的任务, 当第二个任务启动后, 从第一个任务资源中再分配部分资源给第二个任务. 当第三个任务启动时, 再从第二个任务资源中分配部分资源给第三个.

![YARN Fair Scheduler](attachment/img/4/yarn-fair-scheduler.png)

```
<?xml version="1.0"?>
<allocations>
  <defaultQueueSchedulingPolicy>fair</defaultQueueSchedulingPolicy>

  <queue name="prod">
    <weight>40</weight>
    <schedulingPolicy>fifo</schedulingPolicy>
  </queue>

  <queue name="dev">
    <weight>60</weight>
    <queue name="eng" />
    <queue name="science" />
  </queue>

  <queuePlacementPolicy>
    <rule name="specified" create="false" />
    <rule name="primaryGroup" create="false" />
    <rule name="default" queue="dev.eng" />
  </queuePlacementPolicy>
</allocations>
```
