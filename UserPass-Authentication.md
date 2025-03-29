# Description
`LSCore.UserPass` assemblies are used to simplify authentication using Username and Password.
Sample project can be found at: [Sample Apps](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/AuthPassword/Sample.AuthUserPass.Api)

# Key features
Simple implementation which will handle authentication along with refresh token flow for you.

# Packages used
 - [LSCore.Auth.UserPass.Contracts](https://www.nuget.org/packages/LSCore.Auth.UserPass.Contracts) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Auth.UserPass.Contracts?style=flat)
 - [LSCore.Auth.UserPass.Domain](https://www.nuget.org/packages/LSCore.Auth.UserPass.Domain) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Auth.UserPass.Domain?style=flat)
 - [LSCore.Auth.UserPass.DependencyInjection](https://www.nuget.org/packages/LSCore.Auth.UserPass.DependencyInjection) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Auth.UserPass.DependencyInjection?style=flat)

# How to implement
Setting up your WebApplication, you should add `LSCoreAuthUserPass` to your services using `builder.AddLSCoreAuthUserPass<TEntityIdentifier, TAuthPasswordManager, TLSCoreIdentityRepository>(LSCoreAuthUserPassConfiguration)`

Once added, you should use it as one of the first middlewares inside your applciation using `app.UseLSCoreAuthUserPass<TEntityIdentifier>()`

Authentication flow will drop exceptions if user is not authenticated, so it is best to use `app.UseLSCoreExceptionsHandler()` as first middleware of your application (or anywhere above auth one) so you do not have to handle them manually.

Example setup looks like this:
```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.AddLSCoreAuthUserPass<string, AuthManager, UserRepository>(
	new LSCoreAuthUserPassConfiguration
	{
		SecurityKey = "2e1cn102dvu10br02u109rc012c21ubrv0231rc10rvn1u2", // Should be loaded from secure place
		Issuer = "Sample.AuthUserPass.Api", // Should be loaded from secure place
		Audience = "Sample.AuthUserPass.Api", // Should be loaded from secure place
		TokenSkew = TimeSpan.FromSeconds(30) // Used for mock purpose to test refresh token. With default value, it will be 5 minutes
	}
);
var app = builder.Build();
app.UseLSCoreExceptionsHandler();
app.UseLSCoreAuthUserPass<string>();
app.MapControllers();
app.Run();
```
---
In above example, `string` represents unique identifier type of authenticable entity (in this case User).

`AuthManager` is class which inherits `LSCoreAuthUserPassManager<TEntityIdentifier>` class. You can even pass this class directly, however it is recommended to create your own class (shown bellow) or even add to some of your existing managers, so you can easily override any method if needed:
```
public class AuthManager(
	ILSCoreAuthUserPassIdentityEntityRepository<string> userPassIdentityEntityRepository,
	LSCoreAuthUserPassConfiguration configuration
) : LSCoreAuthUserPassManager<string>(userPassIdentityEntityRepository, configuration);
```

`UserRepository` is repository layer class implementing `ILSCoreAuthUserPassIdentityEntityRepository<TEntityIdentifier>`.

---
Once you have implemented those things, you can simply catch `ILSCoreAuthPasswordManager<TEntityIdentifier>` using DI, and do something like this:
```
[HttpPost]
[Route("/login")]
public IActionResult Login([FromBody] LoginRequest request) =>
	Ok(authPasswordManager.Authenticate(request.Username, request.Password)); // Will return you JWT access & refresh tokens
```

# Sample apps
Sample application implementing UserPass authentication can be found at [SampleApps/AuthUserPass](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/AuthPassword/Sample.AuthUserPass.Api)

Sample application implementing both Key & UserPass authentication can be found at [SampleApps/AuthCombined](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/AuthCombined/Sample.AuthCombined.Api)