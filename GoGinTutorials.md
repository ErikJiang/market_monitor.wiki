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
* `Path`参数
``` go
func main() {
	router := gin.Default()

	// 该路由会匹配 /user/john 但像 /user/ 或 /user 这样的路由不会被匹配
	router.GET("/user/:name", func(c *gin.Context) {
		name := c.Param("name")
		c.String(http.StatusOK, "Hello %s", name)
	})

	// 然而，如下路由会匹配 /user/john/ 以及 /user/john/send
	// If no other routers match /user/john, it will redirect to /user/john/
	router.GET("/user/:name/*action", func(c *gin.Context) {
		name := c.Param("name")
		action := c.Param("action")
		message := name + " is " + action
		c.String(http.StatusOK, message)
	})

	router.Run(":8080")
}
```
* QueryString 参数
```
func main() {
	router := gin.Default()
	// url:  /welcome?firstname=Jane&lastname=Doe
	router.GET("/welcome", func(c *gin.Context) {
		firstname := c.DefaultQuery("firstname", "Guest") // c.DefaultQuery() 会在未获取到值时，设置一个默认值"Guest"
		lastname := c.Query("lastname") // c.Query() 是 c.Request.URL.Query().Get() 的简便写法
		c.String(http.StatusOK, "Hello %s %s", firstname, lastname)
	})
	router.Run(":8080")
}
```
* Multipart/Urlencoded Form表单参数
``` go
func main() {
	router := gin.Default()

	router.POST("/form_post", func(c *gin.Context) {
		message := c.PostForm("message")
		nick := c.DefaultPostForm("nick", "anonymous")

		c.JSON(200, gin.H{
			"status":  "posted",
			"message": message,
			"nick":    nick,
		})
	})
	router.Run(":8080")
}
```
* query + post form 参数
``` go
// POST /post?id=1234&page=1 HTTP/1.1
// Content-Type: application/x-www-form-urlencoded
// 
// name=manu&message=this_is_great
func main() {
	router := gin.Default()

	router.POST("/post", func(c *gin.Context) {

		id := c.Query("id")
		page := c.DefaultQuery("page", "0")
		name := c.PostForm("name")
		message := c.PostForm("message")

		fmt.Printf("id: %s; page: %s; name: %s; message: %s", id, page, name, message)
	})
	router.Run(":8080")
}
```
* upload file 参数
``` go
func main() {
	router := gin.Default()
	// Set a lower memory limit for multipart forms (default is 32 MiB)
	// router.MaxMultipartMemory = 8 << 20  // 8 MiB
	router.POST("/upload", func(c *gin.Context) {
		// single file
		file, _ := c.FormFile("file")
		log.Println(file.Filename)

		// Upload the file to specific dst.
		// c.SaveUploadedFile(file, dst)

		c.String(http.StatusOK, fmt.Sprintf("'%s' uploaded!", file.Filename))
	})
	router.Run(":8080")
}
```

### 是否有优雅的参数验证方式？
Gin 提供了一种更优雅的方式用于请求参数的验证判断，
通过定义结构体模型并添加验证语法的注解标签即可实现对参数的验证；
Gin 默认使用 `go-playground/validator` 的 v8 版本进行验证处理，同时也提供[升级到 v9](https://github.com/go-playground/validator/tree/v9/_examples/gin-upgrading-overriding) 的方式;

具体如何实现模型绑定及验证请看: [Model binding and validation](https://github.com/gin-gonic/gin#model-binding-and-validation)

项目中`validator`验证请参考控制器层：[task.go](https://github.com/JiangInk/market_monitor/blob/master/controller/v1/task.go)

---
未完待续 ...
