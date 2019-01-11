## 基于 JSON Web Token 的验证实现

本项目`jwt`基于[`jwt-go`](github.com/dgrijalva/jwt-go) 实现，详细源码见：[`jwt.go`](https://github.com/ErikJiang/market_monitor/blob/master/app/src/extend/jwt/jwt.go);

### 创建 Token
``` go
import "github.com/dgrijalva/jwt-go"

type JWT struct {
	JWTSecret []byte
}

// CustomClaims jwt信息
type CustomClaims struct {
	ID       uint   `json:"userId"`
	UserName string `json:"userName"`
	Email    string `json:"email"`
	jwt.StandardClaims
}

// CreateToken 生成 Token
func (j *JWT) CreateToken(claims CustomClaims) (string, error) {
	tokenClaims := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return tokenClaims.SignedString(j.JWTSecret)
}
```

### 解析 Token
``` go
var (
	// ErrTokenExpired 验证令牌失效
	ErrTokenExpired = errors.New("Token is expired")
	// ErrTokenNotValidYet 验证令牌未激活
	ErrTokenNotValidYet = errors.New("Token not active yet")
	// ErrTokenMalformed 验证并非属于令牌
	ErrTokenMalformed = errors.New("That's not even a token")
	// ErrTokenInvalid 验证为无效的令牌
	ErrTokenInvalid = errors.New("Couldn't handle this token")
)

// ParseToken 解析 Token
func (j *JWT) ParseToken(token string) (*CustomClaims, error) {
	tokenClaims, err := jwt.ParseWithClaims(token, &CustomClaims{}, func(token *jwt.Token) (interface{}, error) {
		return j.JWTSecret, nil
	})
	if err != nil {
		if ve, ok := err.(*jwt.ValidationError); ok {
			if ve.Errors&jwt.ValidationErrorMalformed != 0 {
				return nil, ErrTokenMalformed
			} else if ve.Errors&jwt.ValidationErrorExpired != 0 {
				return nil, ErrTokenExpired
			} else if ve.Errors&jwt.ValidationErrorNotValidYet != 0 {
				return nil, ErrTokenNotValidYet
			} else {
				return nil, ErrTokenInvalid
			}
		}
	}

	if claims, ok := tokenClaims.Claims.(*CustomClaims); ok && tokenClaims.Valid {
		return claims, nil
	}

	return nil, ErrTokenInvalid
}

```

### 认证中间件

这里代码中用到`redis`缓存方法，请结合项目代码阅读；

``` go
func JWTAuth() gin.HandlerFunc {
	return func(c *gin.Context) {

		// 获取 Authorization token 值
		token := c.Request.Header.Get("Authorization")
		if token == "" {
			// 获取不到 Authorization 报：请求未携带Token,无权访问
			utils.ResponseFormat(c, code.TokenNotFound, nil)
			c.Abort()
			return
		}

		// 获取到 Token, 解析token信息
		jwtInstance := jwt.NewJWT()
		claims, err := jwtInstance.ParseToken(token)
		if err != nil {
			// 未能正常解析 Token，则报：token认证失败
			utils.ResponseFormat(c, code.TokenInvalid, nil)
			c.Abort()
			return
		}

		// 获取缓存中的Token信息
		tokenCache, err := redis.Get("TOKEN:"+claims.Email)
		if err != nil {
			log.Error().Msgf("jwt auth redis get: %v", err.Error())
			utils.ResponseFormat(c, code.ServiceInsideError, nil)
			c.Abort()
			return
		}

		// 用户注销或token失效
		if tokenCache != token {
			log.Error().Msg("user signout or token invalid")
			utils.ResponseFormat(c, code.TokenInvalid, nil)
			c.Abort()
			return
		}
                // 用于透传token信息
		c.Set("claims", claims)
		c.Next()
	}
}
```

### 登录注销实现

见项目控制器层：[`auth.go`](https://github.com/ErikJiang/market_monitor/blob/master/app/src/controller/v1/auth.go)
