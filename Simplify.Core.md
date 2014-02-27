Simplify.core provides `IAssemblyInfo` interface and `AssemblyInfo` class to get assembly information.

### General usage
`AssemblyInfo.Entry` ambient context provides `IAssemblyInfo` interface with information about Entry assembly.

### Custom usage
`AssemblyInfo` can be instantiated to get specified assembly information:
```csharp
 var assemblyInfo = new AssemblyInfo(Assembly.GetAssembly(typeof(SomeClass)));
```

