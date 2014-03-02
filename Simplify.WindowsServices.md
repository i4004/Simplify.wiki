Provides `BasicServiceBase`, `MultiTaskServiceBase`, `SingleTaskServiceBase` windows-services base classes, `ServiceInstallerBase` installation base class.

## Windows-service base classes
### BasicServiceBase

BasicServiceBase class is best suitable for services which is working without timers, for example, TCP server or client.

#### Example

##### Service.cs

```csharp
public class Service : BasicServiceBase
{
	public Service()
	{
		Initialize += LoadSettings;
		Run += OnRun;
	}

	private bool LoadSettings()
	{
		// Loading settings

		return true;
	}

	public static bool OnRun()
	{
		// doing some action, for example, open a TCP listener in asynchronous way
		// OnRun method will be called only once

		return true;
	}
}
```

##### Program.cs

```csharp
static void Main()
{
	ServiceBase.Run(new Service());
}
```

### SingleTaskServiceBase

`SingleTaskServiceBase` class is best suitable for one-threaded operations which is working by timer.
In `Initialize` event you should call `InitializeTimer` method to set a timer points when the `Work` event should be raised.

`OnWork` method will be executed in a separated thread.

You can set a time points when the `Work` event will be raised or set a specified interval:

Settings time points:
```csharp
InitializeTimer("12:00, 18:45");
```
```csharp
var timePoints = new List<DateTime>();
...
InitializeTimer(timePoints);
```
or

settings interval (in milliseconds)
```csharp
InitializeTimer(0, 1000);
```

#### Example

##### Service.cs

```csharp
public class Service : SingleTaskServiceBase
{
	public Service()
	{
		Initialize += LoadSettings;
		Work += OnWork;
	}

	private bool LoadSettings()
	{
		InitializeTimer("12:00, 18:45");

		return true;
	}

	private void OnWork(object state)
	{
		// doing some periodical work
	}
}
```
