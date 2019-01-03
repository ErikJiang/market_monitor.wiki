### docker 部署

我们这里采用`vendor`的方式解决依赖包的问题，之前使用`go mod download`始终存在问题且下载速度不理想，故暂时放弃，择日再研究原因；

采用`vendor/`的话，我们需要首先生成对应的依赖，使用命令：`go mod vendor`；

其次，需要执行编译的方式，关键在`GOFLAGS=-mod=vendor`，指定在编译时牵制查看`vendor/`目录

最后，dockerfile内容：
```
# 指定 GO 版本号
ARG GO_VERSION=1.11.1

# 指定构建环境
FROM golang:${GO_VERSION}-alpine AS builder

# 为 go build 设置环境变量:
# * CGO_ENABLED=0 表示构建一个静态链接的可执行程序
# * GOFLAGS=-mod=vendor 在执行 `go build` 强制查看 `/vendor` 目录.
ENV CGO_ENABLED=0 GOFLAGS=-mod=vendor

# 设置工作目录
WORKDIR /src

# 拷贝所有源码文件
COPY ./ ./

# 构建可执行文件
RUN go build -installsuffix 'static' -o /go/bin/monitor


# 构建最小镜像
FROM scratch AS final

# 将构建的可执行文件复制到新镜像中
COPY --from=builder /go/bin/monitor /go/bin/monitor

# 端口申明
EXPOSE 8000

# 运行
ENTRYPOINT [ "/go/bin/monitor" ]

```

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
monitor             latest              3cce1a5a8514        12 minutes ago      39.9MB
golang              1.11.1-alpine       95ec94706ff6        3 months ago        310MB
```

运行 docker
``` bash
docker run -p 8000:8000 monitor
```


// 妈蛋，有问题 。。。。