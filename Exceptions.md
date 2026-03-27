# Exceptions Module -- Internal / Contributor Documentation

## Repository Layout

```
src/LSCore.Exceptions/
  LSCore.Exceptions/                          # Core exception classes (no ASP.NET dependency)
    LSCoreBadRequestException.cs
    LSCoreForbiddenException.cs
    LSCoreInternalException.cs
    LSCoreNotFoundException.cs
    LSCoreUnauthenticatedException.cs
    LSCore.Exceptions.csproj
  LSCore.Exceptions.DependencyInjection/      # ASP.NET Core middleware + registration
    Extensions.cs
    LSCoreExceptionsHandleMiddleware.cs
    LSCore.Exceptions.DependencyInjection.csproj
```

The two projects are intentionally separate so that code that only needs to _throw_ exceptions (e.g., domain or application layers) can reference `LSCore.Exceptions` without pulling in ASP.NET Core. The DI package adds the middleware and depends on the core package via a `<ProjectReference>`.

## Exception Classes

Every exception follows an identical pattern:

```csharp
namespace LSCore.Exceptions;

public class LSCore<Name>Exception : Exception
{
    public LSCore<Name>Exception()
        : base() { }

    public LSCore<Name>Exception(string message)
        : base(message) { }
}
```

There are no additional properties, no inner-exception constructors, and no custom serialization. The type itself carries all the semantic meaning; the middleware uses pattern matching on the type to decide the HTTP status code.

## Middleware Internals

### Class: `LSCoreExceptionsHandleMiddleware`

The middleware uses primary constructor injection to receive `RequestDelegate next` and `ILogger<LSCoreExceptionsHandleMiddleware> logger`.

```csharp
public class LSCoreExceptionsHandleMiddleware(
    RequestDelegate next,
    ILogger<LSCoreExceptionsHandleMiddleware> logger
)
```

### Request Flow

```
Incoming Request
      |
      v
  Invoke(HttpContext)
      |
      |--- try: await next(context)
      |         (downstream pipeline runs normally)
      |
      |--- catch(Exception ex): HandleExceptionAsync(context, ex)
                |
                v
          switch (exception)
          {
              LSCoreForbiddenException    -> 403
              LSCoreUnauthenticatedException -> 401
              LSCoreBadRequestException   -> 400 + write message body
              LSCoreNotFoundException     -> 404
              default                     -> log + 500
          }
```

### `HandleExceptionAsync` Implementation

```csharp
private async Task HandleExceptionAsync(HttpContext context, Exception exception)
{
    switch (exception)
    {
        case LSCoreForbiddenException:
            context.Response.StatusCode = (int)HttpStatusCode.Forbidden;
            break;

        case LSCoreUnauthenticatedException:
            context.Response.StatusCode = (int)HttpStatusCode.Unauthorized;
            break;

        case LSCoreBadRequestException:
            context.Response.StatusCode = 400;
            await context.Response.WriteAsync(exception.Message);
            break;

        case LSCoreNotFoundException:
            context.Response.StatusCode = (int)HttpStatusCode.NotFound;
            break;

        default:
            logger.LogError(exception, exception.Message);
            context.Response.StatusCode = (int)HttpStatusCode.InternalServerError;
            break;
    }
}
```

Key observations:

- `LSCoreBadRequestException` is the only case that writes a body (`exception.Message`). All other cases set the status code only.
- `LSCoreInternalException` is _not_ matched explicitly. It falls through to the `default` branch, which means it is treated identically to any other unrecognized exception: the error is logged and a 500 is returned. This is intentional -- there is no reason to distinguish it from a truly unexpected exception at the HTTP layer.
- Logging only happens in the `default` branch. Known LSCore exceptions (400, 401, 403, 404) are considered expected control-flow signals and are not logged.

### Registration

`Extensions.cs` provides a single extension method on `WebApplication`:

```csharp
public static void UseLSCoreExceptionsHandler(this WebApplication app)
{
    app.UseMiddleware<LSCoreExceptionsHandleMiddleware>();
}
```

No service registration is needed -- ASP.NET Core resolves the `RequestDelegate` and `ILogger` automatically when the middleware is activated.

## Response Format

There is no structured JSON envelope. The response is minimal:

| Exception | Status Code | Response Body |
|---|---|---|
| `LSCoreBadRequestException` | 400 | Plain-text `exception.Message` |
| `LSCoreUnauthenticatedException` | 401 | Empty |
| `LSCoreForbiddenException` | 403 | Empty |
| `LSCoreNotFoundException` | 404 | Empty |
| `LSCoreInternalException` / any other | 500 | Empty |

The `Content-Type` header is not explicitly set by the middleware. When `WriteAsync` is used (BadRequest case), ASP.NET Core defaults to `text/plain`.

## How to Add a New Exception Type

1. **Create the exception class** in `LSCore.Exceptions/`:

```csharp
namespace LSCore.Exceptions;

public class LSCoreConflictException : Exception
{
    public LSCoreConflictException()
        : base() { }

    public LSCoreConflictException(string message)
        : base(message) { }
}
```

2. **Add a case** to the `switch` in `LSCoreExceptionsHandleMiddleware.HandleExceptionAsync`:

```csharp
case LSCoreConflictException:
    context.Response.StatusCode = (int)HttpStatusCode.Conflict;
    break;
```

Place the new case before the `default` branch. If the exception's message should be returned to the client (like `LSCoreBadRequestException`), add an `await context.Response.WriteAsync(exception.Message);` call.

3. **Bump the version** in both `.csproj` files to keep the packages in sync.

## Design Decisions

**Why no inner-exception constructor?**
The exceptions are used as lightweight control-flow signals. Callers who need to wrap a lower-level exception can still set `InnerException` through other means, but the common case is simply `throw new LSCoreBadRequestException("message")`.

**Why no JSON response body?**
The module is intentionally minimal. Projects that need a structured error envelope can layer their own middleware on top or replace the handler. Keeping the response format simple avoids coupling to a specific DTO contract.

**Why is `LSCoreInternalException` not matched explicitly?**
All truly unexpected exceptions should behave the same way (log + 500). Adding an explicit case for `LSCoreInternalException` would not change behavior but would add a maintenance obligation. The `default` branch already covers it.

**Why are known exceptions not logged?**
Exceptions like 400 and 404 represent normal, expected outcomes (bad input, missing resources). Logging them at `Error` level would create noise. Only unknown/unexpected exceptions (the `default` branch) are logged, since those indicate a genuine problem that needs investigation.

**Why split into two packages?**
Domain and application layers should be able to throw LSCore exceptions without depending on ASP.NET Core. The `LSCore.Exceptions` package has zero framework dependencies beyond `net9.0`. The `LSCore.Exceptions.DependencyInjection` package depends on `Microsoft.AspNetCore.App` and is only needed by the host/startup project.
