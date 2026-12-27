# Boyce - Codd Normal Form | BCNF | DBMS

## 📌 Video Overview

This lecture explains **Boyce-Codd Normal Form (BCNF)**, which is a stricter version of Third Normal Form (3NF).  
It focuses on the condition that **every determinant must be a Candidate Key / Super Key**.

---

## 🔍 What is Boyce-Codd Normal Form (BCNF)?

A relation is in **BCNF** if:

> For **every non-trivial Functional Dependency** \( X \rightarrow Y \),  
> **X must be a Super Key** (or Candidate Key).

### Difference between 3NF and BCNF

| Aspect                  | 3NF                                      | BCNF                                      |
|-------------------------|------------------------------------------|-------------------------------------------|
| Condition               | For every FD \( X \rightarrow Y \): <br> X is Super Key **OR** Y is Prime Attribute | For every FD \( X \rightarrow Y \): <br> **X must be Super Key** |
| Strictness              | Less strict                              | More strict                               |
| Transitive Dependency   | Not allowed                              | Not allowed                               |
| Determinant             | Can be non-key in some cases             | Must always be a Super Key                |

BCNF is sometimes called **3.5 NF**.

---

## ⚠️ Example: Table in 3NF but not in BCNF

A classic example used in such lectures (Instructor – Course relationship):

| Student_ID | Course     | Instructor   |
|------------|------------|--------------|
| 101        | DBMS       | Farhan       |
| 101        | OS         | Karim        |
| 102        | DBMS       | Farhan       |
| 103        | Algorithm  | Sakib        |
| 104        | DBMS       | Farhan       |

**Assumptions / Functional Dependencies:**
- Each course is taught by only one instructor → `Course → Instructor`
- One instructor can teach multiple courses
- A student can take multiple courses

**Candidate Keys:** `(Student_ID, Course)`

Here, `Course → Instructor` exists, but `Course` is **not** a Super Key.  
Therefore, the table violates BCNF (even if it satisfies 3NF).

---

## ✅ Converting to BCNF

We decompose the table based on the violating dependency.

### Table 1: Course_Instructor

| Course     | Instructor |
|------------|------------|
| DBMS       | Farhan     |
| OS         | Karim      |
| Algorithm  | Sakib      |

**Primary Key:** `Course`

### Table 2: Student_Course

| Student_ID | Course     |
|------------|------------|
| 101        | DBMS       |
| 101        | OS         |
| 102        | DBMS       |
| 103        | Algorithm  |
| 104        | DBMS       |

**Primary Key:** `(Student_ID + Course)`

Now every determinant is a Super Key → The tables are in **BCNF**.

---

## 📌 Key Points of BCNF

- BCNF is stricter than 3NF.
- Every determinant (left side of FD) must be a Candidate Key / Super Key.
- It removes some anomalies that 3NF cannot remove.
- Sometimes dependency preservation may be lost when converting to BCNF.

---

## 📝 Quick Summary

| Concept                | Explanation                                      |
|------------------------|--------------------------------------------------|
| BCNF Definition        | For every FD \( X \rightarrow Y \), X is Super Key |
| Relation with 3NF      | Stronger form of 3NF                             |
| Main Goal              | Every determinant must be a key                  |
| Common Example         | Course → Instructor dependency                   |

---

**Note:** The examples follow the standard pattern used by Farhan Hossan (Student – Course – Instructor style showing a determinant that is not a Super Key).
