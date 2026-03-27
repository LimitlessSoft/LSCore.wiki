# LSCore API Client -- Internal Documentation

This document covers the internal design, implementation details, and contributor guidance for the `LSCore.ApiClient.Rest` and `LSCore.ApiClient.Rest.DependencyInjection` packages.

---

## Project Structure

```
src/LSCore.ApiClient/
  LSCore.ApiClient.Rest/
    LSCoreApiClient.cs                      -- Abstract base class
    ILSCoreApiClientRestConfiguration.cs    -- Configuration interface
    LSCoreApiClientRestConfiguration.cs     -- Generic configuration implementation
    HttpClientExtensions.cs                 -- Extension methods for HttpClient
    LSCore.ApiClient.Rest.csproj

  LSCore.ApiClient.Rest.DependencyInjection/
    WebApplicationBuilderExtensions.cs      -- DI registration extension
    LSCore.ApiClient.Rest.DependencyInjection.csproj
```

---

## How Requests Are Built and Sent

### HttpClient Lifecycle

`LSCoreApiClient` creates a new `HttpClient` instance directly in the field initializer:

```csharp
protected readonly HttpClient _httpClient = new();
```

The constructor then configures it:

```csharp
public LSCoreApiClient(ILSCoreApiClientRestConfiguration configuration)
{
    _httpClient.BaseAddress = new Uri(configuration.BaseUrl);
    if (!string.IsNullOrWhiteSpace(configuration.LSCoreApiKey))
        _httpClient.DefaultRequestHeaders.Add(
            LSCoreAuthKeyHeaders.KeyCustomHeader,
            configuration.LSCoreApiKey
        );
}
```

Key points:

- `BaseAddress` is set once from `configuration.BaseUrl`. All relative URIs used in subsequent requests resolve against this base.
- The API key header (`X-LS-Key`) is added to `DefaultRequestHeaders`, so it is sent with every request automatically. The header name comes from `LSCoreAuthKeyHeaders.KeyCustomHeader`, a constant defined in `LSCore.Auth.Key.Contracts`.
- The API key is only added when `LSCoreApiKey` is not null, empty, or whitespace (`string.IsNullOrWhiteSpace` check).

### Note on HttpClient Instantiation

The client creates `HttpClient` directly (`new HttpClient()`) rather than using `IHttpClientFactory`. This is a deliberate simplicity trade-off. Because the DI registration configures clients as **transient**, a new `HttpClient` is created per resolution. In high-throughput scenarios, be aware of potential socket exhaustion. If this becomes a concern, the architecture could be extended to accept an `IHttpClientFactory` or use a shared `HttpMessageHandler`.

---

## Error Handling

### HandleStatusCode

The `HandleStatusCode` method is the single point of HTTP-to-exception translation:

```csharp
protected void HandleStatusCode(HttpResponseMessage? response)
{
    if (response == null)
        throw new LSCoreBadRequestException("Response is null.");

    switch (response.StatusCode)
    {
        case HttpStatusCode.OK:
            return;
        case HttpStatusCode.BadRequest:
            throw new LSCoreBadRequestException("Microservice API returned bad request.");
        case HttpStatusCode.Unauthorized:
            throw new LSCoreUnauthenticatedException();
        case HttpStatusCode.Forbidden:
            throw new LSCoreForbiddenException();
        case HttpStatusCode.NotFound:
            throw new LSCoreNotFoundException();
        default:
            throw new LSCoreBadRequestException(
                "Microservice API returned unhandled exception."
            );
    }
}
```

Design decisions:

1. **Null response guard.** A null `HttpResponseMessage` is treated as a bad request. This defends against edge cases where a response might not be produced (e.g., transport-level failures caught and swallowed upstream).

2. **Only 200 OK is treated as success.** Other 2xx codes (201 Created, 204 No Content, etc.) fall into the `default` branch and throw `LSCoreBadRequestException`. If a concrete client needs to handle other success codes, it should perform its own status check before calling `HandleStatusCode`, or avoid calling it for endpoints that return non-200 success codes.

3. **All exception types come from `LSCore.Exceptions`.** The four exception types map directly to the most common HTTP error semantics:
   - `LSCoreBadRequestException` -- 400 and catch-all
   - `LSCoreUnauthenticatedException` -- 401
   - `LSCoreForbiddenException` -- 403
   - `LSCoreNotFoundException` -- 404

4. **The response body is not read.** Error details from the downstream service are not included in the exception message. The exceptions use fixed messages. If response body details are needed, concrete clients should read the body before calling `HandleStatusCode`.

---

## HttpClientExtensions -- Implementation Details

### ConvertToQueryParameters

This private method converts an anonymous or typed object into a URL query string using reflection:

```csharp
private static string ConvertToQueryParameters(object obj, bool prependWithQuestionMark = true)
{
    var properties = obj.GetType().GetProperties()
        .Where(p => p.GetValue(obj) != null)
        .SelectMany(p =>
        {
            var value = p.GetValue(obj);
            if(value is null)
                return [];

            if (value is System.Collections.IEnumerable enumerable and not string)
                return enumerable.Cast<object>()
                    .Select(item => $"{p.Name}={HttpUtility.UrlEncode(item.ToString())}");

            return [ $"{p.Name}={HttpUtility.UrlEncode(value.ToString())}" ];
        });

    return (prependWithQuestionMark ? "?" : "") + string.Join("&", properties);
}
```

Behavior:

- **Reflection-based.** Uses `GetType().GetProperties()` to iterate over all public properties. This means it works with anonymous types, DTOs, and records.
- **Null filtering.** Properties with null values are filtered out in two places: the initial `.Where` clause and the inner null check. The double check handles the rare case where a property value changes between the filter and the read (thread safety is not the goal here -- it is a defensive pattern).
- **Collection expansion.** If a property value implements `IEnumerable` (but is not a `string`), each element becomes a separate query parameter with the same key. For example, a property `Tags = new[] { "a", "b" }` produces `Tags=a&Tags=b`. This follows the common convention for passing arrays in query strings.
- **URL encoding.** All values are passed through `HttpUtility.UrlEncode` to handle special characters.
- **Question mark prepending.** By default, the output starts with `?`. The `prependWithQuestionMark` parameter exists for flexibility, though it is currently always called with the default (`true`).

### GetAsJsonAsync

```csharp
public static Task<HttpResponseMessage> GetAsJsonAsync(
    this HttpClient client, string requestUri, object obj) =>
    client.GetAsync(requestUri + ConvertToQueryParameters(obj));
```

Despite its name, `GetAsJsonAsync` does not send or receive JSON in the request body. It appends query parameters derived from `obj` to `requestUri` and performs a standard GET request. The name reflects its typical use case: fetching JSON data with query filters. The method name is kept for API consistency with patterns like `PostAsJsonAsync`.

---

## DI Registration Details

### WebApplicationBuilderExtensions.AddLSCoreApiClientRest\<TClient\>

```csharp
public static void AddLSCoreApiClientRest<TClient>(
    this WebApplicationBuilder builder,
    LSCoreApiClientRestConfiguration<TClient> configuration
) where TClient : LSCoreApiClient
{
    builder.Services.AddSingleton(configuration ?? throw new ArgumentNullException(nameof(configuration)));
    builder.Services.AddTransient<TClient>();
}
```

Design decisions:

1. **Configuration as singleton.** The `LSCoreApiClientRestConfiguration<TClient>` instance is registered as a singleton. This is correct because configuration values do not change at runtime, and the generic type parameter ensures each client type gets its own configuration instance from the container.

2. **Client as transient.** `TClient` is registered as transient, meaning a new instance is created each time it is resolved. Because `LSCoreApiClient` creates a new `HttpClient` in its field initializer, each resolution produces a fresh `HttpClient`. This avoids issues with stale DNS but introduces potential socket exhaustion under heavy load (see note above).

3. **Generic constraint.** The `where TClient : LSCoreApiClient` constraint ensures only valid client types can be registered.

4. **Null guard with inline throw.** The `configuration ?? throw` pattern provides an immediate, descriptive failure at registration time rather than a deferred NullReferenceException during client construction.

5. **Extends WebApplicationBuilder, not IServiceCollection.** The extension targets `WebApplicationBuilder` specifically, tying it to the ASP.NET Core hosting model. This is intentional -- the API client is designed for service-to-service communication in web applications.

### How DI Resolution Works

When `TClient` is resolved from the container:

1. The DI container sees `TClient` is registered as transient.
2. It inspects `TClient`'s constructor, which requires `LSCoreApiClientRestConfiguration<TClient>`.
3. It resolves the singleton `LSCoreApiClientRestConfiguration<TClient>` from the container.
4. It constructs `TClient`, passing the configuration.
5. The `LSCoreApiClient` base constructor runs, setting up `HttpClient`.

This means concrete clients must have a constructor that accepts `LSCoreApiClientRestConfiguration<TClient>` (or `ILSCoreApiClientRestConfiguration` -- but the generic version is what gets registered).

---

## Extending the Module

### Adding New HTTP Methods or Patterns

To add support for new HTTP patterns (e.g., PATCH, multipart uploads), create extension methods in `HttpClientExtensions` or add protected methods to `LSCoreApiClient`. If the pattern is broadly useful, add it to the base class. If it is specific to one service, keep it in the concrete client.

### Supporting Additional Status Codes

If a concrete client needs to handle 201, 204, or other success codes, it should implement its own status handling rather than modifying `HandleStatusCode`. The base method is intentionally strict (only 200 is success) to catch unexpected responses early.

### Adding Response Body to Exceptions

To include response body details in exceptions, a concrete client can read `response.Content` before calling `HandleStatusCode`, or override the pattern entirely with a custom method:

```csharp
protected async Task HandleStatusCodeWithBody(HttpResponseMessage? response)
{
    if (response == null)
        throw new LSCoreBadRequestException("Response is null.");

    if (response.IsSuccessStatusCode)
        return;

    var body = await response.Content.ReadAsStringAsync();
    // Use body in exception message or custom handling
    HandleStatusCode(response);
}
```

### Migrating to IHttpClientFactory

If socket exhaustion becomes a concern, the module could be updated to use `IHttpClientFactory`. This would require:

1. Removing the `new HttpClient()` field initializer from `LSCoreApiClient`.
2. Accepting `HttpClient` as a constructor parameter (or `IHttpClientFactory`).
3. Updating `AddLSCoreApiClientRest` to use `builder.Services.AddHttpClient<TClient>()` instead of `AddTransient<TClient>()`.
4. Configuring the `BaseAddress` and default headers through the `IHttpClientFactory` pipeline.
