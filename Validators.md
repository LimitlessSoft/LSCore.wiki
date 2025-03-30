# Description & Implementation
Given you have object you want to validate against some rules, it would be nice to do it without additional sweat of resolving or creating validators each time. What you can do is inherit `LSCoreValidatorBase<ClassToValidate>`, specify validation rules using [Fluent Validation](https://docs.fluentvalidation.net/en/latest/) and call it on object using extension `yourObject.Validate()`.

For this to work, you need to resolve validator classes, which you can do using [Automatic IoC](https://github.com/LimitlessSoft/LSCore/wiki/Automatic-IoC) and then call `app.UseLSCoreDependencyInjection()` which will allow you to use `Validate()` extension.

# Packages used
 - [LSCore.Validation.Contracts](https://www.nuget.org/packages/LSCore.Validation.Contracts) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Validation.Contracts?style=flat)
 - [LSCore.Validation.Domain](https://www.nuget.org/packages/LSCore.Validation.Domain) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Validation.Domain?style=flat)

# Sample apps
Sample application implementing validators can be found at [SampleApps/Validaotrs](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/Validation/Sample.Validation.Api)