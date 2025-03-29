Given you have implemented authentication and you want to authorize given authenticated entity towards given resource, you can use Permission or Role (or combine both) authorization. This page explains how to implement Permissions Authorization.

```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddScoped<IUserRepository, UserRepository>();
builder.AddLSCoreAuthUserPass<string, AuthManager, UserRepository>(
	new LSCoreAuthUserPassConfiguration()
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

To enable Permisssions Authorization we need to add `builder.AddLSCoreAuthPermission<string, UserPermission, UserRepository>();` at builder and use it after `AuthUserPass` middleware using `app.UseLSCoreAuthPermission<string, UserPermission>();`

Explanation of generic types:
 - `string` represents unique identifier of AuthEntity
 - `UserPermission` is enum which contains all permissions your have inside your application
 - `UserRepository` is class implementing `ILSCoreAuthPermissionIdentityEntityRepository<string, UserPermission>`

Given the implementation, you can add `[LSCoreAuthPermission<UserPermission>(UserPermission.ProductsEdit)]`. You can pass multiple permissions into constructor of given attribute, in which case by default it will require **all** mentioned permissions, however if you pass `false` as first parameter in given attribute constructor, it will require **any** listed permission.

# Sample app
Sample application implementing Permissions Authentication can be found at [SampleApp/AuthPermissions](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/AuthPermission/Sample.AuthPermission.Api)