Symja can be used as computer algebra system  in a web browser featuring Mathematica-compatible syntax and functions. 

### Maven

Alternatively, if you're using the github developer repository you can run this [Maven](https://maven.apache.org/) command inside a [Gitpod ready-to-code](https://gitpod.io/#https://github.com/axkr/symja_android_library) console.

```
mvn -f pom.xml exec:java@mmaserver -pl matheclipse-io
```

The notebook interface should be opened in the browser URL:

```
http://localhost:8081/mmaindex.html
```

![MMA mode browser notebook screenshot](img/mma-browser-usage-001.png)


