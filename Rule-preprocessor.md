### Translate rewriting rules

The [RulePreprocessor.java](https://github.com/axkr/symja_android_library/blob/master/symja_android_library/tools/src/main/java/org/matheclipse/core/preprocessor/RulePreprocessor.java) can be used to translate files with [term rewriting rules](https://en.wikipedia.org/wiki/Rewriting#Term_rewriting_systems) from the [/rules](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/rules) folder into Java interfaces in the package [org.matheclipse.core.reflection.system.rules](https://github.com/axkr/symja_android_library/tree/master/symja_android_library/matheclipse-core/src/main/java/org/matheclipse/core/reflection/system/rules)

For example for the Cos function the rules can be added like this:

```
...
      import org.matheclipse.core.reflection.system.rules.CosRules;
...

      private final static class Cos extends ... implements ..., CosRules  {
...

...
		@Override
		public IAST getRuleAST() {
			return RULES;
		}

		@Override
		public void setUp(final ISymbol newSymbol) {
			newSymbol.setAttributes(ISymbol.LISTABLE | ISymbol.NUMERICFUNCTION);
			// call AbstractFunctionEvaluator#setUp() to initialize rules
			super.setUp(newSymbol);
		}
      }
```