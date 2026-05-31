# EF Core Data Access in Savvy I/O

## What & Why

Savvyio provides two data access abstractions over EF Core: `EfCoreRepository` for aggregate roots and `EfCoreDataStore` for plain DTOs. Both sit on top of an `EfCoreDataSource` which wraps the `DbContext` and provides `IUnitOfWork` semantics. This layered approach keeps domain logic decoupled from persistence concerns while still leveraging EF Core's change tracking and query capabilities.

## Key Concepts

- **IEfCoreDataSource / EfCoreDataSource**: Wraps a `DbContext` and exposes `Set<TEntity>()` for raw access. Provides `SaveChangesAsync()` which persists all pending changes in a single transaction.
- **IRepository<TEntity, TKey> / EfCoreRepository**: Provides CRUD operations (`Add`, `AddRange`, `GetByIdAsync`, `FindAllAsync`, `Remove`, `RemoveRange`) over a single entity type. Used for non-aggregate entities.
- **IPersistentRepository<TEntity, TKey, TMarker> / EfCoreAggregateRepository<TEntity, TKey, TMarker>**: Extends `EfCoreRepository` for aggregate roots. The `TMarker` type is a DI convention — each aggregate gets a distinct marker type to create a separately registered service.
- **IPersistentDataStore<T, TOptions> / EfCoreDataStore<T>**: Provides CRUD with auto-save (`CreateAsync`, `UpdateAsync`, `DeleteAsync` all call `SaveChangesAsync` internally). Used for DTOs that are not aggregate roots.
- **IUnitOfWork**: Implemented by `EfCoreDataSource`. `SaveChangesAsync()` commits all tracked changes to the database in one transaction.
- **EfCoreAggregateDataSource<TMarker>**: Specialized data source that injects an `IDomainEventDispatcher` — useful when a data source needs to raise domain events during persistence.

## Code Examples

```csharp
// 1. Register the EF Core data source (uses your DbContext)
services.AddEfCoreAggregateDataSource<MyDbContext>(opts =>
{
    opts.ConnectionString = builder.Configuration.GetConnectionString("default");
});

// 2. Register aggregate repositories (one per aggregate type)
services.AddEfCoreAggregateRepository<Account, Guid>();
services.AddEfCoreAggregateRepository<Order, Guid>();

// 3. Register DTO data stores (for non-aggregate entities)
services.AddEfCoreDataStore<ProductDto>();
services.AddEfCoreDataStore<CustomerAddressDto>();

// 4. Use the repository in a command handler
public class UpdateAccountCommandHandler : ICommandHandler
{
    private readonly IAggregateRepository<Account, Guid> _accountRepo;
    private readonly IUnitOfWork _unitOfWork;

    public UpdateAccountCommandHandler(
        IAggregateRepository<Account, Guid> accountRepo,
        IUnitOfWork unitOfWork)
    {
        _accountRepo = accountRepo;
        _unitOfWork = unitOfWork;
    }

    public IFireForgetActivator<ICommand> Delegates =>
        HandlerFactory.CreateFireForget<ICommand>(registry =>
        {
            registry.Register<UpdateAccountCommand>(Execute);
        });

    private async FireForgetOperation Execute(UpdateAccountCommand cmd)
    {
        var account = await _accountRepo.GetByIdAsync(cmd.AccountId);
        if (account == null) return FireForgetOperation.Failed(new InvalidOperationException("Account not found"));

        account.ChangeEmail(cmd.NewEmail);

        // Domain events are raised by the dispatcher, not here
        await _unitOfWork.SaveChangesAsync();
        return FireForgetOperation.Succeeded();
    }
}

// 5. Use the data store for DTOs
public class ProductQueryHandler : IQueryHandler
{
    private readonly IPersistentDataStore<ProductDto, EfCoreQueryOptions<ProductDto>> _dataStore;

    public ProductQueryHandler(
        IPersistentDataStore<ProductDto, EfCoreQueryOptions<ProductDto>> dataStore)
    {
        _dataStore = dataStore;
    }

    public IRequestReplyActivator<IQuery> Delegates =>
        HandlerFactory.CreateRequestReply<IQuery>(registry =>
        {
            registry.Register<ListProductsQuery>(async req =>
            {
                var products = await _dataStore.FindAllAsync(opts =>
                {
                    opts.Predicate = p => p.IsActive;
                });
                return RequestReplyOperation<List<ProductDto>>.Succeeded(
                    products.Select(p => new ProductDto { Id = p.Id, Name = p.Name }).ToList());
            });
        });
}
```

## Common Pitfalls

- **Don't** call `SaveChangesAsync()` on the `DbContext` directly — always use `IUnitOfWork.SaveChangesAsync()` to maintain the abstraction boundary.
- **Do** use `EfCoreAggregateRepository` for aggregate roots (entities that inherit from `AggregateRoot<TKey>`) and `EfCoreDataStore` for plain DTOs.
- **Don't** share a single marker type across multiple aggregates — each aggregate needs its own marker class (e.g., `public sealed class AccountMarker {}`) for DI resolution.
- **Do** remember that `EfCoreDataStore` methods (`CreateAsync`, `UpdateAsync`, `DeleteAsync`) auto-save — calling `SaveChangesAsync()` again after them is redundant.
- **Don't** forget that `FindAllAsync` on `EfCoreRepository` accepts an `Expression<Func<TEntity, bool>>` predicate, not options — options are only on `EfCoreDataStore.FindAllAsync`.
- **Do** use `AsNoTracking()` when querying read-only data through the underlying `DbContext.Set<TEntity>()` for better performance.

## Official Documentation

- [Savvy I/O EF Core Extensions](https://docs.savvyio.net/extensions-efcore)
- [EF Core Documentation](https://learn.microsoft.com/en-us/ef/core/)
