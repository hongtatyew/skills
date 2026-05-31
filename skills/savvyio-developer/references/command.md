# Commands in Savvy I/O

## What & Why

Commands represent an intention to change state. They are the "C" in CQRS and are dispatched using a fire-and-forget pattern — the caller sends a command and does not wait for a result. Savvyio's `CommandDispatcher` resolves all registered `ICommandHandler` implementations and invokes each matching handler. This pattern is ideal for operations like creating, updating, or deleting domain entities.

## Key Concepts

- **ICommand**: A marker interface that inherits from `IRequest` and `IMetadata`. It carries no payload contract — the handler determines what it accepts.
- **CommandHandler**: Implement `ICommandHandler` (which extends `IFireForgetHandler<ICommand>`) to handle a specific command. The handler receives the command via constructor injection and processes it in the `Handle` method.
- **CommandDispatcher**: Resolves all `ICommandHandler` implementations from DI, iterates through them, and invokes each handler's `TryInvoke` method. Multiple handlers can process the same command type.
- **Fire-and-forget**: `Commit()` is synchronous and `CommitAsync()` is asynchronous. Neither returns a result — they simply dispatch.
- **Metadata**: Commands inherit `IMetadataDictionary` for tracing (correlation ID, request ID, timestamp).

## Code Examples

```csharp
// 1. Define the command (a C# record)
public record CreateAccountCommand(
    string Name,
    string Email) : Command, ICommand;

// 2. Define the handler
public class CreateAccountCommandHandler : ICommandHandler
{
    private readonly IAggregateRepository<Account, Guid> _accountRepository;
    private readonly IDomainEventDispatcher _eventDispatcher;

    public CreateAccountCommandHandler(
        IAggregateRepository<Account, Guid> accountRepository,
        IDomainEventDispatcher eventDispatcher)
    {
        _accountRepository = accountRepository;
        _eventDispatcher = eventDispatcher;
    }

    public IFireForgetActivator<ICommand> Delegates =>
        HandlerFactory.CreateFireForget<ICommand>(registry =>
        {
            registry.Register<CreateAccountCommand>(Execute);
        });

    private FireForgetOperation Execute(CreateAccountCommand command)
    {
        try
        {
            var account = Account.Create(command.Name, command.Email);
            _accountRepository.Add(account);

            foreach (var @event in account.Events)
            {
                _eventDispatcher.Raise(@event);
            }

            account.RemoveAllEvents();
            return FireForgetOperation.Succeeded();
        }
        catch (Exception ex)
        {
            return FireForgetOperation.Failed(ex);
        }
    }
}

// 3. Dispatch the command via Mediator
var mediator = scope.ServiceProvider.GetRequiredService<IMediator>();
await mediator.CommitAsync(new CreateAccountCommand("Alice", "alice@example.com"));
// Note: SaveChangesAsync must be called separately to persist to the database
```

## Common Pitfalls

- **Don't** forget to call `IUnitOfWork.SaveChangesAsync()` after committing a command — `CommitAsync` only dispatches handlers; it does not persist changes to the database.
- **Do** return `FireForgetOperation.Succeeded()` or `FireForgetOperation.Failed(ex)` from your handler delegates so the dispatcher can track success/failure.
- **Don't** assume only one handler will process a command — multiple handlers can register for the same command type, and all will be invoked.
- **Do** use C# records for commands to get immutable value semantics for free.
- **Don't** put business logic in the command itself — commands are dumb data carriers; logic belongs in the handler or aggregate root.

## Official Documentation

- [Savvy I/O Commands](https://docs.savvyio.net/commands)
- [Cuemon FireForgetDispatcher](https://github.com/tomakw/Cuemon-dotnet)
