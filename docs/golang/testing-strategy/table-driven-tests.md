# Table-Driven Tests in Go

Table-driven tests are a Go testing idiom that allows you to test multiple scenarios with different inputs and expected outputs in a clean, maintainable way.

## 🎯 What are Table-Driven Tests?

Instead of writing separate test functions for each scenario, you define a **table** of test cases and loop through them. This approach:

- ✅ Reduces code duplication
- ✅ Makes it easy to add new test cases
- ✅ Improves readability
- ✅ Provides better test coverage

## 📊 Basic Structure

### Standard Pattern

```go
func TestFunction(t *testing.T) {
    tests := []struct {
        name     string    // Test case description
        input    InputType // Input parameters
        expected OutputType // Expected result
    }{
        // Test cases
        {"case 1", input1, expected1},
        {"case 2", input2, expected2},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Function(tt.input)
            if result != tt.expected {
                t.Errorf("got %v, want %v", result, tt.expected)
            }
        })
    }
}
```

## ✍️ Simple Example

### Before: Multiple Test Functions

```go
func TestAddPositive(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2, 3) = %d; want 5", result)
    }
}

func TestAddNegative(t *testing.T) {
    result := Add(-2, -3)
    if result != -5 {
        t.Errorf("Add(-2, -3) = %d; want -5", result)
    }
}

func TestAddZero(t *testing.T) {
    result := Add(0, 5)
    if result != 5 {
        t.Errorf("Add(0, 5) = %d; want 5", result)
    }
}
```

### After: Table-Driven Test

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive numbers", 2, 3, 5},
        {"negative numbers", -2, -3, -5},
        {"with zero", 0, 5, 5},
        {"mixed signs", -2, 3, 1},
        {"large numbers", 1000, 2000, 3000},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Add(%d, %d) = %d; want %d",
                    tt.a, tt.b, result, tt.expected)
            }
        })
    }
}
```

### Running Output

```bash
$ go test -v
=== RUN   TestAdd
=== RUN   TestAdd/positive_numbers
=== RUN   TestAdd/negative_numbers
=== RUN   TestAdd/with_zero
=== RUN   TestAdd/mixed_signs
=== RUN   TestAdd/large_numbers
--- PASS: TestAdd (0.00s)
    --- PASS: TestAdd/positive_numbers (0.00s)
    --- PASS: TestAdd/negative_numbers (0.00s)
    --- PASS: TestAdd/with_zero (0.00s)
    --- PASS: TestAdd/mixed_signs (0.00s)
    --- PASS: TestAdd/large_numbers (0.00s)
```

## 🔧 Testing Functions with Errors

### Example: String Validation

=== "validator.go"
```go
package validator

    import (
        "errors"
        "strings"
    )

    func ValidateUsername(username string) error {
        if len(username) < 3 {
            return errors.New("username too short")
        }
        if len(username) > 20 {
            return errors.New("username too long")
        }
        if strings.Contains(username, " ") {
            return errors.New("username contains spaces")
        }
        return nil
    }
    ```

=== "validator_test.go"
```go
package validator

    import (
        "testing"
    )

    func TestValidateUsername(t *testing.T) {
        tests := []struct {
            name      string
            username  string
            wantError bool
            errorMsg  string
        }{
            {
                name:      "valid username",
                username:  "john_doe",
                wantError: false,
            },
            {
                name:      "too short",
                username:  "ab",
                wantError: true,
                errorMsg:  "username too short",
            },
            {
                name:      "too long",
                username:  "this_username_is_way_too_long",
                wantError: true,
                errorMsg:  "username too long",
            },
            {
                name:      "contains spaces",
                username:  "john doe",
                wantError: true,
                errorMsg:  "username contains spaces",
            },
            {
                name:      "minimum length",
                username:  "abc",
                wantError: false,
            },
            {
                name:      "maximum length",
                username:  "exactly_twenty_chars",
                wantError: false,
            },
        }

        for _, tt := range tests {
            t.Run(tt.name, func(t *testing.T) {
                err := ValidateUsername(tt.username)

                if tt.wantError {
                    if err == nil {
                        t.Errorf("ValidateUsername(%q) expected error but got nil",
                            tt.username)
                        return
                    }
                    if err.Error() != tt.errorMsg {
                        t.Errorf("ValidateUsername(%q) error = %q; want %q",
                            tt.username, err.Error(), tt.errorMsg)
                    }
                } else {
                    if err != nil {
                        t.Errorf("ValidateUsername(%q) unexpected error: %v",
                            tt.username, err)
                    }
                }
            })
        }
    }
    ```

## 🎨 Advanced Patterns

### 1. Testing Complex Structs

```go
type User struct {
    ID    int
    Name  string
    Email string
    Age   int
}

func TestCreateUser(t *testing.T) {
    tests := []struct {
        name     string
        input    struct {
            name  string
            email string
            age   int
        }
        expected User
        wantErr  bool
    }{
        {
            name: "valid user",
            input: struct {
                name  string
                email string
                age   int
            }{"John Doe", "john@example.com", 25},
            expected: User{
                ID:    1,
                Name:  "John Doe",
                Email: "john@example.com",
                Age:   25,
            },
            wantErr: false,
        },
        {
            name: "invalid email",
            input: struct {
                name  string
                email string
                age   int
            }{"Jane", "invalid-email", 30},
            expected: User{},
            wantErr:  true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result, err := CreateUser(tt.input.name, tt.input.email, tt.input.age)

            if (err != nil) != tt.wantErr {
                t.Errorf("CreateUser() error = %v, wantErr %v", err, tt.wantErr)
                return
            }

            if !tt.wantErr && !equalUser(result, tt.expected) {
                t.Errorf("CreateUser() = %v, want %v", result, tt.expected)
            }
        })
    }
}

func equalUser(a, b User) bool {
    return a.Name == b.Name && a.Email == b.Email && a.Age == b.Age
}
```

### 2. Using Anonymous Structs with Multiple Returns

```go
func TestDivide(t *testing.T) {
    tests := []struct {
        name          string
        dividend      int
        divisor       int
        wantQuotient  int
        wantRemainder int
        wantErr       bool
    }{
        {"normal division", 10, 3, 3, 1, false},
        {"exact division", 10, 2, 5, 0, false},
        {"divide by zero", 10, 0, 0, 0, true},
        {"negative numbers", -10, 3, -3, -1, false},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            quotient, remainder, err := Divide(tt.dividend, tt.divisor)

            if (err != nil) != tt.wantErr {
                t.Errorf("Divide() error = %v, wantErr %v", err, tt.wantErr)
                return
            }

            if !tt.wantErr {
                if quotient != tt.wantQuotient {
                    t.Errorf("Divide() quotient = %d, want %d",
                        quotient, tt.wantQuotient)
                }
                if remainder != tt.wantRemainder {
                    t.Errorf("Divide() remainder = %d, want %d",
                        remainder, tt.wantRemainder)
                }
            }
        })
    }
}
```

### 3. Testing with Different Input Types

```go
func TestParseDate(t *testing.T) {
    tests := []struct {
        name     string
        input    string
        expected time.Time
        wantErr  bool
    }{
        {
            name:     "ISO format",
            input:    "2024-01-15",
            expected: time.Date(2024, 1, 15, 0, 0, 0, 0, time.UTC),
            wantErr:  false,
        },
        {
            name:     "US format",
            input:    "01/15/2024",
            expected: time.Date(2024, 1, 15, 0, 0, 0, 0, time.UTC),
            wantErr:  false,
        },
        {
            name:     "invalid format",
            input:    "not-a-date",
            expected: time.Time{},
            wantErr:  true,
        },
        {
            name:     "empty string",
            input:    "",
            expected: time.Time{},
            wantErr:  true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result, err := ParseDate(tt.input)

            if (err != nil) != tt.wantErr {
                t.Errorf("ParseDate(%q) error = %v, wantErr %v",
                    tt.input, err, tt.wantErr)
                return
            }

            if !tt.wantErr && !result.Equal(tt.expected) {
                t.Errorf("ParseDate(%q) = %v, want %v",
                    tt.input, result, tt.expected)
            }
        })
    }
}
```

## 📊 Real-World Example: HTTP Handler Testing

=== "handler.go"
```go
package api

    import (
        "encoding/json"
        "net/http"
        "strconv"
    )

    type Response struct {
        Message string `json:"message"`
        Data    int    `json:"data,omitempty"`
    }

    func CalculateHandler(w http.ResponseWriter, r *http.Request) {
        if r.Method != http.MethodGet {
            w.WriteHeader(http.StatusMethodNotAllowed)
            json.NewEncoder(w).Encode(Response{
                Message: "method not allowed",
            })
            return
        }

        aStr := r.URL.Query().Get("a")
        bStr := r.URL.Query().Get("b")

        a, err := strconv.Atoi(aStr)
        if err != nil {
            w.WriteHeader(http.StatusBadRequest)
            json.NewEncoder(w).Encode(Response{
                Message: "invalid parameter a",
            })
            return
        }

        b, err := strconv.Atoi(bStr)
        if err != nil {
            w.WriteHeader(http.StatusBadRequest)
            json.NewEncoder(w).Encode(Response{
                Message: "invalid parameter b",
            })
            return
        }

        result := a + b
        w.WriteHeader(http.StatusOK)
        json.NewEncoder(w).Encode(Response{
            Message: "success",
            Data:    result,
        })
    }
    ```

=== "handler_test.go"
```go
package api

    import (
        "encoding/json"
        "net/http"
        "net/http/httptest"
        "testing"
    )

    func TestCalculateHandler(t *testing.T) {
        tests := []struct {
            name           string
            method         string
            queryParams    string
            expectedStatus int
            expectedMsg    string
            expectedData   int
        }{
            {
                name:           "valid request",
                method:         http.MethodGet,
                queryParams:    "?a=5&b=3",
                expectedStatus: http.StatusOK,
                expectedMsg:    "success",
                expectedData:   8,
            },
            {
                name:           "invalid method",
                method:         http.MethodPost,
                queryParams:    "?a=5&b=3",
                expectedStatus: http.StatusMethodNotAllowed,
                expectedMsg:    "method not allowed",
            },
            {
                name:           "missing parameter a",
                method:         http.MethodGet,
                queryParams:    "?b=3",
                expectedStatus: http.StatusBadRequest,
                expectedMsg:    "invalid parameter a",
            },
            {
                name:           "missing parameter b",
                method:         http.MethodGet,
                queryParams:    "?a=5",
                expectedStatus: http.StatusBadRequest,
                expectedMsg:    "invalid parameter b",
            },
            {
                name:           "invalid parameter a",
                method:         http.MethodGet,
                queryParams:    "?a=abc&b=3",
                expectedStatus: http.StatusBadRequest,
                expectedMsg:    "invalid parameter a",
            },
            {
                name:           "negative numbers",
                method:         http.MethodGet,
                queryParams:    "?a=-5&b=3",
                expectedStatus: http.StatusOK,
                expectedMsg:    "success",
                expectedData:   -2,
            },
        }

        for _, tt := range tests {
            t.Run(tt.name, func(t *testing.T) {
                // Create request
                req := httptest.NewRequest(tt.method, "/calculate"+tt.queryParams, nil)
                w := httptest.NewRecorder()

                // Call handler
                CalculateHandler(w, req)

                // Check status code
                if w.Code != tt.expectedStatus {
                    t.Errorf("status = %d; want %d", w.Code, tt.expectedStatus)
                }

                // Decode response
                var resp Response
                if err := json.NewDecoder(w.Body).Decode(&resp); err != nil {
                    t.Fatalf("failed to decode response: %v", err)
                }

                // Check message
                if resp.Message != tt.expectedMsg {
                    t.Errorf("message = %q; want %q", resp.Message, tt.expectedMsg)
                }

                // Check data for successful requests
                if tt.expectedStatus == http.StatusOK && resp.Data != tt.expectedData {
                    t.Errorf("data = %d; want %d", resp.Data, tt.expectedData)
                }
            })
        }
    }
    ```

## 🎯 Best Practices

### 1. Use Descriptive Test Names

```go
// ❌ Bad
{"test1", input1, expected1},
{"test2", input2, expected2},

// ✅ Good
{"empty string returns error", "", true},
{"valid email passes", "test@example.com", false},
```

### 2. Group Related Test Cases

```go
func TestValidator(t *testing.T) {
    tests := []struct {
        name     string
        category string // Group indicator
        input    string
        wantErr  bool
    }{
        // Valid inputs
        {"valid email", "valid", "test@example.com", false},
        {"valid with subdomain", "valid", "user@mail.example.com", false},

        // Invalid format
        {"missing @", "invalid_format", "testexample.com", true},
        {"missing domain", "invalid_format", "test@", true},

        // Edge cases
        {"empty string", "edge", "", true},
        {"very long email", "edge", "a@" + strings.Repeat("b", 300) + ".com", true},
    }
    // ... test loop
}
```

### 3. Test Edge Cases and Boundaries

```go
func TestAge(t *testing.T) {
    tests := []struct {
        name    string
        age     int
        wantErr bool
    }{
        {"zero age", 0, false},           // Boundary
        {"negative age", -1, true},        // Invalid
        {"minimum valid", 1, false},       // Boundary
        {"normal age", 25, false},         // Normal
        {"maximum valid", 150, false},     // Boundary
        {"too old", 151, true},            // Invalid
    }
    // ... test loop
}
```

### 4. Use Table-Driven Tests for Subtests

```go
func TestComplexFunction(t *testing.T) {
    tests := []struct {
        name string
        // ... fields
    }{
        // ... cases
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            // Can run with: go test -run TestComplexFunction/specific_case
            // ... test code
        })
    }
}
```

## 🚫 Common Pitfalls

### 1. Not Using t.Run()

```go
// ❌ Bad: Hard to identify which case failed
for _, tt := range tests {
    result := Function(tt.input)
    if result != tt.expected {
        t.Errorf("failed for %s", tt.name) // Which iteration?
    }
}

// ✅ Good: Clear failure identification
for _, tt := range tests {
    t.Run(tt.name, func(t *testing.T) {
        result := Function(tt.input)
        if result != tt.expected {
            t.Errorf("got %v, want %v", result, tt.expected)
        }
    })
}
```

### 2. Testing Too Many Things in One Table

```go
// ❌ Bad: Mixing unrelated tests
tests := []struct {
    // Tests for different functions in one table
}{
    {"add test", ...},
    {"subtract test", ...},
    {"multiply test", ...},
}

// ✅ Good: Separate tables for separate functions
func TestAdd(t *testing.T) { /* table for Add */ }
func TestSubtract(t *testing.T) { /* table for Subtract */ }
```

## 📚 Summary

| Aspect           | Recommendation                                |
| ---------------- | --------------------------------------------- |
| **Structure**    | Use anonymous structs with descriptive fields |
| **Naming**       | Descriptive test case names                   |
| **Organization** | Use `t.Run()` for subtests                    |
| **Scope**        | One table per function/feature                |
| **Coverage**     | Include edge cases and error scenarios        |

## 🔗 Next Steps

- Learn about [Mocking](mocking.md) to handle dependencies in tests
- Check out [Integration Tests](integration-tests.md) for testing components together

---

_Table-driven tests are the Go way of writing comprehensive, maintainable tests!_
