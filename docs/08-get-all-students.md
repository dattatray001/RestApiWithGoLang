# Commit 08: Get All Students (`22f803d`)

This commit implements the final core endpoint of the API: retrieving all student records. It demonstrates querying multiple database rows, cursor iteration, and slice building.

---

## 🛠️ Key Actions Taken
1. **Defined Slice Retrieval signature**: Declared `GetStudents() ([]types.Student, error)` in the `Storage` interface in `internal/storage/storage.go`.
2. **Added Collection Handler**: Implemented the `GetList` HTTP handler in `student.go`.
3. **Coded Database Rows Scanner**: Wrote a multi-row query `SELECT id, name, email, age FROM students` in `sqlite.go`.
4. **Structured Cursor Loop**: Iterated through the database results utilizing `rows.Next()` and dynamically appended items to a Go slice.
5. **Configured Router Endpoint**: Connected `GET /api/students` in `main.go`.

---

## 🔬 Technical Explanation

### 1. Multi-Row Database Queries
In `internal/storage/sqlite/sqlite.go`:
```go
func (s *Sqlite) GetStudents() ([]types.Student, error) {
    stmt, err := s.Db.Prepare("SELECT id, name, email, age FROM students")
    // ...
    rows, err := stmt.Query()
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var students []types.Student
    for rows.Next() {
        var student types.Student
        err := rows.Scan(&student.Id, &student.Name, &student.Email, &student.Age)
        if err != nil {
            return nil, err
        }
        students = append(students, student)
    }

    if err = rows.Err(); err != nil {
        return nil, err
    }

    return students, nil
}
```
* **`Query()`**: Sends the select statement to the database and returns a `*sql.Rows` pointer containing the database cursor.
* **`defer rows.Close()`**: Essential resource management. Database cursors keep connection resources open in the pool. Closing them ensures the connection can be recycled for other requests.
* **`rows.Next()`**: Moves the cursor to the next record in the database results. It returns `true` if a row is successfully retrieved, and `false` when iteration is complete or an error occurs.
* **Slice Instantiation**: `var students []types.Student` instantiates a `nil` slice. If there are no students in the database, it returns `nil` (which marshals as `null` in JSON). If you prefer returning an empty array `[]` in JSON instead of `null`, you should initialize it as `students := make([]types.Student, 0)`.
* **`rows.Err()`**: Always check for errors *after* the `rows.Next()` loop. If a network interruption occurs midway through streaming rows from the database, `rows.Next()` will return `false`, stopping the loop. Checking `rows.Err()` ensures you detect if the loop terminated early due to a connection failure.

---

## 💡 Learning & Revision Tips
* **Memory Management with Slices**: `append` automatically handles resizing the slice capacity under the hood. If you expect a very large number of records, you can optimize memory allocation using `make([]types.Student, 0, expectedCapacity)` to prevent repetitive memory re-allocation as the slice grows.
* **Complete System Flow Architecture**:
  ```mermaid
  sequenceDiagram
      Client->>main.go (Router): HTTP GET /api/students
      main.go (Router)->>student.go (Handler): Invoke GetList()
      student.go (Handler)->>storage.go (Interface): GetStudents()
      storage.go (Interface)->>sqlite.go (Implementation): SQLite SELECT Query
      sqlite.go (Implementation)-->>student.go (Handler): Return Slice []Student, error
      student.go (Handler)->>response.go (Helper): WriteJson()
      response.go (Helper)-->>Client: JSON Response Body
  ```
