# `*` and `&` Explained: Go and C++

This guide covers the four rules about `*` and `&`, with code in **Go** and **C++**. Both languages use the same two symbols in almost the same way, so learning them side by side makes both easier.

## Are the four statements correct?

| # | Your statement | Verdict | Note |
|---|---|---|---|
| 1 | `*` in a type → a pointer | ✅ Correct | `*int` means "pointer to an int" |
| 2 | `*` in an expression → reads the value | ✅ Correct, with one addition | It can also **write** the value (`*p = 5`) |
| 3 | `&` when a variable doesn't have `*`, it holds the address | ⚠️ Needs a fix | A variable **without** `*` holds a **value**. `&` is what **produces** its address. |
| 4 | Don't write `&` if the variable is already a pointer | ✅ Correct | One rare exception, see Case 4 |

### The corrected version

1. **`*` in a type** means "pointer to that type". The variable holds an **address**.
2. **`*` in front of a pointer in an expression** means "follow the address" to **read or write** the value stored there.
3. **`&` in front of a normal variable** means "give me its **address**". The result is a pointer.
4. **Don't put `&` in front of something that is already a pointer.** You would get a pointer to a pointer (`**T`).

The idea behind all four: a **normal variable holds a value**. A **pointer variable holds an address**. `&` turns a value-variable into an address. `*` follows an address back to the value.

```
 age (int)          p (*int)
┌────────┐        ┌────────┐
│   20   │ ◄───── │ 0xC001 │   p = &age   (p holds the ADDRESS of age)
└────────┘        └────────┘
  0xC001            *p  → 20 (follow the address, read the value)
```

---

## Case 1: `*` in a type → "a pointer to…"

### Description

When `*` appears next to a **type name**, it is part of the type. `*Booking` (Go) or `Booking*` (C++) is a type of its own: "an address where a Booking lives".

You see this in three places:
- a **variable** declaration
- a function **parameter**
- a function **return type**

A pointer can also hold **nothing**: `nil` in Go, `nullptr` in C++. A plain struct value can never be nil. That is one big reason pointers are used.

### Go

```go
package main

import "fmt"

type Booking struct {
	Quantity int
}

// "*Booking" in a PARAMETER type: receives a pointer to a Booking
func show(b *Booking) {
	fmt.Println("Quantity:", b.Quantity)
}

// "*Booking" in a RETURN type: returns a pointer to a Booking, or nil
func find(found bool) *Booking {
	if !found {
		return nil // only pointers can be nil
	}
	return &Booking{Quantity: 2}
}

func main() {
	var b *Booking        // "*Booking" in a VARIABLE type: currently points at nothing
	fmt.Println(b == nil) // true

	b = find(true)
	show(b) // Quantity: 2

	fmt.Println(find(false) == nil) // true
}
```

### C++

```cpp
#include <iostream>

struct Booking {
    int quantity;
};

// "Booking*" in a PARAMETER type
void show(Booking* b) {
    std::cout << "Quantity: " << b->quantity << "\n";
}

// "Booking*" in a RETURN type
Booking* find(bool found) {
    if (!found) {
        return nullptr;          // pointers can be null
    }
    return new Booking{2};       // allocated on the heap
}

int main() {
    Booking* b = nullptr;                  // pointer to nothing
    std::cout << (b == nullptr) << "\n";   // 1 (true)

    b = find(true);
    show(b);                               // Quantity: 2
    delete b;                              // C++ makes YOU free heap memory. Go does not.

    std::cout << (find(false) == nullptr) << "\n"; // 1 (true)
}
```

### What to notice

- In Go the `*` goes **before** the type (`*Booking`). In C++ it goes **after** (`Booking*`). The meaning is the same.
- A pointer variable holds an **address**, not a Booking. Until you give it one, it is `nil` / `nullptr`.
- `[]*Booking` in Go (or `std::vector<Booking*>` in C++) is a list of pointers. This is the type `GetByUserID` returns in GoTickets.
- In GoTickets, `db *gorm.DB` and `service *service` are pointer-typed fields. Everyone shares one DB object instead of copying it.

---

## Case 2: `*` in an expression → "follow the address"

### Description

When `*` appears in front of a **pointer variable** in normal code (not in a type), it means **dereference**: "go to the address stored in this pointer and work with what is there".

You can use it to:
- **read** the value: `x := *p`
- **write** the value: `*p = 5`

If the pointer is `nil` / `nullptr`, following it **crashes**: a panic in Go, undefined behavior in C++. Always make sure a pointer points at something first.

### Go

```go
package main

import "fmt"

type Booking struct {
	Quantity int
}

func main() {
	age := 20
	p := &age // p holds the address of age

	fmt.Println(*p)  // READ  through the pointer → 20
	*p = 21          // WRITE through the pointer
	fmt.Println(age) // 21 (the original changed!)

	// With structs, Go follows the pointer for you when you use "."
	b := &Booking{Quantity: 2}
	fmt.Println(b.Quantity)     // 2  (Go writes (*b).Quantity for you)
	fmt.Println((*b).Quantity)  // 2  (the long form, same thing)

	*b = Booking{Quantity: 5}   // replace the WHOLE struct through the pointer
	fmt.Println(b.Quantity)     // 5

	// var nothing *int
	// fmt.Println(*nothing)    // PANIC: nil pointer dereference
}
```

### C++

```cpp
#include <iostream>

struct Booking {
    int quantity;
};

int main() {
    int age = 20;
    int* p = &age;                 // p holds the address of age

    std::cout << *p << "\n";       // READ through the pointer → 20
    *p = 21;                       // WRITE through the pointer
    std::cout << age << "\n";      // 21 (the original changed!)

    Booking booking{2};
    Booking* b = &booking;

    std::cout << b->quantity << "\n";     // 2  (-> follows the pointer, then picks the field)
    std::cout << (*b).quantity << "\n";   // 2  (the long form, same thing)

    *b = Booking{5};                      // replace the WHOLE struct through the pointer
    std::cout << b->quantity << "\n";     // 5
}
```

### What to notice

- The **same symbol** `*` does two different jobs depending on where it sits:
  - next to a **type** (`var p *int`, `int* p`) → "p is a pointer" (Case 1)
  - in front of a **variable** in code (`*p`) → "follow the address" (Case 2)
- **Go** lets you write `b.Quantity` on a pointer. **C++** needs `b->quantity`. Both do the same thing: follow the pointer, then access the field.
- Writing through a pointer is how GORM fills in your struct: after `Create(&booking)`, `booking.ID` is set because GORM wrote through the pointer.

---

## Case 3: `&` in front of a normal variable → "give me its address"

### Description

A normal variable (`count := 1`) holds the **value** itself. `&count` produces the **address** of that variable. Use `&` when you have a plain value and something wants a pointer: usually a function that must **fill in** or **change** your variable.

> **This is the fix to your statement 3.** A variable without `*` in its type does not hold an address. It holds a value. `&` is the thing that gets you the address.

### Go

```go
package main

import "fmt"

type Booking struct {
	Quantity int
}

// wants a POINTER, so it can change the caller's variable
func increase(n *int) {
	*n = *n + 1
}

func fill(b *Booking) {
	b.Quantity = 7
}

func main() {
	count := 1 // a plain int: holds the VALUE 1
	// increase(count) // compile error: cannot use count (variable of type int) as *int value

	increase(&count)   // & gives increase() the ADDRESS of count
	fmt.Println(count) // 2

	var booking Booking // a plain Booking value, all zeros
	fill(&booking)      // like r.db.First(&booking, id) in GoTickets
	fmt.Println(booking.Quantity) // 7

	// & also works directly on a struct literal: create it and take its address
	b := &Booking{Quantity: 3}
	fmt.Println(b.Quantity) // 3
}
```

### C++

```cpp
#include <iostream>

struct Booking {
    int quantity;
};

void increase(int* n) {
    *n = *n + 1;
}

void fill(Booking* b) {
    b->quantity = 7;
}

int main() {
    int count = 1;                     // a plain int: holds the VALUE 1
    // increase(count);                // compile error: int cannot convert to int*

    increase(&count);                  // & gives increase() the ADDRESS of count
    std::cout << count << "\n";        // 2

    Booking booking{0};
    fill(&booking);
    std::cout << booking.quantity << "\n";   // 7
}
```

### A C++ trap: `&` has a second meaning

In C++, `&` next to a **type** means a **reference**, which is a different feature:

```cpp
void increase(int& n) {   // "int&" in a type = reference (NOT address-of)
    n = n + 1;            // no * needed inside
}

int main() {
    int count = 1;
    increase(count);      // no & needed when calling
    std::cout << count;   // 2
}
```

| Where `&` appears | Meaning in C++ |
|---|---|
| In an **expression** (`&count`) | address-of (same as Go) |
| Next to a **type** (`int&`) | a reference (Go has no equivalent) |

Go has no references, so in Go `&` **only** means address-of.

### What to notice

- The pattern is always: **have a value + need a pointer → add `&`**.
- The compiler tells you when you get it wrong, so the rule is easy to check.
- In GoTickets, `r.db.First(&booking, id)` and `c.Bind(&req)` both use this: `booking` and `req` are plain values, and the library fills them in.

---

## Case 4: don't put `&` on something that's already a pointer

### Description

If a variable is **already a pointer**, it already holds an address. Writing `&` again takes the address **of the pointer variable itself**, which gives you a **pointer to a pointer** (`**T`). Most functions expect `*T`, so the code will not compile.

**Quick check:** look at the type of your variable.
- Type has no `*` → it is a value → add `&` if a pointer is needed.
- Type has a `*` → it is already a pointer → pass it as-is.

### Go

```go
package main

import "fmt"

type Booking struct {
	Quantity int
}

func fill(b *Booking) {
	b.Quantity = 7
}

func main() {
	value := Booking{}      // type: Booking   (no *)  → a value
	ptr := &Booking{}       // type: *Booking  (has *) → already a pointer

	fill(&value) // value is NOT a pointer → & needed
	fill(ptr)    // ptr IS a pointer       → no &

	// fill(&ptr) // compile error, something like:
	//            // cannot use &ptr (value of type **Booking) as *Booking value in argument to fill

	fmt.Println(value.Quantity, ptr.Quantity) // 7 7
}
```

The GoTickets version of the same mistake:

```go
func (r *repository) Create(booking *Booking) error {
	return r.db.Create(booking).Error     // ✅ booking is already *Booking
	// return r.db.Create(&booking).Error // ❌ would pass **Booking
}
```

### C++

```cpp
#include <iostream>

struct Booking {
    int quantity;
};

void fill(Booking* b) {
    b->quantity = 7;
}

int main() {
    Booking value{0};          // type: Booking   → a value
    Booking* ptr = &value;     // type: Booking*  → already a pointer

    fill(&value);              // value is NOT a pointer → & needed
    fill(ptr);                 // ptr IS a pointer       → no &

    // fill(&ptr);             // error: cannot convert Booking** to Booking*

    std::cout << value.quantity << "\n";   // 7
}
```

### What to notice

- `**T` (pointer to pointer) really exists in both languages. It is just rarely what you want.
- **Rare exception:** a few functions legitimately want `**T`, for example when a function needs to make *your* pointer point somewhere new. In Go this appears when decoding JSON into a pointer variable (`var p *Booking; json.Unmarshal(data, &p)`). If a function's documentation or error message asks for `**T`, then `&` on a pointer is correct. Otherwise, don't.

---

## Quick decision guide

Look at **what the function expects** and **what you have**:

| Function expects | You have | What to write | Example |
|---|---|---|---|
| `*T` | a value `T` | add `&` | `fill(&booking)` |
| `*T` | a pointer `*T` | pass as-is | `fill(ptr)` |
| `T` | a pointer `*T` | add `*` to read the value | `show(*ptr)` |
| `T` | a value `T` | pass as-is (a copy is made) | `show(booking)` |

## Go vs C++ differences worth knowing

| Topic | Go | C++ |
|---|---|---|
| Access a field through a pointer | `b.Quantity` (automatic) | `b->quantity` |
| Nothing / empty pointer | `nil` | `nullptr` |
| Memory cleanup | Automatic (garbage collector) | You call `delete` for `new` |
| Pointer arithmetic (`p + 1`) | Not allowed | Allowed |
| `&` next to a type | Not used | Means a reference |

### Returning the address of a local variable

This is safe in Go and a bug in C++:

```go
// Go: safe. Go keeps b alive because a pointer to it escapes.
func newBooking() *Booking {
	b := Booking{Quantity: 2}
	return &b
}
```

```cpp
// C++: BUG. b is destroyed when the function ends, so the pointer dangles.
Booking* newBooking() {
    Booking b{2};
    return &b;
}
```

This is why `GetByID` in GoTickets can safely do `var booking Booking … return &booking, nil`.

## One-line summary

> **`*` in a type** = "pointer to".  
> **`*` in code** = "follow the address".  
> **`&` on a value** = "get its address".  
> **`&` on a pointer** = almost always a mistake.
