## 构建RESTful服务

## 更好的 Router
```go
func Hello(w http.ResponseWriter, r *http.Request, ps Httprouter.Params) {
  fmt.Fprintf(w, "hello, %s!\n",ps.ByName("name"))
}

func main() {
  router := httprouter.New()
  router.GET("/", Index)
  router.GET("/hello/:name", hello)

  log.Fatal(http.ListenAndServe(":8080"),router)
}
```