# Transport Stack Web Portal Backend (archived — legacy Spring Boot)

> **⚠ This repository is archived.** The deployed web portal backend is the Python/Django **[dashboard-api](https://github.com/transport-stack/dashboard-api)** (TransOps Dashboard API). This repo retains the legacy Java/Spring Boot reference implementation for historical purposes only.

~~Backend services for the Transport Stack web portal.~~ This project previously provided the core API and data management layer as Spring Boot microservices.

## Tech Stack

- Java / Spring Boot
- RESTful APIs

## Getting Started

### Prerequisites

- Java 17+
- Maven or Gradle

### Setup

```bash
git clone https://github.com/transport-stack/transport-stack-web-portal-backend.git
cd transport-stack-web-portal-backend
```

Follow the project's build instructions to compile and run the application.

### Build and run

```bash
./gradlew build      # full build
./gradlew bootRun    # run locally (default http://localhost:8080)
```

The service is multi-module Gradle (user-facing in `user-management/`).

## API endpoints

Routes are role-guarded; most endpoints require an authenticated session JWT from `/api/user/login`.

| Base path | Endpoint | Method | Purpose |
|-----------|----------|--------|---------|
| `/api/user` | `/login` | POST | Authenticate, returns JWT |
| | `/register` | POST | Register new user (email + mobile) |
| | `/logout` | POST | Invalidate session |
| | `/change-password` | POST | Change password |
| | `/forgot-password` | POST | Initiate password reset |
| | `/confirm-forgot-password` | POST | Confirm reset with OTP |
| | `/secured` | GET | Health check (authenticated) |
| `/api/dataset` | `/list` | GET | Published dataset catalogue |
| | `/create` | POST | Create dataset access request |
| | `/upload` | POST | Upload dataset file (S3) |
| | `/download` | GET | Download dataset |
| | `/delete` | POST | Delete dataset (admin) |
| `/api/serviceset` | `/list`, `/create`, `/upload`, `/download`, `/delete` | — | Same lifecycle for service catalogue |

A built-in Swagger page renders live from the source (see frontend `pages/others/SwaggerDocument.js`).

## Contributing

See the organization-wide [Contributing Guidelines](https://github.com/transport-stack/.github/blob/main/CONTRIBUTING.md).

## License

Apache 2.0
