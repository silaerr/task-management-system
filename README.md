# Task Management System

A full-stack task management application built with Angular and ASP.NET Core. It provides a Turkish-language interface for creating, viewing, editing and deleting tasks stored in SQL Server.

## Technologies

- Frontend: Angular 21, TypeScript, PrimeNG, RxJS
- Backend: ASP.NET Core 8 Web API, C#, Entity Framework Core 8
- Database: SQL Server LocalDB
- API documentation: Swagger

## Project structure

- `frontend/`: Angular application
- `backend/`: ASP.NET Core API and EF Core migrations

## Running locally

Prerequisites: Node.js compatible with Angular 21 (e.g. 22.12+ in the Node 22 series), npm, .NET 8 SDK, SQL Server LocalDB (Windows), and the EF Core CLI 8.0.19.

### Backend

```bash
cd backend
dotnet restore
dotnet dev-certs https --trust
dotnet ef database update
dotnet run --launch-profile https
```

Install the EF CLI if necessary: `dotnet tool install --global dotnet-ef --version 8.0.19`.
The default connection uses Windows LocalDB with integrated authentication. For other SQL Server installations, configure `ConnectionStrings__DefaultConnection` through an environment variable.

The API runs at `https://localhost:7163`; Swagger is available at `https://localhost:7163/swagger` while the backend runs in Development mode.

### Frontend

In a separate terminal from the repository root:

```bash
cd frontend
npm ci
npm start
```

Open `http://localhost:4200` while both applications are running. These are local development addresses, not hosted demos.

## API endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | /api/Tasks | List tasks |
| POST | /api/Tasks | Create a task |
| PUT | /api/Tasks/{id} | Update a task title |
| DELETE | /api/Tasks/{id} | Delete a task |

## Status

Development project. Task titles are supported; authentication, due dates and completion status are not implemented. The API is intended for local development, not public production exposure. Build and runtime verification are pending.
