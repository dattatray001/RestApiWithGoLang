# Commit 02: Config and Env Loading (`749f816`)

This commit introduces dynamic project configuration mapping. It adds support for loading configurations from external YAML files or environment variables using Go struct mapping.

---

## 🛠️ Key Actions Taken
1. **Added Configuration Structs**: Created `internal/config/config.go` containing configuration struct templates.
2. **Integrated `cleanenv` Package**: Installed `github.com/ilyakaznacheev/cleanenv` to parse YAML configurations and environment variables directly into structs.
3. **Created Local Configurations**: Formulated `config/local.yml` to define environment settings, database paths, and server addresses for local development.
4. **Added Command Line Interface (CLI) Flags**: Configured standard Go flags to allow specifying custom paths to configuration files using `-config`.

---

## 🔬 Technical Explanation

### 1. The Configuration Structure
In Go, external files (YAML, JSON, TOML) are mapped to types using **Struct Tags**.

```go
type HTTPServer struct {
    Addr string `yaml:"address" env-required:"true"`
}

type Config struct {
    Env         string `yaml:"env" env:"ENV" env-required:"true"`
    StoragePath string `yaml:"storage_path" env-required:"true"`
    HTTPServer  `yaml:"http_server"`
}
```

* **Anonymous Nesting (Composition)**: `HTTPServer` is anonymously embedded inside `Config`. This promotes structural cleanliness. In YAML, this maps to an nested object under `http_server`.
* **Struct Tags**:
  * `yaml:"address"`: Tells the parser to look for the field `address` inside the nested YAML block.
  * `env:"ENV"`: Overrides file configuration if an environment variable named `ENV` is present (helpful in Docker/Kubernetes deployments).
  * `env-required:"true"`: Instructs `cleanenv` to throw an error and abort startup if this value is missing, ensuring **Fail-Fast** startup behavior.

### 2. Loading Strategy (`MustLoad`)
```go
func MustLoad() *Config {
    // ... logic to locate config path
    var cfg Config
    err := cleanenv.ReadConfig(configPath, &cfg)
    if err != nil {
        log.Fatalf("can not read config file: %s", err.Error())
    }
    return &cfg
}
```
* **The "Must" Idiom**: In Go, helper functions that prefix their name with `Must` (e.g. `MustLoad`, `template.Must`) are designed to **panic** or **terminate execution** (`log.Fatal`) if an error is encountered. This is considered best practice during application bootstrap, as starting a web server without a configuration is a fatal error.
* **Locating Configuration**:
  1. Checks for a system environment variable `CONFIG_PATH` via `os.Getenv()`.
  2. If empty, falls back to parsing command line flags using the standard `flag` package:
     ```go
     flags := flag.String("config", "", "path to the configuration file")
     flag.Parse()
     ```
  3. Verifies file existence using `os.Stat()`. If it doesn't exist, it aborts using `log.Fatalf` to prevent silent failures.

---

## 💡 Learning & Revision Tips
* **Why not use Go standard library `json` or custom YAML parser directly?**
  Using a library like `cleanenv` combines file parsing (YAML/JSON/TOML) and environment variables into a single call. This makes configuring deployments in production (where env vars are preferred) and local machines (where files are preferred) seamless.
* **Alternative Libraries**: `spf13/viper` is another popular configuration framework in Go, but `cleanenv` is preferred for small-to-medium microservices due to its minimal dependencies.
