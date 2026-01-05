📚 Library Database Management System (LDMS)

A web-based Library Database Management System developed using PHP, MySQL, HTML, and CSS.  
The system manages books, students, authors, borrowing and returning of books, donations, and bestseller tracking using a relational database design with foreign key constraints.

✨ Features

📖 Book Management
   Add, view, and delete books
   Track available copies
   Linked with authors using foreign keys

👨‍🎓 Student Management
   Add, view, and delete students
   Student borrow history maintained

 ✍️ Author Management
   Add and delete authors
   Cascade delete removes related books automatically

🔄 Borrow & Return System
   Students can borrow and return books
   Available copies update automatically
   Borrow records stored for transaction history

🏆 Bestseller Tracking
   Tracks most borrowed books
   Stores year-wise sales/borrow count

🎁 Donations Module
   View and add donations from a single page

🔐 Data Integrity
   Foreign key constraints
   Cascade delete for dependent records
   Prevents invalid data operations



🛠️ Tech Stack

Frontend: HTML, CSS  
Backend: PHP  
Database: MySQL (MariaDB)  
Server: XAMPP (Apache + MySQL)



📁 Project Structure
LDMS/
│
├── index.php
├── config/
│ └── db.php
│
├── books/
│ ├── view_books.php
│ ├── add_books.php
│ └── delete_books.php
│
├── students/
│ ├── view_students.php
│ ├── add_students.php
│ └── delete_students.php
│
├── authors/
│ ├── view_authors.php
│ ├── add_author.php
│ └── delete_author.php
│
├── donations/
│ ├── view_donations.php
│ └── add_donation.php
│
├── bestsellers/
│ └── view_bestsellers.php
│
├── management/
│ ├── borrow_book.php
│ └── return_book.php
│
└── README.md


🗄️ Database Design Overview

Main Tables
`books`
 `students`
 `authors`
 `borrow_records`

Relationships
- Authors → Books (One-to-Many)
- Students → Borrow Records (One-to-Many)
- Books → Borrow Records (One-to-Many)

🚀 How to Run the Project (From Scratch)

 1️⃣ Install XAMPP
Download and install XAMPP:
https://www.apachefriends.org/


Start:
- Apache
- MySQL

 2️⃣ Clone / Copy Project
Place the project inside:
C:\xampp\htdocs\

Final path:
C:\xampp\htdocs\LDMS



3️⃣ Create Database

1. Open:
http://localhost/phpmyadmin
2. Click Databases
3. Create database:
ldms

4️⃣ Create Tables
Run the SQL scripts provided in the project (or manually create tables) including:
- `books`
- `students`
- `authors`
- `donations`
- `bestsellers`
- `borrow_records`

Make sure foreign keys are created correctly.

5️⃣ Configure Database Connection

Open:
config/db.php

Update if required:
```php
$conn = mysqli_connect("127.0.0.1", "root", "", "ldms", 3307);

(Use port 3306 or 3307 depending on your MySQL configuration.)

Run the Application
Open the browser
http://localhost/LDMS

Sample Workflow

Add authors

Add books linked to authors

Add students

Borrow books → available copies decrease

Return books → available copies increase

Track popular books via bestseller module

Learning Outcomes

Practical implementation of DBMS concepts

Foreign key constraints and cascade delete

Transaction-based systems (borrow & return)

PHP–MySQL integration

Real-world CRUD operations

Future Enhancements

Role-based login (Admin / Student)

Due date and fine calculation

Search and filter functionality

Dashboard with analytics


Author
Bhuvi N Manchi
B.Tech – Computer Science & Technology in Artificial Intelligence and Machine Learning
CMR University

License

This project is created for educational purposes.