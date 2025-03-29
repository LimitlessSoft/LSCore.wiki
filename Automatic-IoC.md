# Description
Are you still resolving your services, validators, repositories or similar objects manually? No need for that.

# Packages used
 - [LSCore.DependencyInjection](https://www.nuget.org/packages/LSCore.DependencyInjection) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.DependencyInjection?style=flat)

# Implementation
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

Advanced configuration:
You can configure how scanner will behave using the second parameter of `AddLSCoreDependencyInjection`:
```
public class LSCoreDependencyInjectionScanningOptions
{
	/// <summary>
	/// By default, the scanner will use default conventions to scan the assemblies.
	/// Default conventions mean that the scanner will scan all classes that have interfaces with the same name prefixed with <c>I</c>.
	/// Disable this if you want to use your own conventions.
	/// Default: true
	/// </summary>
	public void DisableDefaultConventions() => Constants.WithDefaultConventions = false;

	/// <summary>
	/// By default, the scanner will include the calling assembly as part of the scanning process.
	/// Disable this if you want to exclude the calling assembly.
	/// </summary>
	public void DisableCallingAssembly() => Constants.IncludeCallingAssembly = false;

	/// <summary>
	/// By default, the scanner will include classes inheriting ILSCoreDtoMappers as part of the scanning process.
	/// Mappers are in form of <c>YourDtoClassMapper : ILSCoreDtoMapper&lt;SourceClass, YourDto&gt;</c>.
	/// Mappers are used to map the source class to the dto class with simple <c>source.ToDto&lt;SourceClass, YourDto&gt;()</c> method.
	/// </summary>
	public void DisableLSCoreDtoMappers() => Constants.IncludeLSCoreMappers = false;

	/// <summary>
	/// By default, the scanner will include classes inheriting LSCoreValidatorBase as part of the scanning process.
	/// Validators are used to validate object properties against the rules defined in the validator class.
	/// Validators are in form of <c>YourClassValidator : LSCoreValidatorBase&lt;YourClass&gt;</c>.
	/// To validate an object, simply call <c>object.Validate()</c> extension from LSCore.Domain.
	/// If validation fails, LSCoreBadRequestException will be thrown.
	/// You can auto process these exceptions by using LSCoreHandleExceptionMiddleware.
	/// </summary>
	public void DisableLSCoreValidators() => Constants.IncludeLSCoreValidators = false;

	/// <summary>
	/// Define a predicate to filter the assemblies and executables that will be scanned.
	/// Rules defined here are applied after the default rule which is to scan all assemblies starting with the project root name.
	/// </summary>
	/// <param name="predicate"></param>
	public void SetShouldScanAssemblyPredicate(Func<Assembly, bool> predicate) =>
		Constants.ShouldScanAssemblyPredicate = predicate;
}
```