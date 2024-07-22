Welcome to the LSCore Wiki!

Explore our wiki pages to discover detailed guides on implementing specific features in your projects.

# LSCore Architecture Overview

LSCore adheres to Domain-Driven Design principles and is structured into four distinct projects:
 - Contracts > Defines all types used across the system
 - Domain > Handles the business logic
 - Repository > Implements database-driven logic for data storage and retrieval
 - Framework > Utilized within Web API projects for infrastructure and utilities

To start with LSCore, reference `LSCore.Framework` in you project, add `builder.AddLSCoreDependencyInjection();` inside your `Program.cs` before building application and `app.UseLSCoreDependencyInjection();` right after `.Build()` command.

From that point on, you can start using LSCore framework in full potential.

See [Example Project](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/MinimalApi)

***

If you are not sure how to setup your project into Domain-Driven Design, use `dotnet new install LSMinimalApiTemplate` and then `dotnet new LSMinimalApi -n "NameOfYourProject"` to create one