# Dependency Injection in Savvy I/O

## What & Why

Savvyio provides a unified DI registration API that handles both dispatcher and handler registration in one fluent call. The `AddSavvyIO()` extension method registers dispatchers (command, query, domain event, integration event) and handler implementations, optionally scanning assemblies for auto-discovery. Each subsystem also has its own extension method for data sources and repositories.

## Key Concepts

- **AddSavvyIO()**: The bootstrap method. Registers all dispatchers and handlers in a single call. Accepts `AddDispatcher<T>()`, `AddHandler<THandler, TImplementation>()`, and optional flags like `EnableHandlerDiscovery()`.
- **Handler registration**: Use `AddHandler<IHandlerService, ImplementationType>()` where the service type is `ICommandHandler`, `IQueryHandler`, or `IDomainEventHandler`.
- **Assembly scanning**: Call `EnableHandlerDiscovery()` and `EnableDispatcherDiscovery()` then `AddAssemblyToScan(assembly)` to let Savvyio find all handler implementations via reflection.
- **HandlerServicesDescriptor**: When enabled via `EnableHandlerServicesDescriptor()`, Savvyio registers a diagnostic service that prints all discovered handlers and their delegate mappings at startup.
- **Service lifetimes**: Handlers default to `Transient`. Dispatchers default to `Transient`. The `IServiceLocator` defaults to `Transient`. Override via `HandlerServicesLifetime`, `DispatcherServicesLifetime`, and `ServiceLocatorLifetime` on `SavvyioDependencyInjectionOptions`.
- **Mediator facade**: `IMediator` is registered as a transient service that wraps all four dispatchers. Resolve this from DI rather than individual dispatchers.

## Code Examples

```csharp
// 1. Basic registration (manual handler registration)
services.AddSavvyIO(options => options
    .AddDispatcher<CommandDispatcher>()
    .AddDispatcher<QueryDispatcher>()
    .AddDispatcher<DomainEventDispatcher>()
    .AddDispatcher<IntegrationEventDispatcher>()
    .AddHandler<ICommandHandler, CreateAccountCommandHandler>()
    .AddHandler<ICommandHandler, UpdateAccountCommandHandler>()
    .AddHandler<IQueryHandler, GetAccountQueryHandler>()
    .AddHandler<IDomainEventHandler, AccountCreatedDomainEventHandler>()
);

// 2. Assembly scanning (auto-discover all handlers)
services.AddSavvyIO(options => options
    .AddDispatcher<CommandDispatcher>()
    .AddDispatcher<QueryDispatcher>()
    .AddDispatcher<DomainEventDispatcher>()
    .EnableHandlerDiscovery()
    .EnableDispatcherDiscovery()
    .AddAssemblyToScan(typeof(Program).Assembly)
    .AddAssemblyToScan(typeof(YourDomain.Commands).Assembly)
);

// 3. With HandlerServicesDescriptor (diagnostic output at startup)
services.AddSavvyIO(options => options
    .AddDispatcher<CommandDispatcher>()
    .AddDispatcher<QueryDispatcher>()
    .AddDispatcher<DomainEventDispatcher>()
    .EnableHandlerDiscovery()
    .EnableHandlerServicesDescriptor()  // prints handler map at startup
    .AddAssemblyToScan(typeof(Program).Assembly)
);

// 4. Custom service lifetimes
services.AddSavvyIO(options =>
{
    options.HandlerServicesLifetime = ServiceLifetime.Scoped;
    options.DispatcherServicesLifetime = ServiceLifetime.Scoped;
    options.ServiceLocatorLifetime = ServiceLifetime.Singleton;
    options.AddDispatcher<CommandDispatcher>();
    options.AddDispatcher<QueryDispatcher>();
    options.AddDispatcher<DomainEventDispatcher>();
});

// 5. EF Core data source + repository registration
services.AddEfCoreAggregateDataSource<MyDbContext>(opts =>
{
    opts.ConnectionString = builder.Configuration.GetConnectionString("default");
});
services.AddEfCoreAggregateRepository<Account, Guid>();
services.AddEfCoreAggregateRepository<Order, Guid>();

// 6. Resolving and using the Mediator
var mediator = scope.ServiceProvider.GetRequiredService<IMediator>();
await mediator.CommitAsync(new CreateAccountCommand("Alice", "alice@example.com"));
var account = await mediator.QueryAsync(new GetAccountQuery(accountId));
```

## Common Pitfalls

- **Don't** register dispatchers without calling `AddSavvyIO()` — the dispatchers depend on `IServiceLocator` which is only registered inside `AddSavvyIO()`.
- **Do** use `EnableHandlerDiscovery()` only in development — assembly scanning has a performance cost and may pick up unintended types in production.
- **Don't** share the same marker type across multiple `AddEfCoreAggregateRepository<T, TKey>()` calls — each aggregate needs a unique marker class for DI to resolve the correct registration.
- **Do** set handler services to `Scoped` lifetime in web applications — handlers typically depend on scoped services like `DbContext` and should not outlive the request.
- **Don't** resolve individual dispatchers (`CommandDispatcher`, `QueryDispatcher`) unless you have a specific reason — prefer `IMediator` as the single entry point.
- **Do** call `EnableHandlerServicesDescriptor()` during development — it prints a formatted map of all discovered handlers, which is invaluable for debugging missing registrations.

## Official Documentation

- [Savvy I/O Dependency Injection](https://docs.savvyio.net/dependency-injection)
- [Cuemon ServiceLocator](https://github.com/tomakw/Cuemon-dotnet)
