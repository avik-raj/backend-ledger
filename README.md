# 💰 Backend Ledger

A robust, production-ready **financial ledger backend** built with Node.js, Express, and MongoDB. This API provides a secure multi-account ledger system with full user authentication, JWT-based authorization, token blacklisting, and role-based access control for system-level operations.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the Server](#running-the-server)
- [API Endpoints](#api-endpoints)
  - [Auth Routes](#auth-routes)
  - [Account Routes](#account-routes)
- [Authentication](#authentication)
- [Contributing](#contributing)

---

## Overview

**Backend Ledger** is a RESTful API backend designed to manage financial accounts and transactions. Users can register, log in, create multiple accounts, and check account balances. The system supports a privileged **system user** role for administrative operations, and uses token blacklisting to safely handle logouts.

---

## ✨ Features

- 🔐 **JWT Authentication** — Secure token-based auth with cookie and Authorization header support
- 🚫 **Token Blacklisting** — Invalidates tokens on logout to prevent reuse
- 👤 **Role-Based Access Control** — Regular users and privileged system users
- 🏦 **Multi-Account Support** — Each user can create and manage multiple accounts
- 💼 **Account Balance Tracking** — Real-time balance calculation per account
- 📧 **Email Integration** — Nodemailer support for email notifications
- 🔒 **Password Hashing** — Passwords secured with bcryptjs
- 🌱 **Environment Config** — dotenv-based configuration for all secrets

---

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| **Node.js** | Runtime environment |
| **Express 5** | Web framework |
| **MongoDB + Mongoose** | Database and ODM |
| **JSON Web Token (JWT)** | Authentication |
| **bcryptjs** | Password hashing |
| **Nodemailer** | Email notifications |
| **cookie-parser** | Cookie handling |
| **dotenv** | Environment variable management |
| **nodemon** | Development auto-reload |

---

## 📁 Project Structure

```
backend-ledger/
│
├── server.js                     # Entry point — starts the Express server
│
├── src/
│   ├── controllers/
│   │   ├── account.controller.js # Account creation, listing, balance logic
│   │   ├── auth.controller.js              
│   │   └── transaction.controller.js # Transaction creation
│   ├── middleware/
│   │   └── auth.middleware.js    # JWT verification & system user guard
│   │
│   ├── models/
│   │   ├── user.model.js         # User schema
│   │   ├── account.model.js      # Account schema with balance method
│   │   ├── blackList.model.js    # Token blacklist schema
│   │   ├── ledger.model.js
│   │   ├── transaction.model.js
|   |
│   ├── routes/
│   |   ├── account.routes.js
|   |    ├── auth.routes.js
|   |   ├── transaction.routes.js                 
│   |
|   ├── services/
|       ├── email.service.js
|
├── .gitignore
├── package.json
└── package-lock.json
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v18+ recommended)
- [MongoDB](https://www.mongodb.com/) (local or Atlas cloud instance)
- npm (comes with Node.js)

### Installation

1. **Clone the repository:**

```bash
git clone https://github.com/avik-raj/backend-ledger.git
cd backend-ledger
```

2. **Install dependencies:**

```bash
npm install
```

### Environment Variables

Create a `.env` file in the root directory and configure the following variables:

```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/backend-ledger
JWT_SECRET=your_super_secret_jwt_key
EMAIL_USER=your_email@example.com
EMAIL_PASS=your_email_password
```

> ⚠️ Never commit your `.env` file. It is already included in `.gitignore`.

### Running the Server

**Development mode** (with auto-reload via nodemon):

```bash
npm run dev
```

**Production mode:**

```bash
npm start
```

The server will start on `http://localhost:3000` (or your configured `PORT`).

---

## 📡 API Endpoints

### Auth Routes

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/auth/register` | Register a new user | ❌ |
| `POST` | `/api/auth/login` | Login and receive JWT token | ❌ |
| `POST` | `/api/auth/logout` | Logout and blacklist token | ✅ |
| `GET` | `/api/auth/profile` | Get logged-in user profile | ✅ |

### Account Routes

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| `POST` | `/api/account/create` | Create a new account | ✅ |
| `GET` | `/api/account/all` | Get all accounts for the logged-in user | ✅ |
| `GET` | `/api/account/:accountId/balance` | Get balance of a specific account | ✅ |

> **Note:** Endpoints marked with ✅ require a valid JWT token passed either as a cookie named `token` or in the `Authorization: Bearer <token>` header.

---

## 🔐 Authentication

This project uses **JWT (JSON Web Tokens)** for stateless authentication. Tokens are issued at login and can be sent via:

- **Cookie:** The server sets a `token` cookie automatically.
- **Authorization Header:** `Authorization: Bearer <your_token>`

### Token Blacklisting

On logout, the token is stored in a blacklist collection in MongoDB. Any subsequent request using a blacklisted token will receive a `401 Unauthorized` response — making logout truly secure.

### System User Role

Some routes are protected by `authSystemUserMiddleware`, which checks whether the authenticated user has the `systemUser` flag enabled. Unauthorized access returns `403 Forbidden`.

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

Please make sure your code follows the existing style and all edge cases are handled.

---


