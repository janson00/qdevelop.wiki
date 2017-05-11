# 欢迎阅读和使用QDevelop框架
## 综述：
``` 
   宗旨：实现极速开发，让开发只关心业务部分的数据处理
   架构：框架的每一部分均可定制，并且可以沉淀下来供他人使用
   应用：经过十年的磨练，已在若干大中小型项目中得以应用，比如：lemall.com其底层服务支撑
   性能：在服务器相对优良的情况下，20+个接口的批应用，本框架实现过2WTPS的成绩，当然跟程序整体设计有很大关系
   安全：经历过白客联盟的安全渗透测试后的安全沉淀，本框架在应用层面的安全相对可靠
```

## DEMO极速体验
*DEMO下载地址：https://github.com/janson00/qdevelop-demo*
注意事项：
``` 
测试demo前注意事项
    1、使用本DEMO之前，请先自行启动数据库，导入SQL配置：mysql_demo.sql
    2、修改src/main/resource/qdevelop-database.xml
```

启动数据模拟器，灌入数据
```java
new  cn.qdevelop.demo.Start().loadTestData();
```
[Demo访问链接说明](https://github.com/janson00/qdevelop/wiki/Demo%E6%B5%8B%E8%AF%95URL)