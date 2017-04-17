```

#手动热加载数据库配置文件
http://127.0.0.1:8080/qdevelop-demo/svr/sys/reload?act=sqlConfig
#手动热加载properties配置文件
http://127.0.0.1:8080/qdevelop-demo/svr/sys/reload?act=properties


#前台调用properties字典内容
/svr/conf/products_status_dict,users_status_dict


#通用查询接口，可以根据index直接调用系统内所有的*.sql.xml中的查询
/svr/ajax/query.json?index=products-select-auto&page=1&limit=10
/svr/ajax/query.jsonp?index=products-select-auto&page=1&limit=10&callback=test

#通用表单提交接口，可以根据index直接调用系统内所有的*.sql.xml中的更新
/svr/ajax/formCommit.json?index=changeStatusByProductsUid&price=99.99&uid@status=100@1^1001@0
/svr/ajax/formCommit.jsonp?index=changeStatusByProductsUid&price=99.99&uid@status=200@0^2001@1&callback=test


#boostrap中基于table展现的查询接口
/svr/ajax/dataTables.json?index=productInfoMultiSelect&page=1


#自定义的接口（cn.qdevelop.demo.api.SimpleAPIModel）访问
/app/api/updateOrInsertProductInfo?product_name=janson-gu&price=200.00&store=100&status=1
```