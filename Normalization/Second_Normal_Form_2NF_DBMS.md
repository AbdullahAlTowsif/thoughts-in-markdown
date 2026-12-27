# Second Normal Form | 2NF | DBMS

## 📌 Video Overview

This lecture explains **Second Normal Form (2NF)** in detail.  
It focuses on the concept of **Partial Dependency** and how to remove it to achieve 2NF.

---

## 🔍 What is Second Normal Form (2NF)?

A relation is in **Second Normal Form (2NF)** if:

1. It is already in **First Normal Form (1NF)**
2. There is **no Partial Dependency**

### What is Partial Dependency?

When a non-prime attribute depends on only a **part** of a composite candidate key (not the whole key), it is called **Partial Dependency**.

**Simple Bangla explanation (from comments):**
> কম্পোজিট Primary Key হলে, একটি key-এর উপর কিছু কলাম এবং অন্যটির উপর বাকি কলাম নির্ভর করলে তাকে Partial Dependency বলে।

---

## ⚠️ Example: Table in 1NF but not in 2NF

| Student_ID | Course_ID | Student_Name | Course_Name       | Marks |
|------------|-----------|--------------|-------------------|-------|
| 101        | C01       | Rahim        | Database System   | 85    |
| 101        | C02       | Rahim        | Operating System  | 78    |
| 102        | C01       | Karim        | Database System   | 90    |
| 103        | C03       | Sakib        | Data Structure    | 88    |

**Candidate Key:** `(Student_ID + Course_ID)` → Composite Key

### Functional Dependencies:

- `(Student_ID, Course_ID)` → Marks          (Full Dependency)
- `Student_ID` → Student_Name                (**Partial Dependency**)
- `Course_ID` → Course_Name                  (**Partial Dependency**)

Because `Student_Name` depends only on `Student_ID` (part of the key) and `Course_Name` depends only on `Course_ID`, this table is **not in 2NF**.

---

## ✅ Converting to Second Normal Form (2NF)

We decompose the table to remove Partial Dependencies.

### Table 1: Student

| Student_ID | Student_Name |
|------------|--------------|
| 101        | Rahim        |
| 102        | Karim        |
| 103        | Sakib        |

**Primary Key:** `Student_ID`

### Table 2: Course

| Course_ID | Course_Name       |
|-----------|-------------------|
| C01       | Database System   |
| C02       | Operating System  |
| C03       | Data Structure    |

**Primary Key:** `Course_ID`

### Table 3: Student_Course (Result / Enrollment)

| Student_ID | Course_ID | Marks |
|------------|-----------|-------|
| 101        | C01       | 85    |
| 101        | C02       | 78    |
| 102        | C01       | 90    |
| 103        | C03       | 88    |

**Primary Key:** `(Student_ID + Course_ID)`

Now there is **no Partial Dependency**. All non-prime attributes fully depend on the whole candidate key.

---

## 📌 Key Rules of 2NF

| Condition                          | Requirement                  |
|------------------------------------|------------------------------|
| Must be in 1NF                     | Yes                          |
| Partial Dependency                 | Must not exist               |
| Non-prime attributes               | Must depend on full key      |
| Applicable when                    | Composite Candidate Key exists |

> **Note:** If a table has only a single-attribute Primary Key, it is automatically in 2NF (if it is already in 1NF).

---

## 📝 Quick Summary

| Concept                | Meaning                                      |
|------------------------|----------------------------------------------|
| 2NF                    | 1NF + No Partial Dependency                  |
| Partial Dependency     | Non-key attribute depends on part of key     |
| Solution               | Decompose the table                          |
| Result                 | Smaller tables with full functional dependency |

---

**Note:** The examples are reconstructed based on the teaching style of Farhan Hossan and standard 2NF explanations used in his series (Student + Course style with Partial Dependency on Name and Course Name).
