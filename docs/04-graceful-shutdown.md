# Commit 04: Graceful Shutdown (`c0bf48b`)

This commit introduces **Graceful Shutdown** mechanics, ensuring that when the application receives termination signals, it finishes processing active requests and releases system database locks before exiting.

---

## 🛠️ Key Actions Taken
1. **Moved Server Startup to Goroutine**: Prevented the main runtime loop from blocking on `server.ListenAndServe()` by starting it in a concurrent thread of execution.
2. **Created Signal Channel**: Initialized a channel to listen for system-level kill signals.
3. **Registered OS Signal Listeners**: Used `signal.Notify` to register interceptors for `SIGINT` (Ctrl+C), `SIGTERM` (standard kill), and `os.Interrupt`.
4. **Added Graceful Shutdown Execution**: Implemented `server.Shutdown` wrapped in a 5-second deadline context.

---

## 🔬 Technical Explanation

### 1. Concurrent Server Startup (Goroutines)
In Go, calling `server.ListenAndServe()` blocks the execution flow. To allow other code to execute alongside the server, it must run in a separate execution stack:
```go
go func() {
    err := server.ListenAndServe()
    if err != nil && err != http.ErrServerClosed {
        log.Fatal("failed to start server")
    }
}()
```
* **`go` Keyword**: Initiates a new **Goroutine**—a lightweight thread managed by the Go runtime scheduler.
* **Error Handling**: When `server.Shutdown` is called, `ListenAndServe` immediately returns `http.ErrServerClosed`. This error is normal and indicates a successful shutdown, so we ignore it during checks.

### 2. Signal Trapping (Channels & `os/signal`)
Operating Systems signal running processes when they are about to be shut down.
```go
done := make(chan os.Signal, 1)
signal.Notify(done, os.Interrupt, syscall.SIGINT, syscall.SIGTERM)
```
* **Channels (`chan`)**: Synchronization pipes in Go that allow goroutines to share memory by communicating.
* **Buffered Channel**: `make(chan os.Signal, 1)` allocates a buffer size of 1. This prevents the signal notifier package from blocking if the main routine isn't ready to receive.
* **`signal.Notify`**: Listens for the specified OS signals and forwards them into the `done` channel.
* **Blocking Queue (`<-done`)**: The code `<-done` tells Go to suspend the main goroutine until a value arrives in the `done` channel.

### 3. Graceful Shutdown Flow
Once a signal releases the channel block:
```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

if err := server.Shutdown(ctx); err != nil {
    slog.Error("failed to shutdown server", slog.String("error", err.Error()))
}
```
* **`server.Shutdown()`**:
  1. Closes all open listeners immediately.
  2. Closes all idle connections.
  3. Waits indefinitely (or until the Context timeout) for active requests to finish processing.
* **Context Timeout (`context.WithTimeout`)**: Standard practice to prevent the server from hanging indefinitely if a client request gets stuck. Here, we grant the server 5 seconds to wrap up operations. If the timeout is reached, the context expires, and the program exits immediately.
* **`defer cancel()`**: Reclaims resources associated with the context to prevent memory leaks.

---

## 💡 Learning & Revision Tips
* **Why is Graceful Shutdown important?**
  * Prevents data corruption: In-progress database writes have time to complete.
  * User Experience: Users who clicked "submit" right before a redeployment won't get a connection reset error.
  * Load Balancers: Active connections are closed cleanly, signaling upstream gateways (like Nginx) to route new traffic elsewhere.
* **Test it**: Run the application and press `Ctrl+C`. You will see structured logging indicating the server is shutting down and then exiting successfully.
