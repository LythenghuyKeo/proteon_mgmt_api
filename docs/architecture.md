# Proteon Clean Architecture

Proteon follows **Clean Architecture**, adapted for Python and FastAPI.

The central principle is the **Dependency Rule**:

> Source-code dependencies must point toward the business rules.

Frameworks, databases, HTTP handlers, and cloud services are implementation details. The domain and application behavior
must not depend on them.

## Architecture Overview

```text
┌─────────────────────────────────────────────────────────┐
│                  External Interfaces                    │
│                                                         │
│       web/                         infrastructure/       │
│  FastAPI and HTTP             Database and integrations │
│           \                         /                   │
│            \                       /                    │
│             └─────── usecase/ ─────┘                    │
│                 Application rules                       │
│                         │                               │
│                         ▼                               │
│                       core/                             │
│                Enterprise rules                         │
└─────────────────────────────────────────────────────────┘
```

The dependency direction is:

```text
web ──────────────→ usecase ──────────────→ core
infrastructure ───→ usecase/core
```

The following dependencies are forbidden:

```text
core → usecase
core → web
core → infrastructure

usecase → web
usecase → concrete infrastructure implementations

infrastructure → web
```

## Directory Mapping

The initial project structure is:

```text
src/
├── core/
│   └── __init__.py
│
├── usecase/
│   └── __init__.py
│
├── web/
│   ├── routers/
│   │   ├── __init__.py
│   │   └── health.py
│   ├── __init__.py
│   └── router.py
│
├── infrastructure/
│   ├── config/
│   │   ├── __init__.py
│   │   └── settings.py
│   └── __init__.py
│
├── __init__.py
└── main.py
```

The structure will grow only when an approved issue introduces a real requirement.

## Layers

### `core/` — Enterprise Business Rules

The core layer contains business concepts and rules that remain valid independently of FastAPI, PostgreSQL,
DigitalOcean, or any other technology.

Future Proteon examples include:

```text
Branch
Supplier
Ingredient
Inventory
StockMovement
StockDelivery
ShortageAlert
Domain errors
Domain policies
```

Core objects should normally be implemented with plain Python types, enums, and dataclasses.

The core layer must not import:

```text
FastAPI
Pydantic
SQLAlchemy
PostgreSQL drivers
HTTP clients
DigitalOcean SDKs
Infrastructure implementations
```

Example future structure:

```text
core/
├── entities/
│   ├── branch.py
│   ├── ingredient.py
│   └── inventory.py
├── errors/
│   └── __init__.py
└── policies/
    └── stock_policy.py
```

No domain entities are created in Issue #1.

---

### `usecase/` — Application Business Rules

The use-case layer coordinates domain objects to complete application workflows.

Future examples include:

```text
Create a branch
Register an ingredient
Receive a stock delivery
Record ingredient consumption
Calculate available stock
Generate a shortage alert
```

A use case should:

1. Receive typed input
2. Validate application-level requirements
3. Coordinate domain objects
4. Call abstract ports
5. Return typed output

The use-case layer defines ports for behavior that requires external systems.

Future examples:

```python
class InventoryRepositoryPort(Protocol):
    async def get_for_update(
        self,
        branch_id: UUID,
        ingredient_id: UUID,
    ) -> Inventory | None:
        ...

    async def save(self, inventory: Inventory) -> None:
        ...
```

Concrete PostgreSQL repositories will later implement these ports inside `infrastructure/`.

The use-case layer may depend on `core`, but it must not import:

```text
FastAPI routers
HTTP request objects
SQLAlchemy sessions
Concrete repositories
DigitalOcean clients
```

No business use cases are created in Issue #1.

---

### `web/` — Interface Adapters

The web layer translates HTTP requests into application calls and translates application results into HTTP responses.

Responsibilities include:

```text
FastAPI routers
HTTP request and response schemas
Status codes
Authentication dependencies
HTTP middleware
Global error handlers
OpenAPI configuration
```

Routers should remain thin.

A router may:

1. Receive and validate an HTTP request
2. Resolve the required use case
3. Execute the use case
4. Return the response

A router must not:

```text
Perform SQL queries
Manage database transactions
Implement inventory calculations
Contain supplier-selection rules
Directly change domain state outside a use case
```

Issue #1 introduces only:

```text
GET /health
GET /ready
```

---

### `infrastructure/` — Frameworks and Drivers

The infrastructure layer contains concrete technical implementations.

Future responsibilities include:

```text
Environment configuration
SQLAlchemy models
PostgreSQL sessions
Repository implementations
Alembic migrations
DigitalOcean Spaces integration
Email providers
Background jobs
External market-data clients
Logging adapters
```

Future database structure may look like:

```text
infrastructure/
└── db/
    ├── database.py
    ├── schema.dbml
    ├── models/
    ├── repositories/
    └── migration/
```

Infrastructure may depend on `core` and `usecase` to implement their interfaces.

Infrastructure must not contain business decisions that belong in domain entities or use cases.

Issue #1 introduces only environment-based application settings.

## Application Composition Root

`src/main.py` is the initial application composition root.

It is responsible for:

```text
Loading application settings
Creating the FastAPI application
Registering routers
Connecting outer-layer implementations
Configuring startup and shutdown behavior
```

The application is created through a factory:

```python
from fastapi import FastAPI


def create_app() -> FastAPI:
    app = FastAPI(
        title="Proteon Management API",
        version="0.1.0",
    )

    return app


app = create_app()
```

Future dependency wiring may connect:

```text
Repository implementation
        ↓
Use-case port
        ↓
Use-case instance
        ↓
FastAPI dependency
        ↓
Router
```

Framework wiring is allowed to know both web and infrastructure implementations. Business logic is not.

## Dependency-Injection Flow

A future request should follow this direction:

```text
HTTP request
    ↓
web/router
    ↓
FastAPI dependency or composition wiring
    ↓
use case
    ↓
repository port
    ↓
infrastructure repository
    ↓
database
```

The result travels back through the same boundary:

```text
database result
    ↓
infrastructure repository
    ↓
core entity
    ↓
use case output
    ↓
web response
    ↓
HTTP response
```

## Data Models by Layer

Different layers may require different representations.

| Layer            | Representation                                      |
|------------------|-----------------------------------------------------|
| `core`           | Plain Python entities, enums and value objects      |
| `usecase`        | Application input/output types and ports            |
| `web`            | Pydantic HTTP request and response schemas          |
| `infrastructure` | SQLAlchemy ORM models and external-service payloads |

Objects should be converted explicitly at architectural boundaries.

A SQLAlchemy model must not become the domain entity, and an HTTP request model must not define the domain rules.

## Testing Strategy

| Layer            | Primary test type | External dependencies                    |
|------------------|-------------------|------------------------------------------|
| `core`           | Unit tests        | None                                     |
| `usecase`        | Unit tests        | Mocked or in-memory ports                |
| `web`            | API tests         | Use cases or dependencies overridden     |
| `infrastructure` | Integration tests | Real PostgreSQL or external test service |
| Full application | End-to-end tests  | Complete local environment               |

Issue #1 includes tests for:

```text
Application creation
Application metadata
GET /health
GET /ready
OpenAPI availability
Swagger UI availability
```

Database-backed integration tests are deferred until PostgreSQL is introduced.

## DigitalOcean Boundary

DigitalOcean is Proteon’s planned cloud provider.

Cloud-specific behavior must remain in the infrastructure layer.

Potential future implementations include:

```text
DigitalOcean Managed PostgreSQL
DigitalOcean Spaces
DigitalOcean App Platform
DigitalOcean Container Registry
```

The domain and use cases must not import DigitalOcean-specific libraries.

This allows infrastructure to change without rewriting business behavior.

AWS services and AWS SDKs are outside the project direction.

## Issue #1 Restrictions

Issue #1 establishes only the application foundation.

It must not introduce:

```text
Restaurant-domain entities
Business use cases
PostgreSQL
SQLAlchemy
Alembic
Authentication
Authorization
Docker deployment
CI/CD
Cloud resources
Redis
Message queues
Background workers
External APIs
AI functionality
```

These capabilities will be introduced through separate GitHub issues when their corresponding backend concepts are
studied.