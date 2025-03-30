# Description & Implementation
Given you have object you want to validate against some rules, it would be nice to do it without additional sweat of resolving or creating validators each time. What you can do is inherit `LSCoreValidatorBase<ClassToValidate>`, specify validation rules using [Fluent Validation](https://docs.fluentvalidation.net/en/latest/) and call it on object using extension `yourObject.Validate()`.

For this to work, you need to resolve validator classes, which you can do using [Automatic IoC](https://github.com/LimitlessSoft/LSCore/wiki/Automatic-IoC) and then call `app.UseLSCoreDependencyInjection()` which will allow you to use `Validate()` extension.

# Packages used
 - [LSCore.Validation.Contracts](https://www.nuget.org/packages/LSCore.Validation.Contracts) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Validation.Contracts?style=flat)
 - [LSCore.Validation.Domain](https://www.nuget.org/packages/LSCore.Validation.Domain) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Validation.Domain?style=flat)

# Implementation
Create class which will hold fluent validation rules and inherit `LSCoreValidatorBase<ClassToValidate>` where you will pass class validations apply to as generic type.
```
public class MyClassValiadtor : LSCoreValidatorBase<CreateProductRequest>
{
    public MyClassValidator()
    {
        // Fluent validation rules goes here
        RuleFor(x => x.Name)
            .NotEmpty();
    }
}
```

Resolve validators using [Automatic IoC](https://github.com/LimitlessSoft/LSCore/wiki/Automatic-IoC) by adding these lines in startup (or using any other scanner / manual resolver):
```
// Builder
builder.AddLSCoreDependencyInjection(); // Auto IoC

// Pipeline
app.UseLSCoreExceptionsHandler(); // Exceptions handlers to automatically resolve validation errors as 400 with message.
app.UseLSCoreDependencyInjection(); // Auto IoC works without this, however if you want to use extensions like .Validate(), which is case for validators, you need to use this
```

Now simply call `object.Validate()` anywhere.
```
public class ProductsController : ControllerBase
{
    public IActionResult Create([FromBody] CreateProductRequest request)
    {
        request.Validate();
        return Ok("User created");
    }
}
```

# Sample apps
Sample application implementing validators can be found at [SampleApps/Validaotrs](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/Validation/Sample.Validation.Api)