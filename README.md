# 🔧 AutoStock

**Cloud management system for auto parts stores and repair shops** (Paraguay).
Sales, inventory, purchasing, cash management, workshop and electronic invoicing in a single platform shared by multiple businesses.

> 🔒 **Private source code.** This repository is a project showcase only. Live demo available on request.

<p align="center">
  <a href="https://www.youtube.com/watch?v=18wnHCNdZnE"><img src="https://img.youtube.com/vi/18wnHCNdZnE/maxresdefault.jpg" alt="AutoStock: from the counter to the workshop"></a>
  <br><sub>▶️ <b>Demo:</b> from the counter to the workshop (click to watch on YouTube · Spanish audio) · <a href="https://www.youtube.com/watch?v=RoL8zGnJEgg">vertical version for mobile</a></sub>
</p>

---

## The problem

An auto parts store handles thousands of items from many brands, with several price lists, across one or more branches. It needs to sell fast at the counter, know what is on every shelf, control the cash register, buy from suppliers and issue electronic invoices that are valid with Paraguay's tax authority (SET). Usually that is spread across several programs that don't talk to each other.

## Features

- 🛒 **Point of sale** built for the counter, with multiple payment methods, credit sales and returns.
- 📦 **Inventory**: stock per branch and per shelf location, batches, movements and stock counts.
- 🏷️ **Catalog and pricing**: brands, pricing policies, volume pricing and label printing.
- 🚚 **Purchasing and suppliers**: orders, payments and supplier returns.
- 💵 **Cash and finance**: register opening and closing, expenses, bank accounts and card terminals.
- 🔩 **Workshop**: work orders for mechanical service.
- 🧾 **SIFEN electronic invoicing** (Paraguay), with receipt printing on thermal printers through a local agent.
- 📊 **Configurable dashboard and reports**, push notifications and an audit trail of every action.
- 🏢 **Multi-tenant**: each business signs in through its own domain with fully isolated data; modules are enabled according to its plan.
- 🛠️ **Separate platform panel** to onboard businesses and manage domains, modules, roles and permissions.
- 📱 Installable as an app (PWA) on phones and desktops.

## Architecture

```mermaid
flowchart LR
    N[Businesses<br/>own domain] --> P[Caddy<br/>automatic HTTPS]
    A[Platform<br/>admin] --> P
    P --> FE[Business app<br/>Next.js]
    P --> ADM[Platform panel<br/>Next.js]
    FE --> API[REST API<br/>Spring Boot]
    ADM --> API
    API --> DB[(PostgreSQL<br/>data isolated per business)]
    API --> R[(Redis)]
    API --> S[SIFEN<br/>electronic invoicing]
    API -.-> PA[Print agent<br/>in the store]
```

- The browser never talks to the API directly or stores sensitive credentials: everything goes through the Next.js server.
- HTTPS certificates are issued automatically for every new domain.
- Continuous deployment with Docker Compose and GitHub Actions.

## Tech stack

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)

- **Backend:** Java 21, Spring Boot 3, Spring Security with JWT, JPA, Flyway, Redis, PDF generation.
- **Frontend:** Next.js 15, React 19, TypeScript, Tailwind CSS v4, Zod, react-hook-form, Zustand, Recharts.
- **Quality:** 350+ automated test files (JUnit on the backend, Vitest on the frontend) and CI on every change.

---

Built by [Pedro Kazlauskas](https://github.com/PK4210).
