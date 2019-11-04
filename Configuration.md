## How to set and read configuration values outside .cs code
### Issue: I want to store my configuration is separate file as was in (config.web for .NET Framework)
1. Add appsetting.json and optional appsettings{env}.json file to your project where env means environment i.e Development
2. Set your configuration values in json file:
```json  
"DescriptionUrl": "http://localhost:9200",
"Parameters": {
    "Speed": 20,
    "Acceleration": 20,
    "Name": "f1-22"
  }
```
3. Inject IConfiguration i.e.  into Startup class
```c#
public Startup(IConfiguration configuration)
```
4. Read values using indexers
```c#
var url = Configuration["DescriptionUrl"];
```
Use colon to get the child configs:
```c#
var speed = Configuration["Parameters:Speed"];
```
5. Get values using IConfiguration methods: Bind,Get,GetValue:
```c#
 var speed = Configuration.GetValue<int>("Parameters:Speed");

 var section = Configuration.GetSection("Parameters");
 if (section.Exists())
 {
  //get value
  var getValue = section.GetValue(typeof(int), "Speed");
  //bind value
  var bindValue = new Parameters();
  section.Bind(bindValue);
 };
```
6. Use IOptions to easily  inject configuration in other places
Register IOptions<T> and initialize with configuration values where T is our poco describing the configurations
```c#
  services.Configure<Parameters>(Configuration.GetSection("Parameters"));
```
  Inject IOptions<T> into controller or any other place where we want to use out configuration values.
```c#
     private readonly Parameters _parameters;

    public ValuesController(IOptions<Parameters> parameters)
    { 
       _parameters = parameters.Value;
    }
  ```
7. Initialize particular properties separately:
```c#
    services.AddOptions<Parameters>().Configure(o => o.Speed = 2);
```
8. Use postConfgure<T> to overwrite the values:
```c#
   services.AddOptions<Parameters>().Configure(o => o.Speed = 2);

   services.Configure<Parameters>(Configuration.GetSection("Parameters"));
```
9. Retrieve configuration using IOptions directly in ConfigureServices (Startup.cs) method
  Create a new IserviceScope to and then try to resolve the service IOptions<T>
```c#
     using (var scope = services.BuildServiceProvider().CreateScope())
     {
      var configs= scope.ServiceProvider.GetService<IOptions<Parameters>>();
      //....
     }
```
10. Is possible to use (register) separate configuration sets in one application.
Add additional settings in appsetting.json:
```json
"Parameters": {
    "Speed": 20,
    "Name": "f1-22"
  },

"SpecialParameters": {
    "Speed": 200,
    "Name": "x1-PO"
    
  }
```
Use overloaded method `Services.Configure<T>(string name, IConfiguration config)` passing the name of configuration
```c# 
services.Configure<Parameters>("specialconfigs",Configuration.GetSection("SpecialParameters"));
```
Use IOptionsSnapshot<T> instead IOptions<T> to inject values to service/controller
Execute Get method giving the name of configuration provided in the last step.
```c#
     public CarController(IOptionsSnapshot<Parameters> parameters)
     {
         _parameters = parameters.Get("specialconfigs");
     //...
```