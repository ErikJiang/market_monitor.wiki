### swagger API文档教程

在编写完 http api 接口后，为了让客户端开发者能够清晰明白相关接口的调用方式及规则，我们需要写一个专门的接口说明文档，编写这类文档，方式有很多，比如使用 word、markdown 等，甚至还可以使用 postman 导出文件，但这些有一定局限且始终感觉不够专业，于是这里来讲swagger，一种时下较为主流的文档工具;

swagger 在 go 中我找到了两种方案：
* [go-swagger](https://github.com/go-swagger/go-swagger)
* [gin-swagger](https://github.com/swaggo/gin-swagger)

个人偏向使用：`gin-swagger`，它仅需要在接口处添加相关关键字语法注释即可生成对应接口文档，
而`go-swagger`看后发现它有一套独立的开发流程，
首先需要编写yaml格式的接口配置文件，
然后使用命令将yaml格式文件作为输入生成一套代码框架，
最后需要对框架进行业务逻辑填充，
当然它也提供了通过语法注释的方式生成文档，但感觉没有`gin-swagger`简单明了，个人喜好最终选择`gin-swagger`；

##### 1. 生成 swagger 文档：
需要先安装：
* github.com/swaggo/swag/cmd/swag
* github.com/swaggo/gin-swagger
* github.com/swaggo/gin-swagger/swaggerFiles

`go get`无法下载，可以考虑使用[gopm](https://gopm.io/)进行下载；
初始化生成文档
``` bash
$ swag init
```