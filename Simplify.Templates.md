Provides `ITemplate` interface and `Template` class for working with text templates.

### Basic example
Loading a template from a file located in a calling assembly location directory:
```csharp
var tpl = Template.Load("TestTemplate.tpl");
```

The TestTemplate.tpl file:
```html
<html>
<body>
<div>{SomeVariable}</div>
<div>{Items}</div>
</body>
```

Setting a data into template variables:
```csharp
tpl.Set("SomeVariable", "footext");

tpl.Add("Items", "1")
.Add("Items", "2")
.Add("Items", "3");

```

Getting the template text:
```csharp
var str = tpl.Get();
```

`str` will contain:
```html
<html>
<body>
<div>footext</div>
<div>123</div>
</body>
```

### Additional usage
* Loading a template from an assembly embedded resources by:
`var tpl = Template.FromManifest("FilePath.Filename.tpl");`
* Loading a template from a string:
`var tpl = new Template("some string", false);`
* Loading a template from specified assembly embedded resources by:
`var tpl = new Template(Assembly.GetAssembly(typeof (SomeClass)), "FilePath.Filename.tpl");`
* Loading a template from full path:
`var tpl = new Template("C:\\Templates\\FilePath.Filename.tpl"));`


## Template localization
Localization resources shoube