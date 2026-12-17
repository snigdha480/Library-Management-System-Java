# Library Management System (Java)

A console-based **Library Management System** written in plain Java. It manages books and members, handles borrowing and returning, and gives each member a tiered membership (**Diamond**, **Premium**, or **Original**) that controls how many books they can borrow.

The project demonstrates the **Java Collections Framework**, **Streams and Lambdas**, **Enums**, **Generics**, and **Exception Handling** in a clean, easy-to-read application.

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup and Run Commands](#setup-and-run-commands)
- [Environment Variables](#environment-variables)
- [API and Database Notes](#api-and-database-notes)
- [Team Member Contributions](#team-member-contributions)

---

## Project Overview

Paper registers make it easy to lose track of who has a book or to accidentally issue the same book to two people. This application solves that by:
- Storing books with their title, author, and availability status.
- Registering members with a membership tier that enforces borrowing limits.
- Issuing and returning books while validating availability and borrowing rules.
- Showing clear error messages instead of crashing when invalid input is entered.

The program pre-loads **3 sample books** (*Effective Java*, *Clean Code*, *Head First Java*) and **3 sample members** (*Ravi*, *Anita*, *Kiran*) on startup so you can test it immediately.

---

## Features

| Menu Choice | Feature | Description |
| :--- | :--- | :--- |
| `1` | **Add book** | Adds a new book (defaults to *Available*). Rejects empty fields or duplicate titles. |
| `2` | **Remove book** | Deletes a book from the library. Blocked if the book is currently issued. |
| `3` | **Add member** | Registers a new member with a chosen membership tier. |
| `4` | **Borrow book** | Issues a book to a member after checking availability and borrowing limit. |
| `5` | **Return book** | Returns an issued book and marks it *Available* again. |
| `6` | **Search books** | Case-insensitive keyword search across book titles and authors. |
| `7` | **Available / Unavailable books** | Lists available and issued books separately, sorted A–Z by title. |
| `8` | **List members** | Displays all members, their membership tier, and borrowed count (e.g., `1/5`). |
| `9` | **Show member's books** | Lists all books currently borrowed by a specific member. |
| `0` | **Exit** | Closes the scanner and exits the application cleanly. |

### Membership Tiers

| Membership | Max Books Allowed |
| :--- | :---: |
| **Diamond** | 5 |
| **Premium** | 4 |
| **Original** | 3 |

---

## Tech Stack

| Technology | Purpose |
| :--- | :--- |
| **Java (JDK 8+)** | Core programming language |
| **Java Collections (`LinkedHashMap`, `ArrayList`)** | Case-insensitive lookups by name/title while preserving insertion order |
| **Streams & Lambdas** | Filtering books in `searchBooks()` |
| **`Comparator`** | Case-insensitive alphabetical sorting (A–Z) |
| **Enums (`Membership`)** | Defining membership tiers, labels, and borrowing limits |
| **Exception Handling** | Custom checked exceptions (`LibraryException`, `BookNotFoundException`, `BookNotAvailableException`) and built-in unchecked exceptions (`IllegalArgumentException`, `NumberFormatException`) |
| **Generics** | Generic `show(Collection<T>)` helper method to print any collection |
| **Eclipse IDE / Console (`Scanner`)** | Development environment and interactive CLI |

---

## Project Structure

```text
Library-Management-System-Java/
├── README.md
└── src/
    └── library/
        ├── Book.java                       # Book details and availability
        ├── BookNotAvailableException.java  # Thrown when a book is already issued
        ├── BookNotFoundException.java      # Thrown when a book title is not found
        ├── Library.java                    # Core business logic & collections
        ├── LibraryException.java           # Parent class for custom checked exceptions
        ├── Main.java                       # Console menu, input validation & sample data
        ├── Member.java                     # Member details & borrowed books list
        └── Membership.java                 # Enum: Diamond, Premium, Original
```

---

## Setup and Run Commands

### Prerequisites
- **JDK 8 or newer** (verify with `java -version` and `javac -version`).

### Option 1: Command Line
From the project's root folder:

```bash
# 1. Clone the repository
git clone [https://github.com/snigdha480/Library-Management-System-Java.git](https://github.com/snigdha480/Library-Management-System-Java.git)
cd Library-Management-System-Java

# 2. Compile all Java files into the "out" directory
javac -d out src/library/*.java

# 3. Run the application
java -cp out library.Main
```

### Option 2: Eclipse IDE
1. Go to **File → New → Java Project**, name it `LibraryManagementSystem`, and uncheck *Create module-info.java*.
2. Right-click `src` → **New → Package** → name it `library`.
3. Add all 8 `.java` files from `src/library/` into that package.
4. Right-click `Main.java` → **Run As → Java Application**.

---

## Environment Variables

None. This application does not require any `.env` files, API keys, or external configuration variables.

---

## API and Database Notes

- **API:** None. This is a standalone console application with no web server or REST endpoints.
- **Database:** None. All data is stored **in memory** using `LinkedHashMap` and `ArrayList`, so changes reset when the program exits. Sample records are loaded automatically on startup from `Main.java`.

---

## Team Member Contributions

| Team Member | Contribution |
| :--- | :--- |
| **Snigdha Kanoj** | Sole developer: designed and implemented the OOP class architecture, tiered membership enum, Java Collections & Streams logic, custom exception hierarchy, console menu, testing, and documentation. |

---

## Author

**Snigdha Kanoj**  
GitHub: [@snigdha480](https://github.com/snigdha480)
