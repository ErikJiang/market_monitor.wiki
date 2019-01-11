### 为项目添加统一配置

配置文件在工程项目中是必不可少的；

配置的话我们采用`YAML`格式的文件，比起`JSON`格式，`YAML`注释更加友好，可读性高；

有了`YAML`格式的配置文件，我们需要在程序中读取配置文件中的内容，如何读取呢？

我们这里在项目中使用: [`VIPER`](https://github.com/spf13/viper),来进行读取操作;


#### 首先，编写一个简单的`YAML`配置

``` yaml
// config/config.yaml 配置文件

# 服务基本配置
server:
  runMode: debug
  port: 8000
  jwtSecret: MARKET.MONITOR.SECRET
  jwtExpire: 24   # 单位: 小时
  prefixUrl: http://127.0.0.1:8000
  staticRootPath: public/
  uploadImagePath: upload/img/
  imageFormats:
    - .jpg
    - .jpeg
    - .png
  uploadLimit: 5  # 单位：Megabyte 兆字节
```

#### 然后，定义该配置的映射模型

``` go
// 文件名：default.config.go

// server 服务基本配置结构
type server struct {
	RunMode         string              `mapstructure:"runMode"`
	Port            int		    `mapstructure:"port"`
	JWTSecret       string              `mapstructure:"jwtSecret"`
	JWTExpire       int		    `mapstructure:"jwtExpire"`
	PrefixUrl       string              `mapstructure:"PrefixUrl"`
	StaticRootPath  string              `mapstructure:"staticRootPath"`
	UploadImagePath string              `mapstructure:"uploadImagePath"`
	ImageFormats    []string            `mapstructure:"imageFormats"`
	UploadLimit     float64             `mapstructure:"uploadLimit"`
}
```
这里可以看到使用了注解标签`mapstructure`，
它可用于建立`配置属性`与`结构体成员属性`间的关联关系；

#### 最后，对配置进行读取

``` go
// 文件名：default.config.go

// ServerConf 服务基本配置
var ServerConf = &server{}

// Setup 生成服务配置
func Setup() {
        // 设置配置文件类型为 YAML
	viper.SetConfigType("YAML")
	// 读取配置文件内容
	data, err := ioutil.ReadFile("config/config.yaml")
	if err != nil {
		log.Fatalf("Read 'config.yaml' fail: %v\n", err)
	}
	// 配置内容解析
	viper.ReadConfig(bytes.NewBuffer(data))
	// 解析配置并赋值
	viper.UnmarshalKey("server", ServerConf)
}
```

* 配置文件见：[`config.yaml`](https://github.com/ErikJiang/market_monitor/blob/master/app/src/config/config.yaml)
* 配置解析代码见：[`conf.go`](https://github.com/ErikJiang/market_monitor/blob/master/app/src/extend/conf/conf.go)
