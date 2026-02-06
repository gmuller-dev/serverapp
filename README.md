# Server Management Application

Full-stack server management application with Angular frontend and Spring Boot backend.

## 🚀 Features

- Server inventory management
- Real-time server status monitoring
- Add, edit, and remove servers
- Track server specifications and status
- RESTful API for all operations

## 🛠️ Tech Stack

### Frontend
- **Framework:** Angular 12+
- **Language:** TypeScript
- **UI:** Responsive design

### Backend
- **Framework:** Spring Boot
- **Language:** Java
- **Build Tool:** Maven

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/gmuller-dev/serverapp.git
cd serverapp
```

### Backend Setup

```bash
cd backend
./mvnw clean install
./mvnw spring-boot:run
```

The API will be available at `http://localhost:8080`

### Frontend Setup

```bash
cd frontend
npm install
ng serve
```

The application will be available at `http://localhost:4200`

## 📁 Project Structure

```
.
├── backend/              # Spring Boot API
│   ├── src/
│   │   └── main/java/fr/mullerguillaume/server/
│   │       ├── controller/
│   │       ├── service/
│   │       ├── model/
│   │       └── repo/
│   └── pom.xml
└── frontend/             # Angular application
    ├── src/
    │   └── app/
    └── package.json
```

## 📡 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/servers` | GET | List all servers |
| `/api/servers` | POST | Create new server |
| `/api/servers/{id}` | GET | Get server by ID |
| `/api/servers/{id}` | PUT | Update server |
| `/api/servers/{id}` | DELETE | Delete server |

## 🎯 Server Model

```json
{
  "id": 1,
  "ipAddress": "192.168.1.1",
  "name": "Production Server",
  "memory": "32GB",
  "type": "Linux",
  "status": "SERVER_UP"
}
```

## 📝 Notes

This repository is a merged monorepo containing:
- Original `serverapp` (frontend)
- `servermanagment-backend` (backend)

---
*Full-stack server management solution*
