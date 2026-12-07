# MultiShop

![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet)
![C%23](https://img.shields.io/badge/C%23-Backend-239120)
![Architecture](https://img.shields.io/badge/Architecture-Microservices-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

## Overview

MultiShop is an e-commerce application built with ASP.NET Core and a microservice-based architecture. The project focuses on backend development, service-oriented design, and the practical implementation of software architecture patterns in an e-commerce domain.

The main objective is to gain hands-on experience with microservices, API development, authentication and authorization, and different data persistence strategies while building maintainable and modular backend services.

> **Project Status:** This is an ongoing, course-based learning project. The backend services and frontend integration are under active development. This README will evolve alongside the project.

## Architecture

The application is divided into independently structured services, each responsible for a specific business domain. Different architectural patterns and data access technologies are used across services to explore their practical applications.

```mermaid
flowchart TD
    I[IdentityServer4] -. JWT authentication .-> C[Catalog API]
    I -.-> D[Discount API]
    I -.-> O[Order API]
    I -.-> G[Cargo API]
    I -.-> B[Basket API]
    C --> M[(MongoDB)]
    D --> S1[(SQL Server)]
    O --> S2[(SQL Server)]
    G --> S3[(SQL Server)]
    B --> R[(Redis)]
    I --> S4[(SQL Server)]
```

The diagram represents the current backend components and their authentication and persistence relationships, rather than a production deployment topology.

## Microservices

| Service | Responsibility | Technologies |
| --- | --- | --- |
| Catalog | Product, category, product detail and image management | MongoDB, AutoMapper |
| Discount | Discount coupon management | SQL Server, Dapper |
| Order | Orders, order details and addresses | SQL Server, EF Core, CQRS, MediatR |
| Cargo | Cargo companies, customers, shipment details and operations | SQL Server, EF Core, N-Tier Architecture |
| Basket | User-specific shopping basket retrieval, storage and deletion | Redis, StackExchange.Redis |
| IdentityServer | User registration, authentication, token issuance and API access scopes | IdentityServer4, ASP.NET Core Identity, SQL Server |

## Backend Design

### Catalog Service
- Document-oriented persistence using MongoDB.
- DTO-based data transfer and object mapping with AutoMapper.
- Service interfaces and asynchronous CRUD operations.

### Discount Service
- Lightweight data access using Dapper.
- Parameterized SQL queries for coupon CRUD operations.
- Coupon data includes code, discount rate, active status and validity date.

### Order Service
- Onion Architecture with Domain, Application, Persistence and Web API layers.
- CQRS pattern to separate read and write operations.
- Command and query handlers, MediatR for order operations, and a generic repository abstraction.
- Entity Framework Core for relational data persistence.

### Cargo Service
- N-Tier Architecture with separate Entity, DTO, Data Access, Business and Web API layers.
- Repository and service abstractions to separate business logic from persistence.
- Entity Framework Core and SQL Server integration.

### Basket Service
- Redis-backed shopping basket storage using user IDs as keys.
- JSON serialization and deserialization of basket data.
- Asynchronous basket retrieval, saving and deletion.

### Identity and Security
- Centralized authentication using IdentityServer4 and ASP.NET Core Identity.
- JWT Bearer authentication across backend APIs.
- Service-specific API resources and permission scopes.

## Tech Stack

| Category | Technologies |
| --- | --- |
| Backend | C#, .NET 10, ASP.NET Core Web API |
| Databases | SQL Server, MongoDB, Redis |
| Data Access | Entity Framework Core, Dapper, MongoDB Driver, StackExchange.Redis |
| Architecture & Patterns | Microservices, Onion Architecture, N-Tier Architecture, CQRS, Repository Pattern, Mediator Pattern |
| Authentication | IdentityServer4, ASP.NET Core Identity, JWT |
| API Documentation | Swagger / OpenAPI |
| Object Mapping | AutoMapper |
| Frontend (in development) | ASP.NET Core MVC |

## Project Structure

```text
MultiShop/
├── Services/
│   ├── Catalog/
│   ├── Discount/
│   ├── Order/
│   │   ├── Core/
│   │   │   ├── MultiShop.Order.Domain/
│   │   │   └── MultiShop.Order.Application/
│   │   ├── Infrastructure/
│   │   │   └── MultiShop.Order.Persistence/
│   │   └── Presentation/
│   │       └── MultiShop.Order.WebApi/
│   ├── Cargo/
│   └── Basket/
├── IdentityServer/
│   └── MultiShop.IdentityServer/
└── Frontends/
    └── MultiShop.WebUI/
```


## Learning Objectives

- Develop modular backend services with ASP.NET Core.
- Understand microservice boundaries and responsibilities.
- Apply architectural and design patterns to different business domains.
- Explore relational, document-oriented and key-value data storage.
- Implement authentication and authorization across multiple APIs.

