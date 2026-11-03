<div align="center">

# 🌬️ Pitwiz — Outage Management & Wind-Farm Master Data

### Modernizing an internal Ørsted platform, one workflow at a time

[![Status](https://img.shields.io/badge/Status-In_Production-10B981?style=flat-square&logo=checkmarx&logoColor=white)]()
[![Company](https://img.shields.io/badge/Ørsted-1C69D4?style=flat-square)]()
[![Role](https://img.shields.io/badge/Role-Sr._SE-6366F1?style=flat-square)]()
[![Since](https://img.shields.io/badge/Since-Sep_2026-F59E0B?style=flat-square)]()

[← Back to Profile](../README.md) · [← All Projects](../README.md#-featured-projects)

</div>

---

## 📋 TL;DR

> Pitwiz is an internal Ørsted application for outage management, event classification and master-data administration across its wind farms.

| | |
|---|---|
| **Company** | Ørsted |
| **Location** | Kuala Lumpur, Malaysia · Hybrid |
| **Role** | Senior Software Engineer |
| **Period** | Sep 2026 – Present |
| **Domain** | Wind energy · outage management · master data |

---

## 🎯 What I'm Building

My focus is modernizing the frontend and making it easier to use and maintain: migrating Angular workflows to React and TypeScript, building data-management features, raising usability and accessibility, and documenting how the wider application estate fits together.

- **Migrating Angular workflows to React and TypeScript.** This covers classification, outages and three master-data views: Sites, Wind Turbine Generators and Site Capacity.
- **Building data-management features:** inline editing, bulk actions, stale-draft recovery, interactive timelines and CSV exports.
- **Improving usability and accessibility** with reusable loading skeletons, consistent sidebar interactions, keyboard navigation and reduced-motion support.
- **Testing migrated features** with 260 automated tests and six functional browser checks, plus type checking, linting and production-build checks.
- **Creating architecture documentation and visualization tools:** 44 diagrams across 33 repositories that show how the applications are structured and connected.
- **Using AI-assisted engineering workflows** for analysis, implementation, testing and review against defined acceptance criteria.

---

## 🏗️ Migration Scope

```mermaid
graph LR
    Legacy["Angular frontend (legacy)"] -->|Workflow-by-workflow migration| React["React + TypeScript frontend"]

    subgraph Migrated Workflows
        React --> Classification["Event Classification"]
        React --> Outages["Outages"]
        React --> MasterData["Master Data"]
        MasterData --> Sites["Sites"]
        MasterData --> WTG["Wind Turbine Generators"]
        MasterData --> Capacity["Site Capacity"]
    end

    subgraph Quality Gates
        Tests["260 automated tests"]
        Browser["6 functional browser checks"]
        Checks["Type check · Lint · Production build"]
    end

    React -.-> Tests
    React -.-> Browser
    React -.-> Checks

    style Legacy fill:#1e1e1e,stroke:#333,stroke-width:2px,color:#fff
    style React fill:#3b82f6,stroke:#2563eb,stroke-width:2px,color:#fff
    style Classification fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff
    style Outages fill:#10b981,stroke:#059669,stroke-width:2px,color:#fff
    style MasterData fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    style Sites fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    style WTG fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    style Capacity fill:#f59e0b,stroke:#d97706,stroke-width:2px,color:#fff
    style Tests fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
    style Browser fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
    style Checks fill:#8b5cf6,stroke:#7c3aed,stroke-width:2px,color:#fff
```

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| **Frontend** | React.js, TypeScript, JavaScript, HTML/CSS, Vite |
| **Legacy Frontend** | Angular |
| **Testing & Quality** | Automated Testing, Playwright, type checking, linting, production-build checks |
| **UX** | Web Accessibility (keyboard navigation, reduced-motion support) |
| **Architecture** | Software Architecture, architecture diagrams & visualization tooling |
| **Tooling** | Git, GitHub Copilot, AI-assisted engineering workflows |

---

## 📊 Impact

| Metric | Detail |
|---|---|
| **Migration** | Classification, outages and 3 master-data views moved from Angular to React + TypeScript |
| **Test coverage** | 260 automated tests + 6 functional browser checks behind the migrated features |
| **Architecture visibility** | 44 diagrams mapping 33 repositories |
| **Accessibility** | Keyboard navigation and reduced-motion support across migrated views |

---

## 🏷️ Skills Demonstrated

`React.js` `TypeScript` `Angular` `JavaScript` `HTML/CSS` `Vite` `Playwright` `Git` `GitHub Copilot` `Software Architecture` `Web Accessibility` `Automated Testing`

---

<div align="center">

[← Back to Profile](../README.md) · [📁 All Projects](../README.md#-featured-projects) · [💼 LinkedIn](https://linkedin.com/in/sarkeranik) · [📧 Contact](mailto:ach6266@gmail.com)

</div>
