### v0.6 更新日志

- 新增 标签功能，可以根据标签组织项目
- 新增 用户删除功能，删除后的用户项目以及其他数据会自动转移到超级管理员账户上
- 新增 项目描述支持Markdown语法
- 优化 项目标签添加效果
- 优化 登录超时后保存项目提示登录信息
- 修复 导出PDF排序问题

**更新方法：**

下载后，覆盖即可；强烈建议升级前备份数据库和文件。

请覆盖后执行以下命令：

windows => `godoc_windows_amd64.exe install` 

linux => `./godoc_linux_amd64 install` 

如果看到 `Install Successfully!` 表示升级成功。

### v0.5.1 更新日志

- 增加 ldap自定义objectclass
- 修复 小BUG
- 迁移 github仓库
- 优化 配置文件中数据库节点

**更新方法**

下载后，覆盖即可；强烈建议升级前备份数据库和文件。

配置文件请按照最新版配置文件迁移，请勿直接覆盖。使用ldap的用户请在配置文件中配置 ldap_filter 。

### v0.5 更新日志

- 修复 管理后台无法删除项目的BUG
- 修复 管理后台项目列表分页不显示的BUG
- 修复 项目Model映射拼写错误的BUG [#72](https://github.com/lifei6671/mindoc/issues/72)
- 新增 附件管理功能
- 新增 粘帖图片上传功能 [#41](https://github.com/lifei6671/mindoc/issues/41)
- 新增 Markdown编辑器历史记录比较查看并合并功能
- 优化 显示table表格hover效果 [#52](https://github.com/lifei6671/mindoc/issues/52)
- 优化 附件上传列表中附件大小格式化显示
- 优化 当网站名称过长时部分隐藏
- 优化 优化编辑器添加文档文本描述

**更新方法：**

下载后，覆盖即可；强烈建议升级前备份数据库和文件。

如果不是从 v0.3 版本升级，请覆盖后执行以下命令：

windows => `godoc_windows_amd64.exe install` `godoc_windows_amd64.exe migrate`

linux => `./godoc_linux_amd64 install` `./godoc_linux_amd64 migrate` 

如果看到 `update successed.` 表示升级成功。

### v0.4 更新日志

- 修复 在sqlite数据库下项目成员切换权限错误的BUG [#58](https://github.com/lifei6671/mindoc/issues/58)
- 修复 项目内容搜索无法查看的BUG
- 修复 上传项目封面图片剪切后大小不变的BUG
- 修复 使用sqlite初始化数据库是数据库目录无法自动创建的BUG [#56](https://github.com/lifei6671/mindoc/issues/56)
- 修复 Markdown返回按钮异常 [#63](https://github.com/lifei6671/mindoc/issues/63)
- 新增 以服务的方式启动 详见 [MinDoc 命令](https://github.com/lifei6671/mindoc/wiki/MinDoc-%E4%B8%AD%E7%9A%84%E5%91%BD%E4%BB%A4)
- 新增 文档内上传的图片实现CDN，该功能需要在 `conf/app.conf` 中配置 cdnimg 节点
- 新增 自定义配置文件路径和静态文件路径，[#59](https://github.com/lifei6671/mindoc/issues/59) 详见 [MinDoc 命令](https://github.com/lifei6671/mindoc/wiki/MinDoc-%E4%B8%AD%E7%9A%84%E5%91%BD%E4%BB%A4)

**更新方法：**

下载后，覆盖即可；强烈建议升级前备份数据库和文件。

如果不是从 v0.3 版本升级，请覆盖后执行以下命令：

windows => `godoc_windows_amd64.exe install` `godoc_windows_amd64.exe migrate`

linux => `./godoc_linux_amd64 install` `./godoc_linux_amd64 migrate` 

如果看到 `update successed.` 表示升级成功。

### v0.3 更新日志：

- 新增 文档历史功能，请使用超级管理员账号登录，在网站配置中开启.
- 新增 Markdown 模板功能
- 新增 管理员编辑用户和文档功能
- 新增 LDAP 用户登录，感谢 @naokij 提供的解决方案
- 新增 阅读模式下回到顶部
- 新增 sqlite 数据支持 [#32](https://github.com/lifei6671/mindoc/issues/32)
- 优化 内容搜索高亮显示
- 优化 升级程序，可实现跨版本升级
- 修复 管理后台权限校验不严谨的BUG
- 修复 首页不显示分页的BUG

**升级方式：**

请在覆盖前备份 conf/app.conf 和数据库，以防数据丢失。下载后首先覆盖MinDoc目录，然后在MinDoc 根目录执行 windows => `./godoc_windows_amd64 migrate`, linux => `./godoc_linux_amd64 migrate` .

如果看到 `update successed.` 表示升级成功。


### v0.2 更新内容：

- 优化 附件上传功能 [#22](https://github.com/lifei6671/mindoc/issues/22)
- 优化 安装流程，改自动安装为手动安装 [#16](https://github.com/lifei6671/mindoc/issues/16)
- 修复 项目无法删除的BUG [#17](https://github.com/lifei6671/mindoc/issues/17)
- 修复 保存用户信息无法实时显示的BUG [#15](https://github.com/lifei6671/mindoc/issues/15)
- 新增 PDF导出功能，依赖 wkhtmlpdf 工具 [#14](https://github.com/lifei6671/mindoc/issues/14)
- 新增 超级管理员删除，转让和编辑项目权限 [#12](https://github.com/lifei6671/mindoc/issues/12)
- 新增 项目内搜索功能
- 新增 二维码分享功能
- 新增 静态文件 CDN 配置功能

**升级方式：**

下载后覆盖即可，请在覆盖前备份 conf/app.conf 和数据库，以防数据丢失。

### v0.1.5 更新日志：

1、修复编辑器无滚动条BUG [#10](https://github.com/lifei6671/mindoc/issues/10)
2、优化界面的交互体验
3、新增Html编辑器发布按钮
4、修复记住密码后无法退出的BUG
5、上传图片兼容png格式

**升级方式：**

下载后覆盖即可，请在覆盖前备份 conf/app.conf 和数据库，以防数据丢失。

### v0.1.4 升级日志：

- 修复无法删除项目的BUG
- 修复能够搜索

