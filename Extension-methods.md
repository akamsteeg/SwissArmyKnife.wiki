# Introduction

SwissArmyKnife contains a collection of useful performance-optimised [extension methods](https://msdn.microsoft.com/en-us//library/bb383977.aspx) to make the life of a programmer easier. They're simplifying operations like formatting strings or comparing an object against multiple values.

# Usage
Just add a `using` to your C# or Visual Basic file:

```csharp
using SwissArmyKnife.Extensions;
```

# Overview

* [`String`](https://github.com/akamsteeg/SwissArmyKnife/wiki/String-extension-methods)
 * [`FormatWith()`](https://github.com/akamsteeg/SwissArmyKnife/wiki/String-extension-methods#formatwith)
* `StringBuilder`
 * `AppendFormatLine()`
* `object`
 * `IsAnyOf()`
* `IComparable`
 * `IsBetween()`
* `Stopwatch`
 * `GetElapsedAndRestart()`
* `Stream`
 * `Reset()`