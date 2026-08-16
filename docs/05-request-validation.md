# Commit 05: Request Validation (`78ab760`)

This commit implements the foundation of the student API routes, defining the data structures (`types.Student`), request parsing (JSON stream decoding), input validation, and unified JSON response wrappers.

---

## 🛠️ Key Actions Taken
1. **Defined Data Models**: Created `internal/types/types.go` containing the core `Student` data model.
2. **Created Handler Package**: Isolated HTTP handlers inside `internal/http/handlers/student/student.go`.
3. **Structured JSON Output Helpers**: Created `internal/utils/response/response.go` with standard functions to write JSON payloads.
4. **Integrated `go-playground/validator`**: Leveraged validator tags to ensure incoming student payloads contain valid, non-empty fields (`name`, `email`, `age`).
5. **Decoded Requests**: Implemented request body decoding using streaming JSON decoders with EOF protection.

---

## 🔬 Technical Explanation

### 1. Data Models and Validation Tags
```go
type Student struct {
    Id    int64  `json:"id"`
    Name  string `json:"name" validate:"required"`
    Email string `json:"email" validate:"required"`
    Age   int    `json:"age" validate:"required"`
}
```
* **Struct Tagging**: 
  * `json:"name"`: Controls how the field is serialized and deserialized when interfacing with JSON formats.
  * `validate:"required"`: Read by the validator library during runtime to ensure values are not their zero-value (empty string, 0, etc.).

### 2. JSON Decoding: Stream vs. Unmarshal
Inside the handler [student.go](file:///d:/student_api/internal/http/handlers/student/student.go):
```go
err := json.NewDecoder(r.Body).Decode(&student)
```
* **Why `NewDecoder`?**:
  * `json.Unmarshal(data []byte, v interface{})` requires loading the entire request body into a byte slice (`[]byte`) in memory first.
  * `json.NewDecoder(r.Body).Decode(&student)` reads directly from the incoming HTTP TCP network connection stream (`io.Reader`), saving memory and processing time.
* **Empty Body Handling**: If a user sends an empty request, the stream returns an immediate `io.EOF` (End of File) error. We trap this specifically to provide a clean message:
  ```go
  if errors.Is(err, io.EOF) {
      response.WriteJson(w, http.StatusBadRequest, response.GeneralError(fmt.Errorf("empty body")))
      return
  }
  ```

### 3. Request Validation Mechanics
```go
if err := validator.New().Struct(student); err != nil {
    validateErrs := err.(validator.ValidationErrors)
    response.WriteJson(w, http.StatusBadRequest, response.ValidationError(validateErrs))
    return
}
```
* **Reflective Inspection**: The validator uses Go reflection (`reflect` package) to examine the struct tags of the variable passed to it.
* **Type Assertion**: If validation fails, `err` is returned. We use Go type assertion `err.(validator.ValidationErrors)` to convert it to a slice of individual validation errors, which we map to user-friendly messages:
  ```go
  func ValidationError(errs validator.ValidationErrors) Response {
      var errMsgs []string
      for _, err := range errs {
          switch err.ActualTag() {
          case "required":
              errMsgs = append(errMsgs, fmt.Sprintf("field %s is required field", err.Field()))
          // custom tags can be mapped here
          }
      }
      return Response{Status: StatusError, Error: strings.Join(errMsgs, ", ")}
  }
  ```

### 4. Writing JSON Responses
```go
func WriteJson(w http.ResponseWriter, status int, data interface{}) error {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    return json.NewEncoder(w).Encode(data)
}
```
* **Content-Type**: Telling the browser/client to parse the incoming response as JSON.
* **Write Header Order**: Always call `w.Header().Set(...)` before calling `w.WriteHeader(status)`. Calling `w.WriteHeader(...)` immediately flushes the headers to the TCP connection; headers set after that are ignored.

---

## 💡 Learning & Revision Tips
* **Why validate on the server?**
  Client-side validation is easily bypassed. Server-side validation acts as the definitive gatekeeper to protect database integrity.
* **Go interfaces**: The `response.WriteJson` function accepts `data interface{}` (or `any` in modern Go). This allows the helper to receive any data type (maps, structs, lists, strings) and automatically marshal it into valid JSON.
* **Validator Instances**: Creating a new validator instance with `validator.New()` on every request is inefficient. In production, a singleton instance of the validator should be shared across handlers.
