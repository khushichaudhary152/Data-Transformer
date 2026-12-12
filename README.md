<div align="center">

🚀 DATA TRANSFORMER

✨ SQL DATA ANALYSIS & TRANSFORMATION PROJECT ✨

Transforming Data into Meaningful Insights

Joins • Subqueries • Date Functions • String Functions • Window Functions • CASE Expressions

</div>

⸻

## 📌 Project Overview

Data Transformer is a comprehensive SQL project designed to enhance practical knowledge of advanced SQL operations.

This project simulates a Corporate Data Analysis System using three main database tables: Customers, Orders, and Employees.

It demonstrates how SQL can be used to retrieve, manipulate, transform, and analyze data efficiently.

## 🎯 Objectives

* Understand different types of SQL Joins.
* Perform Subqueries.
* Work with Date and String Functions.
* Implement Window Functions.
* Calculate Running Totals.
* Rank records using RANK().
* Categorize data using CASE Expressions.

## 🛠️ Technologies Used

Technology	Purpose
MySQL	Database Management
SQL	Data Manipulation
MySQL Workbench	SQL Development Environment
GitHub	Project Hosting

## 📂 Database Structure

The project contains three tables:

1. Customers Table

Column	Data Type
CustomerID	INT (Primary Key)
FirstName	VARCHAR(50)
LastName	VARCHAR(50)
Email	VARCHAR(100)
RegistrationDate	DATE

2. Orders Table

Column	Data Type
OrderID	INT (Primary Key)
CustomerID	INT (Foreign Key)
OrderDate	DATE
TotalAmount	DECIMAL(10,2)

3. Employees Table

Column	Data Type
EmployeeID	INT (Primary Key)
FirstName	VARCHAR(50)
LastName	VARCHAR(50)
Department	VARCHAR(50)
HireDate	DATE
Salary	DECIMAL(10,2)

🔄 Project Workflow

flowchart TD
    A([Start Project]) --> B[Create Database]
    B --> C[Create Tables]
    C --> D[Insert Sample Data]
    D --> E[SQL Joins]
    E --> F[Subqueries]
    F --> G[Date Functions]
    G --> H[String Functions]
    H --> I[Window Functions]
    I --> J[CASE Expressions]
    J --> K[Analyze Results]
    K --> L([Project Completed])

## 📚 SQL Tasks Performed

1. SQL Joins

* INNER JOIN
* LEFT JOIN
* RIGHT JOIN
* FULL OUTER JOIN using UNION

2. Subqueries

* Find customers who placed orders above the average order amount.
* Find employees earning above the average salary.

3. Date Functions

* Extract YEAR and MONTH.
* Calculate date differences using DATEDIFF().
* Format dates using DATE_FORMAT().

4. String Functions

* CONCAT() – Combine first and last names.
* REPLACE() – Replace part of a string.
* UPPER() – Convert text into uppercase.
* LOWER() – Convert text into lowercase.
* TRIM() – Remove extra spaces.

5. Window Functions

* Calculate Running Total using SUM() OVER().
* Rank orders using RANK() OVER().

6. CASE Expressions

* Assign discounts based on order amounts.
* Categorize employee salaries as High, Medium, or Low.

## 📊 Sample Data

Customers

CustomerID	FirstName	LastName
1	Ritu	Patel
2	Isha	Shah

Orders

OrderID	CustomerID	TotalAmount
101	1	150.50
102	2	200.75

Employees

EmployeeID	Name	Department	Salary
1	Mark Johnson	Sales	50000
2	Susan Lee	HR	55000

## 📸 Project Screenshots


## show tables

<img width="1617" height="202" alt="data transfore table" src="https://github.com/user-attachments/assets/2ef00bb5-9c05-4d52-a920-39853f21769a" />


## customer table

<img width="1542" height="181" alt="customer table" src="https://github.com/user-attachments/assets/82896b37-4133-41c4-be05-54011b34ea14" />

## orders

<img width="1625" height="217" alt="orders" src="https://github.com/user-attachments/assets/02b137fe-4e81-4a9d-a981-ed0dfe4d77e4" />


## 📁 Project Structure

DATA-TRANSFORMER/
│
├── README.md
├── data_transformer.sql
│
└── screenshots/
    ├── database.png
    ├── tables.png
    ├── customers.png
    ├── orders.png
    ├── employees.png
    └── queries.png

## ⚙️ How to Run the Project

1. Install MySQL Workbench.
2. Open MySQL Workbench.
3. Connect to your MySQL Server.
4. Open a new SQL query tab.
5. Execute the database creation script.
6. Create all three tables.
7. Insert the sample data.
8. Execute all 17 SQL queries.
9. Verify the results.

## 📝 Assumptions

* Employee salary categories use assumed salary thresholds:
    * High: Salary >= 55000
    * Medium: Salary >= 50000
    * Low: Salary < 50000
* Discount rules:
    * Above 1000: 10% discount.
    * Above 500: 5% discount.
    * Otherwise: No discount.
* FULL OUTER JOIN is implemented using LEFT JOIN, RIGHT JOIN, and UNION because MySQL does not directly support FULL OUTER JOIN.

🎓 Learning Outcomes

Through this project, I gained practical knowledge of:

* Relational Database Management.
* SQL Joins and Subqueries.
* Data Transformation.
* Date and String Manipulation.
* Window Functions.
* Conditional Logic using CASE.
* Writing Advanced SQL Queries.

## 👩‍💻 Author

Khushi Chaudhary

Project: Data Transformer

Technology: MySQL & SQL

⸻

<div align="center">

✨ THANK YOU FOR VISITING ✨

Keep Learning | Keep Practicing | Keep Growing

⭐ If you like this project, don’t forget to star the repository!

</div>
