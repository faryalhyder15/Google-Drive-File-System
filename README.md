# 📁 File Management System (C++)

A **console-based File Management System** built in **C++**, implementing core concepts of **Data Structures, Algorithms, and System Design**.
This project simulates real-world file handling with features like **user authentication, file versioning, permissions, sharing, and cloud sync**.

---

## 🚀 Features

### 👤 User Management

* User Signup & Login
* Role-based access:

  * **Viewer**
  * **Editor**
  * **Admin**
* Password recovery using security question
* Session handling (login/logout)

---

### 📄 File Management

* Create, update, and delete files
* View latest file content
* Maintain **file version history (Stack)**
* Rollback to previous versions
* File compression using **RLE (Run-Length Encoding)**

---

### ♻️ Recycle Bin

* Deleted files stored using **Stack**
* Restore files
* View deleted files

---

### 🔍 File Search

* Efficient file search using:

  * **Hash Table (Chaining)**
  * Queue-based traversal

---

### 🕒 Recent Files

* Tracks recently accessed files
* Maintained using arrays & logic

---

### 🔐 Permissions System

* Graph-based permission handling
* Role-based access control:

  * Admin → Full access
  * Editor → Limited write access
  * Viewer → Read-only access
* Admin can grant permissions

---

### 🔗 File Sharing

* Implemented using **Graph (Adjacency Matrix)**
* Share files between users
* Supports:

  * BFS traversal
  * DFS traversal

---

### ☁️ Cloud Synchronization

* Queue-based sync system
* Supports:

  * Upload
  * Delete operations
* Works in:

  * Online mode
  * Offline mode (queued tasks)

---

### 📊 File Metadata

* Stored using **Hash Table**
* Includes:

  * File name
  * Size
  * Type
  * Owner

---

## 🧠 Data Structures Used

| Feature       | Data Structure Used      |
| ------------- | ------------------------ |
| File Versions | Stack (Linked List)      |
| Recycle Bin   | Stack                    |
| File Search   | Hash Table + Queue       |
| File Sharing  | Graph (Adjacency Matrix) |
| Permissions   | Graph                    |
| Cloud Sync    | Queue                    |
| Recent Files  | Array                    |

---

## ⚙️ Technologies

* **Language:** C++
* **Concepts:**

  * Object-Oriented Programming (OOP)
  * Data Structures
  * Algorithms
  * System Design

---

## 🛠️ How to Run

```bash
# Compile
g++ main.cpp -o file_system

# Run
./file_system
```

---

## 📋 Menu Options

```
1. Signup
2. Login
3. Recover Password
4. Logout
5. Create File
6. Update File
7. View Latest File
8. View All Versions
9. Rollback File
10. Delete File
11. Restore File
12. Show Recycle Bin
13. Show Recent Files
14. Share File
15. BFS Traversal
16. DFS Traversal
17. Compress File
18. File Search
19. Cloud Sync
20. Grant Permissions
21. Show File Metadata
0. Exit
```

---

## 🎯 Learning Outcomes

* Practical implementation of **Data Structures**
* Understanding of **System Architecture**
* Role-based **Access Control Systems**
* Simulation of **Cloud Sync & File Systems**
* Use of **Graphs, Stacks, Queues, Hash Tables**

---

## 📌 Future Improvements

* GUI (Qt / Web-based frontend)
* File persistence (save to disk)
* Encryption for security
* Multi-user concurrency
* Real cloud API integration

---

## 👩‍💻 Author

**Faryal Hyder**

---

