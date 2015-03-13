# Core Selectors

Selenium.WebDriver.Extensions.Core library constains the implementation of wrappers for all of the build-in selenium selector types which are: `ClassName`, `CssSelector`, `Id`, `LinkText`, `PartialLinkText`, `Name`, `TagName` and `XPath`. The purpose of the wrapper is to allow nesting those selectors as a context for new selector types as the wrapped selector implement a shared `ISelector` interface.

To have access to those wrapped selector types you need to reference the proper `By` class. The easiest method to do that is by adding following directive.

```csharp
using Selenium.WebDriver.Extensions.Core;
using By = Selenium.WebDriver.Extensions.Core.By;
```

You can then use those selectors as if they were build-in Selenium selectors.

```csharp
var result = driver.FindElement(By.Id("myId"));
```

# `QuerySelector`
Query selector is the underlying selector for all CSS selections this library performs. You can also invoke searches using this selector by a invoking a new method from the `By` class.

```csharp
var results = driver.FindElements(By.QuerySelector("div"));
```

You can also specify the context of the query selector. You can do it by passing an instance of `ISelector`

```csharp
var baseSelector = By.Id("myId"); // this has to be a ISelector implementation
var results = driver.FindElements(By.QuerySelector("div", baseSelector));
```

or by specifying the JavaScript element as a string

```csharp
var results = driver
    .FindElements(By.QuerySelector("div", "document.getElementById('myId')"));
```