# Integration Tests in Go

Integration tests verify that multiple components work together correctly. Unlike unit tests that test isolated functions, integration tests check how different parts of your system interact with each other and with external dependencies.

## 🎯 What are Integration Tests?

Integration tests validate:

- ✅ Database operations
- ✅ API endpoints (HTTP handlers)
- ✅ External service integrations
- ✅ Message queue interactions
- ✅ File system operations
- ✅ Multi-component workflows

### Unit Tests vs Integration Tests

| Aspect           | Unit Tests             | Integration Tests   |
| ---------------- | ---------------------- | ------------------- |
| **Scope**        | Single function/method | Multiple components |
| **Dependencies** | Mocked                 | Real (or realistic) |
| **Speed**        | Very fast (ms)         | Slower (seconds)    |
| **Reliability**  | Deterministic          | May have flakiness  |
| **Purpose**      | Verify logic           | Verify integration  |

## 🏗️ Test Organization

### Directory Structure

```
project/
├── cmd/
├── internal/
│   ├── handler/
│   │   ├── user_handler.go
│   │   └── user_handler_test.go        # Unit tests
│   ├── repository/
│   │   ├── user_repository.go
│   │   └── user_repository_test.go     # Unit tests
│   └── service/
│       ├── user_service.go
│       └── user_service_test.go        # Unit tests
├── tests/
│   └── integration/
│       ├── user_integration_test.go    # Integration tests
│       └── database_test.go
└── go.mod
```

### Build Tags

Use build tags to separate integration tests:

```go
//go:build integration
// +build integration

package integration

import "testing"

func TestDatabaseIntegration(t *testing.T) {
    // Integration test code
}
```

Run with:

```bash
# Run only unit tests (default)
go test ./...

# Run only integration tests
go test -tags=integration ./tests/integration/...

# Run all tests
go test -tags=integration ./...
```

## 🗄️ Database Integration Testing

### Using Docker for Test Databases

=== "docker-compose.yml"
`yaml
    version: '3.8'
    services:
      test-postgres:
        image: postgres:15-alpine
        environment:
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
          POSTGRES_DB: testdb
        ports:
          - "5433:5432"
        tmpfs:
          - /var/lib/postgresql/data  # Use tmpfs for speed
    `

=== "database_test.go"
```go
//go:build integration
// +build integration

    package integration

    import (
        "database/sql"
        "testing"
        "time"

        _ "github.com/lib/pq"
    )

    func setupTestDB(t *testing.T) *sql.DB {
        t.Helper()

        connStr := "postgres://testuser:testpass@localhost:5433/testdb?sslmode=disable"
        db, err := sql.Open("postgres", connStr)
        if err != nil {
            t.Fatalf("Failed to connect to database: %v", err)
        }

        // Wait for database to be ready
        for i := 0; i < 30; i++ {
            if err := db.Ping(); err == nil {
                break
            }
            time.Sleep(time.Second)
        }

        if err := db.Ping(); err != nil {
            t.Fatalf("Database not ready: %v", err)
        }

        return db
    }

    func teardownTestDB(t *testing.T, db *sql.DB) {
        t.Helper()
        if err := db.Close(); err != nil {
            t.Errorf("Failed to close database: %v", err)
        }
    }

    func TestUserRepository_Integration(t *testing.T) {
        db := setupTestDB(t)
        defer teardownTestDB(t, db)

        // Create schema
        _, err := db.Exec(`
            CREATE TABLE IF NOT EXISTS users (
                id SERIAL PRIMARY KEY,
                name VARCHAR(100),
                email VARCHAR(100) UNIQUE
            )
        `)
        if err != nil {
            t.Fatalf("Failed to create table: %v", err)
        }

        // Clean up after test
        defer db.Exec("DROP TABLE users")

        // Test insert
        result, err := db.Exec(
            "INSERT INTO users (name, email) VALUES ($1, $2)",
            "John Doe", "john@example.com",
        )
        if err != nil {
            t.Fatalf("Failed to insert user: %v", err)
        }

        rowsAffected, _ := result.RowsAffected()
        if rowsAffected != 1 {
            t.Errorf("Expected 1 row affected, got %d", rowsAffected)
        }

        // Test query
        var name, email string
        err = db.QueryRow(
            "SELECT name, email FROM users WHERE email = $1",
            "john@example.com",
        ).Scan(&name, &email)

        if err != nil {
            t.Fatalf("Failed to query user: %v", err)
        }

        if name != "John Doe" {
            t.Errorf("Expected name 'John Doe', got '%s'", name)
        }
    }
    ```

### Using TestContainers

TestContainers allows you to run Docker containers programmatically in tests.

```bash
go get github.com/testcontainers/testcontainers-go
go get github.com/testcontainers/testcontainers-go/modules/postgres
```

=== "testcontainers_test.go"
```go
//go:build integration
// +build integration

    package integration

    import (
        "context"
        "database/sql"
        "testing"

        "github.com/testcontainers/testcontainers-go"
        "github.com/testcontainers/testcontainers-go/modules/postgres"
        "github.com/testcontainers/testcontainers-go/wait"
    )

    func setupPostgresContainer(t *testing.T) (*postgres.PostgresContainer, *sql.DB) {
        ctx := context.Background()

        postgresContainer, err := postgres.RunContainer(ctx,
            testcontainers.WithImage("postgres:15-alpine"),
            postgres.WithDatabase("testdb"),
            postgres.WithUsername("testuser"),
            postgres.WithPassword("testpass"),
            testcontainers.WithWaitStrategy(
                wait.ForLog("database system is ready to accept connections").
                    WithOccurrence(2),
            ),
        )
        if err != nil {
            t.Fatalf("Failed to start container: %v", err)
        }

        connStr, err := postgresContainer.ConnectionString(ctx, "sslmode=disable")
        if err != nil {
            t.Fatalf("Failed to get connection string: %v", err)
        }

        db, err := sql.Open("postgres", connStr)
        if err != nil {
            t.Fatalf("Failed to connect to database: %v", err)
        }

        return postgresContainer, db
    }

    func TestWithPostgresContainer(t *testing.T) {
        container, db := setupPostgresContainer(t)
        defer container.Terminate(context.Background())
        defer db.Close()

        // Create table
        _, err := db.Exec(`
            CREATE TABLE products (
                id SERIAL PRIMARY KEY,
                name VARCHAR(100),
                price DECIMAL(10, 2)
            )
        `)
        if err != nil {
            t.Fatalf("Failed to create table: %v", err)
        }

        // Insert data
        _, err = db.Exec(
            "INSERT INTO products (name, price) VALUES ($1, $2)",
            "Widget", 29.99,
        )
        if err != nil {
            t.Fatalf("Failed to insert product: %v", err)
        }

        // Query data
        var name string
        var price float64
        err = db.QueryRow(
            "SELECT name, price FROM products WHERE name = $1",
            "Widget",
        ).Scan(&name, &price)

        if err != nil {
            t.Fatalf("Failed to query product: %v", err)
        }

        if price != 29.99 {
            t.Errorf("Expected price 29.99, got %.2f", price)
        }
    }
    ```

## 🌐 HTTP Integration Testing

### Testing HTTP Handlers

=== "handler.go"
```go
package api

    import (
        "encoding/json"
        "net/http"
    )

    type UserHandler struct {
        repo UserRepository
    }

    type UserRepository interface {
        GetByID(id string) (*User, error)
        Create(user *User) error
    }

    type User struct {
        ID    string `json:"id"`
        Name  string `json:"name"`
        Email string `json:"email"`
    }

    func (h *UserHandler) GetUser(w http.ResponseWriter, r *http.Request) {
        id := r.URL.Query().Get("id")
        if id == "" {
            http.Error(w, "id required", http.StatusBadRequest)
            return
        }

        user, err := h.repo.GetByID(id)
        if err != nil {
            http.Error(w, "user not found", http.StatusNotFound)
            return
        }

        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(user)
    }

    func (h *UserHandler) CreateUser(w http.ResponseWriter, r *http.Request) {
        var user User
        if err := json.NewDecoder(r.Body).Decode(&user); err != nil {
            http.Error(w, "invalid request", http.StatusBadRequest)
            return
        }

        if err := h.repo.Create(&user); err != nil {
            http.Error(w, "failed to create user", http.StatusInternalServerError)
            return
        }

        w.WriteHeader(http.StatusCreated)
        json.NewEncoder(w).Encode(user)
    }
    ```

=== "handler_integration_test.go"
```go
//go:build integration
// +build integration

    package api

    import (
        "bytes"
        "database/sql"
        "encoding/json"
        "net/http"
        "net/http/httptest"
        "testing"

        _ "github.com/lib/pq"
    )

    type PostgresUserRepository struct {
        db *sql.DB
    }

    func (r *PostgresUserRepository) GetByID(id string) (*User, error) {
        var user User
        err := r.db.QueryRow(
            "SELECT id, name, email FROM users WHERE id = $1", id,
        ).Scan(&user.ID, &user.Name, &user.Email)
        if err != nil {
            return nil, err
        }
        return &user, nil
    }

    func (r *PostgresUserRepository) Create(user *User) error {
        return r.db.QueryRow(
            "INSERT INTO users (id, name, email) VALUES ($1, $2, $3) RETURNING id",
            user.ID, user.Name, user.Email,
        ).Scan(&user.ID)
    }

    func TestUserHandler_Integration(t *testing.T) {
        // Setup database
        db := setupTestDB(t)
        defer teardownTestDB(t, db)

        // Create table
        _, err := db.Exec(`
            CREATE TABLE users (
                id VARCHAR(50) PRIMARY KEY,
                name VARCHAR(100),
                email VARCHAR(100)
            )
        `)
        if err != nil {
            t.Fatalf("Failed to create table: %v", err)
        }
        defer db.Exec("DROP TABLE users")

        // Setup handler with real repository
        repo := &PostgresUserRepository{db: db}
        handler := &UserHandler{repo: repo}

        // Test CreateUser
        t.Run("CreateUser", func(t *testing.T) {
            user := User{
                ID:    "1",
                Name:  "John Doe",
                Email: "john@example.com",
            }

            body, _ := json.Marshal(user)
            req := httptest.NewRequest(http.MethodPost, "/users", bytes.NewBuffer(body))
            w := httptest.NewRecorder()

            handler.CreateUser(w, req)

            if w.Code != http.StatusCreated {
                t.Errorf("Expected status %d, got %d", http.StatusCreated, w.Code)
            }

            var created User
            json.NewDecoder(w.Body).Decode(&created)
            if created.Name != "John Doe" {
                t.Errorf("Expected name 'John Doe', got '%s'", created.Name)
            }
        })

        // Test GetUser
        t.Run("GetUser", func(t *testing.T) {
            req := httptest.NewRequest(http.MethodGet, "/users?id=1", nil)
            w := httptest.NewRecorder()

            handler.GetUser(w, req)

            if w.Code != http.StatusOK {
                t.Errorf("Expected status %d, got %d", http.StatusOK, w.Code)
            }

            var user User
            json.NewDecoder(w.Body).Decode(&user)
            if user.Email != "john@example.com" {
                t.Errorf("Expected email 'john@example.com', got '%s'", user.Email)
            }
        })
    }
    ```

### End-to-End HTTP Testing

```go
//go:build integration
// +build integration

package integration

import (
    "bytes"
    "encoding/json"
    "net/http"
    "net/http/httptest"
    "testing"
)

func TestFullUserWorkflow(t *testing.T) {
    // Setup server
    server := setupTestServer(t)
    defer server.Close()

    // Create user
    createReq := map[string]string{
        "name":  "Alice",
        "email": "alice@example.com",
    }
    body, _ := json.Marshal(createReq)

    resp, err := http.Post(
        server.URL+"/users",
        "application/json",
        bytes.NewBuffer(body),
    )
    if err != nil {
        t.Fatalf("Failed to create user: %v", err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusCreated {
        t.Fatalf("Expected status %d, got %d", http.StatusCreated, resp.StatusCode)
    }

    var created map[string]interface{}
    json.NewDecoder(resp.Body).Decode(&created)
    userID := created["id"].(string)

    // Get user
    resp, err = http.Get(server.URL + "/users?id=" + userID)
    if err != nil {
        t.Fatalf("Failed to get user: %v", err)
    }
    defer resp.Body.Close()

    var retrieved map[string]interface{}
    json.NewDecoder(resp.Body).Decode(&retrieved)

    if retrieved["email"] != "alice@example.com" {
        t.Errorf("Expected email alice@example.com, got %v", retrieved["email"])
    }
}
```

## 🎯 Best Practices

### 1. Isolate Each Test

```go
func TestUserOperations(t *testing.T) {
    tests := []struct {
        name string
        fn   func(*testing.T, *sql.DB)
    }{
        {"create user", testCreateUser},
        {"update user", testUpdateUser},
        {"delete user", testDeleteUser},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            db := setupTestDB(t)
            defer teardownTestDB(t, db)

            // Clean slate for each test
            db.Exec("TRUNCATE TABLE users")

            tt.fn(t, db)
        })
    }
}
```

### 2. Use Transactions for Cleanup

```go
func TestWithTransaction(t *testing.T) {
    db := setupTestDB(t)
    defer teardownTestDB(t, db)

    tx, err := db.Begin()
    if err != nil {
        t.Fatalf("Failed to begin transaction: %v", err)
    }
    defer tx.Rollback() // Always rollback, even on success

    // Run test with tx
    _, err = tx.Exec("INSERT INTO users (name) VALUES ($1)", "Test")
    if err != nil {
        t.Fatalf("Failed to insert: %v", err)
    }

    // Test assertions...

    // Rollback happens automatically via defer
}
```

### 3. Test Data Builders

```go
type UserBuilder struct {
    user User
}

func NewUserBuilder() *UserBuilder {
    return &UserBuilder{
        user: User{
            Name:  "Default Name",
            Email: "default@example.com",
        },
    }
}

func (b *UserBuilder) WithName(name string) *UserBuilder {
    b.user.Name = name
    return b
}

func (b *UserBuilder) WithEmail(email string) *UserBuilder {
    b.user.Email = email
    return b
}

func (b *UserBuilder) Build() User {
    return b.user
}

// Usage in tests
func TestWithBuilder(t *testing.T) {
    user := NewUserBuilder().
        WithName("Alice").
        WithEmail("alice@example.com").
        Build()

    // Use user in test...
}
```

### 4. Parallel Execution

```go
func TestDatabaseOperations(t *testing.T) {
    t.Run("test1", func(t *testing.T) {
        t.Parallel()
        // Each gets its own database connection
        db := setupTestDB(t)
        defer teardownTestDB(t, db)
        // Test code...
    })

    t.Run("test2", func(t *testing.T) {
        t.Parallel()
        db := setupTestDB(t)
        defer teardownTestDB(t, db)
        // Test code...
    })
}
```

## 📊 Example: Complete Integration Test Suite

=== "integration_test.go"
```go
//go:build integration
// +build integration

    package integration

    import (
        "context"
        "database/sql"
        "testing"
        "time"
    )

    func TestUserServiceIntegration(t *testing.T) {
        // Setup
        container, db := setupPostgresContainer(t)
        defer container.Terminate(context.Background())
        defer db.Close()

        setupSchema(t, db)

        repo := NewPostgresUserRepository(db)
        service := NewUserService(repo)

        // Test suite
        t.Run("CreateAndRetrieveUser", func(t *testing.T) {
            user := &User{
                Name:  "John Doe",
                Email: "john@example.com",
            }

            err := service.CreateUser(user)
            if err != nil {
                t.Fatalf("Failed to create user: %v", err)
            }

            retrieved, err := service.GetUser(user.ID)
            if err != nil {
                t.Fatalf("Failed to retrieve user: %v", err)
            }

            if retrieved.Email != user.Email {
                t.Errorf("Email mismatch: got %s, want %s",
                    retrieved.Email, user.Email)
            }
        })

        t.Run("UpdateUser", func(t *testing.T) {
            user := &User{
                Name:  "Jane Doe",
                Email: "jane@example.com",
            }
            service.CreateUser(user)

            user.Email = "jane.new@example.com"
            err := service.UpdateUser(user)
            if err != nil {
                t.Fatalf("Failed to update user: %v", err)
            }

            updated, _ := service.GetUser(user.ID)
            if updated.Email != "jane.new@example.com" {
                t.Error("Email was not updated")
            }
        })

        t.Run("DeleteUser", func(t *testing.T) {
            user := &User{
                Name:  "To Delete",
                Email: "delete@example.com",
            }
            service.CreateUser(user)

            err := service.DeleteUser(user.ID)
            if err != nil {
                t.Fatalf("Failed to delete user: %v", err)
            }

            _, err = service.GetUser(user.ID)
            if err == nil {
                t.Error("User should not exist after deletion")
            }
        })
    }
    ```

## 📚 Summary

| Aspect           | Recommendation                            |
| ---------------- | ----------------------------------------- |
| **Organization** | Use build tags (`//go:build integration`) |
| **Database**     | Use Docker/TestContainers                 |
| **Isolation**    | Each test gets clean state                |
| **Cleanup**      | Use defer or transactions                 |
| **Speed**        | Run in parallel when possible             |

## 🔗 Next Steps

- Review [Unit Tests](unit-tests.md) for isolated testing
- Check [Mocking](mocking.md) for dependency management
- Explore [Table-Driven Tests](table-driven-tests.md) for comprehensive coverage

---

_Integration tests ensure your components work together in the real world!_
