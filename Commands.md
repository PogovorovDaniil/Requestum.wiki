# Commands

Commands are **write operations** that modify the state of your system. They represent an action or intent to change something. Commands follow the **Command pattern** from CQRS and should not return data (use [Queries](Queries.md) for that) - **with one exception**: commands can return results when needed.

## 📋 Table of Contents

- [Basic Concepts](#-basic-concepts)
- [Commands Without Return Values](#-commands-without-return-values)
- [Commands With Return Values](#-commands-with-return-values)
- [Synchronous Commands](#-synchronous-commands)
- [Asynchronous Commands](#-asynchronous-commands)
- [Command Examples](#-command-examples)
- [Error Handling](#-error-handling)
- [Best Practices](#-best-practices)

## 🎯 Basic Concepts

### What is a Command?

A command is a request to perform an action that changes the system state. In Requestum, there are two types of commands:

1. **Commands without return values** (`ICommand`) - Traditional commands that only modify state
2. **Commands with return values** (`ICommand<TResponse>`) - Commands that modify state AND return a result

### When to Use Commands

- ✅ Creating, updating, or deleting entities
- ✅ Performing business operations that modify state
- ✅ Triggering workflows or processes
- ✅ Operations that need to return an ID or status after modification
- ❌ **NOT** for reading data without modifications (use [Queries](Queries.md) instead)

## 📝 Commands Without Return Values

Traditional commands that only modify state without returning any data.

### Creating a Simple Command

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

## 📦 Commands With Return Values

Commands that modify state AND return a result. The result is typically the ID of the created or updated entity, or a status indicating the outcome of the operation.

### Creating a Command with Response

```csharp
public record CreateUserCommand : ICommand<int>
{
    public required string Name { get; init; }
    public required string Email { get; init; }
}
```

### Responding with a Domain Event

```csharp
public record UserCreatedEvent(int UserId, string Name, string Email) : IEventMessage;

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

## 🔄 Commands With Return Values

Commands can return values when you need to both modify state AND return a result. This is useful for operations like creating entities and returning their IDs, or performing calculations as part of a state change.

### Defining Commands with Results

Use `ICommand<TResponse>` when your command needs to return data:

```csharp
// Command that returns user ID after creation
public record CreateUserCommand(string Name, string Email) : ICommand<int>;
```
Command that returns complex result

```csharp
public record ProcessOrderCommand(int OrderId, List<int> Items) : ICommand<OrderResult>;

public record OrderResult
{
    public int OrderId { get; set; }
    public decimal TotalAmount { get; set; }
    public string Status { get; set; } = "";
}
```

### Synchronous Command Handler with Result

```csharp
public class CreateUserHandler : ICommandHandler<CreateUserCommand, int>
{
    private readonly IUserRepository _repository;

    public CreateUserHandler(IUserRepository repository)
    {
  _repository = repository;
    }

    public int Execute(CreateUserCommand command)
    {
        var user = new User(command.Name, command.Email);
        _repository.Create(user);
   
        // Return the created user ID
        return user.Id;
    }
}

// Execute synchronously and get result
var userId = requestum.Execute<CreateUserCommand, int>(
    new CreateUserCommand("Alice", "alice@example.com")
);
Console.WriteLine($"Created user with ID: {userId}");
```

### Asynchronous Command Handler with Result

```csharp
public class ProcessOrderHandler : IAsyncCommandHandler<ProcessOrderCommand, OrderResult>
{
    private readonly IOrderService _orderService;
    private readonly IPricingService _pricingService;

    public ProcessOrderHandler(
        IOrderService orderService,
    IPricingService pricingService)
    {
        _orderService = orderService;
        _pricingService = pricingService;
    }

    public async Task<OrderResult> ExecuteAsync(
 ProcessOrderCommand command, 
        CancellationToken ct = default)
    {
        // Modify state: process the order
    var order = await _orderService.ProcessAsync(command.OrderId, command.Items, ct);
        
  // Calculate pricing
  var totalAmount = await _pricingService.CalculateTotalAsync(order, ct);
   
        // Update order status
        await _orderService.UpdateStatusAsync(order.Id, "Processed", ct);
      
        // Return the result
        return new OrderResult
   {
            OrderId = order.Id,
      TotalAmount = totalAmount,
          Status = "Processed"
      };
    }
}

// Execute asynchronously and get result
var result = await requestum.ExecuteAsync<ProcessOrderCommand, OrderResult>(
    new ProcessOrderCommand(123, new List<int> { 1, 2, 3 })
);
Console.WriteLine($"Order {result.OrderId} processed: ${result.TotalAmount}");
```

### When to Use Commands with Return Values

✅ **Use `ICommand<TResponse>` when:**
- You need to return an ID after creating an entity
- You need to return a status or confirmation after modification
- The returned value is a direct consequence of the command execution
- You need both state modification AND a calculated result

❌ **Don't use `ICommand<TResponse>` when:**
- You're just querying data without modifications → Use `IQuery<TResponse>`
- You need to notify other parts of the system → Use `IEventMessage`
- The return value is unrelated to the state change

### Example: Create and Return ID

```csharp
// Command with result
public record CreateProductCommand : ICommand<Guid>
{
    public required string Name { get; init; }
    public required decimal Price { get; init; }
    public required string Category { get; init; }
}

// Handler
public class CreateProductHandler : IAsyncCommandHandler<CreateProductCommand, Guid>
{
    private readonly IProductRepository _repository;
    private readonly IEventPublisher _eventPublisher;

    public CreateProductHandler(
        IProductRepository repository,
      IEventPublisher eventPublisher)
    {
        _repository = repository;
        _eventPublisher = eventPublisher;
    }

    public async Task<Guid> ExecuteAsync(
        CreateProductCommand command, 
   CancellationToken ct = default)
    {
        // Create product
        var product = new Product
    {
         Id = Guid.NewGuid(),
          Name = command.Name,
            Price = command.Price,
            Category = command.Category
        };

        await _repository.AddAsync(product, ct);
        
        // Publish event (optional)
  await _eventPublisher.PublishAsync(
      new ProductCreatedEvent(product.Id, product.Name), 
      ct
    );

  // Return the ID
        return product.Id;
    }
}

// Usage
var productId = await _requestum.ExecuteAsync<CreateProductCommand, Guid>(
    new CreateProductCommand 
    { 
        Name = "Laptop", 
        Price = 999.99m, 
     Category = "Electronics" 
    }
);
```

### Commands with Results vs Queries

| Aspect | `ICommand<TResponse>` | `IQuery<TResponse>` |
|--------|----------------------|---------------------|
| **Purpose** | Modify state AND return result | Only read data |
| **State Change** | Yes | No |
| **Return Value** | Related to modification | Retrieved data |
| **Example** | Create user, return ID | Get user by ID |
| **Handler Method** | `Execute()` / `ExecuteAsync()` | `Handle()` / `HandleAsync()` |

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

---

[← Core Concepts](https://github.com/PogovorovDaniil/Requestum/wiki/Core-Concepts) | [Home](https://github.com/PogovorovDaniil/Requestum/wiki/Home) | [Queries →](https://github.com/PogovorovDaniil/Requestum/wiki/Queries)
