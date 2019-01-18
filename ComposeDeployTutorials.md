### 使用 docker compose 容器编排实现简易部署

> 本项目见：[market_monitor](https://github.com/ErikJiang/market_monitor)

要做到完全的容器化，不是简单地对应用服务本身进行容器化，还要对数据库服务、缓存服务、甚至反向代理服务开刀，让它们统统容器化；

嗯，有点狠 ...

前一篇，已经对应用服务本身进行了容器化，见：[构建应用服务docker镜像](https://github.com/ErikJiang/market_monitor/wiki/DockerBuildTutorials)

这一篇，来讲讲 Docker Compose 编排技术实现 MySQL、Redis 的容器化操作；

#### Docker Compose 编写工作流程

1. 在 dockerfile 中定义每个服务镜像；
2. 在 docker-compose.yaml 中定义每个服务及服务间关联关系；
3. 使用 docker compose 启动服务系统；

#### 构建目录结构

这里展示的是本项目 docker compose 构建基础结构：
``` bash
market_monitor/
    ├─docker-compose.yaml   # compose 镜像服务构建文件
    ├─app                   # monitor 应用服务
    │  ├─src/               # 源码目录
    │  └─dockerfile         # docker 镜像构建文件
    ├─mysql                 # mysql 数据服务
    │  ├─conf
    │  │  ├─conf.d/         # 服务自定义配置（字符编码等）
    │  │  └─init.d/         # 初始化SQL脚本（建库语句）及用户权限设置
    │  ├─data/              # 数据文件挂载目录
    │  └─logs/              # 日志目录
    └─redis                 # redis 缓存服务
        ├─conf/             # 缓存服务自定义配置(密码等)
        └─data/             # 数据文件挂载目录
```
这里由于 mysql、redis 使用的是 DockerHub 上的现成镜像，故不需要编写 dockerfile，当然，如果你有其他定制化需求而现有镜像无法满足，也可以选择使用 dockerfile 从头构建；

#### 编排配置

docker-compose.yaml 如下所示：
``` yaml

version: "3"
services:
  mysql:
    image: mysql:8.0.13
    container_name: mysql
    restart: always
    volumes:
      - ./mysql/conf/conf.d:/etc/mysql/conf.d
      - ./mysql/conf/init.d:/docker-entrypoint-initdb.d
      - ./mysql/logs:/logs
      - ./mysql/data:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: 123456
      MYSQL_DATABASE: db_monitor
      MYSQL_USER: monitor
      MYSQL_PASSWORD: 123456
      TZ: Asia/Shanghai
  redis:
    image: redis:4.0.12
    container_name: redis
    command: redis-server /usr/local/etc/redis/redis.conf
    volumes:
      - ./redis/data:/data
      - ./redis/conf/redis.conf:/usr/local/etc/redis/redis.conf
    restart: always
  app:
    build: ./app
    container_name: app
    ports:
      - "8000:8000"
    links:
      - "mysql"
      - "redis"
    tty: true
    restart: always

```

#### 构建与运行

通过以后台的方式构建容器服务：
``` bash
docker-compose up -d
```
当然，也可以使用如下命令：
``` bash
docker-compose build && docker-compose run -d
```
`docker-compose up -d` 仅仅是后者命令的简写形式；

使用 `docker-compose ps` 可以查看当前运行的容器服务：
``` bash
Name               Command               State           Ports
-----------------------------------------------------------------------
app     /monitor                         Up      0.0.0.0:8000->8000/tcp
mysql   docker-entrypoint.sh mysqld      Up      3306/tcp, 33060/tcp
redis   docker-entrypoint.sh redis ...   Up      6379/tcp
```

而 `docker-compose stop && docker-compose rm -v` 可以用于停止并删除所有容器；

查看日志: `docker-compose logs`

查看容器中的进程: `docker-compose top`

还有，重新启动已经停止的容器服务，可以使用如下命令：
``` bash
docker-compose up --no-recreate
```

docker compose 的命令与 docker 类似：
``` bash
Commands:
  build              Build or rebuild services
  bundle             Generate a Docker bundle from the Compose file
  config             Validate and view the Compose file
  create             Create services
  down               Stop and remove containers, networks, images, and volumes
  events             Receive real time events from containers
  exec               Execute a command in a running container
  help               Get help on a command
  images             List images
  kill               Kill containers
  logs               View output from containers
  pause              Pause services
  port               Print the public port for a port binding
  ps                 List containers
  pull               Pull service images
  push               Push service images
  restart            Restart services
  rm                 Remove stopped containers
  run                Run a one-off command
  scale              Set number of containers for a service
  start              Start services
  stop               Stop services
  top                Display the running processes
  unpause            Unpause services
  up                 Create and start containers
```
但区别在于，docker-compose 的命令作用于yaml编排配置文件中定义的整个多容器体系结构，而 docker 仅仅作用于单个容器；




---

##### 问题1：
``` 
ERROR: http://dl-cdn.alpinelinux.org/alpine/v3.8/main: temporary error (try again later)
WARNING: Ignoring APKINDEX.adfa7ceb.tar.gz: No such file or directory
fetch http://dl-cdn.alpinelinux.org/alpine/v3.8/community/x86_64/APKINDEX.tar.gz
2 errors; 14 distinct packages available
ERROR: http://dl-cdn.alpinelinux.org/alpine/v3.8/community: temporary error (try again later)
WARNING: Ignoring APKINDEX.efaa1f73.tar.gz: No such file or directory
ERROR: Service 'app' failed to build: The command '/bin/sh -c apk update && apk upgrade && apk add --no-cache ca-certificates tzdata && update-ca-certificates' returned a non-zero code: 2
```
处理：
1. 使用如下命令获取DNS IP:
``` bash
nmcli dev show | grep 'IP4.DNS'
```
假如 DNS IP 为：192.168.0.1

编辑 deamon.json,加入dns属性：
```
{
"dns": ["192.168.0.1", "8.8.8.8"]
}
```
然后重启docker服务；


##### 问题2：
``` bash
[ERROR] [MY-010457] [Server] --initialize specified but the data directory has files in it. Aborting.
[ERROR] [MY-013236] [Server] Newly created data directory /var/lib/mysql/ is unusable. You can safely remove it.
[ERROR] [MY-010119] [Server] Aborting
```
这里要求 /var/lib/mysql 的映射目录 ./mysql/data 必须是一个空目录，
不能包含任何文件，包括README.md文件，好吧，如果 ./mysql/data/ 目录下有文件，请删除它~

##### 问题3：

有时候 compose 构建完成后，查看 app 服务日志: `docker logs m_app`, 发现 mysql 连接报错：
``` bash
mysql connect error dial tcp xx.xx.xx.xx:3306: connect: connection refused
```
这是由于当 app 正常服务启动时，此时 mysql 服务运行滞后引起，关于这个启动顺序的问题，官网给出解决方案：

* https://docs.docker.com/compose/startup-order/

大概意思是，在构建运行前，执行一个依赖服务运行状态检测脚本，检测数据库服务是否已经启动，

若未启动，则延时等待依赖的服务都正常启动后，在启动最后的主服务程序；

但是这个方案，在 scratch 最小镜像中走不通，由于该检测脚本需要在 scratch 环境中运行，
而脚本中的 shell 命令在 scratch 环境中并未提供，故脚本最终无法运行；

最后还得需要在 go 程序中，去实现 mysql 的自动重连功能；

---
参考内容：

* https://blog.codeship.com/orchestrate-containers-for-development-with-docker-compose/

* https://takacsmark.com/docker-compose-tutorial-beginners-by-example-basics/
