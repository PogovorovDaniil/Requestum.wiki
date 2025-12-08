# Requestum Wiki

Welcome to the **Requestum** documentation wiki! This comprehensive guide will help you understand and master the Requestum library for building clean, maintainable applications using CQRS and event-driven architecture patterns.

## 📚 Table of Contents

### Getting Started
- [Quick Start](https://github.com/PogovorovDaniil/Requestum/wiki/Quick-Start) - Get up and running in 5 minutes
- [Core Concepts](https://github.com/PogovorovDaniil/Requestum/wiki/Core-Concepts) - Understanding the fundamentals

### Core Features
- [Commands](https://github.com/PogovorovDaniil/Requestum/wiki/Commands) - Executing state-changing operations
- [Queries](https://github.com/PogovorovDaniil/Requestum/wiki/Queries) - Retrieving data from your system
- [Events](https://github.com/PogovorovDaniil/Requestum/wiki/Events) - Publishing and handling domain events
- [Middleware Pipeline](https://github.com/PogovorovDaniil/Requestum/wiki/Middleware-Pipeline) - Understanding the execution flow
- [Dependency Injection](https://github.com/PogovorovDaniil/Requestum/wiki/Dependency-Injection) - Service registration patterns

### Advanced Topics
- [Type-Specific Middleware](https://github.com/PogovorovDaniil/Requestum/wiki/Type-Specific-Middleware) - Middleware for commands and queries
- [Request Tags and Routing](https://github.com/PogovorovDaniil/Requestum/wiki/Request-Tags) - Tagged requests, Global Tags, multi-tenancy, and feature toggles
- [Resilience Policies](https://github.com/PogovorovDaniil/Requestum/wiki/Resilience-Policies) - Retry and Timeout attributes for robust handlers
- [Logging](https://github.com/PogovorovDaniil/Requestum/wiki/Logging) - Built-in logging and performance tracking

## 🎯 What is Requestum?

Requestum is a lightweight, high-performance CQRS library for .NET that provides:

- **Clear Separation of Concerns** - Distinct interfaces for Commands, Queries, and Events
- **Type Safety** - Strongly-typed handlers with compile-time safety
- **Performance** - 20-50% faster than MediatR with lower memory allocation
- **Flexibility** - True sync and async support, not just async-over-sync
- **Simplicity** - Minimal dependencies and straightforward API

## 🚀 Quick Example

```csharp
// Define a command
public record CreateUserCommand(string Name, string Email) : ICommand;

// Create a handler
public class CreateUserHandler : IAsyncCommandHandler<CreateUserCommand>
{
    private readonly IUserRepository _repository;
    
    public CreateUserHandler(IUserRepository repository) => _repository = repository;
    
    public async Task ExecuteAsync(CreateUserCommand command, CancellationToken ct = default)
    {
        var user = new User(command.Name, command.Email);
        await _repository.AddAsync(user, ct);
    }
}

// Execute the command
await requestum.ExecuteAsync(new CreateUserCommand("Alice", "alice@example.com"));
```

## 🤝 Contributing

Found an issue or want to improve the documentation? Contributions are welcome!

- [GitHub Repository](https://github.com/PogovorovDaniil/Requestum)
- Report issues on the GitHub issue tracker
- Submit pull requests for improvements

## 📝 License

Requestum is licensed under the MIT License - see the [LICENSE](../LICENSE.txt) file for details.