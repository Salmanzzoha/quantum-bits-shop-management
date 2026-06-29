<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&pause=1000&color=00B4D8&center=true&vCenter=true&width=600&lines=Quantum+Bits+%F0%9F%96%A5%EF%B8%8F;Computer+Shop+Management+System" alt="Typing SVG" />

<br/>

![C#](https://img.shields.io/badge/C%23-%23239120.svg?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%204.8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio%202022-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D6?style=for-the-badge&logo=windows&logoColor=white)

<br/>

![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![Course](https://img.shields.io/badge/Course-OOP-orange?style=flat-square)
![University](https://img.shields.io/badge/University-AIUB-blue?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey?style=flat-square)

<br/>

> *A role-based desktop application for managing employees, products, suppliers, and sales — built as an OOP course project at AIUB.*

</div>

---

## 📑 Table of Contents

- [✨ Overview](#-overview)
- [🚀 Features](#-features)
- [🧠 OOP Concepts Applied](#-oop-concepts-applied)
- [🛠️ Tech Stack](#%EF%B8%8F-tech-stack)
- [📁 Project Structure](#-project-structure)
- [🗄️ Database Setup](#%EF%B8%8F-database-setup)
- [▶️ How to Run](#%EF%B8%8F-how-to-run)
- [📸 Screenshots](#-screenshots)
- [👤 Author](#-author)

---

## ✨ Overview

**Quantum Bits Computer Shop Management System** is a Windows Forms desktop application that handles the day-to-day operations of a computer hardware shop.

- 🔑 **Admin** can manage employees, products, suppliers, and view full sales history
- 🧑‍💼 **Employee** can process sales, generate invoices, and view their transactions
- 🗃️ All data is persisted in a **SQL Server** database via a clean **ADO.NET DataAccess layer**

---

## 🚀 Features

<details>
<summary><b>🔐 Authentication System</b></summary>
<br>

- Role-based login — routes **Admin** to dashboard, **Employee** to POS screen
- Show / hide password toggle
- Input validation with user-friendly error messages
- Session management via form references

</details>

<details>
<summary><b>👤 Admin Dashboard</b></summary>
<br>

- View, add, update, and delete employee records
- Navigate to all management modules from a central panel
- Logout with confirmation dialog

</details>

<details>
<summary><b>📦 Product Management</b></summary>
<br>

- View full product catalogue with stock levels and pricing
- Add new products with category and supplier linkage
- Edit or remove existing product entries

</details>

<details>
<summary><b>🏭 Supplier Management</b></summary>
<br>

- Maintain a complete supplier directory
- Add, update, or delete supplier records
- Track contact info and address per supplier

</details>

<details>
<summary><b>🛒 Sales / POS</b></summary>
<br>

- Employee-facing point-of-sale screen
- Add products to cart, auto-calculate subtotal
- Unique invoice number generated per transaction
- Revenue tracking per sale

</details>

<details>
<summary><b>🧾 Invoice & Sales History</b></summary>
<br>

- Print-ready invoice form after every sale
- Admin can view complete transaction history
- Filter past sales by date or employee

</details>

---

## 🧠 OOP Concepts Applied

| Concept | Implementation |
|:---|:---|
| 🔒 **Encapsulation** | Private fields with public properties across all form classes and `DataAccess` |
| 🏗️ **Classes & Objects** | Each form is a distinct class; `DataAccess` is a reusable service object |
| 🔄 **Constructor Overloading** | Multiple constructors in `FormLogin`, `FormEmployee`, `FormSales`, etc. |
| ⚡ **Static Methods** | `SwitchForm()`, `LogOutWarning()`, `NumericValueOnly()` defined in `FormEmployee` |
| 🔗 **Composition** | Forms hold typed references to other forms, enabling navigation without tight coupling |
| 🧩 **Separation of Concerns** | `DataAccess` isolates all SQL logic; UI classes contain only presentation logic |

---

## 🛠️ Tech Stack

| Layer | Technology |
|:---|:---|
| **Language** | C# |
| **UI Framework** | Windows Forms (.NET Framework 4.8) |
| **Database** | Microsoft SQL Server |
| **Data Access** | ADO.NET — `SqlConnection`, `SqlCommand`, `SqlDataAdapter`, `DataSet` |
| **IDE** | Visual Studio 2022 |

---

## 📁 Project Structure

```
📦 QuantumBitsComputerShopManagementSystem
 ├── 📄 QuantumBitsComputerShopManagementSystem.sln
 │
 └── 📁 QuantumBitsComputerShopManagementSystem/
     │
     ├── 🔌 DataAccess.cs                      ← SQL connection & query execution layer
     ├── 🚀 Program.cs                          ← Application entry point
     ├── ⚙️  App.config
     │
     ├── 🔐 FormLogin.cs                        ← Login screen (role-based routing)
     ├── 👤 FormEmployee.cs                     ← Admin dashboard & navigation hub
     ├── 📦 FormProductDetails.cs               ← Product catalogue & management
     ├── 🏭 FormSupplier.cs                     ← Supplier directory
     ├── 🛒 FormSales.cs                        ← POS / sales processing (employee)
     ├── 📊 FormSalesHistory.cs                 ← Transaction history (admin)
     ├── 🧾 FormPrintInvoice.cs                 ← Invoice print form
     │
     ├── ✏️  FormUpdateEmployeeInfo.cs           ← Edit employee record
     ├── ✏️  FormUpdateProductInfo.cs            ← Edit product record
     ├── ✏️  FormUpdateSupplierInfo.cs           ← Edit supplier record
     │
     └── 📁 Properties/
         ├── AssemblyInfo.cs
         ├── Resources.Designer.cs
         └── Settings.Designer.cs
```

---

## 🗄️ Database Setup

**Step 1** — Open **SQL Server Management Studio (SSMS)** and create the database:

```sql
CREATE DATABASE QuantumBitsComputerShopManagementSystem;
```

**Step 2** — Create the required tables:

```sql
-- 👤 Users
CREATE TABLE UserInformation (
    UserID    INT PRIMARY KEY IDENTITY,
    FullName  VARCHAR(100),
    Password  VARCHAR(100),
    Role      VARCHAR(20)   -- 'admin' or 'employee'
);

-- 📦 Products
CREATE TABLE Products (
    ProductID    INT PRIMARY KEY IDENTITY,
    ProductName  VARCHAR(100),
    Category     VARCHAR(50),
    Price        INT,
    Stock        INT,
    SupplierID   INT
);

-- 🏭 Suppliers
CREATE TABLE Suppliers (
    SupplierID   INT PRIMARY KEY IDENTITY,
    SupplierName VARCHAR(100),
    Contact      VARCHAR(50),
    Address      VARCHAR(200)
);

-- 🛒 Sales
CREATE TABLE Sales (
    InvoiceNo   INT PRIMARY KEY IDENTITY,
    EmployeeID  INT,
    ProductID   INT,
    Quantity    INT,
    SubTotal    INT,
    SaleDate    DATETIME DEFAULT GETDATE()
);
```

**Step 3** — Seed a default admin account:

```sql
INSERT INTO UserInformation (FullName, Password, Role)
VALUES ('Admin', 'admin123', 'admin');
```

**Step 4** — Update the connection string in `DataAccess.cs`:

```csharp
this.Sqlcon = new SqlConnection(
    @"Data Source=YOUR_SERVER_NAME;
      Initial Catalog=QuantumBitsComputerShopManagementSystem;
      Integrated Security=True;"
);
```

> 💡 Replace `YOUR_SERVER_NAME` with your SQL Server instance — e.g. `DESKTOP-XXXX\SQLEXPRESS`

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/Salmanzzoha/quantum-bits-shop-management.git

# 2. Open in Visual Studio 2022
#    → File > Open > Project/Solution
#    → Select QuantumBitsComputerShopManagementSystem.sln

# 3. Set up the database (see above)

# 4. Update DataAccess.cs with your SQL Server name

# 5. Build & Run
#    → Press Ctrl + F5
```

> ⚠️ **Prerequisites:** Windows OS · Visual Studio 2022 · SQL Server (Express or higher) · .NET Framework 4.8

---

## 📸 Screenshots

> 🖼️ *Screenshots of Login Form, Admin Dashboard, Sales Screen, and Invoice will be added here.*

---

## 👤 Author

<div align="center">

### Salman Zzoha

*B.Sc. in Computer Science & Engineering*
*American International University-Bangladesh (AIUB)*

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-Salmanzzoha-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Salmanzzoha)
[![Portfolio](https://img.shields.io/badge/Portfolio-salmanzzoha.github.io-00B4D8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://salmanzzoha.github.io)

</div>

---

<div align="center">

*📌 Developed as part of the Object-Oriented Programming (OOP) course — AIUB, 2025*

⭐ If you found this useful, consider starring the repo!

</div>
