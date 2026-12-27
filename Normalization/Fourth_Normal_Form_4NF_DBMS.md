# Fourth Normal Form | 4NF | DBMS

## 📌 Video Overview

This lecture explains **Fourth Normal Form (4NF)**.  
It introduces the concept of **Multivalued Dependency (MVD)** and shows how to eliminate it.

---

## 🔍 What is Fourth Normal Form (4NF)?

A relation is in **Fourth Normal Form (4NF)** if:

1. It is already in **Boyce-Codd Normal Form (BCNF)**
2. It has **no non-trivial Multivalued Dependency (MVD)**

### What is Multivalued Dependency (MVD)?

A Multivalued Dependency exists when one attribute determines multiple independent values of another attribute.

**Notation:** \( X \twoheadrightarrow Y \)  
(Read as: X multi-determines Y)

**Example of Multivalued Dependency:**
- A student can have multiple skills **and** multiple hobbies independently.
- Knowing the Student_ID tells us multiple Skills **and** multiple Hobbies, but Skill and Hobby are independent of each other.

---

## ⚠️ Example: Table that violates 4NF

| Student_ID | Skill          | Hobby        |
|------------|----------------|--------------|
| 101        | Programming    | Cricket      |
| 101        | Programming    | Reading      |
| 101        | Database       | Cricket      |
| 101        | Database       | Reading      |
| 102        | Networking     | Football     |
| 102        | Networking     | Music        |

**Problem:**
- `Student_ID →→ Skill` (Multivalued Dependency)
- `Student_ID →→ Hobby` (Multivalued Dependency)

Skill and Hobby are independent. Storing them together creates redundancy (Cartesian product effect).

This table is in BCNF but **not in 4NF**.

---

## ✅ Converting to Fourth Normal Form (4NF)

We decompose the table to remove Multivalued Dependencies.

### Table 1: Student_Skill

| Student_ID | Skill          |
|------------|----------------|
| 101        | Programming    |
| 101        | Database       |
| 102        | Networking     |

**Primary Key:** `(Student_ID + Skill)`

### Table 2: Student_Hobby

| Student_ID | Hobby     |
|------------|-----------|
| 101        | Cricket   |
| 101        | Reading   |
| 102        | Football  |
| 102        | Music     |

**Primary Key:** `(Student_ID + Hobby)`

Now there is **no non-trivial Multivalued Dependency**. The tables are in **4NF**.

---

## 📌 Key Rules of 4NF

| Condition                          | Requirement                                      |
|------------------------------------|--------------------------------------------------|
| Must be in BCNF                    | Yes                                              |
| Multivalued Dependency             | Only trivial MVDs are allowed                    |
| Non-trivial MVD                    | Must not exist                                   |
| Goal                               | Eliminate independent multi-valued attributes    |

> **Note:** 4NF mainly deals with situations where two or more independent multi-valued facts are stored in the same table.

---

## 📝 Quick Summary

| Concept                    | Explanation                                              |
|----------------------------|----------------------------------------------------------|
| 4NF                        | BCNF + No non-trivial Multivalued Dependency             |
| Multivalued Dependency     | One attribute determines multiple independent values     |
| Solution                   | Decompose into separate tables for each multi-valued fact|
| Benefit                    | Removes redundancy caused by independent multi-values    |

---

**Note:** The example follows the standard pattern used in Bangla DBMS tutorials for 4NF (Student with independent Skills and Hobbies).
