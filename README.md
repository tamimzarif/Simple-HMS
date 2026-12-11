# 🏥 Simple Hospital Management System

\<p align="center">   \<strong>A console-based Hospital Management System built with C and fundamental Data Structures.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c](https://img.shields.io/badge/Language-C-blue?style=for-the-badge\&logo=c)" alt="C">   \<img src="[https://img.shields.io/badge/Project-Data%20Structures-orange?style=for-the-badge](https://img.shields.io/badge/Project-Data%20Structures-orange?style=for-the-badge)" alt="Data Structures">   \<img src="[https://img.shields.io/badge/Interface-Console-lightgrey?style=for-the-badge](https://img.shields.io/badge/Interface-Console-lightgrey?style=for-the-badge)" alt="Console">   \<img src="[https://img.shields.io/badge/Status-Academic%20Project-success?style=for-the-badge](https://img.shields.io/badge/Status-Academic%20Project-success?style=for-the-badge)" alt="Academic Project"> \</p>

---

## 📌 Overview

**Simple Hospital Management System** is a menu-driven C application that simulates a basic hospital patient management workflow.

The project demonstrates how different data structures can be used to organize and manage patients efficiently. Patients are registered, categorized based on emergency status, assigned doctors, and treated according to priority.

Emergency patients are always processed before normal patients, while a stack maintains the history of treated patients.

## ✨ Features

- **Patient Registration** – Add patients with an ID, name, and emergency status.
- **Patient Categorization** – Separate emergency and normal patients.
- **Emergency Priority** – Emergency patients are treated before normal patients.
- **Doctor Assignment** – Randomly assign one of five predefined doctors.
- **Patient Treatment** – Process patients according to their priority.
- **Treatment History** – Retrieve information about the most recently treated patient.
- **Menu-Driven Interface** – Perform operations through a simple console menu.

## 🧠 Data Structures Used

The main objective of this project is to demonstrate the practical use of fundamental data structures.

| Data Structure         | Purpose                                                                     |
| ---------------------- | --------------------------------------------------------------------------- |
| Singly Linked List     | Temporarily stores newly registered patients before processing.             |
| Emergency Queue (FIFO) | Holds emergency patients and prioritizes their treatment.                   |
| Normal Queue (FIFO)    | Holds normal patients in arrival order.                                     |
| Stack (LIFO)           | Maintains treated patient history and retrieves the latest treated patient. |

### How the System Works

1. **Registration:** Patient information is added to a singly linked list.
2. **Processing:** Registered patients are assigned doctors and moved into the appropriate queue.
3. **Prioritization:** Emergency patients are selected before normal patients.
4. **Treatment:** The selected patient is treated and pushed onto the treatment history stack.
5. **History:** The latest treated patient's information can be retrieved from the stack.

## 👨‍⚕️ Doctor Assignment

The system includes five predefined doctors:

- Dr Rahman
- Dr Karim
- Dr Ahmed
- Dr Sultana
- Dr Hasan

A doctor is randomly selected for each patient using C's `rand()` function.

## 🛠️ Technologies Used

- **C Programming Language**
- Standard C Libraries:
  - `stdio.h`
  - `stdlib.h`
  - `string.h`
  - `time.h`
- Dynamic Memory Allocation (`malloc()` and `free()`)
- Fundamental Data Structures and Algorithms

## 📂 Project Structure

```text
Simple-HMS/
│
├── Hospital Management System.c
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

You need a C compiler such as GCC to build and run this project.

### 1. Clone the Repository

```bash
git clone https://github.com/tamimzarif/Simple-HMS.git
```

### 2. Navigate to the Project Directory

```bash
cd Simple-HMS
```

### 3. Fix the Compilation Typo

Before compiling, open `Hospital Management System.c` and find this line:

```c
processPatients();=
```

Replace it with:

```c
processPatients();
```

### 4. Compile the Program

```bash
gcc "Hospital Management System.c" -o hospital
```

### 5. Run the Program

```bash
./hospital
```

## 🖥️ Menu Options

The application provides the following menu:

```text
--- Hospital Management System ---

1. Add Patient
2. Process Patients (Move to Queue)
3. Treat Patient
4. Show Last Treated Patient
5. Exit

Enter choice:
```

| Option | Operation                                                  |
| ------ | ---------------------------------------------------------- |
| 1      | Register a new patient                                     |
| 2      | Process registered patients and move them into queues      |
| 3      | Treat the next available patient                           |
| 4      | Display and remove the latest treated patient from history |
| 5      | Exit the application                                       |

## 🎯 Learning Objectives

This project provides practical experience with:

- Implementing a singly linked list.
- Understanding FIFO and LIFO operations.
- Working with queues and stacks.
- Using structures and pointers in C.
- Managing dynamic memory.
- Applying priority-based patient processing.
- Building a menu-driven console application.

## ⚠️ Project Limitations

- Patient information is stored in memory and is not saved permanently.
- Doctor assignment is random.
- The system uses a predefined list of five doctors.
- It does not include a database, graphical interface, billing, or appointment scheduling.
- The program is an academic demonstration of data structures, not a production-ready hospital system.

## 👨‍💻 Author

**Tamim Zarif**

- GitHub: [@tamimzarif](https://github.com/tamimzarif)
- Portfolio: [zarif.top](https://zarif.top)

---

\<p align="center">
&#x20; \<strong>Built with C | Learning Data Structures Through Practical Projects 💻\</strong>
\</p>
