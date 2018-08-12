# 批处理层：
    
* 日志收集Flume

      Flume(agent)部署在每台业务服务器上--------collector tier------------storage tier（HDFS）

* 数据同步Sqoop  dababus

* 分布式存储 HDFS：基于文件存储   HBase:结构化存储

* 分布式计算：MapReduce Spark

* 产生视图 view

* 数据序列化

     为数据设置schema，数据一致性、合法性、防止数据损坏

     选择序列化框架：thrift、Protocol buffer Avro

* 视图存储数据库

    Hbase（有中心节点）、cassandra（去中心化，自己提供一致性保证）、Impala（快速查询）、redis/memcache(作为缓存)、mysql（单节点请求）

# 实时计算层

* 实时数据收集 

    agent---collector----kafka（数据缓冲，缓解数据处理不一致）-----storm、spark streaming、Flink

* 实时数据分析
  
  storm、sparkStreaming

* 视图存储数据库

  HBase、Cassandra、 Impala、Redis(物联网数据，KV结构存储)/memcached、Mysql

# 服务层

  支持随机读、需要非常短的时间内返回结果、读取batch layer和speed layer结果，并对其归并。

# 扩展-------消息队列模块
 
  解耦、冗余、扩展、灵活性与峰值处理（缓冲）
  
  Kafka

#缓存模块

  集群解决方案：Redis Cluster、Codis
  



