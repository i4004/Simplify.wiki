# How to use Simplify.DI as IOC container in AspNetCore projects

In your `Startup.cs` add this method

```cs
public IServiceProvider ConfigureServices(IServiceCollection services)
{
    var provider = new MicrosoftDependencyInjectionDIProvider { Services = services };

    DIContainer.Current = provider;

    // Your registrations here (both via service or DIContainer.Current.Register)

    return provider.ServiceProvider;
}
```
