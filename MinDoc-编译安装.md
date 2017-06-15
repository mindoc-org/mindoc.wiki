MinDoc 目前是用 [glide](https://github.com/Masterminds/glide) 管理包，因此，你需要在你的计算机上安装 [glide](https://github.com/Masterminds/glide) 包管理工具。

下面以 Windows 系统为例：

### 第一步 安装 glide 工具

```
go install github.com/Masterminds/glide
```

### 第二步 拉取 MinDoc 源码

你需要在你本地 go/src 目录中创建对应的子目录 github.com/lifei6671 ,之后切换到该子目录，举例如下：
```
//创建目录
mkdir E:\go\src\github.com\lifei6671
//进入该目录
cd E:\go\src\github.com\lifei6671
//拉取源码
go get github.com/lifei6671/mindoc
```

### 第三步 更新包

这一步需要自备梯子，否则有些包会拉取失败。

```
glide update
```

### 第四步 编译

MinDoc 基于 beego 框架开发，在本地开发时可用 beego 提供的 bee 工具，也可以直接使用 go 命令。

```
go build
```

编译成功后，安装和使用请参考： [Windows 下安装和部署MinDoc](https://github.com/lifei6671/mindoc/wiki/Windows-%E4%B8%8B%E5%AE%89%E8%A3%85%E5%92%8C%E9%83%A8%E7%BD%B2MinDoc)