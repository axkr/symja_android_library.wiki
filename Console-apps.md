Symja can be used as computer algebra system in a [REPL](https://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) (Read-Eval-Print-Loop)

### Usage

* [[MMA-console-usage]] - use Symja with functions calls similar to Mathematica.
* [[Console-usage]] - use Symja with [this functions](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/doc/functions).
 
### Read-Eval-Print-Loop

The diagram below shows the overall design of the Symja command line programs:


```mermaid
flowchart LR
    Input-->|string|Scanner
    subgraph Read
    Scanner-->|tokens|Parser
    end
    subgraph  Eval-Print
    Parser-->|AST-abstract syntax tree|Eval
    Eval-->Print
    end
```

![REPL image](img/repl.png)
 
The first functional block, the `READ` phase, reads some text containing code and creates a [syntax tree with an internal representation](./Class-hierarchy) of the input program.
 
The Scanner separates the input text in tokens (the building "text blocks" of the program) and then the [Parser](./Parser) takes this series of tokens and produces an [Abstract Syntax Tree (AST)](./Class-hierarchy), a hierarchical representation of the source code.

Once we have an AST we’ll be able to evaluate the expression to produce a result in the `EVAL` phase. This phase will be more complex than what we’ve seen until now, the [EvalEngine#eval()](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/eval/EvalEngine.java) method will recursively evaluate the AST and return the resulting evaluated symbolic expression.

The built-in symbols and functions defined by Symja are implemented in the [BuiltInSymbol class](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/expression/BuiltInSymbol.java) with their name and corresponding function attributes. The built-in functions are implemented in the package [org.matheclipse.core.builtin](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/builtin)

These functions will take an `IAST` parameter containing the original list (function name and arguments), evaluate it and return an `IExpr` as result. If the `IAST` parameter couldn't be evaluated the function returns the special static object `NIL` (not-in-list) from the [F.class](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/expression/F.java).

In the `PRINT` phase the result from the `EVAL` phase will be transformed back to an output string with the [OutputFormFactory class](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/form/output/OutputFormFactory.java). This string will then be printed on screen for the user and a new math expression input can be typed into the screen's input line.

There are some Symja functions which can create output strings in a special format like:

* [FullForm](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/FullForm.md)
* [JavaForm](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/JavaForm.md)
* [JSForm](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/JSForm.md)
* [MathMLForm](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/MathMLForm.md) 
* [TeXForm](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/TeXForm.md)

We provide a way to render plots in the `PRINT` phase without a servlet engine or web server. To do that, we write an output HTML file to disk and use the default browser on the desktop to load it. 

These Symja functions render plots in an output HTML file to disk:

* [Manipulate](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/Manipulate.md)
* [Plot](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/Plot.md)
* [Plot3D](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/functions/Plot3D.md)

