# RentIt
**Full-Stack Web App** · Angular 19 + ASP.NET Core 8 · JWT Auth · EF Core · SQL Server
---

## Overview

RentIt is a full-stack product rental platform built as a monorepo with an Angular 19 SPA frontend and an ASP.NET Core 8 REST API backend. Users can browse and filter listings, publish rental offers with image upload, manage their own products, submit reviews, save favorites, and track rental activity — all behind JWT-authenticated routes.

Developed in a structured team environment mirroring real-world Agile workflows — planning, implementation, integration, QA, and delivery phases with clear role ownership.

---

## Features

### Product Catalog
Browse listings with search, category filter, price range, location, rating, and sort options

### Listing Management
Add products with image upload (`multipart/form-data`), edit and delete own listings

### Rental Flow
Date-range selection, total price calculation, rental status tracking (`States` enum)

### Reviews & Ratings
1–5 star reviews with comments per product, linked to authenticated user

### Favorites System
Save and manage favourite listings per user account

### JWT Authentication
Secure register / login, token stored and auto-attached via HTTP interceptor

### Route Guards
`AuthGuard` protects all private routes; unauthenticated users redirected to `/login`

### Account Management
View and edit profile, change password

---

## Architecture

### Frontend — Angular 19
- Standalone lazy-loaded components
- Angular Router with AuthGuard
- HTTP Interceptor (JWT injection)
- Reactive Forms + validation
- Angular Material + Tailwind CSS 4
- Service layer (6 services)
- Typed models (6 model classes)
- Karma + Jasmine unit tests

### Backend — ASP.NET Core 8
- RESTful API (6 controllers)
- JWT Bearer authentication
- EF Core 8 + SQL Server
- BCrypt password hashing
- Service layer (DI with interfaces)
- DTO pattern (15+ DTOs)
- Swagger UI + Bearer auth docs
- Static file serving for uploads

---

##  API Routes

| Method          | Endpoint               | Description                | Auth |
|----------------|------------------------|----------------------------|------|
| POST           | `/api/auth/register`   | Register new user          | No   |
| POST           | `/api/auth/login`      | Login, returns JWT         | No   |
| GET            | `/api/products`        | List with filters          | No   |
| POST           | `/api/products`        | Create listing + image     | Yes  |
| GET/PUT/DELETE | `/api/products/{id}`   | Product CRUD               | Yes  |
| GET/POST       | `/api/rentals`         | Rental management          | Yes  |
| GET/POST       | `/api/review`          | Product reviews            | Yes  |
| GET/POST/DELETE| `/api/favorite`        | Favorites                  | Yes  |
| GET/PUT        | `/api/user`            | Account management         | Yes  |

---

## Tech Stack

### Frontend
- Angular 19.2 · TypeScript 5.7
- Angular Material 19 + CDK
- Tailwind CSS 4.1
- RxJS 7.8
- Karma / Jasmine

### Backend
- ASP.NET Core 8 (.NET 8)
- Entity Framework Core 8
- SQL Server (MS Data SqlClient)
- BCrypt.Net-Next 4.0
- Swashbuckle / Swagger 6.6
- System.IdentityModel.Tokens.Jwt 8

---

## Team Structure

| Role               | Responsibilities                              |
|--------------------|-----------------------------------------------|
| **Team Leader**    | Planning & coordination                       |
| **Backend Developer** | API, EF Core, JWT, DB                       |
| **Frontend Developer** | Angular SPA, routing, API integration (my role) |
| **QA Tester**      | Testing & validation                          |

---

## My Contributions (Frontend Developer)

- **Lazy-loaded Components** – All 13 route components built as standalone, dynamically imported for performance
- **HTTP Interceptor** – Auto-attaches JWT Bearer token to every authenticated API request
- **AuthGuard** – Route-level protection; redirects unauthenticated users to login
- **Advanced Filtering** – Search, category, price range, location, min rating, and sort-by integrated with API query params
- **Image Upload** – `multipart/form-data` product creation integrated with backend static file storage
- **Typed Data Models** – 6 TypeScript model classes (`Product`, `Rental`, `Review`, `Favorite`, `User`, `LoginResponse`)
- **Service Architecture** – 6 Angular services (`auth`, `product`, `rental`, `review`, `favorites`, `user`) for clean separation
- **Cross-team Integration** – Collaborated on API contract alignment, integration testing, and delivery

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+)
- [.NET 8 SDK](https://dotnet.microsoft.com/)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/) (Express / Developer / LocalDB)

### Installation

1. Install frontend dependencies  
   `cd rentapp.client && npm install`
2. Configure connection string in `appsettings.json`  
   `"RentItConnectionString": "Server=...;Database=RentIt;..."`
3. Apply database migrations  
   `dotnet ef database update`
4. Run the full stack (Visual Studio or CLI)  
   `dotnet run --project RentApp.Server`
5. Open in browser  
   `https://localhost:61670` · Swagger: `https://localhost:PORT/swagger`
