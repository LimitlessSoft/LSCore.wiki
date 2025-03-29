# Description
Used to simply register and use class mappers within your project.

# Packages used
 - [LSCore.Mapper.Contracts](https://www.nuget.org/packages/LSCore.Mapper.Contracts) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Mapper.Contracts?style=flat)
 - [LSCore.Mapper.Domain](https://www.nuget.org/packages/LSCore.Mapper.Domain) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Mapper.Domain?style=flat)

# How to implement
Create mapper class implementing `ILSCoreMapper<TSource, TDestination>` and inside `ToMapped(TSource source)` map object to destination.
Register mapper inside DI manually, using [Automatic IoC](https://github.com/LimitlessSoft/LSCore/wiki/Automatic-IoC) or initializing it manually, and call `var destination = source.ToMapped<TSource, TDestination>()`

# Example inside API
```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.AddLSCoreDependencyInjection("MyProject");
var app = builder.Build();
app.UseLSCoreDependencyInjection()
app.MapControllers();
app.Run();
```

And inside code (In this example inside controller, but usually you would do this inside service layer)
```
public class SomeController()
{
    IActionResult SomeEndpoint([FromBody]FirstClass first)
    {
        return first.ToMapped<FirstClass, SecondClass>();
    }
}
```

Somewhere within `MyProject` assembly, create mapper:
```
public class FirstClassSecondClassMapper : ILSCoreMapper<FirstClass, SecondClass>
{
    public SecondClass ToMapped(FirstClass source)
    {
        var sc = new SecondClass();
        // Map object here
        return sc;
    }
}
```

# Notes
If you are using automatic IoC like used in this example, be careful since validators are registered as `Singleton`, meaning if you need some data from Transient/Scoped, you will not be able to do resolve those. If for some reason you need to fetch data inside mapper, use Factory pattern, resolving `Singleton` factory object.

# Sample App
Sample app implementing mappers can be found at [SampleApps/Mapper](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/Mapper/Sample.Mapper.Api)