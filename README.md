# Evolution of Go Error Handling (2018–2025)

**Topic:** Error Handling Without Exceptions: The Evolution of Go's Error Model

- **University:** ASOIU
- **Subject:** Modern Programming Language
- **Group:** M422-E3.26
- **Supervisor:** Farid Cafarov

## Author and work done

**Tabiba Ismayilova**

| Work done | File |
|---|---|
| Python solution with exceptions | `order.py` |
| Go solution with `if err != nil` | `basic.go` |
| Go solution with sentinel errors, `%w`, `errors.Is` and `errors.As` | `advanced.go` |
| Table-driven tests | `order_test.go` |
| Examples of a compile error and ignored errors | `examples/` |

## Task

The program reads an order file and calculates the total price. Each line has the form `name,quantity,price`, and the price is in cents. The same problem is solved in three ways.

| File | Content |
|---|---|
| `order.py` | Python: exceptions (`OSError`, `ValueError`) |
| `basic.go` | Go: `if err != nil` |
| `advanced.go` | Go: sentinel errors, `%w`, `errors.Is`, `errors.As` |
| `order_test.go` | Table-driven tests |
| `examples/` | A compile error and ignored errors |

## How to run

You need Go 1.22 or newer and Python 3.

```bash
python3 order.py order.txt   # total: 1200 cents
go test -v -cover
go vet ./...
```

Examples (they contain mistakes on purpose):

```bash
go run examples/compile_error/main.go     # does not compile
go run examples/ignored_error/main.go     # the os.Remove error is lost
go run examples/unchecked_error/main.go   # the second err is not checked
```
