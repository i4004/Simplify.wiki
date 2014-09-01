Provides `DIContainer.Current` ambient context as centralized IOC container.
Provides Interfaces for creation IOC container providers(wrappers).

Using `DIContainer.Current` and respective container provider you can switch between any IOC container without rewriting your code.
Also as a centralized IOC container you can use it for building, for example, some framework which needs to use constructor injection and at the same time use it by that framework user ([example using it in framework](https://github.com/i4004/AcspNet/tree/develop)).

Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.DI/)

By default `DIContainer.Current` initialized with `DryIocDIProvider` container provider (**Unstable!**)

Another container providers available for:
* [SimpleInjector](https://github.com/i4004/Simplify/tree/master/src/Simplify.DI.Provider.SimpleInjector), Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.DI.Provider.SimpleInjector/)
* [CastleWindsor](https://github.com/i4004/Simplify/tree/master/src/Simplify.DI.Provider.CastleWindsor), Available at NuGet as [binary package](https://www.nuget.org/packages/Simplify.DI.Provider.CastleWindsor/)