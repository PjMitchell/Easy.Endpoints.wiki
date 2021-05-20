# Easy.Endpoints
Aspnetcore endpoints without the controller. Define individual endpoint and endpoint handlers.

## Install
```
dotnet add package Easy.Endpoints
```


## Setup
Add Easy.Endpoint services  
```csharp
    services.AddRequestEndpoints();
```
Add Easy.Endpoint to the application builder  
```csharp
app.UseEndpoints(endpoints =>  
  {  
    endpoints.AddEasyEndpoints();  
  });
```

Will scan for implementations of IEndpoint, and IEndpointHandler and wire them into routing

## IEndpoint
```csharp
public interface IEndpoint  
{  
    Task HandleRequestAsync(EndpointContext endpointContext);  
}  
```

## Routing
Can apply routing and methods via attributes.

```csharp
[Get("TestRoute/{id:int}")]
public class SampleEndpoint : IEndpoint
{  
    Task HandleRequestAsync(EndpointContext endpointContext);  
}  
```
Default routing pattern is "[endpoint]".  
Conventions:
* [endpoint] Endpoint Name trimmed for verb and Endpoint e.g
  * GetPeopleEndpoint: GET: [endpoint] = People, 
  * PostPeopleEndpointHandler: POST: [endpoint] = People
* [controller] Defined by [EndpointController("ControllerName")]
* [type] Defined when using generic endpoints  

### Generic handler
Can declare generic handlers that can build routes for types  
POST: /Animal/Cow  
POST: /Animal/Dog  
```csharp
[EndpointController("Animal")]
[KnownTypes("Cow", typeof(Cow))]
[KnownTypes("Dog", typeof(Dog))]
[Post("[controller]/[type]")]
public class AnimalEndpointHandler<TAnimal> : IJsonEndpointHandler<TAnimal, string> where TAnimal : IAnimal
{
    public Task<string> HandleAsync(TAnimal body, CancellationToken cancellationToken)
    {
        return Task.FromResult(body.Says());
    }
}
``` 