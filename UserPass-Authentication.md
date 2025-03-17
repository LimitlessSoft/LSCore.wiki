# Description
`LSCore.UserPass` assemblies are used to simplify authentication using Username and Password.
Sample project can be found at: [Sample Apps](https://github.com/LimitlessSoft/LSCore/tree/main/src/SampleApps/AuthPassword/Sample.AuthUserPass.Api)

# How to implement
Setting up your WebApplication, you should add `LSCoreAuthUserPass` to your services using `builder.AddLSCoreAuthUserPass<TEntityIdentifier, TAuthPasswordManager, TLSCoreIdentityRepository>(LSCoreAuthUserPassConfiguration)`