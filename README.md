# Sales Management System

## Project Overview

The **Sales Management System** is a database-driven application developed to manage customer sales, payment transactions, outstanding balances, and branch-wise sales operations efficiently.

The system integrates **SQL Server, Python, and Streamlit** to automate sales calculations, track customer payments, calculate pending amounts, and generate analytical reports through an interactive dashboard.

The main objective of this project is to simplify sales management, reduce manual calculations, improve payment monitoring, and support business decision-making through data analysis.

## Technologies Used

- **SQL Server** – Database creation, data storage, management, and querying.
- **Python** – Backend processing and database integration.
- **Streamlit** – Interactive dashboard and reporting interface.
- **Pandas** – Data manipulation and analysis.
- **GitHub** – Source code management and version control.

## Key Features

### 1. Customer Sales Management
- Maintain customer sales records.
- Store and manage sales transaction details.
- Track individual customer sales information.

### 2. Branch-wise Sales Tracking
- Manage multiple branch details.
- Monitor sales performance across branches.
- Generate branch-wise sales summaries.

### 3. Payment Management
- Track customer payment transactions.
- Manage multiple payment splits.
- Monitor received and pending payment amounts.

### 4. Pending Amount Calculation
- Automatically calculate outstanding balances.
- Compare total sales against received payments.
- Monitor pending customer payments.

### 5. Automated Payment Status Updates
- Implement SQL Server triggers to automatically update payment statuses.
- Maintain accurate payment records when transactions change.

### 6. Analytical Reporting
- Perform analytical SQL queries.
- Generate sales and payment summaries.
- Analyze branch-wise performance.
- Identify pending payments and collection status.

### 7. Interactive Dashboard
- Display sales and payment information using Streamlit.
- Present business insights through dashboard reports.
- Simplify monitoring of sales performance and outstanding amounts.

## Database Design

The project consists of the following database tables:

| Table Name | Description |
|---|---|
| `branches` | Stores branch information. |
| `customer_sales` | Maintains customer sales transactions. |
| `payment_splits` | Stores payment transaction details and split payments. |
| `users` | Maintains user information. |

## SQL Concepts Implemented

The project demonstrates practical implementation of the following SQL Server concepts:

- Database and table creation (`CREATE TABLE`)
- Primary Keys and Foreign Keys
- Data insertion and management
- Bulk data loading (`BULK INSERT`)
- Data retrieval and filtering
- Aggregate Functions (`SUM`, `COUNT`, `AVG`)
- Data Grouping (`GROUP BY`)
- Conditional Logic (`CASE Statements`)
- SQL Server Triggers
- INNER JOIN and LEFT JOIN
- Subqueries
- Analytical SQL Queries
- Data validation and relational database management

## Project Architecture

The application follows a simple architecture:

1. **Database Layer:** SQL Server stores customer, branch, sales, and payment information.
2. **Processing Layer:** Python handles database connectivity, data processing, and calculations.
3. **Presentation Layer:** Streamlit provides an interactive dashboard for monitoring sales and payment information.

## Project Structure

```text
Sales-Management-System/
│
├── SQL/
│   ├── create_tables.sql
│   ├── insert_data.sql
│   ├── triggers.sql
│   └── analytical_queries.sql
│
├── Python/
│   ├── database_connection.py
│   ├── sales_calculations.py
│   └── app.py
│
├── Dataset/
│   └── sales_data.csv
│
├── Documentation/
│   └── project_documentation.pdf
│
└── README.md
```

## Business Benefits

- Reduces manual sales calculations.
- Improves customer payment tracking.
- Provides better visibility into outstanding balances.
- Simplifies branch-wise sales monitoring.
- Automates payment status management.
- Supports data-driven business decisions through analytical reporting.

## Future Enhancements

- Role-based user authentication and access control.
- Automated email notifications for pending payments.
- Cloud database integration.
- Export sales and payment reports to Excel and PDF.
- Advanced sales analytics and visualizations.
- Real-time dashboard updates.

## Conclusion

The Sales Management System demonstrates the practical application of **SQL Server, Python, and Streamlit** in developing a real-world business management solution.

This project showcases database design, relational data management, SQL queries, trigger-based automation, Python integration, data analysis, and interactive dashboard development.

It provides an effective approach to managing sales transactions, monitoring customer payments, calculating outstanding balances, and analyzing branch-wise business performance.

---

**Project Domain:** Sales Management | Database Management | Data Analytics

**Developed Using:** SQL Server, Python, Streamlit, Pandas
