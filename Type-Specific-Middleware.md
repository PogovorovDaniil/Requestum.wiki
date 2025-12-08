# Type-Specific Middleware

Learn how to create middleware that only executes for specific request types (commands or queries), enabling fine-grained control over your middleware pipeline.

## 📋 Overview

While general middleware (`IRequestMiddleware<TRequest, TResponse>`) runs for all requests, **type-specific middleware** allows you to create middleware that only executes for:
- **Commands only** - Using `ICommandMiddleware<TCommand, TResponse>`
- **Queries only** - Using `IQueryMiddleware<TQuery, TResponse>`

This enables you to implement cross-cutting concerns that are specific to either command or query execution, without affecting the other.

## 🎯 When to Use Type-Specific Middleware

### Use Command-Specific Middleware For:
- ✅ **Transaction management** - Wrapping commands in database transactions
- ✅ **Audit logging** - Recording who changed what and when
- ✅ **Command validation** - Enforcing business rules before execution
- ✅ **State change notifications** - Triggering side effects after state changes
- ✅ **Authorization** - Ensuring users can perform specific actions

### Use Query-Specific Middleware For:
- ✅ **Caching** - Caching query results to improve performance
- ✅ **Query performance logging** - Tracking slow queries
- ✅ **Read authorization** - Controlling who can access what data
- ✅ **Response shaping** - Transforming query results
- ✅ **Pagination** - Adding pagination metadata

### Use General Middleware For:
- 🔄 **General logging** - Logging all requests
- 🔄 **Exception handling** - Catching errors for all operations
- 🔄 **Metrics collection** - Tracking all request performance
- 🔄 **Request correlation** - Adding correlation IDs to all requests

## 🔧 Command-Specific Middleware

### Synchronous Command Middleware

Middleware that only runs for synchronous commands:

```csharp
using Requestum.Contract;

/// <summary>
/// Middleware that adds transaction support for all commands.
/// </summary>
public class TransactionMiddleware<TCommand, TResponse> : ICommandMiddleware<TCommand, TResponse>
    where TCommand : ICommand<TResponse>
{
    private readonly IDbContext _dbContext;
    private readonly ILogger<TransactionMiddleware<TCommand, TResponse>> _logger;
    
    public TransactionMiddleware(
        IDbContext dbContext,
        ILogger<TransactionMiddleware<TCommand, TResponse>> logger)
    {
        _dbContext = dbContext;
        _logger = logger;
    }
    
    public TResponse Invoke(TCommand request, RequestNextDelegate<TCommand, TResponse> next)
    {
        _logger.LogInformation("Starting transaction for command: {CommandType}", typeof(TCommand).Name);
  
        using var transaction = _dbContext.BeginTransaction();
        
        try
        {
            var response = next.Invoke(request);
     
            transaction.Commit();
            _logger.LogInformation("Transaction committed for command: {CommandType}", typeof(TCommand).Name);

            return response;
        }
        catch (Exception ex)
        {
            transaction.Rollback();
            _logger.LogError(ex, "Transaction rolled back for command: {CommandType}", typeof(TCommand).Name);
            throw;
        }
    }
}
```

### Asynchronous Command Middleware

Middleware for asynchronous commands:

```csharp
/// <summary>
/// Middleware that logs all command executions with timing information.
/// </summary>
public class CommandAuditMiddleware<TCommand, TResponse> : IAsyncCommandMiddleware<TCommand, TResponse>
    where TCommand : ICommand<TResponse>
{
    private readonly IAuditService _auditService;
    private readonly ICurrentUserService _currentUser;
    private readonly ILogger<CommandAuditMiddleware<TCommand, TResponse>> _logger;
    
    public CommandAuditMiddleware(
        IAuditService auditService,
        ICurrentUserService currentUser,
        ILogger<CommandAuditMiddleware<TCommand, TResponse>> logger)
    {
        _auditService = auditService;
        _currentUser = currentUser;
        _logger = logger;
    }
    
    public async Task<TResponse> InvokeAsync(
        TCommand request,
        AsyncRequestNextDelegate<TCommand, TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var stopwatch = Stopwatch.StartNew();
        var commandType = typeof(TCommand).Name;
        var userId = _currentUser.GetUserId();
        
        _logger.LogInformation(
            "User {UserId} executing command: {CommandType}",
            userId,
            commandType);
     
        try
        {
            var response = await next.InvokeAsync(request);
            
            stopwatch.Stop();
            
            await _auditService.LogCommandExecutionAsync(new AuditLog
            {
                UserId = userId,
                CommandType = commandType,
                CommandData = JsonSerializer.Serialize(request),
                ExecutionTime = stopwatch.Elapsed,
                Success = true,
                Timestamp = DateTime.UtcNow
            }, cancellationToken);
     
            return response;
        }
        catch (Exception ex)
        {
            stopwatch.Stop();
            
            await _auditService.LogCommandExecutionAsync(new AuditLog
            {
                UserId = userId,
                CommandType = commandType,
                CommandData = JsonSerializer.Serialize(request),
                ExecutionTime = stopwatch.Elapsed,
                Success = false,
                Error = ex.Message,
                Timestamp = DateTime.UtcNow
            }, cancellationToken);
       
            throw;
        }
    }
}
```

### Command Validation Middleware

```csharp
/// <summary>
/// Middleware that validates commands using FluentValidation.
/// </summary>
public class CommandValidationMiddleware<TCommand, TResponse> : IAsyncCommandMiddleware<TCommand, TResponse>
    where TCommand : ICommand<TResponse>
{
    private readonly IValidator<TCommand>? _validator;
    private readonly ILogger<CommandValidationMiddleware<TCommand, TResponse>> _logger;
    
    public CommandValidationMiddleware(
        IServiceProvider serviceProvider,
        ILogger<CommandValidationMiddleware<TCommand, TResponse>> logger)
    {
        _validator = serviceProvider.GetService<IValidator<TCommand>>();
        _logger = logger;
    }
    
    public async Task<TResponse> InvokeAsync(
        TCommand request,
        AsyncRequestNextDelegate<TCommand, TResponse> next,
        CancellationToken cancellationToken = default)
    {
        if (_validator != null)
        {
            _logger.LogDebug("Validating command: {CommandType}", typeof(TCommand).Name);
    
            var validationResult = await _validator.ValidateAsync(request, cancellationToken);
       
            if (!validationResult.IsValid)
            {
                var errors = string.Join(", ", validationResult.Errors.Select(e => e.ErrorMessage));
                _logger.LogWarning(
                    "Validation failed for command {CommandType}: {Errors}",
                    typeof(TCommand).Name,
                    errors);
     
                throw new ValidationException(validationResult.Errors);
            }
        }
        
        return await next.InvokeAsync(request);
    }
}
```

## 🔍 Query-Specific Middleware

### Synchronous Query Middleware

Middleware that only runs for synchronous queries:

```csharp
/// <summary>
/// Middleware that caches query results in memory.
/// </summary>
public class QueryCacheMiddleware<TQuery, TResponse> : IQueryMiddleware<TQuery, TResponse>
    where TQuery : IQuery<TResponse>
{
private readonly IMemoryCache _cache;
    private readonly ILogger<QueryCacheMiddleware<TQuery, TResponse>> _logger;
    
    public QueryCacheMiddleware(
        IMemoryCache cache,
        ILogger<QueryCacheMiddleware<TQuery, TResponse>> logger)
    {
        _cache = cache;
        _logger = logger;
    }
    
    public TResponse Invoke(TQuery request, RequestNextDelegate<TQuery, TResponse> next)
    {
        var cacheKey = GenerateCacheKey(request);
        
        if (_cache.TryGetValue(cacheKey, out TResponse? cachedResponse))
        {
            _logger.LogDebug("Cache hit for query: {QueryType}", typeof(TQuery).Name);
            return cachedResponse!;
        }
        
        _logger.LogDebug("Cache miss for query: {QueryType}", typeof(TQuery).Name);
        
        var response = next.Invoke(request);
        
        _cache.Set(cacheKey, response, TimeSpan.FromMinutes(5));
        
        return response;
    }
    
    private static string GenerateCacheKey(TQuery query)
    {
        var queryType = typeof(TQuery).Name;
        var queryData = JsonSerializer.Serialize(query);
        var hash = Convert.ToBase64String(
        System.Security.Cryptography.SHA256.HashData(
            Encoding.UTF8.GetBytes(queryData)));
        
        return $"{queryType}:{hash}";
    }
}
```

### Asynchronous Query Middleware

Middleware for asynchronous queries:

```csharp
/// <summary>
/// Middleware that logs slow queries for performance monitoring.
/// </summary>
public class SlowQueryLoggingMiddleware<TQuery, TResponse> : IAsyncQueryMiddleware<TQuery, TResponse>
    where TQuery : IQuery<TResponse>
{
    private readonly ILogger<SlowQueryLoggingMiddleware<TQuery, TResponse>> _logger;
    private readonly IMetricsService _metrics;
    private readonly TimeSpan _slowQueryThreshold;
    
    public SlowQueryLoggingMiddleware(
        ILogger<SlowQueryLoggingMiddleware<TQuery, TResponse>> logger,
        IMetricsService metrics,
        IConfiguration configuration)
    {
        _logger = logger;
        _metrics = metrics;
        _slowQueryThreshold = TimeSpan.FromMilliseconds(
            configuration.GetValue<int>("SlowQueryThresholdMs", 1000));
    }
    
    public async Task<TResponse> InvokeAsync(
        TQuery request,
        AsyncRequestNextDelegate<TQuery, TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var stopwatch = Stopwatch.StartNew();
     
        try
        {
            var response = await next.InvokeAsync(request);
            
            stopwatch.Stop();
            
            if (stopwatch.Elapsed > _slowQueryThreshold)
            {
                _logger.LogWarning(
                    "Slow query detected: {QueryType} took {ElapsedMs}ms (threshold: {ThresholdMs}ms). Query: {Query}",
                    typeof(TQuery).Name,
                    stopwatch.ElapsedMilliseconds,
                    _slowQueryThreshold.TotalMilliseconds,
                    JsonSerializer.Serialize(request));
       
                await _metrics.RecordSlowQueryAsync(
                    typeof(TQuery).Name,
                    stopwatch.Elapsed,
                    cancellationToken);
            }
          
            return response;
        }
        finally
        {
            await _metrics.RecordQueryExecutionTimeAsync(
                typeof(TQuery).Name,
                stopwatch.Elapsed,
                cancellationToken);
        }
    }
}
```

### Query Authorization Middleware

```csharp
/// <summary>
/// Middleware that enforces read authorization for queries.
/// </summary>
public class QueryAuthorizationMiddleware<TQuery, TResponse> : IAsyncQueryMiddleware<TQuery, TResponse>
    where TQuery : IQuery<TResponse>
{
    private readonly IAuthorizationService _authorizationService;
    private readonly ICurrentUserService _currentUser;
    private readonly ILogger<QueryAuthorizationMiddleware<TQuery, TResponse>> _logger;
    
public QueryAuthorizationMiddleware(
   IAuthorizationService authorizationService,
   ICurrentUserService currentUser,
   ILogger<QueryAuthorizationMiddleware<TQuery, TResponse>> logger)
    {
        _authorizationService = authorizationService;
        _currentUser = currentUser;
        _logger = logger;
    }
    
    public async Task<TResponse> InvokeAsync(
        TQuery request,
        AsyncRequestNextDelegate<TQuery, TResponse> next,
        CancellationToken cancellationToken = default)
    {
        var user = _currentUser.GetUser();
        var queryType = typeof(TQuery).Name;
        
        var isAuthorized = await _authorizationService.CanExecuteQueryAsync(
            user,
            queryType,
            request,
            cancellationToken);
   
        if (!isAuthorized)
        {
            _logger.LogWarning(
                "User {UserId} is not authorized to execute query: {QueryType}",
                user.Id,
                queryType);
   
            throw new UnauthorizedAccessException(
                $"User is not authorized to execute {queryType}");
        }
        
        _logger.LogDebug(
            "User {UserId} authorized to execute query: {QueryType}",
            user.Id,
            queryType);
        
        return await next.InvokeAsync(request);
    }
}
```

## 🔄 Combining Type-Specific and General Middleware

You can combine both type-specific and general middleware in your pipeline. The order of registration matters:

```csharp
services.AddRequestum(cfg =>
{
    cfg.RegisterHandlers(typeof(Program).Assembly);
    
    // General middleware (runs for ALL requests)
    cfg.RegisterMiddleware(typeof(ExceptionHandlingMiddleware<,>));
    cfg.RegisterMiddleware(typeof(CorrelationIdMiddleware<,>));
    
    // Command-specific middleware (runs ONLY for commands)
    cfg.RegisterMiddleware(typeof(TransactionMiddleware<,>));
    cfg.RegisterMiddleware(typeof(CommandAuditMiddleware<,>));
    cfg.RegisterMiddleware(typeof(CommandValidationMiddleware<,>));
    
    // Query-specific middleware (runs ONLY for queries)
    cfg.RegisterMiddleware(typeof(QueryCacheMiddleware<,>));
    cfg.RegisterMiddleware(typeof(SlowQueryLoggingMiddleware<,>));
    cfg.RegisterMiddleware(typeof(QueryAuthorizationMiddleware<,>));
});
```

### Execution Flow Example

For a **command** execution:
```
Request
  ↓
ExceptionHandlingMiddleware (general)
  ↓
CorrelationIdMiddleware (general)
  ↓
TransactionMiddleware (command-specific)
  ↓
CommandAuditMiddleware (command-specific)
  ↓
CommandValidationMiddleware (command-specific)
  ↓
Command Handler
```

For a **query** execution:
```
Request
  ↓
ExceptionHandlingMiddleware (general)
  ↓
CorrelationIdMiddleware (general)
  ↓
QueryCacheMiddleware (query-specific)
  ↓
SlowQueryLoggingMiddleware (query-specific)
  ↓
QueryAuthorizationMiddleware (query-specific)
  ↓
Query Handler
```

## 🎨 Real-World Examples

### Example 1: Command with Transaction and Audit

```csharp
// Command
public record UpdateProductPriceCommand : ICommand
{
    public int ProductId { get; init; }
    public decimal NewPrice { get; init; }
}

// Handler
public class UpdateProductPriceHandler : IAsyncCommandHandler<UpdateProductPriceCommand>
{
    private readonly IProductRepository _repository;
    
    public UpdateProductPriceHandler(IProductRepository repository)
    {
        _repository = repository;
    }
    
    public async Task ExecuteAsync(
        UpdateProductPriceCommand command,
        CancellationToken cancellationToken = default)
    {
        var product = await _repository.GetByIdAsync(command.ProductId, cancellationToken);
        
        if (product == null)
            throw new NotFoundException($"Product {command.ProductId} not found");
   
        product.UpdatePrice(command.NewPrice);
        
        await _repository.UpdateAsync(product, cancellationToken);
    }
}

// Execution flow:
// 1. TransactionMiddleware - Starts database transaction
// 2. CommandAuditMiddleware - Logs who is updating the price
// 3. CommandValidationMiddleware - Validates the new price is positive
// 4. UpdateProductPriceHandler - Updates the product
// 5. TransactionMiddleware - Commits transaction
// 6. CommandAuditMiddleware - Records successful execution
```

### Example 2: Query with Caching and Performance Monitoring

```csharp
// Query
public record GetProductsByCategory : IQuery<List<ProductDto>>
{
    public string Category { get; init; } = "";
}

// Response
public record ProductDto
{
    public int Id { get; init; }
    public string Name { get; init; } = "";
    public decimal Price { get; init; }
}

// Handler
public class GetProductsByCategoryHandler : IAsyncQueryHandler<GetProductsByCategory, List<ProductDto>>
{
    private readonly IProductRepository _repository;
    
    public GetProductsByCategoryHandler(IProductRepository repository)
    {
        _repository = repository;
    }
    
    public async Task<List<ProductDto>> HandleAsync(
        GetProductsByCategory query,
        CancellationToken cancellationToken = default)
    {
        var products = await _repository.GetByCategoryAsync(query.Category, cancellationToken);
  
        return products.Select(p => new ProductDto
        {
            Id = p.Id,
            Name = p.Name,
            Price = p.Price
        }).ToList();
    }
}

// Execution flow:
// 1. QueryCacheMiddleware - Checks cache for results
// 2. (if cache miss) SlowQueryLoggingMiddleware - Starts timer
// 3. QueryAuthorizationMiddleware - Verifies user can access this category
// 4. GetProductsByCategoryHandler - Fetches products from database
// 5. SlowQueryLoggingMiddleware - Logs if query was slow
// 6. QueryCacheMiddleware - Caches the results
```

## 📊 Performance Considerations

### Type-Specific Middleware Benefits

1. **Reduced Overhead** - Command middleware doesn't run for queries and vice versa
2. **Clearer Intent** - Middleware purpose is explicit in the interface
3. **Better Performance** - Fewer middleware invocations per request
4. **Easier Debugging** - Smaller, focused middleware pipelines

### Performance Comparison

```csharp
// ❌ General middleware for everything (inefficient)
public class TransactionMiddleware<TRequest, TResponse> : IAsyncRequestMiddleware<TRequest, TResponse>
{
    public async Task<TResponse> InvokeAsync(...)
    {
        if (request is ICommand) // Runtime check needed
        {
            // Start transaction
        }
        
        var response = await next.InvokeAsync(request);
        
        if (request is ICommand) // Runtime check needed
        {
            // Commit transaction
        }
        
        return response;
    }
}

// ✅ Command-specific middleware (efficient)
public class TransactionMiddleware<TCommand, TResponse> : IAsyncCommandMiddleware<TCommand, TResponse>
    where TCommand : ICommand<TResponse>
{
    public async Task<TResponse> InvokeAsync(...) // Only runs for commands
    {
        // Start transaction
        var response = await next.InvokeAsync(request);
        // Commit transaction
        return response;
    }
}
```

## ⚠️ Common Pitfalls

### Pitfall 1: Mixing Concerns

```csharp
// ❌ Bad - Command middleware doing query-specific work
public class BadMiddleware<TCommand, TResponse> : IAsyncCommandMiddleware<TCommand, TResponse>
    where TCommand : ICommand<TResponse>
{
    public async Task<TResponse> InvokeAsync(...)
    {
        // Don't cache command results!
        var cacheKey = GetCacheKey(request);
        if (_cache.TryGetValue(cacheKey, out TResponse? cached))
            return cached!;
        
        var response = await next.InvokeAsync(request);
        _cache.Set(cacheKey, response); // ❌ Wrong
        return response;
    }
}

// ✅ Good - Use query middleware for caching
public class QueryCacheMiddleware<TQuery, TResponse> : IAsyncQueryMiddleware<TQuery, TResponse>
    where TQuery : IQuery<TResponse>
{
    // ✅ Correct - Caching queries makes sense
}
```

### Pitfall 2: Not Considering Void Returns

```csharp
// ⚠️ Be careful with void commands (ICommand without TResponse)
public record DeleteUserCommand(int UserId) : ICommand; // No return value

// This middleware needs to work with Unit or void
public class CommandAuditMiddleware<TCommand, TResponse> : IAsyncCommandMiddleware<TCommand, TResponse>
    where TCommand : ICommand<TResponse>
{
    public async Task<TResponse> InvokeAsync(...)
    {
        // Handle both cases: commands with and without return values
        var response = await next.InvokeAsync(request);
        
        // For void commands, TResponse will be a special type (Unit)
        // so your audit log should handle this
        
        return response;
    }
}
```

### Pitfall 3: Forgetting to Call Next

```csharp
// ❌ Bad - Forgot to call next.InvokeAsync
public class BadMiddleware<TQuery, TResponse> : IAsyncQueryMiddleware<TQuery, TResponse>
    where TQuery : IQuery<TResponse>
{
    public async Task<TResponse> InvokeAsync(...)
    {
        if (!IsAuthorized())
            throw new UnauthorizedAccessException();
        
        // ❌ Missing next.InvokeAsync(request)!
        return default!; // This will not execute the handler!
    }
}

// ✅ Good - Always call next
public class GoodMiddleware<TQuery, TResponse> : IAsyncQueryMiddleware<TQuery, TResponse>
  where TQuery : IQuery<TResponse>
{
    public async Task<TResponse> InvokeAsync(...)
    {
        if (!IsAuthorized())
            throw new UnauthorizedAccessException();
        
        return await next.InvokeAsync(request); // ✅ Correct
    }
}
```

## 🎯 Best Practices

1. **Use Type-Specific Middleware When Possible**
   - More explicit and easier to understand
   - Better performance (no runtime type checks)
   - Clearer separation of concerns

2. **Keep Middleware Focused**
   - One middleware should do one thing
   - Don't mix transaction management with logging

3. **Order Matters**
   - Exception handling should be first
   - Transactions should wrap the entire operation
   - Validation should happen before expensive operations

4. **Consider Async vs Sync**
   - Use sync middleware for in-memory operations
   - Use async middleware for I/O operations

5. **Test Your Middleware**
   - Unit test middleware in isolation
   - Integration test the complete pipeline

## 🎓 Next Steps

- [Middleware Pipeline](https://github.com/PogovorovDaniil/Requestum/wiki/Middleware-Pipeline) - Understanding the complete pipeline
- [Dependency Injection](https://github.com/PogovorovDaniil/Requestum/wiki/Dependency-Injection) - Advanced registration patterns
- [Commands](https://github.com/PogovorovDaniil/Requestum/wiki/Commands) - Deep dive into commands
- [Queries](https://github.com/PogovorovDaniil/Requestum/wiki/Queries) - Deep dive into queries

---

[Home](https://github.com/PogovorovDaniil/Requestum/wiki/Home) | [Request Tags →](https://github.com/PogovorovDaniil/Requestum/wiki/Request-Tags)
