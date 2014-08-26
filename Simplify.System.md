Provides `IAssemblyInfo` interface and `AssemblyInfo` class to get assembly information.

With `AssemblyInfo` you can get assembly version, product name, description, copyright, company name information.

### General usage
`AssemblyInfo.Entry` static ambient context provides information about Entry assembly.

### Custom usage
`AssemblyInfo` can be instantiated to get specified assembly information:
```csharp
 var assemblyInfo = new AssemblyInfo(Assembly.GetAssembly(typeof(SomeClass)));
```

