# 📚 Library Management System

<div align="center">

![Java](https://img.shields.io/badge/Java-Backend-orange?style=for-the-badge&logo=openjdk)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql)
![Swing](https://img.shields.io/badge/Java-Swing-red?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker)

### A modern Java + MySQL desktop Library Management System

</div>

---

## ✨ Overview

This project is a **Library Management System (LMS)** built using **Java Swing** and **MySQL**.

It provides an interactive desktop interface for managing books, customers, borrowing operations, and library administration.

The system supports both:

- 👤 Customer access
- 🔐 Admin management

---

## 🚀 Features

### 👤 Customer Features

- 📖 Display available books
- 🔎 Search books
- 📚 Borrow books
- ↩️ Return books
- 💬 Submit customer feedback

---

### 🔐 Admin Features

- 📚 View all books
- ➕ Add new books
- 🔎 Search books
- 👥 View customer borrowing details
- 💬 View customer feedback
- 🛠 Library management dashboard

---

## 🏗 Tech Stack

| Technology | Purpose |
|------------|---------|
| Java Swing | GUI/Desktop Interface |
| MySQL | Database |
| JDBC | Database Connectivity |
| Docker | Database Containerization |

---

## 📂 Project Structure

```bash
project/
│
├── LibraryGUI.java
├── lms.sql
├── docker-compose.yml
├── mysql-connector-j-9.1.0.jar
├── logo1.png
├── logo2.png
├── logo3.png
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Start MySQL with Docker

```bash
docker-compose up -d
```

This automatically:

- Creates MySQL container
- Creates database `lms`
- Imports `lms.sql`

---

### 2. Compile the Project

### Windows

```bash
javac -cp ".;mysql-connector-j-9.1.0.jar" LibraryGUI.java
```

### Linux / Mac

```bash
javac -cp ".:mysql-connector-j-9.1.0.jar" LibraryGUI.java
```

---

### 3. Run the Application

### Windows

```bash
java -cp ".;mysql-connector-j-9.1.0.jar" LibraryGUI
```

### Linux / Mac

```bash
java -cp ".:mysql-connector-j-9.1.0.jar" LibraryGUI
```

---

## 🔑 Default Admin Credentials

```text
Username: admin123
Password: 654321
```

---

## 🖼 Application Preview

The application includes:

- Login interface
- Customer dashboard
- Admin dashboard
- Book management system
- Feedback and borrowing system

---

## 👨‍💻 Author

**Khalil Pal*

Built with Java, JDBC and MySQL.

---

<div align="center">

⭐ If you like this project, consider starring the repository.

</div>
