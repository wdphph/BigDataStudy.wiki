Yarn OOM错误，导致nodeManager进程挂掉

内存监控

Yarn-env.xml
``
YARN_OPTS="$YARN_OPTS -verbose:gc-XX:+PrintGCDetails -Xloggc:${YARN_LOG_DIR}/yarn-gc.log"
``
``
export YARN_NODEMANAGER_HEAPSIZE=2048
``

``
<property>
        <name>mapred.child.java.opts</name>
        <value>-Xmx4096m</value>
    </property>


<property>
    <name>mapreduce.map.memory.mb</name>
       <value>3000</value>
        <description>每个Map任务的物理内存限制</description>
</property>

  <property>
      <name>mapreduce.reduce.memory.mb</name>
          <value>2600</value>
              <description>每个Reduce任务的物理内存限制</description>
                </property>
<property>
      <name>mapreduce.map.java.opts</name>
          <value>-Xmx3686m</value>
            </property>

  <property>
      <name>mapreduce.reduce.java.opts</name>
          <value>-Xmx2600m</value>
            </property>
``