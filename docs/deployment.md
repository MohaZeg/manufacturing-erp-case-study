# Deployment Architecture

## 1. Overview

The ERP is deployed as a containerized application using **Docker Compose** on a virtual private server (VPS).

**Nginx** acts as the reverse proxy at the application edge, receiving web traffic and routing requests to the frontend and backend entry points. The deployment also includes the backend services, PostgreSQL and RabbitMQ.

This document describes the deployment approach at a high level. It intentionally omits server addresses, private network details, credentials, secrets and production configuration files.

## 2. Deployment Components

The deployment is composed of the following logical components:

| Component | Purpose |
|---|---|
| Nginx | Reverse proxy and incoming traffic routing |
| React frontend | User interface |
| Core API gateway | Entry point for backend API requests |
| Backend services | Business-domain application services |
| PostgreSQL | Persistent relational data storage |
| RabbitMQ | Message-broker infrastructure |
| Docker Compose | Container orchestration |

The services run as containers, providing a consistent way to configure and operate the application components.

## 3. Request Routing

Nginx receives incoming web traffic and routes it to the appropriate application component.

At a high level:

1. A user opens the ERP through its public web address.
2. Nginx receives the incoming request.
3. Frontend requests are served by the frontend application.
4. API requests are forwarded to the backend entry point and routed to the relevant service.
5. Backend services communicate with the database and other infrastructure components as required.

The exact routing configuration, internal service addresses and port mappings are not published.

## 4. Docker Compose

Docker Compose is used to define and run the application's multi-container environment.

It provides a common deployment definition for application services and infrastructure dependencies.

The containerized environment includes:

- The frontend application.
- The core API gateway.
- Domain-oriented backend services.
- PostgreSQL.
- RabbitMQ.
- Nginx.

Container configuration, environment variables, volume definitions and private Compose files are intentionally excluded from this public repository.

## 5. Reverse Proxy and HTTPS

Nginx serves as the reverse proxy between external clients and the application components.

The production application is accessible over **HTTPS**, helping protect traffic between users' browsers and the public application endpoint.

The public case study does not include TLS private keys, certificate files, sensitive Nginx directives or other security-sensitive configuration.

## 6. Development and Production Environments

Development and production environments require different configuration.

The project keeps environment-specific settings separate so that development workflows do not accidentally reuse production database credentials or other sensitive values.

In particular:

- Development configuration is intended for local implementation and testing.
- Production configuration is intended for the deployed application.
- Secrets and connection details are supplied through environment-specific configuration.
- Production configuration files and values are not committed to this public case study.

## 7. Operational Considerations

A containerized deployment makes it easier to manage the different application components as a coordinated system.

Important operational considerations include:

- Keeping production secrets outside version control.
- Restricting access to server and database administration.
- Monitoring service availability and application logs.
- Maintaining database backups and a recovery process.
- Applying updates in a controlled manner.
- Verifying that the application remains accessible after deployment changes.

These are operational considerations for the deployment; this document does not claim that a specific monitoring or backup platform is configured.

## 8. Technology Summary

| Responsibility | Technology |
|---|---|
| Containerization and orchestration | Docker Compose |
| Reverse proxy | Nginx |
| Application runtime | Node.js and React |
| Relational database | PostgreSQL |
| Message broker | RabbitMQ |
| Hosting | Virtual private server (VPS) |
| Transport security | HTTPS |

---

**Privacy note:** This public case study does not include server IP addresses, SSH keys, credentials, TLS private keys, production environment variables, private deployment files or internal network configuration.
