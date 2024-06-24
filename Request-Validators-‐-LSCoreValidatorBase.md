Given you have some request class like:
```
public class MyRequestClass
{
    public string Username { get; set; }
    public string Password { get; set; }
}
```

which you need to validate before saving it to database, this is how you would do it.

Create logic inside your manager/service for saving like:
```
public void SaveUser(MyRequestClass request)
{
    Update(request); // This is feature of ManagerBase class
}
```

and that is it. Now how do we validate class?
Simply add `request.Validate()` above `Update(request)`

If any validation fails, LSCoreBadRequest exception will be thrown and response will be populated with validation errors and 400 status code.

To specify validation rules, use FluentValidation, create validation class like: `MyRequestValidationClass : LSCoreValidatorBase<MyRequestClass>` and write rules inside constructor as FluentValidation indicates.

If `object.Validate()` is called and no specific validator is created for it, `NullReferenceException` will be thrown and 500 response returned.

