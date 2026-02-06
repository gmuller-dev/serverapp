# Server Management Application

Full-stack server management application with Angular frontend and Spring Boot backend.

## Structure

```
.
├── frontend/     # Angular application (UI)
└── backend/      # Spring Boot API (Java)
```

## Frontend
- **Framework:** Angular
- **Location:** `/frontend`
- **Build:** `npm install && ng build`

## Backend
- **Framework:** Spring Boot
- **Location:** `/backend`
- **Build:** `./mvnw spring-boot:run`

## Quick Start

1. Start the backend:
   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```

2. Start the frontend:
   ```bash
   cd frontend
   npm install
   ng serve
   ```

---
*Merged from servermanagment-backend and serverapp*
