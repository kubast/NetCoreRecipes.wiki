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


