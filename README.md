# Library Management System

A desktop application for managing a library — built with Python (Tkinter) and MySQL.

## Features

**Admin**
- Add, delete, and search books
- Manage student accounts
- View and process borrow/return requests
- View full transaction history

**Student**
- Browse and search available books
- Borrow and return books
- View current borrowings and history
- Request book renewals (limited to one per borrow, non-overdue only)

## Tech Stack

- **Frontend:** Python, Tkinter
- **Database:** MySQL
- **Connector:** mysql-connector-python
- **Config:** python-dotenv

## Database Schema

| Table | Description |
|---|---|
| `user` | Login credentials and roles (Admin / Normal) |
| `students` | Student details linked to user accounts |
| `books` | Book catalogue with copy counts |
| `borrowedbooks` | Active and past borrow records |
| `transactions` | Full audit log of borrow/return events |
| `authors` | Author details |
| `publishers` | Publisher details |
| `*_backup` | Soft-delete backup tables for each entity |

Key database features: stored procedures (`borrowbook`, `returnbook`), triggers for inventory management and soft deletes, role-based MySQL users.

## Setup

### Prerequisites
- Python 3.8+
- MySQL 8.0+

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/library-management-system.git
cd library-management-system
```

### 2. Install Python dependencies
```bash
pip install mysql-connector-python python-dotenv
```

### 3. Set up the database
Run the SQL script in your MySQL client:
```bash
mysql -u root -p < SQL.sql
```

### 4. Configure environment variables
Copy `.env.example` to `.env` and fill in your MySQL password:
```bash
cp .env.example .env
```

Edit `.env`:
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_actual_password
DB_NAME=LibraryDB
```

> ⚠️ Never commit your `.env` file. It's already in `.gitignore`.

### 5. Run the app
```bash
python Frontend__1_.py
```

## Default Login Credentials

| Username | Password | Role |
|---|---|---|
| `admin1` | `1234a` | Admin |
| `RB101` | `1234n` | Student |
| `JF101` | `1234n` | Student |

## Project Structure

```
library-management-system/
├── Frontend__1_.py     # Main application
├── SQL.sql             # Database schema, seed data, triggers & procedures
├── .env.example        # Environment variable template
├── .gitignore
└── README.md
```
