# JSON Serialization in Savvy I/O

## What & Why

Savvyio uses the `IMarshaller` interface to serialize and deserialize objects to and from `Stream` (typically byte arrays). This is essential for persisting domain events to EF Core (event payload is stored as `byte[]`) and for serializing messages in messaging integrations. Savvyio provides a `JsonMarshaller` implementation backed by `System.Text.Json`.

## Key Concepts

- **IMarshaller**: Defines `Serialize<TValue>(TValue)` → `Stream` and `Deserialize<TValue>(Stream)` → `TValue`. Works with any serializable type.
- **JsonMarshaller**: The built-in `System.Text.Json` implementation. Uses configurable `JsonSerializerOptions` for customization (e.g., case-insensitive property names, reference handling).
- **JsonSerializerOptions extensions**: Savvyio provides `Clone()` to copy and customize `JsonSerializerOptions`. Also provides `JsonConverterExtensions` for registering custom converters.
- **Converter registrations**: Savvyio includes converters for Savvyio-specific types (`RequestConverter`, `MessageConverter`, `AggregateRootConverter`, `ValueObjectConverter`, `SingleValueObjectConverter`) to handle polymorphic serialization.

## Code Examples

```csharp
// 1. Register the default JsonMarshaller (uses default JsonSerializerOptions)
services.AddJsonMarshaller();

// 2. Register with custom options
services.AddJsonMarshaller(opts =>
{
    opts.PropertyNameCaseInsensitive = true;
    opts.ReferenceHandler = ReferenceHandler.Preserve;
    opts.Converters.Add(new JsonStringEnumConverter());
});

// 3. Register with a custom JsonSerializerOptions instance
var customOptions = new JsonSerializerOptions();
customOptions.PropertyNameCaseInsensitive = true;
customOptions.Converters.Add(new JsonDocumentConverter());

services.AddSingleton<IMarshaller>(new JsonMarshaller(customOptions));

// 4. Use the marshaller in code (e.g., in a command handler)
public class ExportAccountCommandHandler : ICommandHandler
{
    private readonly IMarshaller _marshaller;

    public ExportAccountCommandHandler(IMarshaller marshaller)
    {
        _marshaller = marshaller;
    }

    public IFireForgetActivator<ICommand> Delegates =>
        HandlerFactory.CreateFireForget<ICommand>(registry =>
        {
            registry.Register<ExportAccountCommand>(async cmd =>
            {
                var account = await _accountRepo.GetByIdAsync(cmd.AccountId);
                var stream = _marshaller.Serialize(account);
                var bytes = new byte[stream.Length];
                await stream.ReadAsync(bytes, 0, bytes.Length);
                // ... write bytes to blob storage or return as download
                return FireForgetOperation.Succeeded();
            });
        });
}

// 5. Deserializing (e.g., when loading events in event sourcing)
var eventStream = /* byte[] from database */;
using var stream = new MemoryStream(eventStream);
var domainEvent = _marshaller.Deserialize<DomainEvent>(stream);
```

## Common Pitfalls

- **Don't** use `Newtonsoft.Json` converters with `JsonMarshaller` — `JsonMarshaller` is built on `System.Text.Json`. For Newtonsoft, use `NewtonsoftJsonMarshaller` from `Savvyio.Extensions.Newtonsoft.Json`.
- **Do** register custom `JsonConverter<T>` instances when your domain types have complex serialization requirements (e.g., polymorphic value objects).
- **Don't** forget that `Serialize()` returns a `Stream` — you need to read it into a byte array or write it to a file/storage yourself.
- **Do** set `PropertyNameCaseInsensitive = true` if your database stores JSON with different casing than your C# properties.
- **Don't** share `JsonSerializerOptions` instances across multiple `JsonMarshaller` instances if you modify them — options are mutable and shared state causes conflicts. Clone them first using `JsonSerializerOptionsExtensions.Clone()`.
- **Do** be aware that Savvyio's built-in converters handle polymorphic serialization of `ValueObject`, `SingleValueObject<T>`, and `AggregateRoot` — rely on these when serializing domain events.

## Official Documentation

- [Savvy I/O JSON Serialization](https://docs.savvyio.net/json-serialization)
- [System.Text.Json Documentation](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/)
