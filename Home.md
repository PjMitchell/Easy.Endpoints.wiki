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
