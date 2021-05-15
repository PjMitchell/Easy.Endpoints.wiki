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
