# PG Maintain Monitor

A small full-stack PG/hostel record-management project with a Spring Boot REST API, a browser-based frontend, and MySQL persistence.

## Current functionality

- Add, list, update, and delete student/tenant records.
- Store name, room number, mobile number, fee amount, and fee-paid status.
- Search and filter records in the frontend, including fee status.
- View basic dashboard counts.

> Scope note: the current backend manages student and fee records. Maintenance-ticket tracking, authentication, and role-based access are not implemented yet.

## Technology

- Java 17 and Spring Boot
- Spring Web and Spring Data JPA
- MySQL
- HTML, CSS, and vanilla JavaScript
- Maven

## Repository layout

```text
pg-maintain-monitor/
├── pgdata/                 # Spring Boot backend
│   ├── pom.xml
│   └── src/
└── pgdata-frontend/        # Browser frontend
    ├── index.html
    ├── script.js
    └── style.css
```

## Run locally

### 1. Requirements

Install JDK 17, Maven, and MySQL.

### 2. Create the database

```sql
CREATE DATABASE pgdata;
```

### 3. Configure database environment variables

The backend reads its connection settings from environment variables. The URL defaults to the local database shown below; username and password must be set.

PowerShell (current terminal only):

```powershell
$env:DB_URL = "jdbc:mysql://localhost:3306/pgdata"
$env:DB_USERNAME = "your_mysql_username"
$env:DB_PASSWORD = "your_mysql_password"
```

Do not commit real credentials to Git.

### 4. Start the backend

```powershell
cd pgdata
mvn spring-boot:run
```

The backend runs on port 8080.

### 5. Open the frontend

Open `pgdata-frontend/index.html` in a browser while the backend is running.

## REST API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/students/add` | Add a record |
| GET | `/students/students` | List records |
| PUT | `/students/update/{id}` | Update a record |
| DELETE | `/students/delete/{id}` | Delete a record |

## Future improvements

- Add maintenance request records and status workflow.
- Add authentication and authorization.
- Replace fee amounts represented as floating-point values with `BigDecimal`.
- Add request validation, automated tests, and centralized error handling.

## Author

Janardhan — [GitHub](https://github.com/Janardhan493)
