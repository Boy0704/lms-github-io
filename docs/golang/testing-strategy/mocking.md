# Mocking in Go

Mocking allows you to test code in isolation by replacing real dependencies with controlled test doubles. This is essential for unit testing code that interacts with databases, APIs, file systems, or other external services.

## 🎯 What is Mocking?

**Mocking** is the practice of creating fake implementations of dependencies to:

- ✅ Test code in isolation
- ✅ Avoid external dependencies (databases, APIs)
- ✅ Control test scenarios (errors, edge cases)
- ✅ Speed up test execution
- ✅ Make tests deterministic and repeatable

## 🏗️ Approaches to Mocking in Go

### 1. Interface-Based Mocking (Idiomatic Go)

### 2. Manual Mocks

### 3. Mock Libraries (gomock, testify/mock)

## 📝 Interface-Based Mocking

Go's interfaces make mocking natural and type-safe.

### Example: User Service

=== "user.go"
```go
package user

    import "errors"

    type User struct {
        ID    int
        Name  string
        Email string
    }

    // UserRepository defines data access operations
    type UserRepository interface {
        GetByID(id int) (*User, error)
        Save(user *User) error
        Delete(id int) error
    }

    // UserService contains business logic
    type UserService struct {
        repo UserRepository
    }

    func NewUserService(repo UserRepository) *UserService {
        return &UserService{repo: repo}
    }

    func (s *UserService) GetUser(id int) (*User, error) {
        if id <= 0 {
            return nil, errors.New("invalid user ID")
        }
        return s.repo.GetByID(id)
    }

    func (s *UserService) UpdateUserEmail(id int, newEmail string) error {
        if newEmail == "" {
            return errors.New("email cannot be empty")
        }

        user, err := s.repo.GetByID(id)
        if err != nil {
            return err
        }

        user.Email = newEmail
        return s.repo.Save(user)
    }
    ```

=== "user_test.go"
```go
package user

    import (
        "errors"
        "testing"
    )

    // MockUserRepository is a manual mock implementation
    type MockUserRepository struct {
        users map[int]*User
        err   error // Control when errors occur
    }

    func NewMockUserRepository() *MockUserRepository {
        return &MockUserRepository{
            users: make(map[int]*User),
        }
    }

    func (m *MockUserRepository) GetByID(id int) (*User, error) {
        if m.err != nil {
            return nil, m.err
        }
        user, exists := m.users[id]
        if !exists {
            return nil, errors.New("user not found")
        }
        return user, nil
    }

    func (m *MockUserRepository) Save(user *User) error {
        if m.err != nil {
            return m.err
        }
        m.users[user.ID] = user
        return nil
    }

    func (m *MockUserRepository) Delete(id int) error {
        if m.err != nil {
            return m.err
        }
        delete(m.users, id)
        return nil
    }

    // Test functions
    func TestGetUser(t *testing.T) {
        // Setup
        mockRepo := NewMockUserRepository()
        mockRepo.users[1] = &User{ID: 1, Name: "John", Email: "john@example.com"}
        service := NewUserService(mockRepo)

        // Test
        user, err := service.GetUser(1)
        if err != nil {
            t.Fatalf("unexpected error: %v", err)
        }

        if user.Name != "John" {
            t.Errorf("got name %q, want %q", user.Name, "John")
        }
    }

    func TestGetUser_InvalidID(t *testing.T) {
        mockRepo := NewMockUserRepository()
        service := NewUserService(mockRepo)

        _, err := service.GetUser(0)
        if err == nil {
            t.Error("expected error for invalid ID")
        }
    }

    func TestGetUser_NotFound(t *testing.T) {
        mockRepo := NewMockUserRepository()
        service := NewUserService(mockRepo)

        _, err := service.GetUser(999)
        if err == nil {
            t.Error("expected error for non-existent user")
        }
    }

    func TestUpdateUserEmail(t *testing.T) {
        mockRepo := NewMockUserRepository()
        mockRepo.users[1] = &User{ID: 1, Name: "John", Email: "old@example.com"}
        service := NewUserService(mockRepo)

        err := service.UpdateUserEmail(1, "new@example.com")
        if err != nil {
            t.Fatalf("unexpected error: %v", err)
        }

        // Verify the email was updated
        if mockRepo.users[1].Email != "new@example.com" {
            t.Errorf("email not updated, got %q", mockRepo.users[1].Email)
        }
    }

    func TestUpdateUserEmail_RepositoryError(t *testing.T) {
        mockRepo := NewMockUserRepository()
        mockRepo.users[1] = &User{ID: 1, Name: "John", Email: "old@example.com"}
        mockRepo.err = errors.New("database error") // Simulate error
        service := NewUserService(mockRepo)

        err := service.UpdateUserEmail(1, "new@example.com")
        if err == nil {
            t.Error("expected error from repository")
        }
    }
    ```

## 🛠️ Using testify/mock

`testify/mock` is a popular mocking library that provides:

- Automatic assertion of expected calls
- Argument matching
- Return value specification

### Installation

```bash
go get github.com/stretchr/testify/mock
```

### Example with testify/mock

=== "email.go"
```go
package notification

    type EmailSender interface {
        Send(to, subject, body string) error
    }

    type NotificationService struct {
        emailSender EmailSender
    }

    func NewNotificationService(sender EmailSender) *NotificationService {
        return &NotificationService{emailSender: sender}
    }

    func (n *NotificationService) NotifyUser(email, message string) error {
        subject := "Notification"
        return n.emailSender.Send(email, subject, message)
    }
    ```

=== "email_test.go"
```go
package notification

    import (
        "errors"
        "testing"

        "github.com/stretchr/testify/mock"
        "github.com/stretchr/testify/assert"
    )

    // MockEmailSender is a mock implementation
    type MockEmailSender struct {
        mock.Mock
    }

    func (m *MockEmailSender) Send(to, subject, body string) error {
        args := m.Called(to, subject, body)
        return args.Error(0)
    }

    func TestNotifyUser_Success(t *testing.T) {
        // Create mock
        mockSender := new(MockEmailSender)

        // Setup expectations
        mockSender.On("Send",
            "user@example.com",
            "Notification",
            "Hello, World!").Return(nil)

        // Create service with mock
        service := NewNotificationService(mockSender)

        // Execute
        err := service.NotifyUser("user@example.com", "Hello, World!")

        // Assert
        assert.NoError(t, err)
        mockSender.AssertExpectations(t) // Verify mock was called as expected
    }

    func TestNotifyUser_EmailError(t *testing.T) {
        mockSender := new(MockEmailSender)

        // Setup to return error
        mockSender.On("Send",
            mock.Anything,
            mock.Anything,
            mock.Anything).Return(errors.New("SMTP error"))

        service := NewNotificationService(mockSender)
        err := service.NotifyUser("user@example.com", "Hello")

        assert.Error(t, err)
        mockSender.AssertExpectations(t)
    }

    func TestNotifyUser_VerifyArguments(t *testing.T) {
        mockSender := new(MockEmailSender)

        // Use mock.MatchedBy for custom argument matching
        mockSender.On("Send",
            mock.MatchedBy(func(to string) bool {
                return to == "user@example.com"
            }),
            "Notification",
            mock.Anything).Return(nil)

        service := NewNotificationService(mockSender)
        err := service.NotifyUser("user@example.com", "Test message")

        assert.NoError(t, err)
        mockSender.AssertExpectations(t)
    }
    ```

## 🎨 Advanced Mocking Patterns

### 1. Spy Pattern - Tracking Calls

```go
type SpyEmailSender struct {
    Calls []struct {
        To      string
        Subject string
        Body    string
    }
    ReturnError error
}

func (s *SpyEmailSender) Send(to, subject, body string) error {
    s.Calls = append(s.Calls, struct {
        To      string
        Subject string
        Body    string
    }{to, subject, body})
    return s.ReturnError
}

func TestNotificationService_SpyPattern(t *testing.T) {
    spy := &SpyEmailSender{}
    service := NewNotificationService(spy)

    service.NotifyUser("user1@example.com", "Message 1")
    service.NotifyUser("user2@example.com", "Message 2")

    // Verify number of calls
    if len(spy.Calls) != 2 {
        t.Errorf("expected 2 calls, got %d", len(spy.Calls))
    }

    // Verify specific call
    if spy.Calls[0].To != "user1@example.com" {
        t.Errorf("first call to = %q, want %q",
            spy.Calls[0].To, "user1@example.com")
    }
}
```

### 2. Stub Pattern - Predefined Responses

```go
type StubUserRepository struct {
    UserToReturn *User
    ErrorToReturn error
}

func (s *StubUserRepository) GetByID(id int) (*User, error) {
    return s.UserToReturn, s.ErrorToReturn
}

func (s *StubUserRepository) Save(user *User) error {
    return s.ErrorToReturn
}

func (s *StubUserRepository) Delete(id int) error {
    return s.ErrorToReturn
}

func TestWithStub(t *testing.T) {
    stub := &StubUserRepository{
        UserToReturn: &User{ID: 1, Name: "Test User"},
        ErrorToReturn: nil,
    }

    service := NewUserService(stub)
    user, err := service.GetUser(1)

    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if user.Name != "Test User" {
        t.Errorf("got %q, want %q", user.Name, "Test User")
    }
}
```

### 3. Fake Implementation - Working Alternative

```go
// InMemoryUserRepository is a fake that actually works
type InMemoryUserRepository struct {
    users   map[int]*User
    nextID  int
}

func NewInMemoryUserRepository() *InMemoryUserRepository {
    return &InMemoryUserRepository{
        users:  make(map[int]*User),
        nextID: 1,
    }
}

func (r *InMemoryUserRepository) GetByID(id int) (*User, error) {
    user, exists := r.users[id]
    if !exists {
        return nil, errors.New("user not found")
    }
    return user, nil
}

func (r *InMemoryUserRepository) Save(user *User) error {
    if user.ID == 0 {
        user.ID = r.nextID
        r.nextID++
    }
    r.users[user.ID] = user
    return nil
}

func (r *InMemoryUserRepository) Delete(id int) error {
    delete(r.users, id)
    return nil
}

// Tests can use this fake for integration-like testing
func TestUserService_WithFake(t *testing.T) {
    repo := NewInMemoryUserRepository()
    service := NewUserService(repo)

    // Create user
    user := &User{Name: "John", Email: "john@example.com"}
    repo.Save(user)

    // Retrieve user
    retrieved, err := service.GetUser(user.ID)
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }

    if retrieved.Name != "John" {
        t.Errorf("got name %q, want %q", retrieved.Name, "John")
    }
}
```

## 🔧 Using gomock (Code Generation)

`gomock` automatically generates mocks from interfaces.

### Installation

```bash
go install github.com/golang/mock/mockgen@latest
```

### Generate Mocks

```bash
mockgen -source=user.go -destination=mocks/mock_user.go -package=mocks
```

### Example with gomock

=== "user.go"
```go
package user

    type Database interface {
        Query(sql string) ([]map[string]interface{}, error)
        Exec(sql string) error
    }
    ```

=== "Generated mock"
`bash
    mockgen -source=user.go -destination=mocks/mock_database.go -package=mocks
    `

=== "user_test.go"
```go
package user

    import (
        "testing"

        "github.com/golang/mock/gomock"
        "yourproject/mocks"
    )

    func TestDatabaseQuery(t *testing.T) {
        ctrl := gomock.NewController(t)
        defer ctrl.Finish()

        mockDB := mocks.NewMockDatabase(ctrl)

        // Set expectations
        mockDB.EXPECT().
            Query("SELECT * FROM users").
            Return([]map[string]interface{}{
                {"id": 1, "name": "John"},
            }, nil).
            Times(1)

        // Use mock
        results, err := mockDB.Query("SELECT * FROM users")

        if err != nil {
            t.Fatalf("unexpected error: %v", err)
        }

        if len(results) != 1 {
            t.Errorf("expected 1 result, got %d", len(results))
        }
    }
    ```

## 📊 Real-World Example: Payment Service

=== "payment.go"
```go
package payment

    import "errors"

    type PaymentGateway interface {
        Charge(amount float64, cardToken string) (string, error)
        Refund(transactionID string, amount float64) error
    }

    type PaymentService struct {
        gateway PaymentGateway
    }

    func NewPaymentService(gateway PaymentGateway) *PaymentService {
        return &PaymentService{gateway: gateway}
    }

    func (p *PaymentService) ProcessPayment(amount float64, cardToken string) (string, error) {
        if amount <= 0 {
            return "", errors.New("invalid amount")
        }
        if cardToken == "" {
            return "", errors.New("card token required")
        }

        return p.gateway.Charge(amount, cardToken)
    }

    func (p *PaymentService) ProcessRefund(transactionID string, amount float64) error {
        if transactionID == "" {
            return errors.New("transaction ID required")
        }
        if amount <= 0 {
            return errors.New("invalid refund amount")
        }

        return p.gateway.Refund(transactionID, amount)
    }
    ```

=== "payment_test.go"
```go
package payment

    import (
        "errors"
        "testing"
    )

    type MockPaymentGateway struct {
        ChargeFunc  func(amount float64, cardToken string) (string, error)
        RefundFunc  func(transactionID string, amount float64) error
    }

    func (m *MockPaymentGateway) Charge(amount float64, cardToken string) (string, error) {
        if m.ChargeFunc != nil {
            return m.ChargeFunc(amount, cardToken)
        }
        return "txn_123", nil
    }

    func (m *MockPaymentGateway) Refund(transactionID string, amount float64) error {
        if m.RefundFunc != nil {
            return m.RefundFunc(transactionID, amount)
        }
        return nil
    }

    func TestProcessPayment_Success(t *testing.T) {
        mock := &MockPaymentGateway{
            ChargeFunc: func(amount float64, cardToken string) (string, error) {
                if amount != 99.99 {
                    t.Errorf("expected amount 99.99, got %.2f", amount)
                }
                if cardToken != "tok_123" {
                    t.Errorf("expected token tok_123, got %s", cardToken)
                }
                return "txn_456", nil
            },
        }

        service := NewPaymentService(mock)
        txnID, err := service.ProcessPayment(99.99, "tok_123")

        if err != nil {
            t.Fatalf("unexpected error: %v", err)
        }
        if txnID != "txn_456" {
            t.Errorf("expected txn_456, got %s", txnID)
        }
    }

    func TestProcessPayment_GatewayError(t *testing.T) {
        mock := &MockPaymentGateway{
            ChargeFunc: func(amount float64, cardToken string) (string, error) {
                return "", errors.New("insufficient funds")
            },
        }

        service := NewPaymentService(mock)
        _, err := service.ProcessPayment(99.99, "tok_123")

        if err == nil {
            t.Error("expected error from gateway")
        }
    }

    func TestProcessPayment_InvalidAmount(t *testing.T) {
        mock := &MockPaymentGateway{}
        service := NewPaymentService(mock)

        _, err := service.ProcessPayment(-10, "tok_123")
        if err == nil {
            t.Error("expected error for negative amount")
        }
    }

    func TestProcessRefund(t *testing.T) {
        refundCalled := false
        mock := &MockPaymentGateway{
            RefundFunc: func(transactionID string, amount float64) error {
                refundCalled = true
                if transactionID != "txn_123" {
                    t.Errorf("expected txn_123, got %s", transactionID)
                }
                return nil
            },
        }

        service := NewPaymentService(mock)
        err := service.ProcessRefund("txn_123", 50.00)

        if err != nil {
            t.Fatalf("unexpected error: %v", err)
        }
        if !refundCalled {
            t.Error("refund was not called")
        }
    }
    ```

## 🎯 Best Practices

### 1. Design for Testability

```go
// ❌ Bad: Hard to test (concrete dependency)
type Service struct {
    db *sql.DB
}

// ✅ Good: Easy to test (interface)
type Service struct {
    repo Repository
}
```

### 2. Use Constructor Injection

```go
// ✅ Good: Dependencies passed in
func NewService(repo Repository, logger Logger) *Service {
    return &Service{
        repo:   repo,
        logger: logger,
    }
}
```

### 3. Keep Mocks Simple

```go
// ❌ Bad: Overly complex mock
type ComplexMock struct {
    calls map[string]int
    mutex sync.Mutex
    // ... too much logic
}

// ✅ Good: Simple mock
type SimpleMock struct {
    ReturnValue string
    ReturnError error
}
```

### 4. Don't Mock Everything

```go
// ❌ Bad: Mocking pure functions
func TestSum(t *testing.T) {
    // No need to mock addition!
}

// ✅ Good: Mock external dependencies
func TestUserService(t *testing.T) {
    mockDB := &MockDatabase{} // Mock database
    service := NewUserService(mockDB)
}
```

## 📚 Summary

| Approach         | When to Use            | Pros                          | Cons                |
| ---------------- | ---------------------- | ----------------------------- | ------------------- |
| **Manual Mocks** | Simple interfaces      | Full control, no dependencies | More code to write  |
| **testify/mock** | Complex scenarios      | Powerful assertions           | Extra dependency    |
| **gomock**       | Large codebases        | Auto-generated                | Requires build step |
| **Fake**         | Integration-like tests | Realistic behavior            | More complex        |

## 🔗 Next Steps

- Learn about [Integration Tests](integration-tests.md) to test real dependencies
- Back to [Unit Tests](unit-tests.md) or [Table-Driven Tests](table-driven-tests.md)

---

_Mocking is essential for fast, reliable, and isolated unit tests!_
