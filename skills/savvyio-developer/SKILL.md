---
name: savvyio-developer
description: >-
  Guide for building .NET applications using Savvy I/O — a library for DDD, CQRS, and Event Sourcing.
  Use when the user wants to create Savvyio commands, queries, domain events, aggregate roots, or EF Core repositories.
  Trigger for requests like "add a command handler", "create a query", "register a domain event handler",
  "set up Savvyio DI", "configure EF Core with Savvyio", "use the Mediator pattern with Savvyio",
  "how to register handlers", "Savvyio aggregate root", "Savvyio value object", or any question about
  Savvy I/O patterns, Cuemon integration, or the IMarshaller/JsonMarshaller serialization.
metadata:
  author: Hong Tat Yew
  version: '1.0'
---

# Savvy I/O Developer Guidelines

1. Always check the Savvy I/O and Cuemon package versions before giving guidance — the library evolves across .NET LTS and STS releases.
2. Follow the built-in fluent API (`AddSavvyIO`, `AddEfCoreAggregateRepository`, etc.) for DI registration; avoid manual `AddScoped`/`AddTransient` for Savvyio types.
3. Run the build after generating code and fix any type errors — Savvyio relies heavily on generic constraints (`where TEntity : class, IAggregateRoot<IDomainEvent, TKey>`).

---

## Getting Started

Savvy I/O is a library built on top of [Cuemon](https://github.com/tomakw/Cuemon-dotnet). Before writing any Savvyio code, ensure the required NuGet packages are referenced in your project.

- **Package references**: Read [getting-started.md](references/getting-started.md)
- **Cuemon dependency**: Savvyio extends Cuemon's dispatcher and handler framework — understand Cuemon's `IFireForgetActivator` and `IRequestReplyActivator` interfaces.

## Commands

Commands represent intent to change state. They are dispatched via `CommandDispatcher.Commit()` using a fire-and-forget pattern.

- **Command model**: Read [command.md](references/command.md)
- **Command handler**: Read [command.md](references/command.md)
- **Dispatcher**: The `CommandDispatcher` resolves handlers from DI and invokes them.

## Queries

Queries return data without side effects. They are dispatched via `QueryDispatcher.Query()` using a request-reply pattern — the first handler that returns a result wins.

- **Query model**: Read [query.md](references/query.md)
- **Query handler**: Read [query.md](references/query.md)
- **Dispatcher**: The `QueryDispatcher` resolves handlers and returns the first successful result.

## Domain Events

Domain events capture something that happened within the domain boundary. They are fire-and-forget, in-process notifications dispatched via `DomainEventDispatcher.Raise()`.

- **Domain event model**: Read [domain-event.md](references/domain-event.md)
- **Domain event handler**: Read [domain-event.md](references/domain-event.md)
- **Dispatcher**: The `DomainEventDispatcher` resolves all registered handlers and invokes each.

## Domain Model

Savvyio provides base classes for DDD building blocks: entities, aggregate roots, value objects, and domain events.

- **Entity & Aggregate Root**: Read [domain-model.md](references/domain-model.md)
- **Value Object & Single Value Object**: Read [domain-model.md](references/domain-model.md)
- **Event aggregation**: Aggregate roots collect domain events via an internal `Events` list; call `RemoveAllEvents()` after publishing.

## EF Core Data Access

Savvyio provides two data access abstractions over EF Core: `EfCoreRepository` for aggregate roots and `EfCoreDataStore` for plain DTOs.

- **Repository pattern**: Read [ef-core.md](references/ef-core.md)
- **Data store pattern**: Read [ef-core.md](references/ef-core.md)
- **Unit of Work**: `IUnitOfWork.SaveChangesAsync()` batches all pending changes into a single database transaction.
- **Aggregate-specific EF Core**: Read [ef-core.md](references/ef-core.md)

## Dependency Injection

Savvyio provides a unified DI registration API via `AddSavvyIO()` and specialized extension methods per subsystem.

- **Savvyio bootstrap**: Read [dependency-injection.md](references/dependency-injection.md)
- **Handler registration**: Read [dependency-injection.md](references/dependency-injection.md)
- **Assembly scanning**: Read [dependency-injection.md](references/dependency-injection.md)
- **Mediator facade**: Read [dependency-injection.md](references/dependency-injection.md)
- **Service lifetimes**: Read [dependency-injection.md](references/dependency-injection.md)

## JSON Serialization

Savvyio uses the `IMarshaller` interface for serializing domain events to byte arrays (needed for EF Core persistence and messaging).

- **Marshaller interface**: Read [json-serialization.md](references/json-serialization.md)
- **System.Text.Json implementation**: Read [json-serialization.md](references/json-serialization.md)
- **Registering the marshaller**: Read [json-serialization.md](references/json-serialization.md)

## Package Management

Savvy I/O and its dependencies (Cuemon, Codebelt.*) are distributed as NuGet packages. The official SavvyIO repo uses [Central Package Management (CPM)](https://learn.microsoft.com/en-us/nuget/consume-packages/Central-Package-Management) via `Directory.Packages.props` to centrally version all packages.

### Adding packages

Use `dotnet add package` to add individual Savvyio or Cuemon packages to your project:

```bash
# Core packages (start with these)
dotnet add package Savvyio.Core
dotnet add package Savvyio.Domain
dotnet add package Savvyio.Commands
dotnet add package Savvyio.Queries

# Extension packages (add as needed)
dotnet add package Savvyio.Extensions.DependencyInjection
dotnet add package Savvyio.Extensions.EFCore
dotnet add package Savvyio.Extensions.EFCore.Domain
dotnet add package Savvyio.Extensions.Text.Json
dotnet add package Savvyio.Extensions.Newtonsoft.Json
dotnet add package Savvyio.Extensions.Dapper
dotnet add package Savvyio.Extensions.RabbitMQ
dotnet add package Savvyio.Extensions.NATS
dotnet add package Savvyio.Extensions.QueueStorage
dotnet add package Savvyio.Extensions.SimpleQueueService

# Cuemon dependencies (Savvyio requires these)
dotnet add package Cuemon.Extensions.Core
dotnet add package Cuemon.Extensions.DependencyInjection
dotnet add package Cuemon.Extensions.IO
dotnet add package Cuemon.Extensions.Text.Json
dotnet add package Cuemon.Security.Cryptography
```
