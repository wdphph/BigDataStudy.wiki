# # Key设计

* key是binary safe的字符串

  “my key”和“mykey\n” 是允许的

* 自定义Key的格式

   例如 object-type: id :field 

* Key不要太长

   占内存，查询慢

* Key不要太短

   u:1000:pwd不如user:1000:password  可读性好
