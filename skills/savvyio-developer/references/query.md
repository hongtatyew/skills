# Queries in Savvy I/O

## What & Why

Queries represent read operations that return data without side effects. They are the "Q" in CQRS and are dispatched using a request-reply pattern — the `QueryDispatcher` resolves all `IQueryHandler<TQuery>` implementations and returns the result from the first handler that succeeds. This pattern is ideal for data retrieval, reporting, and projection scenarios.

## Key Concepts

- **IQuery / IQuery<TResult>**: Marker interfaces inheriting from `IRequest` and `IMetadata`. `IQuery<TResult>` specifies the return type; `IQuery` (non-generic) is for void-returning queries (rare).
- **QueryHandler**: Implement `IQueryHandler` (which extends `IRequestReplyHandler<IQuery>`) to handle a specific query. The handler returns a `RequestReplyOperation<TResult>` from its `Handle` method.
- **QueryDispatcher**: Resolves all `IQueryHandler` implementations from DI, iterates through them, and returns the first successful result. If no handler succeeds, an `OrphanedHandlerException` is thrown.
- **Request-reply**: `Query()` is synchronous and `QueryAsync()` is asynchronous. Both return the result of the query.
- **First-wins**: Unlike commands where all handlers fire, queries return on the first success — only one handler's result is used.

## Code Examples

```csharp
// 1. Define the query (a C# record)
public record GetAccountQuery(Guid AccountId) : Query<AccountDto>, IQuery<AccountDto>;

// 2. Define the handler
public class GetAccountQueryHandler : IQueryHandler
{
    private readonly IEfCoreDataSource _dataSource;

    public GetAccountQueryHandler(IEfCoreDataSource dataSource)
    {
        _dataSource = dataSource;
    }

    public IRequestReplyActivator<IQuery> Delegates =>
        HandlerFactory.CreateRequestReply<IQuery>(registry =>
        {
            registry.Register<GetAccountQuery>(Execute);
        });

    private RequestReplyOperation<AccountDto> Execute(GetAccountQuery query)
    {
        try
        {
            var account = await _dataSource.Set<Account>()
                .AsNoTracking()
                .FirstOrDefaultAsync(a => a.Id == query.AccountId);

            if (account == null)
            {
                return RequestReplyOperation<AccountDto>.NotFound();
            }

            var dto = new AccountDto
            {
                Id = account.Id,
                Name = account.Name,
                Email = account.Email
            };

            return RequestReplyOperation<AccountDto>.Succeeded(dto);
        }
        catch (Exception ex)
        {
            return RequestReplyOperation<AccountDto>.Failed(ex);
        }
    }
}

// 3. Dispatch the query via Mediator
var mediator = scope.ServiceProvider.GetRequiredService<IMediator>();
var account = await mediator.QueryAsync(new GetAccountQuery(Guid.Parse("...")));
```

## Common Pitfalls

- **Don't** use queries for operations that modify state — queries should be side-effect free. Use commands for writes.
- **Do** use `AsNoTracking()` in EF Core queries to avoid tracking overhead when you only read data.
- **Don't** assume your handler will be the one called — if multiple handlers register for the same query type, the first one that returns success wins.
- **Do** return `RequestReplyOperation<TResult>.Succeeded(result)` or `.Failed(ex)` — never return `null` from a query handler.
- **Don't** throw exceptions for "not found" scenarios — return `RequestReplyOperation<TResult>.NotFound()` instead so the caller can handle it gracefully.

## Official Documentation

- [Savvy I/O Queries](https://docs.savvyio.net/queries)
- [Cuemon RequestReplyDispatcher](https://github.com/tomakw/Cuemon-dotnet)
