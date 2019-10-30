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

1.Call `IncludeXmlComments   `extension method of  SwaggerGenOptions during swagger configuration.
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