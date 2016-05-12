# Release 4.1

Bugfixes and improvements in existing analyzers/refactorings in this release:

* Now using Roslyn's integrated detection of generated code, which covers more variants.
* Activated concurrent execution for almost all analyzers, which should improve analysis performance.
* [List of fixed issues](https://github.com/icsharpcode/RefactoringEssentials/issues?q=milestone%3A4.1+is%3Aclosed)

**New:** Options page for Refactoring Essentials (only in VS extension):

![Refactoring Essentials Options Page](images/REOptionsPage.png)

Currently the only option is to hide C#-to-VB Converter entry from context menus, but it's open for new options in future.