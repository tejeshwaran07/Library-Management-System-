# 📚 Library Management System

A desktop application built with **Python**, **Tkinter**, and **SQLite** to manage books, students, and book issue/return records.

## Features

**Student**
- Self-registration with Full Name, Student ID, Roll No., Date of Birth, and Standard
- Secure login with hashed passwords
- Profile card showing their own details
- Search books by title or author
- View their own issued books, due dates, and return status

**Admin**
- Add and delete books
- View all registered students
- Issue books with automatic due-date calculation
- Mark books as returned, with automatic copy-count updates
- Full report of all issue and return records

**Other**
- Input validation (date format, duplicate IDs and usernames, password match)
- SHA-256 password hashing
- SQLite database created automatically on first run

## Tech Stack
- Python 3
- Tkinter (GUI)
- SQLite3 (database)

## Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/your-username/library-management-system.git
   cd library-management-system
   ```
2. Run the application
   ```bash
   python library_management_system.py
   ```
No extra libraries are required. Tkinter and SQLite come with Python.

## Default Admin Login
| Username | Password |
|----------|----------|
| admin    | admin123 |

Students can create their own account using **Register here** on the login screen.

## Project Structure
```
library-management-system/
├── library_management_system.py   # Main application
└── library.db                     # Auto-created on first run
```

## Database Tables
- `users` – login credentials and roles
- `students` – student profile details
- `books` – book catalogue and copy counts
- `issued_books` – issue and return records
