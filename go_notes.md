# Go Language Notes

## Core Concepts

- Go has **no classes or objects** — it uses packages and structs instead.
- Every Go file belongs to a **package**, declared at the top: `package main`
- The `main` package is the entry point of an executable program.

---

## Packages & Imports

```go
import (
    "fmt"
    "math"
)
```

- `fmt` is the standard library for formatted I/O (print, scan, etc.)
- **Exported identifiers** (public) start with a **capital letter**: `fmt.Println`
- **Unexported identifiers** (private, package-only) start with a lowercase letter: `myVar`

---

## Comments

```go
// Single-line comment

/*
   Multi-line comment
*/
```

---

## Variables

```go
// Full declaration (can be used outside functions)
var name string = "Alice"
var age int = 25

// Type inferred
var name = "Alice"

// Short declaration (only inside functions)
name := "Alice"

// Declare then assign
var name string
name = "Alice"

// Multiple variables on one line
var x, y int = 10, 20
a, b := 1, 2
```

> **Note:** `var` can be used at the package (global) level. `:=` is only valid inside functions.

---

## Constants

```go
const Pi = 3.14          // type inferred
const Pi float64 = 3.14  // explicit type

// Multiple constants
const (
    StatusOK    = 200
    StatusError = 500
)
```

---

## Output Functions

| Function | Behaviour |
|----------|-----------|
| `fmt.Print(a, b)` | Prints args; adds space between non-string adjacent args |
| `fmt.Println(a, b)` | Adds space between all args and a newline at the end |
| `fmt.Printf(format, ...)` | Formatted output (C-style) |

**Common format verbs:**

| Verb | Meaning |
|------|---------|
| `%v` | Default value representation |
| `%T` | Type of the value |
| `%d` | Integer |
| `%f` | Float |
| `%s` | String |
| `%t` | Boolean |
| `%p` | Pointer |
| `\n` | Newline |

```go
fmt.Printf("Name: %v, Type: %T\n", name, name)
```

---

## Data Types

| Category | Types |
|----------|-------|
| Boolean | `bool` |
| Integer | `int`, `int8`, `int16`, `int32`, `int64` |
| Unsigned | `uint`, `uint8`, `uint16`, `uint32`, `uint64` |
| Float | `float32`, `float64` |
| Complex | `complex64`, `complex128` |
| String | `string` |
| Byte | `byte` (alias for `uint8`) |
| Rune | `rune` (alias for `int32`, represents a Unicode code point) |

> Zero values: `0` for numerics, `false` for bool, `""` for string, `nil` for pointers/slices/maps.

---

## Arrays

Fixed-size, same-type elements. Size is part of the type.

```go
// With var
var arr = [3]int{1, 2, 3}

// Short declaration
arr := [3]int{10, 20, 30}

// Let compiler count
arr := [...]int{1, 2, 3}

// Access & assign
arr[0] = 99
fmt.Println(len(arr)) // length
```

---

## Slices

Dynamic, flexible view into an array.

```go
// From array literal
s := []int{1, 2, 3}

// Using make(type, length, capacity)
s := make([]int, 3, 5)

// Access & modify
s[0] = 10

// Append element(s) or another slice
s = append(s, 4, 5)
s = append(s1, s2...)   // ... unpacks s2

// Sub-slice (shares underlying array)
sub := s[1:3]   // index 1 up to (not including) 3

// Copy (independent)
dst := make([]int, len(src))
copy(dst, src)

// Length & capacity
fmt.Println(len(s), cap(s))
```

> `...` (variadic/spread operator) is required when appending one slice into another.

---

## Conditionals

```go
if x > 10 {
    fmt.Println("big")
} else if x == 10 {
    fmt.Println("equal")
} else {
    fmt.Println("small")
}

// Short statement in if
if val := compute(); val > 0 {
    fmt.Println(val)
}
```

### Switch

```go
switch x {
case 1, 2, 3:         // multiple values in one case
    fmt.Println("low")
case 4:
    fmt.Println("four")
default:
    fmt.Println("other")
}
```

- **No `break` needed** — cases don't fall through by default.
- Use `fallthrough` to explicitly fall to the next case.

---

## Loops

Go has **only one loop keyword: `for`**.

```go
// Classic C-style
for i := 0; i < 5; i++ { }

// While-style
for x < 100 { x *= 2 }

// Infinite loop
for { }

// Range over array/slice
for index, value := range arr {
    fmt.Println(index, value)
}

// Range — index only
for i := range arr { }

// Range — value only
for _, v := range arr { }
```

---

## Functions

```go
// Basic
func add(a int, b int) int {
    return a + b
}

// Shared type for params
func add(a, b int) int { ... }

// Multiple return values
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}

// Named return values (bare return)
func minMax(arr []int) (min, max int) {
    min, max = arr[0], arr[0]
    for _, v := range arr {
        if v < min { min = v }
        if v > max { max = v }
    }
    return   // returns min and max automatically
}

// Variadic function
func sum(nums ...int) int {
    total := 0
    for _, n := range nums { total += n }
    return total
}
```

---

## Structs

Structs are Go's substitute for classes.

```go
type Person struct {
    Name string
    Age  int
}

// Declare and assign fields
var p Person
p.Name = "Alice"
p.Age  = 30

// Struct literal
p1 := Person{Name: "Bob", Age: 25}

// Anonymous struct
point := struct{ X, Y int }{X: 1, Y: 2}
```

### Methods on Structs

```go
// Value receiver
func (p Person) Greet() string {
    return "Hi, I'm " + p.Name
}

// Pointer receiver (can modify the struct)
func (p *Person) Birthday() {
    p.Age++
}

p1.Greet()
p1.Birthday()
```

---

## Maps

Key-value store; keys must be comparable types.

```go
// Map literal
m := map[string]int{"a": 1, "b": 2}

// With var
var m = map[string]int{"a": 1}

// Using make
m := make(map[string]int)

// Assign & access
m["key"] = 42
val := m["key"]

// Check existence
val, ok := m["key"]   // ok is false if key doesn't exist

// Delete
delete(m, "key")

// Iterate
for k, v := range m {
    fmt.Println(k, v)
}
```

---

## Pointers

```go
x := 10
p := &x          // p is a pointer to x
fmt.Println(*p)  // dereference: prints 10
*p = 20          // modifies x through the pointer
```

---

## Error Handling

```go
result, err := someFunc()
if err != nil {
    fmt.Println("Error:", err)
    return
}
```

- Go has no exceptions; errors are plain values returned from functions.
- Use `fmt.Errorf("message: %w", err)` to wrap errors.

---

## Interfaces

```go
type Animal interface {
    Sound() string
    Move()
}

type Dog struct{ Name string }

func (d Dog) Sound() string { return "Woof" }
func (d Dog) Move()         { fmt.Println("runs") }

var a Animal = Dog{Name: "Rex"}
fmt.Println(a.Sound())
```

- A type **implicitly** satisfies an interface by implementing all its methods.
- No `implements` keyword needed.

---

## Goroutines & Channels (Concurrency Basics)

```go
// Launch a goroutine
go myFunc()

// Channel
ch := make(chan int)
go func() { ch <- 42 }()   // send
val := <-ch                 // receive

// Buffered channel
ch := make(chan int, 5)
```

---

## Defer

Deferred calls run **after** the surrounding function returns, in LIFO order.

```go
func readFile() {
    f, _ := os.Open("file.txt")
    defer f.Close()   // runs when readFile() exits
    // ... use f
}
```

---

## Quick Reference Cheatsheet

| Concept | Syntax |
|---------|--------|
| Package | `package main` |
| Import | `import "fmt"` or `import ("fmt"; "math")` |
| Variable | `var x int = 5` or `x := 5` |
| Constant | `const Pi = 3.14` |
| Array | `[3]int{1,2,3}` |
| Slice | `[]int{1,2,3}` or `make([]int, len, cap)` |
| Map | `map[string]int{}` or `make(map[string]int)` |
| Struct | `type S struct { Field Type }` |
| Function | `func name(p Type) RetType { }` |
| Loop | `for i, v := range slice { }` |
| Goroutine | `go func()` |
| Channel | `ch := make(chan int)` |
| Defer | `defer f()` |
| Error | `if err != nil { return err }` |
