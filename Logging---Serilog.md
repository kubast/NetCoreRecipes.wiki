## Serilog
### Issue: I want to add serilog with basic configuration to my web project.
1. Install Serilog package from nuget
2. Install additional serilog sink from nuget which is dedicated for required logging output. 
Add Serilog.Sinks.Console to use console as an logging output.
3. Create logger in Main (Program.cs):
```c#
        public static void Main(string[] args)
        {
            Log.Logger = new LoggerConfiguration()
                .WriteTo.Console()
                .CreateLogger();
``
In above example we used .WriteTo.Console to forward the logging to console. This extension method comes from the sink we already installed.
### Issue: I want to use serilog logger in my controller 
1. Create logger in main.cs  as described previously.
2. Register Logger as singleton in startup.cs
```c#
  services.AddSingleton(Log.Logger);
```
3. Inject ILogger into controller
```c#
        private readonly ILogger _logger;
        public ValuesController(ILogger logger)
        {
            _logger = logger;
        }
```
4. Use one of the ILogger methods to log the message
```c#
 _logger.Information("message....")
 _logger.Warning("warning message...")
```
### Issue: I want to control what kind of logs are written to output.
Serilog provides LogEventLevel enum which can be used to set which logs can be recorded.
1. Use restrictedToMinimumLevel parameter in .Console (or other depends on installed and used sink)
2. Set the minimum level
```c#
 Log.Logger = new LoggerConfiguration()
                .WriteTo.Console(Serilog.Events.LogEventLevel.Warning)
                .CreateLogger();
```
### Issue: I want to store logs also in file.
1. Install dedicated sink: Serilog.Sinks.RollingFile
2. Use .WriteTo.RollingFile giving the path to the file
```c#
 .WriteTo.RollingFile("logdDir\\log.txt")
```
3. Set restrictedToMinimumLevel if necessary or other parameters e.g: outputTemplate
```c#
.WriteTo.RollingFile("logdd\\log.txt", LogEventLevel.Error)
```
### Issue: I want configure serilog in appsetting.json
1. Add the following section in appsetting:
```json
  "Serilog": {
    "MinimumLevel": {
      "Default": "Debug",
      "Override": {
        "System": "Information"
      }
    },
    "WriteTo": [
      {
        "Name": "Console"
      },
      {
        "Name": "RollingFile",
        "Args": {
          "pathFormat": "Logs\\log.txt"
        }
      }
    ]
  }
```
2. Install Serilog.AspNetCore package
3. Create IConfigurationRoot instance in Program class
```c#
private static readonly IConfigurationRoot Configuration = new ConfigurationBuilder()
            .SetBasePath(Path.GetDirectoryName(typeof(Program).Assembly.Location))
            .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
            .AddJsonFile($"appsettings.{Env}.json", optional: true)
            .AddEnvironmentVariables()
            .Build();
```
2. Use ReadFrom.Configuration(Configuration)
```c#
  Log.Logger = new LoggerConfiguration()
       //.WriteTo.Console()   <-- Not needed - This is now set in json file
         .ReadFrom.Configuration(Configuration)
         .CreateLogger();
```
### Issue: I want to have additional information in logs. For example machine name etc.
Solve: Use LoggerConfiguration.Enrich property to get LoggerEnrichmentConfiguration and one of its extension available in 
       from nuget or write own custom enricher.
1. Add Serilog.Enrichers.Environment from nuget 
2. Use Enricher in serilog configuration
```c#
            Log.Logger = new LoggerConfiguration()
                .WriteTo.Console()
                .Enrich.WithMachineName() //from nuGet
```
3. Add parameter using string interpolation to the message template. Look into particular enrichment description to find out what fields are available.

```c#
  Log.Information("Start Application {MachineName}"); 
```
### Issue: I want to have additional information in logs but Enrichers from nuget are not sufficient
Solve: Write custom enrichers
1. Create class implementing ILogEventEnricher
```c#
 public class MyCustomLogEnricher : ILogEventEnricher
    {
        public void Enrich(LogEvent logEvent, ILogEventPropertyFactory propertyFactory)
        {
```
2. Create property with the name and value. for example:
```c#
var prop = propertyFactory.CreateProperty("AppInfo", Assembly.GetExecutingAssembly().GetName().Name
```
3. Use LogEvent.AddPropertyIfAbsent( 'createdPropery') in void Enrich method 
```c#
 logEvent.AddPropertyIfAbsent(prop);
```
4.Use :
```c#
   .Enrich.With<MyCustomLogEnricher> or
```
5. Use nicer approach writing dedicated extension method of LoggerEnrichmentConfiguration
```c#
public static LoggerConfiguration WithMyCustomEnricher(this LoggerEnrichmentConfiguration enrich)
        {
            if (enrich == null)
            {
                throw new ArgumentNullException(nameof(enrich));
            }

            return enrich.With<MyCustomLogEnricher>();
        }
```
```c#
   .Enrich.WithMyCustomEnricher()
```

6. Now an enricher is added but we must indicate where  and how the new parameter will be logged. So the template need to be provided into sink method. (appInfo is the name of parameter we added in previous steps)
```c#
var outputTemplate = "[{Timestamp:HH:mm:ss} --> {Level:u3}] {Message:lj}  {AppInfo}{NewLine}{Exception}";
...
.WriteTo.Console(LogEventLevel.Verbose, outputTemplate)

```
### Issue: I want to add my custom enricher as in previous tips but want to configure it in appsetting
[See source](https://github.com/stogad/NetCoreRecipes/commit/312b62f1b61b801a055adaac7a2cacc52abd6df1)
1. Use  `.ReadFrom.Configuration(Configuration)` (see one of the above recipes) 
2. Add the serilog configuration  to json confoguration file (see one of the above recipes)
3. Extend serilog section as follow:
 ```c#
"Serilog": {
    "Using": [ "Serilog.Sinks.Console", "Serilog.Enrichers.Environment", "Serilog.Sinks.RollingFile", "SerilogDemo" ],
```
This inform serilog which sink and enrichers need to be loaded. Add also your assembly name
4.Extend serolog cobnfiguration section by adding enrichers table
  ```json
"Enrich": [ "WithAppInfo" ],
```
5. Extend Console (or other Sink) section to use custom output template
```json
 "Name": "Console",
        "Args": {
          "outputTemplate": "{Timestamp:HH:mm:ss} {Level:u3}]{MachineName} {Message:lj} Added by enricher -> {AppInfo}{NewLine}{Exception}"
        }
```

### Is it possible to integrate Serilog with Elastic (ELK) Stack - Elastic Search and Kibana
Answer: Yes
1. Install nuget package Serilog.Sinks.ElasticSearch
2. Modify Serilog Configuration to use elk sink
`   .WriteTo.Elasticsearch(`
3. Provide ElasticsearchOptions with your url to elastic search instance and optionally other parameters like LogEventLevel
```c#
    .WriteTo.Elasticsearch(new ElasticsearchSinkOptions(new Uri("http://localhost:9200"))
                {
                    AutoRegisterTemplate = true,
                    MinimumLogEventLevel = LogEventLevel.Error,
                })
```
4. Add some logging inside your application and check if the appropriate index has been created
_logger.Error("Move to ElasticSearch logstash");