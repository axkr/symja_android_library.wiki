## Welcome to the Symja wiki

We encourage everyone to participate in this wiki. To edit it, you need to create an account (top right corner). Just fill in your name and password and that's it (no email confirmation, or other annoying things). 

**Note**: the [Symja language description](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/doc/index.md) is included in the source code and not part of this wiki. Especially the documentation of the Symja functions can be found in [this folder](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/doc/functions).

### Installation

Download the latest release from 
* [github.com/axkr/symja_android_library/releases](https://github.com/axkr/symja_android_library/releases)

unzip the download in a separate folder and modify the symja.bat file to use your Java 8 installation path to run the Symja console:
```
"C:\Program Files\Java\jdk1.8.0_25\bin\java" -classpath "lib/*" org.matheclipse.core.eval.Console 
```

### Development

* [[Java-usage]] - annotated example how to use Symja from Java
* [[JShell usage]] - how to use Symja with jshell
* [[Class-hierarchy]] - the main class hierarchy of the Symja expression objects