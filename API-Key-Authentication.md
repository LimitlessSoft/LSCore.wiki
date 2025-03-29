# Description
If you have a need to make your micro-service or api accessible only by given API key, you can use this simple setup:

# Packages used
 - [LSCore.Auth.Key.Contracts](https://www.nuget.org/packages/LSCore.Auth.Key.Contracts) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Auth.Key.Contracts?style=flat)
 - [LSCore.Auth.Key.DependencyInjection](https://www.nuget.org/packages/LSCore.Auth.Key.DependencyInjection) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Auth.Key.DependencyInjection?style=flat)

# Implementation
```
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.AddLSCoreAuthKey(
	new LSCoreAuthKeyConfiguration { ValidKeys = ["ThisIsFirstValidKey", "ThisIsSecondValidKey"] }
);
var app = builder.Build();
app.UseLSCoreExceptionsHandler();
app.UseLSCoreAuthKey();
app.MapControllers();
app.Run();
```

Additionally you can set `LSCoreAuthKeyConfiguration.AuthAll` to `true` so you do not need `[LSCoreAuth]` attribute above endpoints.

# Sample App
Sample application implementing Key Authentication can eb found at [SampleApps/Authkey](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/AuthKey/Sample.AuthKey.Api)

Sample application implementing both Key & UserPass authentication can be found at [SampleApps/AuthCombined](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/AuthCombined/Sample.AuthCombined.Api)