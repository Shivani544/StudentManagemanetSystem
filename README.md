# Student Management System

## Project Overview

The Student Management System is a simple ASP.NET Core Web API project developed to manage student records. It provides RESTful APIs to perform Create, Read, Update, and Delete (CRUD) operations on student data using SQL Server as the database.

This project follows a simple layered architecture and is developed using ASP.NET Core Web API and Entity Framework Core.

---

## Technologies Used

- ASP.NET Core Web API
- C#
- Entity Framework Core
- SQL Server
- Swagger (OpenAPI)
- Visual Studio Code

## Features

- Add New Student
- Get All Students
- Get Student by ID
- Update Student Details
- Delete Student
- Database Integration using Entity Framework Core
- Swagger API Documentation

## Project Structure


StudentManagementSystem
│
├── Controllers
│   └── StudentController.cs
│
├── Models
│   └── Student.cs
│
├── Data
│   └── ApplicationDbContext.cs
│
├── Services
│   └── StudentService.cs
│
├── Program.cs
├── appsettings.json
├── StudentManagementSystem.csproj
└── README.md


## Student Model

The Student entity contains the following fields:

- Id
- Name
- Email
- Age
- Course
- CreatedDate

## Author

Shivani Gire
