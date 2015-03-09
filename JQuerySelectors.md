# jQuery Selectors

`Selenium.WebDriver.Extensions.JQuery` library constains the implementation of jQuery selector that allows to utilize many of jQuery API features in Selenium. To have access to jQuery selector you need to reference the proper `By` class. The easiest method to do that is by adding following directive.

```csharp
using By = Selenium.WebDriver.Extensions.JQuery.By;
```

You can then use jQuery selectors in a similar way as build-in Selenium selectors.

```csharp
var result = driver.FindElement(By.JQuerySelector("div:visible"));
```

# jQuery loading
The library can detect whether jQuery has been loaded on the page being tested and if it's not present it will be automatically loaded. However you can also control which version of the jQuery to use or even provide your own source for the jQuery library which can be useful if you run tests on a machine that doesn't have access to internet.

```csharp
// loads given version
driver.JQuery().Load("1.11.1");

// load given library from URL
driver.JQuery().Load(new Uri("http://myserver.com/jquery-1.11.1.min.js"));
```

# Traversing methods
You can also generate more advances selectors by utilizing the [jQuery API traversing methods](https://api.jquery.com/category/traversing/) straight from the library. And you can even chain those methods as you'd do in JavaScript.

```csharp
var selector = By.JQuerySelector("div").Children().Find(".myClass").Eq(2);
```

# Helper methods
Since jQuery has also a rich API for getting particular type of values from DOM (such as accessing text, value or an attribute), this library also support most of those method by a jQuery helper class.

```csharp
var value = driver.JQuery(By.JQuerySelector("input:first")).Value();
```

The jQuery helper can even create the corresponding `JQuerySelector` instance for you based on the string value so the above example could be shortened to

```csharp
var value = driver.JQuery("input:first").Value();
```

# Setter methods
While Selenium is mostly used for getting the information from the browser into the code, in certain situations (such as setting the test fixture) you may want to use it to somehow alter the information on the browser. And for this purpose you can use the jQuery setter methods. Typically in jQuery when you invoke the method without parameters it serves as a getter, when you pass a parameter to it, it serves as setter. It's similar in this library.

```csharp
var value = driver.JQuery("input:first").Value(); // gets the value
driver.JQuery("input:first").Value("foo"); // sets the value
```

And, quite similar as with jQuery, you can chain the setters

```csharp
driver.JQuery("input:first").Value("foo").AddClass("bar").RemoveClass("baz");
```

On thing to keep in mind in regards to this functionality is that it only supports the most basic type of setters. Setters requiring callbacks and other advanced API methods are not supported.

# Event triggering
Similar to setters, in certain situation you may want to trigger an even via jQuery. You can do this with this extensions library.

```csharp
driver.JQuery("button").Click();
```

As, similarly to setters, event triggers can be chained

```csharp
driver.JQuery("button").MouseOver().Click();
```

On thing to keep in mind in regards to this functionality is that it only supports the most basic event triggerring. Adding event handlers or additional event arguments is not supported.