### 在项目中添加日志

日志模块在项目中的使用十分必要，可以用于开发阶段的调试、生产运行时的错误记录等 ...

一个正经的日志模块，应该是能够满足`日志级别可配置`以及`日志格式化输出`两个基本要求的，这当然是废话；

本项目采用的日志模块为：[`zerolog`](https://github.com/rs/zerolog)

#### 初始化工作

其实可以`import`包直接使用，但在项目中，我们希望日志能够先读取日志级别、可视化颜色等配置后，再进行日志输出，
所以有了下面这段初始化设置；

``` go
// Setup 日志初始化设置
func Setup() {
        // config.LoggerConf.Level 在配置文件中控制日志级别
	switch strings.ToLower(config.LoggerConf.Level) {
	case "panic":
		zerolog.SetGlobalLevel(zerolog.PanicLevel)
	case "fatal":
		zerolog.SetGlobalLevel(zerolog.FatalLevel)
	case "error":
		zerolog.SetGlobalLevel(zerolog.ErrorLevel)
	case "warn":
		zerolog.SetGlobalLevel(zerolog.WarnLevel)
	case "info":
		zerolog.SetGlobalLevel(zerolog.InfoLevel)
	case "debug":
		zerolog.SetGlobalLevel(zerolog.DebugLevel)
	default:
		zerolog.SetGlobalLevel(zerolog.InfoLevel)
	}
        // 控制日志的可视化颜色等配置
	if config.LoggerConf.Pretty {
		log.Logger = log.Output(zerolog.ConsoleWriter{
			Out:     os.Stderr,
			NoColor: !config.LoggerConf.Color,
		})
	}
}
```

完整代码：[logger.go](https://github.com/ErikJiang/market_monitor/blob/master/app/src/extend/logger/logger.go)