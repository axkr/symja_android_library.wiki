
An API is available through the [SymjaServer.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-api/src/main/java/org/matheclipse/api/SymjaServer.java) which implements a [undertow server](http://undertow.io/).

If you start this server you can evaluate `D(Sin(x),x)` with the URL
- http://localhost:8080/api?input=D(Sin(x)%2Cx)&f=latex&f=plaintext&f=sinput 

and get a response in [JSON format](https://en.wikipedia.org/wiki/JSON)

