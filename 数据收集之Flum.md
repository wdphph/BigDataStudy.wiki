# 核心词汇：
## Agent：
Flume运行的核心，以agent为最小的独立运行单位，一个agent就是一个JVM，包含以下三个组件
![](https://images2017.cnblogs.com/blog/999804/201711/999804-20171108130603872-780242084.png)
## 1. sources：
  是数据收集端，负责将数据捕获后进行特殊的格式化，将数据封装到时间（event）里，然后将事件推入到Channel中。
  Flume提供内置的Source，支持Avro,log4j,syslog，http post（body为Json），也支持自定义sources。
![](https://images2017.cnblogs.com/blog/999804/201711/999804-20171108130818481-670496307.png)
 sources的类型：

![](https://images2017.cnblogs.com/blog/999804/201711/999804-20171108130931325-512757774.png)channels
## 2. Channel：
 是连接sources和sink的组件，可以看成是一个数据的缓冲区（数据队列），可以保存在内存，或持久化到硬盘
![](https://images2017.cnblogs.com/blog/999804/201711/999804-20171108130603872-780242084.png)
  Channel的类型：
![](https://images2017.cnblogs.com/blog/999804/201711/999804-20171108131248653-2068131817.png)
## 3. sink：
  从Channel中取出事件，然后发到别处，如文件、数据库、hadoop存储。
  sink类型：
![](https://images2017.cnblogs.com/blog/999804/201711/999804-20171108131516809-1930573599.png)
```
logAgent.sources = logSource
logAgent.channels = fileChannel
logAgent.sinks = hdfsSink

# For each one of the sources, the type is defined
logAgent.sources.logSource.type = exec
logAgent.sources.logSource.command = tail -F /home/bigdata/datasource/record.list

# The channel can be defined as follows.
logAgent.sources.logSource.channels = fileChannel

# Each sink's type must be defined
logAgent.sinks.hdfsSink.type = hdfs
logAgent.sinks.hdfsSink.hdfs.path = hdfs://bigdata:9000/flume/record/%Y-%m-%d/%H%M
logAgent.sinks.hdfsSink.hdfs.filePrefix= transaction_log
logAgent.sinks.hdfsSink.hdfs.rollInterval= 600
logAgent.sinks.hdfsSink.hdfs.rollCount= 10000
logAgent.sinks.hdfsSink.hdfs.rollSize= 0
logAgent.sinks.hdfsSink.hdfs.round = true
logAgent.sinks.hdfsSink.hdfs.roundValue = 10
logAgent.sinks.hdfsSink.hdfs.roundUnit = minute
logAgent.sinks.hdfsSink.hdfs.fileType = DataStream
logAgent.sinks.hdfsSink.hdfs.useLocalTimeStamp = true
#Specify the channel the sink should use
logAgent.sinks.hdfsSink.channel = fileChannel

# Each channel's type is defined.
logAgent.channels.fileChannel.type = file
logAgent.channels.fileChannel.checkpointDir= /home/bigdata/apache-flume-1.7.0-bin/dataCheckpointDir
logAgent.channels.fileChannel.dataDirs= /home/bigdata/apache-flume-1.7.0-bin/dataDir

# Other config values specific to each type of channel(sink or source)
# can be defined as well
# In this case, it specifies the capacity of the memory channel
```