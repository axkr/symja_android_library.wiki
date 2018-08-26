
The Rubi converter programs are maintained in this project: [github.com/axkr/Rubi-1](https://github.com/axkr/Rubi-1).

The converter include 2 Java programs which generate Java files for the Symja package `org.matheclipse.core.integrate.rubi`
* the converter `ConvertRubi.java` for converting the Rubi integration rules `/Rubi/RubiRules4.16.0_FullLHS.m` into Java source codes  IntRuleXXX (`XXX `counter for generated source files).
* the converter `ConvertRubiUtilityFunctions.java`  for converting the Rubi utility function rules `/Rubi/IntegrationUtilityFunctions.m`  into Java source codes `UtilityFunctionsXXX` (`XXX` counter for generated source files).


The generated rules for the package `org.matheclipse.core.integrate.rubi` are loaded in the static initializer part of the `F.class`.

