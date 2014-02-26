Assembly content:

* `ILogger` interface and `Logger` class for file-based log.

### General usage
`Logger.Default` ambient context provides default logger

* By default, data will be written to `Logs.log` file in current directory (calling assembly directory), or web-site root for APS.NET web-sites and WCF services, if a log file size will exceed limit of 5 mb, then it will be cleaned.

* If `Logger` section will be available in `App.config` or `Web.config` file, then logger will loads configuration from that section.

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

		<!-- Sends all the data written to log file to trace (visual Studio output window) -->
		<add key="ShowTraceOutput" value="true"/>
	</Logger>
```
### Custom usage
Creates the logger with settings from MyLoggerSettings section in config file:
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

