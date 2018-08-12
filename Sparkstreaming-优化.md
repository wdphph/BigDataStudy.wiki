# 基础

# 调优

* 内存参数

spark.driver.extraJavaOptions/spark.executor.extraJavaOptions

-conf spark.executor.extraJavaOptions=“-XX:+UseConcMarkSweepGC -XX:PermSize=64m -XX:MaxPermSize=256m”

* Log4j以及lib路径参数

-conf spark.executor.extraJavaOptions=“-Dlog4j.configuration=log4j.properties -Djava.library.path=/hadoop/lib/native”

* 定制化JDK版本

-conf spark.executorEnv.JAVA_HOME=/usr/lib/jvm/java-8-oracle-cloudera/jre

* 程序退出时优雅关闭（处理完当前batch再退出）

spark.streaming.stopGracefullyOnShutdown，默认是false

示例：spark-submit --class x.y.Main --conf spark.streaming.stopGracefullyOnShutdown=true xxx.jar

* Direct模式下读Kafka限速

spark.streaming.kafka.maxRatePerPartition：每批数据读取每隔partition的数据条数

示例：spark-submit --class x.y.Main --conf spark.streaming.kafka.maxRatePerPartition=1000 xxx.jar

* Receiver模式下读Kafka限速

   * spark.streaming.backpressure.enabled ：是否启用反压（当数据过多spark streaming处理不过来时，自动减少从kafka读取的数据）

   * spark.streaming.backpressure.initialRate：初始数据处理速率（每秒读取的数据）

   * spark.streaming.receiver.maxRate：数据接收速率（每秒读取的数据）

示例：spark-submit --class x.y.Main --conf spark.streaming.backpressure.enabled=true --conf 

* spark.streaming.receiver.maxRate=10000 xxx.jar

* 缓存DStream

   有些情况下默认会cache最近的RDD

       mapWithStates函数

       window函数

   显式缓存DStream

       streamingContext.remember(Minutes(5)) // 只会缓存最近5分钟的数据

       wordcountDStream.cache //缓存数据

       wordcountDStream.persist(StorageLevel.MEMORY_AND_DISK_SER_2) //缓存数据





