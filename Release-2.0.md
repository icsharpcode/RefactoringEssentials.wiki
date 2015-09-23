# Version 2.0, coming soon...

* Bugfixes and improvements in existing analyzers/refactorings in this release: [see list](https://github.com/icsharpcode/RefactoringEssentials/issues?q=milestone%3A2.0+is%3Aclosed)
* Consolidation of some redundancies between analyzers and refactorings (example: *RewriteIfReturnToReturnAnalyzer* vs. *ConvertIfStatementToReturnStatementAction*)

## What's New in C# #

New refactorings - thanks to [@Novakov](https://github.com/Novakov)

* "Put inside 'using'"

![PutInsideUsingAction](images/PutInsideUsingAction.png)

New analyzers - thanks to [@Novakov](https://github.com/Novakov)

* "Iterate via 'foreach'"

![IterateViaForeachAction](images/IterateViaForeachAction.png)

* "Merge nested 'if'"

![MergeNestedIfAction](images/MergeNestedIfAction.png)

New analyzers - ported by [@Kavignon](https://github.com/Kavignon)

* "Redundant explicit size in array creation"

![RedundantExplicitArraySizeAnalyzer](images/RedundantExplicitArraySizeAnalyzer.png)

* "Redundant comma in array initializer"

![RedundantCommaInArrayInitializerAnalyzer](images/RedundantCommaInArrayInitializerAnalyzer.png)

* "Redundant base constructor call"

![RedundantBaseConstructorCallAnalyzer](images/RedundantBaseConstructorCallAnalyzer.png)

* "Empty argument list is redundant"

![RedundantObjectCreationArgumentListAnalyzer](images/RedundantObjectCreationArgumentListAnalyzer.png)

* "Local variable is never used"

![LocalVariableNotUsedAnalyzer](images/LocalVariableNotUsedAnalyzer.png)

* "Parameter is assigned but its value is never used"

![ParameterOnlyAssignedAnalyzer](images/ParameterOnlyAssignedAnalyzer.png)

* "Redundant condition check before assignment"

![RedundantCheckBeforeAssignmentAnalyzer](images/RedundantCheckBeforeAssignmentAnalyzer.png)

* "Convert 'if...return' to 'return'"

![RewriteIfReturnToReturnAnalyzer](images/RewriteIfReturnToReturnAnalyzer.png)

## What's New in VB

New refactorings:

* "Check if parameter is Nothing":

![CheckIfParameterIsNothingCodeRefactoringProvider](images/CheckIfParameterIsNothingCodeRefactoringProvider_VB.png)

* "Compute constant value":

![ComputeConstantValueCodeRefactoring](images/ComputeConstantValueCodeRefactoring_VB.png)

* "Convert dec to hex.":

![ConvertDecToHexCodeRefactoringProvider](images/ConvertDecToHexCodeRefactoringProvider_VB.png)

* "Convert hex to dec.":

![ConvertHexToDecCodeRefactoringProvider](images/ConvertHexToDecCodeRefactoringProvider_VB.png)

* "Convert 'If' to 'Select Case'":

![ConvertIfStatementToSelectCaseStatementCodeRefactoringProvider](images/ConvertIfStatementToSelectCaseStatementCodeRefactoringProvider_VB.png)

* "Convert 'Select Case' to 'If'":

![ConvertSelectCaseToIfCodeRefactoringProvider](images/ConvertSelectCaseToIfCodeRefactoringProvider_VB.png)

* "Convert cast to 'TryCast'":

![ReplaceDirectCastWithSafeCastCodeRefactoring](images/ReplaceDirectCastWithSafeCastCodeRefactoring_VB.png)

* "Convert 'TryCast' to cast":

![ReplaceSafeCastWithDirectCastCodeRefactoringProvider](images/ReplaceSafeCastWithDirectCastCodeRefactoringProvider_VB.png)


Improvement of "Check dictionary key value" refactoring:

![CheckDictionaryKeyValueCodeRefactoring](images/CheckDictionaryKeyValueCodeRefactoring_VB.png)