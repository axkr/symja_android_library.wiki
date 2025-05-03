
## How can I interactively execute the Symja language?

* two REPLs are available in the library a [Console.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/eval/Console.java) for standard math input and a [MMAConsole.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/eval/MMAConsole.java) for Mathematica like syntax input.

***

## Where can I find the documentation of built-in functions in the repository?

* you can find it in the [/doc/functions](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/doc/functions) folder
* the language documentation can be found in the [/doc](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/doc) folder

***

## Where are the built-in function implementations in Java?

* package [org.matheclipse.core.builtin](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/builtin) 
* and package [org.matheclipse.core.reflection.system](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/reflection/system)
contain the buit-in functions implementation

***

## How can I define a new Symja built-in function name in Java?

* add the new name to [AST2Expr.FUNCTION_STRINGS](https://github.com/axkr/symja_android_library/blob/d3200ef4f70716770e9d5b6761087827c380522e/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/convert/AST2Expr.java#L221)
* run the development tool [FunctionIDGenerator](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/tools/src/main/java/org/matheclipse/core/preprocessor/FunctionIDGenerator.java) and copy the generated source code to the file [ID.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/expression/ID.java)
* run the development tool [BuiltinGenerator](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/tools/src/main/java/org/matheclipse/core/preprocessor/BuiltinGenerator.java) and replace the corresponding section with the generated source code in the file [S.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/expression/S.java)
* if you like you can define Java "function stubs" for your function in the file [F.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/expression/F.java)
* if you plan to implement a bunch of new built-in functions you can [open an issue](https://github.com/axkr/symja_android_library/issues) and we create the corresponding templates for you.
* here is an example commit [#939f6de](https://github.com/axkr/symja_android_library/commit/939f6de87c8604421635b64bff675f913938ebe8), [#8d6594a](https://github.com/axkr/symja_android_library/commit/8d6594aac4fe6d4befaeca9cc67c075b9d7fa134) for a simple `Beep()` function.
* more tips how to [integrating-your-own-java-library-with-the-wxf-format](https://github.com/axkr/symja_android_library/wiki/Functions-preprocessor#integrating-your-own-java-library-with-the-wxf-format)

***

## Where are the main basic transformation rules defined?

* They are defined in the [/rules](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/rules) folder and translated to Java code with the [Rule-preprocessor](https://github.com/axkr/symja_android_library/wiki/Rule-preprocessor)

***

## Where are the parsers defined?

* in package [org.matheclipse.core.parser](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/parser) the main `ExprParser` class is implemented to transform an input string directly to an `IExpr` object
* the basic parser structures are defined in package [org.matheclipse.parser.client](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-frontend/src/main/java/org/matheclipse/parser/client) this `Parser` can be used on the client side without the whole Symja stuff. Inside Symja the `AST2Expr` class is used to transform the client side `ASTNode` into an `IExpr`.
* all operators and their affix, associativity, and precedence are defined in the [ASTNodeFactory](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-frontende/src/main/java/org/matheclipse/parser/client/operator/ASTNodeFactory.java) class
* another "fuzzy parser" [FuzzyParser.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-api/src/main/java/org/matheclipse/api/parser/FuzzyParser.java) is implemented for the parsing of [JSON API input queries](API).

***

## Where is the structural pattern-matching implemented?

* it's implemented in package [org.matheclipse.core.patternmatching](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/patternmatching)
* the "Rubi Integration" rules are implemented with structural pattern-matching. See: [Porting Rubi Integration rules to Symja](https://github.com/axkr/symja_android_library/wiki/Porting-Rubi-Integration-rules-to-Symja)

***

## Where are the main JUnit tests located?

* the class [CompleteTestSuite](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-io/src/test/java/org/matheclipse/io/system/CompleteTestSuite.java) starts the main JUnit test cases
* in class [LowercaseTestCase](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-io/src/test/java/org/matheclipse/io/system/LowercaseTestCase.java) you can find an example for almost all built-in functions.
* the "Rubi Integration" rules implementation has their own JUnit test classes. See: [Porting Rubi Integration rules to Symja](https://github.com/axkr/symja_android_library/wiki/Porting-Rubi-Integration-rules-to-Symja)

***

## How can I prepare an IDE to work on Symja source code?

1. Select and install an IDE of your choice and create a new workspace for Symja.

  * If you want to work with Eclipse the package `Eclipse IDE for Java Developers` provides everything you need.
  * If you prefer another Eclipse package make sure you have Eclipse JDT and the Eclipse Maven integration ([m2e](https://www.eclipse.org/m2e/index.html)) installed.

2. Clone the repository you want to work with to your computer and add it to your IDE.

  * It is recommended to create a fork and clone your fork if you want to contribute to Symja, but it is also possible to clone this repository directly.
  * If you are not yet familiar with the usual github work flow for contributions, consider to read this [GitHub article](https://guides.github.com/activities/forking/).

3. Import all Maven modules in your Symja clone to your IDE.

* In Eclipse it is recommended to do this via File -> Import... -> Git -> Projects from Git (with smart import) -> Click `Next` -> Existing local repository -> select your local Symja clone and click `Next`. -> Select all folders except for the root folder.
* In Eclipse it is additionally recommended to enable automatic Maven project configuration via Window -> Preferences -> Maven -> Automatically update Maven project configuration (which is currently an experimental feature of m2e). Additionally you could consider to enable automatic download of artifact sources and java-doc.
If you don't want to enable automatic project configuration update, you have to trigger the project configuration update manually via right click on the project -> Maven -> Update Project ...


***

## What is the preferred Java code formatter?

* The [Google Java Formatter](https://github.com/google/google-java-format), which reformats Java source code to comply with Google Java Style, is used for formatting Java source codes.

* Equivalent Google Java Style Formatter configurations for [Eclipse](https://raw.githubusercontent.com/google/styleguide/gh-pages/eclipse-java-google-style.xml) and [Intellij](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml) are also available and can be imported into the corresponding IDE.

  * In Eclipse you can import the downloaded configuration via Window -> Preferences -> Java -> Code Style -> Formatter -> Click on `Import...` and select the downloaded configuration file.

***

## How can I build Symja locally on my computer?

* On the command line run the following Maven command from the root of this git repository's local clone:
`mvn clean verify -f symja_android_library`

  * In Eclipse you can just run the `symja--build` launch-configuration

This compiles all Symja modules, executes all tests and builds all jars including runtime, source and java-doc jars.

***

## How can the Maven dependencies be used with Gradle?

* see for example ElasticSearch: https://stackoverflow.com/a/67210051/24819

***

## How can I disable the `Log4J2` logging?

Create a `log4j2.properties` in the classpath of your app like this:

```
rootLogger = OFF, STDOUT
 
appender.console.name = STDOUT
appender.console.type = Console
appender.console.layout.type = PatternLayout
appender.console.layout.pattern = %msg%n  
```

See: https://www.baeldung.com/java-log4j2-config-with-prop-file