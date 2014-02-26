Assembly content:

* `IAssemblyInfo` interface and `AssemblyInfo` class to get assembly info.

### General usage
`AssemblyInfo.Entry` ambient context provides `IAssemblyInfo` interface with information about Entry assembly, can be overwritten.

### Custom usage
Gets the specified assembly information:
```csharp
 var assemblyInfo = new AssemblyInfo(Assembly.GetAssembly(typeof(SomeClass)));
```

