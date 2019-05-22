# How to use Simplify.DI as IOC container in AspNetCore projects

Install [Simplify.DI.Provider.Microsoft.Extensions.DependencyInjection](https://www.nuget.org/packages/Simplify.DI.Provider.Microsoft.Extensions.DependencyInjection/) nuget package

In your `Startup.cs` add this method

```cs
public IServiceProvider ConfigureServices(IServiceCollection services)
{
    var provider = new MicrosoftDependencyInjectionDIProvider { Services = services };

    DIContainer.Current = provider;

    // Your registrations here (both via services or DIContainer.Current.Register)

    return provider.ServiceProvider;
}
```
