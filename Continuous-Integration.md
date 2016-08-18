# Continuous integration

The project uses continous integration to automate some of the tasks such as building, running tests, building documentation, creating and publishing nuGet packages and others. The main service for running those tasks is [AppVeyor](http://ci.appveyor.com/project/RaYell/selenium-helpers/) (.NET builds) and [Travis CI](https://travis-ci.org/RaYell/selenium-webdriver-extensions) (Mono builds) but the repository also comes with [psake](https://github.com/psake/psake) setup for running the automated tasks on local environment.

# psake tasks

To run psake tasks open the PowerShell console as an administrator and run `Set-ExecutionPolicy RemoteSigned` command.

Some of the more important tasks that have been defined are the following
* `Clean` - cleans the solution output folders using all supported framework versions, if you want to perform a clean against a specific build configuration use the `Clean-Net45` (for 4.5), `Clean-Net40` (for 4.0), `Clean-Net35` (for 3.5) or `Clean-Docs` (for documentation) tasks
* `Compile` - compiles the solution using all supported framework versions, if you want to build it only against a specific framework the `Compile-Net45` (for 4.5), `Compile-Net40` (for 4.0) or `Compile-Net35` (for 3.5) tasks
* `Docs` - builds the documentation in HTML format, to generate documentation [Microsoft HTML Help Workshop](https://msdn.microsoft.com/en-us/library/ms669985.aspx) has to be installed
* `Test` - runs unit tests
* `Integration` - runs all of the integration tests, if you want to run only the integration tests against a specific browser use the `IntegrationPhantomJs`, `IntegrationChrome`, `IntegrationFirefox` or `IntegrationInternetExplorer` tasks
* `AnalyzeCoverage` - generates code coverage XML file
* `Coverage` - generates code coverage report in HTML format
* `Coveralls` - pushes the coverage results to Coveralls (you won't be able to run this task on a forked repository unless you update your [coveralls.io](http://coveralls.io) access token
* `Pack` - creates NuGet packages, if you want to create only a particular NuGet package use the `PackJQuery`, `PackSizzle`, `PackCore` or `PackCombined` tasks

By default the `Compile`, `Test`, `Coverage`, `Docs` and `Pack` tasks are executed.

You can invoke those commands via command line. For example to execute build task you run
```pshell
.\psake.ps1 CompileNet40
```
and if you want to run the default all you need to do is
```pshell
.\psake.ps1
```

You can also use the `psake.cmd` if you are using command line instead of PowerShell but this command will simply load the PowerShell for you and set the proper execution policy. It's not possible to load any of the tasks without PowerShell installed.