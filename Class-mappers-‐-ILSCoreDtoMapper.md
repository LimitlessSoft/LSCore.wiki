If you have implemented `LSCoreServicesLamarScan()` inside your `Program.cs > UseLamar()`, then you can use DtoMappers.

Framework will automatically scan for classes inheriting `ILSCoreMapper<TSource, TDestination>` and allow you to use `ToDto<TSource, TDestination>()` or `ToDtoList<TSource, TDestination>()`

This is usually used when you catch some entities from Database and you want to map them to dto.
Example:
```
public UserDto GetSingle(LSCoreIdRequest request)
{
    var user = Queryable().FirstOrDefault(x => x.Id == request.Id);
    if(user == null)
        throw new LSCoreNotFoundException();

    return user.ToDto<UserEntity, UserDto>();
}
```

Now if you have defined class which inherits `ILSCoreMapper<TSource, TDestination>` like one bellow, this will work like a charm:

```
public class UserDtoMapper : ILSCoreMapper<UserEntity, UserDto>
{
    public UserDto ToDto(UserEntity sender) // forced by interface
    {
        var dto = new UserDto();
        dto.InjectFrom(sender); // Using Value Injector package instead of mapping properties manually
        return dto;
    } 
}
```

`ToListDto<UserEntity, UserDto>()` will use same mapper class as `ToDto<UserEntity, UserDto>()`

If you do not specify mapper class, mapping will be done using `ValueInjector.InjectFrom()` from source object to destination object.