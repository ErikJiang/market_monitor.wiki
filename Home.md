Welcome to the market_monitor wiki!

### market_monitor

是一个初级`Gopher`练手的小项目，该项目功能简单，主要实现监测币市行情变化预警功能，使用场景如下：
> 1. 用户登录服务；
> 2. 用户设置关注的币种及预警的走势价格；
> 3. 当触发用户的预警设置时，服务将自动发送提醒邮件通知用户；

ok, 就是酱紫，简明的功能，通过这个小项目你能学到：
* [基于`go mod`的项目包管理](https://github.com/JiangInk/market_monitor/wiki/GoModTutorials)
* [`Gin`框架的基本开发](https://github.com/JiangInk/market_monitor/wiki/GoGinTutorials)
* [`Gin` 服务跨域问题的处理](https://github.com/JiangInk/market_monitor/wiki/GinCORSTutorials)
* [基于`JWT`注册、登录等验证流程](https://github.com/JiangInk/market_monitor/wiki/JwtTutorials)
* [数据库`MySQL ORM`的基本使用](https://github.com/JiangInk/market_monitor/wiki/GORMTutorials)
* [缓存数据库`Redis`的基本使用](https://github.com/JiangInk/market_monitor/wiki/RedisTutorials)
* [为项目工程添加配置文件](https://github.com/JiangInk/market_monitor/wiki/ConfigTutorials)
* [在项目中添加日志](https://github.com/JiangInk/market_monitor/wiki/LoggerTutorials)
* [基于`cron`的`Scheduler`定时任务](https://github.com/JiangInk/market_monitor/wiki/CronTutorials)
* [如何为编写的`API`添加`Swagger`接口文档](https://github.com/JiangInk/market_monitor/wiki/GinSwagTutorials)
* [如何使服务平滑重启](https://github.com/JiangInk/market_monitor/wiki/LiveReloadTutorials)
* [构建应用服务 docker 镜像 todo ](https://github.com/JiangInk/market_monitor/wiki/DockerBuildTutorials)
* [Compose 容器编排部署 todo ](https://github.com/JiangInk/market_monitor/wiki/ComposeDeployTutorials)

拓展：
* [Windows包管理器Chocolatey介绍 todo ](https://chocolatey.org/install)

功能点：
1. 常规的用户注册、登录、登出、身份验证等功能
2. 监测市场源选择（用于选择支持监测的交易所，开始仅支持监测gate.io）
3. 监测策略设置管理（用于设置监测的具体要求，开始仅支持走势大小值预警）
4. 监测信息通知（在监测策略被触发后，用于通知用户，开始仅支持邮件通知）

进展情况：

* 项目总体业务逻辑初步编写完成，代码待调整优化；
* todo 项目相关说明文档初步编写中 ...
* todo 项目在`docker`下的运维部署相关内容尝试中 ...


