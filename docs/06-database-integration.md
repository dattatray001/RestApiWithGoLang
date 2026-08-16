# Commit 06: Database Integration (`3457268`)

This commit integrates database storage, decoupling the HTTP handler layer from the SQLite engine using a Go interface. It also implements the student creation record flow.

---

## 🛠️ Key Actions Taken
1. **Designed Storage Interface**: Created `internal/storage/storage.go` defining the contract `Storage` for database operations.
2. **Setup SQLite Connection Handler**: Created `internal/storage/sqlite/sqlite.go` using a pure Go SQLite driver (`modernc.org/sqlite`).
3. **Engine-Level Table Setup**: Executed migrations to create the `students` table if it does not exist.
4. **Secured Queries via Prepared Statements**: Used SQL parameterization (`?` placeholders) and resource cleanups (`defer stmt.Close()`).
5. **Passed Interface to Handlers**: Updated handlers to receive `storage.Storage` instead of hardcoding database details.

---

## 🔬 Technical Explanation

### 1. Interface Segregation & Decoupling
To prevent handlers from depending directly on SQLite, we use a Go interface:
```go
package storage

type Storage interface {
    CreateStudent(name string, email string, age int) (int64, error)
}
```
* **Dependency Injection (DI)**: In [main.go](file:///d:/student_api/cmd/student-api/main.go), we open the SQLite database, yielding a `*sqlite.Sqlite` pointer struct. Because this struct implements the `CreateStudent` signature, we can pass it directly to `student.New(storage)`.
* **Mocking & Testing**: If we want to unit test the handler without creating a real database file, we can write a mock struct that implements `storage.Storage` and pass it to the handler.

### 2. SQLite: Pure Go vs. CGO
```go
import (
    "database/sql"
    _ "modernc.org/sqlite"
)
```
* **The Blank Import (`_`)**: Tells the Go compiler to import the package solely for its side effects (its `init()` function). The driver registers itself with Go's standard `database/sql` registry (using `sql.Register("sqlite", ...)`).
* **Pure Go (`modernc.org/sqlite`)**: Unlike the traditional `github.com/mattn/go-sqlite3` driver, `modernc.org/sqlite` is compiled into pure Go. It does not require CGO. This makes compile times faster and allows you to easily cross-compile the binary to other operating systems (e.g. compiling for Linux on a Windows developer machine) without needing GCC installed.

### 3. Connection and Table Setup
```go
db, err := sql.Open("sqlite", cfg.StoragePath)
```
* **Lazy Connection**: `sql.Open` does not verify the connection immediately. It just configures the database connection pool. The database file is created on-disk if it doesn't exist.
* **Schema Initialization**: We run a raw SQL query to guarantee the table exists before processing requests:
  ```go
  _, err = db.Exec(`CREATE TABLE IF NOT EXISTS students (...)`)
  ```

### 4. Prepared Statements & Resource Lifecycles
To insert data safely, the engine uses **Prepared Statements**:
```go
func (s *Sqlite) CreateStudent(name string, email string, age int) (int64, error) {
    stmt, err := s.Db.Prepare("INSERT INTO students (name, email, age) VALUES (?, ?, ?)")
    if err != nil {
        return 0, err
    }
    defer stmt.Close()

    result, err := stmt.Exec(name, email, age)
    if err != nil {
        return 0, err
    }

    lastId, err := result.LastInsertId()
    return lastId, err
}
```
* **SQL Injection Prevention**: Using `Db.Prepare` with placeholders (`?`) sends the query outline to the database engine first. The variables are sent separately and escaped by the driver, preventing attackers from injecting malicious SQL commands via fields like name or email.
* **`defer stmt.Close()`**: Prepared statements allocate resources in the database engine memory. `defer stmt.Close()` guarantees that this memory is freed when the function returns, preventing database file lock leaks.
* **`LastInsertId()`**: The SQLite driver returns the auto-incremented primary key (`id`) of the inserted row.

---

## 💡 Learning & Revision Tips
* **Checking DB contents**: You can open the sqlite database from your terminal using sqlite CLI:
  ```bash
  sqlite3 storage/storage.db "SELECT * FROM students;"
  ```
* **`defer` Execution**: Keep in mind that `defer` statements execute in **LIFO** (Last In, First Out) order at the very end of the wrapping function, right before values are returned to the caller.
