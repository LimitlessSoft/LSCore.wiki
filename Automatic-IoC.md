Are you still resolving your services, validators, repositories or similar classes manually? No need for that.

```
var builder = WebApplication.CreateBuilder(args);
builder.AddLSCoreDependencyInjection("MyProject");
var app = builder.Build();
app.Run();
```

With given setup you can catch given object which is automatically resolved by LSCore. Here are few examples:
```
// Example 1
public class ProductsController(IProductService productService)
{
    public IActionResult GetMultiple() => Ok(productService.GetMultiple());
}

// Example 2
public class ProductService(IProductRepository productRepository) : IProductService
{
    public List<ProductDto> GetMultiple() =>
        productRepository.All().ToMappedList<ProductEntity, ProductDto>;
}
```

How to have your class automatically resolved?
By default, `AddLSCoreDependencyInjection(string)` automatically scans all referenced assemblies starting with provided string (in examples all referenced assemblies starting with `MyProject`) and resolves objects following:
 - DefaultConvention - finding `Class` implementing `IClass` will be resolved as `Transient`
 - LSCoreMappers - finding any class implementing `ILSCoreMapper<TSource, TDestination>` will be resolved as `Singleton`
 - LSCoreValidator - finding any class inheriting `LSCoreValidatorBase<TClassToValidate>` will be resolved as `Transient`

Which allows you to create services / repositories / validators / mappers / others without need to manually resolve them by following one of the above rules.

Examples:
```
public class MyService : IMyService { // code } // Inject anywhere as `IMyService`
public class SomeManager : ISomeManager { // code } // Inject anywhere as `ISomeManager`
public class Hello : IHello { // code } // Inject anywhere as `IHello`

public class MyValidator : LSCoreValidatorBase<ProductsGetMultipleRequest> { }
public class MyValidator1 : LSCoreValidatorBase<GroductsCreateRequest> { }

public class SomeMapper : ILSCoreMapper<ProductEntity, ProductDto> { }
public class SomeMapper1 : ILSCoreMapper<ProductEntity, OtherProductDto> { }
public class SomeMapper1 : ILSCoreMapper<UserEntity, UserDto> { }
```
