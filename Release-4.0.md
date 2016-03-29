# Version 4.0

Bugfixes and improvements in existing analyzers/refactorings in this release:

* Removed "Sort usings" refactoring, since already provided by IDE.
* [List of fixed issues](https://github.com/icsharpcode/RefactoringEssentials/issues?q=milestone%3A4.0+is%3Aclosed)

## What's New in C# #

### New: C# to VB Converter

![CSharpToVBConverter](images/CSharpToVBConverter.png)

### New refactorings:

* "Convert instance method to static"

![ConvertInstanceToStaticMethodCodeRefactoring](images/ConvertInstanceToStaticMethodCodeRefactoring.png)

### New analyzers:

* "Comparing equal expression for equality is usually useless"

![EqualExpressionComparisonAnalyzer](images/EqualExpressionComparisonAnalyzer.png)

* "Issue in format string"

![FormatStringProblemAnalyzer 1](images/FormatStringProblemAnalyzer_1.png)

![FormatStringProblemAnalyzer 2](images/FormatStringProblemAnalyzer_2.png)

* "Function never returns"

![FunctionNeverReturnsAnalyzer](images/FunctionNeverReturnsAnalyzer.png)

* "Local variable hides member"

![LocalVariableHidesMemberAnalyzer](images/LocalVariableHidesMemberAnalyzer.png)

* "Parameter hides member"

![ParameterHidesMemberAnalyzer](images/ParameterHidesMemberAnalyzer.png)

* "Redundant .ToString() call"

![RedundantToStringCallAnalyzer](images/RedundantToStringCallAnalyzer.png)

* "Redundant 'unsafe' statement"

![RedundantUnsafeContextAnalyzer](images/RedundantUnsafeContextAnalyzer.png)

* "Member hides static member from outer class"

![MemberHidesStaticFromOuterClassAnalyzer](images/MemberHidesStaticFromOuterClassAnalyzer.png)

* "Initializing field with default value is redundant"

![RedundantDefaultFieldInitializerAnalyzer](images/RedundantDefaultFieldInitializerAnalyzer.png)

* "Redundant empty finally block"

![RedundantEmptyFinallyBlockAnalyzer](images/RedundantEmptyFinallyBlockAnalyzer.png)

* "Static field in generic type"

![StaticFieldOrAutoPropertyInGenericTypeAnalyzer](images/StaticFieldOrAutoPropertyInGenericTypeAnalyzer.png)

* "Type parameter is never used"

![UnusedTypeParameterAnalyzer](images/UnusedTypeParameterAnalyzer.png)

* "Method with optional parameter is hidden by overload"

![MethodOverloadWithOptionalParameterAnalyzer](images/MethodOverloadWithOptionalParameterAnalyzer.png)

* "Parameter name differs in partial method definition"

![PartialMethodParameterNameMismatchAnalyzer](images/PartialMethodParameterNameMismatchAnalyzer.png)

* "'for' loop control variable is never modified"

![ForControlVariableIsNeverModifiedAnalyzer](images/ForControlVariableIsNeverModifiedAnalyzer.png)