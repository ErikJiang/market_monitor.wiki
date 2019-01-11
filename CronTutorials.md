### 基于`Cron`定时任务说明

在 WEB 开发中，不仅仅是对通信协议请求的处理如:`HTTP`，

还会面对一些定时触发的处理任务，这些任务是自主的，在规定的时间就会自动执行处理；

比如说在本项目中，我们需要定时任务定期去检测用户配置的规则是否达到条件要求，若达到就发通知邮件；

像这样一类任务，我们可以用到 [`Cron`](https://github.com/robfig/cron) 模块帮助处理；

#### 简单实例

``` go
package main

import (
	"github.com/robfig/cron"
	"github.com/rs/zerolog/log"
)

func main() {
	c := cron.New()
	c.AddFunc("0 */1 * * * *", func() {
		log.Debug().Msg("Run Task ...")
	})
	c.Start()
}
```
#### Cron表达式格式说明

字段名称   | 是否强制 | 被允许的值范围  | 被允许的特殊字符
----------   | ---------- | --------------  | -------------------
Seconds      | Yes        | 0-59            | * / , -
Minutes      | Yes        | 0-59            | * / , -
Hours        | Yes        | 0-23            | * / , -
Day of month | Yes        | 1-31            | * / , - ?
Month        | Yes        | 1-12 or JAN-DEC | * / , -
Day of week  | Yes        | 0-6 or SUN-SAT  | * / , - ?

``` bash
*    *    *    *    *    *
┬    ┬    ┬    ┬    ┬    ┬
│    │    │    │    │    |
│    │    │    │    │    └ day of week (0 - 6)
│    │    │    │    └───── month (1 - 12)
│    │    │    └────────── day of month (1 - 31)
│    │    └─────────────── hour (0 - 23)
│    └──────────────────── minute (0 - 59)
└───────────────────────── second (0 - 59)
```

* 具体文档见: [cron docs](https://godoc.org/github.com/robfig/cron)
* 代码见: [schedule/](https://github.com/ErikJiang/market_monitor/blob/master/app/src/schedule)