# 第一步、创建SparkSession
```
 SparkSession sparkSession = SparkSession.builder()
                .master("Local[*]")
                .appName("streamExam")
                .config("spark.some.config.option", "some-value")
                .getOrCreate();
```
