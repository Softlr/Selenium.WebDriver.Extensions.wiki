Version 3 is currently work in progress. No release date has been set yet.

The features of V3 include:
* .NET 4.6 support added, .NET 3.5 support dropped (and .NET 3.5 hacks removed).
* C# 6 language features utilized.
* Better performance due to lack of hacks and refactoring of the library.
* StyleCop replaced by StyleCop.Analyzers which integrates with Roslyn better.
* DRY improvements - [PostSharp](http://doc.postsharp.net/contracts) contracts utilized.
* Code documentation files added to NuGet package.
* Fluent assertions utilized in tests.
* Integration tests for Microsoft Edge added.
* Extension name reverted to `Selenium.WebDriver.Extensions` so that it is not confusing that this package comes from a different vendor