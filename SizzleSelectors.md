# Sizzle Selectors

Sizzle is a selector engine which jQuery uses for finding elements but it can be used also without jQuery. `Selenium.WebDriver.Extensions.Sizzle` library constains the implementation of Sizzle selector that allows to run Sizzle-based searches on Selenium. To have access to Sizzle selector you need to reference the proper `By` class. The easiest method to do that is by adding following directive.

```csharp
using By = Selenium.WebDriver.Extensions.Sizzle.By;
```

You can then use Sizzle selectors in a similar way as build-in Selenium selectors.

```csharp
var result = driver.FindElement(By.SizzleSelector("div:visible"));
```