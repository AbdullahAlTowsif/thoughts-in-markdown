# Different Types of Keys in DBMS

There are **10 important types of keys** commonly used in Database Management Systems.  
Below is a clear explanation of each key with simple examples.

---

## 1. Super Key

A **Super Key** is a set of one or more attributes that can uniquely identify a tuple (row) in a relation.

- It may contain extra attributes that are not necessary for uniqueness.
- Every Candidate Key is a Super Key, but not every Super Key is a Candidate Key.

**Example:**

| Student_ID | Name   | Email              | Phone        |
|------------|--------|--------------------|--------------|
| 101        | Rahim  | rahim@gmail.com    | 017XXXXXXXX  |
| 102        | Karim  | karim@gmail.com    | 018XXXXXXXX  |

Possible Super Keys:
- `{Student_ID}`
- `{Email}`
- `{Student_ID, Name}`
- `{Student_ID, Email, Phone}`

---

## 2. Candidate Key

A **Candidate Key** is a minimal Super Key.  
It uniquely identifies a row and contains **no unnecessary attributes**.

- A table can have multiple Candidate Keys.
- One of them is chosen as the Primary Key.

**Example:**

In the Student table above, possible Candidate Keys are:
- `{Student_ID}`
- `{Email}`

---

## 3. Primary Key

A **Primary Key** is a Candidate Key that is selected by the database designer to uniquely identify each row in a table.

**Properties:**
- Cannot contain NULL values
- Must be unique
- Only **one** Primary Key is allowed per table

**Example:**

```sql
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Email VARCHAR(100)
);
```

Here, `Student_ID` is the Primary Key.

---

## 4. Alternate Key

An **Alternate Key** is a Candidate Key that is **not** selected as the Primary Key.

**Example:**

In the Student table:
- Primary Key → `Student_ID`
- Alternate Key → `Email`

---

## 5. Foreign Key

A **Foreign Key** is an attribute (or set of attributes) in one table that refers to the Primary Key of another table.  
It is used to create a relationship between two tables.

**Example:**

**Student Table**
| Student_ID (PK) | Name  |
|-----------------|-------|
| 101             | Rahim |
| 102             | Karim |

**Enrollment Table**
| Enrollment_ID | Student_ID (FK) | Course   |
|---------------|-----------------|----------|
| 1             | 101             | DBMS     |
| 2             | 102             | OS       |

Here, `Student_ID` in the Enrollment table is a **Foreign Key** that references `Student_ID` of the Student table.

---

## 6. Composite Key

A **Composite Key** is a key that consists of **two or more attributes** to uniquely identify a row.

**Example:**

| Student_ID | Course_ID | Marks |
|------------|-----------|-------|
| 101        | C01       | 85    |
| 101        | C02       | 78    |
| 102        | C01       | 90    |

Primary Key = `{Student_ID + Course_ID}` → This is a **Composite Key**.

---

## 7. Unique Key

A **Unique Key** ensures that all values in a column (or a set of columns) are unique.

**Differences from Primary Key:**
- A table can have **multiple** Unique Keys
- Unique Key can contain **one NULL** value (in most DBMS)

**Example:**

```sql
CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Email VARCHAR(100) UNIQUE,
    Phone VARCHAR(15) UNIQUE
);
```

---

## 8. Secondary Key

A **Secondary Key** is a non-unique key that is used for searching and retrieving records efficiently.  
It is also called a **Non-Primary Key** or **Search Key**.

**Example:**

In a Student table, `Name` or `Department` can be used as Secondary Keys for searching students by name or department.

---

## 9. Surrogate Key

A **Surrogate Key** is an artificial key created by the system (usually an auto-increment number) when no suitable natural key exists.

**Characteristics:**
- Has no business meaning
- Usually an integer
- Auto-generated

**Example:**

```sql
CREATE TABLE Orders (
    Order_ID INT PRIMARY KEY AUTO_INCREMENT,  -- Surrogate Key
    Customer_Name VARCHAR(50),
    Order_Date DATE
);
```

Here, `Order_ID` is a Surrogate Key.

---

## 10. Partial Key

A **Partial Key** is used in **Weak Entities**.  
It is an attribute that uniquely identifies a weak entity **only when combined with the Primary Key of its strong (owner) entity**.

**Example:**

**Strong Entity: Employee**
| Emp_ID (PK) | Emp_Name |
|-------------|----------|
| 101         | Rahim    |

**Weak Entity: Dependent**
| Emp_ID (FK) | Dependent_Name (Partial Key) | Relation |
|-------------|------------------------------|----------|
| 101         | Sakib                        | Son      |
| 101         | Nila                         | Daughter |

Here, `Dependent_Name` is a **Partial Key**.  
Full identification of a dependent requires `{Emp_ID + Dependent_Name}`.

---

## Summary Table

| Key Type         | Unique?     | Can be NULL? | Number Allowed | Purpose                              |
|------------------|-------------|--------------|----------------|--------------------------------------|
| Super Key        | Yes         | No           | Many           | Uniquely identifies a row            |
| Candidate Key    | Yes         | No           | Many           | Minimal Super Key                    |
| Primary Key      | Yes         | No           | Only One       | Main unique identifier               |
| Alternate Key    | Yes         | No           | Many           | Candidate Keys not chosen as PK      |
| Foreign Key      | Not necessary| Yes (usually)| Many           | Creates relationship between tables  |
| Composite Key    | Yes         | No           | -              | Key made of multiple attributes      |
| Unique Key       | Yes         | One NULL allowed | Many        | Ensures uniqueness                   |
| Secondary Key    | No          | Yes          | Many           | Used for searching                   |
| Surrogate Key    | Yes         | No           | One            | Artificial system-generated key      |
| Partial Key      | Partially   | No           | -              | Used in Weak Entities                |

---

**End of Notes**
