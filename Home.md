Welcome to the LSCore Wiki!

Explore our wiki pages to discover detailed guides on implementing specific features in your projects.

# Basics

LSCore follows `Domain Driven Design` and is separated in 4 different projects.
 - Contracts > used to define all types
 - Domain > used to handle logic
 - Repository > used to write database driven logic
 - Framework > used inside Web API projects

To start with LSCore, reference `LSCore.Framework` check `src/SampleApps/MinimalApi` project.

In short, you would create minimal API project of yours (or use `dotnet new install LSMinimalApiTemplate` & `dotnet new LSMinimalApi -n "NameOfYourProject"` to create one using DDD template) and you would add some scanning options like this:
```
    registry.Scan(x =>
    {
        x.TheCallingAssembly();
        x.AssembliesAndExecutablesFromApplicationBaseDirectory((a) => a.GetName()!.Name!.StartsWith("YourProjectBaseNamespacePart"));
        
        x.WithDefaultConventions();
        x.LSCoreServicesLamarScan();
    });
```

which will scan for default Lamar conventions and also some additional inside `LSCoreServicesLamarScan`

Now that you have setup the project, follow manager initialization as from Sample App to write controller EP logics and use some cool feature LSCore provide like:
 - LSCoreHandleExceptionMiddleware
 - LSCoreManagerBase<>
 - LSCoreValidatorBase<>
 - ILSCoreDtoMappers<,>
 - LSCoreEntity
 - LSCoreSortablePageableRequest
 - LSCoreSortedAndPagedResponse
