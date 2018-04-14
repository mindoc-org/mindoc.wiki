## v0.10.1 更新日志

- 修复项目导出BUG
- 修复导入项目代码重复渲染BUG
- 增加更多控制台日志

**更新方法**

下载编译后的文件解压缩，覆盖到原目录。

执行以下命令：

windows => mindoc_windows_amd64.exe install

linux => ./mindoc_linux_amd64 install

如果看到 Install Successfully! 表示升级成功。

其他配置请看WIKI： https://github.com/lifei6671/mindoc/wiki

**升级前请先备份原程序和数据库。**

## v0.10 更新日志

- 新增Markdown压缩包项目导入
- 新增超级管理员端设置项目信息
- 新增不同项目的文档标识可重复
- 新增设置第一篇文章为项目默认打开的页面
- 新增备案信息选项
- 新增项目分享开关
- 新增MinDoc部署到二级子目录
- 新增Markdown项目导出
- 新增文档编辑时间显示
- 优化历史文档保存逻辑，只有两次文档内容MD5值一致时才保存
- 优化导出文件的效果
- 修复Cookie记住登录不生效的BUG
- 修复超级管理员删除项目失败的BUG

**更新方法**

下载编译后的文件解压缩，覆盖到原目录。

执行以下命令：

windows => mindoc_windows_amd64.exe install

linux => ./mindoc_linux_amd64 install

如果看到 Install Successfully! 表示升级成功。

其他配置请看WIKI： https://github.com/lifei6671/mindoc/wiki

**升级前请先备份原程序和数据库。**

## v0.9 更新日志

- 升级二进制编译golang版本到1.10
- 增加封面的CDN路径生成
- 修复部分文字描述错误
- 优化用户登录状态时可以注册的问题
- 开启Markdown的数学公式功能
- 优化首页显示效果
- 增加文档缓存配置，支持memory、file、redis和memcache
- 项目封面通过h5的canvas生成
- 增加项目列表删除项目功能
- 切换包管理工具为dep并升级部分依赖包到最新版本

**更新方法**

下载编译后的文件解压缩，覆盖到原目录。

执行以下命令：

windows => mindoc_windows_amd64.exe install

linux => ./mindoc_linux_amd64 install

如果看到 Install Successfully! 表示升级成功。

文件导出配置请看WIKI： https://github.com/lifei6671/mindoc/wiki

**升级前请先备份原程序和数据库。**

## v0.8.1 更新日志

- 修复修改密码页面样式错误
- 修复超级管理员无法修改用户姓名问题
- 部分页面优化

更新方法

下载编译后的文件解压缩，覆盖到原目录。

执行以下命令：

windows => mindoc_windows_amd64.exe install

linux => ./mindoc_linux_amd64 install

如果看到 Install Successfully! 表示升级成功。

文件导出配置请看WIKI： https://github.com/lifei6671/mindoc/wiki

升级前请先备份原程序和数据库。

## v0.8 更新日志

- 实现通过SSL、TSL发送邮件 [#210](https://github.com/lifei6671/mindoc/issues/210) [#131](https://github.com/lifei6671/mindoc/issues/131)
- 增加用户真实姓名字段
- 优化项目列表显示
- 实现限定文档历史记录数量
- 优化部分页面的用户体验
- 实现添加项目成员时下拉提示
- 完善Dockerfile文件

**更新方法**

下载编译后的文件解压缩，覆盖到原目录。

执行以下命令：

windows => mindoc_windows_amd64.exe install

linux => ./mindoc_linux_amd64 install

如果看到 Install Successfully! 表示升级成功。

**升级前请先备份原程序和数据库。**

## v0.7 更新日志

- 新增 实现上传文件不限制后缀 [#173](https://github.com/lifei6671/mindoc/issues/173)
- 新增 实现上传文件大小限制
- 新增 实现自动发布功能 [#129](https://github.com/lifei6671/mindoc/issues/129)
- 新增 项目自动发布，在项目设置中可以开启，开启后项目会在保存时自动发布。
- 新增 文档中的图片可以点击查看大图
- 优化 基于 Quill 重新实现的富文本编辑器 [#105](https://github.com/lifei6671/mindoc/issues/105)
- 优化 基于 Calibre 实现的 `PDF`、`EPUB`、`MOBI`、`Word` 文档导出。 [#53](https://github.com/lifei6671/mindoc/issues/53)
- 优化 登录时密码框错误提示不消失问题
- 优化 网站首页限制网站title
- 修复 切换文档上传附件混乱的BUG [#180](https://github.com/lifei6671/mindoc/issues/180)
- 修复 无法清空文档标识的BUG
- 修复 Beego默认读取1000条数据问题 [#206](https://github.com/lifei6671/mindoc/issues/206)
- 修复 密码不能为空提示框BUG [#205](https://github.com/lifei6671/mindoc/issues/205)
- 修复 复杂邮箱地址无法验证的BUG [#199](https://github.com/lifei6671/mindoc/issues/199)
- 修复 分页BUG [#167](https://github.com/lifei6671/mindoc/issues/167)
- 修复 网站标题过长导致的搜索框换行的问题 [#150](https://github.com/lifei6671/mindoc/issues/150) [#118](https://github.com/lifei6671/mindoc/issues/118)
- 修复 无法清空文档标识的问题 [#157](https://github.com/lifei6671/mindoc/issues/157)

更新方法：

下载后，覆盖即可；强烈建议升级前备份数据库和文件。

请覆盖后执行以下命令：

windows => mindoc_windows_amd64.exe install

linux => ./mindoc_linux_amd64 install

如果看到 Install Successfully! 表示升级成功。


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

windows => `mindoc_windows_amd64.exe install` 

linux => `./mindoc_linux_amd64 install` 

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

