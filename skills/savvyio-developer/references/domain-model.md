# Domain Model in Savvy I/O

## What & Why

The domain model is the heart of any DDD application. Savvyio provides base classes for the core DDD building blocks: `Entity<TKey>`, `AggregateRoot<TKey>`, `ValueObject`, and `SingleValueObject<T>`. These base classes handle identity management, equality comparison, and event aggregation so you can focus on domain logic.

## Key Concepts

- **Entity<TKey>**: Base class for entities with identity. Provides an `Id` property and an `IsTransient` computed property (true when `Id` equals the default value for `TKey`).
- **AggregateRoot<TKey>**: Extends `Aggregate<TKey, IDomainEvent>` which extends `Entity<TKey>`. It maintains an internal list of `Events` and provides `AddEvent()` and `RemoveAllEvents()` methods.
- **Aggregate<TKey, TEvent>**: Generic base that supports any event type. `AggregateRoot<TKey>` specializes it with `IDomainEvent`. The event list is exposed as `IReadOnlyList<TEvent> Events`.
- **ValueObject**: Abstract record where equality is based on value (all public read-only properties) rather than reference identity. Used for objects like `Money`, `Address`, or `EmailAddress`.
- **SingleValueObject<T>**: Simplified value object for wrapping a single primitive value with type safety. Provides implicit conversion to `T`.
- **Metadata**: All domain objects that implement `IMetadata` carry a `MetadataDictionary` with reserved keys for tracing.

## Code Examples

```csharp
// 1. Aggregate Root
public class Account : AggregateRoot<Guid>
{
    public string Name { get; private set; } = string.Empty;
    public string Email { get; private set; } = string.Empty;

    protected Account() { /* required for EF Core */ }

    private Account(Guid id) : base(id) { }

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
        AddEvent(new AccountEmailChangedDomainEvent(Id, newEmail));
    }
}

// 2. Entity (non-aggregate)
public class Address : Entity<Guid>
{
    public string Street { get; init; } = string.Empty;
    public string City { get; init; } = string.Empty;

    protected Address() { }

    public Address(Guid id, string street, string city) : base(id)
    {
        Street = street;
        City = city;
    }
}

// 3. Value Object (multi-property)
public class Money : ValueObject
{
    public decimal Amount { get; init; }
    public string Currency { get; init; } = string.Empty;

    protected Money() { }

    public Money(decimal amount, string currency)
    {
        Amount = amount;
        Currency = currency;
    }

    protected override IEnumerable<object> GetEqualityComponents()
    {
        yield return Amount;
        yield return Currency;
    }
}

// 4. Single Value Object
public class AccountId : SingleValueObject<Guid>
{
    protected AccountId(Guid value) : base(value) { }

    public static AccountId New() => new(Guid.NewGuid());
}

// 5. Using the value object in an aggregate
public class Order : AggregateRoot<AccountId>
{
    public AccountId AccountId { get; private set; }

    protected Order() { }

    private Order(AccountId id) : base(id) { }

    public static Order Place(AccountId accountId)
    {
        var order = new Order(accountId);
        order.AddEvent(new OrderPlacedDomainEvent(accountId));
        return order;
    }
}
```

## Common Pitfalls

- **Don't** expose mutable collections for `Events` — always use `AddEvent()` (protected) and `RemoveAllEvents()` (public) to control event lifecycle.
- **Do** keep aggregate root constructors private or protected — aggregates should be created through static factory methods, not `new`.
- **Don't** let entities reference other aggregates directly — use aggregate IDs to maintain aggregate boundaries.
- **Do** make value objects immutable (use `init` or `get` only properties) since equality is based on their values.
- **Don't** override `Equals()` and `GetHashCode()` on `ValueObject` — the base class handles it via reflection on `GetEqualityComponents()`.
- **Do** provide a parameterless protected constructor on aggregate roots for EF Core deserialization.

## Official Documentation

- [Savvy I/O Domain](https://docs.savvyio.net/domain)
- [Domain-Driven Design Reference](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/aggregate-root-entity-value-object-domain-event)
