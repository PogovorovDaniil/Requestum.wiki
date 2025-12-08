# Resilience Policies: Retry and Timeout

Requestum provides built-in support for resilience policies through attributes that can be applied to handlers. These policies help make your application more robust by automatically handling transient failures and preventing long-running operations.

## 📚 Overview

Requestum offers two declarative resilience policies:

- **`[Retry]`** - Automatically retry failed operations
- **`[Timeout]`** - Set maximum execution time for handlers

These policies are implemented as attributes and are automatically applied during handler registration.

## 🔄 Retry Policy

The `[Retry]` attribute allows you to automatically retry a handler if it throws an exception. This is useful for handling transient failures like temporary network issues or database connection timeouts.

### Basic Usage

```csharp
using Requestum.Contract;
using Requestum.Policy;

public record ProcessPaymentCommand(decimal Amount) : ICommand;

[Retry(3)] // Retry up to 3 times on failure
public class ProcessPaymentHandler : IAsyncCommandHandler<ProcessPaymentCommand>
{
    private readonly IPaymentGateway _gateway;
    
    public ProcessPaymentHandler(IPaymentGateway gateway) => _gateway = gateway;
    
    public async Task ExecuteAsync(ProcessPaymentCommand command, CancellationToken ct = default)
    {
        // This will be retried up to 3 times if it throws an exception
        await _gateway.ProcessAsync(command.Amount, ct);
    }
}
```

### How It Works

- The handler will be attempted up to the specified number of times
- If all attempts fail, an `AggregateException` containing all exceptions is thrown
- Each retry attempt receives the same request instance
- The retry count includes the initial attempt

### Example with Queries

```csharp
public record GetWeatherQuery(string City) : IQuery<WeatherData>;
public record WeatherData(double Temperature, string Condition);

[Retry(5)] // Retry up to 5 times for external API calls
public class GetWeatherHandler : IAsyncQueryHandler<GetWeatherQuery, WeatherData>
{
    private readonly IWeatherApiClient _client;
    
    public GetWeatherHandler(IWeatherApiClient client) => _client = client;
    
    public async Task<WeatherData> HandleAsync(GetWeatherQuery query, CancellationToken ct = default)
    {
        // External API call - may have transient failures
        return await _client.GetWeatherAsync(query.City, ct);
    }
}
```

### Exception Handling

When all retry attempts are exhausted, the exception behavior is:

```csharp
try
{
    await requestum.ExecuteAsync(new ProcessPaymentCommand(100));
}
catch (AggregateException ex)
{
    // ex.InnerExceptions contains all exceptions from all retry attempts
    foreach (var innerEx in ex.InnerExceptions)
    {
        _logger.LogError(innerEx, "Retry attempt failed");
    }
}
```

## ⏱️ Timeout Policy

The `[Timeout]` attribute sets a maximum execution time for a handler. If the handler takes longer than the specified timeout, a `TimeoutException` is thrown.

### Basic Usage

```csharp
using Requestum.Contract;
using Requestum.Policy;

public record GenerateReportCommand(int ReportId) : ICommand;

[Timeout(5_000)] // Timeout after 5 seconds (5000 milliseconds)
public class GenerateReportHandler : IAsyncCommandHandler<GenerateReportCommand>
{
    private readonly IReportGenerator _generator;
    
    public GenerateReportHandler(IReportGenerator generator) => _generator = generator;
    
    public async Task ExecuteAsync(GenerateReportCommand command, CancellationToken ct = default)
    {
        // This will throw TimeoutException if it takes longer than 5 seconds
        await _generator.GenerateAsync(command.ReportId, ct);
    }
}
```

### How It Works

- The timeout value is specified in **milliseconds**
- A linked `CancellationToken` is created that combines:
  - The original `CancellationToken` from the caller
  - A timeout-based `CancellationToken` that triggers after the specified duration
- If the timeout is reached, a `TimeoutException` is thrown
- The operation is properly cancelled using the cancellation token

### Example with Queries

```csharp
public record SearchProductsQuery(string SearchTerm) : IQuery<List<Product>>;

[Timeout(3_000)] // Timeout after 3 seconds
public class SearchProductsHandler : IAsyncQueryHandler<SearchProductsQuery, List<Product>>
{
    private readonly IProductRepository _repository;
    
    public SearchProductsHandler(IProductRepository repository) => _repository = repository;
    
    public async Task<List<Product>> HandleAsync(SearchProductsQuery query, CancellationToken ct = default)
    {
        // Search operation must complete within 3 seconds
        return await _repository.SearchAsync(query.SearchTerm, ct);
    }
}
```

### Timeout Exception Handling

```csharp
try
{
    await requestum.ExecuteAsync(new GenerateReportCommand(123));
}
catch (TimeoutException)
{
    _logger.LogWarning("Report generation timed out");
    // Handle timeout scenario
}
```

## 🔗 Combining Retry and Timeout

You can combine both policies on the same handler for maximum resilience:

```csharp
public record FetchDataFromApiCommand(string Endpoint) : ICommand<ApiResponse>;
public record ApiResponse(string Data);

[Retry(3)]        // Retry up to 3 times
[Timeout(2_000)]  // Each attempt times out after 2 seconds
public class FetchDataHandler : IAsyncCommandHandler<FetchDataFromApiCommand, ApiResponse>
{
    private readonly HttpClient _httpClient;
    
    public FetchDataHandler(HttpClient httpClient) => _httpClient = httpClient;
    
    public async Task<ApiResponse> ExecuteAsync(FetchDataFromApiCommand command, CancellationToken ct = default)
    {
        var response = await _httpClient.GetStringAsync(command.Endpoint, ct);
        return new ApiResponse(response);
    }
}
```

### Execution Flow

When both policies are applied:

1. **Timeout** wraps the entire handler execution
2. **Retry** logic handles failures (including timeout exceptions)
3. Each retry attempt gets the full timeout duration

Example timeline:
```
Attempt 1: Start → Timeout after 2s → TimeoutException
Attempt 2: Start → Timeout after 2s → TimeoutException  
Attempt 3: Start → Success after 1s → Returns result
```

If all attempts time out or fail:
```
Attempt 1: Start → Timeout after 2s → TimeoutException
Attempt 2: Start → Timeout after 2s → TimeoutException
Attempt 3: Start → Timeout after 2s → TimeoutException
→ Throws AggregateException with 3 TimeoutExceptions
```

## 🔧 Registration

Policies are automatically registered when you call `AutoRegisterRequestumPolicies()`:

```csharp
using Microsoft.Extensions.DependencyInjection;
using Requestum;

var services = new ServiceCollection();

services.AddRequestum(cfg =>
{
    cfg.RegisterHandler<ProcessPaymentHandler>();
    cfg.RegisterHandler<GetWeatherHandler>();
    cfg.RegisterHandler<GenerateReportHandler>();
});

var provider = services.BuildServiceProvider();

// This scans all registered handlers and applies [Retry] and [Timeout] attributes
provider.AutoRegisterRequestumPolicies();

var requestum = provider.GetRequiredService<IRequestum>();
```

### Manual Registration

You can also register policies manually:

```csharp
var requestum = provider.GetRequiredService<IRequestum>();

// Add retry policy
requestum.AddHandlerRetry(typeof(ProcessPaymentHandler), retryCount: 3);

// Add timeout policy
requestum.AddHandlerTimeout(typeof(GenerateReportHandler), TimeSpan.FromSeconds(5));
```

## 💡 Best Practices

### 1. Use Retry for Transient Failures

```csharp
// ✅ Good - External service calls with potential transient failures
[Retry(3)]
public class CallExternalApiHandler : IAsyncCommandHandler<CallApiCommand>
{
    public async Task ExecuteAsync(CallApiCommand command, CancellationToken ct = default)
    {
        await _apiClient.CallAsync(ct); // Network might be temporarily down
    }
}

// ❌ Bad - Don't retry validation failures
[Retry(3)]
public class ValidateUserInputHandler : IAsyncCommandHandler<ValidateInputCommand>
{
    public async Task ExecuteAsync(ValidateInputCommand command, CancellationToken ct = default)
    {
        if (string.IsNullOrEmpty(command.Email))
            throw new ValidationException(); // Will retry unnecessarily!
    }
}
```

### 2. Set Appropriate Timeout Values

```csharp
// ✅ Good - Timeout matches expected operation duration
[Timeout(10_000)] // Database queries typically take < 10 seconds
public class ComplexQueryHandler : IAsyncQueryHandler<ComplexQuery, Result>
{
    // Complex database query
}

// ❌ Bad - Timeout too short for the operation
[Timeout(100)] // 100ms is too short for a database query
public class DatabaseQueryHandler : IAsyncQueryHandler<Query, Result>
{
    // Will almost always timeout!
}
```

### 3. Consider Total Execution Time

```csharp
// ⚠️ Be aware: Retry + Timeout = Multiple timeout windows
[Retry(3)]
[Timeout(5_000)]
public class SlowOperationHandler : IAsyncCommandHandler<SlowCommand>
{
    // Total possible execution time: 3 attempts × 5 seconds = 15 seconds
    // Make sure your calling code can handle this!
}
```

### 4. Use Retry Counts Wisely

```csharp
// ✅ Good - Reasonable retry count for transient failures
[Retry(3)] // 3 retries is usually sufficient
public class NetworkOperationHandler { }

// ❌ Bad - Too many retries can cause delays
[Retry(100)] // This could take a very long time!
public class QuickOperationHandler { }
```

### 5. Ensure Operations Are Idempotent

```csharp
// ✅ Good - Idempotent operation (safe to retry)
[Retry(3)]
public class GetUserHandler : IAsyncQueryHandler<GetUserQuery, User>
{
    public async Task<User> HandleAsync(GetUserQuery query, CancellationToken ct = default)
    {
        // Reading data - safe to retry multiple times
        return await _repository.GetByIdAsync(query.UserId, ct);
    }
}

// ⚠️ Be careful - Non-idempotent operation
[Retry(3)]
public class ChargeCardHandler : IAsyncCommandHandler<ChargeCardCommand>
{
    public async Task ExecuteAsync(ChargeCardCommand command, CancellationToken ct = default)
    {
        // ⚠️ This might charge the card multiple times!
        // Make sure the payment gateway handles idempotency
        await _paymentGateway.ChargeAsync(command.Amount, ct);
    }
}
```

## ⚙️ Implementation Details

### Retry Implementation

The retry policy wraps the handler execution in a loop:

```csharp
internal readonly struct MiddlewareRetryAsyncDelegate<TRequest, TResponse> 
    : IMiddlewareDelegate<TRequest, TResponse>
{
    private readonly int _retryCount;
    private readonly IMiddlewareDelegate<TRequest, TResponse> _next;
    
    public async Task<TResponse> Invoke(TRequest request, CancellationToken ct = default)
    {
        List<Exception> exceptions = [];
        
        for (int i = 0; i < _retryCount; i++)
        {
            try
            {
                return await _next.Invoke(request, ct);
            }
            catch (Exception ex)
            {
                exceptions.Add(ex);
            }
        }
        
        throw new AggregateException(exceptions.ToArray());
    }
}
```

### Timeout Implementation

The timeout policy uses linked cancellation tokens:

```csharp
internal readonly struct MiddlewareTimeoutAsyncDelegate<TRequest, TResponse> 
    : IMiddlewareDelegate<TRequest, TResponse>
{
    private readonly TimeSpan _timeout;
    private readonly IMiddlewareDelegate<TRequest, TResponse> _next;
    
    public async Task<TResponse> Invoke(TRequest request, CancellationToken ct = default)
    {
        using var timeoutCts = new CancellationTokenSource(_timeout);
        using var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(ct, timeoutCts.Token);
        
        try
        {
            return await _next.Invoke(request, linkedCts.Token);
        }
        catch (OperationCanceledException) when (timeoutCts.IsCancellationRequested)
        {
            throw new TimeoutException();
        }
    }
}
```

## 🎯 Common Scenarios

### Scenario 1: Database Operations with Timeout

```csharp
public record SaveOrderCommand(Order Order) : ICommand;

[Timeout(5_000)] // Database should respond within 5 seconds
public class SaveOrderHandler : IAsyncCommandHandler<SaveOrderCommand>
{
    private readonly IOrderRepository _repository;
    
    public SaveOrderHandler(IOrderRepository repository) => _repository = repository;
    
    public async Task ExecuteAsync(SaveOrderCommand command, CancellationToken ct = default)
    {
        await _repository.SaveAsync(command.Order, ct);
    }
}
```

### Scenario 2: HTTP API Calls with Retry and Timeout

```csharp
public record NotifyWebhookCommand(string Url, object Payload) : ICommand;

[Retry(3)]
[Timeout(10_000)]
public class NotifyWebhookHandler : IAsyncCommandHandler<NotifyWebhookCommand>
{
    private readonly HttpClient _httpClient;
    
    public NotifyWebhookHandler(HttpClient httpClient) => _httpClient = httpClient;
    
    public async Task ExecuteAsync(NotifyWebhookCommand command, CancellationToken ct = default)
    {
        var content = JsonContent.Create(command.Payload);
        var response = await _httpClient.PostAsync(command.Url, content, ct);
        response.EnsureSuccessStatusCode();
    }
}
```

### Scenario 3: Long-Running Background Job

```csharp
public record ProcessLargeFileCommand(string FilePath) : ICommand;

[Timeout(60_000)] // Allow up to 1 minute for processing
public class ProcessLargeFileHandler : IAsyncCommandHandler<ProcessLargeFileCommand>
{
    private readonly IFileProcessor _processor;
    
    public ProcessLargeFileHandler(IFileProcessor processor) => _processor = processor;
    
    public async Task ExecuteAsync(ProcessLargeFileCommand command, CancellationToken ct = default)
    {
        await _processor.ProcessAsync(command.FilePath, ct);
    }
}
```

## ⚠️ Important Notes

1. **Policy `Timeout` Only Work with Async Handlers**
   - `[Timeout]` are designed for async operations
   - This work with `IAsyncCommandHandler`, `IAsyncQueryHandler`, and `IAsyncEventHandler`

2. **Registration Required**
   - Don't forget to call `AutoRegisterRequestumPolicies()` after building the service provider
   - Without this call, the attributes are ignored

3. **Timeout Units**
   - The `[Timeout]` attribute takes **milliseconds** as an integer
   - `[Timeout(5_000)]` = 5 seconds, not 5 milliseconds

4. **Cancellation Token Propagation**
   - Both policies respect and propagate cancellation tokens
   - Your handlers should accept and use the `CancellationToken` parameter

## 🎓 Next Steps

- [Middleware Pipeline](https://github.com/PogovorovDaniil/Requestum/wiki/Middleware-Pipeline) - Understanding how policies integrate with middleware
- [Type-Specific Middleware](https://github.com/PogovorovDaniil/Requestum/wiki/Type-Specific-Middleware) - Building custom resilience middleware
- [Dependency Injection](https://github.com/PogovorovDaniil/Requestum/wiki/Dependency-Injection) - Advanced registration patterns

---

[← Request Tags](https://github.com/PogovorovDaniil/Requestum/wiki/Request-Tags) | [Home](https://github.com/PogovorovDaniil/Requestum/wiki/Home) | [Logging →](https://github.com/PogovorovDaniil/Requestum/wiki/Logging)
