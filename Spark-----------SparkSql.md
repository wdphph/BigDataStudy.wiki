# 第一步、创建SparkSession
```
 SparkSession sparkSession = SparkSession.builder()
                .master("Local[*]")
                .appName("streamExam")
                .config("spark.some.config.option", "some-value")
                .getOrCreate();
```
# 第二步、加载数据文件
## 1. 加载CSV文件
```
 Dataset<Row> ds  = sparkSession.read().option("header","true").csv("/Users/zhangyafei/Documents/bigdata/data/movie_metadata.csv");
```
## 2.加载Json文件
```
 Dataset<Row> df = spark.read().json("data/ml-1m/users.json");
```
## 3.加载普通文件
   textFile方法
```
 Dataset<String> beanLine = sparkSession.read().textFile("/Users/zhangyafei/Documents/bigdata/data/movies.dat");
```
   