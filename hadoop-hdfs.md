数据存储位置：
数据存储在DataNode（具体可查看hdfs-site.xml中dfs.datanode.data.dir 对应的目录）上

第一次使用时，需要进行格式化
hadoop namenode -format

如果不小心，格式化两次HDFS，怎么办？
Step 1：关闭HDFS所有活的服务
Step 2：删除hdfs-site.xml中配置dfs.namenode.name.dir和dfs.datanode.data.dir对应的目录
Step 3：重新格式化并启动HDFS

常用文件操作命令
* 将本地文件上传到HDFS上
   bin/hdfs dfs -copyFromLocal /local/data /hdfs/data
   bin/hdfs dfs -put /local/data /hdfs/data
* 删除文件/目录
   bin/hdfs dfs -rmr  /hdfs/data
* 创建目录
  bin/hdfs dfs -mkdir  /hdfs/data

