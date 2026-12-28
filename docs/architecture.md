# System Architecture

## 1. Overview

The ERP is a web-based application designed for the operational needs of an FIBC (Flexible Intermediate Bulk Container) manufacturing business.

Its architecture separates the user interface, API entry point and business domains into distinct backend services. The application is deployed with Docker Compose, while Nginx handles incoming HTTP/HTTPS traffic and routes requests to the appropriate application endpoint.

The architecture described here is a high-level overview. It intentionally excludes private source code, internal credentials, production secrets and company data.

## 2. High-Level Architecture

```mermaid
flowchart TB
    User[User's browser] -->|HTTPS| Nginx[Nginx reverse proxy]
    Nginx -->|Frontend application| Frontend[React frontend]
    Nginx -->|API requests| Gateway[Core API gateway]

    Frontend -->|HTTP requests| Gateway

    Gateway --> HR[HR service]
    Gateway --> Machines[Machines service]
    Gateway --> Stock[Stock service]
    Gateway --> Clients[Client service]
    Gateway --> Messages[Messages service]
    Gateway --> Production[Production service]

    HR --> DB[(PostgreSQL)]
    Machines --> DB
    Stock --> DB
    Clients --> DB
    Messages --> DB
    Production --> DB

    HR -.-> MQ[RabbitMQ]
    Machines -.-> MQ
    Stock -.-> MQ
    Clients -.-> MQ
    Messages -.-> MQ
    Production -.-> MQ
```

The diagram illustrates the logical components and request flow. It does not specify database-per-service ownership or individual message-routing rules.

## 3. Frontend

The frontend is built with **React** and **Material UI**.

Its responsibilities include:

- Rendering the ERP interface and business dashboards.
- Providing screens for HR, payroll, inventory, production, machinery and customer workflows.
- Calling backend APIs over HTTP.
- Managing user-facing navigation and application state.
- Supporting multiple languages through **i18next**.

The interface supports French, English and Arabic.

## 4. Backend and API Gateway

The backend is built with **Node.js** and **Express**. It is divided into services aligned with the application's main business domains.

A core API gateway provides a central entry point for frontend API requests and routes them to the relevant backend services.

| Component | Responsibility |
|---|---|
| Core gateway | API entry point and routing |
| HR service | Employee, attendance, leave and payroll-related workflows |
| Machines service | Machinery-related operations |
| Stock service | Product and material inventory |
| Client service | Customer and commercial-document workflows |
| Messages service | Internal application messaging |
| Production service | Manufacturing and production-order workflows |

The services are deployed as separate application containers. This separation keeps business responsibilities organized and makes individual domains easier to maintain.

## 5. Database Layer

The application uses **PostgreSQL** for relational data storage and **Knex.js** as its SQL query builder and database access layer.

The database layer supports structured business data such as employee records, attendance, payroll information, inventory, customer records and production data.

Database migrations and queries are managed through the backend application. Connection details, schema internals and production database information are intentionally not included in this public case study.

## 6. Message Broker

**RabbitMQ** is included in the backend infrastructure as a message-broker component.

A message broker can support asynchronous communication between application components and help decouple work that does not need to be completed within the original HTTP request.

This document describes RabbitMQ's place in the system architecture without publishing private queue names, routing keys, message payloads or implementation details.

## 7. Reverse Proxy and Deployment

**Nginx** sits at the application edge and acts as a reverse proxy.

Its responsibilities include:

- Receiving incoming HTTP and HTTPS traffic.
- Serving or routing requests to the frontend.
- Forwarding API requests to the core gateway and relevant service routes.
- Handling access to application resources such as uploaded files.

The application services, database and message broker are containerized and orchestrated with **Docker Compose**. This provides a consistent deployment structure across the application components.

## 8. Authentication and Access Control

The application uses **JSON Web Tokens (JWT)** and session management for authentication. Role-based access control (RBAC) is used to organize permissions according to application responsibilities.

Authentication and authorization details are covered separately in [Authentication and Authorization](authentication.md).

## 9. Technology Summary

| Layer | Technology |
|---|---|
| Frontend | React, Material UI, i18next |
| Backend | Node.js, Express |
| API architecture | Core gateway and domain-oriented services |
| Database | PostgreSQL |
| Database access | Knex.js |
| Message broker | RabbitMQ |
| Authentication | JWT, sessions, RBAC |
| Reverse proxy | Nginx |
| Containerization | Docker Compose |

---

**Privacy note:** This repository is a public technical case study. It does not include the private application source code, production configuration, credentials, internal network details or business data.
