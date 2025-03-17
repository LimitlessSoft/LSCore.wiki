# Description
`LSCore.UserPass` assemblies are used to simplify authentication using Username and Password.
Sample project can be found at: [Sample Apps](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/AuthPassword/Sample.AuthUserPass.Api)

# How to implement
Setting up your WebApplication, you should add `LSCoreAuthUserPass` to your services using `builder.AddLSCoreAuthUserPass<TEntityIdentifier, TAuthPasswordManager, TLSCoreIdentityRepository>(LSCoreAuthUserPassConfiguration)`

Adding it, you should use it after you start application using `app.UseLSCoreAuthUserPass<TEntityIdentifier>()`

Authentication flow will drop exceptions if user is not authenticated, so it is best to use `app.UseLSCoreExceptionsHandler()` as first middleware of your application so you do not have to handle them manually.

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