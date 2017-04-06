# QDevelop使用说明
## 基本环境说明
### 一、基于maven的项目环境配置
```
<!--maven私服配置-->
<repositories>
	<repository>
		<id>central</id>
		<!--阿里云maven私服，加速下载通用包-->
		<url>http://maven.aliyun.com/nexus/content/groups/public</url>
	</repository>
	<repository>
		<id>e-platform</id>
		<!--qdevelop私服，可以配置公司私服-->
		<url>http://mvn.e-platform.cn/nexus/content/repositories/e-platform/</url>
	</repository>
</repositories>

<!--maven依赖jar配置-->
<dependencies>
	<dependency>
		<groupId>cn.qdevelop</groupId>
		<artifactId>qdevelop-core</artifactId>
		<version>1.0.0</version>
	</dependency>
</dependencies>
```
### 二、配置文件说明
#### 1、SQL模版文件规则
* 1）sql模版文件必须以.sql.xml结尾
* 2）sql模版可以存在于项目内任何地方（包括依赖jar包内）
* 3）sql模版xml的root节点必须为“SQLConfig”，子节点必须为“property”
* 4）每次项目执行后，在项目根路径下会生成一个名为“qdevelop_sql_debug.xml”的文件，此文件包含所有sql配置

__Demo配置__
```xml
<?xml version="1.0" encoding="utf-8"?>
<SQLConfig>
	<property index="ep_position" connect="ep_biz">
		<sql>select * from test where $[_autoSearch]</sql>
	</property>
	
	<property index="orderSignInsert" explain="订单签收成功，修改订单状态"
		connect="order">
		<sql repeat="doid@orderid@signName@arrivalDate">
			update orders set order_status_id = 20 where order_id
			= $[orderid]
		</sql>
		<sql repeat="doid@orderid@signName@arrivalDate">
			insert into order_transaction_logs(order_id,transaction_operator,operate_type,log_type,transaction_description,operate_date)
			values('$[orderid]','$[signName]',20,0,'用户签收，订单完成',NOW())
		</sql>
	</property>
</SQLConfig>
```
#### 2、配置文件properties说明
* 1）默认加载项目内所有叫“qdevelop-prop.properties”的配置文件（包括jar包内的）
* 2）默认加载项目内文件夹名叫“/props/”下所有的*.properties的文件

__JAVA程序内直接调用方法__
```java
	String val = QProperties.genInstance().getProperty(key);
```

> __基于配置文件的动态模版使用__
_properties配置放置在系统可加载的任意配置文件内_
```
#此配置主要应用于模版消息,有两种支撑方式
test_prop=我喜欢用[1]程序来写[2]应用
test_conf=我喜欢用{program}程序来写{application}应用
```
>_JAVA程序调用_
```java
#demo1 基于变量位置的替换值方式
String val = QProperties.genInstance().getProperty("test_prop","java","程序接口");
#
#demo2 基于参数值的替换方式
Map args=new HashMap<String,String>();
args.put("application","程序接口");
args.put("program","java");
String val = QProperties.genInstance().getProperty("test_conf",args);
#
#此时val值即为：我喜欢用java程序来写程序接口应用
```
__基于配置文件的JSON配置使用__
_properties配置放置在系统可加载的任意配置文件内_
```
#此配置方式主要应用于含义翻译，更多是配合formatter插件“prop-formatter”使用
#此处以json的结构来配置对应的值
test_status={1:"正确",2:"错误",3:"暂定",4:"移除"}
```
_JAVA程序调用_
```java
#java程序内调用
String val = QProperties.genInstance().getJsonValue("test_status","3");
#此时val值即为：暂定
```

#### 3、log4j日志配置说明
* 1）系统会加载项目内所有叫“qdevelop-log.properties”的日志配置文件（包含jar包内的配置文件）

_qdevelop中的log4j配置很好的支持动态配置，例：_
```
log4j.logger.cn.qdevelop.core.db.execute=info,sqlExcute
log4j.appender.sqlExcute=org.apache.log4j.DailyRollingFileAppender
log4j.appender.sqlExcute.layout=org.apache.log4j.PatternLayout
log4j.appender.sqlExcute.layout.ConversionPattern=%-5p %d{yyyy-MM-dd HH:mm:ss} %c{1} | %m%n
log4j.appender.sqlExcute.DatePattern='.'yyyy-MM-dd
log4j.appender.sqlExcute.file=/data/logs/{SYSNAME}/sql.log
log4j.appender.sqlExcute.append=true
```
以上为系统的sql日志输出配置，此配置仅有一个，其中配置部分有一个特殊变量“{SYSNAME}”，此变量只有在“qdevelop-log.properties”配置中加载后，才能正确变更为当前运行项目的项目名

#### 4、数据库配置说明
* 项目内取数据库配置名为“qdevelop-database.xml”（包括jar包内的配置）
* 此工程目前基于DBCP数据库连接池来实现底层数据库库连接

_示例_
```xml
<database-config>
	<connect index="ep_biz_read">
		<driver-class>com.mysql.jdbc.Driver</driver-class>
		<driver-url>jdbc:mysql://127.0.0.1:3306/ep_biz?useUnicode=true&amp;characterEncoding=utf8&amp;autoReconnect=true&amp;zeroDateTimeBehavior=convertToNull
		</driver-url>
		<user-name>test</user-name>
		<password>test123</password>
		<min-idle>1</min-idle>
		<init-idle>1</init-idle>
		<max-idle>10</max-idle>
		<max-wait>1000</max-wait>
		<test-query>select 1</test-query>
		<test-borrow>false</test-borrow>
		<test-return>false</test-return>
		<test-while-idle>true</test-while-idle>
	</connect>
</database-config>
```
#### 5、插件配置说明
* sql模版会加载项目内所有名为“qdevelop-formatter.xml”的插件配置文件（包括jar包内的配置）

系统默认插件配置示例（具体用法详见【QDevelop应用插件说明】）：
```xml
<?xml version="1.0" encoding="UTF-8"?>
<data-formatter>
  <!--请求参数过滤于格式话处理-->
 	<param-formatter name="param-formatter" class="cn.qdevelop.core.formatter.impl.ParamFormatter"></param-formatter>	
 	
 	<!--【AOP机制】基于查询结果的结果集处理-->
	<result-formatter name="key-value-formatter" class="cn.qdevelop.core.formatter.impl.KeyValueFormatter">
		<result-key>当前结果集字段名</result-key>
		<format-index>formatter的sql配置</format-index>
		<format-key>formatter结果集中的对应的字段名</format-key>
 		<format-columns>formatter结果集中的对应的字段名</format-columns>
	</result-formatter>	
	<result-formatter name="prop-formatter" class="cn.qdevelop.core.formatter.impl.PropTranFormatter">
		<result-key>当前结果集字段名</result-key>
		<prop-key>配置文件中的名称</prop-key>
	</result-formatter>	
	<result-formatter name="date-formatter" class="cn.qdevelop.core.formatter.impl.DateStyleFormatter">
		<result-key>当前结果集字段名</result-key>
		<date-style>配置文件中的名称</date-style>
	</result-formatter>
	
	<!--【AOP机制】基于数据库更新的执行过程控制-->
	<update-hook name="exec-debug" class="cn.qdevelop.core.formatter.impl.SQLDebugHook"/>
</data-formatter>
```


## 基于SQL模版请求参数说明
### 一、特殊请求参数
```
	index ： 【通用】作为sql配置的唯一请求索引
	page  ： 【查询可用】sql请求当前分页
	limit ： 【查询可用】sql请求分页每页显示数量（默认每页10条，page存在时生效）
	order ： 【查询可用】可以动态拼出排序条件
```

### 二、查询请求
#### 1、查询SQL三种模版配置方式
> _1)全部指明参数_
```xml
<properties index="testSelect" connect="test">
   <sql>select * from A where name='$[name]' and aid=$[aid]</sql>
</properties>
```
> _2)只有动态参数__
```xml
<properties index="testSelect" connect="test">
   <sql>select * from A where $[_autoSearch]</sql>
</properties>
```
> _3)明参和动态参数混合使用_
```xml
<properties index="testSelect" connect="test">
   <sql>select * from A where name='$[name]' and $[_autoSearch]</sql>
</properties>
```

> 查询配置中如果需要采用动态参数，sql配置中唯一标识为: $[_autoSearch]

__以上三种配置的测试请求JAVA代码：__

```java
Map query = new HashMap();
query.put("index", "testSelect");
query.put("name", "test");
query.put("aid", "1");
query.put("page", "2");//请求第二页
query.put("limit", "5");//每页五条记录
query.put("order", "name desc,aid asc");//以name倒序，aid正序请求
IDBResult rb = DatabaseFactory.getInstance().queryDatabase(query);
```
__执行时sql语句为（实际执行时是预编译方式）：__
```sql
select * from A where name='test' and aid=1 order by name desc,aid asc limit 5,10;
```
#### 2、查询SQL基于动态参数模版请求说明
__sql模版示例__
```xml
<properties index="testSelect" connect="test">
   <sql>select * from A where name='$[name]' and $[_autoSearch]</sql>
</properties>
```
__查询SQL动态参数说明__
```
1、SQL Config中有$[_autoSearch]特殊参数时，可以使用参数的高级格式化sql功能
2、整个参数请求key或者value均可使用 '|'（或者关系查询）或者'&'（并且关系查询）来表达多类型匹配
3、key或者value中'|'和'&'的使用只可使用其一，不能够同一个值中不能够同时采用'|'和'&'
4、value值使用'!'表达‘非’的关系（除了大小比较不能使用该表达式）
5、整个参数请求中 除了符号 (‘|’,‘&’,‘%’,‘!’,‘>’,‘<’)这个六个符号有翻译意义，其他的均无效
```
__动态参数举例说明__
```
1、基本查询
请求参数：    param.put("name","test");
格式sql：    name='test'
  
请求参数：    param.put("name","!test");
格式sql：    name<>'test'
  
2、实现like查询
请求参数：    param.put("name","%test%");
格式sql：    name like '%test%'
  
请求参数：    param.put("name","te%st");
格式sql：    name like 'te%st'
  
请求参数：    param.put("name","!%test");
格式sql：    name not like '%test'
  
请求参数：    param.put("name","!%test&%end");
格式sql：    name not like '%test' and name like '%end'
  
3、实现大小比较查询
请求参数：    param.put("aid",">10");
格式sql：    aid>10
  
请求参数：    param.put("aid","<10");
格式sql：    aid<10
  
请求参数：    param.put("aid",">10&<20");
格式sql：    aid>10 and aid<20
  
请求参数：    param.put("aid","<10|>20");
格式sql：    (aid<10 or aid>20)
  
4、实现in查询
请求参数：    param.put("aid","10|14|20");
格式sql：    aid in (10,14,20)
  
请求参数：    param.put("aid","!10|14|20");
格式sql：    aid not in (10,14,20)
  
5、实现时间比较查询
请求参数：    param.put("ctime","'2012-01-01'");
格式sql：    ctime='2012-01-01'
  
请求参数：    param.put("ctime",">='2012-01-01'&<='2012-02-01'");
格式sql：    ctime>='2012-01-01' and ctime<='2012-02-01'
  
6、混合条件查询
请求参数：    param.put("aid|name","10");
格式sql：    aid='10' or name='10'
  
请求参数：    param.put("aid&name","10|20");
格式sql：    (aid='10' or aid='20') and (name='10' or name='20')
  
请求参数：    param.put("aid|name","10|20");
格式sql：    ((aid='10' or aid='20') or (name='10' or name='20'))
```
__动态参数DEMO__
```java
Map query = new HashMap();
query.put("index", "testSelect");
query.put("name", "test");
query.put("aid", "<10|>20");
query.put("ctime", ">'2012-01-01'&<'2012-02-01'");
query.put("order", "aid desc");
IDBResult rb = DatabaseFactory.getInstance().queryDatabase(query);  
```
实际生成执行sql
```sql
select * from A where name='test' and (aid<10 or aid>20) and ctime>'2012-01-01' and ctime<'2012-02-01' order by aid desc;
```

### 三、数据库更新请求参数说明
#### 1、更新请求基本使用
```xml
<!--测试SQL配置-->
<properties index="updateBatchTest" explain="同时更新A,B表的名称" connect="test">
 	<sql>update A set name='$[name]',ctime = now() where aid = $[aid]</sql>
 	<sql>update B set title='$[title]',aid=$[aid],ctime = now() where bid = $[bid]</sql>
</properties>
```
```java
／**JAVA代码执行**／
Map query = new HashMap();
query.put("index","updateBatchTest");
query.put("aid","1");
query.put("name","testAName");
query.put("bid","2");
query.put("title","testBTitle");
DatabaseFactory.getInstance().updateDatabase(query);
```
```sql
--实际预编译方式执行的sql
update A set name='testAName',ctime = now() where aid = 1;
update B set title='testBTitle',aid=1,ctime = now() where bid = 2;
```

#### 2、插入后记录自增ID的多sql执行
> 典型应用为插入主表A一条数据，同时根据主表自增ID关联记录操作日志

```xml
<!--测试SQL配置-->
<properties index="insertBatchTest" explain="同时更新A,B表的名称" connect="test">
 	<!--假设主表A中的自增主键名为aid，当前值为9-->
 	<sql>insert into A(name,ctime) value ('$[name]',now())</sql>
 	<!--此sql配置中配置特殊变量 {表名}.LAST_INSERT_ID 即可获取当前批次操作中{表名}的当前自增ID的值-->
 	<!--此特殊参数有上下文顺序，因此必须配置在{表名}执行insert之后，如当前配置需要先配置A表的insert执行-->
 	<sql>insert into B(aid,title,ctime) value({A.LAST_INSERT_ID},'$[title]',now())</sql>
</properties>
```
```java
／**JAVA代码执行**／
Map query = new HashMap();
query.put("index","insertBatchTest");
query.put("name","testAName");
query.put("title","testBTitle");
DatabaseFactory.getInstance().updateDatabase(query);
```
```sql
--实际预编译方式执行的sql
insert into A(name,ctime) value ('testAName',now());
insert into B(aid,title,ctime) value(10,'testBTitle',now());
```

#### 4、同一SQL模版的批量操作

_指定单列值进行批量操作_
```xml
<!--
	测试SQL配置,如要对多条sql配置中的某一sql配置需要根据参数生成多条sql时，
	当前sql配置指定repeat参数，当前sql会根据repeat指定的参数生成对应的多条sql出来
	repeat指定参数的值之间使用特殊符号“^”做连接
	传入的参数，整个批次操作中数据共享
-->
<properties index="updateBatchTest" explain="同时更新A,B表的名称" connect="test">
 <sql>update A set name='$[name]',ctime = now() where aid = $[aid]</sql>
 <!--指定单列值进行批量操作，此处为bid-->
 <sql repeat="bid">update B set title='$[title]',aid=$[aid],ctime = now() where bid = $[bid]</sql>
</properties>

```
```java
／**JAVA代码执行**／
Map query = new HashMap();
query.put("index","updateBatchTest");
query.put("aid","1");
query.put("name","testAName");
query.put("bid","2^3^4");//当前配置指定的repeat值，多值之间用“^”连接
query.put("title","testBTitle");
DatabaseFactory.getInstance().updateDatabase(query);
```
```sql
--实际预编译方式执行的sql
update A set name='testAName',ctime = now() where aid = 1;
update B set title='testBTitle',aid=1,ctime = now() where bid = 2;
update B set title='testBTitle',aid=1,ctime = now() where bid = 3;
update B set title='testBTitle',aid=1,ctime = now() where bid = 4;
```
_【较为常用】指定多列值进行批量操作_
```xml
<!--
	测试SQL配置,如要对多条sql配置中的某一sql配置需要根据参数生成多条sql时，
	当前sql配置指定repeat参数，当前sql会根据repeat指定的参数生成对应的多条sql出来
	repeat指定参数的值之间使用特殊符号“^”做连接
-->
<properties index="updateBatchTest" explain="同时更新A,B表的名称" connect="test">
 <sql>update A set name='$[name]',ctime = now() where aid = $[aid]</sql>
 <!-- 指定多列值进行批量操作，此处为bid和title；repeat参数规则：
 		1、repeat中变量只能由sql模版中的变量组成
 		2、拼接多列变量时，需只能一个非26个字母或数字的符号进行拼接，建议以下符号中随意一个进行拼接:#,@,-,_;
 		3、多列变量连接符慎用上间号“^” 
 		4、请求参数中必须是repeat中指定的key来传参
 -->
 <sql repeat="bid@title">update B set title='$[title]',aid=$[aid],ctime = now() where bid = $[bid]</sql>
</properties>
```

```java
／**JAVA代码执行**／
Map query = new HashMap();
query.put("index","updateBatchTest");
query.put("aid","1");
query.put("name","testAName");
/*
* 1、参数key需使用配置中的repeat指定的值
* 2、多记录之间默认使用上间号“^”进行分割
* 3、多列变量之间使用repeat指定的链接符进行分割取值，当前多列之间分割符为“@”
*/
query.put("bid@title","2@test1^3@test2^4@test3");
DatabaseFactory.getInstance().updateDatabase(query);
```
```sql
--实际预编译方式执行的sql
update A set name='testAName',ctime = now() where aid = 1;
update B set title='test1',aid=1,ctime = now() where bid = 2;
update B set title='test2',aid=1,ctime = now() where bid = 3;
update B set title='test3',aid=1,ctime = now() where bid = 4;
```
#### 5、高级定制sql模版配置
```xml
<properties index="updateBatchTest" explain="同时更新A,B表的名称" connect="test">
 <sql>update A set name='$[name]',ctime = now() where aid = $[aid]</sql>
 <sql repeat="bid@title@aid">update B set title='$[title]',aid=$[aid],ctime = now() where bid = $[bid]</sql>
</properties>
```
*如上配置系统内生成的可分析SQL配置为*
```xml
<properties index="updateBatchTest" explain="同时更新A,B表的名称" connect="test" is-master="true" is-select="false">
 <sql params="name|aid" is-select="false" tables="A" fetch-zero-err="true">update A set name='$[name]',ctime = now() where aid = $[aid]</sql>
 <!--以下是相对最全的sql执行时需要的参数，所有参数可自己写明-->
 <sql repeat="bid@title@aid" #有基于多记录解析时此处必须手写
      repeat-split="@" #多列之间数据解析时的连接符，根据repeat的值解析出来
      repeat-concat="^" #多行直接数据解析时的连接符，默认上间号
      params="title|aid|bid" #根据sql模版自动解析出来的变量名
      is-select="false" #非查询sql
      tables="B" #当前sql主要针对B表操作
      fetch-zero-err="true" #默认采用影响数据记录数为0时，整批操作回滚；设置为false时，不关心具体影响记录数，主要用于控制两个人修改同一条数据时，防止出现重复操作
  >
  update B set title='$[title]',aid=$[aid],ctime = now() where bid = $[bid]</sql>
</properties>
```
## QDvelop应用插件说明
> 综述：为方便使用过程中实现各类型的自定义操作，本系统基于AOP的思路，支持各类自定义的插件开发，同时系统提供了部分常用插件


#### 1、系统常用插件（已在底层包内存在，可直接使用）
```xml
<?xml version="1.0" encoding="UTF-8"?>
<data-formatter>

 	<param-formatter name="param-formatter" class="cn.qdevelop.core.formatter.impl.ParamFormatter">		
	</param-formatter>
	
	<!--【AOP机制】基于查询结果的结果集处理-->
	
	<!--利用已配置sql模版，进行结果集关联操作，类似leftjoin功能，可轻易实现夸库查询-->
	<result-formatter name="key-value-formatter" class="cn.qdevelop.core.formatter.impl.KeyValueFormatter">
		<result-key>当前结果集字段名</result-key>
		<format-index>formatter的sql配置</format-index>
		<format-key>formatter结果集中的对应的字段名</format-key>
 		<format-columns>formatter结果集中的对应的字段名</format-columns>
	</result-formatter>
	
	<!--利用properties配置，数据进行字典对应翻译关系-->
	<result-formatter name="prop-formatter" class="cn.qdevelop.core.formatter.impl.PropTranFormatter">
		<result-key>当前结果集字段名</result-key>
		<prop-key>配置文件中的名称</prop-key>
	</result-formatter>
	
	<!--日期类型的数据进行格式化，详见java中SimpleDateFormat的日期格式化配置方式 -->
	<result-formatter name="date-formatter" class="cn.qdevelop.core.formatter.impl.DateStyleFormatter">
		<result-key>当前结果集字段名</result-key>
		<date-style>配置文件中的名称</date-style>
	</result-formatter>
	
	<!--【AOP机制】基于数据库更新的执行过程控制-->
	
	<!-- 执行批次更新时，进行debug跟踪 -->
	<update-hook name="exec-debug" class="cn.qdevelop.core.formatter.impl.SQLDebugHook"/>
	
</data-formatter>
```
#### 2、使用实例准备
1）测试数据库（比如目前有两个数据库 user_center & order_center）
```sql
--	user_center库中建测试表
create table `users` (
  `uid` int(11) not null auto_increment,
  `user_name` varchar(100) not null,
  `ctime` datetime default current_timestamp,
  `status` tinyint(2) default '1',
  primary key (`iv_id`),
) engine=innodb auto_increment=1 default charset=utf8

--	order_center中建测试表
create table `orders` (
  `oid` int(11) not null auto_increment,
  `uid` int(11) not null,
  `products` varchar(100) not null,
  `ctime` datetime default current_timestamp,
  `status` tinyint(2) default '1',
  primary key (`iv_id`),
) engine=innodb auto_increment=1 default charset=utf8
```

2）在项目内文件“qdevelop-database.xml”中增加数据库连接


