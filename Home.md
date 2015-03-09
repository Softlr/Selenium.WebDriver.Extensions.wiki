# The purpose of Selenium WebDriver Extensions

Selenium WebDriver extensions is a set of a extensions for [Selenium WebDriver](http://www.seleniumhq.org/) that allows you to enhance the possibilities of Selenium. The library has been created as a way of giving Selenium [jQuery](https://jquery.com/) selector support which can be much more flexible and powerful than build-in Selenium selectors. But since that point the extensions have evolved and currently it supports also [Sizzle](http://sizzlejs.com/) selectors, query selectors and means to invoke your own JavaScript code a little easier.

The extensions are distributed as a set of nuGet packages on the official nuget.org feed. The library is divided into several smaller packages so that in case you won't to use only part of it's functionality you don't have to install the whole package.

# Available packages
The following packages are being distributed with each release
* Selenium.WebDriver.Extensions.Core - constains the core selectors support including query selectors
* Selenium.WebDriver.Extensions.JQuery - contains the jQuery support, depends on *Core* package
* Selenium.WebDriver.Extensions.Sizzle - contains the Sizzle support, depends on *Core* package
* Selenium.WebDriver.Extensions - contains all of the extensions, depends on all other packages

If you want to install the "full" version of the extensions you can do that simply by running the following command in the Visual Studio Package Manager

```pshell
Install-Package Selenium.WebDriver.Extensions
```

If you only need part of the functionality you can install one of the smaller packages. The dependent packages are going to be installed automatically.

For example, if you want only jQuery support you can add it with the following command in the Visual Studio Package Manager
```pshell
Install-Package Selenium.WebDriver.Extensions.JQuery
```

# How does it work