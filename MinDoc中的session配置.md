MinDoc是基于beego1.8版本开发，基本上beego支持的session储存方式MinDoc同样支持。

Beego 官方文档： [https://beego.me/docs/mvc/controller/session.md](https://beego.me/docs/mvc/controller/session.md)

其中 redis 配置如下：

```
sessionproviderconfig=127.0.0.1:6379,连接池大小,密码,数据库索引值
```