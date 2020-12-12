Symja can be used as computer algebra system in a web browser. 

### Installation

Make sure the Oracle Java 8 development kit (JDK8) is installed. At a terminal you can type `java -version` to see if it is installed. 

If not, head to the [Oracle JDK8 download page](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and follow the installation instructions.

Download the latest Symja release from 
* [github.com/axkr/symja_android_library/releases](https://github.com/axkr/symja_android_library/releases)

Unzip the download in a separate folder and modify the `guisymja.bat` file to use your Java 8 installation path to run the Symja web browser app.

```
"%JAVA_HOME%\bin\java" -Dfile.encoding=UTF-8 -classpath "lib/*" org.matheclipse.io.servlet.ServletServer
```

### Maven

Alternatively, if you're using the github developer repository you can run this [Maven](https://maven.apache.org/) command inside a [Gitpod ready-to-code](https://gitpod.io/#https://github.com/axkr/symja_android_library) console.

```
mvn -f pom.xml exec:java@server -pl matheclipse-io
```

The notebook interface should be opened in the browser URL:

```
http://localhost:8081/index.html
```


![Symja browser notebook screenshot](img/symja-browser-usage-001.png)


