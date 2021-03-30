## http 服务框架选择
echo 基于其[官网](https://echo.labstack.com/guide/)介绍号称是 Golang web 框架界速度最快的框架。但是在实际的工程中, 这点速度上的差异，相比于一次数据库通信，一次第三方通信真的是小巫见大巫，所以笔者认为选择一个 web 框架允许速度不应该成为选型考虑的主要方面。一个框架是否存在致命的缺陷？是否符合业务的需求？是否能够提高开发效率以及是否符合开发者的个人的喜好？反而是比较重要的。  
笔者使用过 Golang web 开发框架有大名鼎鼎的 [gin](https://gin-gonic.com/docs/)； 轻量级高性能的路由框架[httprouter](https://github.com/julienschmidt/httprouter), gin 的路由模块就是集成了 httprouter 这也是一个 http 服务框架的核心；以及本文将采用的 [echo](https://echo.labstack.com/guide/)。  
从功能丰富性和生态的成熟度来说 gin 要优于 echo, 从轻量级和学习曲线上来说 httprouter 也优于 echo。但是，echo 的错误处理方式更符合 Golang 的开发模式，毕竟 Golang 丑陋的错误处理方式，为众多开发者诟病。

下面**例1**就是摘抄于 echo 官网的一段代码，在 handler 函数中，我们可以直接 return error 对象，这是不是Golang 中最常见的错误处理方式，直接向外抛出错误。
```golang
package main

import (
    "net/http"	
    "github.com/labstack/echo/v4"
)
func main() {
    e := echo.New()
    e.GET("/", func(c echo.Context) error {
        return c.String(http.StatusOK, "Hello, World!")
    })
    e.Logger.Fatal(e.Start(":1323"))
}
```
**例1**

而 gin 就需要开发者在 handler 函数中不能直接抛出错误，需要在函数中处理错误逻辑了，例如：例2。
```golang
package main

import "github.com/gin-gonic/gin"
func main() {
    r := gin.Default()
    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{
            "message": "pong",
        })
    })
    r.Run() // listen and serve on 0.0.0.0:8080 (for windows "localhost:8080")
}
```
**例2**
