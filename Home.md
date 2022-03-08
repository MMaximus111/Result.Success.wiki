Result.Success✔️ is a simple .NET library that helps to unify all action results. Cross-platform, supporting `netstandard2.1`.

Simple implementation of the result pattern. You can wrap your API response, method, whatever you want in it. Unification of the result always allows you to distinguish clearly between the success of an operation and an error, and also return an object with data in case of success.

## Setup

Install the package via NuGet first:
`Install-Package Result.Success`

Result.Success has no dependencies. 

## Basics

`Result` is a simple class, that can contain Error object or success Data. If Error object is null, the result is success.

`Result<T>` is inheritor from Result, use this class when you want to return data in case of success.

`Error` is a simple error wrapper class. It can contain error message and a collection of detail error. 

`Data` property is optional and can be null even if result is success.

`IsSuccess` property - the main indicator of result. Use it to determine if the result is successfull or not.

`Warnings` - optional collection of warning messages. You can return warnings only with success result.

`ToActionResult()` method - converts your result to IActionResult.

## Notes

* Successfull result can optionally contain `Data` (if it generic type) and list of warnings.
* Successfull result always have null `Error` object.
* Error result always contain not null `Error` object.
* Every `Error` object can contain detail errors collection inside, it can help you to detalize your error.
* `ErrorId` property is optional. Use it when you want to determine the error. 
* `Error` can contain `MessageParams` - dictionary of objects which will provide an extended opportunity to detail the error.
* All objects in library has data annotation attributes, it can help you with protobuf serialization.

## Samples

```csharp
public static void Main(string[] args)
{
    Result myResult = Result.Success();
    
    if(myResult.IsSuccess)
    {
        Console.WriteLine("My result is success");
    }
}
```

```csharp
public Result<Order> CreateOrder(int productId)
{
    if(productId < 0)
    {
        return Result<Order>.Error("Failed to create order", "Product identified shouldn't be less than zero");
    }

    return Result<Order>.Success(new Order(productId));
}
```

```csharp
public Result<User> CreateUser(string name)
{
    if(name is null)
    {
        return Result<User>.Error("Failed to create user", "User name shouldn't be null");
    }
    
    User user = userService.Create(name);

    Result<User> result = Result<User>.Success(user);

    result.AddWarnings("User created, but not activated");

    return result;
}
```

```csharp
[HttpPost]
[Produces(typeof(Result<OrderDto>))]
public async Task<IActionResult> CreateOrderAsync([FromBody] OrderCreateDto dto)
{
    Result<OrderDto> result = await OrderService.CreateOrderAsync(dto);
            
    return result.ToActionResult((int)HttpStatusCode.Created);
}
```

***
