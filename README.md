🏢 HR-Management-System-using-Python-and-MySQL

The HR Management System is a Python-based console application that enables an organization to manage employee details efficiently. It uses MySQL as the backend database to store employee records such as ID, Name, Email, Phone Number, Address, Post, and Salary.

This project demonstrates how to connect Python with MySQL, perform CRUD operations (Create, Read, Update, Delete), validate inputs using Regular Expressions, and create an interactive menu-driven system.

🚀 Features
➕ Add Employee
Add a new employee record with validations for unique ID, unique name, valid email, and valid phone number.

👀 Display Employee Records
View all stored employee details in a formatted manner.

✏️ Update Employee Record
Update employee details such as Email, Phone Number, and Address.

📈 Promote Employee
Increase an employee’s salary by updating the database record.

❌ Remove Employee
Delete an employee’s record from the database.

🔎 Search Employee
Search employee details by their ID.

📋 Interactive Menu
Intuitive CLI menu-based navigation for ease of use.

🛠️ Requirements
Before running the project, ensure you have the following installed:

Python 3

MySQL Database

mysql-connector-python library

Install the required package with:

bash
pip install mysql-connector-python


🗄️ Database Setup
Open MySQL and create a database named employee:

sql
CREATE DATABASE employee;
Use the created database:

sql
USE employee;
Create a table empdata to store employee details:

sql
CREATE TABLE empdata (
    Id INT PRIMARY KEY,
    Name VARCHAR(50) UNIQUE,
    Email_Id VARCHAR(100),
    Phone_no VARCHAR(15),
    Address VARCHAR(255),
    Post VARCHAR(50),
    Salary INT
);


▶️ How to Run

Clone this repository or download the project files.

bash

git clone https://github.com/mewaghmareajinkya/HR-Management-System-using-Python-and-MySQL.git

Navigate to the project folder.

bash

cd employee-management-system

Run the Python script.

bash

python employee_management.py

The menu interface will appear on the terminal:

text
************************************
       -->> Employee Management System <<--
************************************
1. Add Employee
2. Display Employee Record
3. Update Employee Record
4. Promote Employee Record
5. Remove Employee Record
6. Search Employee Record
7. Exit

-->> Choice Options: [1/2/3/4/5/6/7] <<--


📂 Project Structure
text
employee-management-system/
│
├── employee_management.py   # Main Python script
├── README.md                # Documentation (this file)
└── requirements.txt         # Required dependencies


🔑 Key Concepts Learned
Connecting Python with MySQL using mysql-connector

Performing CRUD operations in relational databases

Using Regular Expressions (Regex) for email and phone validation

Building a menu-driven console application in Python

Handling user input validation and database constraints


💡 Future Enhancements
✅ Add GUI (Graphical User Interface) using Tkinter or PyQt
✅ Implement Role-based authentication (Admin/Employee)
✅ Export employee records to CSV/Excel
✅ Add Unit Tests for reliability
