# Overview

SwissArmyKnife adds the following extension methods to [`Stream`](https://msdn.microsoft.com/en-us/library/system.io.stream(v=vs.110).aspx):

* [`Reset()`](#reset)

# Reset()

A `Stream` doesn't have a built-in method to reset the pointer to the beginning, you have to use `Seek()`:

```csharp
using (var ms = new MemoryStream())
{
    ms.Seek(0, SeekOrigin.Begin);
}
```

The `Reset()` extension methods simplifies this and makes it easier to read:

```csharp
using (var ms = new MemoryStream())
{
    ms.Reset();
}
```