# Student API

A lightweight, high-performance REST API for managing student records. Built using Go, SQLite (CGO-free), standard `net/http` router, and structured JSON utilities.

---

## 📂 Project Structure

```text
student-api/
├── cmd/
│   └── student-api/
│       └── main.go                  # Application entry point & graceful shutdown
├── config/
│   └── local.yml                # Configuration values (yaml)
├── docs/
│   ├── README.md                # Commit-by-commit learning guide index
│   └── *.md                     # Technical breakdown per commit
├── internal/
│   ├── config/
│   │   └── config.go            # Configuration structure & loader
│   ├── http/
│   │   └── handlers/
│   │       └── student/
│   │           └── student.go   # Route handlers (Health, New, GetById, GetList)
│   ├── storage/
│   │   ├── sqlite/
│   │   │   └── sqlite.go        # SQLite storage implementation (prepared queries)
│   │   └── storage.go           # Storage interface definition
│   ├── types/
│   │   └── types.go             # Data structures & validation tagging
│   └── utils/
│       └── response/
│           └── response.go      # JSON response formatters
├── storage/
│   └── storage.db               # SQLite database file
├── go.mod                       # Go module dependencies
├── init.text                    # Quick-start installation commands reference
└── student-api.postman_collection.json  # Postman test suite collection
```

---

## 🛠️ Technology Stack & Libraries

* **Core**: Go (1.26+) utilizing standard library `net/http` for network servers and multiplexer routing (incorporating Go 1.22+ routing upgrades).
* **Database**: SQLite database using [modernc.org/sqlite](https://modernc.org/sqlite) (a CGO-free, pure Go SQLite driver facilitating easy cross-compiling).
* **Configuration**: Config management via [github.com/ilyakaznacheev/cleanenv](https://github.com/ilyakaznacheev/cleanenv) (mapping files & environment variables directly to Go structs).
* **Validation**: Request input validation using [github.com/go-playground/validator/v10](https://github.com/go-playground/validator/v10).

---

## 🚀 Getting Started

### 📦 1. Installation
Install all Go dependencies:
```bash
go mod tidy
```

### 🏃 2. Run the Application
Start the server locally by passing the path of the configuration YAML file:
```bash
go run cmd/student-api/main.go -config config/local.yml
```

Once running, the server listens at `http://localhost:8082`.

---

## 🛣️ API Endpoints

| Method | Endpoint | Description | Sample Payload / Params |
| :--- | :--- | :--- | :--- |
| **GET** | `/health` | Verify if the API server is healthy | None |
| **POST** | `/api/students` | Create a new student record | `{"name": "John Doe", "email": "john@example.com", "age": 20}` |
| **GET** | `/api/students/{id}` | Fetch a student by primary database ID | ID (e.g. `/api/students/1`) |
| **GET** | `/api/students` | Fetch a list of all registered students | None |

---

## 📬 Postman Test Suite
You can import the Postman collection to test the endpoints locally:
* **Collection File**: [student-api.postman_collection.json](file:///d:/student_api/student-api.postman_collection.json)

---

## 📚 Study & Revision Guides (Developer Logs)
For educational and revision purposes, a step-by-step breakdown explaining **how** each component was built is documented in the [docs/README.md](file:///d:/student_api/docs/README.md) directory.

### 🗺️ Learning Roadmap
1. **[Commit 01: Initial Setup](file:///d:/student_api/docs/01-init-commit.md)**: Go module initialization, basic `/cmd` folder structure, and project configuration.
2. **[Commit 02: Config & Env Loader](file:///d:/student_api/docs/02-config-and-env-loading.md)**: Mapping configs to Go structs, using YAML flags, and the Go `Must` idiom.
3. **[Commit 03: Server & Multiplexer Setup](file:///d:/student_api/docs/03-server-and-router-setup.md)**: HTTP listening, standard ServeMux router, and `http.HandlerFunc` design patterns.
4. **[Commit 04: Graceful Shutdown](file:///d:/student_api/docs/04-graceful-shutdown.md)**: Running non-blocking goroutines, channels buffering, OS signal interception, and shutdown context timeout.
5. **[Commit 05: Request Validation](file:///d:/student_api/docs/05-request-validation.md)**: Decoding bodies with JSON streams (`io.Reader`), reflection-based struct validations, and error formatting response structures.
6. **[Commit 06: Database Integration](file:///d:/student_api/docs/06-database-integration.md)**: Interface decoupling, CGO-free drivers, sql prepared statements, and resource management (`defer`).
7. **[Commit 07: Single Record Query (Get By ID)](file:///d:/student_api/docs/07-get-student-by-id.md)**: URL wildcards, type string parsing (`strconv`), single-row queries (`QueryRow`), and `sql.ErrNoRows` handling.
8. **[Commit 08: Multi-Record Query (Get List)](file:///d:/student_api/docs/08-get-all-students.md)**: Query cursors loop (`rows.Next`), post-loop error validation (`rows.Err`), memory layout slice growth, and full lifecycle execution flowchart.
