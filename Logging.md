# Logging

Requestum provides **built-in logging middleware** that automatically tracks request execution, performance metrics, and errors. The logging middleware integrates seamlessly with `Microsoft.Extensions.Logging` and requires no custom code to implement.

## 📋 Table of Contents

- [Overview](#-overview)
- [Enabling Logging](#-enabling-logging)
- [What Gets Logged](#-what-gets-logged)
- [Log Output Examples](#-log-output-examples)
- [Performance Tracking](#-performance-tracking)
- [Error Logging](#-error-logging)
- [Configuration](#-configuration)
- [Integration with Logging Providers](#-integration-with-logging-providers)

---

## 🎯 Overview

The built-in logging middleware automatically:
- ✅ **Logs request start** - Records when request processing begins
- ✅ **Logs request completion** - Records successful request execution with elapsed time
- ✅ **Logs errors** - Captures exceptions with full stack traces and elapsed time
- ✅ **Tracks performance** - Measures execution time in milliseconds using `Stopwatch`
- ✅ **Zero configuration** - Works out of the box once enabled

**Key Benefits:**
- 🚀 **High performance** - Uses `Stopwatch` for accurate timing with minimal overhead
- 📊 **Structured logging** - Compatible with structured logging providers (Serilog, NLog, etc.)
- 🎯 **Request type tracking** - Logs the specific command/query being executed
- ⚡ **Async-optimized** - Designed specifically for async request processing

---

## 🔧 Enabling Logging

Enabling the built-in logging middleware is simple - just set the `NeedLogging` property to `true` when configuring Requestum.

### Enable Requestum Logging

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRequestum(cfg =>
{
    cfg.Default(typeof(Program).Assembly);
    
    // Enable built-in logging
    cfg.NeedLogging = true;
});
```

**That's it!** Logging services (`ILogger<IRequestum>`) are automatically available in ASP.NET Core applications.

### Console Applications

For console applications or non-ASP.NET Core scenarios, ensure logging is configured:

```csharp
var services = new ServiceCollection();

// Add logging services
services.AddLogging(config =>
{
    config.AddConsole();
    config.AddDebug();
});

// Configure Requestum with logging
services.AddRequestum(cfg =>
{
    cfg.Default(typeof(Program).Assembly);
    cfg.NeedLogging = true;
});

var serviceProvider = services.BuildServiceProvider();
```

---

## 📝 What Gets Logged

The logging middleware automatically logs three types of events:

### 1. **Request Start** (Information Level)
Logged when request processing begins:
- Request type name
- Timestamp (implicit in log entry)

### 2. **Request Completion** (Information Level)
Logged when request completes successfully:
- Request type name
- Execution time in milliseconds

### 3. **Request Error** (Error Level)
Logged when an exception occurs:
- Request type name
- Exception details and stack trace
- Execution time before failure in milliseconds

---

## 📊 Log Output Examples

### Successful Command Execution

```
info: Requestum.IRequestum[0]
      Handling CreateUserCommand
info: Requestum.IRequestum[0]
      Handled CreateUserCommand in 145 ms
```

### Successful Query Execution

```
info: Requestum.IRequestum[0]
      Handling GetUserQuery
info: Requestum.IRequestum[0]
      Handled GetUserQuery in 23 ms
```

### Failed Request with Exception

```
info: Requestum.IRequestum[0]
      Handling ProcessOrderCommand
fail: Requestum.IRequestum[0]
      Error handling ProcessOrderCommand after 78 ms
      System.InvalidOperationException: Order not found
         at OrderService.ProcessAsync(...) in OrderService.cs:line 42
         at ProcessOrderHandler.ExecuteAsync(...) in ProcessOrderHandler.cs:line 18
```

### With Structured Logging (Serilog)

When using structured logging providers like Serilog, the logs include structured properties:

```json
{
  "Timestamp": "2024-01-15T10:30:45.1234567Z",
  "Level": "Information",
  "MessageTemplate": "Handling {RequestType}",
  "Properties": {
    "RequestType": "CreateUserCommand"
  }
}

{
  "Timestamp": "2024-01-15T10:30:45.2684567Z",
  "Level": "Information",
  "MessageTemplate": "Handled {RequestType} in {Elapsed} ms",
  "Properties": {
    "RequestType": "CreateUserCommand",
    "Elapsed": 145
  }
}
```

---

## ⏱️ Performance Tracking

The logging middleware uses `System.Diagnostics.Stopwatch` for high-precision performance measurement:

```csharp
var sw = Stopwatch.StartNew();

try
{
    logger.LogInformation("Handling {RequestType}", typeof(TRequest).Name);
    
    var response = await next.Invoke(request, cancellationToken);
    
    sw.Stop();
    logger.LogInformation("Handled {RequestType} in {Elapsed} ms",
        typeof(TRequest).Name, sw.ElapsedMilliseconds);
    
    return response;
}
catch (Exception ex)
{
    sw.Stop();
    logger.LogError(ex,
        "Error handling {RequestType} after {Elapsed} ms",
        typeof(TRequest).Name, sw.ElapsedMilliseconds);
    
    throw;
}
```

**Performance Characteristics:**
- 📊 **Millisecond precision** - Tracks execution time to the millisecond
- ⚡ **Low overhead** - `Stopwatch` is highly optimized
- 🔄 **Always measured** - Timing is captured even when exceptions occur

**Use Cases:**
- Identify slow requests
- Monitor performance degradation
- Establish performance baselines
- Debug timeout issues

---

## 🚨 Error Logging

When an exception occurs during request processing, the middleware:

1. **Stops the timer** - Captures elapsed time at point of failure
2. **Logs the exception** - Full exception details with stack trace
3. **Includes context** - Request type and elapsed time
4. **Re-throws** - Exception propagates for proper error handling

**Example Error Log:**

```csharp
public class CreateUserHandler : IAsyncCommandHandler<CreateUserCommand>
{
    public async Task ExecuteAsync(CreateUserCommand command, CancellationToken ct = default)
    {
        if (string.IsNullOrEmpty(command.Email))
            throw new ValidationException("Email is required");
        
        // ...
    }
}
```

**Logged output:**

```
info: Requestum.IRequestum[0]
      Handling CreateUserCommand
fail: Requestum.IRequestum[0]
      Error handling CreateUserCommand after 2 ms
      ValidationException: Email is required
         at CreateUserHandler.ExecuteAsync(...) in CreateUserHandler.cs:line 12
```

---

## ⚙️ Configuration

### Log Level Configuration

Control what gets logged by configuring log levels in `appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Requestum.IRequestum": "Information"
    }
  }
}
```

**Log Level Options:**

| Level | What Gets Logged |
|-------|------------------|
| `Trace` | Everything (very verbose) |
| `Debug` | Debug + Information + Warning + Error + Critical |
| `Information` | Request start/completion + errors (recommended) |
| `Warning` | Warnings + errors + critical |
| `Error` | Only errors and critical |
| `Critical` | Only critical errors |
| `None` | Nothing |

---

## 🔌 Integration with Logging Providers

The built-in logging works seamlessly with all `Microsoft.Extensions.Logging` providers:

### Serilog

```csharp
using Serilog;

var builder = WebApplication.CreateBuilder(args);

builder.Host.UseSerilog((context, configuration) =>
{
    configuration
        .ReadFrom.Configuration(context.Configuration)
        .Enrich.FromLogContext()
        .WriteTo.Console()
        .WriteTo.File("logs/requestum-.log", rollingInterval: RollingInterval.Day);
});

builder.Services.AddRequestum(cfg =>
{
    cfg.Default(typeof(Program).Assembly);
    cfg.NeedLogging = true;
});
```

### Application Insights

```csharp
builder.Services.AddApplicationInsightsTelemetry();

builder.Services.AddRequestum(cfg =>
{
    cfg.Default(typeof(Program).Assembly);
    cfg.NeedLogging = true;
});
```

### NLog

```csharp
builder.Logging.ClearProviders();
builder.Logging.SetMinimumLevel(LogLevel.Information);
builder.Host.UseNLog();

builder.Services.AddRequestum(cfg =>
{
    cfg.Default(typeof(Program).Assembly);
    cfg.NeedLogging = true;
});
```

### Seq

```csharp
using Serilog;

builder.Host.UseSerilog((context, configuration) =>
{
    configuration
        .WriteTo.Seq("http://localhost:5341")
        .Enrich.WithProperty("Application", "MyApp");
});

builder.Services.AddRequestum(cfg =>
{
    cfg.Default(typeof(Program).Assembly);
    cfg.NeedLogging = true;
});
```

---

[← Resilience Policies](https://github.com/PogovorovDaniil/Requestum/wiki/Resilience-Policies) | [Home](https://github.com/PogovorovDaniil/Requestum/wiki/Home)
