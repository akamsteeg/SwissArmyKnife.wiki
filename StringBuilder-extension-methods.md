# Overview

SwissArmyKnife adds the following extension methods to [`StringBuilder`](https://msdn.microsoft.com/en-us/library/system.text.stringbuilder(v=vs.110).aspx):

* [`AppendFormatLine()`](#appendformatline)

# AppendFormatLine()

Although the `StringBuilder` in `System.Text` has a [`AppendFormat()`](https://msdn.microsoft.com/en-us/library/system.text.stringbuilder.appendformat(v=vs.110).aspx) and a [`AppendLine()`](https://msdn.microsoft.com/en-us/library/system.text.stringbuilder.appendline(v=vs.110).aspx) method it lacks a `AppendFormatLine()` method to add formatted lines. This means you have to use `AppendFormat()` or `AppendLine()` tricks to append new formatted lines:

```csharp
var sb = new StringBuilder();

sb.AppendFormat("Lorem {0} dolor {1} amet {2}", "ipsum", "sit", Environment.NewLine);
// or
sb.AppendLine(string.Format("Lorem {0} dolor {1} amet", "ipsum", "sit"));
```

With SwissArmyKnife's `AppendFormatLine()` you can just do the following:

```csharp
var sb = new StringBuilder();

sb.AppendFormatLine("Lorem {0} dolor {1} amet", "ipsum", "sit");