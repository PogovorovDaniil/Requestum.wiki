# Quick Start Guide

Get started with Requestum in just a few minutes! This guide will help you set up and create your first commands, queries, and events.

## 📦 Installation

Install Requestum via NuGet Package Manager:

```bash
dotnet add package Requestum
```

Or via Package Manager Console:

```powershell
Install-Package Requestum
```

## ⚙️ Setup

### 1. Register Requestum in your DI container

In your `Program.cs` or `Startup.cs`:

```csharp
using Microsoft.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Add Requestum
builder.Services.AddRequestum(cfg =>
{
    // Scan assembly for handlers and middlewares
    cfg.Default(typeof(Program).Assembly);
});

var app = builder.Build();
app.Run();
```

### 2. Inject IRequestum where needed

```csharp
public class UsersController : ControllerBase
{
    private readonly IRequestum _requestum;
    
    public UsersController(IRequestum requestum)
    {
        _requestum = requestum;
    }
}
```

## 🎯 Your First Command

### Step 1: Create a Command

```csharp
using Requestum.Contract;

public record CreateUserCommand : ICommand
{
    public required string Name { get; init; }
    public required string Email { get; init; }
}
```

### Step 2: Create a Command Handler

```csharp
public class CreateUserCommandHandler : IAsyncCommandHandler<CreateUserCommand>
{
    private readonly IUserRepository _repository;
    private readonly ILogger<CreateUserCommandHandler> _logger;
    
    public CreateUserCommandHandler(
        IUserRepository repository,
        ILogger<CreateUserCommandHandler> logger)
    {
        _repository = repository;
        _logger = logger;
    }
    
    public async Task ExecuteAsync(
        CreateUserCommand command, 
        CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Creating user: {Name}", command.Name);
     
        var user = new User
        {
            Name = command.Name,
            Email = command.Email,
            CreatedAt = DateTime.UtcNow
        };
      
        await _repository.AddAsync(user, cancellationToken);

        _logger.LogInformation("User created with ID: {UserId}", user.Id);
    }
}
```

### Step 3: Execute the Command

```csharp
var command = new CreateUserCommand 
{ 
    Name = "Alice", 
    Email = "alice@example.com" 
};

await _requestum.ExecuteAsync(command);
```

## 🔍 Your First Query

### Step 1: Create a Query and Response

```csharp
// Query
public record GetUserByIdQuery(int UserId) : IQuery<UserDto>;

// Response
public record UserDto
{
    public int Id { get; init; }
    public required string Name { get; init; }
    public required string Email { get; init; }
}
```

### Step 2: Create a Query Handler

```csharp
public class GetUserByIdQueryHandler : IAsyncQueryHandler<GetUserByIdQuery, UserDto>
{
    private readonly IUserRepository _repository;
    
    public GetUserByIdQueryHandler(IUserRepository repository)
    {
        _repository = repository;
    }
    
    public async Task<UserDto> HandleAsync(
        GetUserByIdQuery query, 
        CancellationToken cancellationToken = default)
    {
        var user = await _repository.GetByIdAsync(query.UserId, cancellationToken);
        
        if (user == null)
        {
            throw new NotFoundException($"User with ID {query.UserId} not found");
        }
        
        return new UserDto
        {
            Id = user.Id,
            Name = user.Name,
            Email = user.Email
        };
    }
}
```

### Step 3: Execute the Query

```csharp
var query = new GetUserByIdQuery(UserId: 123);
var user = await _requestum.HandleAsync<GetUserByIdQuery, UserDto>(query);

Console.WriteLine($"User: {user.Name} ({user.Email})");
```

## 📢 Your First Event

### Step 1: Create an Event

```csharp
public record UserCreatedEvent : IEventMessage
{
    public int UserId { get; init; }
    public required string Name { get; init; }
    public required string Email { get; init; }
    public DateTime CreatedAt { get; init; }
}
```

### Step 2: Create Event Receivers

You can have multiple receivers for the same event:

```csharp
// Receiver 1: Send welcome email
public class SendWelcomeEmailReceiver : IAsyncEventMessageReceiver<UserCreatedEvent>
{
    private readonly IEmailService _emailService;
 
    public SendWelcomeEmailReceiver(IEmailService emailService)
    {
        _emailService = emailService;
    }
  
    public async Task ReceiveAsync(
        UserCreatedEvent message, 
        CancellationToken cancellationToken = default)
    {
        await _emailService.SendWelcomeEmailAsync(
            message.Email, 
            message.Name, 
            cancellationToken);
    }
}

// Receiver 2: Log user creation
public class LogUserCreationReceiver : IEventMessageReceiver<UserCreatedEvent>
{
    private readonly ILogger<LogUserCreationReceiver> _logger;
    
    public LogUserCreationReceiver(ILogger<LogUserCreationReceiver> logger)
    {
        _logger = logger;
    }
    
    public void Receive(UserCreatedEvent message)
    {
        _logger.LogInformation(
            "User created: {UserId} - {Name}", 
            message.UserId, 
            message.Name);
    }
}
```

### Step 3: Publish the Event

Update your command handler to publish the event:

```csharp
public class CreateUserCommandHandler : IAsyncCommandHandler<CreateUserCommand>
{
    private readonly IUserRepository _repository;
    private readonly IRequestum _requestum;
    
    public CreateUserCommandHandler(
        IUserRepository repository,
        IRequestum requestum)
    {
        _repository = repository;
        _requestum = requestum;
    }
    
    public async Task ExecuteAsync(
        CreateUserCommand command, 
        CancellationToken cancellationToken = default)
    {
        var user = new User
        {
            Name = command.Name,
            Email = command.Email,
            CreatedAt = DateTime.UtcNow
        };
        
        await _repository.AddAsync(user, cancellationToken);
        
        // Publish event - all receivers will be called
        await _requestum.PublishAsync(new UserCreatedEvent
        {
            UserId = user.Id,
            Name = user.Name,
            Email = user.Email,
            CreatedAt = user.CreatedAt
        }, cancellationToken);
    }
}
```

## 🔌 Adding Middleware

### Step 1: Create Middleware

```csharp
public class LoggingMiddleware<TRequest, TResponse> 
    : IAsyncRequestMiddleware<TRequest, TResponse>
{
    private readonly ILogger<LoggingMiddleware<TRequest, TResponse>> _logger;
    
    public LoggingMiddleware(ILogger<LoggingMiddleware<TRequest, TResponse>> logger)
    {
        _logger = logger;
    }
    
    public async Task<TResponse> InvokeAsync(
        TRequest request,
        AsyncRequestNextDelegate<TRequest, TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var requestType = typeof(TRequest).Name;
    
        _logger.LogInformation("Executing {RequestType}", requestType);
  
        try
        {
            var response = await next.InvokeAsync(request);
   
            _logger.LogInformation("Completed {RequestType}", requestType);
     
            return response;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed {RequestType}", requestType);
            throw;
        }
    }
}
```

### Step 2: Register Middleware

```csharp
builder.Services.AddRequestum(cfg =>
{
    cfg.Default(typeof(Program).Assembly);
    
    // Register your middleware
    cfg.RegisterMiddleware(typeof(LoggingMiddleware<,>));
});
```

## 🎓 Next Steps

Now that you have the basics, explore more advanced topics:

- **[Core Concepts](https://github.com/PogovorovDaniil/Requestum/wiki/Core-Concepts)** - Understand CQRS fundamentals
- **[Commands](https://github.com/PogovorovDaniil/Requestum/wiki/Commands)** - Deep dive into commands
- **[Queries](https://github.com/PogovorovDaniil/Requestum/wiki/Queries)** - Deep dive into queries
- **[Events](https://github.com/PogovorovDaniil/Requestum/wiki/Events)** - Deep dive into events
- **[Middleware Pipeline](https://github.com/PogovorovDaniil/Requestum/wiki/Middleware-Pipeline)** - Add cross-cutting concerns
- **[Type-Specific Middleware](https://github.com/PogovorovDaniil/Requestum/wiki/Type-Specific-Middleware)** - Middleware for specific request types
- **[Dependency Injection](https://github.com/PogovorovDaniil/Requestum/wiki/Dependency-Injection)** - Advanced DI patterns

## 💡 Tips

1. **Start Simple** - Begin with basic commands and queries
2. **Use Records** - Leverage C# records for immutable requests
3. **Keep Handlers Focused** - One handler should do one thing
4. **Publish Events** - Use events to decouple components
5. **Add Middleware** - Use middleware for cross-cutting concerns

## ❓ Common Questions

**Q: Do I need both sync and async handlers?**  
A: No, choose based on your needs. Use async for I/O operations.

**Q: Can I have multiple handlers for one command?**  
A: No, commands have exactly one handler. Use events for multiple receivers.

**Q: How do I return data from commands?**  
A: Commands shouldn't return data. Use events or queries instead.

**Q: What if I need transactions?**  
A: Use transaction middleware or implement in your handler.

---

[← Home](https://github.com/PogovorovDaniil/Requestum/wiki/Home) | [Core Concepts →](https://github.com/PogovorovDaniil/Requestum/wiki/Core-Concepts)
