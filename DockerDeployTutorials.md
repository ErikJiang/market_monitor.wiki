### docker 部署

#### 1. mysql docker 安装运行操作


mysql 镜像（版本：v8.0.13 MySQL Community Server）

拉取镜像
``` bash
$ docker pull mysql
```

创建并运行mysql容器

这里采用本地磁盘挂载日志、配置、数据，故需要先创建对应挂在目录，（我的环境为windows10）：
* D:/mysql/conf
* D:/mysql/logs
* D:/mysql/data

``` bash
docker run --name mysql -v D:/mysql/conf:/etc/mysql/conf.d -v D:/mysql/logs:/logs -v D:/mysql/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 -d mysql
```

##### 进入容器
``` bash
docker exec -it mysql bash
```

##### 登录mysql
``` bash
mysql -u root -p
```
``` sql
ALTER USER 'root'@'localhost' IDENTIFIED BY '123456';
```
##### 添加远程登录用户
``` sql
CREATE USER 'test'@'%' IDENTIFIED WITH mysql_native_password BY '123456';
GRANT ALL PRIVILEGES ON *.* TO 'test'@'%';
```

// todo

* [customize your mysql database in docker](https://medium.com/@lvthillo/customize-your-mysql-database-in-docker-723ffd59d8fb)

#### 2. redis docker 安装运行操作

#### 3. 项目 docker 部署实践操作


我们这里采用`vendor`的方式解决依赖包的问题，之前使用`go mod download`始终存在问题且下载速度不理想，故暂时放弃，择日再研究原因；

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

* [customize your mysql database in docker](https://medium.com/@lvthillo/customize-your-mysql-database-in-docker-723ffd59d8fb)

* [create the smallest and secured golang docker image based on scratch](https://medium.com/@chemidy/create-the-smallest-and-secured-golang-docker-image-based-on-scratch-4752223b7324)