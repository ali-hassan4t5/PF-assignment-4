# PF-assignment-4
A foundational C++ file handling project demonstrating full CRUD operations (Create, Read, Update, Delete) on text databases using standard streams. Developed for Programming Fundamentals at Superior University.
# C++ File Handling System (Persistent Student CRUD Ledger)

This repository contains practical implementations of data persistence in C++ through sequential file operations. The project models full **CRUD (Create, Read, Update, Delete)** operations on a flat-file database (`students.txt`) without the overhead of external database engines.

---

## 👥 Academic Profile
* **Institution:** Superior University
* **Course Title:** Programming Fundamentals (CS1104)
* **Topic:** File Handling in C++ (CRUD Operations)
* **CLO Mapping:** CLO3 (Cognitive / C3 / PLO3)
* **Student Name:** Ali Hassan
* **Roll Number:** SU92-BSSEM-F25-288
* **Instructor:** Sir Umer Khalil
* **Session:** Fall 2026

---

## 📂 System Matrix & CRUD Core Logic

The architecture relies strictly on the native `<fstream>` library to read and update standard formatted text blocks.

### ➕ 1. Create Operation (`Create_Record.cpp`)
* **Objective:** Generates the raw database ledger.
* **Mechanism:** Open files in write-only output mode using `ofstream`. It systematically captures structured streams (Roll Number, Full Name, Marks) for 5 students sequentially and appends standardized line segment dividers (`--------`).

### 📖 2. Read Operation (`Read_Records.cpp`)
* **Objective:** Parses and outputs stored flat data records.
* **Mechanism:** Provisions secure input paths using `ifstream`. It runs dynamic token checks over raw input bounds, counting record block barriers (`--------`) dynamically to display exact real-time database counts alongside the data.

### 🔄 3. Update Operation (`Update_Record.cpp`)
* **Objective:** In-place file modification engine.
* **Mechanism:** Handles modifications using a temporary staging buffer strategy (`temp.txt`). It checks values against your target `searchRoll` query. If matched, it overwrites the specific target line with updated marks while cloning untouched records safely into the new buffer.

### ❌ 4. Delete Operation (`Delete_Record.cpp`)
* **Objective:** Clears records from the file system.
* **Mechanism:** Deploys look-ahead line extraction loops. When the program hits a matching `searchRoll`, it skips writing that entire data chunk into the temporary file, effectively removing it. It then securely flashes the old store using standard `<cstdio>` system functions (`remove`/`rename`).

---

## 🛠️ How to Compile and Run

To execute any of these CRUD code scripts locally, verify that your workspace includes an active C++ environment supporting the `C++11` standard or higher.

1. **Clone the repository workspace locally:**
   ```bash
   git clone https://github.com
   cd YOUR_REPOSITORY_NAME
   ```

2. **Compile a specific CRUD operation (e.g., Update Operation):**
   ```bash
   g++ -std=c++11 -o update_app Update_Record.cpp
   ```

3. **Launch the binary executable target:**
   * **Windows Operating System:**
     ```cmd
     update_app.exe
     ```
   * **Linux / macOS Terminals:**
     ```bash
     ./update_app
     ```

---
*Maintained under the standard academic framework of the Faculty of CS & IT at Superior University.*