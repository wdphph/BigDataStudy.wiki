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
## 3.加载普通文件，需要指定scheam
   * textFile方法，返回的是String
```
 Dataset<String> beanLine = sparkSession.read().textFile("/Users/zhangyafei/Documents/bigdata/data/movies.dat");
```
   * text方法，返回的是Row
```
  Dataset<Row> datasetline = sparkSession.read().text("/Users/zhangyafei/Documents/bigdata/data/movies.dat");
```
# 第三步、指定scheam
 json、带表头的csv文件本身有scheam，可以直接使用。
 普通文件需要使用以下方法指定scheam
##1.使用JavaBean
```
 JavaRDD<MoviesBean> movies1 = beanLine.javaRDD().map(x->{
            MoviesBean moviesBean = new MoviesBean();
            String[] v = x.split("::");
            moviesBean.setMoveieId(Integer.valueOf(v[0]));
            moviesBean.setMovieName(v[1]);
            moviesBean.setCategory(v[2]);
            return moviesBean;

        });
```






   