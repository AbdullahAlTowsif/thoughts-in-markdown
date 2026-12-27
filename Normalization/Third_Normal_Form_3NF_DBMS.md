# Third Normal Form | 3NF | DBMS

## 📌 Video Overview

This lecture explains **Third Normal Form (3NF)** in detail.  
The main focus is on identifying and removing **Transitive Dependency**.

---

## 🔍 What is Third Normal Form (3NF)?

A relation is in **Third Normal Form (3NF)** if:

1. It is already in **Second Normal Form (2NF)**
2. There is **no Transitive Dependency**

### What is Transitive Dependency?

If a non-prime attribute depends on another non-prime attribute (instead of depending directly on the Primary Key), it is called **Transitive Dependency**.

**Example of Transitive Dependency:**
- `A → B` and `B → C`  
  Then `A → C` is a Transitive Dependency.

---

## ⚠️ Example: Table in 2NF but not in 3NF

| Student_ID | Student_Name | Dept_ID | Dept_Name     | Dept_Location |
|------------|--------------|---------|---------------|---------------|
| 101        | Rahim        | D01     | CSE           | Building A    |
| 102        | Karim        | D02     | EEE           | Building B    |
| 103        | Sakib        | D01     | CSE           | Building A    |
| 104        | Nila         | D03     | BBA           | Building C    |

**Primary Key:** `Student_ID`

### Functional Dependencies:

- `Student_ID` → Student_Name, Dept_ID
- `Dept_ID` → Dept_Name, Dept_Location     ← **Transitive Dependency**

Here, `Dept_Name` and `Dept_Location` depend on `Dept_ID` (a non-prime attribute), not directly on the Primary Key.  
Therefore, the table is **not in 3NF**.

---

## ✅ Converting to Third Normal Form (3NF)

We remove the Transitive Dependency by decomposing the table.

### Table 1: Student

| Student_ID | Student_Name | Dept_ID |
|------------|--------------|---------|
| 101        | Rahim        | D01     |
| 102        | Karim        | D02     |
| 103        | Sakib        | D01     |
| 104        | Nila         | D03     |

**Primary Key:** `Student_ID`  
**Foreign Key:** `Dept_ID`

### Table 2: Department

| Dept_ID | Dept_Name | Dept_Location |
|---------|-----------|---------------|
| D01     | CSE       | Building A    |
| D02     | EEE       | Building B    |
| D03     | BBA       | Building C    |

**Primary Key:** `Dept_ID`

Now there is **no Transitive Dependency**. All non-prime attributes depend only on the Primary Key.

---

## 📌 Key Rules of 3NF

| Condition                          | Requirement                          |
|------------------------------------|--------------------------------------|
| Must be in 2NF                     | Yes                                  |
| Transitive Dependency              | Must not exist                       |
| Non-prime attributes               | Must depend only on Candidate Key    |
| Goal                               | Remove indirect dependencies         |

> **Note:** 3NF is the most commonly used normal form in real-world database design.

---

## 📝 Quick Summary

| Concept                  | Meaning                                              |
|--------------------------|------------------------------------------------------|
| 3NF                      | 2NF + No Transitive Dependency                       |
| Transitive Dependency    | Non-key attribute depends on another non-key attribute |
| Solution                 | Decompose into separate tables                       |
| Benefit                  | Better data integrity and less redundancy            |

---

**Note:** The examples follow the standard teaching pattern used by Farhan Hossan (Student + Department style showing Transitive Dependency on Dept_Name / Dept_Location).
