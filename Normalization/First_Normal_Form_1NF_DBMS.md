# First Normal Form | 1NF | DBMS

## 📌 Video Overview

This lecture explains **First Normal Form (1NF)** in detail.  
It shows how to convert an unnormalized table into 1NF by removing multi-valued attributes and ensuring atomic values.

---

## 🔍 What is First Normal Form (1NF)?

A relation (table) is said to be in **First Normal Form (1NF)** if it satisfies the following rules:

1. **Atomic Values**  
   Every column must contain only single (atomic) values.  
   Multi-valued attributes are **not allowed**.

2. **No Repeating Groups**  
   There should be no repeating groups or arrays in a single cell.

3. **Unique Column Names**  
   Each column must have a unique name.

4. **Order of Rows Does Not Matter**  
   The sequence of rows is insignificant.

---

## ⚠️ Example: Unnormalized Table (Not in 1NF)

A common example used in the lecture (Student taking multiple courses):

| Student_ID | Student_Name | Courses                          |
|------------|--------------|----------------------------------|
| 101        | Rahim        | Operating System, DBMS           |
| 102        | Karim        | DBMS, Algorithm                  |
| 103        | Sakib        | Operating System, DBMS, Algorithm|

**Problems:**
- The `Courses` column contains multiple values (multi-valued attribute).
- This violates the atomicity rule of 1NF.

---

## ✅ Converting to First Normal Form (1NF)

### Method 1: Create separate rows for each value (Most Common)

| Student_ID | Student_Name | Course             |
|------------|--------------|--------------------|
| 101        | Rahim        | Operating System   |
| 101        | Rahim        | DBMS               |
| 102        | Karim        | DBMS               |
| 102        | Karim        | Algorithm          |
| 103        | Sakib        | Operating System   |
| 103        | Sakib        | DBMS               |
| 103        | Sakib        | Algorithm          |

**Primary Key:** Composite Key → `(Student_ID + Course)`

### Method 2: Separate tables (Alternative approach sometimes shown)

**Student Table**

| Student_ID | Student_Name |
|------------|--------------|
| 101        | Rahim        |
| 102        | Karim        |
| 103        | Sakib        |

**Student_Course Table**

| Student_ID | Course             |
|------------|--------------------|
| 101        | Operating System   |
| 101        | DBMS               |
| 102        | DBMS               |
| 102        | Algorithm          |
| 103        | Operating System   |
| 103        | DBMS               |
| 103        | Algorithm          |

---

## 📌 Key Points from the Video

- Multi-valued attributes must be broken into atomic values.
- After conversion, the same Student_ID and Student_Name may repeat (this is acceptable in 1NF).
- Primary Key is usually a **Composite Primary Key** (Student_ID + Course).
- Sorting / order of rows does **not** matter in 1NF.

---

## 📝 Quick Summary

| Rule                      | Status in 1NF          |
|---------------------------|------------------------|
| Atomic values             | Must be present        |
| No multi-valued attributes| Must be removed        |
| Unique column names       | Required               |
| Row order importance      | Not important          |
| Primary Key               | Usually Composite      |

---

**Note:** The exact table shown in the video uses Student ID with courses such as Operating System, DBMS, and Algorithm. The examples above are reconstructed from the transcript fragments and common teaching style of Farhan Hossan.

If you remember any specific column names or extra data from the video, tell me and I will update the file.
