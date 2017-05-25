## 一、综述
```
所有的项目插件使用定义均在：*.jar!qdevelop-formatter.xml中进行定义
1、定义为：*-parameter 插件名的，均为对访问参数进行控制的插件
    使用方法： <param-formatter><*-parameter param-key="*" /></param-formatter>
2、定义为：*-formatter 插件名的，均为对请求结果后进行数据再处理的
    使用方法： <result-formatter><*-formatter result-key="*" /></result-formatter>
3、定义为：*-hook      插件名的，均为对数据库更新时，进行控制和处理的，
    使用方法： <update-hook><*-hook /></update-hook>
```

## 二、系统默认自带插件
### 1、基于日期类型格式化显示
*qdevelop-formatter.xml中定义：*
```
<!--日期类型的数据进行格式化，详见java中SimpleDateFormat的日期格式化配置方式 -->
<result-formatter name="date-formatter" class="cn.qdevelop.core.formatter.impl.DateStyleFormatter">
	<result-key>当前结果集字段名</result-key>
	<date-style>配置文件中的名称</date-style>
</result-formatter>
```
*使用方法：*
```
<property index="xxx" connect="xxx" explain="xxx">
<formatter>
    <!-- result-key可以定义多日期值，以半角逗号“,”隔开；data-style是以java标准日志格式化定义，需要分不同格式时也以半角逗号隔开 -->
    <date-formatter result-key="ctime,utime" date-style="yyyy-MM-dd HH:mm" />   
</formatter>
<sql>...</sql
</property>
```

