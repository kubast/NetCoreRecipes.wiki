## How to add swagger to .NET core Web project
### Issue: I want to add swagger to .NET core project and document my API.
1. Install swagger package Swashbuckle.AspNetCore
2. Register and configure swagger generator


       services.AddSwaggerGen(c =>
            {
                c.SwaggerDoc("v1",
                    new Info
                    {...


3. Add `UseSwagger `and `UseSwaggerUI `middlewares


4. Set swagger UI options to meet your requirements. i.e:



       app.UseSwaggerUI(c =>
            {
                c.SwaggerEndpoint("/swagger/v1/swagger.json", "My Demo API");
                c.RoutePrefix = string.Empty;
            });

5. Start the application and go to /Swagger endpoint to see the Swagger UI