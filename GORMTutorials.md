### 数据库 ORM 的基本使用

本项目使用[`gorm`](https://github.com/jinzhu/gorm)作为ORM对`MySQL`数据库进行操作

* [GORM 详细文档](http://gorm.io/zh_CN/docs/)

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

想了解具体详细的注解标签说明，可查看文档 [`struct-tags`](http://gorm.io/docs/models.html#Struct-tags) 一节；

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
# 1. 创建
user := User{UserName: "Test", Password: "13579", Email: "test@demo.com"}
DB.Create(&user)

# 2. 查询
// 通过主键顺序查询第一条记录
db.First(&user)
// 通过名称条件进行查询
db.Where("name = ?", "jinzhu").First(&user)

// 过去一条记录，没有特定的排序要求
db.Take(&user)

// 获取主键顺序最后一条记录
db.Last(&user)

// 获取所有的记录
db.Find(&users)
// 不等条件查询
db.Where("name <> ?", "jinzhu").Find(&users)
// IN 条件查询
db.Where("name in (?)", []string{"jinzhu", "jinzhu 2"}).Find(&users)
// LIKE 模糊匹配条件查询
db.Where("name LIKE ?", "%jin%").Find(&users)
// AND 条件查询
db.Where("name = ? AND age >= ?", "jinzhu", "22").Find(&users)

// 获取主键为10的记录
db.First(&user, 10)

# 3. 更新
// 更新单个属性
db.Model(&user).Update("name", "hello")
//// UPDATE users SET name='hello', updated_at='2013-11-17 21:34:10' WHERE id=111;

// 结合查询条件更新单个属性
db.Model(&user).Where("active = ?", true).Update("name", "hello")
//// UPDATE users SET name='hello', updated_at='2013-11-17 21:34:10' WHERE id=111 AND active=true;

// 使用 map 更新单个属性
db.Model(&user).Updates(map[string]interface{}{"name": "hello", "age": 18, "actived": false})

# 4. 删除
// 按照条件批量删除
db.Where("email LIKE ?", "%jinzhu%").Delete(Email{})
db.Delete(Email{}, "email LIKE ?", "%jinzhu%")

// 软删除，仅仅更新 deleted_at 字段
db.Where("age = ?", 20).Delete(&User{})
//// UPDATE users SET deleted_at="2013-10-29 10:23" WHERE age = 20;

// 物理删除
db.Unscoped().Delete(&order)
//// DELETE FROM orders WHERE id=10;
```
