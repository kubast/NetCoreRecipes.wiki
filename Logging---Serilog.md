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