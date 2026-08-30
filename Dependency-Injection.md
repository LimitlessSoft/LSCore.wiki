# LSCore Dependency Injection (Internal)

The `LSCore.DependencyInjection` package is the central service registration hub for the LSCore ecosystem. It scans application assemblies at startup, discovers types that match naming conventions, and registers them in the .NET dependency injection container automatically.

## NuGet Package

| Package | Version | Dependencies |
|---|---|---|
| `LSCore.DependencyInjection` | 10.0.0 | `Microsoft.Extensions.DependencyInjection.Abstractions` 10.0.11, `Microsoft.Extensions.Hosting.Abstractions` 10.0.11 |

Targets **.NET 10.0**.

---

## How It Works

### Entry Point

The primary API is an extension method on `IHostApplicationBuilder`:

```csharp
public static void AddLSCoreDependencyInjection(
    this IHostApplicationBuilder builder,
    string projectRootName,
    Action<LSCoreDependencyInjectionOptions>? options = null
)
```

**Parameters:**

- `projectRootName` -- The root namespace prefix of the consuming project. The scanner loads all `.dll` files from the application base directory whose assembly name starts with this value. For a DDD-structured project with assemblies like `MyProject.Api`, `MyProject.Contracts`, and `MyProject.Domain`, pass `"MyProject"`.
- `options` -- Optional callback to customize scanning behavior.

**What happens at registration time:**

1. The calling assembly is added to the scan list (unless disabled).
2. All `.dll` files in `AppDomain.CurrentDomain.BaseDirectory` are loaded. Those whose assembly name matches the `projectRootName` prefix (or the custom predicate) are added to the scan list.
3. Every type in the collected assemblies is evaluated against three convention sets (all enabled by default):
   - Default conventions
   - LSCore mapper conventions
   - LSCore validator conventions

### Activation

After building the host, call `UseLSCoreDependencyInjection()` to populate the static service locator:

```csharp
public static void UseLSCoreDependencyInjection(this IHost host)
{
    Container.ServiceProvider = host.Services.GetService<IServiceProvider>();
}
```

This sets `Container.ServiceProvider`, a static reference available for rare cases where constructor injection is not possible.

---

## Convention-Based Registration

### 1. Default Conventions (Interface Matching)

Enabled by default. For every concrete, non-abstract, non-generic class, the scanner looks for an interface named `I{ClassName}`. If found, the class is registered as a **transient** service.

```
MyService : IMyService  -->  services.AddTransient<IMyService, MyService>()
```

### 2. LSCore Mapper Conventions

Enabled by default. For every concrete, non-abstract, non-generic class that implements an interface whose name contains `ILSCoreMapper`, the class is registered as a **singleton**.

```
UserDtoMapper : ILSCoreMapper<User, UserDto>  -->  services.AddSingleton(...)
```

Mappers support the `source.ToDto<TSource, TDto>()` extension pattern from `LSCore.Mapper`.

### 3. LSCore Validator Conventions

Enabled by default. For every concrete, non-abstract, non-generic class that inherits from a base type whose name contains `LSCoreValidatorBase`, the class is registered as a **singleton** against its generic base type.

```
OrderValidator : LSCoreValidatorBase<Order>  -->  services.AddSingleton(typeof(LSCoreValidatorBase<Order>), typeof(OrderValidator))
```

The scanner walks the full inheritance chain, so validators can extend intermediate base classes.

---

## Service Lifetimes Summary

| Convention | Lifetime |
|---|---|
| Default (interface matching) | Transient |
| LSCore Mappers | Singleton |
| LSCore Validators | Singleton |

---

## Scanning Options

The `LSCoreDependencyInjectionOptions` object exposes a `Scan` property of type `LSCoreDependencyInjectionScanningOptions`. Available customizations:

### DisableDefaultConventions()

Turn off the `I{ClassName}` interface-matching scan.

```csharp
builder.AddLSCoreDependencyInjection("MyProject", opts =>
{
    opts.Scan.DisableDefaultConventions();
});
```

### DisableCallingAssembly()

Exclude the assembly that calls `AddLSCoreDependencyInjection` from the scan list.

```csharp
opts.Scan.DisableCallingAssembly();
```

### DisableLSCoreDtoMappers()

Skip automatic registration of `ILSCoreMapper` implementations.

```csharp
opts.Scan.DisableLSCoreDtoMappers();
```

### DisableLSCoreValidators()

Skip automatic registration of `LSCoreValidatorBase<T>` implementations.

```csharp
opts.Scan.DisableLSCoreValidators();
```

### SetShouldScanAssemblyPredicate(Func\<Assembly, bool\>)

Replace the assembly filter predicate. By default, the predicate matches assemblies whose name starts with `projectRootName`. This method overrides that predicate entirely.

```csharp
opts.Scan.SetShouldScanAssemblyPredicate(
    assembly => assembly.GetName().Name!.StartsWith("MyProject")
                || assembly.GetName().Name!.StartsWith("SharedLib")
);
```

---

## Static Service Locator

The `Container` class holds a static `IServiceProvider` reference:

```csharp
public static class Container
{
    public static IServiceProvider? ServiceProvider { get; set; }
}
```

This is set by `UseLSCoreDependencyInjection()` and should only be used in edge cases where constructor injection is not available (e.g., static helper methods or framework extension points). Prefer constructor injection in all normal application code.

---

## Internal Architecture

The module uses an internal `Constants` class to hold configuration state during the registration phase:

```csharp
internal static class Constants
{
    internal static LSCoreDependencyInjectionConfiguration Configuration { get; } = new();

    public static bool WithDefaultConventions { get; set; } = true;
    public static bool IncludeCallingAssembly { get; set; } = true;
    public static bool IncludeLSCoreMappers { get; set; } = true;
    public static bool IncludeLSCoreValidators { get; set; } = true;
    public static Func<Assembly, bool>? ShouldScanAssemblyPredicate { get; set; }
}
```

`LSCoreDependencyInjectionConfiguration` simply holds the list of assemblies to scan:

```csharp
internal class LSCoreDependencyInjectionConfiguration
{
    public List<Assembly> AssembliesToBeScanned { get; set; } = [];
}
```

The scanning options class (`LSCoreDependencyInjectionScanningOptions`) is a public facade that mutates the internal `Constants` fields.

---

## How Modules Register Themselves

Modules within the LSCore ecosystem do not need explicit service registration calls. As long as:

1. The assembly is output to the application's base directory.
2. The assembly name matches the scan predicate (starts with the `projectRootName`).
3. Types follow one of the three naming conventions.

...the DI scanner picks them up automatically. This means adding a new service to an LSCore module is as simple as creating a class and its interface with the conventional naming pattern.

---

## Full Setup Example

```csharp
using LSCore.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Scan all assemblies starting with "MyProject" and the calling assembly
builder.AddLSCoreDependencyInjection("MyProject");

// ... other service registrations ...

var app = builder.Build();

// Populate the static service locator
app.UseLSCoreDependencyInjection();

app.Run();
```

### With custom options

```csharp
builder.AddLSCoreDependencyInjection("MyProject", opts =>
{
    // Also scan assemblies starting with "SharedLib"
    opts.Scan.SetShouldScanAssemblyPredicate(
        a => a.GetName().Name!.StartsWith("MyProject")
             || a.GetName().Name!.StartsWith("SharedLib")
    );

    // Disable validator auto-registration (registering them manually)
    opts.Scan.DisableLSCoreValidators();
});
```
