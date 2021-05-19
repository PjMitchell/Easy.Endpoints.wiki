Endpoint handlers are custom interfaces that implements `IEndpointHandler`. 

```csharp
/// <summary>
/// A handler that returns an endpoint result
/// </summary>
public interface IEndpointResultHandler : IEndpointHandler  
{  
    /// <summary>  
    /// Processes endpoint returning an endpoint result;  
    /// </summary>  
    /// <param name="cancellationToken">Request Aborted</param>  
    /// <returns>Endpoint result for request</returns>  
    Task<IEndpointResult> HandleAsync(CancellationToken cancellationToken);  
}  
```
They can use the same attributes as Endpoints. 
```csharp
[ProducesResponseType(200,Type = typeof(People))]  
[ProducesResponseType(404, Type = typeof(void))]  
[Get("People/{id:int}")]  
public class GetPeopleByIdEndpointHandler : IEndpointResultHandler   
{   
    ...
``` 
These `IEndpointHandlers` are invoked by specific `IEndpoints` that are defined by the `EndpointForHandlerDeclarations` property on `EndpointOptions`