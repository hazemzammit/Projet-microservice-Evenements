# 🎟️ Event Management Platform – Microservices Architecture

A modular **Event Management Platform** built using a microservices architecture with **Node.js, Express.js, MongoDB and Docker Compose**.

The platform provides independent services for managing users, events, experiences, reservations, products, categories and promotional campaigns. Each microservice has its own responsibility and communicates through a centralized API Gateway.

> **Project status:** Academic project under development. Some features are still being improved. Not intended for production deployment.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Microservices](#-microservices)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Prerequisites](#-prerequisites)
- [Installation and Configuration](#-installation-and-configuration)
- [Running the Project](#-running-the-project)
- [API Endpoints](#-api-endpoints)
- [Testing the API](#-testing-the-api)
- [Docker Commands](#-useful-docker-commands)
- [Environment Variables](#-environment-variables)
- [Development Roadmap](#-development-roadmap)
- [Security Considerations](#-security-considerations)

---

## 🚀 Overview

The Event Management Platform is designed to simplify event-related operations through a distributed backend architecture.

Instead of building one large application, the backend is divided into independent microservices. Each service handles a specific business domain and exposes its functionality through the API Gateway.

### Main Features

- User registration and authentication.
- JWT-based authentication.
- Email verification and password recovery.
- Event creation, management and advanced search.
- Event reviews and statistics.
- Experiences management.
- Comments, likes and experience statistics.
- Reservation creation, confirmation and cancellation.
- Product and category management.
- Promotional campaigns and coupon management.
- Promotional email notifications.
- Service registration and discovery.
- Containerized deployment using Docker Compose.

---

## 🏗️ Architecture

The application follows a microservices architecture with centralized API routing and service discovery.

```mermaid
flowchart TB
    C["Client Application"]

    G["API Gateway :5000"]
    D["Service Discovery :4000"]

    C --> G
    G -.-> D

    G --> U["Users Service :3000"]
    G --> E["Events Service :3001"]
    G --> X["Experiences Service :3002"]
    G --> R["Reservations Service :3003"]
    G --> S["Shop Service :3004"]
    G --> P["Promotions Service :3005"]

    U --> M[("MongoDB")]
    E --> M
    X --> M
    S --> M
    P --> M

    style G fill:#2563eb,color:#fff
    style D fill:#7c3aed,color:#fff
    style M fill:#15803d,color:#fff
```

### Architecture Components

**API Gateway**

Acts as the single entry point for client requests. It forwards incoming API requests to the appropriate microservice.

**Service Discovery**

Maintains the service registry and monitors service availability through heartbeats. The API Gateway uses service discovery to locate registered services.

**Microservices**

Each microservice operates independently and handles a specific business responsibility.

**MongoDB**

Provides database storage for the platform's application data.

**Docker Compose**

Orchestrates the different containers and simplifies application deployment and execution.

---

## ⚙️ Microservices

| Microservice | Directory | Port | Main Responsibilities |
|---|---|---:|---|
| API Gateway | `api-gateway` | 5000 | Centralized routing |
| Service Discovery | `service-discovery` | 4000 | Service registry and heartbeats |
| Users | `service_utilisateurs` | 3000 | Authentication, JWT, email verification |
| Events | `service_evenements` | 3001 | Events, search, reviews, statistics |
| Experiences | `service-Experience` | 3002 | Experiences, comments, likes |
| Reservations | `service_reservation` | 3003 | Reservations, confirmation, cancellation |
| Shop | `service_shop` | 3004 | Products and categories |
| Promotions | `service_promotion` | 3005 | Promotions, coupons, statistics, emails |

### 1. Users Service

Responsible for user account management and authentication.

Features:
- User registration and login.
- JWT token generation.
- Email verification.
- Password reset.
- User management.

### 2. Events Service

Handles event-related operations.

Features:
- Event management.
- Advanced event search.
- Event reviews.
- Event statistics.

### 3. Experiences Service

Manages user experiences and interactions.

Features:
- Experience management.
- Comments.
- Likes.
- Experience statistics.

### 4. Reservations Service

Handles reservation-related operations.

Features:
- Reservation creation.
- Reservation confirmation.
- Reservation cancellation.

### 5. Shop Service

Manages the platform's shopping functionality.

Features:
- Product management.
- Category management.

### 6. Promotions Service

Handles promotional campaigns and discount management.

Features:
- Promotion management.
- Coupon management.
- Promotional statistics.
- Promotional email notifications.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Runtime | Node.js 22 |
| Backend | Express.js |
| Database | MongoDB 6 |
| ODM | Mongoose |
| Authentication | JSON Web Token (JWT) |
| Validation | Joi |
| Email | Nodemailer |
| Real-time Communication | Socket.IO |
| QR Code Generation | QRCode |
| HTTP Communication | Axios |
| Containerization | Docker |
| Orchestration | Docker Compose |

---

## 📁 Project Structure

```text
ProjetEvents/
│
├── api-gateway/
│   ├── Dockerfile
│   └── ...
│
├── service-discovery/
│   ├── Dockerfile
│   └── ...
│
├── service_utilisateurs/
│   ├── Dockerfile
│   └── ...
│
├── service_evenements/
│   ├── Dockerfile
│   └── ...
│
├── service-Experience/
│   ├── Dockerfile
│   └── ...
│
├── service_reservation/
│   ├── Dockerfile
│   └── ...
│
├── service_shop/
│   ├── Dockerfile
│   └── ...
│
├── service_promotion/
│   ├── Dockerfile
│   └── ...
│
├── Docker-compose.yml
├── .env
├── .gitignore
└── README.md
```

*Individual microservice directories may contain additional folders for controllers, models, routes, configurations and middleware.*

---

## 💻 Prerequisites

Before running the project, make sure the following tools are installed:

| Tool | Purpose |
|---|---|
| [Git](https://git-scm.com/) | Source code management |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | Container management |
| Docker Compose | Multi-container orchestration |
| Node.js 22 | Local development |
| npm | Dependency management |

Verify your installations:

```bash
git --version
node --version
npm --version
docker --version
docker compose version
```

---

## 📥 Installation and Configuration

### 1. Clone the Repository

```bash
git clone <REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd ProjetEvents
```

Replace `ProjetEvents` with the actual repository directory name if different.

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```env
JWT_SECRET=your_secure_jwt_secret
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_gmail_app_password
```

**Important:**

- Replace the example values with your actual credentials.
- Use a Gmail App Password rather than your regular Gmail password.
- Never commit your `.env` file to GitHub.
- Ensure that the Users Service receives these variables through Docker Compose.

Example configuration:

```yaml
environment:
  - JWT_SECRET=${JWT_SECRET}
  - EMAIL_USER=${EMAIL_USER}
  - EMAIL_PASS=${EMAIL_PASS}
```

---

## 🐳 Running the Project

Docker Compose is the recommended way to run the complete application.

### 1. Build Docker Images and Start All Services

```bash
docker compose -f Docker-compose.yml up --build -d
```

This command:

- Builds the Docker images.
- Creates the required containers.
- Starts the microservices.
- Runs the containers in detached mode.

### 2. Check Container Status

```bash
docker compose -f Docker-compose.yml ps
```

### 3. View Application Logs

```bash
docker compose -f Docker-compose.yml logs -f
```

To inspect a specific service:

```bash
docker compose -f Docker-compose.yml logs -f api-gateway
```

### 4. Verify the API Gateway

Once the containers are running:

```bash
curl http://localhost:5000/health
```

If the health endpoint responds successfully, the API Gateway is reachable.

### 5. Stop the Application

```bash
docker compose -f Docker-compose.yml down
```

---

## 🌐 API Endpoints

All client requests should pass through the API Gateway running on port `5000`.

### Gateway Routing

| HTTP Route | Target Microservice |
|---|---|
| `/api/utilisateurs/*` | Users |
| `/api/evenements/*` | Events |
| `/api/reviews/*` | Events |
| `/api/experiences/*` | Experiences |
| `/api/reservations/*` | Reservations |
| `/api/categories/*` | Shop |
| `/api/products/*` | Shop |
| `/api/promotions/*` | Promotions |
| `/api/coupons/*` | Promotions |
| `/api/stats/*` | Promotions |

### Base URL

```text
http://localhost:5000
```

---

## 🧪 Testing the API

You can test the available endpoints using:

- cURL
- Postman
- Insomnia

### Example Requests

**1. Check API Gateway Health**

```bash
curl http://localhost:5000/health
```

**2. Retrieve All Events**

```bash
curl http://localhost:5000/api/evenements/all
```

**3. Retrieve Products**

```bash
curl http://localhost:5000/api/products
```

**4. Retrieve Promotions**

```bash
curl http://localhost:5000/api/promotions
```

**Note:** These examples demonstrate endpoint access. The actual HTTP methods, request bodies and authentication requirements depend on each service's implementation.

---

## 🐋 Useful Docker Commands

All commands below use the project's Compose filename.

| Command | Description |
|---|---|
| `docker compose -f Docker-compose.yml up -d` | Start containers |
| `docker compose -f Docker-compose.yml up --build -d` | Build and start |
| `docker compose -f Docker-compose.yml ps` | Display container status |
| `docker compose -f Docker-compose.yml logs -f` | Display live logs |
| `docker compose -f Docker-compose.yml restart` | Restart services |
| `docker compose -f Docker-compose.yml stop` | Stop services |
| `docker compose -f Docker-compose.yml start` | Start stopped services |
| `docker compose -f Docker-compose.yml down` | Stop and remove containers |
| `docker compose -f Docker-compose.yml down -v` | Remove containers and associated volumes |
| `docker compose -f Docker-compose.yml config` | Validate Compose configuration |

**Warning:** `down -v` can delete persistent database data stored in Docker volumes. Use it carefully.

---

## 🔧 Running Individual Services (Development Mode)

For local development without Docker, you can start an individual microservice.

Example: Users Service

```bash
cd service_utilisateurs
npm install
npm start
```

If the service defines a development script:

```bash
npm run dev
```

Repeat the process for the desired microservice.

**Note:** Running services locally requires their dependencies and configurations to be available, including MongoDB and Service Discovery where applicable.

---

## 🚀 Development Roadmap

The following improvements are planned:

- [ ] Complete authentication and authorization across all microservices.
- [ ] Implement role-based access control.
- [ ] Improve persistent storage for reservations.
- [ ] Add automated unit and integration tests.
- [ ] Implement a CI/CD pipeline.
- [ ] Integrate Swagger / OpenAPI documentation.
- [ ] Develop the frontend application.
- [ ] Improve service monitoring and error handling.
- [ ] Strengthen environment configuration and security.
- [ ] Improve inter-service communication and resilience.

---

## 🔐 Security Considerations

Security is an important part of the platform's development.

Current and planned security improvements include:

- Secure JWT secret management.
- Environment-based configuration.
- Password protection and secure authentication.
- Input validation using Joi.
- Role-based authorization.
- Secure email credentials.
- Improved inter-service communication.

The project is currently intended for academic and development purposes, not production deployment.

---

## 🎓 Project Information

**Project:** Event Management Platform – Microservices

**Architecture:** Distributed Microservices

**Backend:** Node.js & Express.js

**Database:** MongoDB

**Containerization:** Docker & Docker Compose

**Status:** Academic Project – Under Development

---

## 👨‍💻 Contributors

Developed as part of an academic engineering project.

Contributions, suggestions and feedback are welcome.

---

## 📄 License

No license has been specified yet. All rights and usage permissions remain subject to the project's ownership and academic requirements.
