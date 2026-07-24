# Proteon Project Scope

## Purpose

This document defines the current scope of Proteon and the boundaries for Issue 1.

Proteon is a backend learning project focused on restaurant supply resilience, inventory reliability, supplier
operations, and shortage detection.

The project is based on a hypothetical restaurant case study. It does not claim that BurgerFi, Oracle MICROS Simphony,
or another restaurant platform currently lacks these capabilities.

## Product Direction

Proteon is intended to operate as an independent backend service beside an existing restaurant platform.

It is not intended to replace a point-of-sale system.

Possible future integrations may include:

- Receiving sales or ingredient-consumption data
- Receiving menu-item references
- Publishing ingredient availability
- Publishing shortage alerts
- Publishing menu-availability recommendations

Any integration with Oracle MICROS Simphony or another POS platform must be introduced through a separate issue and
implemented through the infrastructure layer.

## Issue 1 Scope

Issue 1 establishes the minimum FastAPI application foundation.

### In Scope

- FastAPI application bootstrap
- Clean Architecture folder structure
- Application factory
- Environment-based configuration
- Health endpoint
- Readiness endpoint
- OpenAPI and Swagger UI availability
- Unit tests for application startup and system endpoints
- Ruff linting
- Mypy type checking
- Local Makefile commands
- Claude development instructions
- Project documentation
- DigitalOcean-aware deployment assumptions

### Out of Scope

- PostgreSQL integration
- SQLAlchemy models
- Alembic migrations
- Database schema design
- Authentication
- Authorization
- User management
- Branch management
- Supplier management
- Ingredient management
- Inventory management
- Stock delivery workflows
- Ingredient consumption workflows
- Shortage calculations
- Alerts and notifications
- Audit logging
- Docker
- Docker Compose
- GitHub Actions
- CI/CD
- DigitalOcean resource provisioning
- POS integration
- Oracle MICROS Simphony integration
- Redis
- Message queues
- Background workers
- External market-data APIs
- AI forecasting
- AWS services and SDKs

## Initial Source Structure

Issue 1 introduces only the following application layers:

```text
src/
├── core/
├── usecase/
├── web/
├── infrastructure/
└── main.py
```

The repository should not create empty folders for future features unless they are required by an approved issue.

## Architecture Boundary

The dependency direction is:

```text
web → usecase → core
infrastructure → usecase/core
```

The following dependencies are not allowed:

```text
core → FastAPI
core → SQLAlchemy
core → infrastructure
usecase → concrete PostgreSQL repositories
usecase → DigitalOcean clients
infrastructure → web business logic
```

## Current System Endpoints

Issue 1 introduces only:

| Method | Path      | Purpose                                                        |
|--------|-----------|----------------------------------------------------------------|
| GET    | `/health` | Confirms that the FastAPI process is running                   |
| GET    | `/ready`  | Confirms that the application started and loaded configuration |

No restaurant-domain API is included in Issue 1.

## Future Product Scope

Proteon may later support the following capabilities.

### Restaurant Organization

- Restaurant branches
- Branch-specific inventory
- Branch users and permissions
- Multi-branch access control

### Supplier Management

- Supplier records
- Supplier-to-ingredient assignments
- Supplier lead times
- Supplier status
- Supplier delivery performance
- Supplier price history

### Ingredient Management

- Ingredient records
- Units of measurement
- Active and inactive ingredients
- Approved substitutions
- Ingredient availability

### Inventory Management

- Branch inventory records
- Stock deliveries
- Ingredient consumption
- Stock adjustments
- Stock movement history
- Safety-stock thresholds
- Negative-stock prevention
- Concurrency control

### Shortage Detection

- Average consumption calculation
- Stock coverage calculation
- Estimated stock-out dates
- Shortage alerts
- Alert acknowledgement
- Alert resolution

### Reliability and Integration

- Idempotent delivery processing
- Database transactions
- Row locking
- Background jobs
- Transactional outbox
- POS integration
- Supplier webhooks
- External market-data integration

### Security and Auditability

- Authentication
- Role-based access control
- Branch-level authorization
- API keys
- Rate limiting
- Audit logs
- Trace IDs
- Structured error contracts

### Operations and Deployment

- PostgreSQL
- Database migrations
- Docker
- CI/CD
- DigitalOcean deployment
- Managed PostgreSQL
- Object storage
- Monitoring
- Backup and recovery
- Scaling and performance testing

## Explicit Non-Goals

Proteon is not intended to become:

- A full point-of-sale system
- A customer ordering application
- A payment-processing platform
- A cashier application
- A loyalty program
- A full menu-management platform
- A delivery-routing platform
- A replacement for Oracle MICROS Simphony

## Cloud Direction

DigitalOcean is the only planned cloud provider.

The project must not introduce AWS-specific services, SDKs, or infrastructure assumptions.

The exact DigitalOcean deployment architecture is deferred until the first complete database-backed business workflow is
implemented.

## Scope Change Rule

Any capability outside the current issue must be introduced through a new GitHub issue.

A non-trivial scope change should define:

- The business or technical problem
- The backend concept being practised
- The proposed behavior
- Failure cases
- Acceptance criteria
- Testing requirements
- Architecture impact
- Deployment impact

Unrelated functionality must not be added to Issue 1.

## Issue 1 Completion Condition

Issue 1 is complete when:

1. The FastAPI application starts successfully
2. The application uses a factory function
3. `/health` returns HTTP 200
4. `/ready` returns HTTP 200
5. Swagger UI and OpenAPI are available
6. Configuration loads from environment variables
7. Unit tests pass
8. Ruff passes
9. Mypy passes
10. Local development commands are documented
11. Claude instructions are documented
12. No database, business feature, or deployment infrastructure is introduced
