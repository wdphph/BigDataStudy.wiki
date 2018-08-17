常用命令：

 #启动

beeline

#建立连接

``

!connect jdbc:hive2://master:10000/default  zkpk zkpk

``

#设置显示表头

进入hive cli后 set hive.cli.print.header=true;

partition数量超过默认值100

``

set hive.exec.dynamic.partition=true;

set hive.exec.dynamic.partition.mode=nonstrict;

set hive.exec.max.dynamic.partitions.pernode=10000;

set hive.exec.max.dynamic.partitions=10000;

set hive.exec.max.created.files=10000;

``