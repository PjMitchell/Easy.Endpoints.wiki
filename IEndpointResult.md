```csharp
public interface IEndpointResult
{
    ValueTask ExecuteResultAsync(HttpContext context, EndpointOptions options);
}
```
Some predefined helpers are available
```csharp
EndpointResult.Completed()
```
Indicates that no further modification of the context is required by the endpoint
```csharp
EndpointResult.StatusCode(int statusCode)
```
Just updates the status code. Note you cannot use this after writing to the HttpContext body

```csharp
EndpointResult.Ok<T>(T body)
```
Ok, with json body

```csharp
EndpointResult.Json<T>(T body, int statusCode)
```
Json body with specific status code