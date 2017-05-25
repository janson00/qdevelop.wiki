## 一、综述
```
所有的项目插件使用定义均在：*.jar!qdevelop-formatter.xml中进行定义
1、定义为：*-parameter 插件名的，均为对访问参数进行控制的插件
    使用方法： <param-formatter><*-parameter param-key="*" /></param-formatter>
2、定义为：*-formatter 插件名的，均为对请求结果后进行数据再处理的
    使用方法： <result-formatter><*-formatter result-key="*" /></result-formatter>
3、定义为：*-hook      插件名的，均为对数据库更新时，进行控制和处理的，
    使用方法： <update-hook><*-hook /></update-hook>
4、重复类型的插件，可多次叠加使用
```

## 二、系统默认自带插件
### 1、[date-formatter] 基于日期类型格式化显示
> *qdevelop-formatter.xml中定义：*

```xml
<!--日期类型的数据进行格式化，详见java中SimpleDateFormat的日期格式化配置方式 -->
<result-formatter name="date-formatter" class="cn.qdevelop.core.formatter.impl.DateStyleFormatter">
	<result-key>当前结果集字段名</result-key>
	<date-style>配置文件中的名称</date-style>
</result-formatter>
```
> *使用方法：*

```xml
<property index="xxx" connect="xxx" explain="xxx">
  <formatter>
    <!-- result-key可以定义多日期值，以半角逗号“,”隔开；data-style是以java标准日志格式化定义，需要分不同格式时也以半角逗号隔开 -->
    <date-formatter result-key="ctime,utime" date-style="yyyy-MM-dd HH:mm" />   
  </formatter>
  <sql>select ...</sql>
</property>
```
> *输出结果：*

```
结果集中含有ctime和utime的日期类型的结果，将格式化成“yyyy-MM-dd HH:mm”
```

### 2、[prop-formatter] 基于配置的状态值翻译
> *qdevelop-formatter.xml中定义：*

```xml
<!--利用properties配置，数据进行字典对应翻译关系-->
<result-formatter name="prop-formatter" class="cn.qdevelop.core.formatter.impl.PropTranFormatter">
	<result-key>当前结果集字段名</result-key>
	<prop-key>配置文件中的名称</prop-key>
</result-formatter>
```
> *使用方法：*

1、src/main/resources/props中的任意一配置文件*.properties中增加一配置
```
status_dict={0:"新建",1:"正常",2:"待审核",3:"删除"}
src_dict={0:"官方主站",1:"官方移动",2:"三方天猫",3:"三方京东"}
```
2、sqlConfig中的使用

```xml
<property index="xxx" connect="xxx" explain="xxx">
  <formatter>
    <!-- result-key可以定义多状态值，以半角逗号“,”隔开；prop-key同步指定多配置的key，以半角逗号隔开 -->
    <prop-formatter result-key="status,src" prop-key="status_dict,src_dict" />   
  </formatter>
  <sql>select ...</sql>
</property>
```
> *输出结果：*

```
结果集中根据定义的result-key，新加两列状态翻译值：__status和__src
```

### 3、[left-join-formatter] 夸库／同库 类leftjoin关联查询
> *qdevelop-formatter.xml中定义：*

```xml
<!--利用已配置sql模版，进行结果集关联操作，类似leftjoin功能，可轻易实现夸库查询-->
<result-formatter name="left-join-formatter" class="cn.qdevelop.core.formatter.impl.LeftJoinFormatter">
	<result-key>当前结果集字段名</result-key>
	<left-join>sqlConfig中定义的其他结果集index</left-join>
	<on-key>结果集中的对应关联的字段名</on-key>
 	<columns>获取结果集中的对应的字段名,结果集自定义别名采用sql语句as的写法</columns>
</result-formatter>
```
> *使用方法：*

```xml
<property index="test_formatter_index" connect="xxx1" explain="xxx">
  <sql>select id,name,age from user</sql>
</property>

<property index="xxx" connect="xxx2" explain="xxx">
  <formatter>
    <left-join-formatter result-key="uid" left-join="test_formatter_index" 
           on-key="id" columns="name as user_name,age" />   
  </formatter>
  <sql>select uid,...</sql>
</property>
```
> *输出结果：*

```
结果集中新加两列leftjoin结果集之后的值，user_name和age
```
### 4、[encrypt-num-parameter] 对敏感数据进行加密存储
> *qdevelop-formatter.xml中定义：*

```xml
<!-- 对数值参数加密存储，例手机号，身份证，银行卡号等敏感信息 -->
<param-formatter name="encrypt-num-parameter" class="cn.qdevelop.core.formatter.impl.EncryptNumberFormatter">	
	<param-key>需要加密的参数key</param-key>	
</param-formatter>
```
> *使用方法：*

```xml
<property index="xxx" connect="xxx2" explain="xxx">
  <param-formatter>
    <encrypt-num-parameter param-key="mobile" />   
  </param-formatter>
  <sql>insert A(mobile,...) value ($[mobile],...)</sql>
</property>
```
> *输出结果：*

```
请求参数中含有手机号key为mobile时，对手机号进行加密后，再放回请求参数中
```
### 5、[decrypt-num-formatter] 对加密存储后敏感数据解密显示
*qdevelop-formatter.xml中定义：*
```xml
<!-- 对数值加密数值进行解密，例手机号，身份证，银行卡号等敏感信息 -->
<result-formatter name="decrypt-num-formatter" class="cn.qdevelop.core.formatter.impl.DecryptNumberFormatter">
	<result-key>需要解密的结果集字段名</result-key>
</result-formatter>
```
> *使用方法：*

```xml
<property index="xxx" connect="xxx2" explain="xxx">
  <formatter>
    <decrypt-num-formatter result-key="mobile" />   
  </formatter>
  <sql>select mobile,...</sql>
</property>
```
> *输出结果：*

```
查询之后的手机号即为解密之后的结果
```
## 三、QDevelop独立插件包
### 1、[qdevelop-sensitive-word-filter] 关键词过滤
> *项目插件pom.xml引用*

```xml
<dependency>
  <groupId>cn.qdevelop</groupId>
  <artifactId>qdevelop-sensitive-word-filter</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency>
```

> *插件使用配置*

```
插件包内默认带一个敏感辞典；
需要自定义敏感词时，需要自己项目内新建配置文件： plugin-config/qdevelop-sensitive-words.properties
每行为一个关键词
```


> *JAVA直接调用*

```java
  String returnIncludeSensitiveWords = KeyWordFinder.getInstance().findKeyWord("目标文字");
```

> *qdevelop-formatter.xml 插件定义*

```xml
<!--对文本中还有敏感词时，将参数中某一字段设定成预期值-->
  <param-formatter name="sensitive-wd-parameter" class="cn.qdevelop.plugin.sensitiveword.formatter.SensitiveWordFilter">
    <param-key>内容参数名</param-key>
    <status-key>状态参数名</status-key>
    <status-expect>状态预期值，确认触发敏感词之后的状态值</status-expect>
  </param-formatter>
  
  <!--将读出来的数据含有敏感词时，替换成**-->
  <result-formatter name="sensitive-wd-formatter" class="cn.qdevelop.plugin.sensitiveword.formatter.SensitiveFilterFormatter">
    <result-key>当前结果集字段名</result-key>
  </result-formatter>
```

> *使用方法：*

```xml
<property index="insertXXX" connect="xxx1" explain="xxx">
  <param-formatter>
    <!-- 参数content中含有敏感词的话，将参数status设置为0 -->
    <sensitive-wd-parameter param-key="content" status-key="status" status-expect="0" />   
  </param-formatter>
  <sql>insert A(content,status, ...) value ('$[content]',$[status], ...)</sql>
</property>

<property index="selectXXX" connect="xxx2" explain="xxx">
  <formatter>
    <!-- 结果集列名为content中，如果含有敏感词的话，全部替换为**显示出来 -->
    <sensitive-wd-formatter result-key="content" />   
  </formatter>
  <sql>select content,status,...</sql>
</property>
```
> *输出结果：*

```
1）执行insertXXX时，当content中含有敏感词时，无论参数status给予何值，最后执行时，status=0
2）执行selectXXX时，当content内容中含有敏感词时，全部会被替换成**

```

### 2、[qdevelop-id-client] 获取非重复乱序ID
> *项目插件pom.xml引用*

```xml
<dependency>
  <groupId>cn.qdevelop</groupId>
  <artifactId>qdevelop-id-client</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency>
```

> *插件使用配置*

```
#需要在本地项目新建服务端配置：plugin-config/qdevelop-id-client.properties
#其中配置项：

#ID生成器server端服务地址
server_ip=127.0.0.1 
#ID生存器server端的端口
server_port=65500
```


> *JAVA直接调用*

```java
  String id = IDGenerate.getInstance().getIDStr("app-id-name",6,2);
```

> *qdevelop-formatter.xml 插件定义*

```xml
<!-- ID自动生成参数插件，默认生成6位的ID，可以通过使用时指定digit来调整 -->
<param-formatter name="id-generate-parameter" class="cn.qdevelop.plugin.id.client.formatter.IDGenerateFormatter">
  <!-- 指定生成的参数key名称 -->
  <param-key>参数名</param-key>
  <!-- 指定唯一应用名称，一般写成表名即可;
       名称以random开头的，当到达数值上限后，会自动从头开始循环使用，保证digit位数
       非random开头时，当到达数值上限后，会自动在首位增长一位或多位
   -->
  <app-id-name>应用ID名称</app-id-name>
  <!-- 非必填参数
  <wrapper>自定义内容，例WX-开头： WX-{ID}</wrapper>
  <digit>需要几位数字，默认6位</digit>
  <buffer>一次性从服务端获取数量，默认一次取5条</buffer> 
  -->
</param-formatter>
```

> *使用方法：*

```xml
<property index="insertXXX" connect="xxx1" explain="xxx">
  <param-formatter>
    <!-- 参数content中含有敏感词的话，将参数status设置为0， -->
    <id-generate-parameter param-key="tdt_id" app-id-name="test_demo_table" />   
  </param-formatter>
  <sql>insert test_demo_table(tdt_id,status, ...) value ('$[tdt_id]',$[status], ...)</sql>
</property>

```
> *输出结果：*

```
执行时，请求参数中会生成一个键值对： tdt_id=xxxxxx

```

