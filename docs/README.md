# 📚 Student API - Commit History Learning Guide

Welcome to the technical revision and learning documentation for the Student API project. This guide breaks down the code changes made in each Git commit, explaining the architectural patterns, libraries, and Go-specific conventions utilized.

---

## 🗺️ Commit Learning Roadmap

Follow the links below to study each phase of the application development sequentially:

1. **[Commit 01: Initial Commit](file:///d:/student_api/docs/01-init-commit.md)**
   * *Concepts*: Go module setup (`go.mod`), `cmd/` structure, main executable entry point, `.gitignore` setup.
2. **[Commit 02: Config and Env Loading](file:///d:/student_api/docs/02-config-and-env-loading.md)**
   * *Concepts*: Configuration structures, cleanenv package configuration mapping, struct tags, CLI flags, the `Must` idiom in Go.
3. **[Commit 03: Server and Router Setup](file:///d:/student_api/docs/03-server-and-router-setup.md)**
   * *Concepts*: `net/http` server config, Go 1.22+ ServeMux routing capabilities, `http.HandlerFunc` signature mechanics.
4. **[Commit 04: Graceful Shutdown](file:///d:/student_api/docs/04-graceful-shutdown.md)**
   * *Concepts*: Goroutines, OS signals trapping, channels buffering, blocking queues, context deadline timeouts.
5. **[Commit 05: Request Validation](file:///d:/student_api/docs/05-request-validation.md)**
   * *Concepts*: Type modeling, JSON stream decoding vs unmarshalling, validation tags, type assertion, standard response packaging.
6. **[Commit 06: Database Integration](file:///d:/student_api/docs/06-database-integration.md)**
   * *Concepts*: Interface segregation, SQLite database drivers, CGO-free modernc driver, prepared statements, resource leak prevention, sql parameters.
7. **[Commit 07: Get Student by ID](file:///d:/student_api/docs/07-get-student-by-id.md)**
   * *Concepts*: URL path wildcard extraction, strconv parsing, single-row queries (`QueryRow`), scan methods, `sql.ErrNoRows` detection.
8. **[Commit 08: Get All Students](file:///d:/student_api/docs/08-get-all-students.md)**
   * *Concepts*: Multi-row queries (`Query`), cursor looping (`rows.Next`), post-loop error checks (`rows.Err`), memory optimizations, full request-response system lifecycle.

---

## 🎓 Revision Strategy
* Read through each document's **🔬 Technical Explanation** section for deep-dives into concepts like context deadlines, pointer scans, struct tags, and concurrent channels.
* Review the **💡 Learning & Revision Tips** in each document for best practices, performance considerations, and testing commands.
