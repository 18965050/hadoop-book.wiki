## MapReduce 开发

### Configuration API
Hadoop内部提供了 *org.apache.hadoop.conf.Configuration* 类, 用于配置资源的读取. 

hadoop配置文件中, 以 \*-default.xml结尾的是模板配置文件, 以\*-site.xml结尾的是实际配置文件. 实际配置选项可以覆盖模板配置选项

当某个配置项不能被覆盖时, 可将&lt;final&gt;标签设置为true

### GenericOptionsParser,Tool, ToolRunner
![GenericOptionsParser和ToolRunner的选项](attachment/img/6/genericoptionsparser-toolrunner-options.png)


### MRUnit
MRUnit是Hadoop内的一个工具包.用于和JUnit结合进行MapReduce功能的测试. 


## MapReduce流程
![MapReduce流程](attachment/img/6/mapreduce-work-flow.png)