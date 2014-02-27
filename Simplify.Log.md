Provides `ILogger` interface and `Logger` class for file-based log.

### General usage
`Logger.Default` ambient context provides default logger.

* By default, of no Logger configuration exist in config file, data will be written to `Logs.log` file in current directory (calling assembly location), or web-site root for APS.NET web-sites and WCF services, If a log file size will exceed a limit of 5 mb, then it will be cleaned.

#### App.config configuration examples:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<configuration>
	<configSections>
		<section name="Logger" type="System.Configuration.NameValueSectionHandler, System, Version=1.0.5000.0,Culture=neutral, PublicKeyToken=b77a5c561934e089"/>
	</configSections>
	
	<!-- Override log file name and use relative path by default -->
	<Logger>
		<add key="FileName" value="MyLog.log"/>
	</Logger>
</configuration>
```
```xml
	<Logger>
		<!-- Override log file name and use full path type -->
		<add key="FileName" value="C:\Logs\MyApp.log"/>
		<add key="PathType" value="FullPath"/>

		<!-- Maximum file size in KB -->
		<add key="MaxFileSize" value="5000"/>

		<!-- Sends a copy of a data written to the log file in to trace (visual Studio output window) -->
		<add key="ShowTraceOutput" value="true"/>
	</Logger>
```
### Custom usage
`Logger` can be instantiated with specified settings section in config file.
Fo example, from MyLoggerSettings section in config file:
```csharp
var logger = new Logger("MyLoggerSettings");
```
```xml
<?xml version="1.0" encoding="UTF-8"?>

<configuration>
	<configSections>
		<section name="MyLoggerSettings" type="System.Configuration.NameValueSectionHandler, System, Version=1.0.5000.0,Culture=neutral, PublicKeyToken=b77a5c561934e089"/>
	</configSections>
	
	<!-- Override log file name and use relative path by default -->
	<MyLoggerSettings>
		<add key="FileName" value="MyLog.log"/>
	</MyLoggerSettings>
</configuration>

