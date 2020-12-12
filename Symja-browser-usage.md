Symja can be used as computer algebra system  in a web browser. 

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


