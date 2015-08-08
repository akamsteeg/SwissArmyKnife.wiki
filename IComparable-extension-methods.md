# Overview

SwissArmyKnife adds the following extension methods to [`IComparable<T>`](https://msdn.microsoft.com/en-us/library/4d7sx9hd(v=vs.110).aspx):

* [`IsBetween()`](#isbetween)

# IsBetween()

The `IsBetween()` extension method makes it easier to determine whether a value falls within a range or not. Without it you have to write the following code:

```csharp
var example = 2;

if (example >= 1 && example <= 3)
{
   // do something
}
```

`IsAnyOf()` shortens this to:

```csharp
var example = 2;

if (example.IsBetween(1,3))
{
   // do something
}
```