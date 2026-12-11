# 🏥 Simple Hospital Management System

<p align="center">
  <img src="https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/Type-Console%20Application-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Topic-Data%20Structures-purple?style=for-the-badge" />
</p>

<p align="center">
  A simple Hospital Management System built using <b>C Programming Language</b> and basic Data Structures.
</p>

---

## 🌟 About The Project

**Simple Hospital Management System** is a console-based C project that helps manage patient information and treatment priority.

It uses different data structures to register patients, organize queues, assign doctors, and maintain treatment history.

## ✨ Features

- 📝 Add new patients.
- 🚨 Separate emergency and normal patients.
- 👨‍⚕️ Assign doctors randomly.
- 🏥 Treat patients based on priority.
- 📋 Manage patient queues.
- 📚 View the last treated patient.
- 💻 Simple menu-based interface.

## 🧠 Data Structures Used

| Data Structure | Purpose |
|---|---|
| 🔗 Linked List | Store registered patients |
| 🚨 Queue | Manage emergency patients |
| 👥 Queue | Manage normal patients |
| 📚 Stack | Store treatment history |

**Priority Rule:** Emergency patients are treated before normal patients.

## 🛠️ Built With

- C Programming Language
- `stdio.h`
- `stdlib.h`
- `string.h`
- `time.h`
- Pointers and Structures
- Dynamic Memory Allocation

## 📂 Project Structure

```text
Simple-HMS/
│
├── Hospital Management System.c
└── README.md
```

## 🚀 How to Run

**1. Clone the repository**

```bash
git clone https://github.com/tamimzarif/Simple-HMS.git
```

**2. Open the project folder**

```bash
cd Simple-HMS
```

**3. Compile the program**

```bash
gcc "Hospital Management System.c" -o hospital
```

**4. Run the program**

```bash
./hospital
```

> ⚠️ Before compiling, fix the existing syntax typo `processPatients();=` in the source file to `processPatients();`.

## 📋 Application Menu

```text
--- Hospital Management System ---

1. Add Patient
2. Process Patients (Move to Queue)
3. Treat Patient
4. Show Last Treated Patient
5. Exit

Enter choice:
```

## 🎯 Project Goals

- Understand Linked Lists, Queues, and Stacks.
- Practice pointers and structures in C.
- Learn FIFO and LIFO operations.
- Understand priority-based patient management.
- Apply Data Structures to a real-world-inspired problem.

## ⚠️ Limitations

- Patient data is stored temporarily in memory.
- Data is not saved after closing the program.
- Doctor assignment is random.
- This is an academic project, not a production hospital management system.

## 👨‍💻 Author

**Tamim Zarif**

- GitHub: [@tamimzarif](https://github.com/tamimzarif)
- Portfolio: [zarif.top](https://zarif.top)

---

<p align="center">
  💙 <b>Made with C | Learning Data Structures by Building Projects</b> 💙
</p>
