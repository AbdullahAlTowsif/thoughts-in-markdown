# 5th Normal Form | 5NF | Lossless & Lossy Decomposition | DBMS

## 📌 Video Overview

This lecture covers two important advanced topics:

1. **Fifth Normal Form (5NF)**
2. **Lossless Join Decomposition** vs **Lossy Decomposition**

---

## 🔍 What is Fifth Normal Form (5NF)?

A relation is in **Fifth Normal Form (5NF)** (also called **Project-Join Normal Form / PJNF**) if:

1. It is already in **Fourth Normal Form (4NF)**
2. It has **no non-trivial Join Dependency**

### What is Join Dependency?

A Join Dependency exists when a table can be decomposed into three or more tables, and joining those tables again produces the original table **without any spurious (extra) tuples**.

**Notation:**  
\( * [R_1, R_2, R_3, \dots] \)

5NF ensures that every join dependency is implied by the candidate keys.

---

## ⚠️ Lossless vs Lossy Decomposition

When we decompose a table during normalization, two things can happen:

### 1. Lossless Decomposition (Desired)

- After decomposition, if we join the tables again, we get **exactly the original table**.
- No information is lost.
- No extra (spurious) tuples are generated.

**Condition for Lossless Join (for two tables R1 and R2):**
- \( R1 \cup R2 = R \) (union of attributes = original)
- \( R1 \cap R2 \) is a **Super Key** of either R1 or R2 (or both)

### 2. Lossy Decomposition (Avoid)

- After joining the decomposed tables, we get **extra unwanted tuples** (spurious tuples).
- Information is lost or distorted.
- Data integrity is broken.

---

## 📌 Example: Lossless vs Lossy

### Original Table (R)

| Student | Course   | Teacher  |
|---------|----------|----------|
| Rahim   | DBMS     | Farhan   |
| Karim   | OS       | Sakib    |
| Rahim   | Algorithm| Farhan   |

### Case 1: Lossy Decomposition (Bad)

**R1 (Student, Course)**  
| Student | Course    |
|---------|-----------|
| Rahim   | DBMS      |
| Karim   | OS        |
| Rahim   | Algorithm |

**R2 (Course, Teacher)**  
| Course    | Teacher |
|-----------|---------|
| DBMS      | Farhan  |
| OS        | Sakib   |
| Algorithm | Farhan  |

Joining R1 ⨝ R2 may create spurious combinations.

### Case 2: Lossless Decomposition (Good)

If the common attribute (Course) is a key in one of the tables, the join will be lossless.

---

## ✅ When is a Relation in 5NF?

A relation is in **5NF** when:

- It is in 4NF
- Every join dependency is implied by the candidate keys
- The table cannot be further decomposed without losing information (lossless property is maintained)

In practice, most real-world databases stop at **3NF or BCNF**. 5NF is rarely required.

---

## 📝 Quick Summary

| Concept                     | Explanation                                              |
|-----------------------------|----------------------------------------------------------|
| 5NF                         | 4NF + No non-trivial Join Dependency                     |
| Join Dependency             | Table can be reconstructed from multiple projections     |
| Lossless Decomposition      | Join of decomposed tables = Original table               |
| Lossy Decomposition         | Join produces extra (spurious) tuples                    |
| Preferred                   | Always use **Lossless Join Decomposition**               |

---

**Note:** This lecture combines 5NF with the important concept of Lossless vs Lossy Decomposition, which is essential for understanding correct normalization.
