# Continuous integration

The project uses continous integration to automate some of the tasks such as building, running tests, building documentation, creating and publishing nuGet packages and others. The main service for running those tasks is [AppVeyor](http://ci.appveyor.com/project/RaYell/selenium-helpers/) (.NET builds) and [Travis CI](https://travis-ci.org/RaYell/selenium-webdriver-extensions) (Mono builds) but the repository also comes with [NAnt](http://nant.sourceforge.net/) setup for running the automated tasks on local environment.

# NAnt tasks

If you don't have NAnt installed on your environment your best option is to run the tasks by the included batch file called `go.bat`. It will make sure all packages are installed and do any additional configuration when necessary.

Some of the more important tasks that have been defined are the following
* `build` - compiles the solution using default framework version which is 4.5, if you want to build it on older framework use the `build.net40` (for 4.0) or `build.net35` (for 3.5) tasks. `build.all` task will build the solution agains all of the supported frameworks.
* `docs` - builds the documentation in HTML format
* `test` - runs unit tests using using default framework version which is 4.5, if you want to test it on older framework use the `test.net40` (for 4.0) or `test.net35` (for 3.5) tasks. `test.all` task will test the solution agains all of the supported frameworks.
* `integration` - runs the integration tests
* `coverage` - generates code coverage report
* `pack` - prepares nuGet packages
* `full` - builds the project against all .NET supported framework versions, runs the unit tests against all .NET supported framework versions, runs integration tests, generates code coverage report, generates documentation and nuGet packages, if you don't specify a task, this one will be run as default
* `full.skip.integration` - does the same as `full` but it ships the integration tests

You can invoke those commands via command line. For example to execute build task you run
```pshell
go build
```
and if you run `full` process then you can simply run
```pshell
go
```