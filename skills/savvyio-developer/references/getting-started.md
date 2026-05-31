# Getting Started with Savvy I/O

## What & Why

Savvy I/O is a .NET library that provides infrastructure for Domain-Driven Design (DDD), Command-Query Responsibility Segregation (CQRS), and Event Sourcing. It is built on top of the [Cuemon](https://github.com/tomakw/Cuemon-dotnet) framework, which supplies the core dispatcher and handler activation mechanisms. Before using Savvyio, you need to install the right NuGet packages and configure the DI container so that dispatchers, handlers, and the Mediator facade are available throughout your application.

## Key Concepts

- **Cuemon dependency**: Savvyio extends Cuemon's dispatcher framework (`Dispatcher`, `FireForgetDispatcher`, `RequestReplyDispatcher`) and handler interfaces (`IHandler<TRequest>`, `IFireForgetHandler<T>`, `IRequestReplyHandler<T>`).
- **Package selection**: Start with `Savvyio.Core` for the base abstractions, then add domain-specific packages (`Savvyio.Domain`, `Savvyio.Commands`, `Savvyio.Queries`) and infrastructure packages (`Savvyio.Extensions.DependencyInjection`, `Savvyio.Extensions.EFCore`).
- **Mediator facade**: `IMediator` is a single interface that combines all four dispatchers (command, query, domain event, integration event). Resolve this from DI rather than individual dispatchers when possible.
- **Metadata system**: Every request, event, and aggregate carries an `IMetadataDictionary` with reserved keys (`Timestamp`, `MemberType`, `CorrelationId`, `RequestId`, `CausationId`, `EventId`, `AggregateVersion`).

## Code Examples

```csharp
// 1. Install packages (csproj)
//     <PackageReference Include="Savvyio.Core" Version="5.0.6" />
//     <PackageReference Include="Savvyio.Domain" Version="5.0.6" />
//     <PackageReference Include="Savvyio.Commands" Version="5.0.6" />
//     <PackageReference Include="Savvyio.Queries" Version="5.0.6" />
//     <PackageReference Include="Savvyio.Extensions.DependencyInjection" Version="5.0.6" />
//     <PackageReference Include="Savvyio.Extensions.EFCore" Version="5.0.6" />
//     <PackageReference Include="Savvyio.Extensions.EFCore.Domain" Version="5.0.6" />
//     <PackageReference Include="Savvyio.Extensions.Text.Json" Version="5.0.6" />

// 2. Register Savvyio in Program.cs / Startup.cs
services.AddSavvyIO(options => options
    .AddDispatcher<CommandDispatcher>()
    .AddDispatcher<QueryDispatcher>()
    .AddDispatcher<DomainEventDispatcher>()
    .AddDispatcher<IntegrationEventDispatcher>()
    .AddHandler<ICommandHandler, CreateAccountCommandHandler>()
    .AddHandler<IQueryHandler, GetAccountQueryHandler>()
    .AddHandler<IDomainEventHandler, AccountCreatedDomainEventHandler>()
);

// 3. Register EF Core data source
services.AddEfCoreAggregateDataSource<MyDbContext>(opts =>
{
    opts.ConnectionString = builder.Configuration.GetConnectionString("default");
});

// 4. Register repositories (one per aggregate)
services.AddEfCoreAggregateRepository<Account, Guid>();

// 5. Register the System.Text.Json marshaller
services.AddJsonMarshaller();

// 6. Resolve and use the Mediator
var mediator = scope.ServiceProvider.GetRequiredService<IMediator>();
await mediator.CommitAsync(new CreateAccountCommand(...));
var account = await mediator.QueryAsync(new GetAccountQuery(id));
```

## Common Pitfalls

- **Don't** resolve individual dispatchers (`CommandDispatcher`, `QueryDispatcher`) directly unless you have a specific reason — use `IMediator` as the unified facade.
- **Do** register all handler implementations; Savvyio does not auto-discover handlers unless you explicitly enable assembly scanning via `EnableHandlerDiscovery()`.
- **Don't** forget to register the `IMarshaller` if you plan to use event sourcing (EF Core persistence of traced events).
- **Do** ensure your EF Core `DbContext` has parameterless constructors for EF Core design-time tooling.

## Official Documentation

- [Savvy I/O Docs](https://docs.savvyio.net)
- [Cuemon on GitHub](https://github.com/tomakw/Cuemon-dotnet)
- [Savvy I/O on GitHub](https://github.com/codebeltnet/savvyio)
