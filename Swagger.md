## How to add swagger to .NET core Web project
### Issue: I want to add swagger to .NET core project and document my API.
1. Install swagger package Swashbuckle.AspNetCore
2. Register and configure swagger generator

```csharp
       services.AddSwaggerGen(c =>
            {
                c.SwaggerDoc("v1",
                    new Info
                    {...

```
3. Add `UseSwagger `and `UseSwaggerUI `middlewares


4. Set swagger UI options to meet your requirements. i.e:

```csharp
       app.UseSwaggerUI(c =>
            {
                c.SwaggerEndpoint("/swagger/v1/swagger.json", "My Demo API");
                c.RoutePrefix = string.Empty;
            });
```
5. Start the application and go to /Swagger endpoint to see the Swagger UI

## How to add description from XML markup to Swagger UI.
### Issue: I put summary section to my action method. I want to see this on the Swagger UI page

1. Call `IncludeXmlComments   `extension method of  SwaggerGenOptions during swagger configuration.
```csharp
       app.UseSwaggerUI(c =>
            { //other configuration
             var xmlFile = $"{System.Reflection.Assembly.GetExecutingAssembly().GetName().Name}.xml";
             var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
             c.IncludeXmlComments(xmlPath);
```  
Put the name of the .xml file which will be automatically generated.

2. Enable GenerateDocumentationFile in csproj file.

```xml
     <PropertyGroup>
     <GenerateDocumentationFile>true</GenerateDocumentationFile>
     </<PropertyGroup>
```
## How to add status codes produced by API to swagger UI.
### Issue: I call API from Swagger UI and want to know which response status code and data type it should return
1. Add ProducesResponseType
```c#        
        [ProducesResponseType(404)]
        [ProducesResponseType(201)]
        [ProducesResponseType(500)]
        [HttpPost]
        public void Post([FromBody] string value)
        {
           ...
        }
```
2. Put Type of returned data for particular status code e.g:
```C#
 [ProducesResponseType(typeof(CarResponse), 200)]
```
3. Use DefaultApiConvention which aggregates all ResponseTypes for particular method e.g:
```c#
// PUT api/book/5
        [ApiConventionMethod(typeof(DefaultApiConventions),nameof(DefaultApiConventions.Put))]
```
4. Create own CustomApiConvention
Create static class defined static empty method with appropriate attributes
```c#
      public static class CustomApiConvention
      {
        [ProducesResponseType(StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status208AlreadyReported)]
        [ProducesResponseType(StatusCodes.Status508LoopDetected)]
        [ApiConventionNameMatch(ApiConventionNameMatchBehavior.Prefix)]
        public static void MySpecialConvention([ApiConventionNameMatch(ApiConventionNameMatchBehavior.Suffix)]int id)
        {
        }
```
Use ApiConventionMethod for particular action method passing type of our custom convention and name of the method.

```c#
     [ApiConventionMethod(typeof(CustomApiConvention), "MySpecialConvention")]
     [HttpGet("{id}")]
     public ActionResult<ResponseModel> Get(int id)
```

## How to add additional inputs and description on Swagger UI page
### Issue: I want to add additional input field (for example for Bearer token) when using Swagger UI.
Solve: It can be achieved by using `IOperationFilter` interface from Swagger package.
1. Create class implementing `IOperationFilter`
2. implement:
```c#
void Apply(Operation operation, OperationFilterContext context)
```
3. Use  `operation.Parameters.Add` to create and add new parameter. e.g:
```c#
 operation.Parameters.Add(
                new BodyParameter
                {
                    Description = "Bearer token",
                    @In = "Header",
                    Name = "Authorization",
                    Required = false,
                    Schema = new Schema { Type = "string" }
                });
```
4. Use operation.Summary and operation.ExternalDocs to extend the description:

```c#
    operation.Summary = "My example summary";
    operation.ExternalDocs = new ExternalDocs { Description = "Tokens", Url = "https://swagger.io/docs/specification/authentication" };
