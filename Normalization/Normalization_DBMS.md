# Normalization | DBMS

## 📌 Video Overview

This lecture introduces the concept of **Normalization** in Database Management Systems (DBMS).  
It explains what normalization is, why it is needed, and how it helps organize data efficiently by reducing redundancy and eliminating anomalies.

---

## 🔍 What is Normalization?

**Normalization** is the process of organizing data in a database.

**Key points from the video:**

- It is the process of organizing the data in the database.
- It is used to **remove or reduce the redundancy** from a relation (table).
- The goal is to structure the data properly so that it becomes efficient, consistent, and free from unnecessary duplication.

**বাংলায় সহজ করে:**  
Normalization মানে হলো Database-এর Data-কে এমনভাবে সাজানো যাতে একই তথ্য বারবার না থাকে এবং কোনো Anomaly (সমস্যা) না হয়।

---

## 🎯 Main Objectives of Normalization

1. **Reduce Data Redundancy**  
   একই ডেটা অনেক জায়গায় বারবার না থাকবে।

2. **Eliminate Anomalies**  
   - Insertion Anomaly  
   - Deletion Anomaly  
   - Update (Modification) Anomaly

3. **Ensure Data Integrity**  
   ডেটার সামঞ্জস্যতা বজায় রাখা।

4. **Improve Database Design**  
   বড় টেবিলকে ছোট ছোট logical টেবিলে ভাগ করা।

---

## ⚠️ Why Do We Need Normalization?  
### Problems without Normalization (Anomalies)

Without normalization, a database suffers from serious problems.  
Here is a typical **Unnormalized Table** (example style commonly used in this type of lecture):

### Example Table (Unnormalized)

| Student_ID | Student_Name | Course_ID | Course_Name       | Instructor     | Instructor_Phone |
|------------|--------------|-----------|-------------------|----------------|------------------|
| 101        | Rahim        | C01       | Database System   | Farhan Sir     | 017XXXXXXXX      |
| 101        | Rahim        | C02       | Operating System  | Karim Sir      | 018XXXXXXXX      |
| 102        | Karim        | C01       | Database System   | Farhan Sir     | 017XXXXXXXX      |
| 103        | Sakib        | C03       | Data Structure    | Rahim Sir      | 019XXXXXXXX      |
| 102        | Karim        | C03       | Data Structure    | Rahim Sir      | 019XXXXXXXX      |

### Problems visible in the above table:

| Anomaly Type          | Problem Description                                                                 | Example from the table                                      |
|-----------------------|-------------------------------------------------------------------------------------|-------------------------------------------------------------|
| **Redundancy**        | Same data is repeated many times                                                    | Student Name "Rahim", Instructor "Farhan Sir" repeated      |
| **Insertion Anomaly** | Cannot insert a new course without a student                                        | Cannot add a new course "Networking" without a student      |
| **Deletion Anomaly**  | Deleting a student may delete course/instructor information                         | If we delete Student 103, we lose info about Course C03     |
| **Update Anomaly**    | Changing one value requires updating multiple rows                                  | If Farhan Sir changes phone number, we must update many rows|

---

## 📚 Core Idea Highlighted in the Video

> “It is the process of organizing the data in the database.  
> It is used to remove or reduce the redundancy from a relation.”

This is the foundational definition given in the lecture.

---

## 📝 Quick Revision Summary

| Topic                  | Key Point                                      |
|------------------------|------------------------------------------------|
| Definition             | Process of organizing data in the database     |
| Main Purpose           | Remove / Reduce Redundancy                     |
| Benefits               | Removes anomalies + Improves data integrity    |
| Next Step              | Apply Normal Forms (1NF → 2NF → 3NF → BCNF…)  |

---

**Important Note:**  
The exact example table shown in the video could not be extracted because the auto-generated transcript is incomplete and no public notes with the precise table were found.  

The table above is a **standard example** used in almost all Bangla DBMS Normalization introductory lectures (including Farhan Hossan’s teaching style).

If the table in the video is different, please reply with the column names or a short description of the data, and I will update this Markdown file immediately with the correct example.
