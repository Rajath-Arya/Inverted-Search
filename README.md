# 🔍 Inverted Search

![C](https://img.shields.io/badge/Language-C-blue)
![Data Structures](https://img.shields.io/badge/Data%20Structures-Hash%20Table-green)
![Platform](https://img.shields.io/badge/Platform-Linux-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📖 Overview

The **Inverted Search** project is a console-based application developed in **C** that creates an indexed database from multiple text files. It uses a **Hash Table** and **Linked Lists** to efficiently store and retrieve words along with their file references and occurrence counts, enabling fast keyword-based searching across multiple documents.

---

## ✨ Features

- Create an inverted index from multiple text files.
- Efficient Hash Table implementation for fast searching.
- Store file names and word occurrence counts.
- Search words instantly across indexed files.
- Display the complete indexed database.
- Save the database to a backup file.
- Update the database from a backup file.
- Validate duplicate files before indexing.
- Dynamic memory allocation for efficient storage.

---

## 🛠️ Technologies Used

- C Programming
- Advanced Data Structures
- Hash Tables
- Linked Lists
- File Handling
- Dynamic Memory Allocation
- Pointers
- String Manipulation
- GCC Compiler
- Makefile

---

## ⚙️ Working Principle

The application reads multiple text files and extracts individual words. Each word is stored in a hash table based on its hash index. Every hash node maintains a linked list containing the word, the files in which it appears, and the number of occurrences. This structure enables quick searching and efficient database management.

---

## 📂 Project Structure

```
Inverted_Search/
│
├── main.c
├── create_database.c
├── display_database.c
├── search_database.c
├── save_database.c
├── update_database.c
├── file_validation.c
├── hash.c
├── *.h
├── Makefile
└── README.md
```

---

## 🚀 How to Compile

Using Makefile:

```bash
make
```

Or using GCC:

```bash
gcc *.c -o inverted_search
```

---

## ▶️ How to Run

```bash
./inverted_search
```

---

## 📚 Key Learnings

- Implemented an efficient Hash Table for fast word indexing.
- Strengthened knowledge of Linked Lists and Dynamic Memory Allocation.
- Gained hands-on experience with File Handling in C.
- Improved understanding of searching algorithms and data organization.

---

## 🔮 Future Enhancements

- Case-insensitive search.
- Phrase-based searching.
- Wildcard search support.
- Graphical User Interface (GUI).
- Support for larger datasets with optimized indexing.

---

## 👨‍💻 Author

**Rajath H M**

Electronics and Communication Engineering

---

⭐ If you found this project useful, consider giving it a star on GitHub!
