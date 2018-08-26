
From [the Rubi website](https://rulebasedintegration.org/):
> Rubi is an extensive system of symbolic integration rules that can be systematically applied to determine the antiderivative of a wide variety of mathematical expressions. Organized as a decision tree based on the form of the integrand, the 6600+ rules Rubi uses can be viewed in human-readable form or downloaded in machine-readable form.

The Symja project has ported these Rubi rules into an internal Java based structure. This wiki page describes how to create these Java rules.

The Java converter programs are maintained in this project: [github.com/axkr/Rubi-1](https://github.com/axkr/Rubi-1).

The converter include 2 programs which generate Java files for the Symja package `org.matheclipse.core.integrate.rubi`
* the converter `ConvertRubi.java` for converting the Rubi integration rules `/Rubi/RubiRules4.16.0_FullLHS.m` into Java source codes  `IntRuleXXX` (`XXX `counter for generated source files).
* the converter `ConvertRubiUtilityFunctions.java`  for converting the Rubi utility function rules `/Rubi/IntegrationUtilityFunctions.m`  into Java source codes `UtilityFunctionsXXX` (`XXX` counter for generated source files).


The generated rules for the package `org.matheclipse.core.integrate.rubi` are loaded in the static initializer part of the `F.class`.

**Notes:**
* in the file `RubiRules4.16.0_FullLHS.m` the line number in which a rule appears corresponds to the Rubi rule number.
* the priority in which the ruleis used corresponds to the Rubi rule number.

The JUnit Rubi tests suite include the following files (not working completly at the moment):
  * [AlgebraicFunctions](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/rubi/AlgebraicFunctions.java)  
  * [Exponentials](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/rubi/Exponentials.java) (Tests 195 - failures 0)
  * [HyperbolicFunctions](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/rubi/HyperbolicFunctions.java) 
  * [IndependentTestSuites](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/rubi/IndependentTestSuites.java)  
  * [InverseHyperbolicFunctions](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/rubi/InverseHyperbolicFunctions.java) 
  * [InverseTrigFunctions](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/rubi/InverseTrigFunctions.java) 
  * [Logarithms](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/rubi/Logarithms.java) 
  * [SpecialFunctions](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/rubi/SpecialFunctions.java)  
  * [TrigFunctions](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/matheclipse-core/src/test/java/org/matheclipse/core/rubi/TrigFunctions.java)  