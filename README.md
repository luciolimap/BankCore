# BankCore

**English** · [Português](README.pt-BR.md)

[![CI](https://github.com/luciolimap/BankCore/actions/workflows/ci.yml/badge.svg)](https://github.com/luciolimap/BankCore/actions/workflows/ci.yml)

A core banking system being modernised from a monolith into microservices: accounts and transactions are decoupled, communicate through events, and rely on eventual consistency and idempotency.

## The problem

Traditional banks often run a monolithic core banking system: a single application, one database shared by every module (accounts, transactions, cards, customers), an overnight batch to consolidate balances and a monthly release cycle, because any change risks breaking the whole system.

This blocks progress. One team cannot evolve "transactions" without coordinating with the "accounts" team; a bug in one module can bring down all the others; and scaling horizontally means scaling the entire monolith, even when only one part is under load.

## The approach

BankCore splits this core into two microservices along business capabilities:

- **Accounts**: owns balances and account records.
- **Transactions**: owns the record of deposits, withdrawals and transfers.

Each service has its own database (*database per service*) and talks to the other only through an asynchronous contract (events), never reading the other's database directly. This allows independent deployment, scaling and evolution, which is the real goal of a microservices modernisation, rather than just "splitting the code into different folders".

## Architecture

```mermaid
flowchart LR
    Client[Client / Swagger] --> GW[YARP Gateway]
    GW --> ACC[Accounts.API]
    GW --> TX[Transactions.API]

    ACC --> ACCDB[(SQL Server<br/>BankCore.Accounts)]
    TX --> TXDB[(SQL Server<br/>BankCore.Transactions)]

    TX -- TransactionRegistered --> MQ[(RabbitMQ)]
    MQ -- TransactionRegistered --> ACC
    ACC -- TransactionApproved / TransactionRejected --> MQ
    MQ -- TransactionApproved / TransactionRejected --> TX
```

Each service follows a lightweight Clean Architecture: `Domain` (pure business rules) → `Application` (use cases) → `Infrastructure` (EF Core, MassTransit) → `API` (controllers, DI).

### Transaction flow (choreographed mini-saga)

```mermaid
sequenceDiagram
    participant C as Client
    participant TX as Transactions.API
    participant MQ as RabbitMQ
    participant ACC as Accounts.API

    C->>TX: POST /transactions/withdrawals
    TX->>TX: creates Transaction (Pending)
    TX-->>C: 202 Accepted
    TX->>MQ: publishes TransactionRegistered
    MQ->>ACC: consumes TransactionRegistered
    alt sufficient balance
        ACC->>ACC: debits account + stores ProcessedMessage
        ACC->>MQ: publishes TransactionApproved
        MQ->>TX: consumes TransactionApproved
        TX->>TX: Transaction -> Approved
    else insufficient balance
        ACC->>MQ: publishes TransactionRejected
        MQ->>TX: consumes TransactionRejected
        TX->>TX: Transaction -> Rejected
    end
    C->>TX: GET /transactions/{id} (poll)
```

The `202 Accepted` response is intentional: the transaction starts as `Pending` and the client checks its status later. This is the visible form of eventual consistency between the two services.

## Stack

- .NET 9 / C#, ASP.NET Core Web API
- Entity Framework Core 9 (SQL Server in production and Docker; SQLite as a local development fallback)
- MassTransit 8 + RabbitMQ (asynchronous messaging); in-memory transport as a local development fallback
- YARP (API gateway)
- xUnit, FluentAssertions, MassTransit.Testing
- Docker / Docker Compose
- GitHub Actions (CI)

## Running it

### Option 1: Docker Compose (full environment, recommended)

```bash
docker compose up -d
```

| Service | URL |
|---|---|
| Gateway | http://localhost:8080 |
| Accounts API (Swagger) | http://localhost:8081/swagger |
| Transactions API (Swagger) | http://localhost:8082/swagger |
| RabbitMQ (management) | http://localhost:15672 (guest/guest) |

Smoke test (full flow, including the real asynchronous event through RabbitMQ):

```bash
# list the seeded accounts
curl http://localhost:8081/api/accounts

# make a deposit (replace {accountId})
curl -X POST http://localhost:8082/api/transactions/deposits \
  -H "Content-Type: application/json" \
  -d '{"accountId":"{accountId}","amount":100}'

# check the status (Approved after a few moments)
curl http://localhost:8082/api/transactions/{transactionId}
```

### Option 2: Locally without Docker (quick development)

Each service runs on its own with `dotnet run`, using SQLite and the MassTransit in-memory transport (`Development` environment, already configured in `appsettings.Development.json`).

```bash
dotnet run --project src/Accounts/BankCore.Accounts.API --urls http://localhost:5050
dotnet run --project src/Transactions/BankCore.Transactions.API --urls http://localhost:5060
dotnet run --project src/Gateway/BankCore.Gateway --urls http://localhost:5000
```

> **Important:** the MassTransit in-memory transport is local to the process. Because Accounts.API and Transactions.API run in separate processes, they **do not exchange events** in this mode; each API works on its own over HTTP. The real asynchronous flow (an event crossing services) is demonstrated in two ways: the [automated consumer tests](#tests), which run both sides in the same test process, and `docker compose up`, where a real RabbitMQ instance connects the two services.

## Endpoints

**Accounts.API**

| Method | Route | Description |
|---|---|---|
| POST | `/api/accounts` | Opens an account |
| GET | `/api/accounts` | Lists accounts |
| GET | `/api/accounts/{id}` | Account details |
| GET | `/api/accounts/{id}/balance` | Current balance |

**Transactions.API**

| Method | Route | Description |
|---|---|---|
| POST | `/api/transactions/deposits` | Registers a deposit (202 Accepted) |
| POST | `/api/transactions/withdrawals` | Registers a withdrawal (202 Accepted) |
| POST | `/api/transactions/transfers` | Registers a transfer (202 Accepted) |
| GET | `/api/transactions/{id}` | Transaction status |
| GET | `/api/transactions?accountId={id}` | Account statement |

## Architecture decision records (ADRs)

Written in Portuguese.

- [0001: Microservice boundaries](docs/adr/0001-microservices-boundaries.md)
- [0002: Asynchronous messaging with MassTransit](docs/adr/0002-async-messaging-masstransit.md)
- [0003: One database per service](docs/adr/0003-database-per-service.md)
- [0004: No Outbox Pattern (yet)](docs/adr/0004-no-outbox-yet.md)

## Eventual consistency and idempotency

- **Idempotency**: Accounts.API keeps a `ProcessedMessages` table (key = `TransactionId`). Before applying a `TransactionRegistered` event, the consumer checks whether that `TransactionId` has already been processed and, if so, ignores it. This protects against message redelivery (at-least-once delivery) and is covered by an automated test.
- **Compensation**: if the balance is insufficient (or the account does not exist), Accounts.API publishes `TransactionRejected` instead of propagating the exception. This is the "return leg" of the choreographed saga.
- **What happens if Accounts.API goes down?** `TransactionRegistered` messages build up in the RabbitMQ queue. No transaction is lost; it simply stays `Pending` until the service is back and the queue is drained.
- **No saga timeout**: in theory, a transaction can stay `Pending` forever if the message is lost beyond recovery. A timeout or reconciliation job is the natural next step (see Known limitations).

## Tests

23 automated tests covering what really matters in a banking domain:

- **Domain business rules** (`Account`, `Transaction`): insufficient balance, invalid amounts, blocked accounts and invalid state transitions.
- **The `TransactionRegisteredConsumer`**, using `MassTransit.Testing`: applies the debit or credit and publishes `TransactionApproved`; **ignores duplicate messages** (idempotency); publishes `TransactionRejected` without changing the balance when funds are insufficient.

```bash
dotnet test
```

## Known limitations and roadmap

Recorded on purpose: knowing what is missing is part of architecture work.

- **No Outbox Pattern**: publishing the event and saving to the database are not atomic today (see [ADR 0004](docs/adr/0004-no-outbox-yet.md)). If a failure occurs between the two steps, a message can be lost or duplicated beyond what idempotency covers.
- **No authentication or authorisation** between the gateway and the services.
- **No distributed observability** (tracing, log correlation across services).
- **Saga without a timeout**: a transaction can stay `Pending` indefinitely if the reply message is lost.
- **No continuous deployment**: the CI pipeline builds and tests (including the Docker images); automatic publishing and deployment is the natural next step.

## Process

Built in short sprints, with a GitHub issues board mapping each block of work (foundation → domain → messaging → infrastructure → tests → DevOps → documentation). See the repository's [Issues](https://github.com/luciolimap/BankCore/issues) and [Projects](https://github.com/luciolimap/BankCore/projects).

## Licence

MIT. See [LICENSE](LICENSE).
