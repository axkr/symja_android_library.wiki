
# WORK-IN-PROGRESS

The [SymjaBot](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-discord/src/main/java/org/matheclipse/discord/SymjaBot.java) app can be used as a [Discord bot](https://discord.com/developers/applications) to execute [Symja functions](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/doc/functions).

You can discuss the SymjaBot functions in the [Symja Discord server](https://discord.gg/tYknzr2qam)

Use 
- `!>>expression` to calculate the expression symbolically
- `!~~expression`to calculate the expression numerically
- `!>>?FunctionName` to print the help for the `FunctionName`.

Example screenshot:

<img src="https://raw.githubusercontent.com/axkr/symja_android_library/master/screenshots/symjabot_testing.png" width="75%"></img> 

To run the bot your Discord bot token has to be set as first argument:

```
"%JAVA_HOME%\bin\java" -Dfile.encoding=UTF-8 -classpath "lib/*" org.matheclipse.discord.SymjaBot YOUR-TOKEN-HERE
```
