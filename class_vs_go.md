# Classes in Other Languages vs Go

Go has **no `class` keyword**. You get the same results with a few smaller pieces that work together. This guide compares each piece with C++, JavaScript, C#, and Python, using examples from the `booking` domain of GoTickets.

## Quick Map

| # | Other languages | Go | Example in GoTickets |
|---|---|---|---|
| 1 | `class` | `struct` | `type repository struct { db *gorm.DB }` |
| 2 | Methods inside the class | Functions with a receiver, written outside the struct | `func (r *repository) Create(booking *Booking) error` |
| 3 | `this` / `self` | The receiver (`r`) | `r.db.Create(booking)` |
| 4 | `new Repository(db)` | `NewRepository(db)` constructor function | `repo := NewRepository(db)` |
| 5 | `interface` (must say `implements`) | `interface` (satisfied automatically) | `type Repository interface { Create(...) error ... }` |

**Contents**

1. [class → struct](#1-class--struct)
2. [Methods inside the class → receiver functions outside](#2-methods-inside-the-class--receiver-functions-outside)
3. [this / self → the receiver](#3-this--self--the-receiver)
4. [new Repository(db) → NewRepository(db)](#4-new-repositorydb--newrepositorydb)
5. [interface with `implements` → automatic interface](#5-interface-with-implements--automatic-interface)
6. [Key differences summary](#6-key-differences-summary)

> Every snippet is small and runnable on its own. In the C# snippets, the usage code sits inside `Main` because C# does not allow loose statements after type declarations (unless you use top-level statements at the top of the file).

---

## 1. `class` → `struct`

### Description

A class bundles **data** (fields) and **behavior** (methods) in one block. In Go, a `struct` holds **only the data**. The behavior is attached separately (see section 2).

Other things to know about Go structs:

- There is no constructor inside the struct (see section 4).
- A field starting with a **capital letter** is exported (visible to other packages). A lowercase field is private to the package.
- Fields can carry **struct tags** (`` `json:"user_id"` ``), which are metadata for libraries such as JSON and GORM.

### C++

```cpp
#include <iostream>
#include <string>

class Booking {
public:
    unsigned int userId;
    unsigned int eventId;
    int quantity;
    std::string status;
};

int main() {
    Booking b;
    b.userId = 1;
    b.eventId = 5;
    b.quantity = 2;
    b.status = "confirmed";

    std::cout << b.status << "\n";   // confirmed
}
```

### JavaScript

```js
class Booking {
  constructor(userId, eventId, quantity, status) {
    this.userId = userId;
    this.eventId = eventId;
    this.quantity = quantity;
    this.status = status;
  }
}

const b = new Booking(1, 5, 2, "confirmed");
console.log(b.status); // confirmed
```

### C#

```csharp
using System;

public class Booking
{
    public uint UserId { get; set; }
    public uint EventId { get; set; }
    public int Quantity { get; set; }
    public string Status { get; set; } = "";
}

class Program
{
    static void Main()
    {
        var b = new Booking { UserId = 1, EventId = 5, Quantity = 2, Status = "confirmed" };
        Console.WriteLine(b.Status); // confirmed
    }
}
```

### Python

```python
class Booking:
    def __init__(self, user_id, event_id, quantity, status):
        self.user_id = user_id
        self.event_id = event_id
        self.quantity = quantity
        self.status = status


b = Booking(1, 5, 2, "confirmed")
print(b.status)  # confirmed
```

### Go

```go
package main

import "fmt"

type Booking struct {
	UserID   uint   `json:"user_id"`
	EventID  uint   `json:"event_id"`
	Quantity int    `json:"quantity"`
	Status   string `json:"status"`
}

func main() {
	b := Booking{UserID: 1, EventID: 5, Quantity: 2, Status: "confirmed"}
	fmt.Println(b.Status) // confirmed
}
```

### What to notice

- In the other four languages, the class is where the methods and constructor live. In Go, the struct is **just the fields**.
- Go creates a value with `Booking{...}` and named fields. There is no `new` and no constructor call.
- `UserID` has a capital `U`, so it is exported. That is also why the JSON and GORM libraries can see it.

---

## 2. Methods inside the class → receiver functions outside

### Description

In most languages, a method is written **inside** the class body. In Go, a method is a normal function with one extra piece in front of its name: the **receiver**.

```go
func (b Booking) TotalPrice(unitPrice int) int
//    ^^^^^^^^^^ receiver: "this function belongs to Booking"
```

You can write the method in any file of the same package, but it is usually placed right after the struct.

The example below computes `quantity × unitPrice`. This method only **reads** data, so it does not need to change the booking.

### C++

```cpp
#include <iostream>

class Booking {
public:
    int quantity;

    // method written inside the class body
    int totalPrice(int unitPrice) const {
        return quantity * unitPrice;
    }
};

int main() {
    Booking b;
    b.quantity = 3;
    std::cout << b.totalPrice(500) << "\n";   // 1500
}
```

> C++ can also define the method outside using `int Booking::totalPrice(int unitPrice) const { ... }`, but it must still be **declared** inside the class. Go never declares methods inside the struct.

### JavaScript

```js
class Booking {
  constructor(quantity) {
    this.quantity = quantity;
  }

  // method written inside the class body
  totalPrice(unitPrice) {
    return this.quantity * unitPrice;
  }
}

const b = new Booking(3);
console.log(b.totalPrice(500)); // 1500
```

### C#

```csharp
using System;

public class Booking
{
    public int Quantity { get; set; }

    // method written inside the class body
    public int TotalPrice(int unitPrice)
    {
        return Quantity * unitPrice;
    }
}

class Program
{
    static void Main()
    {
        var b = new Booking { Quantity = 3 };
        Console.WriteLine(b.TotalPrice(500)); // 1500
    }
}
```

### Python

```python
class Booking:
    def __init__(self, quantity):
        self.quantity = quantity

    # method written inside the class body
    def total_price(self, unit_price):
        return self.quantity * unit_price


b = Booking(3)
print(b.total_price(500))  # 1500
```

### Go

```go
package main

import "fmt"

// 1) the struct holds only the data
type Booking struct {
	Quantity int
}

// 2) the method lives OUTSIDE the struct, tied to it by the receiver
func (b Booking) TotalPrice(unitPrice int) int {
	return b.Quantity * unitPrice
}

func main() {
	b := Booking{Quantity: 3}
	fmt.Println(b.TotalPrice(500)) // 1500
}
```

### What to notice

- In the first four languages, the method sits **between the class braces**. In Go, the struct ends first, and the method is a separate function that names its owner in the receiver.
- Calling it looks the same everywhere: `b.TotalPrice(500)`.
- This method uses a **value receiver** `(b Booking)`, which gives it a copy. That is fine for reading. Section 3 shows when you need a pointer receiver instead.
- **In GoTickets:** `func (b *Booking) ToResponse() *dto.BookingResponseDto` in `entity.go` is exactly this pattern.

---

## 3. `this` / `self` → the receiver

### Description

Inside a method, you need a way to refer to **the object the method was called on**:

| Language | Name used |
|---|---|
| C++, JavaScript, C# | `this` |
| Python | `self` (you write it as the first parameter) |
| Go | **any name you choose** for the receiver (by convention, a short one: `b`, `r`, `s`, `h`) |

Go has a rule that the other languages hide: the receiver can be a **value** `(b Booking)` or a **pointer** `(b *Booking)`.

- **Pointer receiver `(b *Booking)`** → `b` points at the **original** booking. Changes stick.
- **Value receiver `(b Booking)`** → `b` is a **copy**. Changes are lost when the method ends.

The example below calls `Cancel()`, which must change the booking's status.

### C++

```cpp
#include <iostream>
#include <string>

class Booking {
public:
    std::string status = "confirmed";

    void cancel() {
        this->status = "cancelled";   // 'this' is a pointer to the current object
    }
};

int main() {
    Booking b;
    b.cancel();
    std::cout << b.status << "\n";   // cancelled
}
```

### JavaScript

```js
class Booking {
  constructor() {
    this.status = "confirmed";
  }

  cancel() {
    this.status = "cancelled";   // 'this' is the current object
  }
}

const b = new Booking();
b.cancel();
console.log(b.status); // cancelled
```

### C#

```csharp
using System;

public class Booking
{
    public string Status { get; set; } = "confirmed";

    public void Cancel()
    {
        this.Status = "cancelled";   // 'this' is the current object
    }
}

class Program
{
    static void Main()
    {
        var b = new Booking();
        b.Cancel();
        Console.WriteLine(b.Status); // cancelled
    }
}
```

### Python

```python
class Booking:
    def __init__(self):
        self.status = "confirmed"

    def cancel(self):
        self.status = "cancelled"   # 'self' is the current object


b = Booking()
b.cancel()
print(b.status)  # cancelled
```

### Go

```go
package main

import "fmt"

type Booking struct {
	Status string
}

// Pointer receiver: b points at the ORIGINAL booking, so the change sticks
func (b *Booking) Cancel() {
	b.Status = "cancelled"
}

// Value receiver: b is a COPY, so the change is lost
func (b Booking) BrokenCancel() {
	b.Status = "cancelled"
}

func main() {
	b := Booking{Status: "confirmed"}

	b.BrokenCancel()
	fmt.Println(b.Status) // confirmed  (original unchanged!)

	b.Cancel()            // Go automatically turns this into (&b).Cancel()
	fmt.Println(b.Status) // cancelled
}
```

### What to notice

- In the first four languages, objects are passed around **by reference** (or, in C++, through `this`, which is a pointer). The method always changes the real object.
- In Go, you **choose**. A pointer receiver (`*Booking`) works like `this`. A value receiver (`Booking`) works on a copy.
- **Rule of thumb for receivers:**
  - Does the method change the struct, or does the struct hold shared state (a DB connection, a service)? Use a **pointer receiver**.
  - Is it a tiny read-only method? A value receiver is fine, but many teams use pointer receivers everywhere for consistency.
- In `b.Cancel()` you wrote `b`, not `&b`. Go adds the `&` for you when the method has a pointer receiver.
- **In GoTickets:** `func (r *repository) Create(...)` uses `r` the way other languages use `this`, so `r.db` is `this.db`.

---

## 4. `new Repository(db)` → `NewRepository(db)`

### Description

Other languages have a special function called a **constructor** that runs when you create an object. It is built into the language (`constructor`, `__init__`, or a method named after the class).

Go has **no constructors**. The convention is an ordinary function named `NewXxx` that builds the struct and returns it. Go does not force you to use it, but it is the standard pattern.

In GoTickets, the constructor takes the DB connection, puts it into a struct, and returns a **pointer** to it (that is the `&`).

### C++

```cpp
#include <iostream>
#include <string>

class Repository {
    std::string db;
public:
    // constructor: same name as the class
    Repository(const std::string& dbConn) : db(dbConn) {}

    void info() const { std::cout << "Connected to " << db << "\n"; }
};

int main() {
    Repository repo("postgres-connection");
    repo.info();   // Connected to postgres-connection
}
```

### JavaScript

```js
class Repository {
  // constructor: special method named "constructor"
  constructor(db) {
    this.db = db;
  }

  info() {
    console.log("Connected to " + this.db);
  }
}

const repo = new Repository("postgres-connection");
repo.info(); // Connected to postgres-connection
```

### C#

```csharp
using System;

public class Repository
{
    private readonly string _db;

    // constructor: same name as the class
    public Repository(string db)
    {
        _db = db;
    }

    public void Info()
    {
        Console.WriteLine("Connected to " + _db);
    }
}

class Program
{
    static void Main()
    {
        var repo = new Repository("postgres-connection");
        repo.Info(); // Connected to postgres-connection
    }
}
```

### Python

```python
class Repository:
    # constructor: special method named __init__
    def __init__(self, db):
        self.db = db

    def info(self):
        print("Connected to " + self.db)


repo = Repository("postgres-connection")
repo.info()  # Connected to postgres-connection
```

### Go

```go
package main

import "fmt"

type repository struct {
	db string
}

// "Constructor": just a normal function, named New + TypeName by convention
func NewRepository(db string) *repository {
	return &repository{db: db} // build the struct, return its address
}

func (r *repository) Info() {
	fmt.Println("Connected to " + r.db)
}

func main() {
	repo := NewRepository("postgres-connection")
	repo.Info() // Connected to postgres-connection
}
```

### The real version from GoTickets

```go
type repository struct {
	db *gorm.DB
}

func NewRepository(db *gorm.DB) Repository {   // returns the INTERFACE
	return &repository{db: db}
}
```

### What to notice

- The first four languages use the **`new` keyword** (or, in Python, just call the class). Go uses a plain function call.
- `&repository{db: db}` does two things: it creates the struct, and the `&` takes its address so you return a pointer. A pointer is needed because the methods use `*repository` receivers.
- The type is lowercase (`repository`) so it is private. The constructor is capitalized (`NewRepository`) so it is public. Outside code can only get a repository through the constructor.
- The real version returns `Repository` (the interface), so outside code only sees the list of methods, not the struct. Section 5 explains that.

---

## 5. `interface` with `implements` → automatic interface

### Description

An **interface** is a contract: a list of methods that something must have. The service can then say "give me anything that fulfils this contract", which makes code flexible and easy to test (you can swap in a fake repository).

The big difference between languages is **how a type says it fulfils the contract**:

| Language | How |
|---|---|
| C++ | **Explicitly**, by inheriting from an abstract class (`: public Repository`) |
| JavaScript | There are no interfaces. Any object with the right methods works (duck typing) |
| C# | **Explicitly**, with `: IRepository` |
| Python | **Explicitly** with an abstract base class (`ABC`), or **implicitly** with `Protocol` |
| Go | **Implicitly**. If the type has all the methods, it automatically counts. No keyword. |

### C++

```cpp
#include <iostream>

struct Booking { int quantity; };

// The "interface": an abstract class. "= 0" means "no body; children must provide it".
class Repository {
public:
    virtual ~Repository() = default;
    virtual void create(const Booking& booking) = 0;
};

// Explicit: ": public Repository" declares "I implement Repository"
class PostgresRepository : public Repository {
public:
    void create(const Booking& booking) override {
        std::cout << "Saved " << booking.quantity << " tickets\n";
    }
};

int main() {
    PostgresRepository pg;
    Repository& repo = pg;
    repo.create({2});   // Saved 2 tickets
}
```

### JavaScript

```js
// JavaScript has no interface keyword.
// Any object that has a create() method can be used. That is "duck typing".

class PostgresRepository {
  create(booking) {
    console.log(`Saved ${booking.quantity} tickets`);
  }
}

class FakeRepository {
  create(booking) {
    console.log("Fake save, nothing stored");
  }
}

function placeOrder(repo) {
  repo.create({ quantity: 2 });
}

placeOrder(new PostgresRepository()); // Saved 2 tickets
placeOrder(new FakeRepository());     // Fake save, nothing stored
```

> TypeScript adds a real `interface` keyword, but it checks **structurally** (by shape), which is very close to how Go works.

### C#

```csharp
using System;

public class Booking
{
    public int Quantity { get; set; }
}

// The interface
public interface IRepository
{
    void Create(Booking booking);
}

// Explicit: ": IRepository" declares "I implement IRepository"
public class PostgresRepository : IRepository
{
    public void Create(Booking booking)
    {
        Console.WriteLine($"Saved {booking.Quantity} tickets");
    }
}

class Program
{
    static void Main()
    {
        IRepository repo = new PostgresRepository();
        repo.Create(new Booking { Quantity = 2 }); // Saved 2 tickets
    }
}
```

### Python

Option A: explicit, with an abstract base class:

```python
from abc import ABC, abstractmethod


class Repository(ABC):
    @abstractmethod
    def create(self, booking): ...


class PostgresRepository(Repository):   # explicit: "I am a Repository"
    def create(self, booking):
        print(f"Saved {booking['quantity']} tickets")


repo: Repository = PostgresRepository()
repo.create({"quantity": 2})  # Saved 2 tickets
```

Option B: implicit, with `Protocol` (the closest thing to Go):

```python
from typing import Protocol


class Repository(Protocol):
    def create(self, booking: dict) -> None: ...


class PostgresRepository:   # no inheritance; it just has the right method
    def create(self, booking: dict) -> None:
        print(f"Saved {booking['quantity']} tickets")


repo: Repository = PostgresRepository()
repo.create({"quantity": 2})  # Saved 2 tickets
```

### Go

```go
package main

import "fmt"

type Booking struct {
	Quantity int
}

// The interface: just a list of methods
type Repository interface {
	Create(booking *Booking) error
}

// A normal struct. It never mentions "Repository" anywhere.
type postgresRepository struct{}

// It has a Create method with the matching signature...
func (r *postgresRepository) Create(booking *Booking) error {
	fmt.Println("Saved", booking.Quantity, "tickets")
	return nil
}

func main() {
	// ...so Go automatically accepts it as a Repository. No "implements" needed.
	var repo Repository = &postgresRepository{}
	repo.Create(&Booking{Quantity: 2}) // Saved 2 tickets
}
```

### What to notice

- In C++, C#, and Python (with `ABC`), the class must **announce** the contract: `: public Repository`, `: IRepository`, `(Repository)`.
- In Go, `postgresRepository` never mentions `Repository`. It qualifies just by having a `Create(*Booking) error` method.
- Because the methods use a **pointer receiver** (`*postgresRepository`), only the **pointer** `&postgresRepository{}` satisfies the interface. A plain `postgresRepository{}` value would not compile. This is why `NewRepository` returns `&repository{...}`.
- Two benefits in GoTickets:
  1. **Testing:** write a `fakeRepository` with the same methods and pass it to the service. No real database is needed.
  2. **Decoupling:** the service depends on `Repository` (the contract), not on GORM.

---

## 6. Key differences summary

| # | Difference | What it means |
|---|---|---|
| 1 | Methods are declared outside the struct | The struct only holds data. Each method is a separate function with a receiver. |
| 2 | No constructor keyword | Use a `NewXxx` function that returns the struct (usually as a pointer, with `&`). |
| 3 | You choose value or pointer receivers | `*T` changes the original, `T` works on a copy. |
| 4 | No `implements` keyword | If a type has all the methods of an interface, it automatically counts as that interface. |
| 5 | Capital letter = public | `Booking` and `NewRepository` are exported. `repository` and `db` are private to the package. |

### The five rows side by side

| Concept | C++ | JavaScript | C# | Python | Go |
|---|---|---|---|---|---|
| Type with data | `class` | `class` | `class` | `class` | `struct` |
| Where methods live | inside class | inside class | inside class | inside class | outside, with receiver |
| Current object | `this` | `this` | `this` | `self` | receiver (`r`, `b`, ...) |
| Create an object | `Repository repo(db);` | `new Repository(db)` | `new Repository(db)` | `Repository(db)` | `NewRepository(db)` |
| Interface | abstract class | none (duck typing) | `interface` + `: IName` | `ABC` or `Protocol` | `interface` (implicit) |
