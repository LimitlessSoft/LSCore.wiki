# Description
One of annoying things we come when building APIs is how to handle all the errors from different side of codes.

There are two approaches to this:
 - Using wrapper classes
   - Faster (1-5 nano-seconds /request)
   - Complex
   - Possible leakage when any part of code throws exception
 - Using exceptions
   - Slower (1-5 nano-seconds /request)
   - Easy to implement (simple middleware at start)
   - All un-handled exceptions will be converted to 500 without any message leakage

# Key features
Simple middleware with pre-defined exceptions for multiple scenarios. Simply throw exception from anywhere in your application, and it will be converted to appropriate http response.

# Packages used
 - [LSCore.Exceptions](https://www.nuget.org/packages/LSCore.Exceptions) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Exceptions?style=flat)
 - [LSCore.Exceptions.DependencyInjection](https://www.nuget.org/packages/LSCore.Exceptions.DependencyInjection) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.Exceptions.DependencyInjection?style=flat)