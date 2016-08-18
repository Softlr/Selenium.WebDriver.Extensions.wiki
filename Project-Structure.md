# Project structure

The solution is divided into source and test projects. Unit tests and integration tests are split into separate assemblies.

```
src\
  Selenium.WebDriver.Extensions.Core
test\
  Selenium.WebDriver.Extensions.Tests
  Selenium.WebDriver.Extensions.IntegrationTests
```

The documentation is a [SandCastle](https://sandcastle.codeplex.com/) project that is only build in `Docs` build configuration.

# Build configurations
The project has the following build configurations defined
* `Debug` - standard debuging configuration running on .NET 4.6
* `Debug-Net45` - same as `Debug` but runs on .NET 4.5
* `Debug-Net40` - same as `Debug` but runs on .NET 4.0
* `Debug-Net35` - same as `Debug` but runs on .NET 3.5
* `Release` - standard release configuration running on .NET 4.6
* `Release-Net45` - same as `Release` but runs on .NET 4.5
* `Release-Net40` - same as `Release` but runs on .NET 4.0
* `Release-Net35` - same as `Release` but runs on .NET 3.5
* `Docs` - builds only documentation
* `Mono` - similar to `Release` configuration, meant to be used to build project on Mono, integration tests project is excluded from build as it's setup is Windows-specific

# Integration tests
Application features are tested using integration tests on Internet Explorer, Chrome, Firefox and PhantomJS. Please note that while the NuGet packages required for Internet Explorer, Chrome and PhantomJS are going to be fetched by build script, you should manually add path to those drivers into your environment's `PATH` variable.