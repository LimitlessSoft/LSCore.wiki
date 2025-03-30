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

# How to implement
Use `LSCoreExceptionsHandler` middleware as first one using `app.UseLSCoreExceptionsHandler()`

From anywhere within code you can drop one of exceptions. Any exception not listed here will be translated to status code `500` without any leaking information.

Exceptions to throw:
 - throw new LSCoreBadRequestException() > will be translated to 400. If message is passed, it will be contained in response content body.
 - throw new LSCoreUnauthenticatedException() > will be translated to 401
 - throw new LSCoreForbiddenException() > will be translated to 403
 - throw new LSCoreNotFoundException() > will be translated to 404
 - throw new LSCoreInternalException() > will be translated to 500

# Sample app
Pick any sample app from [SampleApps](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps), most of them implement this behavior.