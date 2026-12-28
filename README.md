# Manufacturing ERP System

A modular ERP platform designed to support the daily operations of a flexible intermediate bulk container (FIBC) manufacturing business.

**Built with:** React, Material UI, Node.js, Express, PostgreSQL, Knex, RabbitMQ, Docker Compose and Nginx.

This repository presents the project as a technical case study. The production application's source code and company data are kept private.


## Documentation

The following documents provide a high-level overview of the system's design and implementation approach:

- [Architecture](docs/architecture.md) — application structure, services, and communication flow.
- [Authentication and Authorization](docs/authentication.md) — session handling, JWT, and role-based access control.
- [Database Design](docs/database.md) — data domains, relationships, migrations, and transaction handling.
- [Deployment](docs/deployment.md) — containerized deployment, reverse proxy, HTTPS, and environment separation.
- [Core Features](docs/features.md) — a concise summary of the main business modules.

## Overview

The system centralizes several business workflows in one application, with role-based access and a multilingual interface.

The platform is organized around the following modules:

- **Human Resources:** employee records, attendance tracking, leave management and employee-related operations.
- **Payroll:** monthly payroll processing, salary components, overtime, deductions and payslip generation.
- **Inventory:** product and raw-material stock monitoring.
- **Production:** production order workflows and manufacturing-related operations.
- **Machinery:** machine-related operational management.
- **Customers:** customer records and commercial documents.
- **Internal messaging:** communication within the application.

## Screenshots

### Authentication
![Login page](https://raw.githubusercontent.com/MohaZeg/MohaZeg/main/assets/erp/screenshots/login.png)

### Human Resources Dashboard
![HR dashboard overview](https://raw.githubusercontent.com/MohaZeg/MohaZeg/main/assets/erp/screenshots/hr-dashboard-overview.png)

![HR dashboard performance](https://raw.githubusercontent.com/MohaZeg/MohaZeg/main/assets/erp/screenshots/hr-dashboard-performance.png)

### Session Management
![Session management](https://raw.githubusercontent.com/MohaZeg/MohaZeg/main/assets/erp/screenshots/session-management.png)

### Payroll Management
![Payroll management](https://raw.githubusercontent.com/MohaZeg/MohaZeg/main/assets/erp/screenshots/payroll-management.png)

### Inventory Management
![Product stock management](https://raw.githubusercontent.com/MohaZeg/MohaZeg/main/assets/erp/screenshots/product-stock-management.png)

### Product Technical Documentation
![Big Bag technical sheet](https://raw.githubusercontent.com/MohaZeg/MohaZeg/main/assets/erp/screenshots/big-bag-technical-sheet.png)

### Proforma Invoices
![Proforma invoices management](https://raw.githubusercontent.com/MohaZeg/MohaZeg/main/assets/erp/screenshots/proforma-invoices-management.png)

![Generated proforma invoice PDF with QR verification](https://raw.githubusercontent.com/MohaZeg/MohaZeg/main/assets/erp/screenshots/proforma-invoice-pdf-qr.png)

## Technical Architecture

The application uses a modular backend, with separate services for major business domains. The React frontend communicates with backend services through HTTP APIs.

| Layer | Technologies |
|---|---|
| Frontend | React, Material UI, i18next |
| Backend | Node.js, Express |
| Database | PostgreSQL, Knex |
| Messaging | RabbitMQ |
| Authentication and authorization | JWT, session management, role-based access control |
| Deployment | Docker Compose, Nginx |

The interface supports French, English and Arabic.

## Engineering Highlights

- Modular backend organization around business domains.
- Role-based access control for different application responsibilities.
- Attendance and payroll rules reflecting different work schedules and overtime conditions.
- Inventory and production workflows for a manufacturing environment.
- PDF generation for commercial documents, with QR-based verification.
- Containerized deployment and reverse-proxy routing through Nginx.

## Project Structure

This public repository is a documentation and portfolio presentation of the project. It does not contain the private application source code, production configuration, credentials or company data.

## Author

**Mohammed El Amin Zeghlache**  
Junior Full-Stack Developer

- GitHub: [MohaZeg](https://github.com/MohaZeg)
- Profile and additional projects: [github.com/MohaZeg](https://github.com/MohaZeg)
