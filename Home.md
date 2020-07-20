[![Join the chat at https://gitter.im/symja_android_library/Lobby](https://badges.gitter.im/symja_android_library/Lobby.svg)](https://gitter.im/symja_android_library/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## Welcome to the Symja wiki

We encourage everyone to participate in this wiki. To edit it, you need to create an account (top right corner). Just fill in your name and password and that's it (no email confirmation, or other annoying things).

**Note**: the [Symja language description](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/index.md) is included in the source code and not part of this wiki. Especially the documentation of the Symja functions can be found in [this folder](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/doc/functions).

### Features

Features of the Symja language:

* arbitrary precision integers, rational and complex numbers
* differentiation, integration, equation solving, polynomial and linear algebra functions...
* a general purpose [Term Rewriting System and Pattern Matching engine](symja_android_library/doc/functions-and-patterns.md)
* use human readable math expression strings or the internal abstract syntax tree (AST) representation to code in Java. See the [Unit test examples](symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/system/LowercaseTestCase.java)
* two [REPLs](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) are available in the library a [Console.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/eval/Console.java) for standard math input and a [MMAConsole.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/eval/MMAConsole.java) for Mathematica like syntax input.
* Symja can also be used interactively in the [Java jshell](https://github.com/axkr/symja_android_library/wiki/JShell-usage)

### Documentation

The best place to begin is the [Tutorial](./doc/index.md) with the subsections:


* [Getting started](./doc01-getting-started.md)
* [Symbols and assignments](./doc02-symbols-and-assignments.md)
* [Comparisons and Boolean logic](./doc03-comparisons-and-boolean-logic.md)
* [Strings](./doc04-strings.md)
* [Lists](./doc05-lists.md)
* [The structure of things](./doc06-the-structure-of-things.md)
* [Functions and patterns](./doc07-functions-and-patterns.md)
* [Control statements](./doc08-control-statements.md)
* [Scoping](./doc09-scoping.md)
* [Plotting graphs and functions](./doc10-plotting.md)

#### References

* [Expression types](97-expression-types.md) 
* [Function by category](98-function-by-category.md)
* [Reference of functions and built-in symbols](99-function-reference.md) 

### Demos

* [Google Appengine web interface symjaweb.appspot.com](http://symjaweb.appspot.com/) - available as open source in this [Github repository](https://github.com/axkr/symja_web) 

* [Android App Calculator N+ on Google play store](https://play.google.com/store/apps/details?id=com.duy.calculator.free) - available as open source in this [Github repository](https://github.com/tranleduy2000/ncalc) provides an **IDE mode** to calculate arbitrary Symja expressions.

### Usage

* [[Console-usage]] - use Symja in a REPL
* [[MMA-console-usage]] - use Symja in a REPL with functions calls similar to Mathematica

### Development

* [[Developer-FAQ]]  
* [[Java-usage]] - annotated example how to use Symja from Java
* [[JShell usage]] - how to use Symja with jshell
* [[Parser]] - 2 types of parsers are available
* [[Class-hierarchy]] - the main class hierarchy of the Symja expression objects
* [[Rule-preprocessor]] - the main class hierarchy of the Symja expression objects