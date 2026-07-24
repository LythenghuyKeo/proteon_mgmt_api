# Proteon Deployment Assumptions

## Purpose

This document records the initial deployment assumptions for Proteon.

It defines constraints that should keep the application deployable in the future, but it does not define the final
production architecture.

Proteon is currently a backend learning project. Production hosting, scaling, networking, database sizing, and external
system integration will be designed through separate issues after the first database-backed workflow is complete.

## Cloud Provider

DigitalOcean is the only planned cloud provider for Proteon.

The project must not introduce:

- AWS services
- AWS SDKs
- AWS-specific configuration
- AWS-specific deployment documentation
- AWS-specific infrastructure assumptions

DigitalOcean-specific code must remain inside the `src/infrastructure/` layer.

The `core` and `usecase` layers must remain independent of the hosting provider.

## Application Model

Proteon will run as a stateless FastAPI application.

The application must:

- Load configuration from environment variables
- Write logs to standard output and standard error
- Avoid storing permanent data on the local filesystem
- Expose health and readiness endpoints
- Support graceful startup and shutdown
- Treat PostgreSQL as an external dependency
- Support multiple application instances in the future
- Keep cloud-specific integrations outside the business layers

The application must not assume that consecutive requests are handled by the same server instance.

## Relationship with Existing Restaurant Systems

Proteon is not intended to replace a point-of-sale platform such as Oracle MICROS Simphony.

Proteon may eventually operate beside an existing restaurant system.

Possible future data exchanges include:

- Receiving sales or ingredient-consumption data
- Receiving menu-item references
- Publishing ingredient availability
- Publishing shortage alerts
- Publishing menu availability recommendations

Any POS integration must be implemented through an infrastructure adapter.

The `core` and `usecase` layers must not directly depend on:

- Oracle MICROS Simphony
- Oracle SDKs
- POS-specific request formats
- Vendor-specific authentication mechanisms

A future integration issue must define the actual API contract, authentication method, retry policy, timeout policy, and
failure behavior.

## Configuration

Application configuration must be centralized and loaded from environment variables.

Initial settings may include:

```text
APP_NAME
APP_VERSION
ENVIRONMENT
DEBUG
HOST
PORT
LOG_LEVEL
```

Rules:

- `.env.example` may contain safe example values
- `.env` must not be committed
- Secrets must not have hard-coded defaults
- Production secrets must be managed outside the repository
- Individual modules must not read environment variables independently
- Debug mode must be disabled outside local development

Future configuration may include:

```text
DATABASE_URL
DATABASE_POOL_SIZE
DATABASE_MAX_OVERFLOW
POS_API_BASE_URL
POS_API_TIMEOUT_SECONDS
POS_API_KEY
OBJECT_STORAGE_ENDPOINT
OBJECT_STORAGE_BUCKET
```

Secret values must never appear in logs or error responses.

## Health Endpoints

Proteon exposes two system endpoints.

### Liveness

```http
GET /health
```

Purpose:

Confirm that the FastAPI process is running.

Expected initial response:

```json
{
  "status": "healthy"
}
```

The liveness endpoint must not depend on PostgreSQL, a POS platform, or another external service.

### Readiness

```http
GET /ready
```

Purpose:

Confirm that the application is ready to receive traffic.

Expected initial response:

```json
{
  "status": "ready"
}
```

During Issue 1, readiness confirms that the application has started and loaded its configuration.

After PostgreSQL is introduced, readiness may check database connectivity.

Future POS integration failure should not automatically make the whole API unready unless the integration is required
for all primary workflows.

## Logging

Application logs must be written to standard output.

Initial logging requirements:

- Include timestamps
- Include log levels
- Include the application environment
- Avoid local log-file dependencies
- Do not log credentials
- Do not log access tokens
- Do not log complete sensitive payloads
- Keep logging configuration centralized

Future external integration logs should include safe operational information such as:

- Integration name
- Request or correlation ID
- Operation name
- Duration
- Result status
- Retry count

Sensitive headers and request bodies must be excluded.

## PostgreSQL

PostgreSQL will be treated as an external dependency.

DigitalOcean Managed PostgreSQL may be evaluated later, but it is not selected in Issue 1.

Future database requirements include:

- Credentials supplied through environment variables
- Connection pooling
- Versioned migrations
- Explicit transaction boundaries
- Safe handling of temporary database failures
- No automatic schema generation during API startup
- Backup and recovery requirements before production use

The database must remain the authoritative source for persistent Proteon business data.

## Database Migrations

Database migrations are outside Issue 1.

When introduced, migrations must run separately from the FastAPI server process.

Expected release order:

```text
Build application artifact
        ↓
Apply reviewed database migrations
        ↓
Start or update API instances
        ↓
Verify readiness
        ↓
Route traffic
```

A failed migration must stop the release.

## Persistent File Storage

The local filesystem must not be used for permanent data.

DigitalOcean Spaces may later be evaluated for:

- Supplier documents
- Delivery evidence
- Import files
- Exported reports

The application must access object storage through an abstract storage port.

The `core` and `usecase` layers must not directly import DigitalOcean or S3-compatible SDKs.

## External Integration Reliability

Future integrations with POS platforms, suppliers, or market-data providers must assume that external systems can be:

- Slow
- Temporarily unavailable
- Rate limited
- Inconsistent
- Duplicated
- Delayed

External calls should eventually define:

- Connection timeout
- Request timeout
- Retry policy
- Backoff strategy
- Idempotency behavior
- Error mapping
- Circuit-breaking behavior
- Audit requirements

Proteon must not hold a database transaction open while waiting for a slow external API unless a documented requirement
justifies it.

Critical external events should eventually use durable delivery mechanisms such as an outbox or background worker.

## Networking

Proteon is expected to run behind a managed HTTPS endpoint or reverse proxy.

The application should support:

- HTTPS termination outside FastAPI
- Configurable host and port
- Forwarded headers
- Platform health checks
- Multiple API instances
- A managed domain

Deferred networking decisions include:

- DigitalOcean VPC
- Firewall rules
- Trusted proxy configuration
- Private database networking
- Load balancer configuration
- Production domain
- TLS certificate management

## Application Server

Local development may use Uvicorn with auto-reload.

Production must not use development auto-reload.

The final production command, process manager, and worker count will be selected after hosting constraints and expected
traffic are known.

The application factory must remain compatible with a production ASGI server.

## Scaling

Issue 1 does not implement scaling.

The application should still be designed for future horizontal scaling.

This requires:

- No permanent instance-local state
- No reliance on sticky sessions
- Shared state stored externally
- Concurrency-sensitive operations protected by constraints, transactions, or locks
- Scheduled jobs prevented from running independently on every API instance
- Idempotent handling of retried integration requests

Scaling decisions must be based on measured traffic and load tests.

## Background Processing

Queues and background workers are outside Issue 1.

FastAPI in-process background tasks must not be used for critical durable operations such as:

- Inventory updates
- Stock-delivery processing
- POS synchronization
- Guaranteed notifications
- Shortage-alert publishing
- Supplier integration events

Critical asynchronous processing will require a durable job or messaging system.

## Security

Initial deployment-aware security requirements:

- Secrets must not be committed
- Debug mode must be disabled in production
- Production traffic must use HTTPS
- Error responses must not expose stack traces
- Logs must not contain credentials or tokens
- Cloud and integration credentials must remain inside infrastructure configuration
- Protected business endpoints must have access control before public exposure
- External integrations must use authenticated and encrypted connections

Authentication, authorization, rate limiting, secret management, and audit logging will be introduced through separate
issues.

## Environments

Proteon may eventually support:

```text
local
development
staging
production
```

Issue 1 supports only local development.

Environment differences must be controlled through configuration rather than separate codebases.

The same application artifact should eventually run in staging and production with different environment variables.

## Potential DigitalOcean Services

The following services may be evaluated later:

| Requirement          | Potential DigitalOcean service |
|----------------------|--------------------------------|
| API hosting          | App Platform or Droplet        |
| Relational database  | Managed PostgreSQL             |
| Object storage       | Spaces                         |
| Container images     | Container Registry             |
| Traffic distribution | Load Balancer                  |
| Metrics and alerts   | DigitalOcean Monitoring        |
| Private networking   | VPC                            |
| Domain management    | DigitalOcean DNS               |

These services are not approved or required in Issue 1.

Each infrastructure service must be introduced through a separate issue that evaluates:

- Requirement
- Alternatives
- Cost
- Security
- Operational responsibility
- Failure behavior
- Acceptance criteria

## Deferred Decisions

Issue 1 does not decide or implement:

- App Platform versus Droplets
- Kubernetes
- Docker
- CI/CD
- Managed PostgreSQL configuration
- DigitalOcean Spaces
- Container Registry
- Production domains
- TLS configuration
- Load balancing
- Auto-scaling
- VPC design
- Firewall policies
- Backup schedules
- Recovery objectives
- Monitoring platform
- Redis
- Message queues
- Background workers
- POS integration
- Oracle MICROS Simphony integration
- Multi-region deployment
- Disaster recovery

## Initial Commitment

Issue 1 commits only to:

```text
Cloud provider: DigitalOcean
Application: stateless FastAPI API
Configuration: environment variables
Logging: standard output
Health endpoints: /health and /ready
Database: external PostgreSQL when introduced
Files: external object storage when introduced
POS platform: external system, not replaced by Proteon
External integrations: infrastructure adapters
Migrations: separate controlled operation
AWS dependencies: excluded
Final deployment architecture: deferred
```

This document should be reviewed after the first complete database-backed business workflow is implemented.
