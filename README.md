# Library-Management-System-Java
Library Management System (Java)

A console-based Library Management System written in plain Java. It keeps track of books and members, handles borrowing and returning, and gives each member a membership (Diamond, Premium or Original) that decides how many books they can borrow.

The project demonstrates the Java Collections Framework, Streams and lambdas, Enums, and Exception Handling in a small, easy-to-read application.

Table of Contents
Project Overview
Features
Tech Stack
Project Structure
Setup and Run
Example Output
How It Works
Environment Variables
API and Database Notes
Team Member Contributions
Future Scope
Project Overview

Paper registers make it easy to lose track of who has a book, or to issue the same book to two people. This project replaces that with a small Java program that:

stores every book with its code, title, author and availability,
registers members with a membership type,
issues and returns books while checking the rules,
and shows clear error messages instead of crashing when something goes wrong.

The program starts with sample data (3 books and 3 members) so it can be tried immediately.

Features
#	Menu choice	What it does
1	Add book	Saves a new book. It gets the next code (B104, B105, ...) and starts as Available.
2	Remove book	Deletes a book. Not allowed if the book is currently issued.
3	Add member	Registers a member and asks for a membership (Diamond, Premium or Original).
4	Borrow book	Issues a book to a member. Checks that the book is free and the member is under their limit.
5	Return book	Takes a book back and marks it Available again.
6	Search books	Finds books by title or author. Capital letters are ignored.
7	Available / Unavailable books	Shows two lists, books on the shelf and books that are issued, each sorted A to Z.
8	List members	Shows a table with a Membership column and books held out of the limit (for example 1/5).
9	Show member's books	Lists the books one member currently holds.
0	Exit	Stops the program.
Membership limits
Membership	Books allowed
Diamond	5
Premium	4
Original	3
Tech Stack
Technology	Used for
Java (JDK 8 or newer)	The programming language
Java Collections (LinkedHashMap, ArrayList)	Storing books, members and borrowed books
Streams and lambdas	Searching and filtering books
Comparator	Sorting books A to Z
Enum (Membership)	The three membership types and their limits
Exception handling	Custom exceptions, throw, throws, try / catch / finally
Eclipse IDE	Development (any Java IDE works)
Console (Scanner)	Text menu for input and output

No external libraries, frameworks or build tools are needed.

Project Structure
Library-Management-System/
├── README.md
├── docs/
│   └── Library_Management_System_Java.docx
└── src/
    └── library/
        ├── Main.java                     Menu, input and output
        ├── Library.java                  All the logic (add, remove, borrow, return, search)
        ├── Book.java                     Book details and availability
        ├── Member.java                   Member details and borrowed books
        ├── Membership.java               Enum: Diamond, Premium, Original
        ├── LibraryException.java         Parent of all custom exceptions
        ├── BookNotFoundException.java    Book code does not exist
        └── BookNotAvailableException.java  Book is already issued
Setup and Run
Requirements
JDK 8 or newer. Check with java -version and javac -version.
Option 1: Command line

From the project's root folder (the one that contains src):

bash
# 1. Compile all files into a folder called "out"
javac -d out src/library/*.java

# 2. Run the program
java -cp out library.Main
Option 2: Eclipse
Click File → New → Java Project, name it LibraryManagementSystem, and untick Create module-info.java.
Right-click src, choose New → Package, and name it library.
Add the 8 .java files from src/library into that package (drag them onto the package, or use File → Import → General → File System).
Right-click Main.java, then choose Run As → Java Application.
Type a menu number in the Console tab and press Enter.
Quick test
Enter 8 to see the members and their memberships.
Enter 4, then M101, then B101 to borrow a book.
Enter 7 to see the book move to the Unavailable list.
Enter 4, then M102, then B101 to see the "already issued" error.
Enter 5, then M101, then B101 to return it.
Example Output

Menu:

===== LIBRARY MENU =====
1. Add book        6. Search books
2. Remove book     7. Available / Unavailable books
3. Add member      8. List members (with membership)
4. Borrow book     9. Show member's books
5. Return book     0. Exit

Borrowing a book:

Choice: 4
Member code (example M101): M101
Book code (example B101): B101
Book issued to Ravi (Diamond membership, 1/5 books).

Available and unavailable books:

--- Available Books ---
[B104] Atomic Habits by James Clear (Available)
[B102] Clean Code by Robert Martin (Available)
[B103] Head First Java by Kathy Sierra (Available)

--- Unavailable (Issued) Books ---
[B101] Effective Java by Joshua Bloch (Issued)

Members table:

CODE   NAME       MEMBERSHIP  BOOKS
M101   Ravi       Diamond     1/5
M102   Anita      Premium     0/4
M103   Kiran      Original    0/3

Error examples:

Error: "Effective Java" is already issued.
Error: Book with code "B999" was not found.
Error: Kiran has Original membership and can borrow only 3 books.
Error: please type a number.
How It Works
Collections
Where	Collection	Why
Library: books, members	LinkedHashMap	Find a book or member quickly by its code, and keep the order added
Member: borrowedBooks	ArrayList	The books a member currently holds
Library.searchBooks()	Stream + lambda	Filter books by title or author
Library.getBooksSorted()	Comparator	Sort books A to Z
Main.show()	Generic Collection<T>	One method prints any list
Exception handling
Where	Exception	When it happens
BookNotFoundException	Custom, extends LibraryException	The book code does not exist
BookNotAvailableException	Custom, extends LibraryException	The book is already issued
LibraryException	Custom (parent)	Member not found, limit reached, book not borrowed by that member
IllegalArgumentException	Built-in	Empty title, author or name
NumberFormatException	Built-in	Letters typed where a number is expected
Main	try / catch / finally	Shows a clear message; finally always closes the Scanner
Book codes

Books get codes B101, B102, ... and members get M101, M102, ... from a counter in Library.java. Codes are not case sensitive, so b101 works too.

Environment Variables

None. The application does not read any environment variables or configuration files.

API and Database Notes
API: none. This is a standalone console application with no web server and no REST endpoints.
Database: none. All data is kept in memory (LinkedHashMap and ArrayList), so it is lost when the program exits. The program loads sample data at start-up (3 books and 3 members) from Main.java.
Team Member Contributions
Team member	Contribution
Snigdha Kanoj	Designed and developed the whole project: the class design, collections and exception handling, the membership system, the console menu, testing, and the project document and README.
Future Scope
Save data to a file or a database (for example MySQL with JDBC) so it is not lost on exit.
Due dates and late fines.
Login for admin and member roles.
A graphical interface (Swing or JavaFX) or a web front end.
Author

Snigdha Kanoj
