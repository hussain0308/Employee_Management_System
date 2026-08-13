# Employee Management System

## 📌 Overview

The Employee Management System is a menu-driven console application developed using **Python** and **MySQL**. It allows users to manage employee records through a simple interface while demonstrating Object-Oriented Programming (OOP), CRUD operations, SQL queries, and exception handling.

---

## 🚀 Features

- Add Employee
- View All Employees
- Search Employee by ID
- Update Employee Details
- Delete Employee
- Reports Module
  - Total Employees
  - Highest Salary
  - Lowest Salary
  - Average Salary
  - Department-wise Employee Count
  - Department-wise Total Salary
- Input Validation
- Exception Handling
- Menu-Driven Interface

---

## 🛠️ Technologies Used

- Python 3.x
- MySQL
- mysql-connector-python
- Object-Oriented Programming (OOP)

---

## 📂 Project Structure

```
Employee_Management_System/
│
├── Employee_Management_System.ipynb
├── README.md
```

---

## 🗄️ Database

Database Name

```
employee_management
```

Table Name

```
employees
```

Table Structure

| Column | Data Type |
|---------|-----------|
| emp_id | INT (Primary Key) |
| name | VARCHAR(100) |
| department | VARCHAR(100) |
| salary | DECIMAL(10,2) |

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone <repository-url>
```

### 2. Navigate to the project folder

```bash
cd Employee_Management_System
```

### 3. Install the required package

```bash
pip install -r requirements.txt
```

### 4. Create the MySQL database

```sql
CREATE DATABASE employee_management;
```

### 5. Update your MySQL credentials

Modify the connection details in the notebook:

```python
connection = mysql.connector.connect(
    host="127.0.0.1",
    port=3306,
    user="root",
    password="YOUR_PASSWORD",
    database="employee_management"
)
```

### 6. Run the notebook

Open **Employee_Management_System.ipynb** in Jupyter Notebook and execute the cells in order.

---

## 📊 Reports

The application provides the following reports:

- Total Employees
- Highest Paid Employee
- Lowest Paid Employee
- Average Salary
- Department-wise Employee Count
- Department-wise Total Salary

---

## 📚 Concepts Demonstrated

- Python Programming
- Functions
- Loops
- Conditional Statements
- Object-Oriented Programming
- Exception Handling
- Input Validation
- MySQL Database Connectivity
- CRUD Operations
- SQL Aggregate Functions
  - COUNT()
  - SUM()
  - AVG()
  - GROUP BY
  - ORDER BY

---

## 🎯 Learning Outcomes

This project helped in understanding:

- Connecting Python with MySQL
- Designing a menu-driven application
- Implementing CRUD operations
- Applying Object-Oriented Programming concepts
- Writing optimized SQL queries
- Handling user input and exceptions effectively

---

## 👨‍💻 Author

** Hussain **

---

## 📄 License

This project is developed for learning and educational purposes.
