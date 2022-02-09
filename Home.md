Result.Success is a simple .NET library that helps to unify all action results. Cross-platform, supporting `netstandard2.1`.

## Setup

Install the package via NuGet first:
`Install-Package Result.Success`

Result.Success has no dependencies. 

Result.success is a simple implementation of the result pattern, you can wrap your API response, method, whatever you want in it. Unification of the result allows you to always clearly distinguish between the success of an operation and an error, and also return an object with data in case of success.

## Basics

`Result` is a simple class, that can contain `Error` object or success data. If `Error` object is null, the result is success.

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