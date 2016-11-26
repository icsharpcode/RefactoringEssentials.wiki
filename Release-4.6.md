# Release 4.6

Bugfixes and improvements in existing analyzers/refactorings in this release:

* [List of fixed issues](https://github.com/icsharpcode/RefactoringEssentials/issues?q=milestone%3A4.6+is%3Aclosed) + some bugs and exceptions found by us and not officially documented.
* Hidden most of redundancy analyzers from Error List (now only grayed out directly in code editor). Now you shouldn't see thousands of "Use 'var' keyword" info messages in Error List for example.

## New: VB-to-C# Code Converter

Similar to the already existing C#-to-VB converter we now support the opposite direction:

![VBToCSharpConverter](images/VBToCSharpConverter.png)