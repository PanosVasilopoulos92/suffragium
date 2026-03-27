# Suffragium 🗳️

> A secure, digital referendum platform enabling citizens to participate in state-level voting without physical presence.

---

## 📖 Overview

**Suffragium** is a full-stack civic-tech application that modernizes the referendum process for governments and their citizens. Instead of traveling to a polling station, registered citizens can cast their votes securely through the platform — from anywhere, at any time within a voting window.

The platform is designed with **integrity**, **auditability**, and **security** as first-class concerns: every vote is traceable (for audit purposes) yet anonymous (for citizen privacy), and the system enforces strict rules to prevent double voting, unauthorized access, and data tampering.

---

## ✨ Features

- 🔐 **Secure Authentication** — JWT-based auth with refresh token rotation
- 🗳️ **Referendum Management** — Create, schedule, publish, and close referendums
- ✅ **One Vote Per Citizen** — Enforced at the database and application level
- 📊 **Real-time Results** — Live vote tallying once a referendum closes
- 🧾 **Full Audit Trail** — Every action is logged with timestamps and actor identity
- 🔒 **Role-Based Access Control** — Citizen, Official, and Admin roles with scoped permissions
- 🌐 **REST API** — Consumed by an Angular 20 frontend
- 🗂️ **Soft Delete Support** — Safe deactivation of referendums and user accounts
- ⚡ **Optimistic Locking** — Prevents race conditions during concurrent votes

---

## 🏗️ Architecture

Suffragium follows a **vertical slice architecture**, organized by feature rather than technical layer. Each feature owns its full stack: Entity → Repository → Service → Controller.

```
suffragium/
├── src/
│   └── main/
│       └── java/com/suffragium/
│           ├── common/                  # Shared: BaseEntity, exceptions, security config
│           │   ├── entity/
│           │   ├── exception/
│           │   └── security/
│           ├── auth/                    # Authentication & JWT
│           ├── user/                    # Citizen registration & profile
│           ├── referendum/              # Referendum lifecycle management
│           ├── vote/                    # Vote casting & validation
│           └── result/                 # Results aggregation & reporting
└── frontend/                           # Angular 20 client
```

---

## 🛠️ Tech Stack

### Backend
| Technology | Version  | Purpose |
|---|----------|---|
| Java | 25 (LTS) | Language |
| Spring Boot | 4.x      | Application framework |
| Spring Security | 7.x      | Authentication & authorization |
| Spring Data JPA | 4.x      | Data access layer |
| Hibernate | 7.x      | ORM / JPA implementation |
| PostgreSQL | 16.x     | Primary database |
| Lombok | Latest   | Boilerplate reduction |
| JUnit 5 + Mockito | Latest   | Testing |

---

## 🔐 Security Model

Security is not an afterthought in Suffragium — it is a core architectural concern.

- **JWT Authentication** with short-lived access tokens and rotating refresh tokens
- **Role-Based Access Control (RBAC)** with three roles:
  - `ROLE_CITIZEN` — Can view and vote on active referendums
  - `ROLE_OFFICIAL` — Can create and manage referendums
  - `ROLE_ADMIN` — Full system access
- **One vote enforcement** at both the database constraint level (`UNIQUE` on `citizen_id + referendum_id`) and the service layer
- **Optimistic locking** (`@Version`) on vote-sensitive aggregates to handle concurrent submissions
- **Audit fields** (`createdAt`, `updatedAt`, `createdBy`) on all entities via `BaseEntity`

---

## 🚀 Getting Started

### Prerequisites

- Java 25+
- Maven 3.9+
- PostgreSQL 16+

### 1. Clone the repository

```bash
git clone https://github.com/your-username/suffragium.git
cd suffragium
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---