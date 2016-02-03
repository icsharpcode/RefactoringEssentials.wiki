# Version 3.2

Bugfixes and improvements in existing analyzers/refactorings in this release:

* Fixed wrong Roslyn dependencies in NuGet library package.
* Fixes from MonoDevelop team:
  * ConvertIfStatementToNullCoalescingExpressionAction
  * ConvertForeachToForCodeRefactoringProvider
  * SimplifyConditionalTernaryExpressionAnalyzer
  * ReplaceWithOperatorAssignmentCodeRefactoringProvider
  * ... and some more ...
* [more ...](https://github.com/icsharpcode/RefactoringEssentials/issues?q=milestone%3A3.2+is%3Aclosed)

## What's New in C# #

### New refactorings:

* "Add a Contract to specify the return value must not be null" - thanks to [@ceddlyburge](https://github.com/ceddlyburge)

![ContractEnsuresNotNullReturnCodeRefactoring](images/ContractEnsuresNotNullReturnCodeRefactoring.png)

### New analyzers:

* "Remove redundant left/right side of null coalescing expression" - thanks to [@mattwar](https://github.com/mattwar)

![ConstantNullCoalescingConditionAnalyzer](images/ConstantNullCoalescingConditionAnalyzer.png)

