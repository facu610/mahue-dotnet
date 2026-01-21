# MahueApp

Backend Web API built with **.NET 10**, following **Clean Architecture** principles, designed to manage users, students, classes and inventory.  
This project is intended to be deployed using **Docker** and **PostgreSQL**, with a modern frontend (Next.js) added later.

---

## 🚀 Tech Stack

- **.NET 10**
- **ASP.NET Core Web API**
- **Clean Architecture**
- **Entity Framework Core** (planned)
- **PostgreSQL** (planned)
- **Docker & Docker Compose** (planned)
- **Swagger / OpenAPI**

---

## 🧱 Architecture

The solution follows **Clean Architecture**, separating concerns into independent projects:

```
MahueApp
│
├── MahueApp.Domain
│   └── Core business entities and domain logic
│
├── MahueApp.Application
│   └── Use cases, DTOs, interfaces and business rules
│
├── MahueApp.Infrastructure
│   └── Database, EF Core, Identity and external integrations
│
└── MahueApp.Api
    └── REST API, controllers, middleware and configuration
```

### Dependency rules

- `Domain` has no dependencies
- `Application` depends only on `Domain`
- `Infrastructure` depends on `Application` and `Domain`
- `Api` depends on `Application` and `Infrastructure`

---

## 📦 Current Status

✅ Solution structure created  
✅ API running  
✅ Swagger enabled  
🚧 Database integration (PostgreSQL + EF Core) — in progress  
🚧 Authentication & roles — planned  
🚧 Frontend (Next.js) — planned  

---

## ▶️ Running the API locally

### Prerequisites
- .NET 10 SDK
- Git

### Run
From the repository root:

```bash
dotnet run --project src/MahueApp.Api
```

The API will be available at:

- http://localhost:5183
- Swagger UI: http://localhost:5183/swagger

---

## 🛠 Development Notes

- The project is developed using **VS Code** and **.NET CLI** (no Visual Studio required).
- PostgreSQL will be run locally using **Docker** for development.
- Configuration values (connection strings, secrets) will be managed using environment variables.

---

## 📌 Future Improvements

- PostgreSQL integration with EF Core
- ASP.NET Core Identity with roles (Admin, Teacher, Student)
- Inventory stock management
- Class scheduling and enrollments
- Dockerized production setup
- Frontend with Next.js

---

## 📄 License

This project is for learning and internal use. License will be defined if needed.
