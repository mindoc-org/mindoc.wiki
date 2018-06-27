### 提示注册数据库异常

```
注册默认数据库失败: register db Ping `default`, Error 1045: Access denied for user 'root'@'10.41.57.70' (using password: YES)
```

一般这种问题是你的MySQL数据库无法连接，请检查配置的账号和密码是否可以正常连接MySQL。