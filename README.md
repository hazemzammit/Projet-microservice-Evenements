# Event Management Platform · Microservices

A microservices backend for managing **events, reservations, experiences, a shop and promotions**, built with Node.js, Express and MongoDB, and orchestrated with Docker Compose.

> Academic project under development. It is not production ready.

## Architecture

```mermaid
flowchart LR
    C[Client] --> G[API Gateway :5000]
    G -. looks up .-> D[Service Discovery :4000]
    G --> U[Users :3000]
    G --> E[Events :3001]
    G --> X[Experiences :3002]
    G --> R[Reservations :3003]
    G --> S[Shop :3004]
    G --> P[Promotions :3005]
    U & E & X & S & P --> M[(MongoDB)]
```

Services register with the discovery service and the gateway routes requests to them. Client requests go through port `5000`.

## Services

| Service | Folder | Port | Responsibility |
|---|---|---|---|
| API Gateway | `api-gateway` | 5000 | Single entry point and request routing |
| Service Discovery | `service-discovery` | 4000 | Service registry and heartbeats |
| Users | `service_utilisateurs` | 3000 | Registration, login (JWT), email verification, password reset |
| Events | `service_evenements` | 3001 | Events, advanced search, statistics, reviews |
| Experiences | `service-Experience` | 3002 | Experiences, comments, likes, statistics |
| Reservations | `service_reservation` | 3003 | Create, confirm and cancel reservations |
| Shop | `service_shop` | 3004 | Products and categories |
| Promotions | `service_promotion` | 3005 | Promotions, coupons, statistics, promotional emails |

## Tech stack
Node.js 22 · Express · MongoDB 6 · Mongoose · JWT · Joi · Nodemailer · Socket.IO · QRCode · Axios · Docker Compose

## Getting started

### Prerequisites
- Docker and Docker Compose

### Configuration
The users service needs `JWT_SECRET`, `EMAIL_USER` and `EMAIL_PASS` (a Gmail app password). Keep them in a `.env` file that is never committed, and reference them in `Docker-compose.yml`:

```yaml
environment:
  - JWT_SECRET=${JWT_SECRET}
  - EMAIL_USER=${EMAIL_USER}
  - EMAIL_PASS=${EMAIL_PASS}
```

### Run
```bash
git clone <REPOSITORY_URL>
cd <REPOSITORY_FOLDER>
docker compose -f Docker-compose.yml up --build
```

Check that the gateway is running:
```bash
curl http://localhost:5000/health
```

## Gateway routes

| Route | Service |
|---|---|
| `/api/utilisateurs/*` | Users |
| `/api/evenements/*`, `/api/reviews/*` | Events |
| `/api/experiences/*` | Experiences |
| `/api/reservations/*` | Reservations |
| `/api/categories/*`, `/api/products/*` | Shop |
| `/api/promotions/*`, `/api/coupons/*`, `/api/stats/*` | Promotions |

## Example requests
```bash
curl http://localhost:5000/api/evenements/all
curl http://localhost:5000/api/products
curl http://localhost:5000/api/promotions
```

## Roadmap
- Authentication and role checks across all services
- Persistent storage for reservations
- Automated tests and CI pipeline
- API documentation (Swagger)
- Frontend application
