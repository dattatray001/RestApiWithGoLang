# Commit 03: Server and Router Setup (`c581918`)

This commit transitions the application from a console program into a listening network service. It sets up an HTTP multiplexer (router), instantiates a web server, and adds a simple health check route.

---

## 🛠️ Key Actions Taken
1. **Configured Configuration Injection**: Injected configuration settings using `config.MustLoad()`.
2. **Initialized Route Multiplexer**: Replaced print statements with `http.NewServeMux()`.
3. **Declared Basic Health Check Handler**: Registered a inline closure handler on `GET /health` to write status messages.
4. **Instantiated `http.Server`**: Set address endpoints and registered routers on the HTTP server struct.
5. **Started Listening Network Loop**: Called `server.ListenAndServe()` to bind to local ports and wait for requests.

---

## 🔬 Technical Explanation

### 1. HTTP Multiplexer (`http.ServeMux`)
An HTTP Multiplexer (or Mux) matches incoming HTTP requests against a list of registered paths and calls the associated handler.
```go
router := http.NewServeMux()
router.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("welcome to the student api"))
})
```
* **Go 1.22+ Routing**: Starting in Go 1.22, the standard library `net/http` package supports method matching (e.g. `GET `, `POST ` prefixes) and dynamic path wildcard parameters (e.g. `/api/students/{id}`) inside the routing expression. This eliminates the need for third-party routers like `gorilla/mux` or `go-chi` for basic applications.
* **`http.ResponseWriter`**: An interface used by HTTP handlers to construct and write HTTP responses. Any call to `w.Write(...)` writes bytes directly to the underlying TCP connection stream.
* **`*http.Request`**: A pointer representing the incoming HTTP request payload, headers, metadata, query params, and body.

### 2. HTTP Server Instantiation
Rather than calling the package-level `http.ListenAndServe(addr, handler)`, the commit directly creates an `http.Server` struct:
```go
server := http.Server{
    Addr:    cfg.Addr,
    Handler: router,
}
server.ListenAndServe()
```
* **Custom Configurations**: Using the `http.Server` struct allows you to customize operational timeouts (e.g. `ReadTimeout`, `WriteTimeout`, `IdleTimeout`) which are vital for securing production web servers from resource starvation attacks (like Slowloris).
* **Blocking Loop**: `server.ListenAndServe()` is a blocking call. It opens a TCP socket listener on the port specified in `Addr` and spins up a separate goroutine for each incoming TCP connection, handling concurrent request dispatching out-of-the-box.

---

## 💡 Learning & Revision Tips
* **Handler Signature**: The standard handler type is `http.HandlerFunc`, defined as `func(ResponseWriter, *Request)`. You can turn any ordinary function matching this signature into an `http.Handler` using the type conversion `http.HandlerFunc(myFunc)`.
* **Testing Connections**: When running locally, you can send requests to verify the endpoint is responsive:
  ```bash
  curl http://localhost:8082/health
  ```
