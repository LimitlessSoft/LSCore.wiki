# Description
Given you have implemented authentication and you want to authorize given authenticated entity towards given resource, you can use Permission or Role (or combine both) authorization. This page explains how to implement Roles Authorization.

# Packages used
 - [LSCore.Auth.Role.Contracts](https://www.nuget.org/packages/LSCore.Auth.Role.Contracts) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Auth.Role.Contracts?style=flat)
 - [LSCore.Auth.Role.Domain](https://www.nuget.org/packages/LSCore.Auth.Role.Domain) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Auth.Role.Domain?style=flat)
 - [LSCore.Auth.Role.DependencyInjection](https://www.nuget.org/packages/LSCore.Auth.Role.DependencyInjection) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Auth.Role.DependencyInjection?style=flat)

# Implementation
```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.AddLSCoreAuthUserPass<string, AuthManager, UserRepository>(
	new LSCoreAuthUserPassConfiguration
	{
		SecurityKey = "s21rv211r1dcd21e2v1vre1d1vd21vd12evd212dv1",
		Issuer = "Sample.AuthRole.Api",
		Audience = "Sample.AuthRole.Api"
	}
);
var app = builder.Build();
app.UseLSCoreExceptionsHandler();
app.UseLSCoreAuthUserPass<string>();
app.MapControllers();
app.Run();
```

Above code setups simple UserPass authentication which is described [here](https://github.com/LimitlessSoft/LSCore/wiki/UserPass-Authentication)

To enable Roles Authorization we need to add `builder.AddLSCoreAuthRole<string, UserRole, UserRepository>();` at builder and use it after `AuthUserPass` middleware using `app.UseLSCoreAuthRole<string, UserRole>();`

Explanation of generic types:
 - `string` represents unique identifier of AuthEntity
 - `UserRole` is enum which contains all roles your have inside your application
 - `UserRepository` is class implementing `ILSCoreAuthRoleIdentityEntityRepository<string, UserRole>`

Given the implementation, you can add `[LSCoreAuthRole<UserRole>(UserRole.Administrator)]`. You can pass multiple roles into constructor of given attribute, and you are handling its verification inside class implementing `ILSCoreAuthRoleIdentityEntityRepository<string, UserRole>`, method `IsInRole` where you can specify if you require `all` or at least one role.

# Sample app
Sample application implementing Roles Authorization can be found at [SampleApps/AuthRoles](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/AuthRole/Sample.AuthRole.Api)