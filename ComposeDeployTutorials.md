### 使用 docker compose 容器编排实现简易部署

要做到完全的容器化，不是简单地对应用服务本身进行容器化，还要对数据库服务、缓存服务、甚至反向代理服务开刀，让它们统统容器化；

嗯，有点狠 ...

前一篇，已经对应用服务本身进行了容器化，见：[构建应用服务docker镜像](https://github.com/ErikJiang/market_monitor/wiki/DockerBuildTutorials)

这一篇，来讲讲 Docker Compose 编排技术实现 MySQL、Redis 的容器化操作；

docker-compose.yaml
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

---

https://blog.codeship.com/orchestrate-containers-for-development-with-docker-compose/

https://takacsmark.com/docker-compose-tutorial-beginners-by-example-basics/
