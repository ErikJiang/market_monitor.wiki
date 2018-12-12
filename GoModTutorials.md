这里来说说 `go mod` 在项目中的常见使用及注意事项吧~
本文基于`go v1.11`;

### 1. 从新项目的初始化开始
拿 github 为例，首先需要创建源码库，这里以我的库为例：github.com/JiangInk/market_monitor,
注意：这里的源码库指的是新创建的空白仓库，顶多有个readme.md文件
先克隆到本地（不必特意在GoPath下执行，本地路径目录随意即可）：
```
git clone https://github.com/JiangInk/market_monitor.git
```
然后需要初始化：
```
cd market_monitor/
go mod init github.com/JiangInk/market_monitor
```
此时项目目录中会发现新增一个`go.mod`文件，该文件即所谓包管理文件，其中会记录项目所依赖的包及对应版本，
类似于`NodeJS`中的`package.json`文件，一般情况，不需要对该文件做任何操作，一切都由`go mod`帮忙处理；
之所以这么说，需要先了解`go mod`都提供了写什么样的功能。

### 2. `go mod`提供的功能
如下是 `go mod` 命令的帮助说明：
``` shell
Usage:

        go mod <command> [arguments]

The commands are:

        download    download modules to local cache (下载模块到本地缓存)
        edit        edit go.mod from tools or scripts (用于修改go.mod文件)
        graph       print module requirement graph (打印模块依赖关系图)
        init        initialize new module in current directory (在本地目录初始化新模块)
        tidy        add missing and remove unused modules (添加缺失的模块或删除无用的模块)
        vendor      make vendored copy of dependencies (将依赖项拷贝到创建的vendor目录下)
        verify      verify dependencies have expected content (用于验证依赖项)
        why         explain why packages or modules are needed (用于解析为什么需要依赖包或模块)
```
所以，在一开始项目初始化时会用到`go mod init`；
而在开发中代码有依赖(`import ...`)时，我们需要`go mod download`,
不过一般在执行`go build`时，将默认去检测是否有需要下载的依赖项，若有会自动下载；
而当项目中不确定依赖是否还在使用时，可以执行`go mod tidy`,会自动检测无用的依赖项并从`go.mod`中整理清除；
其余命令目前使用频率较低；

### 3. 关于墙的问题

https://colobu.com/2018/08/27/learn-go-module/

这位老兄写的文章帮了些忙：
https://tonybai.com/