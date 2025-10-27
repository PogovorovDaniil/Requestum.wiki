# Commands

Commands are the foundation of state-changing operations in Requestum. This guide covers everything you need to know about working with commands.

## 📋 What is a Command?

A **command** is a request that modifies the system state. Commands:
- Represent **actions** or **intentions**
- Change system state (write operations)
- Do not return values
- Have **exactly one handler**
- Use imperative naming (verbs)

## 🎯 Creating Commands

### Basic Command

```csharp
public record CreateUserCommand : ICommand
{
    public required string Name { get; init; }
    public required string Email { get; init; }
}
```

### Command with Constructor

```csharp
public record CreateUserCommand(string Name, string Email) : ICommand;
```

### Command without Parameters

```csharp
public record RefreshCacheCommand : ICommand;
```

### Complex Command

```csharp
public record CreateOrderCommand : ICommand
{
    public required int CustomerId { get; init; }
    public required List<OrderItemDto> Items { get; init; }
    public required ShippingAddress Address { get; init; }
    public string? DiscountCode { get; init; }
}

public record OrderItemDto(int ProductId, int Quantity, decimal Price);
public record ShippingAddress(string Street, string City, string ZipCode, string Country);
```

## 🔧 Creating Command Handlers

### Synchronous Handler

Use when the operation is purely synchronous (no I/O):

```csharp
public class ValidateUserCommandHandler : ICommandHandler<ValidateUserCommand>
{
    private readonly IValidator<ValidateUserCommand> _validator;
    
    public ValidateUserCommandHandler(IValidator<ValidateUserCommand> validator)
    {
        _validator = validator;
    }
    
    public void Execute(ValidateUserCommand command)
    {
        // Pure synchronous validation
        var result = _validator.Validate(command);
        
        if (!result.IsValid)
            throw new ValidationException(result.Errors);
    }
}
```

### Asynchronous Handler

Use when the operation involves I/O (database, network, files):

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
    
    public async Task ExecuteAsync(CreateUserCommand command, CancellationToken ct = default)
    {
        _logger.LogInformation("Creating user with email: {Email}", command.Email);
        
        var user = new User
        {
            Name = command.Name,
            Email = command.Email,
            CreatedAt = DateTime.UtcNow
        };
        
        await _repository.AddAsync(user, ct);
  
        _logger.LogInformation("User created with ID: {UserId}", user.Id);
    }
}
```

## 🚀 Executing Commands

### Execute with Instance

```csharp
var command = new CreateUserCommand("Alice", "alice@example.com");

// Synchronous execution
requestum.Execute(command);

// Asynchronous execution
await requestum.ExecuteAsync(command);

// With cancellation token
await requestum.ExecuteAsync(command, cancellationToken);
```

### Execute without Instance

For commands with parameterless constructors:

```csharp
// Synchronous
requestum.Execute<RefreshCacheCommand>();

// Asynchronous
await requestum.ExecuteAsync<RefreshCacheCommand>();
```

### Execute in ASP.NET Core

```csharp
[ApiController]
[Route("api/users")]
public class UsersController : ControllerBase
{
    private readonly IRequestum _requestum;
    
    public UsersController(IRequestum requestum) => _requestum = requestum;
    
    [HttpPost]
    public async Task<IActionResult> CreateUser(
        [FromBody] CreateUserRequest request,
        CancellationToken ct)
    {
        var command = new CreateUserCommand(request.Name, request.Email);
        await _requestum.ExecuteAsync(command, ct);
        
        return Ok();
    }
}
```

### Command with Event Publishing

```csharp
public class CreateUserCommandHandler : IAsyncCommandHandler<CreateUserCommand>
{
    private readonly IUserRepository _repository;
    private readonly IRequestum _requestum;
    
    public CreateUserCommandHandler(IUserRepository repository, IRequestum requestum)
    {
        _repository = repository;
        _requestum = requestum;
    }
    
    public async Task ExecuteAsync(CreateUserCommand command, CancellationToken ct = default)
    {
        var user = new User(command.Name, command.Email);
        await _repository.AddAsync(user, ct);
        
        // Publish event to notify other parts of the system
        await _requestum.PublishAsync(
            new UserCreatedEvent(user.Id, user.Name, user.Email), 
            ct);
    }
}
```

### Command with Transaction

```csharp
public class CreateOrderCommandHandler : IAsyncCommandHandler<CreateOrderCommand>
{
    private readonly IDbContext _dbContext;
    private readonly IOrderRepository _orderRepository;
    private readonly IInventoryService _inventoryService;
    
    public async Task ExecuteAsync(CreateOrderCommand command, CancellationToken ct = default)
    {
        await using var transaction = await _dbContext.BeginTransactionAsync(ct);
        
        try
        {
            // Reserve inventory
            foreach (var item in command.Items)
            {
                await _inventoryService.ReserveAsync(item.ProductId, item.Quantity, ct);
            }
  
            // Create order
            var order = new Order(command.CustomerId, command.Items);
            await _orderRepository.AddAsync(order, ct);
      
            await transaction.CommitAsync(ct);
        }
        catch
        {
            await transaction.RollbackAsync(ct);
            throw;
        }
    }
}
```

## 🛡️ Error Handling

### Throwing Exceptions

```csharp
public class CreateUserCommandHandler : IAsyncCommandHandler<CreateUserCommand>
{
    private readonly IUserRepository _repository;
 
    public async Task ExecuteAsync(CreateUserCommand command, CancellationToken ct = default)
    {
        // Check if user already exists
        var existingUser = await _repository.FindByEmailAsync(command.Email, ct);
        if (existingUser != null)
        {
            throw new DuplicateUserException($"User with email {command.Email} already exists");
        }
        
        var user = new User(command.Name, command.Email);
        await _repository.AddAsync(user, ct);
    }
}
```

## ✅ Best Practices

### 1. Keep Commands Simple

```csharp
// ✅ Good - focused command
public record CreateUserCommand(string Name, string Email) : ICommand;

// ❌ Bad - too many responsibilities
public record UserManagementCommand(
    string Action, // "create", "update", "delete"
    int? UserId,
    string? Name,
    string? Email) : ICommand;
```

### 2. Use Meaningful Names

```csharp
// ✅ Good - clear intent
public record ActivateUserAccountCommand(int UserId) : ICommand;
public record DeactivateUserAccountCommand(int UserId) : ICommand;

// ❌ Bad - unclear intent
public record SetUserStatusCommand(int UserId, bool IsActive) : ICommand;
```

### 3. Make Commands Immutable

```csharp
// ✅ Good - immutable
public record CreateUserCommand(string Name, string Email) : ICommand;

// ✅ Good - immutable with init
public record CreateUserCommand : ICommand
{
    public required string Name { get; init; }
    public required string Email { get; init; }
}

// ❌ Bad - mutable
public class CreateUserCommand : ICommand
{
    public string Name { get; set; }
    public string Email { get; set; }
}
```

### 4. Don't Return Values from Commands

```csharp
// ❌ Bad - command returning value
public record CreateUserCommand(string Name, string Email) : IQuery<int>;

// ✅ Good - use events to communicate results
public record CreateUserCommand(string Name, string Email) : ICommand;
public record UserCreatedEvent(int UserId, string Name, string Email) : IEventMessage;
```

### 5. Use Dependency Injection

```csharp
// ✅ Good - dependencies injected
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
}

// ❌ Bad - direct instantiation
public class CreateUserCommandHandler : IAsyncCommandHandler<CreateUserCommand>
{
    public async Task ExecuteAsync(CreateUserCommand command, CancellationToken ct)
    {
        var repository = new UserRepository(); // Don't do this
    }
}
```

## 🎓 Next Steps

- [Queries](https://github.com/PogovorovDaniil/Requestum/wiki/Queries) - Learn about retrieving data
- [Events](https://github.com/PogovorovDaniil/Requestum/wiki/Events) - Learn about event-driven architecture
- [Middleware Pipeline](https://github.com/PogovorovDaniil/Requestum/wiki/Middleware-Pipeline) - Add cross-cutting concerns
- [Examples](https://github.com/PogovorovDaniil/Requestum/wiki/Examples) - Real-world code examples

---

[← Core Concepts](https://github.com/PogovorovDaniil/Requestum/wiki/Core-Concepts) | [Home](https://github.com/PogovorovDaniil/Requestum/wiki/Home) | [Queries →](https://github.com/PogovorovDaniil/Requestum/wiki/Queries)
