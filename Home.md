## Welcome to the LSCore Wiki!

This framework aims to simplify the development of .NET applications.

Its core principles are **Simplicity** and **Abstraction**. To that end, features are divided into separate assemblies. This gives you the flexibility to include only the assemblies containing the functionality you need, preventing your codebase from being cluttered with unnecessary code.


## Core features
 - Validators - Simplified way of validating objects (`yourObject.Validate()`)
 - Mappers - Simplified way of mapping two objects of different types (`yourObject.ToDto<SourceType, DestinationType>()`)
 - API Exceptions throwing - Throw `LSCore` from anywhere and it will be translated to http response secure way (`throw new LSCoreBadRequestException("Some message")` > 404 with message in body)
 - UserPass Authentication - Simplified way to authenticate using Username & Password
 - Roles Authorization - Simplified way of authorization using Roles (can be combined with other authorization methods)
 - Permissiosn Authorizatiom - Simplified way of authorization using Permissions (can be combined with other authorization methods)
 - API Key Authentication - simplified way of authenticating using API keys