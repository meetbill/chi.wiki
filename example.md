> * custom-handler - (自定义 handler)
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

# helloworld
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
> http.ListenAndServe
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
> log
```
2023/10/14 21:38:20 [xxx/U6SRolBg6c-000001] "GET http://127.0.0.1:3333/ HTTP/1.1" from 127.0.0.1:12644 - 200 11B in 11.747µs
2023/10/14 21:38:22 [xxx/U6SRolBg6c-000002] "GET http://127.0.0.1:3333/ HTTP/1.1" from 127.0.0.1:12649 - 200 11B in 7.12µs
```
