# Unit Tests di Go

Unit test adalah fondasi dari strategi testing yang solid. Di Go, menulis unit test sangatlah mudah dan sudah built-in dengan package `testing`.

## 🎯 Apa itu Unit Test?

Unit test memvalidasi perilaku **satu unit** kode (biasanya function atau method) secara terisolasi dari dependencies-nya.

### Karakteristik Utama:
- ✅ Eksekusi cepat
- ✅ Tanpa dependencies eksternal (database, API, file system)
- ✅ Hasil yang deterministik
- ✅ Mudah dimaintain

## 📝 Struktur Dasar

### Konvensi Penamaan File

File test harus diakhiri dengan `_test.go`:

```
calculator.go       → implementasi
calculator_test.go  → tests
```

### Penamaan Fungsi Test

Fungsi test harus dimulai dengan `Test` dan menerima `*testing.T`:

```go
func TestFunctionName(t *testing.T) {
    // Kode test
}
```

## ✍️ Menulis Unit Test Pertama

### Contoh: Kalkulator Sederhana

=== "calculator.go"
    ```go
    package calculator

    // Add mengembalikan jumlah dua integer
    func Add(a, b int) int {
        return a + b
    }

    // Subtract mengembalikan selisih dua integer
    func Subtract(a, b int) int {
        return a - b
    }

    // Divide mengembalikan hasil bagi dua integer
    func Divide(a, b int) (int, error) {
        if b == 0 {
            return 0, errors.New("pembagian dengan nol")
        }
        return a / b, nil
    }
    ```

=== "calculator_test.go"
    ```go
    package calculator

    import "testing"

    func TestAdd(t *testing.T) {
        result := Add(2, 3)
        expected := 5

        if result != expected {
            t.Errorf("Add(2, 3) = %d; ingin %d", result, expected)
        }
    }

    func TestSubtract(t *testing.T) {
        result := Subtract(10, 3)
        expected := 7

        if result != expected {
            t.Errorf("Subtract(10, 3) = %d; ingin %d", result, expected)
        }
    }

    func TestDivide(t *testing.T) {
        result, err := Divide(10, 2)
        if err != nil {
            t.Fatalf("Divide(10, 2) mengembalikan error tak terduga: %v", err)
        }

        expected := 5
        if result != expected {
            t.Errorf("Divide(10, 2) = %d; ingin %d", result, expected)
        }
    }

    func TestDivideByZero(t *testing.T) {
        _, err := Divide(10, 0)
        if err == nil {
            t.Error("Divide(10, 0) seharusnya mengembalikan error tapi mendapat nil")
        }
    }
    ```

## 🏃 Menjalankan Tests

### Jalankan semua test di package saat ini:
```bash
go test
```

### Jalankan dengan output verbose:
```bash
go test -v
```

### Jalankan test tertentu:
```bash
go test -run TestAdd
```

### Jalankan dengan coverage:
```bash
go test -cover
go test -coverprofile=coverage.out
go tool cover -html=coverage.out
```

## 🛠️ Metode Testing

### t.Error vs t.Fatal

```go
func TestExample(t *testing.T) {
    // t.Error: Laporkan error tapi lanjutkan test
    if result != expected {
        t.Errorf("dapat %v, ingin %v", result, expected)
    }

    // t.Fatal: Laporkan error dan hentikan test segera
    if err != nil {
        t.Fatalf("error tak terduga: %v", err)
    }
}
```

cd "/Users/boykurniawan/Documents/DATA BOY/JNS/github.io" && cat > docs/golang/index.md << 'EOF'
# Playbook Golang

Selamat datang di playbook Golang yang komprehensif! Bagian ini mencakup topik-topik esensial untuk developer Go.

## 🧪 Strategi Testing

Testing sangat penting untuk menjaga aplikasi Go yang andal dan robust. Panduan strategi testing kami mencakup:

- **[Unit Tests](testing-strategy/unit-tests.md)** - Belajar menulis unit test yang efektif dengan package `testing` standar
- **[Table-Driven Tests](testing-strategy/table-driven-tests.md)** - Kuasai idiom Go untuk test coverage yang komprehensif
- **[Mocking](testing-strategy/mocking.md)** - Mock dependencies dengan interface dan library populer
- **[Integration Tests](testing-strategy/integration-tests.md)** - Test interaksi komponen dan dependencies eksternal

## 🎯 Jalur Pembelajaran

Jika Anda baru dalam testing di Go, kami merekomendasikan urutan berikut:

1. Mulai dengan **Unit Tests** untuk memahami dasar-dasarnya
2. Pelajari **Table-Driven Tests** untuk penulisan test yang efisien
3. Kuasai **Mocking** untuk testing dengan dependencies
4. Lengkapi dengan **Integration Tests** untuk end-to-end testing

## 📚 Topik Tambahan (Segera Hadir)

- Concurrency Patterns
- Microservices Architecture
- REST API Development
- Performance Optimization
- Database Integration

---

_Siap memulai? Mulai dengan [Unit Tests](testing-strategy/unit-tests.md)_nmap
EOF! tip "Kapan menggunakan mana?"
    - Gunakan `t.Error` saat error tidak menghalangi testing lebih lanjut
    - Gunakan `t.Fatal` saat error membuat testing lebih lanjut tidak berarti

### Fungsi Helper

Tandai fungsi helper untuk meningkatkan error reporting:

```go
func assertEqual(t *testing.T, got, want int) {
    t.Helper() // Baris ini menandai fungsi sebagai test helper
    if got != want {
        t.Errorf("dapat %d, ingin %d", got, want)
    }
}

func TestWithHelper(t *testing.T) {
    result := Add(2, 3)
    assertEqual(t, result, 5) // Error akan menunjuk ke baris ini, bukan di dalam assertEqual
}
```

## 🎨 Best Practices

### 1. Test Satu Hal pada Satu Waktu

```go
// ❌ Buruk: Testing banyak hal
func TestCalculator(t *testing.T) {
    if Add(2, 3) != 5 {
        t.Error("penjumlahan gagal")
    }
    if Subtract(5, 2) != 3 {
        t.Error("pengurangan gagal")
    }
}

// ✅ Baik: Test terpisah
func TestAdd(t *testing.T) {
    if Add(2, 3) != 5 {
        t.Error("Add(2, 3) seharusnya mengembalikan 5")
    }
}

func TestSubtract(t *testing.T) {
    if Subtract(5, 2) != 3 {
        t.Error("Subtract(5, 2) seharusnya mengembalikan 3")
    }
}
```

### 2. Gunakan Nama yang Deskriptif

```go
// ❌ Buruk
func TestFunction1(t *testing.T) { }

// ✅ Baik
func TestAddPositiveNumbers(t *testing.T) { }
func TestAddNegativeNumbers(t *testing.T) { }
func TestAddZero(t *testing.T) { }
```

### 3. Test Edge Cases

```go
func TestStringLength(t *testing.T) {
    tests := []struct{
        name     string
        input    string
        expected int
    }{
        {"string kosong", "", 0},
        {"satu karakter", "a", 1},
        {"string normal", "hello", 5},
        {"unicode", "你好", 2},
        {"dengan spasi", "hello world", 11},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := len([]rune(tt.input))
            if result != tt.expected {
                t.Errorf("dapat %d, ingin %d", result, tt.expected)
            }
        })
    }
}
```

## 📚 Kesimpulan

| Aspek | Poin Utama |
|-------|-----------|
| **Penamaan file** | `*_test.go` |
| **Penamaan fungsi** | `TestXxx(*testing.T)` |
| **Jalankan test** | `go test`, `go test -v`, `go test -cover` |
| **Error reporting** | `t.Error()` untuk non-fatal, `t.Fatal()` untuk fatal |
| **Best practices** | Satu test per fungsi, nama deskriptif, test edge cases |

## 🔗 Langkah Selanjutnya

Setelah memahami unit tests, pelajari [Table-Driven Tests](table-driven-tests.md) untuk menulis test yang lebih efisien dan komprehensif!

---

_Perlu test kode dengan dependencies? Lihat [Mocking](mocking.md)!_
