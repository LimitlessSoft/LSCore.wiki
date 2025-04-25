## Welcome to the LSCore Wiki!

LSCore is collection of libraries aiming to simplify the development of .NET applicaitons.

Its core principles are **Simplicity** and **Abstraction**. To that end, features are divided into separate libraries. This gives you the flexibility to include only the library containing the functionality you need, preventing your codebase from being cluttered with unnecessary code.


## Core features
 - [Validators](https://github.com/LimitlessSoft/LSCore/wiki/Validators) - Simplified way of validating objects (`yourObject.Validate()`)
 - [Mappers](https://github.com/LimitlessSoft/LSCore/wiki/Class-Mappers) - Simplified way of mapping two objects of different types (`yourObject.ToMapped<SourceType, DestinationType>()`)
 - [Exceptions Handler Middleware](https://github.com/LimitlessSoft/LSCore/wiki/Exceptions-Handler-Middleware) - Throw `LSCore` from anywhere and it will be translated to http response secure way (`throw new LSCoreBadRequestException("Some message")` > 404 with message in body)
 - [UserPass Authentication](https://github.com/LimitlessSoft/LSCore/wiki/UserPass-Authentication) - Simplified way to authenticate using Username & Password
 - [Roles Authorization](https://github.com/LimitlessSoft/LSCore/wiki/Roles-Authorization) - Simplified way of authorization using Roles (can be combined with other authorization methods)
 - [Permissions Authorization](https://github.com/LimitlessSoft/LSCore/wiki/Permissions-Authorization) - Simplified way of authorization using Permissions (can be combined with other authorization methods)
 - [API Key Authentication](https://github.com/LimitlessSoft/LSCore/wiki/API-Key-Authentication) - simplified way of authenticating using API keys
 - [Automatic IoC](https://github.com/LimitlessSoft/LSCore/wiki/Automatic-IoC) - Simplified resolving services following default or custom conventions
 - [Sorting & Pagination](https://github.com/LimitlessSoft/LSCore/wiki/Sorting-and-Pagination) - Simplified Sorting and Pagination of Rest requests / responses

## How to learn
I will try covering most cases using documentation, but if you are more of a practical learner, you can explore `~/src/SampleApps` at which I have implemented all the features in different applications.
Projects you can run in separated solution of yours or you can open main `LSCore.sln` and find them there.

Here is postman collection with predefined requests for all Sample Applications: [LSCore.postman_collection.json](https://github.com/user-attachments/files/19439535/LSCore.postman_collection.json)
