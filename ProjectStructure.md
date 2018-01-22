# Project structure

The solution is divided into source and test projects. Unit tests and integration tests are split into separate assemblies.

```
src\
  Selenium.WebDriver.Extensions.Core
test\
  Selenium.WebDriver.Extensions.Tests
  Selenium.WebDriver.Extensions.IntegrationTests
```

# Integration tests
Application features are tested using integration tests on Internet Explorer, Chrome, Firefox and PhantomJS. Please note that while the NuGet packages required for Internet Explorer, Chrome and PhantomJS are going to be fetched by build script, you should manually add path to those drivers into your environment's `PATH` variable.