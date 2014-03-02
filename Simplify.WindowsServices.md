Provides `BasicServiceBase`, `MultiTaskServiceBase`, `SingleTaskServiceBase` windows-services base classes, `ServiceInstallerBase` installation base class.

## Windows-service base classes
### BasicServiceBase example

BasicServiceBase class is best suitable for services which is working without timers, for example, TCP server or client.

#### Service.cs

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
		// doing some actions, for example, open a TCP listener in asynchronous way

		return true;
	}
}
```

#### Program.cs

```csharp
static void Main()
{
	ServiceBase.Run(new Service());
}
```

### SingleTaskServiceBase example

`SingleTaskServiceBase` class is best suitable for one-thread operations which is working by timer.
In Initialize event you should call `InitializeTimer` method to set timer points, when the `Work` event should be raised.

`OnWork` method will be executed in a separated thread.

You can set time points when the `Work` event will be raised or set specified interval:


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

#### Service.cs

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
