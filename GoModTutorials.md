简单聊聊 `go mod` 在项目中的常见使用及注意事项

本文基于`go v1.11`

### 1. 从项目初始化开始

拿 github 为例，首先需要创建一个源码库，这里以本项目为例：github.com/JiangInk/market_monitor

注意：这里的源码库指的是新创建的空白仓库，顶多有个readme.md文件

先克隆到本地（不必特意在GOPATH下执行，本地目录随意即可）：
```
git clone https://github.com/JiangInk/market_monitor.git
```
然后需要初始化：
```
cd market_monitor/
go mod init github.com/JiangInk/market_monitor
```
这里使用了`go mod init`进行了初始化操作，且此时项目目录中会发现新增了一个`go.mod`文件；

该文件即所谓包管理文件，其中会记录项目所依赖的包及对应版本，类似于`NodeJS`中的`package.json`文件；

一般情况，不需要刻意对该文件做任何维护管理操作，一切都可以由`go mod`帮忙处理，所以`go mod`都提供了些怎样的功能呢？

### 2. `go mod`提供的功能

如下即是 `go mod` 命令的帮助说明：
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
从上面大致就能够明白：
* 当开始一个新项目进行初始化时，需要用到`go mod init`；
* 在开发进行中代码有依赖(`import ...`)且需要下载时，需要执行`go mod download`（注：不过一般在执行`go build`时，将默认检测是否有需要下载的依赖项，若有则会自动下载）；
* 在项目开发过程中不确定依赖项是否还在使用时，可以执行`go mod tidy`，将无用的依赖项从`go.mod`中整理清除；

至于其余命令，在本项目中使用频度较低暂不讲解，有需要自行了解；

### 3. 关于下载的问题

由于`golang`源于`Google`，而`Google`在国内无法访问，所以相关的模块的下载是个问题；

如下提供了几种下载问题处理方式：

#### (1) 设置`go.mod`文件中`replace`属性
其实大部分模块的源码都能在github上找到，如：
* cloud.google.com
* golang.org
我们仅需要将上述下载URL替换为`github`对应的URL，
这样当遇到类似下载问题时，会自动重定向到`github`的下载URL上；
``` go
// go.mod file
replace (
	cloud.google.com/go v0.31.0 => github.com/GoogleCloudPlatform/google-cloud-go v0.31.0
	golang.org/x/sys v0.0.0-20181026203630-95b1ffbd15a5 => github.com/golang/sys v0.0.0-20181026203630-95b1ffbd15a5
	golang.org/x/text v0.3.0 => github.com/golang/text v0.3.0
	google.golang.org/appengine v1.2.0 => github.com/golang/appengine v1.2.0
)
```
按照上述方式配置之后，项目的模块依赖项是能够正常下载下来的，但是还是存在一个问题，`go build`时会相当的慢，究其原因发现其构建下载过程并没有在本地生成`replace`相关模块依赖项的缓存，那么如何能够像以前`GOPATH`模式时通过缓存提高编译构建效率呢，是的，我们需要`go proxy`；


#### (2) GOPROXY 方案介绍
[Tony Bai](https://github.com/bigwhite)的文章[《Hello，Go module proxy》](https://tonybai.com/)介绍过，
GOPROXY 现阶段的两种方案:
* [Athens](https://github.com/gomods/athens)
* [goproxy](https://github.com/goproxyio/goproxy)

大致情况是，`goproxy`目前是一个公共的模块代理，可以直接通过设置
环境变量`GOPROXY`为`https://goproxy.io`
来访问国外的模块资源；
而`athens`能够提供搭建私有源的模块资源访问服务，
它通过搭建服务缓存模块资源，从而保证之后下载的效率；
具体可以通过`Tony Bai`的文章详细了解；

关于`GOPROXY`，本项目可以从`Readme.md`文件可以看出是采用`goroxy`的方式，直接设置环境变量：
``` go
export GOPROXY=https://goproxy.io
```

https://colobu.com/2018/08/27/learn-go-module/
