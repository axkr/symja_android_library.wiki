
## How can I interactively execute the Symja language?

* two REPLs are available in the library a [Console.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/eval/Console.java) for standard math input and a [MMAConsole.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/eval/MMAConsole.java) for Mathematica like syntax input.

## Where can I find the documentation of built-in functions in the repository?

* you can find it in the [/doc/functions](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/doc/functions) folder
* the language documentation can be found in the [/doc](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/doc) folder

## Where are the built-in function implementations in Java?

* package [org.matheclipse.core.builtin](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/builtin) 
* and package [org.matheclipse.core.reflection.system](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/reflection/system)

## Where are the main basic transformation rules defined?

* They are defined in the [/rules](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/rules) folder and translated to Java code with the [Rule-preprocessor](https://github.com/axkr/symja_android_library/wiki/Rule-preprocessor)