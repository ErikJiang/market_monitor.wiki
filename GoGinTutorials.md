## Gin 框架开发说明

### 项目目录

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

这里仅介绍一些开发过程需要注意的点，详细的使用说明文档可以看 gin 项目的 [readme](https://github.com/gin-gonic/gin#contents)，这里不做复述；

### 路由如何分组管理？
gin 提供了路由分组的功能，方便路由的管理维护
``` go
func main() {
    router := gin.Default()
    // 通过 router.Group() 对路由进行分组管理
    v1 := router.Group("/v1")                     
    {
        v1.POST("/login", loginEndpoint)              // 路由分组，地址为：/v1/login
        v1.POST("/submit", submitEndpoint)            // 路由分组，地址为：/v1/submit
        v1.POST("/read", readEndpoint)                // 路由分组，地址为：/v1/read
    }

    v2 := router.Group("/v2")
    {
        v2.POST("/login", loginEndpoint)        // 路由分组，地址为：/v2/login
        v2.POST("/submit", submitEndpoint)      // 路由分组，地址为：/v2/submit
        v2.POST("/read", readEndpoint)          // 路由分组，地址为：/v2/read
    }
    router.Run(":8000")
}
```
本项目路由见：[router.go](https://github.com/JiangInk/market_monitor/blob/master/router/router.go)

### 如何编写中间件？
编写一个中间件的大体结构如下：
``` go
// demoMiddle.go 创建中间件
func DemoMiddle() gin.HandlerFunc {
	return func(c *gin.Context) {
                ...
		// 获取 Authorization token 值
		token := c.Request.Header.Get("Authorization")
		if token == "" {
			c.JSON(http.StatusBadRequest, gin.H{
		            "code": 4010001,
		            "msg":  "authorization param not found",
	                })
			c.Abort()
			return
		}
                ...
		c.Next()
	}
}

// main.go 调用中间件
func main() {
    router := gin.Default()
    v1 := router.Group("/v1")
    v1.Use(middleware.DemoMiddle())                   // 使用 DemoMiddle 中间件
    {
        v1.POST("/submit", submitEndpoint)            // 路由分组，地址为：/v1/submit
        v1.POST("/read", readEndpoint)                // 路由分组，地址为：/v1/read
    }
    router.Run(":8000")
}
```
本项目中间件见：[middleware](https://github.com/JiangInk/market_monitor/tree/master/middleware)

中间件调用处见路由：[router.go](https://github.com/JiangInk/market_monitor/blob/master/router/router.go)

### 不同类型请求参数怎么处理？
* 路由参数 router param
* 查询参数 query param
* 请求体参数 body param
* form表单参数及文件上传

### 有没有更高效的参数验证方式？

v1 to v2

https://juejin.im/post/5b30d5136fb9a00e6f660533
....
