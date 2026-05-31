# Domain Events in Savvy I/O

## What & Why

Domain events capture something significant that happened within the domain boundary — for example, an account was created, an order was shipped, or a payment was processed. They are fire-and-forget, in-process notifications. Savvyio's `DomainEventDispatcher` resolves all registered `IDomainEventHandler` implementations and invokes each matching handler. This enables loose coupling between the aggregate that raises the event and the domain logic that reacts to it.

## Key Concepts

- **IDomainEvent**: A marker interface inheriting from `IRequest` and `IMetadata`. Domain events carry metadata including `EventId` (auto-generated UUID) and `Timestamp` (UTC).
- **DomainEvent**: The default abstract implementation of `IDomainEvent`. It auto-generates a UUID for `EventId` and sets `Timestamp` to `DateTime.UtcNow` in its constructor.
- **DomainEventHandler**: Implement `IDomainEventHandler` (which extends `IFireForgetHandler<IDomainEvent>`) to handle specific domain event types. Each handler registers delegates for the event types it cares about.
- **DomainEventDispatcher**: Resolves all `IDomainEventHandler` implementations from DI, iterates through each, and invokes every matching handler. Unlike queries, all handlers are invoked — not just the first one.
- **Event raising**: Aggregate roots expose an `Events` collection. After a method modifies the aggregate, call `RemoveAllEvents()` to clear the collection after dispatching.

## Code Examples

```csharp
// 1. Define the domain event (a C# record)
public record AccountCreatedDomainEvent(
    Guid AccountId,
    string Name,
    string Email) : DomainEvent, IDomainEvent;

// 2. Define the handler
public class AccountCreatedDomainEventHandler : DomainEventHandler
{
    private readonly ILogger<AccountCreatedDomainEventHandler> _logger;

    public AccountCreatedDomainEventHandler(
        ILogger<AccountCreatedDomainEventHandler> logger)
    {
        _logger = logger;
    }

    protected override void RegisterDelegates(IFireForgetRegistry<IDomainEvent> handlers)
    {
        handlers.Register<AccountCreatedDomainEvent>(HandleAccountCreated);
    }

    private FireForgetOperation HandleAccountCreated(AccountCreatedDomainEvent @event)
    {
        _logger.LogInformation(
            "Account created: Id={AccountId}, Name={Name}, Email={Email}",
            @event.AccountId, @event.Name, @event.Email);

        // Could send notification, update search index, etc.
        return FireForgetOperation.Succeeded();
    }
}

// 3. Raise events from an aggregate root
public class Account : AggregateRoot<Guid>
{
    public static Account Create(string name, string email)
    {
        var account = new Account(Guid.NewGuid())
        {
            Name = name,
            Email = email
        };

        account.AddEvent(new AccountCreatedDomainEvent(account.Id, name, email));
        return account;
    }

    public void ChangeEmail(string newEmail)
    {
        Email = newEmail;
        AddEvent(new AccountEmailChangedDomainEvent(Id, Email));
    }
}

// 4. In the command handler, dispatch events after saving
foreach (var @event in account.Events)
{
    _eventDispatcher.Raise(@event);
}
account.RemoveAllEvents();
```

## Common Pitfalls

- **Don't** forget to call `RemoveAllEvents()` after dispatching — otherwise the event collection keeps growing with each method call on the aggregate.
- **Do** make domain events immutable (use C# records) since they represent facts that happened in the past.
- **Don't** put business logic in domain event handlers that creates new domain events — this leads to infinite loops. If you need cascading behavior, do it within the aggregate root itself.
- **Do** use the `DomainEventHandler` base class when possible — it handles the `HandlerFactory.CreateFireForget` boilerplate for you.
- **Don't** throw unhandled exceptions in domain event handlers — they are fire-and-forget. Catch exceptions and log them, or use a middleware/observer pattern for error handling.
- **Do** include all relevant state in the event — domain events should be self-describing and contain everything needed to replay or audit.

## Official Documentation

- [Savvy I/O Domain Events](https://docs.savvyio.net/domain-events)
- [Cuemon IFireForgetHandler](https://github.com/tomakw/Cuemon-dotnet)
