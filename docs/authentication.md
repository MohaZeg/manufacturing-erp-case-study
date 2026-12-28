# Authentication and Authorization

## 1. Overview

The ERP uses **JSON Web Tokens (JWT)** and **session management** to authenticate users and control access to application features.

Authorization is organized around **role-based access control (RBAC)**. This allows the application to provide different permissions according to each user's operational responsibilities.

This document describes the security model at a high level. It does not disclose token contents, signing secrets, session identifiers, credential-handling code or production security configuration.

## 2. Authentication

Authentication establishes the identity of a user before they access protected application functionality.

The application uses JWT as part of its authentication mechanism and includes session management.

At a conceptual level, the authentication flow is:

1. A user accesses the ERP sign-in interface.
2. The frontend submits the authentication request to the backend.
3. The backend validates the submitted credentials.
4. The application establishes the authenticated session and uses JWT-based authentication for protected requests.
5. The user can access authorized application functionality.

The exact token lifecycle, storage strategy, expiration policy and session invalidation behavior are implementation details intentionally omitted from this public case study.

## 3. Role-Based Access Control

The ERP uses roles to organize access according to business responsibilities.

The application includes roles such as:

| Role | General responsibility |
|---|---|
| Admin | Overall application administration |
| HR (RHR) | Human resources operations |
| Commercial (RCS) | Customer and commercial operations |
| Manager | Management-level access to relevant operational information |
| Stock | Inventory-related operations |
| Machines | Machinery-related operations |

The table describes the general purpose of each role. It is not a complete permission matrix and does not imply that every role has access to every action within its domain.

## 4. Authorization Principles

The authorization model is intended to follow these principles:

- **Least privilege:** users should receive only the access required for their responsibilities.
- **Role-based permissions:** access is organized around operational roles.
- **Protected backend operations:** access to business operations must be controlled by the backend, not only by frontend navigation or interface visibility.
- **Separation of responsibilities:** administrative, HR, commercial, inventory and machinery activities are handled according to their assigned roles.

## 5. Session Management

Session management is part of the application's authentication layer.

It supports the management of authenticated user access and provides an administrative view of active sessions.

Session-related implementation details, identifiers and internal security settings are not published in this repository.

## 6. Security Scope of This Case Study

This public documentation intentionally excludes:

- Passwords, password hashes and authentication secrets.
- JWT signing keys, token values and token payload examples.
- Session IDs, cookies and other authentication credentials.
- Exact token expiration, refresh and revocation implementation details.
- Internal API endpoints or private authorization code.
- Production environment variables and infrastructure credentials.

---

**Privacy note:** This repository documents the architecture and concepts of the ERP. It does not provide source code or operational access to the private production application.
