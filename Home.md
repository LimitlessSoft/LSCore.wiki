Welcome to the LSCore Wiki!

Explore our wiki pages to discover detailed guides on implementing specific features in your projects.

# LSCore Architecture Overview

LSCore adheres to Domain-Driven Design principles and is structured into four distinct projects:
 - Contracts > Defines all types used across the system
 - Domain > Handles the business logic
 - Repository > Implements database-driven logic for data storage and retrieval
 - Framework > Utilized within Web API projects for infrastructure and utilities

To start with LSCore, reference `LSCore.Framework` (see example in `src/SampleApps/MinimalApi` project).

***

In short, you would create minimal API project of yours (or use `dotnet new install LSMinimalApiTemplate` & `dotnet new LSMinimalApi -n "NameOfYourProject"` to create one using DDD template) and you would... TBD