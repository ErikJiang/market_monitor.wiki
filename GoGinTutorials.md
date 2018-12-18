## Gin 框架基本开发

### 组织项目目录

如下是本项目大致的一个工程目录，基本按照 `MVC` 方式组织项目代码：
``` bash
D:.
│  .gitignore
│  go.mod
│  go.sum
│  LICENSE
│  main.go
│  README.md
├─config # 配置相关
│      config.yaml
│      default.conf.go
├─controller # 控制器层接口代码
│  └─v1
├─docs # swagger 文档生成内容
│  │  docs.go
│  └─swagger
│          swagger.json
│          swagger.yaml
├─extend # 扩展依赖内容
│  ├─jwt
│  │      jwt.go
│  ├─utils
│  │      utils.go
│  └─validator
│          validator.go
├─middleware # 中间件
│      jwtAuth.go
├─models # 数据模型层
│      dbSetup.go
│      task.go
│      user.go
├─public # 放置静态文件
├─router # 路由信息
│      router.go
├─schedule # 定时任务
│      gateio.go
│      setup.go
├─service # 服务层
│      auth.go
│      task.go
│      user.go
└─templates # 模板目录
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
