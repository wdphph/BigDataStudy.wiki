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

