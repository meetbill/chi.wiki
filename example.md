> * custom-handler - （自定义 handler）
> * custom-method - Add a custom HTTP method
> * fileserver - Easily serve static files
> * graceful - Graceful context signaling and server shutdown
> * hello-world - Hello World!
> * limits - Timeouts and Throttling
> * logging - Easy structured logging for any backend
> * rest - REST APIs made easy, productive and maintainable
> * router-walk - Print to stdout a router's routes
> * todos-resource - Struct routers/handlers, an example of another code layout style
>   * PUT/POST/DELETE method 需要大写
> * versions - Demo of chi/render subpkg


<!-- vim-markdown-toc GFM -->

* [1 helloworld](#1-helloworld)
    * [1.1 代码](#11-代码)
    * [1.2 代码解读](#12-代码解读)
        * [1.2.1 http.ListenAndServe](#121-httplistenandserve)
        * [1.2.2 原生 http.Handler](#122-原生-httphandler)
        * [1.2.3 ResponseWriter](#123-responsewriter)
        * [1.2.4 fmt.Fprintf](#124-fmtfprintf)
    * [1.3 net/http 例子](#13-nethttp-例子)
        * [1.3.1 log](#131-log)

<!-- vim-markdown-toc -->

# 1 helloworld
## 1.1 代码
```
package main

import (
	"net/http"

	"github.com/go-chi/chi/v5"
	"github.com/go-chi/chi/v5/middleware"
)

func main() {
	r := chi.NewRouter()
	r.Use(middleware.RequestID)
	r.Use(middleware.Logger)
	r.Use(middleware.Recoverer)

	r.Get("/", func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte("hello world"))
	})

	http.ListenAndServe(":3333", r)
}
```

> log
```
2023/10/14 21:38:20 [xxx/U6SRolBg6c-000001] "GET http://127.0.0.1:3333/ HTTP/1.1" from 127.0.0.1:12644 - 200 11B in 11.747µs
2023/10/14 21:38:22 [xxx/U6SRolBg6c-000002] "GET http://127.0.0.1:3333/ HTTP/1.1" from 127.0.0.1:12649 - 200 11B in 7.12µs
```
## 1.2 代码解读
### 1.2.1 http.ListenAndServe
```
// ListenAndServe listens on the TCP network address addr and then calls
// Serve with handler to handle requests on incoming connections.
// Accepted connections are configured to enable TCP keep-alives.
//
// The handler is typically nil, in which case the DefaultServeMux is used.
//
// ListenAndServe always returns a non-nil error.
func ListenAndServe(addr string, handler Handler) error {
 server := &Server{Addr: addr, Handler: handler}
 return server.ListenAndServe()
}
```
### 1.2.2 原生 http.Handler
先来了解一下 http.Handler （处理器），
```
type Handler interface {
 ServeHTTP(ResponseWriter, *Request)
}
```
它被定义为一个拥有 ServeHTTP 方法的接口，也就是说任何类型，只要实现了 ServeHTTP 方法，就实现了 http.Handler 接口。

ServeHTTP 方法会读取 *Request 信息，并且向 ResponseWriter 写入 header 与 body 内容。

### 1.2.3 ResponseWriter
ResponseWriter 接口被 HTTP 处理程序用来构建一个 HTTP 响应。它提供了三个函数来设置响应参数

> * Header - 用于编写响应头
> * Write([]byte) - 用于写入响应的正文
> * WriteHeader(statusCode int) - 用于写入 http 状态码

> 设置 http 状态码
```
func redirect(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("location", "https://www.baidu.com")
    w.WriteHeader(302)
}
```
> 设置返回值
```
func JSONExample(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    post := &post{
        User:    "mc",
        Threads: []string{"first", "second", "third", "fourth", "fifth"},
    }
    json, err := json2.Marshal(post)
    if err != nil {
        return
    }
    w.Write(json)
}
```

### 1.2.4 fmt.Fprintf

```
func Fprintf(w io.Writer, format string, a ...interface{}) (n int, err error)
```
fmt.Fprintf() 依据指定的格式向第一个参数内写入字符串，第一参数必须实现了 io.Writer 接口。

Fprintf() 能够写入任何类型，只要其实现了 Write 方法，包括 os.Stdout,文件（例如 os.File），管道，网络连接，通道等等。


## 1.3 net/http 例子
```
package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/", indexHandler)
	http.HandleFunc("/hello", helloHandler)
	log.Fatal(http.ListenAndServe(":9999", nil))
}

// handler echoes r.URL.Path
func indexHandler(w http.ResponseWriter, req *http.Request) {
	fmt.Fprintf(w, "URL.Path = %q\n", req.URL.Path)
}

// handler echoes r.URL.Header
func helloHandler(w http.ResponseWriter, req *http.Request) {
	for k, v := range req.Header {
		fmt.Fprintf(w, "Header[%q] = %q\n", k, v)
	}
}
```
> output
```
$ curl http://localhost:9999/
URL.Path = "/"
$ curl http://localhost:9999/hello
Header["Accept"] = ["*/*"]
Header["User-Agent"] = ["curl/7.54.0"]
```

### 1.3.1 log

log 提供了三组函数：

* Print/Printf/Println：正常输出日志；
* Panic/Panicf/Panicln：输出日志后，以拼装好的字符串为参数调用 panic；
* Fatal/Fatalf/Fatalln：输出日志后，调用 os.Exit(1)退出程序。

命名比较容易辨别，带 f 后缀的有格式化功能，带 ln 后缀的会在日志后增加一个换行符。