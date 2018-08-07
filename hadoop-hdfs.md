# 数据存储位置：
数据存储在DataNode（具体可查看hdfs-site.xml中dfs.datanode.data.dir 对应的目录）上

第一次使用时，需要进行格式化
hadoop namenode -format

如果不小心，格式化两次HDFS，怎么办？

Step 1：关闭HDFS所有活的服务

Step 2：删除hdfs-site.xml中配置dfs.namenode.name.dir和dfs.datanode.data.dir对应的目录

Step 3：重新格式化并启动HDFS

# 常用文件操作命令
* 将本地文件上传到HDFS上

   bin/hdfs dfs -copyFromLocal /local/data /hdfs/data

   bin/hdfs dfs -put /local/data /hdfs/data

* 删除文件/目录

   bin/hdfs dfs -rmr  /hdfs/data
* 创建目录

  bin/hdfs dfs -mkdir  /hdfs/data
不同目录表示的区别

  bin/hdfs dfs -ls /tmp  (hdfs 上的文件)

  bin/hdfs dfs -ls file:///tmp （本地tmp文件）

  bin/hdfs dfs -ls hdfs://master:8020/tmp（可以访问远程节点？）

# JAVA API 操作HDFS
* 将本地文件拷贝到HDFS上；
``
Configuration config = new Configuration();

FileSystem hdfs = FileSystem.get(config);

Path srcPath = new Path(srcFile);

Path dstPath = new Path(dstFile);

hdfs.copyFromLocalFile(srcPath, dstPath);
``
* 创建HDFS文件；
```
  String path = "hdfs://192.168.137.189:9000/user/zhangyafei/test/mkdirs-test";
  FileSystem fs = null;
    try {
      System.out.println("Creating " + path + " on hdfs...");
      Configuration conf = new Configuration();
      // First create a new directory with mkdirs
      Path myPath = new Path(path);
     // fs = myPath.getFileSystem(conf);
      fs = FileSystem.get(new URI(path),conf,"zkpk");//("zkpk"指定访问用户) permission denied
     //这种方式来操作HDFS显然是不好的，因为任何人都可以伪装成root来对HDFS进行写操作，很有可能出现恶意攻击

      //fs.mkdirs(myPath);创建文件
      fs.delete(myPath, true); //删除文件
      System.out.println("Create " + path + " on hdfs successfully.");
    } catch (Exception e) {
      System.out.println("Exception:" + e);
    } finally {
      if(fs != null)
        fs.close();
    }
```
