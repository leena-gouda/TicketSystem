# TicketSystem: IT Ticketing & Incident Management

A web application for reporting IT issues and tracking them through to resolution. It was built from scratch as a hands-on training project during my IT internship at MSC Mediterranean Shipping Company, recreating the workflow of the company's internal ticketing system.

**Stack:** ASP.NET Core 8 MVC · C# · Entity Framework Core · SQL Server · Bootstrap · Chart.js · ClosedXML

![Dashboard](<screenshots with blue theme/dashboard with user being watcher and caller.png>)

## Features

- **Accounts and roles.** Users sign up and log in as **Callers** (who report issues), **Watchers** (who follow incidents) or **Admins** (who resolve them), and each role gets its own dashboard.
- **Tickets.** Users create tickets with a service type, a description and an optional file attachment, and can add watchers.
- **Incidents.** Each incident is opened from a ticket and follows the lifecycle *Opened → Work in Progress → Done → Accepted / Rejected*.
- **Routing.** Incidents are routed to an admin by service type, and a manager view assigns any unassigned incidents manually.
- **Comments.** Comment history is kept on each incident.
- **Caller feedback.** When an incident is marked done, the caller accepts or rejects the fix.
- **Analytics.** Chart.js charts show incident states and the workload per admin.
- **Reporting.** Incidents can be searched by ID and exported to Excel.

## Getting started

**Requirements:**

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- SQL Server (LocalDB or Express is enough)
- The EF Core CLI: `dotnet tool install --global dotnet-ef`

**Steps:**

```bash
git clone https://github.com/leena-gouda/TicketSystem.git
cd TicketSystem
```

1. Set the connection string in `appsettings.json` → `ConnectionStrings:DefaultConnection`. The default uses a local SQL Server with Windows authentication:
   ```
   Server=.;Database=TicketSystem;Trusted_Connection=true;TrustServerCertificate=True
   ```
2. Create the database from the migrations:
   ```bash
   dotnet ef database update
   ```
3. Run the app:
   ```bash
   dotnet run
   ```
4. Open https://localhost:7078 (or http://localhost:5051). The app starts on the sign-up page.

To try the full workflow, sign up one user with the **Admin** role and another as a **Caller**. Create a ticket as the caller, open an incident from it, and handle it as the admin.

## Project structure

```
Controllers/   HomeController: tickets, incidents, assignment, dashboards, analytics, export
Models/        Entities (Ticket, IncidentModel, Admin, Caller, Watcher, comments) and view models
Data/          TicketSystemDBContext (EF Core)
Migrations/    Database schema
Views/Home/    Razor views for each page
wwwroot/       CSS, JS and uploaded attachments
screenshots*/  UI screenshots in the blue and nude themes
```

## Screenshots

| Login | Create ticket | Admin assignment |
|---|---|---|
| ![](<screenshots with blue theme/login.png>) | ![](<screenshots with blue theme/create ticket.png>) | ![](<screenshots with nude theme/Managers Assignment view.png>) |

## Known limitations

These are things I would change before any real deployment:

- Passwords are stored and compared in plain text. They should be hashed, for example with ASP.NET Core Identity's `PasswordHasher`.
- Sessions are used for login state rather than ASP.NET Core authentication middleware.
- Most of the logic sits in a single controller and would be better split into services.
