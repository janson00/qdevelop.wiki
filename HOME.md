# 欢迎阅读和使用QDevelop框架
## 综述：
``` 
   宗旨：实现极速开发，让开发只关心业务部分的数据处理
   架构：框架的每一部分均可定制，并且可以沉淀下来供他人使用
   应用：经过十年的磨练，已在若干大中小型项目中得以应用，比如：lemall.com其底层服务支撑
   性能：在服务器相对优良的情况下，20+个接口的批应用，本框架实现过2WTPS的成绩，当然跟程序整体设计有很大关系
   安全：经历过白客联盟的安全渗透测试后的安全沉淀，本框架在应用层面的安全相对可靠
```

## 试用
*DEMO下载地址：https://github.com/janson00/qdevelop-demo*
注意事项：
``` 
一、测试demo前注意事项
    1、使用本DEMO之前，请先自行建立数据库qd_product_center，导入SQL配置：qd_product_center.sql
    2、修改src/main/resource/qdevelop-database.xml

二、qdevelop-service中包含通用接口一览：
    1、通用查询接口：/svr/ajax/query.json or /svr/ajax/query.jsonp
    参考实现类：cn.qdevelop.service.common.api.AjaxQuery

    2、通用总计查询接口：/svr/ajax/queryCount.json or /svr/ajax/queryCount.jsonp  
    参考实现类：cn.qdevelop.service.common.api.AjaxQueryCount

    3、通用基于bootstrap中的dataTables表格结构数据查询接口：/svr/ajax/dataTables.json or /svr/ajax/dataTables.jsonp
    参考实现类：cn.qdevelop.service.common.api.DataTables

    4、通用表单提交处理接口：/svr/ajax/formCommit.json or /svr/ajax/formCommit.jsonp
    参考实现类：cn.qdevelop.service.common.api.FormCommit

    5、通用文件上传接口：/svr/ajax/fileUpload.json or /svr/ajax/fileUpload.jsonp
    参考实现类：cn.qdevelop.service.common.file.FileUploadStore
``` 