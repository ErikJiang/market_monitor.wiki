### 如何做到服务平滑重启

寻找了一些解决方案：

* [realize](https://github.com/oxequa/realize) 

* [endless](https://github.com/fvbock/endless)

* [gin](https://github.com/codegangsta/gin)

* [fresh](https://github.com/gravityblast/fresh)

如上的这些方案很久没人维护了，realize 情况看起来要好些，呃，但是 realize 使用说明及配置难懂，让人诟病 ...

* [Gracefully Restarting a Go Program Without Downtime](https://gravitational.com/blog/golang-ssh-bastion-graceful-restarts/)

这篇介绍了`Teleport`使用 unix 信号实现无停机重启功能，可以看看；

* facebook 的方案可以看看：[grace](https://github.com/facebookgo/grace)

* gin 官方的相关实例：[graceful-shutdown](https://github.com/gin-gonic/gin/blob/master/examples/graceful-shutdown/graceful-shutdown/server.go)
``` go
package main

import (
	"context"
	"log"
	"net/http"
	"os"
	"os/signal"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()
	router.GET("/", func(c *gin.Context) {
		time.Sleep(5 * time.Second)
		c.String(http.StatusOK, "Welcome Gin Server")
	})

	srv := &http.Server{
		Addr:    ":8080",
		Handler: router,
	}

	go func() {
		// service connections
		if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("listen: %s\n", err)
		}
	}()

	// Wait for interrupt signal to gracefully shutdown the server with
	// a timeout of 5 seconds.
	quit := make(chan os.Signal)
	signal.Notify(quit, os.Interrupt)
	<-quit
	log.Println("Shutdown Server ...")

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := srv.Shutdown(ctx); err != nil {
		log.Fatal("Server Shutdown:", err)
	}
	log.Println("Server exiting")
}
```

最后是重点，本项目中，服务的热更新平滑重启暂未实现，为什么？ 懒 ...
