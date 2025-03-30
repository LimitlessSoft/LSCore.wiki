# Description
Simple way to sort and page REST requests / responses

# Packages used
 - [LSCore.SortAndPage.Contracts](https://www.nuget.org/packages/LSCore.SortAndPage.Contracts) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.SortAndPage.Contracts?style=flat)
 - [LSCore.SortAndPage.Domain](https://www.nuget.org/packages/LSCore.SortAndPage.Domain) ![NuGet Version](https://img.shields.io/nuget/v/LSCore.SortAndPage.Domain?style=flat)

# Implementation
Define enum which will contain all rules by which you allow sorting. Example:
```
public enum ProductsSortColumn
{
	Id,
	Name
}
```

Define sorting implementation which will be followed for each of allowed sorting rule:
```
public static Dictionary<
	ProductsSortColumn,
	LSCoreSortRule<ProductEntity>
> ProductsSortColumnCodesRules =
	new()
	{
		{ ProductsSortColumn.Id, new LSCoreSortRule<ProductEntity>(x => x.Id) },
		{ ProductsSortColumn.Name, new LSCoreSortRule<ProductEntity>(x => x.Name) }
	};
```

Inherit `LSCoreSortableAndPageableRequest` on your request class:
```
public class ProductsGetAllRequest : LSCoreSortableAndPageableRequest<ProductsSortColumn>;
```

And now inside your implementation call `.ToSortedAndPaged()`:
```
public LSCoreSortedAndPagedResponse<ProductDto> GetAll(ProductsGetAllRequest request) =>
	productRepository
		.GetAll()
		.ToSortedAndPagedResponse<ProductEntity, ProductsSortColumn, ProductDto>(
			request,
			SortColumnRules.ProductsSortColumnCodesRules,
			x => x.ToMapped<ProductEntity, ProductDto>() // this parameter is mapper. You can map inline or not use it at all
		);
```