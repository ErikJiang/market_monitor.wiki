### 构建应用服务 docker 镜像

#### 镜像的构建过程

这里使用到 Docker 的多阶段构建(multi-stage builds)方式;

按步骤主要两个阶段：
1. 源码编译阶段，镜像使用：golang:1.11.1-alpine
2. 环境构建阶段，镜像使用：scratch

大致过程，
我们会在第一个镜像中安装运行所需的依赖、创建用户、将源码编译为可执行文件等，
然后再将运行所需的所有文件拷贝至第二个镜像中，然后以第二个镜像作为最终的容器运行镜像；

#### 为什么不直接用一个镜像完成所有操作？
``` bash
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
monitor             latest              3cce1a5a8514        12 minutes ago      34.6MB
golang              1.11.1-alpine       95ec94706ff6        3 months ago        310MB
```
如上就可以说明问题，`monitor`是最终生成的镜像，而`golang`是用于编译源码的基础镜像，如果采用`golang-alpine`作为基础镜像，再加上源码及依赖包文件，总大小可能会在500MB左右，这对于运维部署是不能接受的；而`scratch`能够很好的控制镜像大小，它本身即是一个精简的最小镜像，再加上golang编译过程中的优化，最终镜像尺寸会很小；


#### 处理构建过程依赖包问题
一开始是采用`go mod download`的方式，在镜像环境中下载依赖包以满足构建编译，但是没走通，故转而尝试`vendor`的方式；
也就是说我们会首先将所有依赖包存入项目根目录的`vendor/`下，然后连同项目源码一起拷贝至编译镜像环境，再进行编译操作；

我们这里采用`vendor`的方式解决依赖包的问题
之前使用`go mod download`始终存在问题且下载速度不理想，故暂时放弃，择日再研究原因；

采用`vendor/`的话，我们需要首先生成对应的依赖，使用命令：`go mod vendor`；

其次，在执行编译时，需要添加`GOFLAGS=-mod=vendor`，来指定在编译时需要强制查看`vendor/`目录；

最后，dockerfile内容：
``` dockerfile
############################
# STEP 1 构建可执行文件
############################

# 指定 GO 版本号
ARG GO_VERSION=1.11.1

# 指定构建环境
FROM golang:${GO_VERSION}-alpine AS builder

# 创建用户 appuser
RUN adduser -D -g '' appuser

# 复制源码并指定工作目录
RUN mkdir -p /src/myapp
COPY . /src/myapp
WORKDIR /src/myapp

# 为 go build 设置环境变量:
# * CGO_ENABLED=0 表示构建一个静态链接的可执行程序
# * GOOS=linux GOARCH=amd64 表示指定linux 64位的运行环境
# * GOPROXY=https://goproxy.io 指定代理地址
# * GOFLAGS=-mod=vendor 在执行 `go build` 强制查看 `/vendor` 目录
ENV CGO_ENABLED=0 GOOS=linux GOARCH=amd64 GOFLAGS=-mod=vendor

# 构建可执行文件
RUN go build -a -installsuffix cgo -ldflags="-w -s" -o /src/myapp/monitor

############################
# STEP 2 构建镜像
############################

# 指定最小镜像源
FROM scratch AS final

# 设置系统语言
ENV LANG en_US.UTF-8

# 从 builder 中导入用户及组相关文件
COPY --from=builder /etc/passwd /etc/passwd

# 将构建的可执行文件复制到新镜像中
COPY --from=builder /src/myapp/config /config
COPY --from=builder /src/myapp/monitor /monitor

# 端口申明
EXPOSE 8000

# 运行
ENTRYPOINT [ "/monitor" ]

```

在构建镜像前，为了保证效率，我们最好配置一个国内的镜像地址，我使用的是阿里云的镜像加速器地址；

接着，构建docker镜像
```
# 指定镜像名为 monitor
docker build -t monitor .
```

构建成功，查看镜像列表：

发现多了一个`monitor`镜像
``` bash
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
monitor             latest              3cce1a5a8514        12 minutes ago      34.6MB
golang              1.11.1-alpine       95ec94706ff6        3 months ago        310MB
```

运行 docker
``` bash
docker run -p 8000:8000 monitor -d monitor
```


// todo

---

* [create the smallest and secured golang docker image based on scratch](https://medium.com/@chemidy/create-the-smallest-and-secured-golang-docker-image-based-on-scratch-4752223b7324)