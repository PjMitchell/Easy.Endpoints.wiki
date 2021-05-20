## No Response Body
### `IJsonBodyEndpointHandler<TBody>`   
Takes a JSON Body and returns an accepted response

### `IUrlParametersEndpointHandler<TUrlParameterModel>` 
Takes a UrlParameterModel and returns an accepted response

### `IJsonBodyWithUrlParametersEndpointHandler<TBody, TUrlParameterModel>` 
  
Takes a JSON Body and UrlParameterModel and returns an accepted response

## Json Response Body  
###  `IJsonResponseEndpointHandler<TResponse>`  
Return a JSON response with 200 Status code

###  `IJsonResponseWithUrlParametersEndpointHandler<TUrlParameterModel, TResponse>`  
Takes a UrlParameterModel and return a JSON response with 200 Status code  

###  `IJsonBodyAndResponseEndpointHandler<TBody, TResponse>`  
Takes a JSON body and return a JSON response with 200 Status code

###  `IJsonBodyAndResponseWithUrlParametersEndpointHandler<TBody, TUrlParameterModel, TResponse>`  
Takes a JSON body and UrlParameterModel and return a JSON response with 200 Status code