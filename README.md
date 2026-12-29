# 🔐 ERP Auth Service

> ERP Authentication Service — secure user authentication, authorization, session & token management for the ERP platform.

## 📖 Description

`ERP Auth Service` is the authentication and authorization microservice for the ERP platform. It handles:

- User registration, login & logout
- Mobile / email OTP verification (SMS via Azure Communication Services or Twilio; email via Nodemailer)
- MPIN (6-digit PIN) setup, verification, reset & history
- JWT access & refresh tokens (RS256 asymmetric keys)
- Device-aware user sessions with status tracking
- Role-based access control (RBAC) via roles, permissions and applications
- Password reset tokens and audit logging
- Swagger API documentation at `/api-docs`

The service is written in plain JavaScript (CommonJS), uses **Prisma** against **MySQL**, **Redis** for caching/session helpers, and is containerized with a multi-stage **Dockerfile**.

---

## ✨ Features

| Feature             | Details                                                                        |
| ------------------- | ------------------------------------------------------------------------------ |
| 🔐 Authentication   | Login with mobile/email + password, OTP, MPIN                                  |
| 🎟️ Token management | JWT access (15m) & refresh (30d) tokens, RS256 keys                            |
| 📱 Sessions         | Device-tracked sessions (Android/iOS/Web) with status (ACTIVE/EXPIRED/REVOKED) |
| 📨 OTP              | Registration, new-device login, forgot MPIN, email verify, forgot password     |
| 🔢 MPIN             | Hash storage, attempt locking, expiry, history                                 |
| 🛡️ RBAC             | Roles → Permissions → Applications mapping                                     |
| 📜 Audit            | Audit logs with module/action/result and before/after values                   |
| 🔄 Password reset   | Reset-token flow with expiry                                                   |
| 📑 API docs         | Swagger UI at `GET /api-docs`                                                  |
| 🛡️ Security         | Helmet, CORS, cookie-parser, bcrypt, request-id logging                        |
| 📊 Observability    | Winston structured logging, health check at `GET /api/v1/health`               |
| 🐳 Deployment       | Multi-stage Docker build (`node:20-alpine`)                                    |

---

## 🛠 Tech Stack

| Layer         | Technology                                      | Version    |
| ------------- | ----------------------------------------------- | ---------- |
| Runtime       | Node.js                                         | 20         |
| Framework     | Express.js                                      | 4.x        |
| Language      | JavaScript (CommonJS)                           | ES2020     |
| Database      | MySQL                                           | 5.7 / 8.x  |
| ODM/ORM       | Prisma                                          | 5.22.x     |
| Cache / Store | Redis                                           | 4.x / 7.x  |
| Auth          | jsonwebtoken + bcrypt                           | 9.x / 6.x  |
| Validation    | express-validator + ajv                         | 7.x / 8.x  |
| Security      | helmet, cors, cookie-parser                     | latest     |
| Logging       | Winston                                         | 3.x        |
| API Docs      | swagger-ui-express + swagger-jsdoc              | 5.x / 6.x  |
| SMS           | Azure Communication Services, Twilio (fallback) | —          |
| Email         | Nodemailer (SMTP)                               | 9.x        |
| Payments      | Razorpay                                        | —          |
| Push / Mobile | Firebase                                        | —          |
| Secrets       | Azure Key Vault                                 | —          |
| Testing       | Jest + supertest                                | 29.x / 7.x |
| Formatting    | Prettier                                        | 3.x        |
| Container     | Docker (multi-stage)                            | —          |

---

## 📁 Folder Structure

```text
ERP-AuthService/
├── .env                    # Local environment variables (gitignored - never commit)
├── .env.test               # Test environment variables
├── .gitignore
├── .prettierrc             # Prettier code style config
├── .prettierignore
├── Dockerfile              # Multi-stage Node 20 alpine image
├── package.json            # Dependencies & npm scripts
├── package-lock.json
├── README.md
├── prisma/
│   ├── migrations/         # Prisma SQL migration files
│   └── schema.prisma       # Prisma data model (MySQL)
└── src/
    ├── app.js              # Express app setup (middleware, routes, swagger)
    ├── server.js           # Entry point: connects DB + Redis, starts server
    ├── assets/
    │   └── bgImg.png
    ├── common/
    │   ├── constants/      # App-wide constants
    │   ├── middleware/     # Express middleware (error handler, etc.)
    │   └── utils/          # Logger (requestId, capture), client detection, etc.
    ├── config/
    │   ├── cors.js         # CORS origin config
    │   ├── redisServer.js  # Redis client connection
    │   └── swagger.js      # Swagger/OpenAPI spec
    ├── modules/
    │   ├── auth/
    │   │   ├── login/                  # Login-related logic
    │   │   ├── auth.controller.js
    │   │   ├── auth.routes.js          # /api/v1/auth routes
    │   │   ├── auth.swagger.js         # Swagger docs for auth
    │   │   └── auth.test.js
    │   └── student/
    │       ├── student.controller.js
    │       └── students.routes.js
    ├── routes/
    │   └── index.js            # Route aggregator (/api/v1/auth)
    ├── services/
    │   ├── keys/               # JWT public/private key files
    │   ├── index.js
    │   ├── autopassword.service.js
    │   ├── device.info.service.js
    │   ├── generate.keys.service.js
    │   ├── jwt.service.js      # JWT sign/verify helpers
    │   ├── mpin.service.js     # MPIN business logic
    │   ├── otp.service.js      # OTP generate/verify/send
    │   ├── query.service.js    # DB query helpers
    │   ├── reset-token.service.js
    │   └── response.service.js # Standard API response wrapper
    ├── tests/
    │   └── jest.setup.js     # Jest setup file
    └── validators/
        ├── schema/             # AJV validation schemas
        ├── Validationmessages.js
        └── validator.js        # express-validator rules
```

🔐 Data Model (Prisma)
Key models in prisma/schema.prisma (MySQL provider):

User — accounts with mobile/email, password hash, MPIN fields, roles, tenants

Role / Permissions / Application / RolePermissionsApplication — RBAC

Tenant — multi-tenancy support

Otp — OTP codes with purpose, attempts, expiry

UserSession — device-tracked sessions (deviceId, deviceType, FCM token, IP)

AuthToken — refresh/access token hashes linked to sessions

MpinHistory — MPIN rotation history

AuditLog — immutable audit trail (module, action, result, before/after values)
