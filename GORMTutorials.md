### 数据库 ORM 的使用

本项目使用[`gorm`](https://github.com/jinzhu/gorm)作为ORM对`MySQL`数据库进行操作

#### 创建数据库连接

``` go
// DB 当前数据库连接
var DB *gorm.DB

// Setup MySQL 数据库配置
func Setup() {
	var err error
        // 数据库连接参数设置如 用户名、密码、IP地址、端口、数据库名等
	DB, err = gorm.Open(
		config.DBConf.DBType,
		fmt.Sprintf("%s:%s@tcp(%s)/%s?charset=utf8&parseTime=True&loc=Local",
			config.DBConf.User,
			config.DBConf.Password,
			config.DBConf.Host+":"+strconv.Itoa(config.DBConf.Port),
			config.DBConf.DBName,
		),
	)
	if err != nil {
		fmt.Printf("mysql connect error %v", err)
	}

	if DB.Error != nil {
		fmt.Printf("database error %v", DB.Error)
	}
        // 定义数据库下表命名规则， 表前缀添加
	gorm.DefaultTableNameHandler = func(db *gorm.DB, defaultTableName string) string {
		return config.DBConf.TablePrefix + defaultTableName
	}
	// 允许调试打印SQL语句
	DB.LogMode(config.DBConf.Debug)
	DB.SingularTable(true)
        // 连接数设置
	DB.DB().SetMaxIdleConns(10)
	DB.DB().SetMaxOpenConns(100)
	// migrate 数据迁移，表自动构建
	DB.Set(
		"grom:table_options",
		"ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_general_ci",
	).AutoMigrate(&User{}, &Task{})
	DB.Model(&User{}).AddUniqueIndex("uk_email", "email")
}
```

#### 创建表模型
gorm 中使用结构体加字段注解的方式定义数据库表模型；

想了解具体详细的注解标签说明，可查看文档[struct-tags](http://gorm.io/docs/models.html#Struct-tags)一节；

``` go
type User struct {
	gorm.Model
	UserName	string	`gorm:"column:name;type:varchar(100);unique_index;default:null"`
	Password	string	`gorm:"column:password;type:varchar(100);default:null"`
	Email		string	`gorm:"column:email;type:varchar(100);unique_index;default:null"`
	Avatar		string	`gorm:"column:avatar;type:varchar(100);default:null"`
	Status		string	`sql:"type:ENUM('ENABLE', 'DISABLE')"`
}
```

#### 基本 CRUD 操作

``` go

```
