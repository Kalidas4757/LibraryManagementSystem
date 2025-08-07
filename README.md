# 📚 Library Management System (Java OOP Project)

This is a console-based Java application that allows users to manage a mini **Library Management System** using key concepts of **Object-Oriented Programming (OOP)** such as abstraction, encapsulation, and polymorphism.

## 🚀 Features

- 📘 Add books to the library
- 👤 Register new users
- 🔐 Issue books to users
- 🔄 Return books
- 📋 View all books and their issue status
- 📦 View books issued to a particular user
- 🧾 Simple terminal-based menu system for interaction

## 🧱 Technologies Used

- Language: **Java**
- IDE: IntelliJ IDEA / VS Code / Eclipse
- Tools: Java Terminal, Scanner class for input

## 📂 Project Structure

All code is written in a single file (`Main.java`) for ease of testing and compilation:

- `Book`: Class representing a book (id, title, author, issued status)
- `User`: Class representing a library user (id, name, issued book list)
- `Library`: Class managing books and users
- `Main`: Contains menu logic and user interaction

## 🧠 OOP Concepts Demonstrated

| Concept           | Description |
|------------------|-------------|
| Abstraction       | Logic is hidden within classes (`Book`, `User`, `Library`) |
| Encapsulation     | Fields are private, accessed via methods |
| Polymorphism      | `toString()` method overridden |
| HAS-A Relationship| Library has Books and Users; User has a list of Books |

## ▶️ How to Run

1. Clone the repository or copy the code to your IDE.
2. Make sure you have JDK installed (Java 8+).
3. Run the `Main` class.
4. Follow the on-screen menu to test all operations by numeric selection.

