# 🖥️ Quantum Bits — Computer Shop Management System

A Windows Forms desktop application built with **C# (.NET Framework 4.8)** and **SQL Server** for managing the core operations of a computer hardware shop. Developed as an **Object-Oriented Programming (OOP)** course project at **American International University-Bangladesh (AIUB)**.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [OOP Concepts Applied](#oop-concepts-applied)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Setup](#database-setup)
- [How to Run](#how-to-run)
- [Screenshots](#screenshots)
- [Author](#author)

---

## Overview

**Quantum Bits Computer Shop Management System** is a role-based desktop application that allows an admin to manage employees, products, suppliers, and sales, while employees can process sales transactions and print invoices. The system uses a SQL Server backend and a clean `DataAccess` layer to abstract all database operations.

---

## Features

### 🔐 Authentication
- Role-based login system (Admin / Employee)
- Show/hide password toggle
- Input validation before login

### 👤 Admin Dashboard (FormEmployee)
- View and manage all employees
- Add new employees with full details
- Update employee information
- Delete employees from the system
- Navigate to Products, Suppliers, and Sales History

### 📦 Product Management (FormProductDetails)
- View all available products and stock levels
- Add new products with pricing and category
- Update existing product details
- Remove discontinued products

### 🏭 Supplier Management (FormSupplier)
- Add and manage suppliers
- Update supplier contact and address information
- View products linked to each supplier

### 🛒 Sales (FormSales)
- Employee-facing sales processing screen
- Search and add products to the cart
- Auto-calculate subtotal and revenue
- Generate a unique invoice number per transaction

### 🧾 Invoice Printing (FormPrintInvoice)
- Print-ready invoice generation after each sale

### 📊 Sales History (FormSalesHistory)
- Admin view of all past transactions
- Filter by date or employee

---

## OOP Concepts Applied

| Concept | How It's Used |
|---|---|
| **Encapsulation** | All form fields and DB objects wrapped in private fields with public properties (e.g., `DataAccess` class) |
| **Classes & Objects** | Each form is a class; `DataAccess` is a reusable service class |
| **Constructor Overloading** | Multiple constructors per form (e.g., `FormLogin()`, `FormLogin(FormEmployee)`) |
| **Static Methods** | `SwitchForm()`, `LogOutWarning()`, `NumericValueOnly()` in `FormEmployee` |
| **Composition** | Forms hold references to other forms (e.g., `FormEmployee` holds `FormLogin`, `FormSupplier`, etc.) |
| **Separation of Concerns** | `DataAccess` class separates all database logic from UI logic |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | C# |
| UI Framework | Windows Forms (.NET Framework 4.8) |
| Database | Microsoft SQL Server |
| IDE | Visual Studio 2022 |
| ORM / Data Access | ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataAdapter`) |

---

## Project Structure

```
QuantumBitsComputerShopManagementSystem/
│
├── DataAccess.cs                    # DB connection & query execution layer
├── Program.cs                       # Application entry point
│
├── FormLogin.cs                     # Login screen (role-based routing)
├── FormEmployee.cs                  # Admin dashboard
├── FormProductDetails.cs            # Product management
├── FormSupplier.cs                  # Supplier management
├── FormSales.cs                     # Sales/POS screen (employee)
├── FormSalesHistory.cs              # Transaction history (admin)
├── FormPrintInvoice.cs              # Invoice print form
│
├── FormUpdateEmployeeInfo.cs        # Edit employee record
├── FormUpdateProductInfo.cs         # Edit product record
├── FormUpdateSupplierInfo.cs        # Edit supplier record
│
├── Properties/
│   ├── AssemblyInfo.cs
│   ├── Resources.Designer.cs
│   └── Settings.Designer.cs
│
└── QuantumBitsComputerShopManagementSystem.csproj
```

---

## Database Setup

1. Open **SQL Server Management Studio (SSMS)**
2. Create a new database named:
   ```
   QuantumBitsComputerShopManagementSystem
   ```
3. Create the following tables (sample schema):

```sql
-- Users
CREATE TABLE UserInformation (
    UserID     INT PRIMARY KEY IDENTITY,
    FullName   VARCHAR(100),
    Password   VARCHAR(100),
    Role       VARCHAR(20)   -- 'admin' or 'employee'
);

-- Products
CREATE TABLE Products (
    ProductID    INT PRIMARY KEY IDENTITY,
    ProductName  VARCHAR(100),
    Category     VARCHAR(50),
    Price        INT,
    Stock        INT,
    SupplierID   INT
);

-- Suppliers
CREATE TABLE Suppliers (
    SupplierID   INT PRIMARY KEY IDENTITY,
    SupplierName VARCHAR(100),
    Contact      VARCHAR(50),
    Address      VARCHAR(200)
);

-- Sales
CREATE TABLE Sales (
    InvoiceNo    INT PRIMARY KEY IDENTITY,
    EmployeeID   INT,
    ProductID    INT,
    Quantity     INT,
    SubTotal     INT,
    SaleDate     DATETIME DEFAULT GETDATE()
);
```

4. Update the connection string in `DataAccess.cs`:
```csharp
this.Sqlcon = new SqlConnection(
    @"Data Source=YOUR_SERVER_NAME;
      Initial Catalog=QuantumBitsComputerShopManagementSystem;
      Integrated Security=True;"
);
```
> Replace `YOUR_SERVER_NAME` with your actual SQL Server instance name (e.g., `DESKTOP-XXXX\SQLEXPRESS`).

5. Insert a default admin user:
```sql
INSERT INTO UserInformation (FullName, Password, Role)
VALUES ('Admin', 'admin123', 'admin');
```

---

## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/Salmanzzoha/quantum-bits-shop-management.git
   ```

2. **Open the solution** in Visual Studio 2022:
   ```
   QuantumBitsComputerShopManagementSystem.sln
   ```

3. **Set up the database** as described in [Database Setup](#database-setup)

4. **Update the connection string** in `DataAccess.cs`

5. **Build and Run** (`Ctrl + F5`)

---

## Screenshots

> _Add screenshots of the Login Form, Admin Dashboard, Sales Form, etc. here._

---

## Author

**Salman Zzoha**  
B.Sc. in Computer Science & Engineering  
American International University-Bangladesh (AIUB)  

[![GitHub](https://img.shields.io/badge/GitHub-Salmanzzoha-181717?logo=github)](https://github.com/Salmanzzoha)
[![Portfolio](https://img.shields.io/badge/Portfolio-salmanzzoha.github.io-blue)](https://salmanzzoha.github.io)

---

> 📌 *This project was developed as part of the Object-Oriented Programming (OOP) course at AIUB.*
