<div align="center">

# 🚗 BMW Financial Platform APIs

### High-Performance API Ecosystems for Global Automotive Finance

[![Status](https://img.shields.io/badge/Status-In_Production-10B981?style=flat-square&logo=checkmarx&logoColor=white)]()
[![Company](https://img.shields.io/badge/BMW_Group_Malaysia-1C69D4?style=flat-square)]()
[![Role](https://img.shields.io/badge/Role-Senior_Software_Developer-6366F1?style=flat-square)]()
[![Duration](https://img.shields.io/badge/Duration-Aug_2025_–_Aug_2026-F59E0B?style=flat-square)]()

[← Back to Profile](../README.md) · [← All Projects](../README.md#-featured-projects)

</div>

---

## 📋 TL;DR

> Engineered robust, high-performance backend API ecosystems for BMW's global automotive financial platforms (MyAccount, BMWOne and MINI App) within a lean distributed Agile team of under 10 engineers in Cyberjaya.

| | |
|---|---|
| **Company** | BMW Group Malaysia |
| **Location** | Cyberjaya, Selangor · Hybrid |
| **Role** | Senior Software Developer |
| **Period** | Aug 2025 – Aug 2026 |
| **Domain** | Automotive Financial Services |
| **Stack Core** | .NET 8 · Clean Architecture · CQRS · DDD · Azure DevOps |

---

## 🎯 What I Built

As a Senior Software Developer, I worked across backend architecture, performance, real-time dashboards and the dealer-facing frontend:

- **Built and owned 3+ .NET 8 microservices** with RESTful APIs, using Clean Architecture, DDD and CQRS (MediatR) to model transaction logic for hire purchase, lease and balloon financing.
- **Cut query and page response times by 20–30%** through EF Core optimization, index tuning on SQL Server and PostgreSQL, and frontend lazy loading with OnPush change detection.
- **Delivered real-time SignalR + ECharts dashboards** for approval pipelines, delinquency tracking and portfolio health, kept responsive at high data volumes with virtual scrolling and progressive loading.
- **Built the Angular 17 + NgRx dealer financing portal:** a multi-step loan wizard with product-specific validation and cross-session drafts, plus a shared component library used across customer, dealer and underwriting apps, all secured with Zitadel OAuth2/OIDC, JWT and fine-grained RBAC.
- **Shipped to production every 2-week sprint with zero downtime** via Azure DevOps CI/CD, backed by Jest and Cypress test suites, strict PR reviews and Serilog observability.

---

## 🏗️ Architecture

```mermaid
graph TD
    Apps["MyAccount · BMWOne · MINI App"] -->|OAuth2 / OIDC| Auth["Zitadel (JWT · RBAC)"]
    Portal["Dealer Financing Portal (Angular 17 + NgRx)"] -->|OAuth2 / OIDC| Auth
    Auth --> API[".NET 8 Web APIs"]

    subgraph Microservices Architecture
        subgraph Clean Architecture
            API --> Application["Application Layer (MediatR / CQRS)"]
            Application --> Domain["Domain Layer (DDD: Hire Purchase · Lease · Balloon)"]
            Application --> Infrastructure["Infrastructure Layer (EF Core)"]
        end
    end

    Infrastructure --> DB[("SQL Server / PostgreSQL")]
    API -->|SignalR| Dashboards["Real-time ECharts Dashboards"]
    Dashboards --> Portal

    style Apps fill:#1e1e1e,stroke:#333,stroke-width:2px,color:#fff
    style Portal fill:#1e1e1e,stroke:#333,stroke-width:2px,color:#fff
    style Auth fill:#3b82f6,stroke:#2563eb,stroke-width:2px,color:#fff
    style API fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
    style Application fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff
    style Domain fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    style Infrastructure fill:#6366f1,stroke:#4f46e5,stroke-width:2px,color:#fff
    style DB fill:#ef4444,stroke:#dc2626,stroke-width:2px,color:#fff
    style Dashboards fill:#ec4899,stroke:#db2777,stroke-width:2px,color:#fff
```

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| **Backend Framework** | .NET 8, ASP.NET Core Web API, C# |
| **Architecture** | Microservices, Clean Architecture, DDD, CQRS (MediatR) |
| **Frontend** | Angular 17, NgRx, TypeScript, ECharts |
| **Real-time** | SignalR |
| **Security & Auth** | Zitadel, OAuth2, OpenID Connect (OIDC), JWT, RBAC |
| **Database & ORM** | SQL Server, PostgreSQL, Entity Framework Core (EF Core) |
| **DevOps & CI/CD** | Azure DevOps |
| **Testing & Observability** | Jest, Cypress, Serilog |

---

## 📊 Impact

| Metric | Detail |
|---|---|
| **Scale** | Backend APIs for MyAccount, BMWOne and MINI App, built by a team of under 10 engineers |
| **Performance** | 20–30% faster query and page response times |
| **Resilience** | Zero-downtime production releases every 2-week sprint via Azure DevOps |
| **Reuse** | Shared component library used across customer, dealer and underwriting apps |

---

## 🏷️ Skills Demonstrated

`C#` `.NET 8` `ASP.NET Core` `EF Core` `CQRS` `DDD` `Microservices` `SQL Server` `PostgreSQL` `SignalR` `Angular 17` `NgRx` `TypeScript` `OAuth2/OIDC` `Azure DevOps` `Jest` `Cypress`

---

<div align="center">

[← Back to Profile](../README.md) · [📁 All Projects](../README.md#-featured-projects) · [💼 LinkedIn](https://linkedin.com/in/sarkeranik) · [📧 Contact](mailto:ach6266@gmail.com)

</div>
