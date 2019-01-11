## Gin 服务跨域问题处理

跨域问题是web开发中的常见问题

在 Gin 框架中提供了一种中间件：[cors](https://github.com/gin-contrib/cors)

### 首先，需要在项目中导入它：
``` go
import "github.com/gin-contrib/cors"
...
```
### 然后，在路由配置中使用cors中间件：

例如：

``` go
package main

import (
	"time"

	"github.com/gin-contrib/cors"
	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()
	// CORS for https://foo.com and https://github.com origins, allowing:
	// - PUT and PATCH methods
	// - Origin header
	// - Credentials share
	// - Preflight requests cached for 12 hours
	router.Use(cors.New(cors.Config{
		AllowOrigins:     []string{"https://foo.com"},
		AllowMethods:     []string{"PUT", "PATCH"},
		AllowHeaders:     []string{"Origin"},
		ExposeHeaders:    []string{"Content-Length"},
		AllowCredentials: true,
		AllowOriginFunc: func(origin string) bool {
			return origin == "https://github.com"
		},
		MaxAge: 12 * time.Hour,
	}))
	router.Run()
}
```

项目中的具体使用及配置请参照：
* [router.go](https://github.com/ErikJiang/market_monitor/blob/master/app/src/router/router.go)
* [config.yaml](https://github.com/ErikJiang/market_monitor/blob/master/app/src/config/config.yaml)
