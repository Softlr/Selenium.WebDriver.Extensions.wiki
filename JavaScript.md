# JavaScript

In order to achieve some of its functionalities the library executes some JavaScript functions. You can find all of those functions extracted at [Gist](https://gist.github.com/RaYell/d6fb6366cbc18648f13d). All methods are linted against [JSLint](http://www.jslint.com/) most restrictive rule set.

The library doesn't register those methods globally. Instead when they are needed they are defined as self-invoking functions so that they never break any existing code.