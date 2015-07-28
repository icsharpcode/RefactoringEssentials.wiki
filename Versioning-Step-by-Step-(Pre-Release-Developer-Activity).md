1. Update version numbers in ``RefactoringEssentials/RefactoringEssentials.version`` (values "*nuget_version*" and "*full_version*"). 
1. Update link to release notes in ``RefactoringEssentials/RefactoringEssentials.version`` (value "*release_notes_link*"). 
1. Update release notes in NuSpec template file ``RefactoringEssentials/RefactoringEssentials.tt``.
1. Regenerate all template output. In Visual Studio: *Build -> Transform All T4 Templates*
1. Rebuild solution.