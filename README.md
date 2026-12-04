# EmployeeManagerApp

A web-based employee management application built with **ASP.NET Core MVC**, **Entity Framework Core**, and **SQL Server**. It supports full Create, Read, Update, and Delete (CRUD) workflows for managing employee records, departments, and salaries through Razor views.

## Features

* **Employee Directory (`Index`):** Browse and view employee records, including department and salary fields
* **Create Employee (`Create`):** Add new employee records with model and range validation
* **Employee Details (`Details`):** View full details for a selected employee record
* **Edit Employee (`Edit`):** Update existing employee details, departments, and salaries
* **Delete Employee (`Delete`):** Remove employee records from the database
* **Navigation Bar Integration:** Access the employees section directly from the shared layout navigation bar

## Tech Stack

* **Framework:** ASP.NET Core MVC (.NET)
* **ORM:** Entity Framework Core (Code-First Migrations)
* **Database:** Microsoft SQL Server
* **Frontend:** Razor Views (`.cshtml`) and Bootstrap

## Project Structure

```text
EmployeeManagerApp/
├── Migrations/              # EF Core database migrations and model snapshot
├── Models/
│   ├── Employee.cs          # Employee entity model (Department, Salary, etc.)
│   └── ErrorViewModel.cs    # Error view model
├── Views/
│   ├── Employees/           # CRUD Razor views (Create, Delete, Details, Edit, Index)
│   ├── Home/                # Home and Privacy views
│   └── Shared/              # Shared layout (_Layout.cshtml) and partials
├── ApplicationDbContext.cs  # EF Core database context
├── Program.cs               # Application startup, routing, and service registration
└── appsettings.json         # Application and connection string configuration
