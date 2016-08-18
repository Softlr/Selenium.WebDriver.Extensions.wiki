# Version 3
Version 3 is currently work in progress. No release date has been set yet.

The features of V3 include:
* .NET 4.6 support added, .NET 3.5 support dropped (and .NET 3.5 hacks removed)
* Code migrated to C# 6.
* Faster performance due to lack of hacks and refactoring of the library.
* StyleCop replaced by StyleCop.Analyzers which better integrates with Roslyn.
* DRY improvements - [PostSharp](http://doc.postsharp.net/contracts) data contracts utilized.
* Documentation files distributed within NuGet package.
* Fluent assertions utilized in tests.
* Integration tests for Microsoft Edge added.