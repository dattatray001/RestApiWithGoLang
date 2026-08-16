# Commit 07: Get Student by ID (`113e1e9`)

This commit implements the feature to retrieve a single student's details by their database primary ID. It showcases dynamic URL path parameters, type conversion, and single-row database queries.

---

## 🛠️ Key Actions Taken
1. **Added Interface Definition**: Declared `GetStudentById(id int64)` inside the `Storage` interface in `internal/storage/storage.go`.
2. **Setup Route Parameter Mapping**: Registered `GET /api/students/{id}` in the HTTP ServeMux inside `main.go`.
3. **Implemented Path Parser**: Created the handler `GetById` in `student.go` to extract and validate the dynamic `{id}` parameter.
4. **Coded Database Retrieval Query**: Wrote a prepared query `SELECT id, name, email, age FROM students WHERE id = ?` returning a single row.
5. **Configured No-Result Traps**: Structured the database code to handle `sql.ErrNoRows` errors explicitly.

---

## 🔬 Technical Explanation

### 1. Dynamic Path Matching (Go 1.22+)
```go
router.HandleFunc("GET /api/students/{id}", student.GetById(storage))
```
* **Wildcards**: The `{id}` segment acts as a wildcard parameter. The standard router matches any request fitting this pattern (e.g. `/api/students/15` or `/api/students/abc`) and routes it to `GetById`.

### 2. Path Parameter Extraction & Validation
Inside `student.go`:
```go
id := r.PathValue("id")
intId, err := strconv.ParseInt(id, 10, 64)
if err != nil {
    response.WriteJson(w, http.StatusBadRequest, response.GeneralError(err))
    return
}
```
* **`r.PathValue`**: Returns the raw string value of the matching wildcard.
* **`strconv.ParseInt`**: Since routing variables are extracted as strings, we convert them to numerical representation.
  * Arguments: `id` (the string), `10` (decimal base), `64` (size in bits).
  * If the user calls `/api/students/abc`, parsing fails, returning a `400 Bad Request` to the client.

### 3. Single-Row Database Scanning
In `internal/storage/sqlite/sqlite.go`:
```go
func (s *Sqlite) GetStudentById(id int64) (types.Student, error) {
    stmt, err := s.Db.Prepare("SELECT id, name, email, age FROM students WHERE id = ? LIMIT 1")
    // ...
    var student types.Student
    err = stmt.QueryRow(id).Scan(&student.Id, &student.Name, &student.Email, &student.Age)
    if err != nil {
        if err == sql.ErrNoRows {
            return types.Student{}, fmt.Errorf("no student found with id %d", id)
        }
        return types.Student{}, fmt.Errorf("query error: %w", err)
    }
    return student, nil
}
```
* **`QueryRow()` vs `Query()`**:
  * `Query()` is used for queries that return multiple rows (returns `*sql.Rows`).
  * `QueryRow()` is optimized for fetching exactly one row (returns `*sql.Row`). It defers reading until `.Scan(...)` is invoked.
* **`Scan()`**: Binds values in order of the SQL columns query into pointers of Go variables.
* **`sql.ErrNoRows`**: If the query returns 0 rows, `.Scan()` returns this special error. We check for it explicitly to differentiate between a "404 Not Found" condition and a connection error.
* **`%w` Formatting verb**: Wraps the original database driver error inside our custom error, preserving the error stack for debugging.

---

## 💡 Learning & Revision Tips
* **Checking Errors**: Always check `err == sql.ErrNoRows` when querying single rows in Go. If you ignore this check, the database engine will not tell you if the record was missing, and the variables will remain initialized to their zero-values (empty string, 0 ID).
* **Router specificity**: In Go's router, exact path matches (like `/api/students/health`) take priority over wildcard paths (like `/api/students/{id}`). This prevents wildcards from overriding other static routes.
