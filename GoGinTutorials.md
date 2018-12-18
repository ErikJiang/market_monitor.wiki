## Gin 框架基本开发

### 组织项目目录

``` bash
D:.
│  .gitignore
│  go.mod
│  go.sum
│  LICENSE
│  main.go
│  README.md
│
├─config
│      config.yaml
│      default.conf.go
│
├─controller
│  └─v1
│          auth.go
│          task.go
│          user.go
│
├─docs
│  │  docs.go
│  │
│  └─swagger
│          swagger.json
│          swagger.yaml
│
├─extend
│  ├─api
│  │      gateio.go
│  │
│  ├─code
│  │      code.go
│  │
│  ├─email
│  │      email.go
│  │
│  ├─jwt
│  │      jwt.go
│  │
│  ├─logger
│  │      logger.go
│  │
│  ├─redis
│  │      redis.go
│  │
│  ├─utils
│  │      utils.go
│  │
│  └─validator
│          validator.go
│
├─middleware
│      jwtAuth.go
│
├─models
│      dbSetup.go
│      task.go
│      user.go
│
├─public
│  │
│  └─upload
│      └─img
│
├─router
│      router.go
│
├─schedule
│      gateio.go
│      setup.go
│
├─service
│      auth.go
│      task.go
│      upload.go
│      user.go
│
└─templates
        email.html
```

### Gin的基本使用

### 路由分组

### 中间件

### 请求参数
* 路由参数 router param
* 查询参数 query param
* 请求体参数 body param
* form表单参数及文件上传

### 参数验证

....
