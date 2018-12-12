这里来说说 `go mod` 在项目中的常见使用及注意事项吧~
本文基于`go v1.11`;

### 1. 从创建一个新项目开始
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

那么我们看看`go mod`都提供了哪些功能？
``` shell
Usage:

        go mod <command> [arguments]

The commands are:

        download    download modules to local cache
        edit        edit go.mod from tools or scripts
        graph       print module requirement graph
        init        initialize new module in current directory
        tidy        add missing and remove unused modules
        vendor      make vendored copy of dependencies
        verify      verify dependencies have expected content
        why         explain why packages or modules are needed
```
1. 

这位老兄写的文章帮了些忙：
https://tonybai.com/